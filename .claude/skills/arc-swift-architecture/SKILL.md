---
name: arc-swift-architecture
description: |
  Swift architecture patterns covering Clean Architecture (Presentation,
  Domain, Data layers), MVVM+C with native SwiftUI navigation, SOLID
  principles, Protocol-Oriented Design, and dependency injection. Use when
  "designing a feature", "setting up layers", "implementing MVVM+C",
  "creating Use Cases", "reviewing architecture", or "resolving dependency
  issues between layers".
user-invocable: true
metadata:
  author: ARC Labs Studio
  version: "3.0.0"
---

# ARC Labs Studio - Swift Architecture Patterns

## Instructions

### Clean Architecture - Three Layers

```
┌─────────────────────────────────────────────┐
│        PRESENTATION LAYER                    │
│   SwiftUI Views • ViewModels • Routers      │
│   (User Interface & Navigation)             │
├─────────────────────────────────────────────┤
│             DOMAIN LAYER                     │
│   Entities • Use Cases • Protocols          │
│   (Business Logic & Rules)                  │
├─────────────────────────────────────────────┤
│              DATA LAYER                      │
│   Repositories • Data Sources • DTOs        │
│   (Data Access & External Services)         │
└─────────────────────────────────────────────┘

▲ DEPENDENCY RULE: Dependencies flow INWARD only ▲
```

**Key Principle**: Inner layers NEVER depend on outer layers.
- Presentation can depend on Domain
- Domain NEVER depends on Presentation or Data
- Data can depend on Domain (implements protocols)

### Layer Structure

```
Sources/
├── Presentation/
│   ├── Features/
│   │   └── [FeatureName]/
│   │       ├── View/           # SwiftUI Views (*View.swift)
│   │       ├── ViewModel/      # ViewModels (*ViewModel.swift)
│   │       └── Router/         # Routers (*Router.swift)
│   └── Shared/                 # Reusable UI components
│
├── Domain/
│   ├── Entities/              # Core business objects
│   ├── UseCases/              # Business logic (*UseCase.swift)
│   └── Repositories/          # Protocol definitions only
│
└── Data/
    ├── Repositories/          # Protocol implementations
    ├── DataSources/           # API clients, Database managers
    └── Models/                # DTOs, API responses
```

### MVVM+C Pattern

New apps use native SwiftUI navigation. Existing apps keep ARCNavigation and do not migrate. A new app with very complex navigation may adopt ARCNavigation when that is agreed with the user at planning time. Both paths: `Architecture/mvvm-c.md`.

```swift
// A route is a Hashable value. It builds no views.
enum AppRoute: Hashable {
    case profile(userID: User.ID)
    case settings
}

// The view that owns the NavigationStack maps routes to destinations.
struct UserListView: View {
    let dependencies: AppDependencies
    @State private var viewModel: UserListViewModel

    init(dependencies: AppDependencies) {
        self.dependencies = dependencies
        _viewModel = State(initialValue: UserListViewModel(getUsersUseCase: dependencies.getUsersUseCase))
    }

    var body: some View {
        NavigationStack {
            List(viewModel.users) { user in
                NavigationLink(user.name, value: AppRoute.profile(userID: user.id))
            }
            .navigationDestination(for: AppRoute.self) { route in
                switch route {
                case let .profile(userID):
                    ProfileView(userID: userID, dependencies: dependencies)
                case .settings:
                    SettingsView()
                }
            }
            .task { await viewModel.loadUsers() }
        }
    }
}
```

- Never `NavigationView`.
- Navigation state lives in its own `@Observable @MainActor` type only when deep links or state restoration need it: one per scene, state only, never a singleton.
- Navigation state never creates dependencies and never builds views.
- Dependencies are created once at the app entry point (`AppDependencies`). The owner view creates its ViewModel from them.

