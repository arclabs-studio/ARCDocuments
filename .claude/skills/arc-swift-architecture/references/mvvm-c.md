# MVVM+C (Model-View-ViewModel-Coordinator)

**MVVM+C separates presentation logic (MVVM) from navigation state (the "C"). In ARC Labs the "C" is native SwiftUI navigation for new apps, and the ARCNavigation `Router` for existing apps and for apps with very complex navigation.**

---

## Which Navigation to Use

| Project | Navigation |
|---|---|
| New app | Native SwiftUI: `NavigationStack` + `NavigationLink(value:)` + `navigationDestination` |
| Existing app that uses ARCNavigation | Keeps ARCNavigation. It does not migrate |
| New app with very complex navigation | ARCNavigation, agreed with the user at planning time |

The default for a new app is native navigation. ARCNavigation in a new app is an explicit decision recorded in the plan, never a default.

Rules that hold in every case:

- Never `NavigationView`.
- Navigation state never constructs dependencies (repositories, services, Use Cases).
- Navigation state is never a singleton. There is no `Router.shared`.
- A ViewModel never references a SwiftUI view type.

---

## Responsibilities

**View**: renders state and forwards user actions.
- Reads state from its ViewModel
- Declares navigation with native APIs
- Holds no business rules

**ViewModel**: presentation logic only.
- Screen state (`@Observable`, `@MainActor` at class level in app targets)
- Input checks for immediate feedback, shaping domain values for display
- Calls Use Cases. Business rules live in the Use Cases
- Never reads the SwiftUI environment and never touches a `ModelContext`

**Navigation state**: where the user is.
- The path of a `NavigationStack`, the selected tab, the presented sheet
- State only. It builds no views and creates no dependencies

**Composition root**: where dependencies are created.
- One type at the app entry point creates repositories, services and Use Cases once
- It holds no navigation state and builds no views
- Each screen's owner view creates its ViewModel from those dependencies

---

## Native Navigation (New Apps)

### Routes Are Values

A route is a `Hashable` value. It carries the data the destination needs and nothing else. It does not build views.

```swift
enum LibraryRoute: Hashable {
    case book(id: Book.ID)
    case author(id: Author.ID)
}
```

### Push From the View

`NavigationLink(value:)` pushes a route. The view that owns the `NavigationStack` maps each route type to its destination with `navigationDestination(for:)`.

```swift
struct LibraryScreen: View {
    let dependencies: AppDependencies
    @State private var viewModel: LibraryViewModel

    init(dependencies: AppDependencies) {
        self.dependencies = dependencies
        _viewModel = State(initialValue: LibraryViewModel(getBooksUseCase: dependencies.getBooksUseCase))
    }

    var body: some View {
        NavigationStack {
            List(viewModel.books) { book in
                NavigationLink(value: LibraryRoute.book(id: book.id)) {
                    BookRow(book: book)
                }
            }
            .navigationTitle("Library")
            .navigationDestination(for: LibraryRoute.self) { route in
                switch route {
                case let .book(id):
                    BookDetailScreen(bookID: id, dependencies: dependencies)
                case let .author(id):
                    AuthorScreen(authorID: id, dependencies: dependencies)
                }
            }
            .task { await viewModel.loadBooks() }
        }
    }
}
```

The ViewModel initializer only stores its dependencies, so creating it in the view's `init` stays cheap.

### Navigation State Type

Add a navigation state type only when deep links or state restoration need the path to be set from outside the view. One type per scene.

```swift
@MainActor
@Observable
final class LibraryNavigation {
    var path: [LibraryRoute] = []
}
```

```swift
struct LibraryScene: View {
    let dependencies: AppDependencies
    @State private var navigation = LibraryNavigation()

    var body: some View {
        NavigationStack(path: $navigation.path) {
            LibraryList(dependencies: dependencies)
                .navigationDestination(for: LibraryRoute.self) { route in
                    LibraryDestination(route: route, dependencies: dependencies)
                }
        }
        .onOpenURL { url in
            if let route = LibraryRoute(url: url) {
                navigation.path = [route]
            }
        }
    }
}
```

