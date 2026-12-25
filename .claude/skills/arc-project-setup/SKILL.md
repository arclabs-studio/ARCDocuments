---
name: arc-project-setup
description: |
  Project setup and configuration for Swift Packages and iOS Apps. Covers
  Package.swift templates, ARCDevTools integration (SwiftLint, SwiftFormat,
  Git hooks), Xcode project configuration, SPM best practices, GitHub Actions
  CI/CD, and development workflow automation. Use when "creating a new
  package", "setting up an iOS app", "integrating ARCDevTools", "configuring
  CI/CD", or "managing SPM dependencies".
user-invocable: true
metadata:
  author: ARC Labs Studio
  version: "3.0.0"
---

# ARC Labs Studio - Project Setup & Configuration

## Instructions

### Swift Package Template (Package.swift)

```swift
// swift-tools-version: 6.2
import PackageDescription

let package = Package(
    name: "ARCPackageName",

    platforms: [
        .iOS(.v26),
        .macOS(.v26),
        .watchOS(.v26),
        .tvOS(.v26)
    ],

    products: [
        .library(name: "ARCPackageName",
                 targets: ["ARCPackageName"])
    ],

    dependencies: [
        .package(url: "https://github.com/arclabs-studio/ARCLogger", from: "1.0.0")
    ],

    targets: [
        .target(name: "ARCPackageName",
                dependencies: [
                    .product(name: "ARCLogger", package: "ARCLogger")
                ],
                path: "Sources/ARCPackageName"),
        .testTarget(name: "ARCPackageNameTests",
                    dependencies: ["ARCPackageName"],
                    path: "Tests/ARCPackageNameTests")
    ],

    swiftLanguageModes: [.v6]
)
```

### Package Structure

```
ARCPackageName/
├── Package.swift              # Manifest
├── README.md                  # Documentation
├── LICENSE                    # MIT license
├── CHANGELOG.md               # Version history
├── Sources/
│   └── ARCPackageName/
│       ├── Protocols/         # Abstractions
│       ├── Implementations/   # Concrete types
│       ├── Models/            # Data types
│       └── Resources/         # Assets
├── Tests/
│   └── ARCPackageNameTests/
│       ├── Unit/
│       └── Mocks/
├── Examples/                  # Demo app (standalone Xcode project)
│   └── ARCPackageNameDemoApp/
│       └── ARCPackageNameDemoApp.xcodeproj
└── Documentation.docc/
```

### ARCDevTools Installation

```bash
# 1. Add as submodule
git submodule add https://github.com/arclabs-studio/ARCDevTools
git submodule update --init --recursive

# 2. Run setup
./ARCDevTools/arcdevtools-setup --with-workflows

# 3. Install the pinned SwiftLint and SwiftFormat into .arc-tools/bin
make tools

# 4. Commit
git add .gitmodules ARCDevTools/ .gitignore .github/ .swift-version .arc-tool-versions \
        .swiftlint.base.yml .swiftlint.yml .swiftformat Makefile
git commit -m "chore: integrate ARCDevTools"
```

SwiftLint and SwiftFormat are not installed with Homebrew. Their versions are pinned in `ARCDevTools/configs/tool-versions`, so local runs and CI use the same build.

```bash
# Setup options
./ARCDevTools/arcdevtools-setup --no-workflows   # Skip GitHub Actions workflows
./ARCDevTools/arcdevtools-setup --force          # Overwrite .swiftlint.yml and .swiftformat
./ARCDevTools/arcdevtools-setup --all-workflows  # Full workflow set in a repo with its own CI
./ARCDevTools/arcdevtools-setup --help
```

### Makefile Commands

```bash
make help      # Show all commands
make tools     # Install the pinned SwiftLint and SwiftFormat
make lint      # Run SwiftLint
make format    # Check formatting
make fix       # Apply SwiftFormat
make build     # Build the package or the app
make test      # Run tests
make clean     # Clean build
make setup     # Re-run ARCDevTools setup
```

### Key Configuration Files

| File | Purpose |
|------|---------|
| `.arc-tool-versions` | Pinned SwiftLint and SwiftFormat versions (refreshed on every setup run) |
| `.swiftlint.base.yml` | Studio SwiftLint rules (refreshed on every setup run, do not edit) |
| `.swiftlint.yml` | Project paths and local rule tweaks (project-owned, kept on re-run) |
| `.swiftformat` | SwiftFormat rules (project-owned, kept on re-run) |
| `Makefile` | Common development commands |
| `.git/hooks/pre-commit` | Auto-format and lint before commit |
| `.git/hooks/pre-push` | Lint and format checks before push; blocks deletion and non-fast-forward pushes of `main` and `develop` |

### GitHub Actions

`arcdevtools-setup --with-workflows` installs the workflows. The templates in ARCDevTools are the source of truth; read them there instead of copying them.

