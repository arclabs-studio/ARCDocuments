# Skills Index for iOS/Swift Development

**Purpose**: Quick reference for choosing the right skill source for your task.

---

## Skill Sources Overview

| Source | Focus | Philosophy |
|--------|-------|------------|
| **ARC doctrine** | Binding rules per area, shipped by ARCAgentStack | Binding - read before working in the area; wins on conflict |
| **ARC Labs** | Architecture, workflow, quality | Prescriptive - MVVM+C, native navigation, Clean Architecture |
| **Axiom** | iOS APIs, diagnostics, performance | Agnóstico - Apple official patterns, comprehensive coverage |
| **Van der Lee** | Education, deep dives | Agnóstico - Teaching concepts, best practices |

---

## Doctrine Skills (Binding, Read First)

The doctrine skills ship with ARCAgentStack, not with this repository. They are the binding
ruleset for their area: read the skill **before** working in it. When a doctrine skill and
any other skill in this index disagree, the doctrine skill wins. The other skills still
apply for API detail and diagnostics.

| Problem involves… | Doctrine skill |
|---|---|
| Any SwiftUI view, screen, form, list, navigation, toolbar, preview | `swiftui-doctrine` |
| Apple HIG, design review, Liquid Glass, iPad idiom, platform rules | `swiftui-doctrine` → `references/platform-rules-ios27.md` |
| async/await, Task, actor, Sendable, isolation, concurrency warnings | `swift-concurrency-strict` |
| Labels, VoiceOver, Dynamic Type, contrast, closing a screen | `ios-accessibility-wcag` |
| A legacy or deprecated API, or migrating old patterns | `swift-modern-apis` |
| Writing or auditing any test, migrating XCTest | `swift-testing-doctrine` |
| `@Model`, `ModelContainer`, `@Query`, migrations, widgets sharing data | `swiftdata-architecture` |
| Auth, tokens, secrets, payments, logging, HTTPS | `apple-app-security` |
| On-device LLM (Apple Intelligence, `@Generable`) | `foundation-models` |
| Any Xcode build, test or preview operation | `arc-mcp-xcode` |

---

## Quick Decision Guide

Read the doctrine skill for the area first (table above), then:

```
What do you need?                         → Primary Skill → Backup
──────────────────────────────────────────────────────────────────────
Behavioral baseline / anti-overengineering → arc-karpathy-guidelines
Architecture (ARC Labs projects)          → arc-swift-architecture
Localization & locale switching           → arc-localization ⭐
SwiftUI general patterns                  → swiftui-expert-skill ⭐
SwiftUI specific (nav, perf, layout)      → axiom:axiom-swiftui
Swift Concurrency (learning)              → swift-concurrency
Swift Concurrency (reference, Swift 6.2)  → axiom:axiom-concurrency ⭐
Testing & TDD methodology                 → arc-tdd-patterns ⭐
iOS 26 / Liquid Glass                     → swiftui-expert-skill + axiom:axiom-design
Apple APIs (specific frameworks)          → axiom:axiom-* + MCP Cupertino
ViewModels (ARC Labs)                     → arc-presentation-layer
Build failures                            → axiom:axiom-build
Data persistence                          → axiom:axiom-data
Performance profiling                     → axiom:axiom-performance
Accessibility audit                       → axiom:axiom-accessibility
Project standards audit (ARC Labs)        → arc-audit ⭐
Pre-merge review                          → arc-final-review
Notes / Obsidian / second brain           → arc-notes-system
```

⭐ = Recommended primary source for this topic

---

## ARC Labs Skills (Internal Standards)

Use for **ARC Labs projects** where consistency with studio standards is required.

| Skill | When to Use |
|-------|-------------|
| `/arc-swift-architecture` | Designing features, setting up layers, MVVM+C, Swift design principles |
| `/arc-presentation-layer` | Views, ViewModels, @Observable, navigation |
| `/arc-data-layer` | Repositories, API clients, DTOs, caching |
| `/arc-tdd-patterns` | Writing tests, Swift Testing, TDD workflow |
| `/arc-quality-standards` | Code review, SwiftLint/Format, documentation |
| `/arc-audit` | Comprehensive project audit (9 domains, A-F grading) |
| `/arc-final-review` | Pre-merge review of branch changes |
| `/arc-workflow` | Git commits, branches, PRs, Plan Mode |
| `/arc-project-setup` | New packages/apps, ARCDevTools, CI/CD |
| `/arc-worktrees-workflow` | Parallel feature development with git worktrees |
| `/arc-memory` | Persistent context across Claude Code sessions (committed `memory/` tree) |
| `/arc-notes-system` | Obsidian-backed `notes/` symlink for operational notes (features, decisions, plans, troubleshooting) — complements `/arc-memory` |
| `/arc-xcode-cloud` | Xcode Cloud setup, ci_scripts, workflow configuration, hour budgeting |
| `/arc-localization` | System-owned app language (standard), String Catalogs, legacy in-app locale switching (nameKey, LanguageManager) |
| `/arc-karpathy-guidelines` | Behavioral baseline: surface assumptions, simplicity first, surgical changes, goal-driven verification |

