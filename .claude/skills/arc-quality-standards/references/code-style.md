# 🎨 Code Style & Standards

**Consistent code style ensures readability, maintainability, and professional quality across all ARC Labs projects.**

---

## 🎯 Style Philosophy

### Core Principles

1. **Readability First** - Code is read far more than written
2. **Consistency Matters** - Same patterns throughout codebase
3. **Auto-Formatted** - Use tools, not manual formatting
4. **Swift-Idiomatic** - Follow Swift community conventions
5. **Self-Documenting** - Names and structure explain intent

---

## 🛠️ Tooling

### SwiftLint

**Purpose**: Enforce style rules and catch common mistakes

**Installation** (via ARCDevTools):
```bash
./ARCDevTools/arcdevtools-setup   # Writes .swiftlint.base.yml and .swiftlint.yml
make tools                        # Installs the pinned SwiftLint into .arc-tools/
```

**Configuration**:

- `.swiftlint.base.yml` holds the studio rules. The setup script copies it from `ARCDevTools/configs/swiftlint.base.yml` on every run. Do not edit it.
- `.swiftlint.yml` belongs to the project. It sets `parent_config: .swiftlint.base.yml`, the `included:` paths and any project-specific change.

The full rule list is in the SwiftLint Configuration section of the [ARCDevTools guide](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Tools/arcdevtools.md). The limits are:

| Metric | Warning | Error |
|--------|---------|-------|
| Line length | 120 | 150 |
| Type body length | 300 | 500 |
| Function body length | 50 | 100 |
| File length | 500 | 1000 |
| Identifier name | min 2 | max 60 |
| Type name | min 3 | max 50 |

Force unwrap, force cast (`as!`) and force try (`try!`) are lint violations. So is a `print(` call: use ARCLogger. `todo` and `sorted_imports` are disabled, and SwiftFormat owns attribute placement and import order.

**Usage**:
```bash
make lint   # Run SwiftLint
```

---

### Zero Warnings Policy

Warnings = errors. Never compile or commit code that has warnings.

| Warning type | Fix |
|---|---|
| Unused variable | Rename to `_` |
| Unused result | Assign to `_ =` |
| Non-Sendable closure capture | Make type `Sendable` |
| Any other compiler warning | Fix root cause |

---

### SwiftFormat

**Purpose**: Automatic code formatting

**Installation** (via ARCDevTools):
```bash
./ARCDevTools/arcdevtools-setup   # Writes .swiftformat
make tools                        # Installs the pinned SwiftFormat into .arc-tools/
```

**Configuration** (`.swiftformat`, copied from `ARCDevTools/configs/swiftformat`):

| Option | Value |
|--------|-------|
| `--indent` | 4 |
| `--maxwidth` | 120 |
| `--allman` | false |
| `--self` | remove |
| `--wraparguments`, `--wrapparameters`, `--wrapcollections` | after-first |
| `--closingparen` | same-line |
| `--importgrouping` | testable-bottom |
| `--ifdef` | no-indent |
| `--type-attributes` | prev-line |
| `--func-attributes`, `--stored-var-attributes`, `--computed-var-attributes`, `--complex-attributes` | same-line |
| `--extensionacl` | on-extension |

The file in ARCDevTools is the source of truth. The SwiftFormat Configuration section of the [ARCDevTools guide](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Tools/arcdevtools.md) describes it.

**Usage**:
```bash
make format   # Check formatting without changing files
make fix      # Apply SwiftFormat
```

---

## 📏 Code Organization

### File Header

Every Swift file **MUST** have this header:

```swift
//
//  FileName.swift
//  ProjectName
//
//  Created by ARC Labs Studio on DD/MM/YYYY.
//
```

### Import Organization

```swift
// System frameworks first (alphabetically)
import Foundation
import SwiftUI
import UIKit

// Third-party dependencies (alphabetically)
import ARCLogger
import ARCNavigation

// Testable imports last
@testable import MyApp
```

### Type Organization

```swift
struct UserProfile {

    // MARK: Public Attributes

    let id: UUID
    let name: String
    var displayName: String {
        name.isEmpty ? "Anonymous" : name
    }

    // MARK: Internal Attributes

    // (if any internal properties)

    // MARK: Private Attributes

    private(set) var email: String

    // MARK: Initializer

    init(id: UUID, name: String, email: String) {
        self.id = id
        self.name = name
        self.email = email
    }

    // MARK: Public Functions

    func validate() -> Bool {
        // Implementation
    }
}

// MARK: - Private Functions

private extension UserProfile {
    func formatEmail() -> String {
        // Implementation
    }
}

// MARK: - Identifiable

extension UserProfile: Identifiable {
    // Identifiable conformance
}

// MARK: - Equatable

extension UserProfile: Equatable {
    // Equatable conformance
}
```

### Private Extension Pattern

ALL private methods MUST be in a `private extension`, never inside the type body:

```swift
// ✅ Correct: private extension
final class MyClass {
    // MARK: Public Functions
    func doWork() { helper() }
}

// MARK: - Private Functions
private extension MyClass {
    func helper() { }
}

// ❌ Wrong: private methods inside the type body
final class MyClass {
    func doWork() { helper() }
    private func helper() { }  // WRONG - use private extension
}
```

