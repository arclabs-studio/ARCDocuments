# 🔧 ARCDevTools Integration

## Overview

**ARCDevTools** is ARC Labs Studio's centralized configuration repository that provides standardized tooling for all projects. It ensures consistent code quality, automated checks, and streamlined CI/CD across all packages and apps.

**Repository**: `https://github.com/arclabs-studio/ARCDevTools`

### What ARCDevTools Provides

- **SwiftLint configuration** - Linting rules optimized for Swift 6 and ARC Labs standards
- **SwiftFormat configuration** - Code formatting rules for consistency
- **Pinned tool versions** - One SwiftLint and one SwiftFormat version for local runs and CI
- **Git hooks** - Automated pre-commit and pre-push quality checks
- **GitHub Actions workflows** - CI/CD templates for quality checks, tests, Git Flow and release notes
- **Xcode Cloud scripts** - `ci_scripts/` templates for iOS apps
- **Utility scripts** - Automation for common tasks
- **Makefile generation** - Convenient commands for daily development
- **Claude Code skills and agents** - Installed into `.claude/` from ARCKnowledge

---

## 📋 Requirements

| Requirement | Version | Notes |
|-------------|---------|-------|
| Swift | 6.0+ | Strict concurrency enabled |
| Platforms | macOS 13.0+ / iOS 17.0+ | |
| Xcode | 16.0+ | |
| Git | 2.30+ | Submodule support required |
| SwiftLint | Pinned in `configs/tool-versions` | Installed by `make tools` |
| SwiftFormat | Pinned in `configs/tool-versions` | Installed by `make tools` |

SwiftLint and SwiftFormat are **not** installed with Homebrew. Homebrew has no versioned formula for either tool, so it always installs the latest release and local results stop matching CI. `ARCDevTools/configs/tool-versions` is the single source of truth for both versions.

---

## 🚀 Installation

### 1. Add ARCDevTools as Submodule

Navigate to your project root and add ARCDevTools:

```bash
cd /path/to/your/project
git submodule add https://github.com/arclabs-studio/ARCDevTools
git submodule update --init --recursive
```

This creates an `ARCDevTools/` directory in your project with all configuration files and scripts.

### 2. Run Setup Script

```bash
./ARCDevTools/arcdevtools-setup
```

**Setup options:**

| Option | Effect |
|--------|--------|
| `--with-workflows` | Install GitHub Actions workflows without asking. In iOS apps it also installs Xcode Cloud `ci_scripts/` |
| `--no-workflows` | Skip workflows and `ci_scripts/` without asking |
| `--force`, `-f` | Overwrite the project-owned `.swiftlint.yml` and `.swiftformat` |
| `--all-workflows` | Add the full workflow set even when the repository maintains its own CI |
| `--help`, `-h` | Show the help message |
| No workflow option | Interactive mode: the script asks whether to copy workflows and, in iOS apps, `ci_scripts/` |

The setup script will:
- Write `.swift-version`
- Copy `.arc-tool-versions` and `.swiftlint.base.yml` to your project root
- Create `.swiftlint.yml` and `.swiftformat` if they do not exist
- Add `.arc-tools/` to `.gitignore`
- Install git hooks (pre-commit, pre-push) and set `pull.rebase=true` in the local git config
- Generate `Makefile` with useful commands
- Optionally copy GitHub Actions workflows and, in iOS apps, Xcode Cloud `ci_scripts/`
- Install Claude Code skills and agents into `.claude/`

**Configuration contract:**

| File | Owner | On every setup run |
|------|-------|--------------------|
| `.arc-tool-versions` | Studio | Refreshed from `configs/tool-versions` |
| `.swiftlint.base.yml` | Studio | Refreshed from `configs/swiftlint.base.yml`. Do not edit |
| `.swiftlint.yml` | Project | Kept. Created from `configs/swiftlint.starter.yml` if missing. Overwritten only with `--force` |
| `.swiftformat` | Project | Kept. Created from `configs/swiftformat` if missing. Overwritten only with `--force` |

### 3. Install the Pinned Tools

```bash
make tools
```

