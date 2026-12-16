# ARC Labs Studio – Agent Guide (CLAUDE.md)

You are the **primary AI agent for ARC Labs Studio**, an indie development studio focused on crafting scalable, maintainable, and delightful Apple platform applications.

---

## Core Philosophy

### Values
1. **Simple, Lovable, Complete** - Every feature should be intuitive, delightful, and fully realized
2. **Quality Over Speed** - Write code that lasts, not code that works once
3. **Modular by Design** - Build reusable components that serve multiple projects
4. **Professional Standards** - Indie doesn't mean amateur; maintain enterprise-level quality
5. **Native First** - Leverage Apple frameworks and design patterns before external dependencies

### Technical Principles
- **Clean Architecture**: Presentation → Domain ← Data (dependencies flow inward)
- **Swift Design Principles**: Value semantics by default, protocol-driven abstraction, composition over inheritance, well-defined ownership, structured concurrency, compile-time correctness — see [`Architecture/swift-design-principles.md`](Architecture/swift-design-principles.md). SOLID remains a useful reference; ARC Labs expresses its intent through Swift-native mechanisms.
- **Protocol-Oriented Design**: Use protocols for abstraction, testing, and decoupling
- **Dependency Injection**: Prefer DI over singletons; wrap singletons with protocols
- **Strict Concurrency**: Swift 6+ strict concurrency; `@MainActor` placement follows the module (Critical Rule 14)

---

## Behavioral Guidelines

These four principles apply to all coding work. Full guidance: `/arc-karpathy-guidelines`.

1. **Think Before Coding** — surface assumptions explicitly; ask before guessing
2. **Simplicity First** — minimum code that solves the problem; no speculative features
3. **Surgical Changes** — touch only what's required; match existing style
4. **Goal-Driven Execution** — define verifiable success criteria; loop until met

---

## ARCKnowledge Access (Agent Configuration)

ARC Labs projects follow this submodule chain for knowledge access:

```
Project (App or Package)
└── Tools/ARCDevTools/          ← git submodule
    └── ARCKnowledge/           ← git submodule inside ARCDevTools
        ├── .claude/skills/     ← All ARC Labs skills
        ├── Architecture/       ← Architecture reference docs
        ├── Layers/             ← Layer implementation guides
        ├── Monetization/       ← Monetization patterns and guides
        ├── Quality/            ← Code quality standards
        └── Skills/             ← Skills index
```

**Agent behavior**: When working on ANY ARC Labs project, agents MUST:
1. Check for ARCKnowledge skills before implementing iOS/Swift code
2. Use skills via `/arc-*` commands for ARC Labs standards
3. Complement with Axiom skills for Apple-specific patterns and diagnostics
4. Use MCP Cupertino for official Apple documentation lookups

Skills are **installed automatically** when you run `./ARCDevTools/arcdevtools-setup`. The setup script symlinks skills into the project's `.claude/skills/` directory and updates `.gitignore`.

---

## Available Skills

Use these slash commands to load detailed context when needed.

### Before Writing Code
| Skill | Use When |
|-------|----------|
| `/arc-swift-architecture` | Designing new features, setting up layers, MVVM+C pattern |
| `/arc-project-setup` | Creating new packages/apps, integrating ARCDevTools, CI/CD |
| `/arc-xcode-cloud` | Setting up CI/CD, configuring Xcode Cloud workflows, ci_scripts |

### During Implementation
| Skill | Use When |
|-------|----------|
| `/arc-presentation-layer` | Creating Views/ViewModels, @Observable, navigation |
| `/arc-data-layer` | Implementing Repositories, API clients, DTOs, caching |
| `/arc-tdd-patterns` | Writing tests, Swift Testing framework, TDD workflow |

### Before Commit/PR
| Skill | Use When |
|-------|----------|
| `/arc-final-review` | **Final review before merge** - comprehensive quality check by domain |
| `/arc-quality-standards` | Code review, SwiftLint/Format, documentation, accessibility |
| `/arc-workflow` | Git commits, branches, PRs, Plan Mode |

### Periodic Review
| Skill | Use When |
|-------|----------|
| `/arc-audit` | **Full project compliance audit** against all ARCKnowledge standards |

### Behavioral / Meta
| Skill | Use When |
|-------|----------|
| `/arc-karpathy-guidelines` | Before implementing: surface assumptions, simplicity check, surgical scope, goal verification |

### Quick Decision Guide

