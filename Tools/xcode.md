# 🛠️ Xcode Project Configuration

## Overview

ARC Labs maintains standardized Xcode project configurations across all iOS apps to ensure consistency, optimize build performance, and facilitate team collaboration. This document covers project settings, schemes, build configurations, and best practices.

---

## Project Structure

### Recommended Organization
```
FavRes/
├── FavRes.xcodeproj/
├── FavRes/
│   ├── App/
│   │   ├── FavResApp.swift
│   │   └── Info.plist
│   ├── Presentation/
│   │   ├── Features/
│   │   ├── Coordinators/
│   │   └── ViewModels/
│   ├── Domain/
│   │   ├── Entities/
│   │   └── UseCases/
│   ├── Data/
│   │   └── Repositories/
│   ├── Core/
│   │   ├── Extensions/
│   │   └── Utilities/
│   └── Resources/
│       ├── Assets.xcassets
│       ├── Localizable.xcstrings
│       └── Fonts/
├── FavResTests/
│   ├── Presentation/
│   ├── Domain/
│   └── Data/
├── FavResUITests/
└── Packages/
    └── [Local Swift Packages]
```

### Group vs Folder References

**Use Groups** (📁 yellow) for:
- Code organization
- Logical structure
- Virtual hierarchies

**Use Folder References** (📂 blue) for:
- Assets catalogs
- Resource bundles
- Generated files
- Documentation

---

## Build Settings

### General Settings

#### Deployment Info
```
iOS Deployment Target: 26.0
Supported Destinations: iPhone, iPad
Device Orientation:
  - Portrait
  - Landscape Left
  - Landscape Right
Status Bar Style: Default
Requires Full Screen: No (for iPad multitasking)
```

**Rationale**:
- iOS 26.0+ is the baseline for new apps (Liquid Glass, current SwiftUI and SwiftData APIs). Existing apps keep their deployment target until they migrate
- iPad support expands market reach
- Flexible orientation improves UX

#### App Icons and Launch Screen
```
App Icons Source: Assets.xcassets/AppIcon
Launch Screen: LaunchScreen.swift (SwiftUI)
Accent Color: Assets.xcassets/AccentColor
```

### Build Locations
```
Build Products Path: $(BUILD_DIR)/$(CONFIGURATION)$(EFFECTIVE_PLATFORM_NAME)
Intermediate Build Files Path: $(PROJECT_TEMP_DIR)
Per-configuration Build Products Path: $(BUILD_DIR)/$(CONFIGURATION)$(EFFECTIVE_PLATFORM_NAME)
```

### Swift Compiler

#### Language Version
```
Swift Language Version: Swift 6
```

**Benefits**:
- Strict concurrency checking
- Enhanced type safety
- Modern language features
- Better compiler diagnostics

#### Optimization Levels

**Debug**:
```
Swift Optimization Level: No Optimization [-Onone]
Compilation Mode: Incremental
```

**Release**:
```
Swift Optimization Level: Optimize for Speed [-O]
Compilation Mode: Whole Module
```

#### Code Generation
```
Enable Testability: YES (Debug only)
Generate Debug Symbols: YES
Strip Debug Symbols During Copy: YES (Release only)
Strip Swift Symbols: YES (Release only)
```

### Swift Compiler - Custom Flags

#### Debug Configuration
```
Other Swift Flags:
  -Xfrontend -warn-concurrency
  -Xfrontend -enable-actor-data-race-checks
  -strict-concurrency=complete
```

#### Release Configuration
```
Other Swift Flags:
  -strict-concurrency=complete
  -enable-library-evolution
```

### Code Signing

#### Automatic Signing
```
Automatically manage signing: YES
Team: ARC Labs Studio
Bundle Identifier: com.arclabs.favres
Signing Certificate: Apple Development / Distribution
Provisioning Profile: Automatic
```

#### Manual Signing (Production)
```
Automatically manage signing: NO
Team: ARC Labs Studio
Signing Certificate: Apple Distribution
Provisioning Profile: [Specific Profile]
```

### Build Options
```
Enable Bitcode: NO (deprecated)
Debug Information Format: DWARF with dSYM File
Enable Modules (C and Objective-C): YES
Module Verifier: YES
```

### Linking
```
Other Linker Flags:
  -ObjC (if using Objective-C dependencies)
Dead Code Stripping: YES (Release)
Strip Linked Product: YES (Release)
```

---

## Build Configurations

### Standard Configurations

#### Debug

