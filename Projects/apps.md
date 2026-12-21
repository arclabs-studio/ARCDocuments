# 📱 iOS Apps

**iOS Apps at ARC Labs are private, product-focused applications that deliver delightful user experiences using our reusable package infrastructure.**

---

## 🎯 App Philosophy

### Core Principles

1. **Simple, Lovable, Complete** - Every feature is intuitive, delightful, and fully realized
2. **Feature-Focused** - Apps implement business logic, not infrastructure
3. **Package-Powered** - Leverage ARC Labs packages for infrastructure
4. **User-First** - Prioritize UX over technical complexity
5. **Quality-Conscious** - 80% minimum test coverage
6. **Native-First** - Embrace Apple frameworks and design patterns

### App Goals

- **Delightful UX** - Users love the experience
- **Reliable** - Stable, predictable behavior
- **Maintainable** - Easy to understand and modify
- **Scalable** - Can grow with user needs

---

## 📱 Current ARC Labs Studio Projects

### FavRes - Restaurant Discovery
**Purpose**: Discover and manage favorite restaurants

**Key Features**:
- Restaurant search and discovery
- Personal favorites management
- Map-based exploration
- Place details and reviews

### FavBook - Book Tracking
**Purpose**: Track and manage book reading

**Key Features**:
- Book search and cataloging
- Reading progress tracking
- Personal library management
- Reading recommendations

### Pizzeria La Famiglia (iOS and Vapor) - Restaurant management
**Purpose**: Full-Stack for bussiness management (delivery and booking)

**Key Features**:
- User Management: Registration, login, profile management with JWT authentication
- Multi-Location Support: Two physical restaurant locations with delivery zones
- Menu System: Categories, items, with availability and dietary flags
- Shopping Cart: Persistent cart with item customization
- Order Management: Complete order lifecycle with status tracking
- Reservations: Table booking system with confirmation workflow
- Admin APIs: Restaurant management endpoints
- Payment Abstraction: Ready for integration with payment gateways (Stripe, Redsys, etc.)

### TicketMind - Domestic spending tracker
**Purpose**: Scan physical and digital receipts, extract line items automatically, and analyze your household spending—all

**Key Features**:
- Scan physical receipts with your camera
- Import digital receipts (PDF, images) from email or Files
- Extract items automatically using on-device OCR
- Analyze spending by category, store, and time period
- Keep private: all data stored locally with SwiftData

---

## 🏗️ App Structure

### Standard Directory Layout

```
FavRes/
├── FavRes.xcodeproj
├── FavRes/
│   ├── App/
│   │   ├── FavResApp.swift
│   │   └── AppDelegate.swift (if needed)
│   │
│   ├── Presentation/
│   │   ├── Features/
│   │   │   ├── Home/
│   │   │   │   ├── View/
│   │   │   │   │   ├── HomeView.swift
│   │   │   │   │   └── RestaurantCardView.swift
│   │   │   │   └── ViewModel/
│   │   │   │       └── HomeViewModel.swift
│   │   │   │
│   │   │   ├── RestaurantDetail/
│   │   │   │   ├── View/
│   │   │   │   └── ViewModel/
│   │   │   │
│   │   │   └── Search/
│   │   │       ├── View/
│   │   │       └── ViewModel/
│   │   │
│   │   └── Shared/
│   │       ├── Components/
│   │       └── Modifiers/
│   │
│   ├── Domain/
│   │   ├── Entities/
│   │   │   ├── Restaurant.swift
│   │   │   └── Review.swift
│   │   └── UseCases/
│   │       ├── GetRestaurantsUseCase.swift
│   │       └── SaveFavoriteUseCase.swift
│   │
│   ├── Data/
│   │   ├── Repositories/
│   │   │   └── RestaurantRepositoryImpl.swift
│   │   ├── DataSources/
│   │   │   ├── Remote/
│   │   │   └── Local/                   # @ModelActor repository (SwiftData)
│   │   └── Models/
│   │       └── RestaurantDTO.swift
│   │
│   └── Resources/
│       ├── Assets.xcassets
│       ├── Localizable.xcstrings
│       └── Info.plist
│
├── FavResTests/
│   ├── Presentation/
│   ├── Domain/
│   └── Data/
│
└── FavResUITests/ (deferred)
```