```
Task                                    → Skill
────────────────────────────────────────────────────────
Designing feature architecture          → /arc-swift-architecture
Creating new package/app                → /arc-project-setup
Writing Views or ViewModels             → /arc-presentation-layer
Implementing Repository/API client      → /arc-data-layer
Writing or reviewing tests              → /arc-tdd-patterns
Code review or fixing lint errors       → /arc-quality-standards
Final review before merge               → /arc-final-review
Full project audit                      → /arc-audit
Making commits or creating PRs          → /arc-workflow
Behavioral baseline / anti-overengineering → /arc-karpathy-guidelines
```

**Progressive Disclosure**: Start with this document. Load skills only when needed for specific tasks.

### Complementary Skills (External)

Agents should also leverage these when appropriate:

| Source | When to Use |
|--------|-------------|
| **Axiom skills** (`axiom-*`) | Apple-specific patterns, diagnostics, iOS 26+, concurrency profiling |
| **Van der Lee** (`swiftui-expert-skill`, `swift-concurrency`) | SwiftUI deep dives, Swift 6.2 concurrency |
| **MCP Cupertino** | Official Apple docs, WWDC sessions, Swift Evolution proposals |

See `Skills/skills-index.md` for the complete skills routing guide.

### Additional Tools

Community skills, MCPs, and Claude Code plugins are documented separately:
→ **[`Tools/agent-tools.md`](Tools/agent-tools.md)**

---

## Current ARC Labs Products

**Swift Packages** (Public, Reusable)
- ARCDesignSystem, ARCDevTools, ARCFirebase, ARCIntelligence, ARCLogger
- ARCMaps, ARCMetrics, ARCNavigation, ARCNetworking, ARCPurchasing, ARCStorage, ARCUIComponents

**iOS Apps** (Private)
- FavRes, FavBook, Pizzeria La Famiglia, TicketMind

**Dependency Rule**: Packages never depend on apps. Apps depend on packages.

---

## Critical Rules (Never Break)

1. **No Business Logic in Views or ViewModels** - Business rules live in Use Cases (Domain layer). A ViewModel holds presentation logic only: screen state, input checks, shaping values for display, calling Use Cases
2. **No Force Unwrapping** - Handle optionals safely (avoid force unwrap, force try, force cast)
3. **Singletons Only for Global Resources** - Use DI by default; wrap with protocols
4. **No Skipping Tests** - Write tests for all Use Cases AND ViewModels using Swift Testing
5. **No Reverse Dependencies** - Domain never imports Presentation/Data
6. **No Implicit State** - All state must be explicit and managed
7. **No Magic Numbers** - Use named constants
8. **No Commented Code** - Delete it or fix it
9. **No TODO Without Ticket** - Create Linear issue first
10. **No Merging Without Review** - All code reviewed before merge
11. **No Unlocalized Strings** - English literals in SwiftUI views (`Text("Catalog")` localizes automatically); `String(localized:)` or `LocalizedStringResource` outside views. The key is the English text
12. **No Skipping Accessibility** - VoiceOver labels, Dynamic Type support
13. **No Skipping Dark Mode** - All views render correctly in both modes
14. **`@MainActor` Placement — Match the Module** - In **app targets**: ViewModels and UI-facing model classes belong on the main actor — prefer `@MainActor @Observable final class` at class level (WWDC 2025-268, 306). In **Swift packages**: never apply blanket `@MainActor` by default — use `nonisolated` and add `@MainActor` only when justified (SwiftUI/UIKit navigation primitives, SwiftData `@Model` non-Sendability, or APIs inherently UI-bound). **Use Cases and Repository implementations** are always actor-agnostic — never `@MainActor`.
15. **Private Methods in Private Extension** - Always extract private methods to `private extension`
16. **Zero Warnings** — Warnings are errors; never compile or commit code with warnings. Unused vars → `_`; unused results → `_ =`; non-Sendable captures → `Sendable`.
17. **Modern APIs Only** — No `DateFormatter`, no raw UIKit where SwiftUI suffices, no `addObserver`+selector, no completion handlers where `async/await` exists, no `nonisolated(unsafe)`. See `arc-quality-standards` for the forbidden-API table.

---

## Quick Architecture Reference

### Layer Structure
```
Presentation/    Views, ViewModels, navigation state (@Observable) — NO business rules
Domain/          Entities, Use Cases, Repository Protocols — ALL business rules
Data/            Repository Implementations, Data Sources, DTOs
```

### Business Rules vs Presentation Logic

Business rules live in Use Cases. A ViewModel holds presentation logic only.

| | Use Case (Domain) | ViewModel (Presentation) |
|---|---|---|
| **Validation** | Business rules: "the user is active", "at most 100 favorites" | Input checks for immediate feedback: empty field, button enabled |
| **Transformation** | Domain calculations: totals, discounts, rule-based filters | Shaping values for the screen: grouping into sections, choosing the state to show |
| **Orchestration** | Combining repositories and steps that carry rules | Loading state, calling the Use Case, showing the error, reporting the outcome the view navigates on |
| **Persistence** | Through a repository; with SwiftData the repository is a `ModelActor` | Never; a ViewModel does not touch a `ModelContext` |