**Purpose**: Local development and testing
```yaml
Configuration: Debug
Optimization: None [-Onone]
Assertions: Enabled
Debug Information: Full
Code Signing: Development
Preprocessing Macros:
  - DEBUG=1
  - ENABLE_LOGGING=1
```

#### Release

**Purpose**: App Store distribution
```yaml
Configuration: Release
Optimization: Speed [-O]
Assertions: Disabled
Debug Information: DWARF with dSYM
Code Signing: Distribution
Preprocessing Macros:
  - RELEASE=1
Strip Debug Symbols: YES
```

### Custom Configurations (Optional)

#### Staging

**Purpose**: Pre-production testing
```yaml
Configuration: Staging
Based on: Release
API Endpoint: staging.arclabs.com
Analytics: Enabled (test mode)
Crash Reporting: Enabled
Preprocessing Macros:
  - STAGING=1
```

#### Beta

**Purpose**: TestFlight distribution
```yaml
Configuration: Beta
Based on: Release
API Endpoint: api.arclabs.com
Analytics: Enabled
Crash Reporting: Enabled
Debug Menu: Enabled
Preprocessing Macros:
  - BETA=1
```

---

## Schemes

### Main App Scheme

#### Build
```
Targets:
  ✓ FavRes (Run, Test, Profile, Analyze, Archive)
  ✓ FavResTests (Test only)
  ✓ FavResUITests (Test only)

Build Options:
  ✓ Parallelize Build
  ✓ Find Implicit Dependencies
```

#### Run
```
Build Configuration: Debug
Executable: FavRes.app
Launch: Automatically
Debug Options:
  ✓ Debug executable
  ✓ GPU Frame Capture: Metal
  ✓ Memory Management: Enable
Options:
  Language: System Language
  Region: System Region
  Application Language: [Your languages]
  Application Region: [Your regions]
```

#### Test
```
Build Configuration: Debug
Test Targets:
  ✓ FavResTests
  ✓ FavResUITests
Options:
  ✓ Code Coverage
  ✓ Gather Coverage for Targets:
    - FavRes
  ✓ Randomize execution order
  ✓ Parallel testing (if supported)
```

#### Profile
```
Build Configuration: Release
Use the Release build configuration: YES
Options:
  ✓ GPU Frame Capture
  ✓ Gather coverage data
```

#### Analyze
```
Build Configuration: Debug
Run static analyzer during build: YES
```

#### Archive
```
Build Configuration: Release
Reveal Archive in Organizer: YES
Post-actions:
  - Export build artifacts
  - Upload dSYMs to crash reporting
```

### Testing Scheme

Dedicated scheme for comprehensive testing:
```
Name: FavRes-Testing
Build Configuration: Debug
Test Plan: AllTests.xctestplan
Code Coverage: Enabled
Environment Variables:
  - IS_TESTING: 1
  - DISABLE_ANIMATIONS: 1
```

---

## Build Phases

### Standard Build Phases Order

1. **Target Dependencies**
2. **Compile Sources**
3. **Link Binary With Libraries**
4. **Copy Bundle Resources**
5. **Embed Frameworks** (if needed)
6. **Run Script Phases** (see below)

### Custom Run Script Phases

#### SwiftLint

**Phase**: Before Compile Sources
```bash
# SwiftLint
if which swiftlint >/dev/null; then
    swiftlint lint --strict
else
    echo "warning: SwiftLint not installed"
fi
```

**Settings**:
- Based on dependency analysis: ✓
- Show environment variables in build log: ✗
- Input Files: (none)
- Output Files: (none)

#### SwiftFormat Check

**Phase**: Before Compile Sources
```bash
# SwiftFormat Check
if which swiftformat >/dev/null; then
    swiftformat --lint . --quiet
else
    echo "warning: SwiftFormat not installed"
fi
```

#### Version Increment (Archive Only)

**Phase**: After Copy Bundle Resources
```bash
# Auto-increment build number
if [ "$CONFIGURATION" == "Release" ]; then
    buildNumber=$(/usr/libexec/PlistBuddy -c "Print CFBundleVersion" "${INFOPLIST_FILE}")
    buildNumber=$(($buildNumber + 1))
    /usr/libexec/PlistBuddy -c "Set :CFBundleVersion $buildNumber" "${INFOPLIST_FILE}"
fi
```

**Settings**:
- Run script: Based on dependency analysis ✗
- Show environment variables: ✗
- Input Files:
  - `$(SRCROOT)/$(INFOPLIST_FILE)`
