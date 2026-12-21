# 🖼️ Presentation Layer

**The Presentation Layer handles UI rendering, user interaction, and navigation. It's where users experience your app.**

---

## 🎯 Layer Purpose

The Presentation Layer is responsible for:
1. **Displaying data** to users (Views)
2. **Managing UI state** and calling Use Cases (ViewModels)
3. **Handling navigation** between screens (native SwiftUI navigation)

**Key Rule**: Presentation Layer **never contains business rules**. Business rules live in Use Cases. A ViewModel holds presentation logic only: screen state, input checks for immediate feedback, shaping domain values for display, and calling Use Cases.

---

## 🏗️ Layer Structure

```
Presentation/
├── Features/
│   ├── Home/
│   │   ├── View/
│   │   │   ├── HomeView.swift
│   │   │   ├── RestaurantCardView.swift
│   │   │   └── FilterButtonView.swift
│   │   └── ViewModel/
│   │       └── HomeViewModel.swift
│   │
│   ├── RestaurantDetail/
│   │   ├── View/
│   │   └── ViewModel/
│   │
│   └── Settings/
│       ├── View/
│       └── ViewModel/
│
└── Shared/
    ├── Components/
    │   ├── LiquidGlassButton.swift
    │   └── EmptyStateView.swift
    └── Modifiers/
        ├── LiquidGlassModifier.swift
        └── ShimmerModifier.swift
```

---

## 👁️ Views

### Responsibility

Views are **pure presentation**:
- ✅ Display data from ViewModel
- ✅ Forward user actions to ViewModel
- ✅ Handle local UI state (animations, selections)
- ❌ NO business logic
- ❌ NO data access
- ❌ NO navigation decisions

### Basic View Structure

```swift
import SwiftUI

struct UserProfileView: View {

    // MARK: Private Properties

    @State private var viewModel: UserProfileViewModel

    // MARK: Initialization

    init(viewModel: UserProfileViewModel) {
        self.viewModel = viewModel
    }

    // MARK: View

    var body: some View {
        ScrollView {
            VStack(spacing: 20) {
                ProfileHeader(user: viewModel.user)
                ProfileDetails(email: viewModel.user?.email,
                               memberSince: viewModel.memberSinceText)
                ProfileActions(viewModel: viewModel)
            }
            .padding()
        }
        .navigationTitle("Profile")
        .task {
            await viewModel.onAppear()
        }
    }
}

// MARK: - Previews

#Preview {
    UserProfileView(viewModel: .mock)
}
```

Each section is its own view, in its own file:

```swift
// ProfileHeader.swift
struct ProfileHeader: View {
    let user: User?

    var body: some View {
        VStack {
            AsyncImage(url: user?.avatarURL) { image in
                image
                    .resizable()
                    .aspectRatio(contentMode: .fill)
            } placeholder: {
                ProgressView()
            }
            .frame(width: 100, height: 100)
            .clipShape(Circle())

            Text(user?.name ?? String(localized: "Unknown"))
                .font(.title)
        }
    }
}

// ProfileActions.swift — a read-only child takes the ViewModel as a plain `let`
struct ProfileActions: View {
    let viewModel: UserProfileViewModel

    var body: some View {
        VStack(spacing: 12) {
            NavigationLink("Edit Profile", value: AppRoute.editProfile)
                .buttonStyle(.borderedProminent)
                .disabled(!viewModel.canEditProfile)

            Button("Sign Out") {
                Task { await viewModel.onTappedSignOut() }
            }
            .buttonStyle(.bordered)
        }
    }
}
```

### View Best Practices

#### 1. Each Section Is Its Own View

A view is the unit of invalidation. Each section of a screen is its own `struct` conforming to `View`, with narrow inputs, in its own file. A `private var header: some View` shares the parent's invalidation boundary, so it does not reduce update cost.

```swift
// ✅ Good: small views with narrow inputs
struct RestaurantRowView: View {
    let restaurant: Restaurant

    var body: some View {
        HStack {
            RestaurantThumbnail(url: restaurant.imageURL)
            RestaurantSummary(name: restaurant.name, cuisine: restaurant.cuisine)
            RatingBadge(rating: restaurant.rating)
        }
    }
}

// RatingBadge.swift
struct RatingBadge: View {
    let rating: Double

    var body: some View {
        Label(rating.formatted(.number.precision(.fractionLength(1))), systemImage: "star.fill")
    }
}

// ❌ Wrong: sections as computed properties of the parent
private extension RestaurantRowView {
    var ratingBadge: some View { /* ... */ }
}
```