### Feature Organization

Each feature follows MVVM+C structure:

```
FeatureName/
├── View/           # SwiftUI Views, one section per file
└── ViewModel/      # Screen state and presentation logic
```

---

## 📦 Package Dependencies

### Required Packages (All Apps)

```swift
// Package.swift or Xcode project
dependencies: [
    .package(url: "https://github.com/arclabs-studio/ARCDesignSystem", from: "1.0.0"),
    .package(url: "https://github.com/arclabs-studio/ARCDevTools", from: "1.0.0"),
    .package(url: "https://github.com/arclabs-studio/ARCLogger", from: "1.0.0")
    .package(url: "https://github.com/arclabs-studio/ARCMetrics", from: "1.0.0"),
    .package(url: "https://github.com/arclabs-studio/ARCStorage", from: "1.0.0"),
    .package(url: "https://github.com/arclabs-studio/ARCUIComponents", from: "1.0.0")
]
```
**ARCDesignSystem**: Consistent design system
- Configure typography
- Configure colors
- Configure accessibility

**ARCDevTools**: Development tooling
- SwiftLint configuration
- SwiftFormat rules
- Quality standards

**ARCLogger**: Logging infrastructure
- Structured logging
- Privacy-conscious
- Multiple destinations

**ARCMetrics**: Implementing analytics
- Apple MetricKit
- TelemetryDeck

**ARCStorage**: Use when app needs:
- SwiftData persistence
- CloudKit sync
- Caching layer
- Keychain storage

**ARCUIComponents**: Custom components
- Reusable UI components
- "Liquid Glass" aesthetic

### Optional Packages (As Needed)

```swift
.package(url: "https://github.com/arclabs-studio/ARCIntelligence", from: "1.0.0"),
.package(url: "https://github.com/arclabs-studio/ARCNavigation", from: "1.0.0"),
.package(url: "https://github.com/arclabs-studio/ARCMaps", from: "1.0.0")
```

**ARCFirebase**: Use when app needs:
- Auth
- Analytics
- Crashlytics
- Firestore
- RemoteConfig

**ARCIntelligence**: Use when app needs:
- IA from different models

**ARCMaps**: Use when app needs:
- Map integration
- Place search
- Location features

**ARCNetworking**: Use when app needs:
- Network connectivity

**ARCNavigation**: Use only when:
- The app already uses it (existing apps do not migrate)
- A new app has very complex navigation and adopting it was agreed at planning time

---

## 🎨 App Architecture

### Clean Architecture Layers

**Presentation Layer** (Views, ViewModels, navigation)
- SwiftUI views for UI
- ViewModels for state & coordination
- Native SwiftUI navigation

**Domain Layer** (Entities, Use Cases)
- Business entities (Restaurant, User, etc.)
- Business logic (Use Cases)
- Repository protocols

**Data Layer** (Repositories, Data Sources)
- Repository implementations
- API clients (remote data)
- Database managers (local data)
- DTOs for API mapping

### Dependency Flow

```
Views → ViewModels → Use Cases → Repositories
  ↓         ↓            ↓            ↓
Navigation  Logger   Logger      Data Sources
```

**Rule**: Dependencies flow **inward**. Outer layers depend on inner layers, never reverse.

---

## 🚀 App Initialization

The example shows the standard for new apps: native navigation and a composition root. FavRes itself, like every existing app on ARCNavigation, keeps its `Router` setup; see [`mvvm-c.md`](../Architecture/mvvm-c.md).

### FavResApp.swift

```swift
import ARCLogger
import SwiftUI

@main
struct FavResApp: App {

    // MARK: Private Properties

    private let dependencies: AppDependencies

    // MARK: Initialization

    init() {
        ARCLogger.configure(minimumLevel: .debug,
                            destinations: [ConsoleDestination()])
        dependencies = AppDependencies()
    }

    // MARK: View

    var body: some Scene {
        WindowGroup {
            HomeView(dependencies: dependencies)
        }
    }
}
```

`AppDependencies` creates repositories, services and Use Cases once. It holds no navigation state and builds no views.

---

## 🧩 Feature Implementation Pattern

### Example: Restaurant List Feature

#### 1. Entity (Domain)