### Multiline Declarations (after-first)

First parameter on the same line as the opening parenthesis, subsequent aligned:

```swift
// ✅ Correct: first param on first line, aligned
let viewModel = UserViewModel(getUserUseCase: useCase,
                              router: router,
                              analytics: analytics)

func configure(title: String,
               subtitle: String,
               icon: Image) { }

// ❌ Wrong: first param on new line
let viewModel = UserViewModel(
    getUserUseCase: useCase,
    router: router,
    analytics: analytics
)
```

**SwiftFormat enforces this** with `--wraparguments after-first` and `--wrapparameters after-first`.

---

## 📝 Naming Conventions

### Types

```swift
// ✅ Good: PascalCase for types
struct UserProfile { }
class NetworkManager { }
enum LoadingState { }
protocol DataSource { }

// ❌ Bad
struct user_profile { }  // Not PascalCase
class networkManager { }  // Not PascalCase
```

### Variables & Constants

```swift
// ✅ Good: camelCase
let userName = "John"
var isLoading = false
private let apiClient: APIClient

// ❌ Bad
let UserName = "John"  // PascalCase
var is_loading = false  // snake_case
```

### Functions

```swift
// ✅ Good: camelCase, descriptive verbs
func loadUser() { }
func validateEmail(_ email: String) -> Bool { }
func didTapButton() { }

// ❌ Bad
func LoadUser() { }  // PascalCase
func validate(_ email: String) -> Bool { }  // Not descriptive
```

### Protocols

```swift
// ✅ Good: Descriptive, often ends with Protocol
protocol UserRepositoryProtocol { }
protocol Loggable { }
protocol DataSource { }

// ❌ Bad
protocol IUserRepository { }  // Hungarian notation
protocol User { }  // Too generic
```

### Enums

```swift
// ✅ Good: Singular noun, camelCase cases
enum LoadingState {
    case idle
    case loading
    case loaded(User)
    case failed(Error)
}

// ❌ Bad
enum LoadingStates {  // Plural
    case Idle  // PascalCase
    case isLoading  // Prefix
}
```

### Boolean Properties

```swift
// ✅ Good: is/has/should prefix
var isLoading: Bool
var hasPermission: Bool
var shouldRetry: Bool

// ❌ Bad
var loading: Bool  // Not clear it's Bool
var permission: Bool  // Not clear
```

---

## 🔤 Code Formatting

### Line Length

**Maximum**: 120 characters (warning at 120, error at 150)

```swift
// ✅ Good: Under 120 characters
func fetchUser(by id: UUID) async throws -> User {
    try await repository.getUser(by: id)
}

// ❌ Bad: Over 120 characters
func fetchUserProfileWithAllRelatedDataIncludingPostsCommentsAndFriends(by id: UUID) async throws -> CompleteUserProfile {
    // Too long!
}
```

### Indentation

**4 spaces** (no tabs)

```swift
// ✅ Good
func example() {
    if condition {
        doSomething()
    }
}

// ❌ Bad (2 spaces or tabs)
func example() {
  if condition {
      doSomething()
  }
}
```

### Braces

Opening brace on **same line**, closing brace on **new line**:

```swift
// ✅ Good
if condition {
    doSomething()
}

// ❌ Bad
if condition
{
    doSomething()
}
```

### Spacing

```swift
// ✅ Good: Space after operators
let sum = 1 + 2
let result = value ?? defaultValue

// ❌ Bad: No space
let sum=1+2
let result=value??defaultValue

// ✅ Good: Space after colon in type annotations
let name: String
func test(value: Int) -> Bool

// ❌ Bad: Space before colon
let name : String
func test(value : Int) -> Bool
```

### Trailing Commas

```swift
// ✅ Good: Always use trailing comma in multiline
let array = [
    "first",
    "second",
    "third",  // ← Trailing comma
]

// ❌ Bad: No trailing comma
let array = [
    "first",
    "second",
    "third"
]
```

---

## 🎯 Swift Best Practices

### Optionals

```swift
// ✅ Good: Use optional binding
if let user = optionalUser {
    print(user.name)
}

// ✅ Good: Guard for early exit
guard let user = optionalUser else {
    return
}

// ❌ Bad: Force unwrapping
let user = optionalUser!  // Never in production!
```

### Type Inference

```swift
// ✅ Good: Let Swift infer when obvious
let name = "John"
let count = items.count
let view = UserProfileView()

// ❌ Bad: Redundant type annotation
let name: String = "John"
let count: Int = items.count
```

### Self

```swift
// ✅ Good: Omit self when not required
struct User {
    let name: String
    
    func greet() {
        print("Hello, \(name)")  // No self needed
    }
}

// ✅ Good: Use self only when required
struct User {
    let name: String
    
    init(name: String) {
        self.name = name  // Required to disambiguate
    }
}
```

### Access Control

```swift
// ✅ Good: Explicit access control
public struct User {
    public let id: UUID
    private(set) var name: String
    
    private func validate() { }
}

// ❌ Bad: No access control (defaults to internal)
struct User {
    let id: UUID
    var name: String
}
```