The exception is a tiny fragment reused two or three times inside one `body`.

#### 2. Handle All States

```swift
struct ContentView: View {
    @State private var viewModel: ContentViewModel

    var body: some View {
        Group {
            switch viewModel.state {
            case .idle:
                Text("Ready")

            case .loading:
                ProgressView("Loading...")

            case .loaded(let items):
                ItemList(items: items)

            case .error(let message):
                ErrorView(message: message) {
                    Task { await viewModel.retry() }
                }
            }
        }
    }
}

// ItemList.swift
struct ItemList: View {
    let items: [Item]

    var body: some View {
        List(items) { item in
            ItemRow(item: item)
        }
    }
}
```

#### 3. Accessibility

```swift
struct ActionButton: View {
    let title: String
    let action: () -> Void
    
    var body: some View {
        Button(action: action) {
            Text(title)
        }
        .accessibilityLabel(title)
        .accessibilityHint("Double tap to \(title.lowercased())")
    }
}
```

> 📖 **Full Guidelines**: See [`ui-guidelines.md`](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Quality/ui-guidelines.md) for complete accessibility, dark mode, SF Symbols animations, and localization requirements.

---

## 🧠 ViewModels

### Responsibility

ViewModels hold **presentation logic only**:
- ✅ Manage UI state (`@Observable`)
- ✅ Check input for immediate feedback (empty field, button enabled)
- ✅ Shape domain values for display
- ✅ Call Use Cases
- ❌ NO business rules (they live in Use Cases)
- ❌ NO direct data access, no `ModelContext`
- ❌ NO knowledge of SwiftUI Views, no environment reads

### Basic ViewModel Structure

```swift
import ARCLogger
import Foundation

@MainActor
@Observable
final class UserProfileViewModel {

    // MARK: Internal Attributes

    private(set) var user: User?
    private(set) var isLoading = false
    private(set) var errorMessage: String?

    var memberSinceText: String {
        guard let user else { return String(localized: "N/A") }
        return user.createdAt.formatted(date: .abbreviated, time: .omitted)
    }

    var canEditProfile: Bool {
        user != nil && !isLoading
    }

    // MARK: Private Attributes

    private let getUserProfileUseCase: GetUserProfileUseCaseProtocol
    private let signOutUseCase: SignOutUseCaseProtocol

    // MARK: Initializer

    init(getUserProfileUseCase: GetUserProfileUseCaseProtocol,
         signOutUseCase: SignOutUseCaseProtocol) {
        self.getUserProfileUseCase = getUserProfileUseCase
        self.signOutUseCase = signOutUseCase
    }

    // MARK: Internal Functions

    func onAppear() async {
        await loadProfile()
    }

    func onTappedSignOut() async {
        ARCLogger.shared.info("User requested sign out")

        isLoading = true

        do {
            try await signOutUseCase.execute()
        } catch {
            errorMessage = String(localized: "Failed to sign out")
            ARCLogger.shared.error("Sign out failed", metadata: [
                "error": error.localizedDescription
            ])
        }

        isLoading = false
    }

    func onTappedRetry() async {
        await loadProfile()
    }
}

// MARK: - Private Functions

private extension UserProfileViewModel {
    func loadProfile() async {
        isLoading = true
        errorMessage = nil

        do {
            user = try await getUserProfileUseCase.execute()
            ARCLogger.shared.debug("Profile loaded successfully")
        } catch {
            errorMessage = String(localized: "Failed to load profile")
            ARCLogger.shared.error("Profile load failed", metadata: [
                "error": error.localizedDescription
            ])
        }

        isLoading = false
    }
}

// MARK: - Mock

#if DEBUG
extension UserProfileViewModel {
    static var mock: UserProfileViewModel {
        UserProfileViewModel(getUserProfileUseCase: MockGetUserProfileUseCase(),
                             signOutUseCase: MockSignOutUseCase())
    }
}
#endif
```