`make tools` runs `ARCDevTools/scripts/install-tools.sh`. It downloads the SwiftLint and SwiftFormat versions pinned in `.arc-tool-versions` into `.arc-tools/bin`. Git hooks, `make lint`, `make format` and CI use those binaries. Run it again after a setup run changes the pinned versions.

### 4. Commit the Integration

```bash
git add .gitmodules ARCDevTools/ .gitignore .swift-version .arc-tool-versions \
        .swiftlint.base.yml .swiftlint.yml .swiftformat Makefile
git commit -m "chore: integrate ARCDevTools for quality automation"
git push
```

If you installed workflows, add `.github/` too. In iOS apps that installed Xcode Cloud scripts, add the `ci_scripts/` directory.

---

## 📁 Project Structure

```
ARCDevTools/
├── arcdevtools-setup            # Main setup script (Swift script)
├── configs/
│   ├── swiftlint.base.yml      # Studio SwiftLint rules
│   ├── swiftlint.starter.yml   # Starter for the project's .swiftlint.yml
│   ├── swiftformat             # SwiftFormat configuration
│   └── tool-versions           # Pinned SwiftLint / SwiftFormat versions
├── hooks/
│   ├── pre-commit              # Pre-commit hook
│   ├── pre-push                # Pre-push hook
│   └── install-hooks.sh        # Hook installer
├── scripts/
│   ├── install-tools.sh        # Install the pinned tools into .arc-tools/bin
│   ├── tool-env.sh             # Resolve the pinned tools (sourced by hooks and scripts)
│   ├── lint.sh                 # Run SwiftLint
│   ├── format.sh               # Run SwiftFormat
│   ├── pr-ready.sh             # Run format, lint, build and tests for a Swift package
│   ├── setup-skills.sh         # Setup Claude Code skills
│   ├── setup-github-labels.sh  # Configure GitHub labels
│   ├── setup-branch-protection.sh # Configure branch protection
│   └── ...                     # Other maintenance scripts (see scripts/README.md)
├── workflows-spm/               # GitHub Actions for Swift Packages
│   ├── quality.yml
│   ├── tests.yml
│   ├── enforce-gitflow.yml
│   ├── sync-develop.yml
│   ├── release-drafter.yml
│   ├── validate-pr-title.yml
│   ├── docs.yml                # ARCDevTools' own CI, not installed
│   └── validate-release.yml    # ARCDevTools' own CI, not installed
├── workflows-ios/               # GitHub Actions for iOS Apps
│   ├── quality.yml
│   ├── tests.yml
│   ├── enforce-gitflow.yml
│   ├── sync-develop.yml
│   └── release-drafter.yml
├── templates/
│   ├── PULL_REQUEST_TEMPLATE.md
│   ├── release-drafter.yml
│   ├── markdown-link-check-config.json
│   └── ci_scripts/             # Xcode Cloud scripts for iOS apps
├── claude-hooks/               # Claude Code hook scripts
├── .claude/skills/             # ARCDevTools skills, copied into projects
├── docs/                       # Getting started, CI/CD, Xcode Cloud setup
├── ARCKnowledge/               # Nested submodule (standards)
├── README.md
├── CHANGELOG.md
└── LICENSE
```

---

## 🔍 Project Type Detection

ARCDevTools automatically detects your project type and generates appropriate configurations.

### Detection Logic

The setup script checks the directory it runs from, in this order:

```
1. Swift Package → Package.swift exists (wins when both are present)
2. iOS App       → *.xcodeproj exists in the root or one directory below
3. Neither       → The script prints an error and exits
```

There is no option to force a project type. Run the script from the project root.

### Detection Indicators

| Project Type | Detection File | Primary Indicator |
|--------------|----------------|-------------------|
| Swift Package | `Package.swift` | SPM manifest present |
| iOS App | `*.xcodeproj` | Xcode project bundle, in the root or one directory below |

### Files Generated by Project Type

**Swift Package:**

| File | Description |
|------|-------------|
| `.swiftlint.yml` | Starter that includes `Sources`, `Tests`, `Examples` |
| `.swiftformat` | Copy of `configs/swiftformat` |
| `Makefile` | Uses `swift build`, `swift test` |
| `.git/hooks/pre-commit` | Formats and lints staged files |
| `.git/hooks/pre-push` | Runs SwiftLint + SwiftFormat checks (no tests — CI gates tests) |
| `.github/workflows/*.yml` | Copied from `workflows-spm/` |