- Output Files:
  - `$(SRCROOT)/$(INFOPLIST_FILE)`

#### Firebase Crashlytics (if used)

**Phase**: After Embed Frameworks
```bash
# Upload dSYM to Crashlytics
"${BUILD_DIR%/Build/*}/SourcePackages/checkouts/firebase-ios-sdk/Crashlytics/run"
```

**Settings**:
- Input Files:
  - `$(DWARF_DSYM_FOLDER_PATH)/$(DWARF_DSYM_FILE_NAME)/Contents/Resources/DWARF/$(TARGET_NAME)`
  - `$(BUILT_PRODUCTS_DIR)/$(INFOPLIST_PATH)`

---

## Info.plist Configuration

### Required Keys
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <!-- Bundle Information -->
    <key>CFBundleDisplayName</key>
    <string>FavRes</string>
    
    <key>CFBundleIdentifier</key>
    <string>$(PRODUCT_BUNDLE_IDENTIFIER)</string>
    
    <key>CFBundleName</key>
    <string>$(PRODUCT_NAME)</string>
    
    <key>CFBundleVersion</key>
    <string>$(CURRENT_PROJECT_VERSION)</string>
    
    <key>CFBundleShortVersionString</key>
    <string>$(MARKETING_VERSION)</string>
    
    <!-- Supported Platforms -->
    <key>UIRequiredDeviceCapabilities</key>
    <array>
        <string>arm64</string>
    </array>
    
    <!-- Launch Screen -->
    <key>UILaunchScreen</key>
    <dict>
        <key>UIImageName</key>
        <string>LaunchImage</string>
    </dict>
    
    <!-- Supported Interface Orientations -->
    <key>UISupportedInterfaceOrientations</key>
    <array>
        <string>UIInterfaceOrientationPortrait</string>
        <string>UIInterfaceOrientationLandscapeLeft</string>
        <string>UIInterfaceOrientationLandscapeRight</string>
    </array>
    
    <!-- SwiftUI App -->
    <key>UIApplicationSceneManifest</key>
    <dict>
        <key>UIApplicationSupportsMultipleScenes</key>
        <true/>
        <key>UISceneConfigurations</key>
        <dict/>
    </dict>
</dict>
</plist>
```

### Privacy Keys (Required for Features)
```xml
<!-- Camera Access -->
<key>NSCameraUsageDescription</key>
<string>FavRes needs camera access to scan QR codes and capture restaurant photos.</string>

<!-- Photo Library -->
<key>NSPhotoLibraryUsageDescription</key>
<string>FavRes needs photo library access to save restaurant photos.</string>

<!-- Location Services -->
<key>NSLocationWhenInUseUsageDescription</key>
<string>FavRes needs your location to find nearby restaurants.</string>

<key>NSLocationAlwaysAndWhenInUseUsageDescription</key>
<string>FavRes uses your location to provide personalized restaurant recommendations.</string>

<!-- Contacts (if needed) -->
<key>NSContactsUsageDescription</key>
<string>FavRes needs contacts access to share restaurant recommendations with friends.</string>
```

### App Transport Security
```xml
<!-- Allow HTTP (only for development) -->
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <false/>
    <key>NSExceptionDomains</key>
    <dict>
        <key>localhost</key>
        <dict>
            <key>NSExceptionAllowsInsecureHTTPLoads</key>
            <true/>
        </dict>
    </dict>
</dict>
```

---

## Asset Catalogs

### App Icon
```
Assets.xcassets/
└── AppIcon.appiconset/
    ├── Contents.json
    ├── icon-1024.png        (1024x1024, App Store)
    ├── icon-20@2x.png       (40x40, iPhone Notification)
    ├── icon-20@3x.png       (60x60, iPhone Notification)
    ├── icon-29@2x.png       (58x58, iPhone Settings)
    ├── icon-29@3x.png       (87x87, iPhone Settings)
    ├── icon-40@2x.png       (80x80, iPhone Spotlight)
    ├── icon-40@3x.png       (120x120, iPhone Spotlight)
    ├── icon-60@2x.png       (120x120, iPhone App)
    └── icon-60@3x.png       (180x180, iPhone App)