```swift
// ViewModel (Presentation Layer - presentation logic only, NO business rules)
// In an app target: @MainActor at class level (WWDC 2025-268 / 306 pattern)
@MainActor
@Observable
final class UserListViewModel {
    private(set) var users: [User] = []
    private(set) var isLoading = false

    private let getUsersUseCase: GetUsersUseCaseProtocol

    init(getUsersUseCase: GetUsersUseCaseProtocol) {
        self.getUsersUseCase = getUsersUseCase
    }

    func loadUsers() async {
        isLoading = true
        users = (try? await getUsersUseCase.execute()) ?? []
        isLoading = false
    }
}

// Use Case Protocol (Domain Layer)
protocol GetUsersUseCaseProtocol: Sendable {
    func execute() async throws -> [User]
}

// Use Case (Domain Layer - business rules live here)
final class GetUsersUseCase: GetUsersUseCaseProtocol, Sendable {
    private let repository: UserRepositoryProtocol

    init(repository: UserRepositoryProtocol) {
        self.repository = repository
    }

    func execute() async throws -> [User] {
        let users = try await repository.getUsers()
        return users.filter { $0.isActive }  // Business rule
    }
}

// Entity (Domain Layer - pure business object)
struct User: Identifiable, Equatable, Sendable {
    let id: UUID
    let name: String
    let email: String
    let isActive: Bool
}

// Repository Protocol (Domain Layer)
protocol UserRepositoryProtocol: Sendable {
    func getUsers() async throws -> [User]
}

// Repository Implementation (Data Layer)
final class UserRepositoryImpl: UserRepositoryProtocol {
    private let remoteDataSource: UserRemoteDataSourceProtocol

    func getUsers() async throws -> [User] {
        let dtos = try await remoteDataSource.fetchUsers()
        return dtos.map { $0.toDomain() }
    }
}
```

### Use Case Patterns

**Single-responsibility** (default):
```swift
protocol GetUsersUseCaseProtocol: Sendable {
    func execute() async throws -> [User]
}
```

**Grouped Use Case** (when actions share dependencies and are semantically related):
```swift
protocol UserFavoritesUseCaseProtocol: Sendable {
    func execute(_ action: UserFavoritesAction) async throws
}

enum UserFavoritesAction: Sendable {
    case add(restaurantID: UUID)
    case remove(restaurantID: UUID)
    case check(restaurantID: UUID)
}
```

Use grouped Use Cases ONLY when:
- Actions share the same dependencies (same repositories)
- Actions are semantically related (CRUD on the same resource)
- Splitting would create near-duplicate classes with identical dependencies

**Testing rule**: Every UseCase MUST have corresponding unit tests using Swift Testing.

### Concurrency Guidelines (`@MainActor`)

ARC Labs follows the progressive concurrency path from WWDC 2025-268 *"Embracing Swift concurrency"* and the ViewModel patterns in WWDC 2025-306 *"Optimize SwiftUI performance with Instruments"*.

**In an app target:**
1. Declare ViewModels as **`@MainActor @Observable final class`** — Apple's recommended pattern for app modules (WWDC 2025-306 Landmarks sample).
2. **Never** apply `@MainActor` to Use Cases or Repository implementations — they are Domain/Data layer and must stay actor-agnostic.
3. Move work off the main thread with `@concurrent` on a method, `actor` types for subsystems, or `nonisolated` for stateless helpers.

**In a Swift package:**
1. Default to `nonisolated` — package consumers may call from any actor.
2. Use `@MainActor` only when justified (SwiftUI navigation primitives, SwiftData `@Model` constraint, UI-bound APIs).
3. Never apply blanket `@MainActor` to a class that can be `nonisolated` or an `actor`.

```swift
// ✅ App ViewModel — class-level @MainActor (WWDC 2025-306 pattern)
@MainActor
@Observable
final class UserListViewModel {
    private(set) var users: [User] = []
    private let getUsersUseCase: GetUsersUseCaseProtocol

    func loadUsers() async {
        users = (try? await getUsersUseCase.execute()) ?? []
    }
}

// ✅ Use Case — always actor-agnostic, NEVER @MainActor
final class GetUsersUseCase: GetUsersUseCaseProtocol, Sendable {
    func execute() async throws -> [User] { /* ... */ }
}

// ❌ Package class forced to main actor — wrong for reusable code
// @MainActor public final class ARCNetworkClient { }
```

### Swift Design Principles

ARC Labs expresses design through six Swift-native principles (see `@references/swift-design-principles.md`):