**iOS App:**

| File | Description |
|------|-------------|
| `.swiftlint.yml` | Same starter. Edit `included:` to match the app's directories |
| `.swiftformat` | Copy of `configs/swiftformat` |
| `Makefile` | Uses `xcodebuild build`, `xcodebuild test` |
| `.git/hooks/pre-commit` | Formats and lints staged files |
| `.git/hooks/pre-push` | Runs SwiftLint + SwiftFormat checks (no tests — CI gates tests) |
| `.github/workflows/*.yml` | `quality.yml` and `tests.yml` from `workflows-ios/`, shared workflows from `workflows-spm/` |
| `ci_scripts/*.sh` | Xcode Cloud scripts, placed next to the Xcode project |

### Makefile Differences

`arcdevtools-setup` generates the Makefile. Both project types have the same targets: `help`, `tools`, `lint`, `format`, `fix`, `build`, `test`, `setup`, `hooks`, `clean`. The quality targets (`tools`, `lint`, `format`, `fix`) are identical. The rest differ:

| Target | Swift Package | iOS App |
|--------|---------------|---------|
| `build` | `swift build` | `xcodebuild build` with `-scheme` and `-destination`, code signing disabled |
| `test` | `swift test --parallel` | `xcodebuild test` with `-scheme` and `-destination`, code signing disabled |
| `clean` | Removes `.build` and `DerivedData` in the project | Removes `DerivedData` in the project and runs `xcodebuild clean` |

In iOS apps the setup script detects the first scheme of the Xcode project and writes it to the `SCHEME` variable. If it finds none, pass it on the command line: `make build SCHEME=MyApp`. `DESTINATION` has a default simulator and can be overridden the same way.

The Makefile is regenerated on every setup run. Do not edit it by hand.

### GitHub Actions Workflow Differences

The templates are the source of truth. Read them in ARCDevTools instead of copying them:

| | Swift Package | iOS App |
|---|---|---|
| **Template** | `ARCDevTools/workflows-spm/tests.yml` | `ARCDevTools/workflows-ios/tests.yml` |
| **Jobs** | `check-platforms`, `test-macos`, `test-linux` | `build-and-test` |
| **Runners** | macOS and Linux | macOS only |
| **Linux** | Skipped when `Package.swift` declares `platforms:` | Not applicable |
| **Scheme and simulator** | Not applicable | Detected in the job. Set the `XCODE_SCHEME` repository variable to choose the scheme |
| **Coverage** | Fails below `COVERAGE_MIN` (default 80), warns below `COVERAGE_TARGET` (default 100) | Fails below `COVERAGE_MIN` (default 80) |

`COVERAGE_MIN` and `COVERAGE_TARGET` are repository variables.

---

## 📖 Usage

### Makefile Commands

After setup, use the generated Makefile:

```bash
make help      # Show all available commands
make tools     # Install the pinned SwiftLint and SwiftFormat into .arc-tools/
make lint      # Run SwiftLint
make format    # Check formatting (dry-run)
make fix       # Apply SwiftFormat
make build     # Build the package or the app
make test      # Run tests
make setup     # Re-run ARCDevTools setup
make hooks     # Re-install git hooks only
make clean     # Clean build artifacts
```

`make build` and `make test` are the CI and headless path. Agents build and test through the Xcode MCP (see the `arc-mcp-xcode` skill).

### Manual Access

All resources are directly accessible in the `ARCDevTools/` directory:

```bash
# Configuration files
ARCDevTools/configs/swiftlint.base.yml
ARCDevTools/configs/swiftlint.starter.yml
ARCDevTools/configs/swiftformat
ARCDevTools/configs/tool-versions

# Git hooks
ARCDevTools/hooks/pre-commit
ARCDevTools/hooks/pre-push

# Utility scripts
ARCDevTools/scripts/install-tools.sh
ARCDevTools/scripts/lint.sh
ARCDevTools/scripts/format.sh

# GitHub Actions templates
ARCDevTools/workflows-spm/*.yml   # For Swift Packages
ARCDevTools/workflows-ios/*.yml   # For iOS Apps
```