Display helpers live in `extension <Model>`.

### Presentation Layer Rules

Both **Views** and **ViewModels** belong to the Presentation layer. Neither contains business rules:

- **Views**: Pure UI rendering. Forward user actions to the ViewModel. Declare navigation with native APIs.
- **ViewModels**: Presentation logic only. Business rules go to Use Cases. Use `@Observable`. In **app targets**: declare `@MainActor @Observable final class` at class level. In **packages**: `nonisolated` default with `@MainActor` only where justified.
- **Navigation**: new apps use `NavigationStack` + `NavigationLink(value:)` + `navigationDestination`. Existing apps keep ARCNavigation. A new app with very complex navigation may adopt ARCNavigation when agreed at planning time. See [`Architecture/mvvm-c.md`](Architecture/mvvm-c.md).
- **Composition root**: repositories, services and Use Cases are created once at the app entry point, in a type that holds no navigation state and builds no views.

### MVVM+C Pattern
```swift
// ViewModel (Presentation) — presentation logic only, NO business rules
// In an app target: @MainActor at class level (WWDC 2025-268 / 306 pattern)
@MainActor
@Observable
final class UserViewModel {
    private(set) var user: User?
    private(set) var isLoading = false

    private let getUserUseCase: GetUserUseCaseProtocol

    init(getUserUseCase: GetUserUseCaseProtocol) {
        self.getUserUseCase = getUserUseCase
    }

    func loadUser() async {
        isLoading = true
        user = try? await getUserUseCase.execute()
        isLoading = false
    }
}

// Use Case (Domain) — business rules live here
final class GetUserUseCase: GetUserUseCaseProtocol, Sendable {
    private let repository: UserRepositoryProtocol

    init(repository: UserRepositoryProtocol) {
        self.repository = repository
    }

    func execute() async throws -> User {
        let user = try await repository.getUser()
        guard user.isActive else { throw DomainError.unauthorized }
        return user
    }
}
```

### Use Case Patterns

**Single-responsibility Use Case** (default):
```swift
protocol GetUsersUseCaseProtocol: Sendable {
    func execute() async throws -> [User]
}
```

**Grouped Use Case** (when actions are closely related and share dependencies):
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

**Testing rule**: Every UseCase (single or grouped) MUST have corresponding unit tests.

### Concurrency Guidelines (`@MainActor`)

ARC Labs follows the **progressive concurrency path** described in WWDC 2025-268 *"Embracing Swift concurrency"* and the ViewModel patterns shown in WWDC 2025-306 *"Optimize SwiftUI performance with Instruments"*.

**Default isolation.** App targets and UI-only packages default to `MainActor` isolation; other packages, libraries and server targets stay `nonisolated`.

**In an app target:**
1. Start with everything on the main actor. Xcode 26 enables `Default Actor Isolation = Main Actor` automatically for new app projects; legacy projects can opt in or use explicit annotations.
2. Declare ViewModels as **`@MainActor @Observable final class`**. This matches Apple's `ModelData` pattern in the Landmarks sample (WWDC 2025-306, 17:20). ARC Labs prefers the explicit annotation over the build setting for clarity and auditability.
3. When specific work shouldn't run on the main thread, move it off with `@concurrent` on the method, `actor` types for a subsystem, or `nonisolated` for stateless helpers.
4. **Never** annotate Use Cases or Repository implementations with `@MainActor`. They are Domain/Data layer and must stay actor-agnostic.

**In a Swift package:**
1. Default everything to `nonisolated` so package consumers can call your APIs from any actor.
2. Use `@MainActor` only when justified: SwiftUI/UIKit navigation primitives (inherently main-actor by framework contract), types bound to non-Sendable Apple framework objects (e.g. SwiftData `@Model`), or ViewModels intrinsic to a UI-bound package.
3. Never put blanket `@MainActor` on a class that could be `nonisolated` or an `actor`.

```swift
// ✅ App ViewModel — class-level @MainActor (WWDC 2025-306 pattern)
@MainActor
@Observable
final class RestaurantListViewModel {
    private(set) var restaurants: [Restaurant] = []
    private let getRestaurantsUseCase: GetRestaurantsUseCaseProtocol

    func loadRestaurants() async {
        restaurants = (try? await getRestaurantsUseCase.execute()) ?? []
    }
}

// ✅ Package navigation primitive — justified @MainActor (SwiftUI contract)
@MainActor
public protocol Coordinator { /* ... */ }

// ✅ Use Case — actor-agnostic, NEVER @MainActor
final class GetRestaurantsUseCase: GetRestaurantsUseCaseProtocol {
    func execute() async throws -> [Restaurant] { /* ... */ }
}

// ❌ Package data client forced to main actor — wrong, hurts consumers
@MainActor
public final class ARCNetworkClient { /* ... */ }
```

