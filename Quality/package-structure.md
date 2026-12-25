# 📁 Package Structure

**This guide defines the folder and file layout for ARC Labs Swift Packages, based on industry best practices and on the standards of Apple, Alamofire, Vapor and other reference projects.**

> **📚 Related Documentation**
> - For package standards and philosophy, see [`packages.md`](../Projects/packages.md)
> - For SPM technical details, see [`spm.md`](../Tools/spm.md)
> - For README formatting, see [`readme-standards.md`](readme-standards.md)

---

## 🎯 General Principle

> **The structure should make code easier to find, not harder.**
> When in doubt, start flat and refactor as the package grows.

The internal layout depends on the package's **size and complexity**:

| Size | Files | Recommended Layout |
|------|-------|--------------------|
| Small | < 10 | Flat structure (no subfolders) |
| Medium | 10-30 | By component type |
| Large | > 30 | By type + by feature |

---

## 📦 Package Root Structure

### Minimum Structure (Required by SPM)

```
ARCPackageName/
├── Package.swift              # Package manifest (REQUIRED)
├── Sources/
│   └── ARCPackageName/
│       └── ARCPackageName.swift
└── Tests/
    └── ARCPackageNameTests/
        └── ARCPackageNameTests.swift
```

### Full Structure (Recommended by ARC Labs)

```
ARCPackageName/
├── Package.swift              # Package manifest
├── README.md                  # Main documentation
├── LICENSE                    # License (MIT)
├── CHANGELOG.md               # Change history
├── .swiftlint.yml             # SwiftLint configuration (via ARCDevTools)
├── .swiftformat               # SwiftFormat configuration (via ARCDevTools)
├── .gitignore
├── .github/
│   └── workflows/
│       └── ci.yml             # GitHub Actions CI/CD
├── Sources/
│   └── ARCPackageName/
│       └── [source code]
├── Tests/
│   └── ARCPackageNameTests/
│       └── [tests]
├── Examples/                  # Demo app (standalone Xcode project, see packages.md)
│   └── ARCPackageNameDemoApp/
│       └── ARCPackageNameDemoApp.xcodeproj
└── Documentation.docc/        # DocC documentation
    ├── ARCPackageName.md
    └── Articles/
        └── GettingStarted.md
```

---

## 📂 Small Package (< 10 files)

**Example: ARCLogger**

Use a flat structure, like Apple (swift-algorithms) and Alamofire:

```
Sources/
└── ARCLogger/
    ├── Logger.swift           # Entry point / main API
    ├── LogLevel.swift         # Level enum
    ├── LogDestination.swift   # Destination protocol
    ├── ConsoleDestination.swift
    ├── OSLogDestination.swift
    └── LogMessage.swift
```

**Rationale**: Small packages do not need subfolders. Navigation is direct, and extra folders add complexity for no benefit.

---

## 📂 Medium Package (10-30 files)

**Example: ARCStorage**

Organize by component type:

```
Sources/
└── ARCStorage/
    ├── ARCStorage.swift           # Entry point / exports
    │
    ├── Protocols/                 # Public abstractions
    │   ├── StorageProvider.swift
    │   ├── Repository.swift
    │   └── CacheProvider.swift
    │
    ├── Implementations/           # Concrete implementations
    │   ├── SwiftDataProvider.swift
    │   ├── CloudKitProvider.swift
    │   ├── UserDefaultsProvider.swift
    │   └── KeychainProvider.swift
    │
    ├── Models/                    # Data types
    │   ├── StorageConfiguration.swift
    │   └── CachePolicy.swift
    │
    ├── Errors/                    # Error types
    │   └── StorageError.swift
    │
    ├── Extensions/                # Extensions of external types
    │   └── Data+Compression.swift
    │
    └── Internal/                  # Internal code (not public)
        └── StorageQueue.swift
```

---

## 📂 Large Package (> 30 files)

**Example: ARCUIComponents**

Combine organization by type and by feature:

