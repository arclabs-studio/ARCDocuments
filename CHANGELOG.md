# Changelog

All notable changes to ARCKnowledge will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **Stale names and facts cleaned up** — Axiom skills use the current router names (`axiom:axiom-build`, `axiom:axiom-swiftui`, `axiom:axiom-design`, `axiom:axiom-data`, …) in `Skills/skills-index.md`, `CLAUDE.md`, `arc-final-review`, `arc-presentation-layer` and `arc-audit`; the index drops its table of per-topic skills, because each router loads its own sub-references. `Tools/agent-tools.md` describes the Axiom plugin correctly. `arc-release-orchestrator` gives apps their own flow: `release/X.Y.Z` from `develop`, one PR into `main`, then a sync of `develop`; packages keep the `develop → main` release PR. `Quality/package-structure.md` is translated into English and its navigation package tree shows the real flat layout of ARCNavigation. The `arc-audit` grading criteria and the remaining Spanish in `Skills/skills-index.md` are translated. `arc-project-setup`, `CLAUDE.md` and `Projects/packages.md` list ARCPurchasing, ARCAuthentication and ARCDistribution.
- **Monetization guides match ARCPurchasing** — the purchasing guides are checked against the ARCPurchasing API on `develop`. Each app chooses its provider: StoreKit 2 in the core `ARCPurchasing` product, or RevenueCat in `ARCPurchasingRevenueCat`; RevenueCat-only steps are marked. `integration-guide.md` uses the real `configure(with:provider:analytics:)`, `PurchaseConfiguration` without an API key, the provider factories, the six `PurchaseResult` cases and the real `ARCPaywallView` initializer, and states that the package ships no mocks. `paywall-patterns.md` shows the real `.presentARCPaywall` and `.presentARCPaywallIfNeeded` signatures; `.arcPaywallFooter()` does not exist and is removed, the footer pattern stays. `tools-references.md` lists the 16 real `PurchaseEvent` cases and where the package emits each one, and its analytics example lives in the Data layer. `pricing-strategy.md` no longer claims trial events. `Projects/packages.md`, its `arc-project-setup` reference copy and `arc-spm-manager` follow it.
- **ARCDevTools guide matches the real repository** — `Tools/arcdevtools.md` is checked against ARCDevTools and no longer describes options, files or values that do not exist. SwiftLint and SwiftFormat are installed with `make tools` at the versions pinned in `configs/tool-versions`, not with Homebrew. The guide documents the real setup options (`--force`, `--all-workflows`), the configuration contract (`.arc-tool-versions` and `.swiftlint.base.yml` are refreshed on every run; `.swiftlint.yml` and `.swiftformat` belong to the project), the real SwiftLint and SwiftFormat values, the installed workflows, the protected-branch check in the pre-push hook and the skills and agents the setup links. The invented `--type` option and the "Pre-push Hook Fails" section are removed. Copied Makefile and workflow blocks are replaced by short descriptions that point to the real files. Updating ARCDevTools pins a release tag. The "Xcode Integration" section is removed: its build phase ran whatever SwiftLint Homebrew had installed and ARCDevTools documents no build phase. `arc-project-setup`, `arc-quality-standards`, the README template in `Quality/readme-standards.md` and the ARCDevTools section of `Projects/apps.md` follow it.
- **`no_print` documented again** — ARCDevTools now ships the `no_print` SwiftLint rule, so `Tools/arcdevtools.md`, `Quality/code-style.md` and `arc-quality-standards` list it. A `print(` call in code fails lint; comments, documentation comments and string literals are not matched.
- **Code style guide matches the ARCDevTools configuration** — `Quality/code-style.md` no longer prints its own `.swiftlint.yml` and `.swiftformat`, which differed from the files ARCDevTools installs. It states the real values and points to `ARCDevTools/configs/`: file length 500/1000, function body length 50/100, type body length 300/500, `--type-attributes prev-line`, `--closingparen same-line` and `--extensionacl on-extension`. The limits for parameter count, cyclomatic complexity and nesting are removed because ARCDevTools does not configure them. Installation uses `arcdevtools-setup` and `make tools`, usage uses `make lint`, `make format` and `make fix`, and the pre-commit section describes the installed hook. `arc-quality-standards` follows it.
- **Skill reference copies resynced** — the 25 copies under `.claude/skills/*/references/` match their source guides in `Architecture/`, `Layers/`, `Projects/`, `Quality/`, `Tools/` and `Workflow/` again. Links to other directories are absolute ARCKnowledge URLs, as before, so they resolve from the skill folder. The copies no longer name studio apps.
- **No app names in the guides** — ARCKnowledge describes standards for any app on Apple platforms and no longer names the studio's apps. Examples use `MyApp` as the app name and `ARC-123` as the ticket id; the product catalogue in `Projects/apps.md`, the app list in `CLAUDE.md` and the per-app Linear keys in `Workflow/git-branches.md` are removed. The `Restaurant` example domain stays. `INTERNAL-USE.md` covers all current and future studio products without listing them.
- **SwiftData persistence** — `Layers/data.md` and `arc-data-layer` replace the local data source that stored a `ModelContext` and converted `@Model` to DTO. The `@Model` is the domain model, the repository is a `@ModelActor actor` created off the main actor, only `Sendable` values or `PersistentIdentifier` cross actors and views read with `@Query`. Adds the container rules, a migration classification table (lightweight, custom, destructive) and a note to check `@Query` refresh on deployment targets earlier than 27. `arc-final-review` checks SwiftData instead of Core Data. `swiftdata-architecture` is the binding rule.
- **Testing doctrine** — `Quality/testing.md` and `arc-tdd-patterns` state the single principle (observable behavior against an independent oracle), the rule "if a test would pass whenever the code compiles, delete it", the five-question gate and the list of tests never to write. Repository tests run the real pipeline with `URLProtocol` transport and an in-memory `ModelContainer`. The `xcodebuild` section of `Quality/testing.md` is marked as CI only. `swift-testing-doctrine` is the binding rule.
- **Xcode MCP is the default for agents** — `Tools/spm.md`, `Tools/xcode.md`, `Quality/testing.md`, `Workflow/git-branches.md`, `arc-tdd-patterns` and `arc-final-review` tell agents to build and test through the Xcode MCP. The CLI commands stay as the CI and Makefile path, used locally only when the user asks for the CLI by name. `Workflow/git-commits.md` no longer claims the pre-commit hook runs tests.
- **Plan Mode trigger and persisted plans** — Plan Mode applies from 3 files, or for any change to schemas, auth, payments, concurrency or navigation. The approved plan is written to repo Markdown, an ADR in `docs/migrations/` or the Linear issue. `Workflow/plan-mode.md` and `arc-workflow` follow it; the "Medium (Consider Plan Mode)" tier is removed.
- **Release flow by project type** — `release/*` branches are for apps only. ARC packages release with a PR `develop → main` and an annotated tag on `main`. Documented in `Workflow/git-branches.md` and `arc-workflow`.
- **PR title format** — `[CATEGORY][TICKET-ID] Title` everywhere; `arc-pr-publisher` and the examples in `Workflow/git-branches.md` no longer show `Feature/TICKET-ID: …`. Matches the `github_create_pr` tool of ARCLinearGitHub-MCP.
- **Doctrine skills in the skills index** — `Skills/skills-index.md` routes to the ARCAgentStack doctrine skills first and states that they win on conflict.
- **Navigation standard** — new apps use native SwiftUI navigation (`NavigationStack` + `NavigationLink(value:)` + `navigationDestination`); routes are `Hashable` values and navigation state lives in an `@Observable @MainActor` type per scene only when deep links or state restoration need it. ARCNavigation stays for existing apps, which do not migrate, and for new apps with very complex navigation when agreed at planning time. `Architecture/mvvm-c.md` is rewritten around both paths; `Layers/presentation.md`, `Projects/apps.md`, `CLAUDE.md`, `arc-swift-architecture`, `arc-presentation-layer`, `arc-audit` and `arc-final-review` follow it.
- **Navigation after an async result** — in apps on native navigation the ViewModel returns the outcome of the work and the view navigates (`dismiss`, or appending to the path). The ViewModel never receives the navigation state type. Documented in `Architecture/mvvm-c.md`, following Apple's samples.
- **Composition root** — dependencies are created once at the app entry point in `AppDependencies`, which holds no navigation state and builds no views. The `AppCoordinator` that created dependencies and built views, `Router.shared` and the `ViewModel.create()` factories are removed.
- **View sections as `struct` views across the guides** — examples in `Layers/presentation.md`, `Projects/apps.md` and `arc-presentation-layer` no longer use `private var section: some View`.
- **Critical Rule 1 wording** — business rules live in Use Cases; a ViewModel holds presentation logic only. The same wording is used in the guides, skills and checklists.
- **Business rules vs presentation logic** — `CLAUDE.md` defines what stays in a ViewModel (input checks, shaping values for display, calling Use Cases) and what belongs in a Use Case. SwiftData writes go through a Use Case and a `ModelActor` repository.
- **View sections are `struct` views** — the private-extension rule (Critical Rule 15) covers private methods only; `CLAUDE.md` no longer shows a `private extension` with `some View` properties as correct.
- **`Quality/api-keys.md`** — Keychain is the standard for runtime secrets; obfuscation is reduced to a note.
- **Baseline raised to iOS 26, Swift 6.2 and Xcode 26** — package manifest templates use `swift-tools-version: 6.2` and `.v26` platforms; README, DocC and review templates state iOS 26.0+ / Swift 6.2+ / Xcode 26.0+; the Xcode deployment target is 26.0. Existing packages and apps on tools 6.0+ and iOS 18 stay valid until they migrate. CI runner images, Xcode paths and simulator names in the examples are unchanged and follow the ARCDevTools workflows.
- **Coverage rule unified** — every guide and skill now states the same rule: CI fails below 80% in packages and apps; packages target 100% and CI warns below it. Replaces the previous figures (60% minimum for apps, 100% required for packages).
- **`@MainActor` guidance aligned with Critical Rule 14** — removed the remaining "per-method only" statements in `CLAUDE.md`, `Layers/presentation.md`, `arc-final-review` and `arc-swift-architecture`. App-target ViewModels are `@MainActor` at class level; package types stay `nonisolated` with justified `@MainActor`. App targets and UI-only packages default to `MainActor` isolation.
- **Localization keys follow Apple's String Catalog guidance** — the key is the English source text and view literals are not wrapped in `String(localized:)`. Identifier keys exist only as Xcode-generated symbols. Existing apps keep their keys and do not migrate.
- **The system owns the app language** — `Quality/localization.md` and `arc-localization` now state the standard for new apps: no in-app language picker, `LocalizedStringResource` for text exposed outside views, and, in packages, an own String Catalog with `bundle: #bundle` only for generic strings that read the same in every app; app-specific wording enters as a `LocalizedStringResource` parameter. In-app language switching (`LanguageManager`, `nameKey`, `String(localized:locale:)` navigation titles) is marked as legacy for apps that already use it.

