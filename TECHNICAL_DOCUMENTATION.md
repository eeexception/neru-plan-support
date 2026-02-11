# Neru Plan — Technical Documentation

## Overview

Neru Plan is a native iOS meal planning application built entirely with modern Apple technologies. The app leverages on-device AI for recipe parsing while maintaining complete user privacy — no data ever leaves the device.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Language** | Swift 6 |
| **UI Framework** | SwiftUI |
| **Data Persistence** | SwiftData with CloudKit sync |
| **AI/ML** | Apple Foundation Models, Vision Framework |
| **Subscriptions** | RevenueCat SDK |
| **Minimum Target** | iOS 18.1+ |
| **Supported Devices** | iPhone 15 Pro or newer (A17 Pro / M-series chip required for Apple Intelligence) |

---

## Architecture

### Design Pattern: MVVM

The application follows the Model-View-ViewModel pattern with a clean separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                         Views                                │
│         SwiftUI — display data, handle user input            │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                      ViewModels                              │
│         @Observable — manage UI state & logic                │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                       Services                               │
│    Business logic, AI processing, external integrations      │
└──────────────────────────┬──────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                        Models                                │
│              SwiftData entities with CloudKit                │
└─────────────────────────────────────────────────────────────┘
```

---

## Data Model

### Entity Relationships

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│   Recipe    │────▶│  Ingredient  │────▶│   Product   │
│             │ 1:N │              │ N:1 │   (Atom)    │
└─────────────┘     └──────────────┘     └─────────────┘
       │
       │ 1:N
       ▼
┌─────────────┐     ┌──────────────┐
│    Dish     │◀────│     Meal     │
│   (scaled)  │ N:1 │  (day slot)  │
└─────────────┘     └──────────────┘
```

### Core Models

**Recipe** — the central entity containing all recipe data:

```swift
@Model
final class Recipe {
    var title: String
    var baseServings: Double
    var instructions: String
    var tags: [String]
    
    @Attribute(.externalStorage) var dishImageData: Data?
    var sourceURL: String?
    
    // Nutrition
    var calories: Double
    var protein: Double
    var fat: Double
    var carbs: Double
    
    @Relationship(deleteRule: .cascade)
    var ingredients: [Ingredient]
}
```

**Product** — the "Atom" entity for intelligent ingredient aggregation:

```swift
@Model
final class Product {
    @Attribute(.unique) var canonicalName: String  // e.g., "tomatoes"
    var defaultUnit: String                         // e.g., "g"
    var conversionCoefficient: Double?              // density for volume→mass
}
```

**Ingredient** — links a Product to a Recipe with quantity:

```swift
@Model
final class Ingredient {
    var quantity: Double
    var unit: String
    var confidence: Double  // AI parsing confidence score
    
    @Relationship var product: Product
}
```

**Meal & Dish** — meal planning entities:

```swift
@Model
final class Meal {
    var date: Date
    var slotType: MealSlotType  // breakfast, lunch, dinner, event
    var eventName: String?
    
    @Relationship(deleteRule: .cascade)
    var dishes: [Dish]
}

@Model
final class Dish {
    var targetServings: Int  // scaled servings for this meal
    
    @Relationship var recipe: Recipe
}
```

### The "Atom" System

The `Product` model is the cornerstone of intelligent shopping list generation:

- **"2 tomatoes"** in Recipe A and **"cherry tomatoes"** in Recipe B resolve to the same `Product`
- Shopping lists aggregate by `Product.canonicalName`, not by raw text
- Unit conversion normalizes quantities (cups → ml, oz → g)

---

## AI & Machine Learning

All AI processing happens **100% on-device** using Apple's frameworks:

| Framework | Purpose |
|-----------|---------|
| **Apple Foundation Models** | Structured ingredient parsing |
| **Vision Framework** | OCR for photos and screenshots |

### Structured Output with @Generable

The app uses Apple's `@Generable` macro for type-safe AI responses:

```swift
@Generable
struct GeneratedIngredient: Sendable {
    var quantity: String      // "1.5", "2 2/3"
    var unit: String          // "g", "cup", "tbsp", "pcs"
    var productName: String   // Normalized canonical name
}

// Usage
let session = LanguageModelSession(instructions: systemPrompt)
let response = try await session.respond(
    to: ingredientLines, 
    generating: GeneratedIngredientList.self
)
```