### Empty Collections

```swift
// ✅ Good: Use isEmpty
if array.isEmpty {
    print("No items")
}

// ❌ Bad: Compare count
if array.count == 0 {
    print("No items")
}
```

---

## 📋 Documentation

### DocC Comments

All **public APIs** must have DocC documentation:

```swift
/// Fetches a user profile from the repository.
///
/// This method first checks the local cache before making a network request.
/// If the user is not found, it throws `RepositoryError.notFound`.
///
/// - Parameter id: The unique identifier of the user
/// - Returns: The user profile
/// - Throws: `RepositoryError` if the user cannot be fetched
///
/// ## Example
///
/// ```swift
/// do {
///     let user = try await repository.fetchUser(by: userId)
///     print(user.name)
/// } catch {
///     print("Failed to fetch user: \(error)")
/// }
/// ```
public func fetchUser(by id: UUID) async throws -> User {
    // Implementation
}
```

### Inline Comments

```swift
// ✅ Good: Explain why, not what
// Cache result to avoid repeated network calls
let cachedUser = try await cache.get(userId)

// ❌ Bad: Obvious what
// Get user from cache
let cachedUser = try await cache.get(userId)
```

---

## 🚫 Anti-Patterns to Avoid

### Force Unwrapping

```swift
// ❌ Never do this in production
let user = optionalUser!
let value = try! riskyOperation()
let casted = object as! SpecificType
```

### Stringly-Typed Code

```swift
// ❌ Bad: String-based keys
let value = dictionary["userEmail"] as? String

// ✅ Good: Strongly-typed
struct Keys {
    static let userEmail = "userEmail"
}
let value = dictionary[Keys.userEmail] as? String

// ✅ Better: Use Codable
struct User: Codable {
    let email: String
}
```

### Magic Numbers

```swift
// ❌ Bad: Magic numbers
if count > 100 {
    performAction()
}

// ✅ Good: Named constants
private let maxItemCount = 100

if count > maxItemCount {
    performAction()
}
```

### Massive Types

```swift
// ❌ Bad: 500-line ViewModel
class MassiveViewModel {
    // 500+ lines of code
}

// ✅ Good: Split responsibilities
class UserProfileViewModel { }
class UserSettingsViewModel { }
class UserActivityViewModel { }
```

---

## 🚫 Forbidden APIs → Modern Equivalents

These APIs are banned across all ARC Labs projects. Using them fails code review.

| ✘ Forbidden | ✓ Use instead | Why |
|---|---|---|
| `DateFormatter`, `.stringFromDate(...)` | `.formatted()` / `.formatted(.dateTime…)` | Locale-aware, concise |
| `withAnimation()` | `arcWithAnimation()` (ARC apps) | Respects Reduce Motion |
| Raw UIKit (`UIView`, `UIViewRepresentable`) for tasks SwiftUI handles natively | SwiftUI-native API | Avoids bridging overhead |
| `NotificationCenter.addObserver(_:selector:name:object:)` | Typed `MainActorMessage`/`AsyncMessage` observers; else `.onReceive` / async notifications | Swift 6 safe |
| Completion handlers where `async` equivalent exists | `async/await` | Structured concurrency |
| `nonisolated(unsafe)` | Proper actor isolation | Masks real data-race bugs |
| Force unwrap `!`, force try `try!`, force cast `as!` | `guard let` / `if let` / `??` | SwiftLint error |
| `DispatchQueue.main.async` | `@MainActor` / `Task { @MainActor in }` | Swift 6 concurrency |
| `ObservableObject` + `@Published` | `@Observable` | Modern Observation framework |

---

## ✅ Code Style Checklist

Before committing code:

- [ ] SwiftFormat applied (`make fix`)
- [ ] SwiftLint passes (`make lint`)
- [ ] Zero compiler warnings (zero warnings policy)
- [ ] No forbidden APIs (see Forbidden APIs section above)
- [ ] No force unwrapping in production code
- [ ] All public APIs documented
- [ ] File headers present
- [ ] Imports organized
- [ ] Access control explicit
- [ ] No magic numbers
- [ ] Meaningful variable names
- [ ] Functions under 50 lines
- [ ] Types under 300 lines

---

## 🔧 Pre-commit Hook

`./ARCDevTools/arcdevtools-setup` installs the hook. On each commit it:

1. Runs SwiftFormat on the staged Swift files and stages the result again
2. Runs SwiftLint in strict mode on the staged files inside the `included:` paths of `.swiftlint.yml`
3. Blocks the commit if SwiftLint reports a violation

See the Git Hooks section of the [ARCDevTools guide](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Tools/arcdevtools.md).

---

## 📚 Further Reading

- [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
- [SwiftFormat Documentation](https://github.com/nicklockwood/SwiftFormat)
- [SwiftLint Documentation](https://github.com/realm/SwiftLint)
- [Ray Wenderlich Swift Style Guide](https://github.com/raywenderlich/swift-style-guide)

---

**Remember**: Consistent style is not about personal preference—it's about **team efficiency** and **code quality**. Let tools do the work. 🎨