### Fixed

- **Stray code fence in `Quality/code-style.md`** — an extra closing fence after the multiline-declaration example made the "Naming Conventions" heading and the start of "Types" render as a code block. Removed in the guide and in its `arc-quality-standards` reference copy.
- **Leftovers of the SwiftData and testing batch** — repository examples in `Layers/data.md`, `arc-data-layer`, `Projects/apps.md` and `Architecture/clean-architecture.md` no longer inject a `localDataSource`; they coordinate a remote data source and an in-memory cache, and persisted data goes through the `@ModelActor` repository. `Layers/data.md` defines `RestaurantSync` and rewrites "Mistake 2" and the offline-first strategy. `Architecture/solid-principles.md` no longer shows a Core Data view context behind a singleton. `Quality/testing.md` and `arc-tdd-patterns` drop the initial-state and display-name examples, use Given-When-Then and list data pipeline tests as integration tests.
- **App coverage in `Quality/testing.md`** — the table that still showed 60% minimum for apps is replaced by the unified rule (80% minimum).
- **Forbidden constructs in examples** — implicitly unwrapped optionals in the composition root, `MockRouter … @unchecked Sendable` and `as! Router<AppRoute>` are gone. `Router` is a `final class`, so ViewModel navigation tests use a real `Router` and assert on `currentRoutes`.
- **The ten remaining agents** — tools use the real `mcp__arc-workflow__*` namespace and parameter names; build and test steps go through the Xcode MCP; nonexistent `axiom-*` skill names replaced; models use aliases; `arc-release-orchestrator` follows the release rule (`develop → main` PR, annotated tag on `main`) and no longer edits `project.pbxproj`; the SwiftData migration test template opens one on-disk store instead of two in-memory containers.
- **Examples no longer use forbidden APIs** — code samples now use `.formatted()` instead of `DateFormatter` and `String(format:)`, and `Date(_:strategy:)` instead of `ISO8601DateFormatter`. The forbidden-API table points to typed notification observers first, and the `didBecomeActive` sample uses `scenePhase`. The test tree no longer lists `XCTestCase+Helpers.swift`, and the SwiftLint inline-disable sample no longer shows a force cast.
- **Package manifest template** — removed the redundant `.enableUpcomingFeature("StrictConcurrency")`; `swiftLanguageModes: [.v6]` already enables complete checking.
- **`ci_scripts/` location** — `Tools/xcode.md` and `arc-xcode-cloud` now place the folder next to the `.xcodeproj` or `.xcworkspace`, as Xcode Cloud requires.
- **Leftovers of already-decided rules** — the old app coverage table (60%/80%) in `arc-tdd-patterns`, per-method `@MainActor` on app ViewModel examples, the "unnecessary `@MainActor`" review item, force unwraps and a force cast in examples marked as correct, `Color("BrandPrimary")`, `Color+Hex.swift`, `UINavigationBar.appearance()` and a Swift 6.0 / iOS 17 requirements table.
- **Demo app folder** — every guide now uses `Examples/[PackageName]DemoApp`, as the packages do.
- **`arc-karpathy-guidelines`** — the "skip the protocol" advice no longer applies to injected dependencies.