The ViewModel does not navigate and holds no router. Editing the profile is a `NavigationLink(value:)` in the view. When navigation depends on the result of async work, the ViewModel returns the outcome and the view navigates; see [Navigation After an Async Result](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Architecture/mvvm-c.md#navigation-after-an-async-result). Apps on ARCNavigation inject a `Router` through the initializer; see [`mvvm-c.md`](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Architecture/mvvm-c.md).

### ViewModel Best Practices

#### @Observable and `lazy var`

The `@Observable` macro does not support `lazy var` stored properties; the declaration does not compile.

```swift
// ❌ WRONG: This will NOT compile
@MainActor
@Observable
final class SearchViewModel {
    lazy var searchUseCase: SearchRestaurantsUseCaseProtocol = SearchRestaurantsUseCase()
}
```

**Solution**: inject the dependency and store it in a `let`. Never use an implicitly unwrapped optional to defer initialization.

```swift
// ✅ CORRECT: injected, stored as a constant
@MainActor
@Observable
final class SearchViewModel {
    private let searchUseCase: SearchRestaurantsUseCaseProtocol

    init(searchUseCase: SearchRestaurantsUseCaseProtocol) {
        self.searchUseCase = searchUseCase
    }
}
```

---

#### @MainActor Placement: App ViewModels vs Package Code

The correct `@MainActor` strategy depends on whether the type lives in an **app target** or a **reusable Swift package**. WWDC 2025-268 *"Embracing Swift concurrency"* and WWDC 2025-306 *"Optimize SwiftUI performance with Instruments"* make this distinction explicit.

**App targets** — class-level `@MainActor` (recommended):

Xcode 26 enables `Default Actor Isolation = Main Actor` for new app projects by default. Apple recommends app-module UI classes start on the main actor and move work off progressively with `@concurrent`, actors, or `nonisolated`. The `ModelData` class in the Landmarks sample (WWDC 2025-306, 17:20) is declared:

```swift
@Observable @MainActor
class ModelData { ... }
```

ARC Labs adopts explicit `@MainActor @Observable final class` rather than the build setting, for clarity and auditability.

```swift
// ✅ App ViewModel — class-level @MainActor (WWDC 2025-306 pattern)
@MainActor
@Observable
final class UserViewModel {
    private(set) var user: User?

    // All methods already on main actor — no per-method annotation needed.
    func loadUser() async {
        user = try? await getUserUseCase.execute()
    }
}
```

**Swift packages** — `nonisolated` by default, `@MainActor` only where justified:

In a reusable package, callers may be on any actor. Blanket `@MainActor` on a class forces every consumer to hop to the main thread — a hidden performance and correctness cost.

```swift
// ✅ Package API — nonisolated by default, @MainActor only where UI update is required
public final class ARCSomeManager: Sendable {
    // This method returns data — no main-actor requirement
    public func fetchData() async throws -> [Item] { /* ... */ }

    // This method updates a published UI state — @MainActor justified
    @MainActor
    public func notifyUI() { /* ... */ }
}
```

**Justified @MainActor in packages** (always document the reason inline):
- SwiftUI/UIKit navigation primitives (`Coordinator`, `Route`, `TabRouter`) — inherently main-actor by framework contract.
- Types bound to non-Sendable Apple framework objects (e.g. SwiftData `@Model` → `SwiftDataRepository`).
- ViewModels that are intrinsic to a UI-only package (e.g. a `MapViewModel` in a map visualization package).

> **Use Cases and Repositories are always actor-agnostic.** Never apply `@MainActor` to Domain or Data layer types, regardless of whether the module is an app or a package. (WWDC 2025-268: "Model classes should generally be on the main actor with the UI" refers to *view-model* classes, not business-logic classes.)

---

#### 1. Use Enums for Complex State

```swift
enum LoadingState<T: Equatable>: Equatable {
    case idle
    case loading
    case loaded(T)
    case error(String)
}

@MainActor
@Observable
final class RestaurantListViewModel {
    private(set) var state: LoadingState<[Restaurant]> = .idle
    
    var restaurants: [Restaurant] {
        if case .loaded(let restaurants) = state {
            return restaurants
        }
        return []
    }
    
    var isLoading: Bool {
        if case .loading = state {
            return true
        }
        return false
    }
}
```

#### 2. Private(set) for Mutable State

```swift
@MainActor
@Observable
final class SearchViewModel {
    // ✅ Good: Private setter
    private(set) var results: [Restaurant] = []
    private(set) var isSearching = false

    // ❌ Bad: Public mutable state
    var results: [Restaurant] = []
}
```

#### 3. Method Naming Convention

```swift
@MainActor
@Observable
final class HomeViewModel {
    // ✅ Good: Prefix with "on" for user actions
    func onTappedRestaurant(_ restaurant: Restaurant) { ... }
    func onChangedSearchText(_ text: String) { ... }
    func onAppear() { }
}

// MARK: - Private Functions

private extension HomeViewModel {
    // ✅ Good: Standard naming for private methods
    func loadRestaurants() async { ... }
}
```

---

## Navigation

New apps use native SwiftUI navigation: `NavigationStack` + `NavigationLink(value:)` + `navigationDestination`. Existing apps keep ARCNavigation and do not migrate. A new app with very complex navigation may adopt ARCNavigation when that is agreed with the user at planning time.

Full guide, with both paths: [`Architecture/mvvm-c.md`](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Architecture/mvvm-c.md).

```swift
enum AppRoute: Hashable {
    case restaurantDetail(id: Restaurant.ID)
    case profile
}

struct HomeView: View {
    let dependencies: AppDependencies
    @State private var viewModel: HomeViewModel

    init(dependencies: AppDependencies) {
        self.dependencies = dependencies
        _viewModel = State(initialValue: HomeViewModel(getRestaurantsUseCase: dependencies.getRestaurantsUseCase))
    }

    var body: some View {
        NavigationStack {
            List(viewModel.restaurants) { restaurant in
                NavigationLink(value: AppRoute.restaurantDetail(id: restaurant.id)) {
                    RestaurantRowView(restaurant: restaurant)
                }
            }
            .navigationDestination(for: AppRoute.self) { route in
                switch route {
                case let .restaurantDetail(id):
                    RestaurantDetailView(restaurantID: id, dependencies: dependencies)
                case .profile:
                    ProfileView(dependencies: dependencies)
                }
            }
            .task { await viewModel.onAppear() }
        }
    }
}
```

Rules:

- Never `NavigationView`.
- Navigation state lives in its own `@Observable @MainActor` type only when deep links or state restoration need it. One per scene, state only.
- Navigation state never creates dependencies, never builds views and is never a singleton (`Router.shared` does not exist).

### Composition Root

The **Composition Root** is where all dependencies are created and wired. It is a type created once at the app entry point. It holds no navigation state and builds no views.

```swift
// AppDependencies.swift - The Composition Root
struct AppDependencies {

    // MARK: Use Cases

    let getRestaurantsUseCase: GetRestaurantsUseCaseProtocol
    let searchUseCase: SearchRestaurantsUseCaseProtocol
    let toggleFavoriteUseCase: ToggleFavoriteUseCaseProtocol
    let addRestaurantUseCase: AddRestaurantUseCaseProtocol

    // MARK: Initializer

    init() {
        // 1. Create infrastructure
        let repository: RestaurantRepositoryProtocol = RestaurantRepositoryImpl()
        let geocodingService: GeocodingServiceProtocol = GeocodingService()

        // 2. Create Use Cases with their dependencies
        getRestaurantsUseCase = GetRestaurantsUseCase(repository: repository)
        searchUseCase = SearchRestaurantsUseCase(repository: repository)
        toggleFavoriteUseCase = ToggleFavoriteUseCase(repository: repository)
        addRestaurantUseCase = AddRestaurantUseCase(repository: repository,
                                                    geocodingService: geocodingService)
    }
}

@main
struct MyAppApp: App {
    private let dependencies = AppDependencies()

    var body: some Scene {
        WindowGroup {
            HomeView(dependencies: dependencies)
        }
    }
}
```

**Key Principles**:
1. **Single Point of DI**: all dependencies are created in one place, once
2. **No views, no navigation**: the composition root has no factory methods that return views and holds no path
3. **Protocol-Based**: it exposes protocols, not concrete types
4. **The owner view creates the ViewModel**: each screen builds its ViewModel from these dependencies
5. **Use Cases Reused**: the same Use Case instance is shared across ViewModels

---

### Dependency Injection Strategy

ARC Labs uses two complementary DI mechanisms. Choosing the right one keeps layers clean and tests simple.

#### Decision Matrix

| Dependency | Mechanism | Why |
|---|---|---|
| Use Cases → ViewModel | Init injection (protocol) | Testability; Domain layer abstraction |
| Repositories → Use Case | Init injection (protocol) | Testability; Data layer abstraction |
| Navigation state → View | `@State` in the scene's root view; `@Environment(Type.self)` for descendants | `@Observable`, shared across a deep hierarchy |
| ARCNavigation `Router` → View (apps on ARCNavigation) | `@Environment(Router<AppRoute>.self)` | Injected by `.withRouter` |
| ARCNavigation `Router` → ViewModel (apps on ARCNavigation) | Init injection | Unit testability |
| Shared app model (e.g., `UserSession`) → View | `@Environment(Type.self)` | `@Observable`, avoids threading through every init |
| System values (`colorScheme`, `reduceMotion`) | `@Environment(\.keyPath)` | SwiftUI built-in key paths |
| Services, API clients | Init injection (protocol) | Not `@Observable`; testability |

#### The Rule

`@Environment` is a **delivery mechanism** for Presentation-layer `@Observable` models. It does **not** replace the Composition Root: `AppDependencies` still creates and wires all dependencies. `.environment()` is how some Presentation models reach deep Views without threading through every intermediate View's init.

A ViewModel never reads the environment. The view reads it and passes what the ViewModel needs.

> Init injection remains the **primary** DI mechanism for Domain and Data layers. `@Environment` is strictly a Presentation-layer concern.

#### Type-Based `@Environment` for @Observable

Any `@Observable` Presentation model that a deep view hierarchy shares can travel through the environment:

```swift
// App entry point — inject into the environment once
WindowGroup {
    ContentView()
        .environment(userSession)   // userSession: UserSession (@Observable)
}

// Any descendant View — read from the environment
struct ProfileView: View {
    @Environment(UserSession.self) private var userSession
    // ...
}
```

#### `@Entry` Macro for Custom Environment Keys (iOS 18+)

The `@Entry` macro eliminates the boilerplate of `EnvironmentKey` conformances:

```swift
// Before @Entry (iOS 17 and earlier)
private struct UserSessionKey: EnvironmentKey {
    static let defaultValue: UserSession? = nil
}

extension EnvironmentValues {
    var userSession: UserSession? {
        get { self[UserSessionKey.self] }
        set { self[UserSessionKey.self] = newValue }
    }
}

// After @Entry (iOS 18+)
extension EnvironmentValues {
    @Entry var userSession: UserSession?
}
```

#### Anti-Patterns

**Never inject these via `@Environment`**:

```swift
// ❌ Use Cases via @Environment — breaks testability, violates layer boundaries
@Environment(GetRestaurantsUseCase.self) private var getRestaurantsUseCase

// ❌ Repositories via @Environment — same issues
@Environment(RestaurantRepositoryImpl.self) private var repository

// ❌ Non-@Observable services — they don't participate in SwiftUI's update cycle
@Environment(NetworkService.self) private var networkService
```

Use init injection for all Domain and Data layer dependencies. `@Environment` is reserved for `@Observable` models that need to propagate across the Presentation layer.

#### `@EnvironmentObject` Deprecation

`@EnvironmentObject` is superseded by `@Environment(Type.self)` when the model conforms to `@Observable` (iOS 17+). ARC Labs code targeting iOS 17+ **must not** use `@EnvironmentObject`. The `@Observable` macro provides the same propagation mechanism with better performance and compile-time safety.

---


## 🔄 Data Flow

### View → ViewModel → Use Case → Repository

```
┌──────────┐
│   View   │
│ (SwiftUI)│
└─────┬────┘
      │ User taps button
      ↓
┌──────────────┐
│  ViewModel   │
│ (@Observable)│
└──────┬───────┘
       │ Calls execute()
       ↓
┌──────────────┐
│   Use Case   │
│ (Business)   │
└──────┬───────┘
       │ Calls getUser()
       ↓
┌──────────────┐
│  Repository  │
│ (Data Access)│
└──────────────┘
```

### Complete Example

```swift
// 1. User Action (View)
Button("Load Profile") {
    Task {
        await viewModel.onTappedLoadProfile()
    }
}

// 2. ViewModel Coordinates
@MainActor
@Observable
final class ProfileViewModel {
    func onTappedLoadProfile() async {
        isLoading = true

        do {
            // Call Use Case
            user = try await getUserProfileUseCase.execute(userId: currentUserId)
        } catch {
            errorMessage = error.localizedDescription
        }

        isLoading = false
    }
}

// 3. Use Case Executes Business Logic
final class GetUserProfileUseCase {
    func execute(userId: UUID) async throws -> User {
        // Validation
        guard userId != UUID() else {
            throw DomainError.invalidUserId
        }
        
        // Call Repository
        let user = try await repository.getUser(by: userId)
        
        // Business rule
        guard user.isActive else {
            throw DomainError.userInactive
        }
        
        return user
    }
}

// 4. Repository Fetches Data
final class UserRepositoryImpl: UserRepositoryProtocol {
    func getUser(by id: UUID) async throws -> User {
        // Check cache
        if let cached = try? await localDataSource.getUser(by: id) {
            return cached.toDomain()
        }
        
        // Fetch from API
        let dto = try await remoteDataSource.fetchUser(by: id)
        
        // Cache result
        try? await localDataSource.saveUser(dto)
        
        return dto.toDomain()
    }
}
```

---

## ✅ Presentation Layer Checklist

### Views
- [ ] Zero business logic
- [ ] All states handled (loading, error, empty, success)
- [ ] Accessibility labels provided (see [`ui-guidelines.md`](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Quality/ui-guidelines.md))
- [ ] Dark mode supported (see [`ui-guidelines.md`](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Quality/ui-guidelines.md))
- [ ] SwiftUI previews included
- [ ] Each section is its own `struct` view with narrow inputs

### ViewModels
- [ ] State is `private(set)`
- [ ] Dependencies injected via init
- [ ] Uses `@Observable`; `@MainActor` at class level in app targets, `nonisolated` with justified `@MainActor` in packages
- [ ] User actions prefixed with "on"
- [ ] Calls Use Cases (not Repositories directly)
- [ ] References no view types
- [ ] Logging via ARCLogger

### Navigation
- [ ] `NavigationStack` + `NavigationLink(value:)` + `navigationDestination` (new apps)
- [ ] Routes are `Hashable` values
- [ ] Navigation state creates no dependencies and is not a singleton
- [ ] Apps on ARCNavigation keep their `Router`; see [`mvvm-c.md`](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Architecture/mvvm-c.md)

---

## 🚫 Common Mistakes

### Mistake 1: Business Logic in View

```swift
// ❌ WRONG
struct RestaurantView: View {
    var body: some View {
        Button("Save") {
            if restaurant.rating > 4.0 && !restaurant.isFavorite {
                // Business logic in View!
                saveFavorite(restaurant)
            }
        }
    }
}

// ✅ RIGHT
struct RestaurantView: View {
    @State private var viewModel: RestaurantViewModel
    
    var body: some View {
        Button("Save") {
            viewModel.onTappedSave()  // ViewModel decides
        }
    }
}
```

### Mistake 2: ViewModel Knows About View

```swift
// ❌ WRONG
@Observable
final class BadViewModel {
    var destinationView: ProfileView?  // Never!
}

// ✅ RIGHT: the view declares the navigation with a value
NavigationLink(value: AppRoute.profile) {
    Label("Profile", systemImage: "person")
}
```

### Mistake 3: Public Mutable State

```swift
// ❌ WRONG
@Observable
final class BadViewModel {
    var isLoading: Bool = false  // Anyone can change!
}

// ✅ RIGHT
@MainActor
@Observable
final class GoodViewModel {
    private(set) var isLoading: Bool = false  // Only ViewModel changes
}
```

---

## 📚 Further Reading

- [SwiftUI Documentation](https://developer.apple.com/documentation/swiftui)
- [Observation Framework](https://developer.apple.com/documentation/observation)
- [`Architecture/mvvm-c.md`](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Architecture/mvvm-c.md) — navigation and composition root

---

**Remember**: Presentation is about **coordination**, not **computation**. Keep it simple, keep it clean. 🎨