1. **Value Semantics by Default**: Structs first; classes only when identity or inheritance is needed
2. **Protocol-Driven Abstraction**: Protocols are the primary abstraction — not abstract base classes
3. **Composition Over Inheritance**: Protocol extensions + struct composition replace class hierarchies
4. **Well-Defined Ownership**: Every piece of state has one explicit owner; `private(set)` enforces this
5. **Structured Concurrency**: `async/await` + actors + TaskGroup; no manual `DispatchQueue`
6. **Compile-Time Correctness**: Zero warnings, no force unwraps, no `@unchecked Sendable`

SOLID remains a useful reference: S is reinforced by Clean Architecture; O and L are transformed (protocols replace inheritance); I dissolves (Swift protocols are focused by design); D is preserved (protocol injection).

### Dependency Injection Pattern

```swift
// Composition Root (App level)
@MainActor
final class AppDependencies {
    func makeUserListView() -> UserListView {
        let repository = RemoteUserRepository()
        let useCase = GetUsersUseCase(repository: repository)
        let viewModel = UserListViewModel(getUsersUseCase: useCase)
        return UserListView(viewModel: viewModel)
    }
}
```

### When Singletons Are Appropriate

Use singletons ONLY for truly global, unique resources (hardware, config, analytics).
**Always wrap with protocols for testability:**
```swift
protocol LocationServiceProtocol: Sendable {
    func getCurrentLocation() async throws -> Location
}

final class LocationService: LocationServiceProtocol {
    static let shared = LocationService()
    private init() {}
    func getCurrentLocation() async throws -> Location { /* ... */ }
}
```

## References

For complete patterns, examples, and guidelines:

- **@references/swift-design-principles.md** - ARC Labs foundational design principles (value semantics, POP, composition, ownership, concurrency, compile-time correctness)
- **@references/clean-architecture.md** - Complete Clean Architecture guide with examples
- **@references/mvvm-c.md** - MVVM+Coordinator pattern implementation details
- **@references/solid-principles.md** - SOLID principles applied to Swift (read via swift-design-principles.md lens)
- **@references/protocol-oriented.md** - Protocol-Oriented Programming best practices
- **@references/singletons.md** - When and how to use singletons safely
- **@references/domain.md** - Domain layer: Entities, Use Cases, Repository Protocols

## Common Mistakes

- Business rules in Views or ViewModels (move to Use Cases)
- ViewModels depending on concrete Repository implementations
- Domain layer importing UIKit or SwiftUI
- Data layer containing business logic
- Massive ViewModels doing everything
- Global singletons without protocol abstraction
- `NavigationView`, `Router.shared`, or a coordinator that builds views or creates dependencies
- ARCNavigation in a new app without that decision in the plan
- Reverse dependencies (Domain importing Presentation/Data)
- Blanket `@MainActor` on package classes that could be `nonisolated` or an `actor` (app-target ViewModels are `@MainActor` at class level)
- `@MainActor` on Use Cases or Repository implementations
- Private methods inside type body (use `private extension` instead)

## Examples

### Designing a new feature module
User says: "Design the architecture for a restaurant search feature"

1. Create Domain layer: `SearchRestaurantsUseCase`, `Restaurant` entity, `RestaurantRepositoryProtocol`
2. Create Data layer: `RestaurantRepositoryImpl`, `RestaurantDTO`, `RestaurantRemoteDataSource`
3. Create Presentation: `SearchView`, `SearchViewModel` with `@Observable`
4. Wire up via `AppDependencies` composition root
5. Result: Complete feature with Clean Architecture layers and DI

### Reviewing code for architectural compliance
User says: "Review this ViewModel for architecture issues"

1. Check for business logic (filtering, validation) — should be in UseCase
2. Check `@MainActor` usage — class level in app targets; `nonisolated` with justified `@MainActor` in packages
3. Check dependencies — protocols, not concrete types
4. Check private methods — must be in `private extension`
5. Result: List of violations with recommended fixes

## Related Skills

| If you need...              | Use                       |
|-----------------------------|---------------------------|
| Data layer implementation   | `/arc-data-layer`         |
| Presentation layer patterns | `/arc-presentation-layer` |
| Testing patterns            | `/arc-tdd-patterns`       |
| Code quality standards      | `/arc-quality-standards`  |
