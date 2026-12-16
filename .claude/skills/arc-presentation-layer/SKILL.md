---
name: arc-presentation-layer
description: |
  Presentation layer patterns with SwiftUI Views, @MainActor @Observable
  ViewModels (presentation logic only, class-level @MainActor for app
  targets), LoadingState enum, and native SwiftUI navigation. Use when
  "creating SwiftUI views", "implementing ViewModels", "setting up
  navigation", "managing UI state", "handling user actions", "using
  @Previewable", or "implementing Liquid Glass effects".
user-invocable: true
metadata:
  author: ARC Labs Studio
  version: "3.0.0"
---

# ARC Labs Studio - Presentation Layer Patterns

## Instructions

### Presentation Layer Structure

```
Presentation/
├── Features/
│   └── UserProfile/
│       ├── View/
│       │   ├── UserProfileView.swift
│       │   └── ProfileHeaderView.swift
│       └── ViewModel/
│           └── UserProfileViewModel.swift
└── Shared/
    └── Components/
        └── LoadingView.swift
```

### View Structure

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

Each section is its own `struct` view with narrow inputs, in its own file. A `private var header: some View` shares the parent's invalidation boundary. The exception is a tiny fragment reused two or three times inside one `body`.

```swift
// ProfileHeader.swift
struct ProfileHeader: View {
    let user: User?

    var body: some View {
        VStack {
            AsyncImage(url: user?.avatarURL) { image in
                image.resizable().aspectRatio(contentMode: .fill)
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
```

### ViewModel Structure

A ViewModel holds presentation logic only: screen state, input checks for immediate feedback, shaping domain values for display, and calling Use Cases. Business rules live in Use Cases.

**In an app target**: declare `@MainActor @Observable final class` at class level (WWDC 2025-268 / 306 pattern — Apple recommends all app-module UI classes on the main actor).

**In a Swift package**: use `nonisolated` default and `@MainActor` only where justified (the API is inherently UI-bound).

```swift
import ARCLogger
import Foundation

@MainActor
@Observable
final class UserProfileViewModel {

    // MARK: Private Properties

    private(set) var user: User?
    private(set) var isLoading = false
    private(set) var errorMessage: String?

    private let getUserProfileUseCase: GetUserProfileUseCaseProtocol

    // MARK: Public Properties

    var memberSinceText: String {
        guard let user = user else { return "N/A" }
        return user.createdAt.formatted(date: .abbreviated, time: .omitted)
    }

    // MARK: Initialization

    init(getUserProfileUseCase: GetUserProfileUseCaseProtocol) {
        self.getUserProfileUseCase = getUserProfileUseCase
    }

    // MARK: Lifecycle

    func onAppear() async {
        await loadProfile()
    }

    // MARK: Public Functions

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
            errorMessage = "Failed to load profile"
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
        UserProfileViewModel(getUserProfileUseCase: MockGetUserProfileUseCase())
    }
}
#endif
```

### Loading State Enum

```swift
enum LoadingState<T: Equatable>: Equatable {
    case idle
    case loading
    case loaded(T)
    case error(String)
}

@Observable
final class ContentViewModel {
    private(set) var state: LoadingState<[Item]> = .idle

    var items: [Item] {
        if case .loaded(let items) = state { return items }
        return []
    }

    var isLoading: Bool {
        if case .loading = state { return true }
        return false
    }
}
```

### Navigation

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
- Navigation after an async result (save and go back): the ViewModel returns the outcome and the view navigates with `dismiss` or by appending to the path. The ViewModel never receives the navigation state type.
- Dependencies are created once at the app entry point (`AppDependencies`). The owner view creates its ViewModel from them.

### Data Flow

```
View -> ViewModel -> Use Case -> Repository
  |         |           |          |
  | User    | Calls     | Business | Data
  | Action  | execute() | Logic    | Access
  v         v           v          v
Button  onTapped()  UseCase.execute()  fetch()
```

### View Naming Conventions

- **Views**: `*View.swift` -> `UserProfileView`, `HomeView`
- **ViewModels**: `*ViewModel.swift` -> `UserProfileViewModel`
- **User actions**: `onTapped*`, `onChanged*`, `onAppear`
- **Private methods**: `load*`, `format*`, `validate*`