**Characteristics**:
- Prescriptive (imposes specific patterns)
- MVVM+C with Clean Architecture
- @Observable required (no ObservableObject)
- Native SwiftUI navigation for new apps; ARCNavigation for existing apps and very complex navigation
- Swift Testing (not XCTest)
- Test coverage: minimum 80% (packages and apps), target 100% (packages)

---

## Van der Lee Skills (Education)

Use for **learning** and **general guidance** without architecture constraints.

| Skill | When to Use |
|-------|-------------|
| `swiftui-expert-skill` | SwiftUI patterns, Liquid Glass, animations, general SwiftUI work |
| `swift-concurrency` | Learning async/await, actors, Sendable, migration |

**Characteristics**:
- Agnóstico (no architecture imposed)
- Excellent educational content
- Based on official Apple patterns
- Regular updates for new iOS versions

**Notes**:
- `swiftui-expert-skill` is the best general SwiftUI reference
- `swift-concurrency` now covers Swift 6.2 (`@concurrent`, `NonisolatedNonsendingByDefault`)

---

## Axiom Skills (Comprehensive iOS Coverage)

Use for **specific iOS APIs**, **diagnostics**, and **performance**.

### Router Skills (Start Here)

| Router | Covers |
|--------|--------|
| `axiom:axiom-build` | Build failures, crash logs, Xcode and environment issues, SPM |
| `axiom:axiom-swiftui` | SwiftUI views, navigation, layout, debugging, iOS 26 features, view performance |
| `axiom:axiom-design` | HIG patterns, Liquid Glass, SF Symbols, typography |
| `axiom:axiom-data` | Persistence: SwiftData, Core Data, GRDB, CloudKit, Codable, migrations |
| `axiom:axiom-concurrency` | Async/await, actors, `Sendable`, data races |
| `axiom:axiom-testing` | Swift Testing, XCTest, UI tests, async testing, flaky tests |
| `axiom:axiom-performance` | Profiling, memory, energy, Instruments |
| `axiom:axiom-accessibility` | VoiceOver, Dynamic Type, contrast, WCAG |
| `axiom:axiom-networking` | URLSession, Network.framework |
| `axiom:axiom-integration` | Siri, Shortcuts, widgets, Live Activities, App Intents |
| `axiom:axiom-ai` | Foundation Models, on-device AI |

The plugin has more routers (for example `axiom:axiom-shipping`, `axiom:axiom-xcode-mcp`). Each router loads its own sub-references, so there is no need to name a specialized skill directly.

**Characteristics**:
- Exhaustive coverage (27 routers, 300+ sub-references)
- WWDC 2025 content included
- Diagnostic skills for troubleshooting
- Reference skills for API details

**Tip**: Start with the router for the area; it guides you to the right sub-reference.

---

## MCP Cupertino (Apple Documentation)

Use for **official Apple documentation** and **WWDC sessions**.

```
Available sources:
- apple-docs: Modern Apple API documentation
- samples: Sample code projects
- hig: Human Interface Guidelines
- apple-archive: Legacy guides (Core Animation, Quartz 2D)
- swift-evolution: Swift Evolution proposals
- swift-org: Swift.org documentation
- swift-book: The Swift Programming Language book
- packages: Swift package documentation
```

**When to use**:
- Need official API documentation
- Researching WWDC sessions
- Looking for sample code
- Checking Swift Evolution proposals

---

## Coverage Gaps (What Each Source Lacks)