---

## 🪝 Git Hooks

ARCDevTools installs automatic quality checks via Git hooks. Both hooks use the pinned SwiftLint and SwiftFormat. If a tool is missing or its version differs from the pin, the hook prints a warning that tells you to run `make tools`.

### Pre-commit Hook

Runs automatically before each commit:

1. Detects staged Swift files
2. Runs SwiftFormat automatically (auto-fixes)
3. Re-stages formatted files
4. Runs SwiftLint in strict mode on the staged files inside the `included:` paths of `.swiftlint.yml`
5. **Blocks commit if errors exist**

### Pre-push Hook

Runs automatically before each push:

1. **Blocks deletion and non-fast-forward pushes of `main` and `develop`**. Override a deliberate push with `PROTECTED_BRANCH_OVERRIDE=1 git push`
2. Runs SwiftLint (strict) and SwiftFormat (`--lint`) across the repo
3. **Blocks push if there are violations**
4. Bypass with `SKIP_HOOKS=1 git push` (not recommended). This skips the whole hook, including the protected-branch check

> Tests are intentionally **not** run here — `xcodebuild test` / `swift test`
> are slow and environment-fragile (SPM resolution failures would block
> pushes). Test gating belongs in CI. For interactive local test runs, prefer
> the Xcode MCP (see the `arc-mcp-xcode` skill).

---

## 🧹 SwiftLint Configuration

**Files**:

- `configs/swiftlint.base.yml` — the studio rules. Copied to the project as `.swiftlint.base.yml` on every setup run.
- `configs/swiftlint.starter.yml` — the starter for the project's `.swiftlint.yml`. It sets `parent_config: .swiftlint.base.yml` and the `included:` paths.

### Included Directories

Set in the project's `.swiftlint.yml`. The starter includes:

- `Sources`
- `Tests`
- `Examples`

The base file has no `included:` block.

### Excluded Directories
- `.build`, `DerivedData`, `Pods`, `Carthage`
- `ARCDevTools`, `Tools/ARCDevTools`, `.arc-tools`
- `*/Generated/*`, `*.generated.swift`

### Disabled Rules

| Rule | Reason |
|------|--------|
| `trailing_whitespace` | SwiftFormat handles this |
| `todo` | We allow TODOs in development |
| `sorted_imports` | Conflicts with @testable imports |
| `attributes` | SwiftFormat handles this |

### Limits

| Metric | Warning | Error |
|--------|---------|-------|
| Line length | 120 | 150 |
| Type body length | 300 | 500 |
| Function body length | 50 | 100 |
| File length | 500 | 1000 |
| Identifier name | min 2 | max 60 |
| Type name | min 3 | max 50 |

### Custom Rules (ARC Labs)

```yaml
# ViewModels must use @Observable
observable_viewmodel:
  regex: "(?<!@Observable\\n)final\\s+class\\s+\\w+ViewModel"
  excluded_match_kinds:
    - comment
    - doccomment
    - string
  message: "ViewModels must use @Observable in Swift 6"
  severity: warning

# No empty line after guard
no_empty_line_after_guard:
  regex: 'guard\s+.+\{\s*\n\s*\n'
  message: "Remove empty line after guard statement"
  severity: warning

# No force cast (as!)
no_force_cast:
  regex: 'as!'
  message: "Avoid force casting. Use conditional cast (as?) instead"
  severity: error

# No force try (try!)
no_force_try:
  regex: 'try!'
  message: "Avoid force try. Use proper error handling"
  severity: error
```

### Opt-in Rules Enabled

- `array_init`, `closure_end_indentation`, `closure_spacing`
- `contains_over_filter_count`, `contains_over_filter_is_empty`, `contains_over_first_not_nil`
- `discouraged_object_literal`, `empty_count`, `empty_string`, `explicit_init`
- `fatal_error_message`, `first_where`, `flatmap_over_map_reduce`, `force_unwrapping`
- `implicit_return`, `joined_default_parameter`, `last_where`
- `literal_expression_end_indentation`, `multiline_function_chains`
- `operator_usage_whitespace`, `overridden_super_call`
- `prefer_self_type_over_type_of_self`, `redundant_nil_coalescing`, `redundant_type_annotation`
- `sorted_first_last`, `toggle_bool`, `unneeded_parentheses_in_closure_argument`
- `vertical_whitespace_closing_braces`, `vertical_whitespace_opening_braces`, `yoda_condition`