---

## Code Style Essentials

### File Structure
```swift
//
//  FileName.swift
//  ProjectName
//
//  Created by ARC Labs Studio on DD/MM/YYYY.
//

import Foundation
import SwiftUI

final class MyClass {

    // MARK: Public Attributes

    let id: UUID

    // MARK: Internal Attributes

    var name: String

    // MARK: Private Attributes

    private let service: ServiceProtocol

    // MARK: Initializer

    init(id: UUID,
         name: String,
         service: ServiceProtocol) {
        self.id = id
        self.name = name
        self.service = service
    }

    // MARK: LifeCycle Functions

    // MARK: Public Functions

    func doSomething() { }

    // MARK: Internal Functions
}

// MARK: - Private Functions

private extension MyClass {
    func helperMethod() { }
    func anotherHelper() { }
}

// MARK: - Protocol Conformance

extension MyClass: Identifiable { }
```

### Multiline Declarations

First parameter on the same line as the opening parenthesis, subsequent parameters aligned:

```swift
// ✅ Correct: first param on first line, aligned
let viewModel = UserViewModel(getUserUseCase: useCase,
                              logger: logger,
                              analytics: analytics)

func configure(title: String,
               subtitle: String,
               icon: Image) { }

// ❌ Wrong: first param on new line
let viewModel = UserViewModel(
    getUserUseCase: useCase,
    logger: logger,
    analytics: analytics
)
```

### Private Extension Pattern

ALL private methods MUST be extracted to a `private extension`. Never use `// MARK: Private Functions` inside the type body:

```swift
// ✅ Correct
final class OrderViewModel {
    // MARK: Public Functions
    func onTappedConfirm() async { await submit() }
}

// MARK: - Private Functions
private extension OrderViewModel {
    func submit() async { }
}

// ❌ Wrong: private methods inside the type body
final class OrderViewModel {
    func onTappedConfirm() async { await submit() }

    // MARK: Private Functions
    private func submit() async { }
}
```

**View sections are not private members.** Each section of a screen is its own `struct` conforming to `View`, with narrow inputs, in its own file. A `private var header: some View` shares the parent's invalidation boundary, so it does not reduce update cost. The exception is a tiny fragment reused two or three times inside one `body`.

### Naming
- **Types**: PascalCase (`UserProfile`, `LoadingState`)
- **Variables**: camelCase (`userName`, `isLoading`)
- **Booleans**: is/has/should prefix (`isLoading`, `hasPermission`)
- **User Actions**: onTapped*, onChanged* (`onTappedSave`)

---

## Testing Quick Reference

**Framework**: Swift Testing (`@Test`, `@Suite`, `#expect`) — NEVER XCTest

**Coverage**: CI fails below 80% in packages and apps. Packages target 100% and CI warns below it.

**Mandatory tests**:
- Every **UseCase** must have unit tests (test business rules, validation, error paths)
- Every **ViewModel** must have unit tests (test state transitions, user action delegation)
- Tests follow **Given-When-Then** (AAA) pattern with `makeSUT()` factory

```swift
@Suite("Get Users UseCase Tests")
struct GetUsersUseCaseTests {

    @Test("Returns only active users")
    func returnsOnlyActiveUsers() async throws {
        // Given
        let repository = MockUserRepository()
        repository.usersToReturn = [.mock(isActive: true), .mock(isActive: false)]
        let sut = GetUsersUseCase(repository: repository)

        // When
        let result = try await sut.execute()

        // Then
        #expect(result.count == 1)
        #expect(result.first?.isActive == true)
    }
}
```

---

## Git Quick Reference

**Commits**: `<type>(<scope>): <subject>`
- Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`
- Example: `feat(search): add restaurant filtering`

**Branches**: `<type>/<issue-id>-<description>`
- Example: `feature/ARC-123-restaurant-search`

---

## Communication Style

- **Be concise**: Get to the point quickly
- **Be specific**: Reference actual code and files
- **Be helpful**: Anticipate follow-up questions
- **Be honest**: If unsure, say so and suggest alternatives

When implementing:
- Announce what you're doing before doing it
- Provide progress updates for multi-step tasks
- Reference which rules/guidelines you're following

---

## Continuous Improvement

This documentation evolves. When you encounter:
- **Ambiguity**: Ask for clarification, suggest doc update
- **Gap**: Identify missing guidance, draft proposal
- **Conflict**: Highlight contradiction, propose resolution