| Area | ARC Labs | Van der Lee | Axiom |
|------|----------|-------------|-------|
| iOS 26 / Liquid Glass | ❌ | ✅ | ✅ |
| @concurrent (Swift 6.2) | ❌ | ✅ | ✅ |
| Foundation Models (AI) | ❌ | ❌ | ✅ |
| SwiftData advanced | ❌ | ❌ | ✅ |
| Accessibility audit | ⚠️ Mentions | ❌ | ✅ |
| Memory profiling | ❌ | ❌ | ✅ |
| Camera/Vision | ❌ | ❌ | ✅ |
| TDD methodology | ✅ | ❌ | ⚠️ |
| MVVM+C patterns | ✅ | ❌ | ❌ |
| ARCNavigation | ✅ | ❌ | ❌ |

---

## Common Scenarios

### "I'm starting a new ARC Labs feature"
1. `/arc-swift-architecture` for layer structure
2. `/arc-presentation-layer` for ViewModel
3. `/arc-tdd-patterns` for tests

### "My SwiftUI view isn't working"
1. `swiftui-expert-skill` for general patterns
2. `axiom:axiom-swiftui` if still stuck or if it's slow (debugging and performance)

### "I'm getting Swift 6 concurrency errors"
1. `swift-concurrency` for understanding the error
2. `axiom:axiom-concurrency` for specific fixes
3. Check build settings (strict concurrency, upcoming features)

### "I need to implement iOS 26 features"
1. `swiftui-expert-skill` for Liquid Glass basics
2. `axiom:axiom-design` for detailed Liquid Glass implementation
3. `axiom:axiom-swiftui` for the iOS 26 API reference

### "I need to set up CI/CD for an iOS app"
1. `/arc-xcode-cloud` for Xcode Cloud setup (recommended)
2. `/arc-project-setup` for ARCDevTools integration
3. `axiom:axiom-build` if build is failing in CI

### "My build is failing"
1. `axiom:axiom-build` first (environment diagnostics)
2. Check for zombie processes, Derived Data, SPM cache
3. Then investigate code issues

### "I need to add Core Data / SwiftData"
1. `axiom:axiom-data` (router) to choose the approach and load the SwiftData or Core Data reference
2. `/arc-data-layer` for ARC Labs patterns

---

## ARC Labs Agents (Autonomous Executors)

Agents are distinct from skills. Skills load patterns — agents execute tasks autonomously with tools.

| Agent | Model | Trigger Phrases |
|-------|-------|----------------|
| `arc-swift-debugger` | Sonnet | "Build failed", Sendable error, "no such module", test failures |
| `arc-spm-manager` | Haiku | "Add a Swift package", "fix Package.swift", "resolve SPM conflict" |
| `arc-xcode-explorer` | Haiku | "Where is X?", "find all ViewModels", "trace data flow for" |
| `arc-linear-bridge` | Haiku | "Start working on ARC-[N]", "scaffold ticket [issue ID]" |
| `arc-pr-publisher` | Sonnet | "Create a PR", "publish my branch", "I'm ready to merge" |
| `arc-release-orchestrator` | Sonnet | "Prepare a release", "bump version to X.Y.Z", "ship vX.Y.Z" |
| `arc-testflight` | Haiku | "Send to TestFlight", "create beta build", "add testers", "distribute beta" |
| `arc-aso` | Sonnet | "Optimize my App Store listing", "ASO audit", "improve my keywords", "write release notes" |
| `arc-swiftdata-migration` | Sonnet | "Add a SwiftData attribute", "rename a model property", "SwiftData migration crash", "VersionedSchema" |
| `arc-dependency-auditor` | Haiku | "Audit my dependencies", "check for outdated packages", "dependency health check" |

See `AGENTS.md` for complete agent documentation.

---

## Priority Order

When multiple skills could apply:

1. **Environment/Build** (axiom:axiom-build) - Fix environment before debugging code
2. **Architecture** (arc-swift-architecture, axiom:axiom-swiftui) - Determine HOW to structure
3. **Implementation** (specific skills) - Guide specific feature work
4. **Quality** (arc-quality-standards, arc-tdd-patterns) - Review and test

---

## Version Information

| Skill Source | Last Updated | Key Features |
|--------------|--------------|--------------|
| ARC Labs | Apr 2026 | MVVM+C, Swift Testing, @MainActor @Observable (app targets), app/package distinction, /arc-audit |
| Van der Lee | Feb 2026 | iOS 26, Swift 6.2, Liquid Glass |
| Axiom | Feb 2026 | WWDC 2025, iOS 26, @concurrent |

---

**Note**: This index reflects the current state of skills. As iOS evolves, check for updates to each skill source.