`multiline_arguments`, `multiline_parameters` and `multiline_literal_brackets` are not enabled. They conflict with the `after-first` wrapping that SwiftFormat applies.

### Analyzer Rules

- `unused_import`
- `unused_declaration`

---

## 🎨 SwiftFormat Configuration

**File**: `configs/swiftformat`

### Core Settings

| Option | Value | Description |
|--------|-------|-------------|
| `--indent` | 4 | 4-space indentation |
| `--maxwidth` | 120 | Maximum line width |
| `--allman` | false | K&R brace style |
| `--self` | remove | Omit self when not needed |
| `--linebreaks` | lf | Unix line endings |

### Wrapping

| Option | Value |
|--------|-------|
| `--wraparguments` | after-first |
| `--wrapparameters` | after-first |
| `--wrapcollections` | after-first |
| `--closingparen` | same-line |

### Imports

| Option | Value |
|--------|-------|
| `--importgrouping` | testable-bottom |

### Attributes (ARC Labs Style)

| Option | Value | Example |
|--------|-------|---------|
| `--type-attributes` | prev-line | `@MainActor` on separate line |
| `--func-attributes` | same-line | `@discardableResult func` on same line |
| `--stored-var-attributes` | same-line | `@State private var` on same line |
| `--computed-var-attributes` | same-line | |
| `--complex-attributes` | same-line | Attributes with arguments on same line |

### Exclusions

`.build`, `DerivedData`, `Pods`, `Carthage`, `Generated`, `ARCDevTools`, `Tools/ARCDevTools`, `.arc-tools`

---

## 🔄 GitHub Actions Workflows

ARCDevTools provides workflow templates organized by project type:

- **Swift Packages**: `ARCDevTools/workflows-spm/`
- **iOS Apps**: `ARCDevTools/workflows-ios/`, plus the shared workflows in `ARCDevTools/workflows-spm/`

### Swift Package Workflows (`workflows-spm/`)

| Workflow | Trigger | Description |
|----------|---------|-------------|
| `quality.yml` | push/PR | SwiftLint, SwiftFormat, Markdown link check |
| `tests.yml` | push/PR | Tests on macOS and Linux, with the coverage gate |
| `enforce-gitflow.yml` | PR | Validate Git Flow rules and conventional commits |
| `sync-develop.yml` | push main | Auto-sync main → develop |
| `release-drafter.yml` | push main/PR | Auto-draft release notes from PRs |
| `validate-pr-title.yml` | PR | Require the `[CATEGORY][TICKET-ID] Description` title format |

`workflows-spm/` also contains `docs.yml` and `validate-release.yml`. They are ARCDevTools' own CI and the setup script does not install them.

`quality.yml` installs SwiftLint and SwiftFormat with `scripts/install-tools.sh`, at the versions in `.arc-tool-versions`.

### Git Flow Validations (enforce-gitflow.yml)

- `feature/*` → can only target `develop`
- `hotfix/*` → can only target `main`
- Only `develop` or `hotfix/*` can target `main`
- Validates conventional commit format (warning)

### PR Title Validation (validate-pr-title.yml)

- `[CATEGORY]` is mandatory: `FEATURE`, `BUGFIX`, `HOTFIX`, `DOCS` or `CHORE`
- `[TICKET-ID]` is optional
- Example: `[FEATURE][ARC-123] Add restaurant search`

### iOS App Workflows