```

**Requirements**:
- PNG format
- No alpha channel
- RGB color space
- Single layer (no transparency)

### Color Assets
```
Assets.xcassets/
├── Colors/
│   ├── AccentColor.colorset/
│   ├── Primary.colorset/
│   ├── Secondary.colorset/
│   ├── Background.colorset/
│   └── Surface.colorset/
```

**Configuration** (Contents.json):
```json
{
  "colors": [
    {
      "idiom": "universal",
      "color": {
        "color-space": "srgb",
        "components": {
          "red": "0.000",
          "green": "0.478",
          "blue": "1.000",
          "alpha": "1.000"
        }
      }
    },
    {
      "idiom": "universal",
      "appearances": [
        {
          "appearance": "luminosity",
          "value": "dark"
        }
      ],
      "color": {
        "color-space": "srgb",
        "components": {
          "red": "0.259",
          "green": "0.635",
          "blue": "1.000",
          "alpha": "1.000"
        }
      }
    }
  ]
}
```

### Image Assets
```
Assets.xcassets/
└── Images/
    ├── logo.imageset/
    │   ├── logo.pdf (vector, preferred)
    │   └── Contents.json
    └── restaurant-placeholder.imageset/
        ├── placeholder@1x.png
        ├── placeholder@2x.png
        ├── placeholder@3x.png
        └── Contents.json
```

**Best Practices**:
- Use PDF vectors when possible (single scale, resolution independent)
- Provide @1x, @2x, @3x for raster images
- Optimize PNG files (ImageOptim, TinyPNG)
- Use compression for large images

---

## Localization

### String Catalogs (.xcstrings)

```
Resources/
├── Localizable.xcstrings
└── InfoPlist.xcstrings
```

ARC Labs uses String Catalogs for all localization. New projects do not add legacy `.strings` or `.stringsdict` files.

The catalog is generated. Each build extracts the localizable strings from the code and updates it. Never edit `Localizable.xcstrings` by hand: add translations, comments and variations in the String Catalog editor.

### Keys

ARC Labs follows Apple's guidance in [Preparing your app's text for translation](https://developer.apple.com/documentation/xcode/preparing-your-apps-text-for-translation) and [Localizing and varying text with a string catalog](https://developer.apple.com/documentation/xcode/localizing-and-varying-text-with-a-string-catalog).

**The key is the English source text.** New code does not hand-write identifier keys such as `home.restaurants.title` or `welcome_message`.

```swift
// SwiftUI: string literals in views are localizable automatically
Text("Nearby Restaurants")
Button("Reserve Table") { viewModel.onTappedReserve() }

// A comment gives translators context
Text("Explore", comment: "Tab bar item title for the Explore screen")

// Outside views
let message = String(localized: "No favorites yet")

// Text passed between types keeps its localization context
struct SectionHeader {
    let title: LocalizedStringResource
}
```

Rules:

- Do not wrap a view literal in `String(localized:)` or `NSLocalizedString`. SwiftUI already localizes it, and the wrapper resolves the string eagerly.
- Type user-facing text that crosses a type boundary as `LocalizedStringResource`, not `String`.
- Build a sentence with interpolation (`Text("Created by \(authorName)")`), never by concatenating fragments.
- Use `Text(verbatim:)` for text that must not be localized.
- In-app language switching, navigation titles and package strings have their own rules: see `Quality/localization.md`.

### Generated Symbols

When a string needs a key that is separate from its text (long copy, or text that changes often), add the key in the String Catalog editor and use the symbol Xcode generates for it. See [Using generated localizable symbols in your code](https://developer.apple.com/documentation/xcode/using-generated-localizable-symbols-in-your-code).

```swift
// Key TITLE in Discover.xcstrings
Text(.Discover.title)

// Outside views
let title = String(localized: .Discover.title)
```

Xcode creates a static property for a string without format specifiers and a function with parameters for a string with them. Both return `LocalizedStringResource`. Older projects enable the **Generate String Catalog Symbols** build setting.

Generated symbols are the only sanctioned form of identifier keys. Do not type identifier keys as string literals, and do not add SwiftGen or any other third-party generator.

### Pluralization

Interpolate the count in the string:

```swift
Text("\(count) restaurants")
```

After the build adds the key to the catalog, Control-click it in the String Catalog editor and choose **Vary by Plural**. Xcode adds the plural forms that each language requires.

### Supported Languages
```
Project Settings → Info → Localizations
  ✓ English (Development Language)
  ✓ Spanish
  ✓ French (optional)
```

### Existing Projects

Apps that already use identifier keys keep them and do not migrate. The rules above apply to new projects and to new strings in projects that already use English source text.

---

## Capabilities

### Required Capabilities

Enable in Target → Signing & Capabilities:

#### iCloud
```
Capabilities:
  ✓ iCloud
    ✓ CloudKit
    ✓ Key-value storage