### Removed

- **Agents `arc-swift-tdd` and `arc-swift-reviewer`** — retired in favour of `arc-test-engineer` and `arc-constitution-review`, the checkpoints the constitution names. Projects that already ran `arcdevtools-setup` keep two dangling symlinks until they run it again.
- **Dot-notation key convention** (`feature.screen.element`), the hand-written `Localizable.xcstrings` JSON examples, the `NSLocalizedString` examples and the SwiftGen recommendation in `Tools/xcode.md` and `Quality/ui-guidelines.md`.

## [1.0.0] - 2026-08-20

First public release of **ARCKnowledge**.

ARC Labs Studio re-baselined every package at `1.0.0` for its first product launch. The pre-launch version history (1.0.0 → 2.16.0) never corresponded to a release the studio stood behind; those tags and GitHub Releases have been removed and the notes are preserved below under [Pre-1.0 history](#pre-10-history-untagged).

### Added

- **`INTERNAL-USE.md`** — documents ARC Labs Studio's self-grant for commercial use of its own products under the new licence.

### Changed

- **License** — relicensed from MIT to [PolyForm Noncommercial 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). Source-available and free for non-commercial use; commercial use requires a separate licence from ARC Labs Studio. ARC Labs Studio's own products are covered by an internal grant — see `INTERNAL-USE.md`.

---

## Pre-1.0 history (untagged)

Everything below predates the 1.0.0 baseline. The version numbers are retained for traceability only — no tag or release exists for any of them.

### [2.16.0] - 2026-08-10

#### Fixed

- **Dead links across the knowledge base** — `markdown-link-check`, run with the same config ARC CI uses, reported 30 dead links. Now 0.
  - The copies under `.claude/skills/*/references/` sit at a different directory depth than the top-level docs they mirror, so every relative `../TopDir/...` link in them resolved to a path that does not exist (21 of the 30). Rewritten to absolute ARCKnowledge URLs, which resolve from any depth and stay correct when a skill is symlinked into a consumer project.
  - `Monetization/integration-guide.md` and `paywall-patterns.md` reached ARCPurchasing through `../../../ARCPurchasing/...` and `../../Packages/ARCPurchasing/...`, neither of which can resolve from inside this repo. Now absolute URLs.
  - The GitHub org slug is `arclabs-studio`. Both `ARCLabsStudio` and `arclabs` were in use and both 404 — fixed in links and in the `Package.swift` examples.
  - Rotted external URLs: `xcode/building-from-the-command-line` → `xcode/building-and-running-an-app` (retired by Apple); `xcodebuildsettings.com` → `developer.apple.com/documentation/xcode/build-settings-reference` (site no longer resolves); the git-tower branching chapter moved.
  - `Quality/readme-standards.md` linked to a private app repository as an app README example, so an unauthenticated checker could only ever see 404. The hyperlink is gone.

#### Added

- **`AGENTS.md`** — new top-level "Xcode Tooling Policy" section: the `xcode` MCP (`xcrun mcpbridge`) is the default for all build/test/archive/simulator/log work; `xcodebuild` via shell is forbidden unless the user explicitly names it (`xcodebuild`, `Xcode CLI`, `command-line build`, `headless build`); the deprecated `XcodeBuildMCP` server is removed studio-wide and any tool that still resolves it must surface the stale config instead of running it. Mirrors the policy in `ARCAgentStack/skills/mcp/arc-mcp-xcode/SKILL.md` so non-Claude agents (Codex CLI, Cursor, future tooling) read the same rule. Reinforces the original 2.13.1 introduction by making the prohibition explicit.
- **`Quality/api-keys.md`** — "Client Secrets & API Keys" standard: the real-secret vs client-public decision tree, the xcconfig → `Info.plist` → `ARCStorage.ConfigurationValue` pattern, optional light obfuscation via `ARCDevTools/scripts/key-obfuscator.swift`, provider-side key restrictions (Firebase/GCP bundle-ID + API restrictions, App Check), and a per-app checklist.
- **`.claude/skills/arc-quality-standards/`** — added `references/api-keys.md` and a SKILL.md entry so the skill surfaces the API-keys standard.

#### Changed

- **`AGENTS.md`** — `arc-spm-manager` row in the "Master Table — Skills and MCPs per Agent" updated from `xcode (mcpbridge)` to `xcode (mcpbridge — never xcodebuild)` so the prohibition appears in the at-a-glance matrix.
- **`README.md`** — documentation structure and `arc-quality-standards` index updated to include `api-keys.md` (and the existing `localization.md`).
- **`.claude/agents/arc-testflight.md`** — aligned with the tag-push Xcode Cloud pipeline.

#### Context

The entries above under Added and Changed were merged to `main` before this release but never carried a version number — the last tag was `v2.13.1`, so `2.14.0` and `2.15.0` exist in this file without corresponding tags or GitHub releases. `v2.16.0` is the first tag that actually contains them. The two missing tags were left alone rather than backfilled with today's date; see the release notes for `v2.16.0`.

---

### [2.15.0] - 2026-05-12

#### Added

- **`CLAUDE.md`** — Critical Rules #16 (Zero Warnings) and #17 (Modern APIs Only) added to "Critical Rules (Never Break)" list.
- **`.claude/skills/arc-quality-standards/SKILL.md`** — "Zero Warnings Policy" subsection at top of Instructions; "Forbidden / Deprecated APIs → Modern Equivalents" extends the deprecated-API code block with Foundation, UIKit, concurrency, and ARCAnimation rows. Version bumped 3.0.0 → 3.1.0.
- **`Quality/code-style.md`** and **`.claude/skills/arc-quality-standards/references/code-style.md`** — "Zero Warnings Policy" subsection under `## 🛠️ Tooling`; new `## 🚫 Forbidden APIs → Modern Equivalents` section with full mapping table. Checklist updated with zero-warnings and forbidden-API entries.
- **`.claude/skills/arc-audit/SKILL.md`** — Domain F (Code Style) gains two checks: zero-warnings and forbidden-API scan with grep commands for `DateFormatter`, `addObserver+selector`, `nonisolated(unsafe)`, `DispatchQueue.main`.
- **`.claude/skills/arc-final-review/SKILL.md`** — New "Code Style" verification gate with zero-warnings and forbidden-API grep.

#### Context

Inspired by resources which ships Zero Warnings and Modern-API enforcement as top-level global rules. Swift 6 strict concurrency converts many warnings into errors, making this policy increasingly important for upgrade readiness. The forbidden-API table consolidates rules that were previously scattered (some in arc-quality-standards SKILL.md, some implied by other guidelines) into a single, scannable reference.

---

### [2.14.0] - 2026-04-13

#### Changed

- **`CLAUDE.md`** — Rule #14 rewritten from "No Blanket @MainActor" to "`@MainActor` Placement — Match the Module": app targets use `@MainActor @Observable final class` at class level; Swift packages use `nonisolated` by default with `@MainActor` only when justified. Build setting (`SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor`) documented as valid alternative for apps, with explicit annotation recommended for ARC Labs projects. Updated MVVM+C code example and Concurrency Guidelines section accordingly.
- **`Layers/presentation.md`** — "@MainActor Placement" section rewritten from "Why Methods, Not the Class" to "App ViewModels vs Package Code" with WWDC 2025-268 / 306 citations, Landmarks `ModelData` pattern, and guidance on justified uses of `@MainActor` in packages.
- **`Architecture/swift-design-principles.md`** — Updated Principle 5 code examples: app ViewModel now shows class-level `@MainActor`; counter-example updated from "blanket @MainActor hurts performance" to "package reusable class forced to main actor (wrong for library consumers)".
- **`.claude/skills/arc-presentation-layer/SKILL.md`** — Updated frontmatter description, View Structure (removed `@State`, now `let viewModel`), ViewModel example (class-level `@MainActor`), and "Creating a new feature screen" step 2.
- **`.claude/skills/arc-swift-architecture/SKILL.md`** — Updated ViewModel example and Concurrency Guidelines section.
- **`.claude/skills/arc-audit/SKILL.md`** — Removed grep checks that flagged class-level `@MainActor` as a violation (incorrect for app targets). Updated Domain I checklists and example report to reflect the corrected guidance. Added grep for `@MainActor` in Domain/Data layers (which is always wrong) as replacement check.
- **`Skills/skills-index.md`** — Updated ARC Labs version entry to remove "@MainActor per-method" and reflect the app/package distinction.
- **`.claude/skills/arc-presentation-layer/references/presentation.md`** — Synced with `Layers/presentation.md`.
- **`.claude/skills/arc-swift-architecture/references/swift-design-principles.md`** — Synced with `Architecture/swift-design-principles.md`.

#### Context

Discovered during a Swift 6 concurrency audit of an app. ARCKnowledge's previous "No Blanket @MainActor" rule was based on a misreading of WWDC 2025-268: the "progressive" model Apple describes means *starting on the main actor and moving work off*, not *adding @MainActor incrementally per method*. WWDC 2025-306 (Landmarks sample) confirms the class-level pattern. The previous per-method guidance remains correct for **Swift packages**, where callers may be on any actor — the key distinction is app target vs. reusable package.

---

### [2.13.1] - 2026-03-28

#### Added
- **`Tools/agent-tools.md`** — Comprehensive reference for AI agents covering community skills (SwiftUI, Swift Concurrency, SwiftData, Swift Testing), MCPs (XcodeBuildMCP, ARC Linear GitHub, Firebase), and Claude Code plugins (swift-lsp, axiom, slack); includes skill load order and instructions for adding new skills

#### Changed
- **`CLAUDE.md`** — Added "Additional Tools" section linking to `Tools/agent-tools.md` for community skills, MCPs, and Claude Code plugins

---

### [2.13.0] - 2026-03-25

#### Added
- **`/arc-localization` skill** (`.claude/skills/arc-localization/`) — Localization standards for ARC Labs Studio apps and packages: in-app locale switching, String Catalogs, `nameKey` pattern for domain entities, `LocalizedStringKey` vs `String(localized:)`, navigation title localization, and `LanguageManager` pattern
- **`Quality/localization.md`** — Comprehensive localization reference document covering String Catalogs, `nameKey` pattern, `LanguageManager`, and testing strategies

#### Changed
- **`Skills/skills-index.md`** — Added `arc-localization` skill entry

---

### [2.12.0] - 2026-03-24

#### Added
- **Claude GitHub Actions workflows** (`.github/workflows/`) — `claude.yml` responds to `@claude` mentions in issues/PRs; `claude-code-review.yml` runs automated PR code reviews following ARC Labs Swift standards
- **`/arc-worktrees-workflow` skill** — Parallel development workflow using git worktrees
- **`/arc-memory` skill** — Memory directories system for persistent context across sessions
- **`/arc-final-review` skill** — Pre-merge quality checks inspired by Staff iOS Engineer review patterns; invokes Axiom skills by domain; produces prioritized finalization plan
- **`/arc-audit` skill** — Full project compliance audit against all ARCKnowledge standards
- **`/arc-xcode-cloud` skill** — Xcode Cloud CI/CD setup and configuration workflows
- **iOS 26 Liquid Glass patterns** in `arc-presentation-layer` — `.glassEffect` modifier, backward-compatible glass implementations, tinting patterns, toolbar Liquid Glass treatment
- **`@Previewable` macro patterns** in `arc-presentation-layer` — SwiftUI preview best practices for iOS 18+
- **`Skills/skills-index.md`** — Comprehensive routing guide mapping tasks to skill sources (ARC Labs, Van der Lee, Axiom), decision matrix, and coverage gaps
- **`Architecture/swift-design-principles.md`** cross-references added to `solid-principles.md` and `protocol-oriented.md`
- **Security patterns** added to `.gitignore` for ARC Labs projects

#### Changed
- **All ARC Labs skills** aligned with Anthropic skill guide format (`arc-final-review`, `arc-audit`, `arc-memory`, `arc-worktrees-workflow`, `arc-data-layer`, `arc-tdd-patterns`, `arc-presentation-layer`, `arc-workflow`, `arc-swift-architecture`, `arc-quality-standards`, `arc-project-setup`)
- **`CLAUDE.md`** — Comprehensive rewrite as primary agent guide; updated ViewModel/UseCase/concurrency patterns; `@MainActor` per-method annotation; multiline formatting and private extension patterns; grouped UseCase pattern with `Sendable` conformance; surfaced Swift design principles
- **`Layers/presentation.md`** — `@MainActor` placement guidance updated; ViewModel examples use `private extension` pattern with per-method annotation
- **`Architecture/mvvm-c.md`** — Added `@Environment` for Router clarification note
- **`Skills/skills-index.md`** — Added Agents section with routing table for all 12 agents; added `arc-xcode-cloud` and new review skills

#### Fixed
- **`arc-spm-manager`** — Corrected GitHub org URL (`arcdevtools` → `arclabs-studio`); added ARCPurchasing and ARCAuthentication to known packages table

---

### [2.11.0] - 2026-03-21

#### Added
- **`Layers/presentation.md`** — `@MainActor` placement deep dive: explains why method-level annotation is preferred over class-level, with Swift 6.2 SE-0466 note on `DefaultIsolation = @MainActor` for app targets vs packages
- **`Layers/presentation.md`** — Dependency Injection Strategy section: decision matrix for init injection vs `@Environment`, documents when to use `@Environment` for `@Observable` models (Router, UserSession) vs init injection for Domain/Data layers
- **`Architecture/mvvm-c.md`** — Added `@Environment` for Router clarification note explaining why Router uses environment in Views but init injection in ViewModels
- **`Architecture/swift-design-principles.md`** — Minor cross-reference improvements

#### Changed
- **`Layers/presentation.md`** — ViewModel examples updated: removed blanket `@MainActor` from class, moved to `private extension` pattern with per-method `@MainActor` annotation
- **`.claude/skills/arc-swift-architecture/references/`** — Synced all reference documents with updated Layers and Architecture content
- **`CLAUDE.md`** — Updated `@MainActor` quick reference to reflect per-method annotation pattern

---

### [2.10.0] - 2026-03-19

#### Added
- **`Architecture/swift-design-principles.md`** — Foundational document defining ARC Labs' technical position on Swift software design. Six principles expressed in Swift's native vocabulary: Value Semantics by Default, Protocol-Driven Abstraction, Composition Over Inheritance, Well-Defined Ownership, Structured Concurrency, and Compile-Time Correctness. Includes honest SOLID mapping table showing which principles are reinforced, transformed, or dissolved in Swift, plus anti-patterns section.

#### Changed
- **`Architecture/solid-principles.md`** — Added ARC Labs context note referencing `swift-design-principles.md` as the interpretive lens
- **`Architecture/protocol-oriented.md`** — Added cross-reference to `swift-design-principles.md`
- **`CLAUDE.md`** — Updated Technical Principles section: replaced bare "SOLID Principles" entry with reference to the six Swift design principles and `swift-design-principles.md`
- **`.claude/skills/arc-swift-architecture/SKILL.md`** — Replaced "SOLID Principles Quick Guide" with "Swift Design Principles" section; added `swift-design-principles.md` as primary reference
- **`.claude/skills/arc-swift-architecture/references/`** — Added `swift-design-principles.md` reference copy for skill context
- **`Skills/skills-index.md`** — Updated arc-swift-architecture entry to mention Swift design principles
- **`README.md`** — Added `swift-design-principles.md` to Architecture directory listing and arc-swift-architecture skill files

---

### [2.9.0] - 2026-03-14

#### Added
- **ARC Labs Subagents system** (`AGENTS.md`, `.claude/agents/`) — 12 autonomous agents that invoke skills dynamically
  - **arc-swift-tdd** (sonnet) — TDD implementation, writes tests before code
  - **arc-swift-reviewer** (sonnet) — Delegated code review, structured report
  - **arc-swift-debugger** (sonnet) — Build/test failure diagnosis, environment-first
  - **arc-spm-manager** (haiku) — Package.swift management and verification (ARCPurchasing, ARCAuthentication added)
  - **arc-xcode-explorer** (haiku) — Read-only codebase navigation and architecture mapping
  - **arc-linear-bridge** (haiku) — Linear ticket to Swift test scaffolding + branch creation
  - **arc-pr-publisher** — Validates pre-PR checklist, creates GitHub PR, links Linear ticket, updates issue to "In Review"
  - **arc-release-orchestrator** — Bumps version, updates CHANGELOG, creates release branch and PR
  - **arc-testflight** — Orchestrates archive → upload → TestFlight configuration and tester groups
  - **arc-aso** — App Store Optimization, orchestrates 8 ASO skills, produces ready-to-upload metadata
  - **arc-swiftdata-migration** — High-risk schema migration agent, test-before-code, confirms before breaking changes
  - **arc-dependency-auditor** — Read-only SPM dependency audit across project ecosystem

#### Changed
- **arc-linear-bridge** — Added `mcp__ARC_Linear_GitHub__github_create_branch` tool; creates branch after scaffolding
- **arc-spm-manager** — Fixed GitHub org URL (`arcdevtools` → `arclabs-studio`); added ARCPurchasing and ARCAuthentication to known packages table
- **Skills/skills-index.md** — Added Agents section with routing table for all 12 agents

---

### [2.8.0] - 2026-03-12

#### Added
- **arc-xcode-cloud skill** (`.claude/skills/arc-xcode-cloud/`) - Complete Xcode Cloud CI/CD setup guidance: ci_scripts configuration, recommended workflows (CI, PR validation, Release), environment variables, private SPM authorization, and 25-hour budget strategy
- **Claude GitHub Actions workflows** - `claude.yml` for @claude mentions in issues/PRs and `claude-code-review.yml` for automated PR code reviews
- **arc-worktrees-workflow skill** - Parallel feature development with git worktrees
- **arc-memory skill** - Persistent context across Claude Code sessions
- **arc-final-review skill** - Pre-merge quality checks inspired by Staff iOS Engineer review patterns

#### Changed
- **CLAUDE.md** comprehensive agent guide rewrite with full architecture patterns
  - Progressive concurrency model (`@MainActor` only per-method, never blanket on class)
  - Grouped Use Case pattern with action enums
  - Private extension pattern enforcement
  - Multiline declaration alignment rules
  - ARCKnowledge submodule chain documentation
  - Skills routing table with Axiom and Van der Lee complementary skills
  - Critical rules expanded to 15
- **arc-presentation-layer skill** - Added iOS 26 Liquid Glass material effects, `@Previewable` macro, toolbar glass treatment, backward-compatible glass implementations
- **arc-swift-architecture skill** - Added Use Case grouping patterns, ISP examples, concurrency guidelines
- **Skills/skills-index.md** - Updated routing guide with arc-xcode-cloud and CI/CD scenario
- **Tools/xcode.md** - Added Xcode Cloud section with quick setup guide
- **Architecture and layer documentation** - Updated ViewModel/UseCase patterns, `@MainActor` per-method examples, Sendable conformance

---

### [2.7.0] - 2026-02-22

#### Changed
- **All 11 skills aligned with Anthropic's official skill guide** (Feb 2026)
  - Rewritten `description` fields with concise trigger phrases
  - Added `metadata` blocks (author, version) to all skills
  - Renamed section headings (`Instructions`, `References`, `Common Mistakes`, `Examples`)
  - Added `## Examples` sections with concrete usage scenarios
  - Removed `**INVOKE THIS SKILL**` blocks from descriptions
- **23 supplemental files moved to `references/` subdirectories** for progressive disclosure
  - `arc-data-layer`, `arc-tdd-patterns`, `arc-presentation-layer` (1 file each)
  - `arc-workflow` (3 files), `arc-swift-architecture` (6 files)
  - `arc-quality-standards` (6 files), `arc-project-setup` (5 files)
- **Skills updated**: arc-final-review, arc-audit, arc-memory, arc-data-layer, arc-tdd-patterns, arc-presentation-layer, arc-workflow, arc-swift-architecture, arc-quality-standards, arc-project-setup, arc-worktrees-workflow

---

### [2.6.0] - 2026-02-19

#### Added
- **arc-audit skill** (`.claude/skills/arc-audit/`) - Comprehensive project compliance audit against all ARCKnowledge standards
- **ARC Labs security patterns** in `.gitignore` - Protects sensitive files from accidental commits

#### Changed
- **CLAUDE.md** major expansion with detailed architecture patterns
  - Progressive concurrency model (`@MainActor` only where needed, not blanket)
  - Grouped Use Case pattern with action enums
  - Private extension pattern enforcement (all private methods in `private extension`)
  - Multiline declaration alignment rules (first param on same line)
  - Enhanced critical rules (15 rules, up from 13)
- **arc-swift-architecture skill** - Added Use Case grouping patterns, ISP examples, concurrency guidelines
- **arc-presentation-layer skill** - Enhanced ViewModel patterns with progressive `@MainActor`
- **arc-quality-standards skill** - Added audit checklist sections
- **arc-tdd-patterns skill** - Enhanced testing patterns and coverage requirements
- **arc-final-review skill** - Refined review workflow
- **Layers/domain.md** - Expanded Domain layer documentation with grouped Use Cases and business rules
- **Quality/code-style.md** - Updated with private extension pattern and multiline alignment rules
- **Skills/skills-index.md** - Updated routing guide

---

### [2.5.0] - 2026-02-06

#### Added
- **Swift 6 Concurrency Testing Patterns** - @MainActor isolation, mock extension isolation, tag centralization
- **Clean Architecture Learnings** from an app audit
  - @Observable + lazy var incompatibility patterns (use IUOs + init)
  - Composition Root pattern for AppCoordinator DI
  - Interface Segregation: Reader/Writer protocol separation for repositories
  - Pure Use Cases (stateless, no dependencies)
  - Real-world ISP example with Toggle/Get/Filter use cases
- **Mock Factory Best Practices** - avoiding false matches, Swift 6 compatibility

#### Changed
- Updated `arc-presentation-layer` skill with @Observable/lazy var patterns
- Updated `arc-swift-architecture` skill with ISP examples and Composition Root
- Updated `arc-tdd-patterns` skill with Swift 6 testing patterns
- Updated `Layers/presentation.md` with comprehensive ViewModel patterns
- Updated `Quality/testing.md` with Swift 6 mock isolation patterns

---

### [2.4.0] - 2026-02-05

#### Added
- **arc-final-review skill** (`.claude/skills/arc-final-review/`) - Comprehensive pre-merge quality check
  - Analyzes changes by domain (SwiftUI, Concurrency, Data, Architecture)
  - Invokes specialized Axiom skills for each domain
  - Generates prioritized finalization plan with verification gates
  - Identifies tech debt cleanup items
  - Provides merge recommendation

#### Changed
- Updated CLAUDE.md with arc-final-review skill in the workflow documentation

---

### [2.3.0] - 2026-02-03

#### Added
- **Skills Index** (`Skills/skills-index.md`) - Comprehensive guide for choosing the right skill source (ARC Labs, Van der Lee, Axiom)
- **iOS 26 Liquid Glass patterns** in `arc-presentation-layer` skill
  - `.glassEffect()` modifier examples
  - Backward compatible implementations
  - Glass effect tinting patterns
- **@Previewable macro** documentation for SwiftUI previews (iOS 18+)
- **Git Worktrees workflow skill** (`arc-worktrees-workflow`) for parallel feature development
- **Memory skill** (`arc-memory`) for persistent context across Claude Code sessions

#### Changed
- Updated `arc-presentation-layer` to include iOS 26 patterns and modern preview syntax
- Expanded related skills table with Axiom iOS 26 references

---

### [2.2.0] - 2026-01-28

#### Added
- Claude GitHub Actions workflows for automated code review
  - `claude.yml`: Respond to @claude mentions in issues/PRs
  - `claude-code-review.yml`: Automated PR code reviews

---

### [2.1.0] - 2026-01-24

#### Added
- Automatic skills installation documentation
- Skills setup via `arcdevtools-setup` script

---

### [2.0.1] - 2026-01-22

#### Added
- Initial CHANGELOG.md with version history

#### Fixed
- Various documentation improvements

---

### [2.0.0] - 2026-01-21

#### Added
- **Claude Code Skills system** with 7 specialized skills for progressive context loading
  - `arc-swift-architecture` - Clean Architecture, MVVM+C, SOLID, Protocol-Oriented Design
  - `arc-tdd-patterns` - Swift Testing, mocking, coverage requirements
  - `arc-quality-standards` - Code review, SwiftLint/Format, documentation, accessibility
  - `arc-data-layer` - Repositories, DTOs, caching, API clients
  - `arc-presentation-layer` - Views, ViewModels, @Observable, navigation
  - `arc-workflow` - Git commits, branches, PRs, Plan Mode
  - `arc-project-setup` - Packages, apps, ARCDevTools, CI/CD
- New `.claude/skills/` directory structure
- SKILL.md files with quick reference summaries for each skill
- Skills badge in README.md

#### Changed
- **CLAUDE.md** minified from ~850 to ~200 lines for progressive disclosure
- **README.md** updated with Skills documentation and usage instructions
- Token usage reduced by ~87% per typical session

---

### [1.6.0] - 2026-01-17

#### Added
- Standardized naming convention for Example Demo Apps (`[PackageName]DemoApp`)

---

### [1.5.0] - 2026-01-15

#### Changed
- Documentation cleanup and improvements
- Removed duplicated ARCDevTools content from apps.md

---

### [1.4.0] - 2026-01-15

#### Added
- ARCDevTools support differentiation between iOS Apps and Swift Packages
- Project type detection (Package vs iOS App)
- iOS-specific workflows and Makefile commands

---

### [1.3.0] - 2026-01-13

#### Added
- `singletons.md` - Guidelines for when and how to use singletons safely
- Protocol abstraction patterns for singletons

---

### [1.2.1] - 2025-12-19

#### Changed
- Clarified Example Demo App standards
- Demo apps must be standalone Xcode projects, NOT executable targets

---

### [1.2.0] - 2025-12-19

#### Added
- `package-structure.md` - Package folder organization guidelines by size
- ARCDevTools documentation overhaul (Git Submodule integration)
- GitHub Actions workflow templates
- SwiftLint custom rules (`observable_viewmodel`, `no_force_cast`, `no_force_try`)

#### Changed
- Fixed documentation paths in CLAUDE.md
- Simplified package structure section in packages.md

---

### [1.1.0] - 2025-12-18

#### Added
- Additional documentation improvements
- Cross-references between related documents

---

### [1.0.0] - 2025-12-16

#### Added
- Initial stable release
- **CLAUDE.md** - Main AI agent entry point
- **Architecture/** - Clean Architecture, MVVM+C, SOLID, Protocol-Oriented Design
- **Layers/** - Presentation, Domain, Data layer guidelines
- **Projects/** - Swift Packages and iOS Apps guidelines
- **Quality/** - Code review, style, documentation, testing standards
- **Tools/** - ARCDevTools, SPM, Xcode configuration
- **Workflow/** - Git commits, branches, Plan Mode

---

[1.0.0]: https://github.com/arclabs-studio/ARCKnowledge/releases/tag/v1.0.0