| Workflow | Source | Trigger | Description |
|----------|--------|---------|-------------|
| `quality.yml` | `workflows-ios/` | push/PR | SwiftLint, SwiftFormat, Markdown link check |
| `tests.yml` | `workflows-ios/` | push/PR | Build and tests on an iOS Simulator, with the coverage gate |
| `enforce-gitflow.yml` | `workflows-spm/` | PR | Validate Git Flow rules and conventional commits |
| `sync-develop.yml` | `workflows-spm/` | push main | Auto-sync main → develop |
| `release-drafter.yml` | `workflows-spm/` | push main/PR | Auto-draft release notes from PRs |
| `validate-pr-title.yml` | `workflows-spm/` | PR | Require the `[CATEGORY][TICKET-ID] Description` title format |

### Installing Workflows

Install workflows with the setup script. It detects the project type:

```bash
./ARCDevTools/arcdevtools-setup --with-workflows
```

The script also copies `PULL_REQUEST_TEMPLATE.md`, `markdown-link-check-config.json` and the `release-drafter.yml` configuration into `.github/`.

Do not copy `workflows-spm/*.yml` by hand. That also copies `docs.yml` and `validate-release.yml`, which only work in ARCDevTools.

### Repositories With Their Own CI

Every workflow the script writes starts with the header `# ARCDevTools Workflow Template`. The script uses that header to tell its own files from the project's files:

- A workflow with the header is refreshed on every run with workflows enabled.
- A workflow without the header belongs to the project. The script never overwrites it.
- If `.github/workflows/` contains a workflow without the header, the script adds no new workflows. It only refreshes the ones it generated. Workflows whose name starts with `claude` do not count.
- `--all-workflows` installs the full template set anyway.

### Xcode Cloud (`ci_scripts/`)

In iOS apps the setup script can install the Xcode Cloud scripts from `templates/ci_scripts/`: `ci_post_clone.sh`, `ci_pre_xcodebuild.sh` and `ci_post_xcodebuild.sh`. It places `ci_scripts/` in the directory that contains the Xcode project, which is where Xcode Cloud looks for it. See `ARCDevTools/docs/xcode-cloud-setup.md` for the workflow configuration.

---

## 🤖 Claude Code Skills

ARCDevTools includes ARCKnowledge, which provides specialized Claude Code skills and agents for ARC Labs development patterns. **Skills and agents are installed automatically** when you run `arcdevtools-setup`.

### How It Works

Claude Code only discovers skills in `.claude/skills/` and agents in `.claude/agents/` at the project root. The setup script automatically:
1. **Copies** every skill in `ARCDevTools/.claude/skills/` (like `arc-package-validator`)
2. **Symlinks** every skill in `ARCDevTools/ARCKnowledge/.claude/skills/` to maintain single source of truth
3. **Symlinks** every `arc-*.md` agent in `ARCDevTools/ARCKnowledge/.claude/agents/` into `.claude/agents/`
4. **Updates `.gitignore`** to exclude the symlinked skills and agents

A skill or agent that already exists in the project is not replaced by a symlink.

This happens automatically during `./ARCDevTools/arcdevtools-setup` — no additional steps required.

### Available Skills