```swift
// Domain/Entities/Restaurant.swift

import Foundation

/// Represents a restaurant in the system.
struct Restaurant: Identifiable, Equatable, Sendable {
    let id: UUID
    let name: String
    let cuisine: String
    let rating: Double
    let priceLevel: Int
    let imageURL: URL?
    let isFavorite: Bool
    
    var displayRating: String {
        rating.formatted(.number.precision(.fractionLength(1)))
    }
    
    var displayPrice: String {
        String(repeating: "$", count: priceLevel)
    }
}

// MARK: - Mock Data

extension Restaurant {
    static var mock: Restaurant {
        Restaurant(
            id: UUID(),
            name: "The Italian Kitchen",
            cuisine: "Italian",
            rating: 8.5,
            priceLevel: 2,
            imageURL: nil,
            isFavorite: false
        )
    }
}
```

#### 2. Use Case (Domain)

```swift
// Domain/UseCases/GetRestaurantsUseCase.swift

import Foundation

protocol GetRestaurantsUseCaseProtocol: Sendable {
    func execute() async throws -> [Restaurant]
}

final class GetRestaurantsUseCase {
    
    // MARK: Private Properties
    
    private let repository: RestaurantRepositoryProtocol
    
    // MARK: Initialization
    
    init(repository: RestaurantRepositoryProtocol) {
        self.repository = repository
    }
}

// MARK: - GetRestaurantsUseCaseProtocol

extension GetRestaurantsUseCase: GetRestaurantsUseCaseProtocol {
    func execute() async throws -> [Restaurant] {
        let restaurants = try await repository.getRestaurants()
        
        // Business logic: Sort by rating
        return restaurants.sorted { $0.rating > $1.rating }
    }
}
```

#### 3. Repository Protocol (Domain)

```swift
// Domain/Repositories/RestaurantRepositoryProtocol.swift

import Foundation

protocol RestaurantRepositoryProtocol: Sendable {
    func getRestaurants() async throws -> [Restaurant]
    func getRestaurant(by id: UUID) async throws -> Restaurant
    func toggleFavorite(_ restaurant: Restaurant) async throws
}
```

#### 4. Repository Implementation (Data)

```swift
// Data/Repositories/RestaurantRepositoryImpl.swift

import ARCLogger
import Foundation

final class RestaurantRepositoryImpl: RestaurantRepositoryProtocol {
    
    // MARK: Private Properties
    
    private let remoteDataSource: RestaurantRemoteDataSourceProtocol
    private let cacheManager: CacheManagerProtocol
    
    // MARK: Initialization
    
    init(remoteDataSource: RestaurantRemoteDataSourceProtocol,
         cacheManager: CacheManagerProtocol) {
        self.remoteDataSource = remoteDataSource
        self.cacheManager = cacheManager
    }
}

// MARK: - RestaurantRepositoryProtocol

extension RestaurantRepositoryImpl: RestaurantRepositoryProtocol {
    func getRestaurants() async throws -> [Restaurant] {
        ARCLogger.shared.debug("Fetching restaurants")
        
        // Try the in-memory cache first
        if let cached = await cacheManager.get(key: "restaurants") as? [RestaurantDTO],
           !cached.isEmpty {
            ARCLogger.shared.debug("Returning \(cached.count) cached restaurants")
            return cached.map { $0.toDomain() }
        }
        
        // Fetch from remote
        let dtos = try await remoteDataSource.fetchRestaurants()
        ARCLogger.shared.info("Fetched \(dtos.count) restaurants from API")
        
        // Cache for next time
        await cacheManager.set(dtos, for: "restaurants")
        
        return dtos.map { $0.toDomain() }
    }
    
    func getRestaurant(by id: UUID) async throws -> Restaurant {
        let dto = try await remoteDataSource.fetchRestaurant(by: id)
        return dto.toDomain()
    }
    
    func toggleFavorite(_ restaurant: Restaurant) async throws {
        try await remoteDataSource.toggleFavorite(restaurantId: restaurant.id)
        await cacheManager.remove(key: "restaurants")
    }
}

```