| | Swift Packages | iOS Apps |
|---|---|---|
| **Tests template** | `ARCDevTools/workflows-spm/tests.yml` | `ARCDevTools/workflows-ios/tests.yml` |
| **Runners** | macOS and Linux. Linux is skipped when `Package.swift` declares `platforms:` | macOS only, on an iOS Simulator |
| **Coverage** | Fails below 80%, warns below 100% | Fails below 80% |
| **Quality template** | `ARCDevTools/workflows-spm/quality.yml` | `ARCDevTools/workflows-ios/quality.yml` |

Both project types also get `enforce-gitflow.yml`, `sync-develop.yml`, `release-drafter.yml` and `validate-pr-title.yml`. A repository with its own CI workflows only gets the ARCDevTools-generated ones refreshed, unless you pass `--all-workflows`. iOS apps also get Xcode Cloud `ci_scripts/`.

## ARC Labs Packages

| Package | Purpose |
|---------|---------|
| **ARCLogger** | Structured logging with privacy |
| **ARCNavigation** | Routing for existing apps and very complex navigation; new apps use native SwiftUI navigation |
| **ARCStorage** | Persistence (SwiftData, CloudKit, Keychain) |
| **ARCMaps** | Mapping (Google Places + Apple MapKit) |
| **ARCUIComponents** | Reusable UI components |
| **ARCDesignSystem** | Typography, colors, accessibility |
| **ARCDevTools** | Linting, formatting, CI/CD |
| **ARCFirebase** | Firebase integration |
| **ARCNetworking** | Network layer |
| **ARCIntelligence** | AI/ML integration |
| **ARCMetrics** | Analytics (MetricKit, TelemetryDeck) |
| **ARCPurchasing** | In-app purchases and subscriptions (StoreKit 2 or RevenueCat) |
| **ARCAuthentication** | Backend-agnostic credential provider for Apple and Google sign-in |
| **ARCDistribution** | App Store Connect API client and metadata automation |

## Semantic Versioning

```
MAJOR.MINOR.PATCH

Breaking change -> MAJOR (1.0.0 -> 2.0.0)
New feature    -> MINOR (1.0.0 -> 1.1.0)
Bug fix        -> PATCH (1.0.0 -> 1.0.1)
```

## Demo Apps in Packages

Demo apps **MUST** be standalone Xcode projects:

```
Examples/
└── ARCPackageNameDemoApp/
    └── ARCPackageNameDemoApp.xcodeproj
```

**NOT** executable targets in Package.swift.

## References

For complete guides:
- **@references/packages.md** - Swift Package creation and standards
- **@references/apps.md** - iOS App guidelines
- **@references/arcdevtools.md** - ARCDevTools integration and configuration
- **@references/spm.md** - SPM commands and troubleshooting
- **@references/xcode.md** - Xcode project configuration

## Troubleshooting

### SwiftLint Not Found
```bash
make tools  # Installs the pinned SwiftLint and SwiftFormat into .arc-tools/bin
```

### Pre-commit Hook Not Running
```bash
chmod +x .git/hooks/pre-commit
./ARCDevTools/hooks/install-hooks.sh
```

### xcodebuild Scheme Not Found
```bash
xcodebuild -list  # List available schemes
# In Xcode: Product -> Scheme -> Manage Schemes -> Check "Shared"
```

### Code Signing Error in CI
```bash
# Add CODE_SIGNING_ALLOWED=NO to xcodebuild
xcodebuild test -scheme "App" CODE_SIGNING_ALLOWED=NO
```

### Submodule Not Initialized
```bash
git submodule update --init --recursive
```

## Examples

### Creating a new Swift Package from scratch
User says: "Create a new ARCAnalytics package"

1. Create directory and `Package.swift` using template
2. Set up `Sources/ARCAnalytics/` and `Tests/ARCAnalyticsTests/` structure
3. Add ARCDevTools as submodule, run setup
4. Create initial `README.md` following template
5. Commit: `chore: initial package setup`
6. Result: Complete package ready for development with CI/CD

### Integrating ARCDevTools into an existing project
User says: "Add ARCDevTools to my app"

1. `git submodule add https://github.com/arclabs-studio/ARCDevTools`
2. `./ARCDevTools/arcdevtools-setup --with-workflows`
3. Verify `.swiftlint.base.yml`, `.swiftlint.yml`, `.swiftformat`, `.arc-tool-versions`, `Makefile` created
4. Test: `make tools && make lint && make format`
5. Commit: `chore: integrate ARCDevTools`
6. Result: Automated linting, formatting, and CI workflows

## Related Skills

| If you need...              | Use                       |
|-----------------------------|---------------------------|
| Architecture decisions      | `/arc-swift-architecture` |
| Testing patterns            | `/arc-tdd-patterns`       |
| Code quality standards      | `/arc-quality-standards`  |
| Git workflow                | `/arc-workflow`           |