```
Sources/
└── ARCUIComponents/
    ├── ARCUIComponents.swift      # Public exports
    │
    ├── Core/                      # Base infrastructure
    │   ├── Protocols/
    │   │   └── Themeable.swift
    │   ├── Extensions/
    │   │   └── View+Styling.swift
    │   └── Utilities/
    │       └── LayoutCalculator.swift
    │
    ├── Components/                # Reusable UI components
    │   ├── Buttons/
    │   │   ├── PrimaryButton.swift
    │   │   ├── SecondaryButton.swift
    │   │   └── IconButton.swift
    │   ├── Cards/
    │   │   ├── ContentCard.swift
    │   │   └── ActionCard.swift
    │   ├── Lists/
    │   │   ├── ListRow.swift
    │   │   └── SectionHeader.swift
    │   └── Inputs/
    │       ├── TextField.swift
    │       └── SearchBar.swift
    │
    ├── Modifiers/                 # SwiftUI ViewModifiers
    │   ├── ShadowModifier.swift
    │   ├── ShimmerModifier.swift
    │   └── RoundedCornerModifier.swift
    │
    ├── Styles/                    # ButtonStyles, TextFieldStyles, etc.
    │   ├── PrimaryButtonStyle.swift
    │   └── RoundedTextFieldStyle.swift
    │
    └── Resources/                 # Assets and resources
        ├── Colors.xcassets
        └── Fonts/
```

---

## 🧪 Test Organization

### Recommended Structure

```
Tests/
└── ARCPackageNameTests/
    ├── Unit/                      # Unit tests (isolated, fast)
    │   ├── LoggerTests.swift
    │   ├── LogLevelTests.swift
    │   └── LogMessageTests.swift
    │
    ├── Integration/               # Integration tests (several components)
    │   └── LoggerIntegrationTests.swift
    │
    └── Helpers/                   # Test utilities
        ├── Mocks/
        │   ├── MockLogDestination.swift
        │   └── MockStorageProvider.swift
        └── Fixtures/
            └── TestData.swift
```

### Naming Conventions

| Type | Suffix | Example |
|------|--------|---------|
| Unit tests | `Tests` | `LoggerTests.swift` |
| Integration tests | `IntegrationTests` | `LoggerIntegrationTests.swift` |
| Performance tests | `PerformanceTests` | `LoggerPerformanceTests.swift` |
| Mocks | `Mock` + name | `MockLogDestination.swift` |
| Stubs | `Stub` + name | `StubNetworkClient.swift` |
| Fakes | `Fake` + name | `FakeDatabase.swift` |

---

## 📚 Documentation (Documentation.docc/)

### DocC Structure

```
Documentation.docc/
├── ARCPackageName.md              # Main landing page
├── Articles/                      # Guides and tutorials
│   ├── GettingStarted.md
│   ├── Configuration.md
│   └── Migration.md
├── Tutorials/                     # Interactive tutorials (optional)
│   └── BasicUsage.tutorial
└── Resources/                     # Images for the documentation
    └── diagram.png
```

---

## 🏗️ Structures by Package Type

### Infrastructure Package (Logger, Metrics)

```
Sources/ARCLogger/
├── Protocols/       # LogDestination, LogFormatter
├── Implementations/ # ConsoleLogger, OSLogLogger, FileLogger
├── Models/          # LogLevel, LogMessage, LogMetadata
├── Errors/          # LoggerError
└── Configuration/   # LoggerConfiguration
```

### Networking Package

```
Sources/ARCNetworking/
├── Protocols/       # HTTPClient, RequestInterceptor
├── Clients/         # URLSessionClient, MockClient
├── Models/
│   ├── Request/     # HTTPRequest, HTTPMethod, HTTPHeaders
│   └── Response/    # HTTPResponse, NetworkError
├── Interceptors/    # AuthInterceptor, LoggingInterceptor
├── Encoding/        # JSONEncoder, FormEncoder
└── Extensions/      # URLRequest+Helpers
```

### UI Components Package

```
Sources/ARCUIComponents/
├── Core/            # Base protocols, common extensions
├── Components/      # Reusable views (grouped by type)
├── Modifiers/       # SwiftUI ViewModifiers
├── Styles/          # ButtonStyle, TextFieldStyle, etc.
├── Tokens/          # Design tokens (spacing, corners, shadows)
└── Resources/       # Assets, fonts, colors
```

### Persistence Package