This example keeps restaurants in memory only. In an app that persists them with SwiftData, the `@Model` is the domain model, the repository is a `@ModelActor actor` and the view reads with `@Query`. See [`Layers/data.md`](../Layers/data.md#local-persistence-swiftdata) and the `swiftdata-architecture` skill.

#### 5. ViewModel (Presentation)

```swift
// Presentation/Features/Home/ViewModel/HomeViewModel.swift

import ARCLogger
import Foundation

@MainActor
@Observable
final class HomeViewModel {

    // MARK: Internal Attributes

    private(set) var restaurants: [Restaurant] = []
    private(set) var isLoading = false
    private(set) var errorMessage: String?

    // MARK: Private Attributes

    private let getRestaurantsUseCase: GetRestaurantsUseCaseProtocol

    // MARK: Initializer

    init(getRestaurantsUseCase: GetRestaurantsUseCaseProtocol) {
        self.getRestaurantsUseCase = getRestaurantsUseCase
    }

    // MARK: Internal Functions

    func onAppear() async {
        await loadRestaurants()
    }

    func onPulledToRefresh() async {
        await loadRestaurants()
    }
}

// MARK: - Private Functions

private extension HomeViewModel {
    func loadRestaurants() async {
        isLoading = true
        errorMessage = nil

        do {
            restaurants = try await getRestaurantsUseCase.execute()
            ARCLogger.shared.debug("Loaded \(restaurants.count) restaurants")
        } catch {
            errorMessage = String(localized: "Failed to load restaurants")
            ARCLogger.shared.error("Failed to load restaurants", metadata: [
                "error": error.localizedDescription
            ])
        }

        isLoading = false
    }
}
```

#### 6. View (Presentation)

```swift
// Presentation/Features/Home/AppRoute.swift

enum AppRoute: Hashable {
    case restaurantDetail(id: Restaurant.ID)
}
```

```swift
// Presentation/Features/Home/View/HomeView.swift

import SwiftUI

struct HomeView: View {

    // MARK: Private Properties

    private let dependencies: AppDependencies
    @State private var viewModel: HomeViewModel

    // MARK: Initialization

    init(dependencies: AppDependencies) {
        self.dependencies = dependencies
        _viewModel = State(initialValue: HomeViewModel(getRestaurantsUseCase: dependencies.getRestaurantsUseCase))
    }

    // MARK: View

    var body: some View {
        NavigationStack {
            Group {
                if viewModel.isLoading {
                    ProgressView("Loading restaurants...")
                } else if let error = viewModel.errorMessage {
                    ContentUnavailableView("Unable to Load",
                                           systemImage: "exclamationmark.triangle",
                                           description: Text(error))
                } else if viewModel.restaurants.isEmpty {
                    ContentUnavailableView("No Restaurants",
                                           systemImage: "fork.knife",
                                           description: Text("No restaurants found"))
                } else {
                    RestaurantList(restaurants: viewModel.restaurants)
                }
            }
            .navigationTitle("Restaurants")
            .navigationDestination(for: AppRoute.self) { route in
                switch route {
                case let .restaurantDetail(id):
                    RestaurantDetailView(restaurantID: id, dependencies: dependencies)
                }
            }
            .refreshable {
                await viewModel.onPulledToRefresh()
            }
        }
        .task {
            await viewModel.onAppear()
        }
    }
}

// MARK: - Previews

#Preview {
    HomeView(dependencies: .preview)
}
```

```swift
// Presentation/Features/Home/View/RestaurantList.swift

import SwiftUI

struct RestaurantList: View {
    let restaurants: [Restaurant]

    var body: some View {
        List(restaurants) { restaurant in
            NavigationLink(value: AppRoute.restaurantDetail(id: restaurant.id)) {
                RestaurantCardView(restaurant: restaurant)
            }
        }
        .listStyle(.plain)
    }
}
```

`AppDependencies.preview` wires the Use Cases to the centralized sample data.

---

## 🧪 Testing Strategy

### Coverage Requirements

**Apps**: 80% minimum. CI fails below it.

### What to Test

✅ **ALWAYS Test**:
- ViewModels (state, coordination, user actions)
- Use Cases (business logic)
- Repositories (data access)
- Entities (validation, computed properties)

❌ **DON'T Test** (for now):
- Views (UI testing deferred)
- Navigation flows (deferred)

### Example ViewModel Test

```swift
import Testing
@testable import FavRes

@MainActor
@Suite("Home ViewModel Tests")
struct HomeViewModelTests {

    @Test("Load restaurants updates state")
    func loadRestaurants_updatesState() async {
        // Given
        let mockUseCase = MockGetRestaurantsUseCase()
        mockUseCase.executeResult = .success([.mock, .mock])
        let sut = HomeViewModel(getRestaurantsUseCase: mockUseCase)

        // When
        await sut.onAppear()

        // Then
        #expect(sut.restaurants.count == 2)
        #expect(sut.isLoading == false)
        #expect(sut.errorMessage == nil)
    }
}
```

---

## 📋 App Checklist

Before releasing a feature:

### Code Quality
- [ ] 80%+ test coverage
- [ ] All tests pass
- [ ] SwiftLint passes
- [ ] SwiftFormat applied
- [ ] No force unwrapping in production code

### Architecture
- [ ] Clean Architecture followed
- [ ] MVVM+C pattern used
- [ ] Dependencies properly injected
- [ ] Business rules in Use Cases
- [ ] No business rules in Views or ViewModels

### UX & States
- [ ] Loading states handled
- [ ] Error states handled
- [ ] Empty states handled

### Accessibility, Appearance & Localization (Required)

See [`ui-guidelines.md`](../Quality/ui-guidelines.md) for full checklist. Key items:

- [ ] VoiceOver labels on interactive elements
- [ ] Dynamic Type supported
- [ ] Dark/Light mode renders correctly
- [ ] All user-facing strings are localizable
- [ ] English + Spanish translations provided

### Integration
- [ ] ARCLogger used for logging
- [ ] Navigation follows [`mvvm-c.md`](../Architecture/mvvm-c.md)
- [ ] ARCDevTools integrated
- [ ] Builds and runs on device

---

## 🚫 Common Mistakes

### Mistake 1: Business Logic in View

```swift
// ❌ WRONG
struct RestaurantView: View {
    var body: some View {
        Button("Save") {
            // Business logic in View!
            if restaurant.rating > 4.0 {
                saveToFavorites()
            }
        }
    }
}

// ✅ RIGHT
struct RestaurantView: View {
    let viewModel: RestaurantViewModel
    
    var body: some View {
        Button("Save") {
            viewModel.onTappedSave()  // ViewModel handles logic
        }
    }
}
```

### Mistake 2: Not Using Packages

```swift
// ❌ WRONG: Reimplementing infrastructure
class AppLogger {
    static func log(_ message: String) {
        print(message)
    }
}

// ✅ RIGHT: Use ARCLogger
import ARCLogger

ARCLogger.shared.info("User logged in")
```

---

## 🔧 ARCDevTools Integration

iOS apps integrate ARCDevTools the same way as Swift Packages, with automatic detection of project type.

**Quick Start:**

```bash
git submodule add https://github.com/arclabs-studio/ARCDevTools
./ARCDevTools/arcdevtools-setup --with-workflows
```

ARCDevTools auto-detects iOS apps (by finding `.xcodeproj` or `.xcworkspace`) and configures:
- iOS-specific SwiftLint paths (`YourApp/`, `YourAppTests/`)
- Makefile with `xcodebuild` commands
- Pre-push hooks using `xcodebuild test`
- GitHub Actions workflows from `workflows-ios/`

> 📖 **Full Documentation**: See [`arcdevtools.md`](../Tools/arcdevtools.md) for complete setup instructions, configuration options, workflow details, and troubleshooting guides.

---

## ♿ Accessibility, Appearance & Localization

All ARC Labs apps **MUST** implement full accessibility support, appearance adaptation, and localization. These are not optional.

> 📖 **Full Documentation**: See [`ui-guidelines.md`](../Quality/ui-guidelines.md) for complete implementation details, code examples, and checklists covering:
> - SF Symbols & Animations
> - Dark/Light Mode Support
> - Accessibility (VoiceOver, Dynamic Type, Reduce Motion)
> - Localization (String Catalogs, key conventions)

---

## 📚 Further Reading

- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines)
- [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui)
- [xcodebuild Documentation](https://developer.apple.com/documentation/xcode/building-and-running-an-app)
- [GitHub Actions for iOS](https://docs.github.com/en/actions/automating-builds-and-tests/building-and-testing-swift)
- ARC Labs Package Documentation

---

**Remember**: Apps deliver **features**, packages provide **infrastructure**. Focus on user experience, leverage existing tools. 📱