### Recipe Import Pipeline

| Source | Method |
|--------|--------|
| **URL** | DOM parsing with site-specific templates + AI fallback |
| **Photo** | Vision Framework OCR → AI text extraction |
| **Screenshot** | Vision Framework OCR → AI text extraction |
| **Share Extension** | URL received via iOS Share Sheet |

### Privacy Guarantee

- No cloud AI services
- No data transmission to external servers
- Works fully offline (except for URL fetching during recipe import)

---

## RevenueCat Implementation

### SDK Initialization

```swift
@main
struct NeruPlanApp: App {
    init() {
        Purchases.configure(withAPIKey: RevenueCatConfig.apiKey)
    }
}
```

### Subscription Service

The app uses an `@Observable` service to manage subscription state:

```swift
@Observable
final class SubscriptionService {
    enum Tier { case free, pro }
    enum PlanType { case monthly, annual, lifetime }

    private(set) var currentTier: Tier = .free
    private(set) var currentPlanType: PlanType?
    private(set) var expirationDate: Date?
    
    func checkSubscriptionStatus() async {
        let customerInfo = try await Purchases.shared.customerInfo()
        // Update tier based on entitlements
    }
}
```

### Entitlement Checking

```swift
private func updateTier(from customerInfo: CustomerInfo) {
    guard let entitlement = customerInfo.entitlements["pro"],
          entitlement.isActive else {
        currentTier = .free
        return
    }
    currentTier = .pro
    expirationDate = entitlement.expirationDate
}
```

### Feature Gating

```swift
func canAddMoreRecipes(currentCount: Int) -> Bool {
    currentTier == .pro || currentCount < 10
}

func canUseAIScanning() -> Bool {
    currentTier == .pro
}
```

### Product Catalog

| Product | Type | Price |
|---------|------|-------|
| Monthly | Auto-renewable subscription | $3.99/month |
| Annual | Auto-renewable subscription | $39.99/year |
| Lifetime | Non-consumable IAP | $99.99 (one-time) |

### Subscription Tiers

| Tier | Features |
|------|----------|
| **Free** | 10 recipes, basic planning, shopping list |
| **Pro** | Unlimited recipes, AI scanning, advanced planning, iCloud sync |

---

## Data Persistence

### Local Storage

All data persisted with SwiftData:

```swift
.modelContainer(for: [
    Product.self,
    Recipe.self,
    Ingredient.self,
    Meal.self,
    Dish.self,
    ShoppingList.self,
    ShoppingItem.self
])
```

### Cloud Sync

- **CloudKit** — Automatic iCloud synchronization
- Syncs across user's iPhone and iPad
- No account creation required — uses Apple ID

---

## Security & Privacy

| Aspect | Implementation |
|--------|----------------|
| **Data Storage** | On-device only (SwiftData) |
| **AI Processing** | 100% local (Apple Foundation Models) |
| **Cloud Sync** | Apple CloudKit (user's private iCloud) |
| **Network Calls** | RevenueCat (subscriptions), recipe URLs only |
| **Analytics** | None |
| **Tracking** | None |

---

## Supported Recipe Sources

The app includes parsing templates for popular recipe websites:

- allrecipes.com
- foodnetwork.com
- tasteofhome.com
- spendwithpennies.com
- ricardocuisine.com
- chatelaine.com
- 1000.menu
- povar.ru
- eda.rambler.ru
- lifehacker.ru

For unsupported sites, the AI fallback extracts recipe data from page content.

---

## Build Requirements

| Requirement | Version |
|-------------|---------|
| Xcode | 26+ |
| Swift | 6 |
| iOS SDK | 18.1+ |
| Device | iPhone 15 Pro or newer |

---

## Dependencies

| Dependency | Purpose |
|------------|---------|
| RevenueCat SDK | Subscription management |

The app intentionally minimizes third-party dependencies to ensure long-term maintainability and reduce security surface.

---

## Contact

- **App Store:** [Coming Soon]
- **Support:** [GitHub Issues / Email]
