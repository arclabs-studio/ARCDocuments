---
name: arc-localization
description: |
  Localization standards for ARC Labs Studio apps and packages.
  Covers the standard for new apps (the system owns the app language) and the legacy
  in-app locale switching patterns: nameKey for domain entities, LocalizedStringKey vs
  String(localized:), navigation title localization, and LanguageManager. Use when "localizing strings", "adding translations",
  "fixing locale switching", "language picker", or "string catalog".
user-invocable: true
metadata:
  author: ARC Labs Studio
  version: "1.0.0"
---

# ARC Labs Studio - Localization

## Standard (New Apps and New Package Code)

New apps do not ship an in-app language picker. People choose the app language in the system settings.

- Follow the key and API rules in `Tools/xcode.md` (Localization): English literals in views, `String(localized:)` outside views.
- No `LanguageManager`, no `.environment(\.locale, …)` override at the app root, and no writes to `AppleLanguages`.
- A type outside a view that exposes user-facing text returns `LocalizedStringResource`. Domain entities can do this without importing SwiftUI, because the type belongs to Foundation.
- A package ships its own String Catalog only for generic strings whose wording is the same in every app (`Cancel`, `Retry`, `Sign in with Google`), and passes `bundle: #bundle` to every localizable API that reads them. Text that an app may word differently enters the package as a `LocalizedStringResource` parameter supplied by the app. A package never relies on a key that the app must add to its own catalog.
- Navigation titles take a plain literal: `.navigationTitle("Favorites")`.

## Legacy: In-App Language Switching

Everything below applies only to apps that already switch language at runtime. They keep these patterns and do not migrate.

### Quick Decision Tree

```
What are you localizing?
├── Navigation title → String(localized:locale:) + @Environment(\.locale)
├── Tab label → LocalizedStringKey via ARCTabItem protocol
├── Domain entity name in a View → LocalizedStringKey(entity.nameKey)
├── Domain entity name for logging → entity.name (String(localized:))
├── Package enum title → var title: LocalizedStringKey
├── Package view title → LocalizedStringKey parameter
└── Menu item subtitle → String(localized:locale:) via ViewModel helper
```

### Core Principle

> **Packages are text-agnostic. Apps own all strings.**

Packages use `LocalizedStringKey`. Apps provide translations via `.xcstrings`.

### The Two-System Problem

| API | Resolves Against | Immediate? |
|-----|-----------------|------------|
| `LocalizedStringKey` | `@Environment(\.locale)` | Yes |
| `String(localized:)` | `Locale.current` (process) | No (cold restart) |
| `String(localized:locale:)` | Explicit Locale | Yes (with @Environment) |

### Key Patterns

#### Navigation Titles
```swift
@Environment(\.locale) private var locale
// ...
.navigationTitle(String(localized: "Favorites", locale: locale))
```

#### Domain Entity nameKey
```swift
// Domain layer (no SwiftUI)
var nameKey: String { "Italian" }

// Presentation layer
Text(LocalizedStringKey(cuisineType.nameKey))
```

#### Package Enums
```swift
public var title: LocalizedStringKey {
    switch self {
    case .system: "System"  // App's xcstrings provides translation
    }
}
```

## Full Reference

See `Quality/localization.md` for complete standards, LanguageManager pattern, and decision matrix.