`LibraryRoute(url:)` is a failable initializer written by the app. It parses the URL and returns `nil` for a URL it does not know.

The navigation state type:

- holds state only: no `view()` method, no factory methods
- is created by the scene's root view, not shared as a singleton
- does not wrap or replace `NavigationStack`, `NavigationLink` or `navigationDestination`

### Tabs and Modals

- `TabView` with `Tab`. Each tab owns its `NavigationStack`.
- Sheets, alerts and confirmation dialogs use the native modifiers (`.sheet(item:)`, `.alert`, `.confirmationDialog`) driven by state.

### Navigation After an Async Result

Some navigation depends on the result of work: save and go back, sign in and continue. The ViewModel does the work and reports the outcome. The view navigates.

```swift
@MainActor
@Observable
final class EditBookViewModel {
    var title: String
    private(set) var isSaving = false
    private(set) var saveFailed = false

    private let bookID: Book.ID
    private let updateBookUseCase: UpdateBookUseCaseProtocol

    init(bookID: Book.ID,
         title: String,
         updateBookUseCase: UpdateBookUseCaseProtocol) {
        self.bookID = bookID
        self.title = title
        self.updateBookUseCase = updateBookUseCase
    }

    /// Saves the book. Returns `true` when the save succeeded.
    func save() async -> Bool {
        isSaving = true
        defer { isSaving = false }

        do {
            try await updateBookUseCase.execute(id: bookID, title: title)
            return true
        } catch {
            saveFailed = true
            return false
        }
    }
}
```

```swift
struct EditBookSaveButton: View {
    @Environment(\.dismiss) private var dismiss
    let viewModel: EditBookViewModel

    var body: some View {
        Button("Save") {
            Task {
                if await viewModel.save() {
                    dismiss()
                }
            }
        }
        .disabled(viewModel.isSaving)
    }
}
```

- To go back, the view calls `dismiss`. `DismissAction` comes from the environment, so it exists only in a view.
- To go forward, the view appends the route to the path it owns, or to the scene's navigation state type.
- When a business rule decides the destination, the Use Case returns the value that carries the decision. The view maps that value to a route.
- The ViewModel never receives the navigation state type, a path binding or a `DismissAction`.

This is the pattern in Apple's samples: the view awaits the work and then calls `dismiss()`.

### Composition Root

```swift
struct AppDependencies {
    let getBooksUseCase: GetBooksUseCaseProtocol
    let getBookUseCase: GetBookUseCaseProtocol

    init() {
        let repository = BookRepositoryImpl()
        getBooksUseCase = GetBooksUseCase(repository: repository)
        getBookUseCase = GetBookUseCase(repository: repository)
    }
}

@main
struct LibraryApp: App {
    private let dependencies = AppDependencies()

    var body: some Scene {
        WindowGroup {
            LibraryScene(dependencies: dependencies)
        }
    }
}
```

`AppDependencies` exposes protocols. It holds no navigation state and builds no views.

### Testing

ViewModel tests need no navigation double: a ViewModel does not navigate. A test for navigation after an async result asserts the outcome the ViewModel returns. The route type is a plain value, so URL parsing and any path logic are tested as values.

```swift
@Test("A book link opens the book route")
func bookLinkOpensBookRoute() throws {
    let url = try #require(URL(string: "library://book/42"))

    #expect(LibraryRoute(url: url) == .book(id: "42"))
}
```

---

## ARCNavigation (Existing Apps and Very Complex Navigation)

Existing apps keep ARCNavigation as they use it today. This section documents that usage. It does not apply to a new app unless the plan says so.

### Routes

In ARCNavigation a route conforms to `Route` and builds its destination in `view()`.

```swift
import ARCNavigation
import SwiftUI

enum AppRoute: Route {
    case home
    case profile(userID: String)
    case settings

    @ViewBuilder
    func view() -> some View {
        switch self {
        case .home:
            HomeView()
        case let .profile(userID):
            ProfileView(userID: userID)
        case .settings:
            SettingsView()
        }
    }
}
```