Containers:
  - iCloud.com.arclabs.favres
```

#### Push Notifications
```
Capabilities:
  ✓ Push Notifications
    ✓ Remote notifications background mode
```

#### Background Modes
```
Capabilities:
  ✓ Background Modes
    ✓ Background fetch
    ✓ Remote notifications
```

### Optional Capabilities

#### App Groups (for extensions)
```
Capabilities:
  ✓ App Groups
    ✓ group.com.arclabs.favres
```

#### Sign in with Apple
```
Capabilities:
  ✓ Sign In with Apple
```

---

## Swift Packages

### Package Dependencies
```
Project → Package Dependencies:
  ✓ ARCDesignSystem (1.0.0)
  ✓ ARCLogger (1.2.0)
  ✓ ARCStorage (1.4.0)
  ✓ ARCNetworking (1.1.0)
  ✓ ARCNavigation (1.1.0)
  ✓ ARCUIComponents (1.0.0)
  ✓ ARCIntelligence (1.0.0)
  ✓ ARCMaps (1.0.0)
  ✓ ARCDevTools (1.0.0) [Development only]
```

### Local Packages

For rapid development:
```
FavRes/
└── Packages/
    └── LocalFeature/
        ├── Package.swift
        └── Sources/
```

**Add to Project**:
1. File → Add Package Dependencies
2. Add Local...
3. Select Packages/LocalFeature

---

## Build Performance

### Optimization Tips

#### Reduce Build Times
```yaml
Build Settings:
  # Parallelize builds
  PARALLEL_BUILD: YES
  
  # Disable index-while-building for faster builds
  COMPILER_INDEX_STORE_ENABLE: NO (Debug only)
  
  # Whole module optimization only for Release
  SWIFT_OPTIMIZATION_LEVEL: -Onone (Debug)
  SWIFT_OPTIMIZATION_LEVEL: -O (Release)
  
  # Incremental builds
  SWIFT_COMPILATION_MODE: Incremental (Debug)
  SWIFT_COMPILATION_MODE: wholemodule (Release)
```

#### Clean Build Folder

Regular cleanup:
```bash
# Clean derived data
rm -rf ~/Library/Developer/Xcode/DerivedData

# Reset package caches
rm -rf ~/Library/Caches/org.swift.swiftpm
```

#### Module Caching
```yaml
Build Settings:
  SWIFT_ENABLE_INCREMENTAL_COMPILATION: YES
  SWIFT_MODULE_CACHING: YES
```

---

## Debugging Configuration

### Environment Variables

Add to Scheme → Run → Arguments → Environment Variables:
```
Name: ENABLE_LOGGING
Value: 1

Name: DEBUG_NETWORK
Value: 1

Name: ANIMATIONS_DISABLED
Value: 1 (for UI testing)
```

### Launch Arguments

Add to Scheme → Run → Arguments → Arguments Passed On Launch:
```
-com.apple.CoreData.SQLDebug 1
-com.apple.CoreData.CloudKitDebug 1
```

### Memory Diagnostics

Enable in Scheme → Run → Diagnostics:
```
Memory Management:
  ✓ Malloc Stack
  ✓ Malloc Guard Edges
  ✓ Guard Malloc
  ✓ Zombie Objects

Logging:
  ✓ API Misuse
  ✓ Main Thread Checker
  ✓ Thread Sanitizer (when needed)
```

---

## Distribution

### Archive for App Store

1. **Product → Archive**
2. **Organizer → Distribute App**
3. **App Store Connect**
4. **Upload** (or Export for manual upload)

### Export Options
```xml
<!-- ExportOptions.plist -->
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>method</key>
    <string>app-store</string>
    <key>teamID</key>
    <string>YOUR_TEAM_ID</string>
    <key>uploadSymbols</key>
    <true/>
    <key>uploadBitcode</key>
    <false/>
    <key>compileBitcode</key>
    <false/>
    <key>manageAppVersionAndBuildNumber</key>
    <false/>
</dict>
</plist>
```

### Command Line Archive

> CLI path, for CI scripts only. Agents never archive from the shell: distribution goes
> through Xcode Cloud (see the `arc-xcode-cloud` skill), and every other Xcode-driven
> operation goes through the Xcode MCP (see the `arc-mcp-xcode` skill).

```bash
#!/bin/bash
# archive.sh

# Archive
xcodebuild archive \
  -scheme FavRes \
  -configuration Release \
  -archivePath ./build/FavRes.xcarchive