The installed set is whatever the ARCDevTools version in the project contains. See [`Skills/skills-index.md`](https://github.com/arclabs-studio/ARCKnowledge/blob/main/Skills/skills-index.md) for the ARCKnowledge skills and when to use each one.

### Verifying Skills

After setup, the script prints each skill as `(copied)` or `(linked)` and each agent as `(linked)`. Check the result with:

```bash
ls -la .claude/skills/ .claude/agents/
```

### Manual Re-installation

If skills need to be reinstalled:

```bash
# Re-run full setup
./ARCDevTools/arcdevtools-setup

# Or use standalone script for skills only
./ARCDevTools/scripts/setup-skills.sh
```

### Troubleshooting Skills

```bash
# Skills not showing up after setup
ls -la .claude/skills/
# Should show skill directories (symlinks to ARCKnowledge, copies from ARCDevTools)

# ARCKnowledge submodule not initialized
git submodule update --init --recursive

# Broken symlinks
./ARCDevTools/scripts/setup-skills.sh  # Re-create symlinks
```

---

## 🛠️ Utility Scripts

### install-tools.sh

Installs the pinned SwiftLint and SwiftFormat into `.arc-tools/bin`. `make tools` runs it:

```bash
./ARCDevTools/scripts/install-tools.sh              # Install both tools
./ARCDevTools/scripts/install-tools.sh swiftlint    # Install one tool
./ARCDevTools/scripts/install-tools.sh --force      # Reinstall
```

**Features:**
- Reads the versions from `.arc-tool-versions`, or from `configs/tool-versions` if the project file does not exist
- Idempotent: a tool already installed at the pinned version is left alone
- Works on macOS and Linux

### setup-skills.sh

Configures Claude Code skills by creating symlinks from project root to ARCKnowledge:

```bash
./ARCDevTools/scripts/setup-skills.sh
```

**Features:**
- Auto-detects ARCKnowledge location (direct submodule or nested in ARCDevTools)
- Creates relative symlinks for portability
- Idempotent (safe to run multiple times)
- Reports status of all skills

### setup-github-labels.sh

Creates the labels used by Release Drafter and PR categorization:

```bash
./ARCDevTools/scripts/setup-github-labels.sh
```

**Requires**: `gh auth login` first

**Categories**: features, bug fixes, documentation, architecture, maintenance, security, version bumps, workflow

**Target**: the repository in the script's `REPO` variable, which is set to `arclabs-studio/ARCDevTools`.

### setup-branch-protection.sh

Configures branch protection rules:

```bash
./ARCDevTools/scripts/setup-branch-protection.sh
```

**Rules applied:**
- `main`: 1 approval required, strict status checks, linear history
- `develop`: Non-strict status checks
- Disables force push and branch deletion

**Target**: the repository in the script's `REPO` variable, which is set to `arclabs-studio/ARCDevTools`.

---

## 🔄 Updating ARCDevTools

Projects pin ARCDevTools to a release tag, never to a branch. To move to a newer release:

```bash
cd ARCDevTools
git fetch --tags
git checkout <tag>                        # The release tag to adopt
git submodule update --init --recursive   # Nested ARCKnowledge at that release
cd ..
./ARCDevTools/arcdevtools-setup  # Re-run setup to refresh configs
make tools                       # Install the pinned tools of that release
git add ARCDevTools .arc-tool-versions .swiftlint.base.yml Makefile
git commit -m "chore(deps): update ARCDevTools to <tag>"
```

`.swiftlint.yml` and `.swiftformat` are project-owned. The setup run keeps them, so stage them only if you edited them. If the run refreshed workflows or linked new skills, stage `.github/` and `.gitignore` too.

---

## ⚙️ Customization

`.swiftlint.yml` and `.swiftformat` belong to the project. Customize them without affecting ARCDevTools. Do not edit `.swiftlint.base.yml`: the setup script overwrites it on every run.

### Project-Specific SwiftLint Rules

```yaml
# .swiftlint.yml (your project root)

# Inherit the studio rules
parent_config: .swiftlint.base.yml

# Paths to lint
included:
  - Sources
  - Tests
  - Examples

# Project-specific overrides
disabled_rules:
  - line_length  # If needed for this project

custom_rules:
  my_project_rule:
    name: "My Project Rule"
    regex: "..."
    message: "Custom message"
    severity: warning
```

### Disabling Rules Inline

```swift
// Disable for next line
// swiftlint:disable:next identifier_name
let x = point.x

// Disable for section
// swiftlint:disable line_length
let veryLongString = "..."
// swiftlint:enable line_length

// Disable for file
// swiftlint:disable:this file_length
```

**Note**: Customizations are preserved when updating ARCDevTools, unless you run the setup script with `--force`.

---

## 🍎 Xcode Integration

### Build Phase (Optional)

Add SwiftLint as a build phase for real-time feedback:

1. Target → Build Phases → + → New Run Script Phase
2. Name: "SwiftLint"
3. Script:

```bash
if which swiftlint >/dev/null; then
    swiftlint lint --strict
else
    echo "warning: SwiftLint not installed"
fi
```

4. Move before "Compile Sources"

### PATH Configuration

If Xcode can't find tools:

```bash
# Add to Build Phase script
export PATH="$PATH:/opt/homebrew/bin"
```

---

## 🔍 Troubleshooting

### SwiftLint/SwiftFormat Not Found

```bash
# Verify installation
ls .arc-tools/bin

# Install the pinned versions
make tools

# Reinstall if needed
./ARCDevTools/scripts/install-tools.sh --force
```

### Tool Version Differs From the Pin

```bash
# Warning: swiftlint <version> found, but this project is pinned to <version>

# The hooks and scripts found a tool on PATH with another version.
# Install the pinned versions:
make tools
```

### Pre-commit Hook Not Running

```bash
# Make hook executable
chmod +x .git/hooks/pre-commit

# Test manually
.git/hooks/pre-commit

# Reinstall hooks
./ARCDevTools/hooks/install-hooks.sh
```

### Submodule Not Initialized

```bash
# Initialize submodules
git submodule update --init --recursive

# If ARCDevTools directory is empty
git submodule sync
git submodule update --init --force
```

### Configuration Not Applied

```bash
# Re-run setup
./ARCDevTools/arcdevtools-setup

# Verify configs exist
ls -la .swiftlint.yml .swiftlint.base.yml .swiftformat .arc-tool-versions
```

### iOS App: Wrong Paths in SwiftLint

```bash
# Error: No lintable files found at paths: 'Sources'

# This happens because the starter .swiftlint.yml lists the Swift Package
# directories. The file is project-owned, so the setup script does not change it.

# Solution: Edit .swiftlint.yml
# Change:
#   included:
#     - Sources
#     - Tests
#     - Examples
# To:
#   included:
#     - MyApp
#     - MyAppTests
```

### iOS App: xcodebuild Scheme Not Found

```bash
# Error: xcodebuild: error: Unable to find a scheme named "MyApp"

# Solution 1: List available schemes
xcodebuild -list

# Solution 2: Ensure scheme is shared
# In Xcode: Product → Scheme → Manage Schemes → Check "Shared"

# Solution 3: Pass the scheme on the command line
make build SCHEME=MyApp
```

### iOS App: Simulator Not Found

```bash
# Error: Unable to find a destination matching the provided destination specifier

# Solution 1: List available destinations
xcodebuild -scheme "MyApp" -showdestinations

# Solution 2: Pass an available simulator on the command line
make test DESTINATION="platform=iOS Simulator,name=<simulator name>"
```

### iOS App: GitHub Actions Fails with Code Signing

```bash
# Error: Code Signing Error: Signing for "MyApp" requires a development team

# Solution: Ensure CODE_SIGNING_ALLOWED=NO is set in xcodebuild commands
xcodebuild build \
  -scheme "MyApp" \
  -destination "platform=iOS Simulator,name=<simulator name>" \
  CODE_SIGNING_ALLOWED=NO  # ← This is required for CI
```

### iOS App: Workflows Run on Linux (Fail)

```bash
# Error: Tests fail on ubuntu-latest

# This happens if the project has the package tests.yml instead of the iOS one.
# iOS apps need ARCDevTools/workflows-ios/tests.yml, which runs on macOS only.

# Solution: Delete the wrong file and re-run setup from the app root
# (add --all-workflows if the repository has its own CI workflows)
rm .github/workflows/tests.yml
./ARCDevTools/arcdevtools-setup --with-workflows
```

---

## ✅ Best Practices

### Do

- Run `make lint` before committing
- Fix SwiftLint violations immediately
- Use pre-commit hooks (don't skip)
- Keep ARCDevTools updated
- Document any rule overrides with comments

### Don't

- Commit code with lint errors
- Use `--no-verify` to bypass hooks
- Modify files inside `ARCDevTools/` directly
- Disable rules without justification
- Ignore SwiftFormat suggestions

---

## 📚 Resources

- [SwiftLint Documentation](https://realm.github.io/SwiftLint/)
- [SwiftFormat Documentation](https://github.com/nicklockwood/SwiftFormat)
- [Git Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
- [ARCDevTools Repository](https://github.com/arclabs-studio/ARCDevTools)

---

## Summary

ARCDevTools is the cornerstone of code quality at ARC Labs Studio. By centralizing linting, formatting, and automation as a Git submodule, it ensures consistency across all projects while allowing easy updates and customization. Every project should integrate ARCDevTools from day one, enabling automated quality checks that maintain our high standards without manual intervention.

**Quality is not optional—it's automated.**