## View Best Practices

```swift
// Handle all states
var body: some View {
    Group {
        switch viewModel.state {
        case .idle: Text("Ready")
        case .loading: ProgressView("Loading...")
        case .loaded(let data): dataView(data)
        case .error(let message): ErrorView(message: message)
        }
    }
}

// Each section is its own struct view
ProfileHeader(user: viewModel.user)

// Use Button for interactions (accessibility)
Button("Add") { viewModel.onTappedAdd() }

// Don't use onTapGesture for buttons
// Image(systemName: "plus").onTapGesture { }  // BAD
```

## ViewModel Best Practices

```swift
// private(set) for mutable state
private(set) var isLoading = false

// Prefix user actions with "on"
func onTappedButton() { }
func onChangedText(_ text: String) { }

// Call Use Cases, not Repositories
let user = try await getUserUseCase.execute()

// Don't reference Views
// var destinationView: ProfileView?  // NEVER

// Don't contain business logic
// if rating > 4.0 && price < 50 { }  // Move to Use Case
```

## iOS 26+ Patterns (Liquid Glass)

### Liquid Glass Materials (iOS 26+)

```swift
import SwiftUI

struct ProfileCardView: View {
    var body: some View {
        VStack {
            Image(systemName: "person.circle.fill")
                .font(.largeTitle)
            Text("John Doe")
                .font(.headline)
        }
        .padding()
        .glassEffect()  // iOS 26+ Liquid Glass effect
    }
}

// Backward compatible version
struct ProfileCardView: View {
    var body: some View {
        VStack {
            Image(systemName: "person.circle.fill")
                .font(.largeTitle)
            Text("John Doe")
                .font(.headline)
        }
        .padding()
        .background {
            if #available(iOS 26, *) {
                Color.clear.glassEffect()
            } else {
                RoundedRectangle(cornerRadius: 12)
                    .fill(.ultraThinMaterial)
            }
        }
    }
}
```

## SwiftUI Previews

### @Previewable Macro (iOS 18+)

```swift
// Modern approach with @Previewable
#Preview {
    @Previewable @State var isEnabled = true
    Toggle("Enable Feature", isOn: $isEnabled)
}

// Preview with ViewModel
#Preview("Profile Loaded") {
    @Previewable @State var viewModel = UserProfileViewModel.mock
    UserProfileView(viewModel: viewModel)
}

// Multiple preview states
#Preview("Dark Mode") {
    UserProfileView(viewModel: .mock)
        .preferredColorScheme(.dark)
}

#Preview("Large Text") {
    UserProfileView(viewModel: .mock)
        .dynamicTypeSize(.xxxLarge)
}
```

## References

For complete patterns:
- **@references/presentation.md** - Complete Presentation layer guide

## Examples

### Creating a new feature screen
User says: "Create a restaurant detail screen"

1. Create `RestaurantDetailView` with proper MARK sections
2. Create `RestaurantDetailViewModel` with `@MainActor @Observable final class` (app target pattern)
3. Add the route case to the `Hashable` route enum and map it in `navigationDestination`
4. Create each section as its own `struct` view, one per file
5. Add a preview fed from centralized sample data
6. Result: Complete feature with View, ViewModel, route, and preview

### Setting up navigation for a tab-based app
User says: "Set up tab navigation"

1. Create a `TabView` with one `Tab` per section
2. Give each tab its own `NavigationStack`
3. Define a `Hashable` route enum per stack and map it with `navigationDestination(for:)`
4. Push with `NavigationLink(value:)`
5. Result: Native, type-safe navigation

## Related Skills

| If you need...                    | Use                                     |
|-----------------------------------|-----------------------------------------|
| Architecture patterns             | `/arc-swift-architecture`               |
| Testing ViewModels                | `/arc-tdd-patterns`                     |
| UI/Accessibility guidelines       | `/arc-quality-standards`                |
| Data layer implementation         | `/arc-data-layer`                       |
| Advanced iOS 26 Liquid Glass      | `axiom-liquid-glass`, `axiom-swiftui-26-ref` |
| SwiftUI general patterns          | `swiftui-expert-skill`                  |
| Swift Concurrency in ViewModels   | `swift-concurrency`                     |