# Export
xcodebuild -exportArchive \
  -archivePath ./build/FavRes.xcarchive \
  -exportPath ./build/FavRes.ipa \
  -exportOptionsPlist ExportOptions.plist
```

---

## Best Practices

### Do ✅

- Use Swift 6 language mode
- Enable strict concurrency checking
- Maintain consistent build settings across targets
- Use build configurations for different environments
- Enable code coverage for tests
- Optimize build performance
- Keep Info.plist organized
- Use asset catalogs for all images
- Localize from day one
- Version control Xcode project files
- Document custom build phases
- Use schemes for different workflows

### Don't ❌

- Hardcode values in build settings
- Commit user-specific schemes
- Disable warnings globally
- Skip code signing setup
- Ignore build warnings
- Use legacy .strings files (use String Catalogs .xcstrings)
- Hand-write identifier keys for localized strings (the key is the English text; use generated symbols when a separate key is needed)
- Commit derived data
- Modify project files manually (use Xcode)
- Skip privacy descriptions
- Forget to update version numbers

---

## Troubleshooting

### Common Issues

#### Build Failures
```bash
# Clean build folder
⌘ + Shift + K

# Delete derived data
rm -rf ~/Library/Developer/Xcode/DerivedData

# Reset package caches
File → Packages → Reset Package Caches
```

#### Code Signing Issues
```bash
# List available identities
security find-identity -v -p codesigning

# Verify provisioning profiles
~/Library/MobileDevice/Provisioning\ Profiles/

# Re-download profiles
Xcode → Settings → Accounts → Download Manual Profiles
```

#### Swift Package Issues
```bash
# Update packages
File → Packages → Update to Latest Package Versions

# Resolve package versions
File → Packages → Resolve Package Versions

# Reset package caches
File → Packages → Reset Package Caches
```

---

## Xcode Keyboard Shortcuts

### Essential Shortcuts
```
Build: ⌘ + B
Run: ⌘ + R
Test: ⌘ + U
Clean: ⌘ + Shift + K
Build Folder: ⌘ + Shift + Option + K

Quick Open: ⌘ + Shift + O
Jump to Definition: ⌘ + Click
Find in Workspace: ⌘ + Shift + F
Show/Hide Navigator: ⌘ + 0
Show/Hide Utilities: ⌘ + Option + 0

Comment/Uncomment: ⌘ + /
Re-indent: Ctrl + I
Format Document: ⌘ + A, Ctrl + I
```

---

## Xcode Cloud

Xcode Cloud is the **recommended CI/CD solution** for ARC Labs iOS apps. It is Apple's native CI/CD service, tightly integrated with Xcode and App Store Connect.

| Feature | Details |
|---------|---------|
| **Free Tier** | 25 compute hours/month |
| **Configuration** | Via Xcode/App Store Connect UI — no YAML files |
| **Customization** | `ci_scripts/` shell scripts next to the `.xcodeproj` or `.xcworkspace` |
| **Advantages** | Native simulator, automatic signing, zero macOS overhead |

### Quick Setup

```bash
# Copy ci_scripts/ templates from ARCDevTools
mkdir -p ci_scripts
cp Tools/ARCDevTools/templates/ci_scripts/*.sh ci_scripts/
chmod +x ci_scripts/*.sh
git add ci_scripts/ && git commit -m "feat(ci): add Xcode Cloud ci_scripts"
```

Then configure workflows in Xcode → Report Navigator (⌘9) → Cloud tab.

**Full setup guide**: `Tools/ARCDevTools/docs/xcode-cloud-setup.md`

**Skill**: Use `/arc-xcode-cloud` for complete Xcode Cloud setup guidance, troubleshooting, and hour budget strategy.

---

## Resources

- [Xcode Help](https://developer.apple.com/documentation/xcode)
- [Build Settings Reference](https://developer.apple.com/documentation/xcode/build-settings-reference)
- [App Distribution Guide](https://developer.apple.com/documentation/xcode/distributing-your-app-for-beta-testing-and-releases)
- [Swift Package Manager](https://swift.org/package-manager/)
- [Xcode Cloud Documentation](https://developer.apple.com/documentation/xcode/xcode-cloud)

---

## Summary

Proper Xcode project configuration is fundamental to efficient development at ARC Labs. By maintaining standardized settings, utilizing modern features like Swift 6 and string catalogs, and automating quality checks through build phases, we ensure that every project starts on solid ground and scales gracefully. Xcode is our primary development environment—master it, configure it correctly, and it becomes a powerful ally in building exceptional iOS apps.