```
Sources/ARCStorage/
├── Protocols/       # StorageProvider, Repository, CacheProvider
├── Providers/       # SwiftDataProvider, CloudKitProvider
├── Repositories/    # GenericRepository, CachedRepository
├── Models/          # StorageConfiguration, CachePolicy
├── Migrations/      # Data migrations (if any)
└── Errors/          # StorageError
```

### Navigation Package

ARCNavigation's actual layout is flat:

```
Sources/ARCNavigation/
├── Coordinator.swift
├── NavigationStyle.swift
├── NavigationTab.swift
├── PreviewRoute.swift
├── Route.swift
├── Router.swift
├── RouterSplitView.swift
├── SplitDetailRoot.swift
├── TabRouter.swift
├── View+Router.swift
├── View+TabRouter.swift
└── ARCNavigation.docc/
    ├── ARCNavigation.md
    └── Articles/    # GettingStarted, Architecture, AdvancedUsage, TestingGuide
```

---

## 🚫 Folders to Avoid

| Folder | Problem | Alternative |
|--------|---------|-------------|
| `Utils/` or `Utilities/` | Too generic; becomes a junk drawer | Specific `Extensions/`, `Helpers/` |
| `Common/` | Vague; does not describe its content | A specific name based on the feature |
| `Misc/` | Undefined | Spread the files across the right folders |
| `Base/` | Ambiguous | `Core/`, `Protocols/` |
| `Shared/` | In a package everything is shared | Remove it or use a specific name |

---

## ✅ Structure Checklist

### Root Files
- [ ] `Package.swift` configured correctly
- [ ] `README.md` with badge, installation and basic usage
- [ ] `LICENSE` (MIT)
- [ ] `CHANGELOG.md` in Keep a Changelog format
- [ ] A suitable `.gitignore`
- [ ] CI/CD configuration in `.github/workflows/`

### Sources/
- [ ] Entry file with public exports (`ARCPackageName.swift`)
- [ ] Consistent layout (flat for small packages, by type for medium and larger)
- [ ] Protocols separate from implementations
- [ ] Internal code marked `internal` or placed in an `Internal/` folder
- [ ] Resources in a `Resources/` folder, if any

### Tests/
- [ ] Unit tests in `Unit/`
- [ ] Integration tests in `Integration/` (if any)
- [ ] Mocks and helpers in `Helpers/`
- [ ] Minimum coverage 80%, target 100%

### Documentation.docc/
- [ ] Main landing page
- [ ] Getting Started article
- [ ] All public types documented

---

## 📖 Industry References

### Apple Packages
- [swift-algorithms](https://github.com/apple/swift-algorithms): Flat structure, one file per algorithm
- [swift-collections](https://github.com/apple/swift-collections): Organized by collection type
- [swift-async-algorithms](https://github.com/apple/swift-async-algorithms): Similar to swift-algorithms

### Third-Party Packages
- [Alamofire](https://github.com/Alamofire/Alamofire): Flat structure, ~20 files at the root of Sources
- [Vapor](https://github.com/vapor/vapor): Several modules, organized by responsibility
- [swift-composable-architecture](https://github.com/pointfreeco/swift-composable-architecture): Organized by feature/responsibility
- [Kingfisher](https://github.com/onevcat/Kingfisher): By type (Cache, Networking, Image, Views)

### Key Observation

> **Successful packages put clarity before rigid structure.** Alamofire and swift-algorithms use flat structures because they work at their size. Vapor uses several modules because its complexity requires them. **Fit the structure to the package's size and nature.**

---

## 📝 Executive Summary

1. **Root structure**: Always include `Package.swift`, `README.md`, `LICENSE`, `CHANGELOG.md`
2. **Small packages (< 10 files)**: Flat structure, no subfolders
3. **Medium packages (10-30 files)**: Organize by type (`Protocols/`, `Implementations/`, `Models/`, `Errors/`)
4. **Large packages (> 30 files)**: Combine organization by type and by feature
5. **Tests**: Split into `Unit/`, `Integration/`, `Helpers/`
6. **Documentation**: DocC with a landing page and a Getting Started article
7. **Resources**: Always in a `Resources/` folder inside `Sources/`

---

**Golden rule**: The structure should make code easier to find, not harder. When in doubt, start flat and refactor as the package grows.