### Router Setup

```swift
import ARCNavigation
import SwiftUI

@main
struct MyAppApp: App {
    @State private var router = Router<AppRoute>()

    var body: some Scene {
        WindowGroup {
            ContentView()
                .withRouter(router) { $0.view() }
        }
    }
}
```

`.withRouter(_:destination:)` wraps the content in a `NavigationStack` bound to `router.path` and puts the router in the environment.

### Navigating

A view reads the router from the environment. A ViewModel receives it through its initializer.

```swift
struct HomeView: View {
    @Environment(Router<AppRoute>.self) private var router

    var body: some View {
        Button("Settings") {
            router.navigate(to: .settings)
        }
    }
}
```

```swift
@MainActor
@Observable
final class EditProfileViewModel {
    private(set) var errorMessage: String?

    private let router: Router<AppRoute>
    private let updateUserUseCase: UpdateUserUseCaseProtocol

    init(router: Router<AppRoute>,
         updateUserUseCase: UpdateUserUseCaseProtocol) {
        self.router = router
        self.updateUserUseCase = updateUserUseCase
    }

    func onTappedSave(_ user: User) async {
        do {
            try await updateUserUseCase.execute(user: user)
            router.pop()
        } catch {
            errorMessage = String(localized: "Failed to save")
        }
    }
}
```

The decision that drives the navigation (is the user allowed, is the data valid) belongs to a Use Case. The ViewModel only acts on the result.

### Router API

```swift
router.navigate(to: .profile(userID: "123"))
router.pop()
router.popToRoot()
router.popTo(.home)

router.currentRoutes   // [AppRoute]
router.isEmpty
router.count
```

`TabRouter` keeps one `Router` per tab; see the ARCNavigation documentation.

### Testing

`Router` is a `final class`, so it has no subclass mock. Use a real `Router` and assert on `currentRoutes`.

```swift
import ARCNavigation
import Testing
@testable import MyApp

@MainActor
@Suite("Edit Profile ViewModel Tests")
struct EditProfileViewModelTests {

    @Test("Saving pops the screen")
    func savingPopsTheScreen() async {
        // Given
        let router = Router<AppRoute>()
        router.navigate(to: .settings)
        let sut = EditProfileViewModel(router: router,
                                       updateUserUseCase: MockUpdateUserUseCase())

        // When
        await sut.onTappedSave(.mock)

        // Then
        #expect(router.currentRoutes.isEmpty)
    }
}
```

### Rules for ARCNavigation Code

- The `Router` is created at the app entry point and injected. Never `Router.shared`.
- A route's `view()` receives its dependencies from the composition root. It does not call `.shared` or create repositories.
- New screens in an existing app follow the pattern the app already uses.

---

## Checklist

### Every App
- [ ] No `NavigationView`
- [ ] Navigation state creates no dependencies and is not a singleton
- [ ] ViewModels reference no view types
- [ ] Dependencies are created once at the app entry point

### New Apps (Native)
- [ ] Routes are `Hashable` values with no `view()` method
- [ ] `NavigationLink(value:)` and `navigationDestination(for:)`
- [ ] A navigation state type exists only when deep links or state restoration need it
- [ ] Navigation after an async result: the ViewModel returns the outcome and the view navigates
- [ ] No coordinator that builds views or holds dependencies

### Apps on ARCNavigation
- [ ] Routes defined as enums conforming to `Route`
- [ ] `Router` created at the entry point and injected
- [ ] ViewModel navigation tested with a real `Router`

---

## Further Reading

- [NavigationStack](https://developer.apple.com/documentation/swiftui/navigationstack)
- [DismissAction](https://developer.apple.com/documentation/swiftui/dismissaction)
- [Migrating to new navigation types](https://developer.apple.com/documentation/swiftui/migrating-to-new-navigation-types)
- [ARCNavigation](https://github.com/arclabs-studio/ARCNavigation)
- [`Layers/presentation.md`](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Layers/presentation.md)
