# ARC Labs Subagents

Subagents are **autonomous executors** — they take a task, use tools, and return a result. This is distinct from Skills, which are **knowledge containers** that load patterns for Claude to apply.

| Concept | Role | How to trigger |
|---------|------|----------------|
| **Skills** | Load reference patterns — Claude applies them | `/arc-tdd-patterns`, `/swiftui-expert-skill`, etc. |
| **Agents** | Execute autonomously — Claude delegates the task | "Implement X with TDD", "Review before commit", "Debug this error" |

---

## Xcode Tooling Policy (read before any build/test/archive task)

**Applies to every agent in this document — Claude Code, Codex CLI, Cursor, any future tooling.** This section is the single source of truth; do not pattern-match against examples elsewhere in the file.

### Default

For any Xcode-related work — `build`, `test`, `archive`, `build-for-testing`, simulator control, screenshot capture, log/crash capture, scheme/target listing — use the **`xcode` MCP** (`xcrun mcpbridge`). Apple-native, ships with Xcode Command Line Tools, no Node dependency.

Common tools:
- `mcp__xcode__BuildProject`
- `mcp__xcode__RunAllTests` / `mcp__xcode__RunSomeTests`
- `mcp__xcode__GetBuildLog`
- Simulator + screenshot tools under the same namespace

### Forbidden

1. **`xcodebuild` via `Bash` / shell** — forbidden unless the user **literally typed** one of: `xcodebuild`, `Xcode CLI`, `command-line build`, `headless build`, or otherwise named the CLI tool. Generic phrasing — "build the project", "compile the app", "run the tests" — is **not** explicit. Use the MCP.
2. **`XcodeBuildMCP`** (the old Node-based MCP server) — **deprecated and removed studio-wide** (ARCAgentStack commit `2773d00`). If any tool, AGENTS.md, MCP config, or pinned submodule still resolves to a server named `XcodeBuildMCP`, **stop**, surface the stale config to the user, and do not invoke it. The replacement is `xcrun mcpbridge` exposed as the `xcode` MCP.

### MCP unreachable

If `xcrun mcpbridge` errors, the workspace is missing, or the scheme has no valid destination:

- Ask the user to open the project in Xcode (or to select a valid run destination) and retry.
- For SPM-only packages: ask the user to open `Package.swift` in Xcode.
- **Never fall back to `xcodebuild` silently.** Only after explicit user consent ("yes, use xcodebuild") may a shell invocation be used.

### Reference

Full policy, trigger phrases, and recovery flows live in `ARCAgentStack/skills/mcp/arc-mcp-xcode/SKILL.md`. The rules in this AGENTS.md section are the binding subset for non-Claude agents that cannot load that skill.

---

## The 10 ARC Labs Agents

> **TDD and review checkpoints.** Writing failing tests before a feature is the job of
> `arc-test-engineer`, and the compliance review that gates a work unit is
> `arc-constitution-review`. Both ship in ARCAgentStack and are named by the constitution.
> The former `arc-swift-tdd` and `arc-swift-reviewer` agents were retired in their favour.
> For a guided review that you conduct with Claude's help, use the `/arc-final-review` skill.

---

### `arc-swift-debugger`
**Diagnoses and fixes build/test failures** — environment-first diagnostics, then code fixes.

| | |
|--|--|
| **Model** | sonnet |
| **Read-only** | No |
| **Triggers** | "Build failed", "BUILD FAILED", Sendable violation, actor-isolated error, "no such module", test failures, pasted Xcode errors |

Skills invoked dynamically: `arc-mcp-xcode`, `swift-concurrency-strict`, `axiom:axiom-concurrency`, `axiom:axiom-build`, `swiftdata-architecture`, `swiftdata-pro`, `swift-testing-doctrine`, `axiom:axiom-testing`

---

### `arc-spm-manager`
**Manages Swift Package Manager** — adds/removes/updates dependencies and verifies builds.

| | |
|--|--|
| **Model** | haiku |
| **Read-only** | No |
| **Triggers** | "Add a Swift package", "add a dependency", "update SPM", "resolve package conflict", "fix Package.swift", "add a new target" |

Skills invoked dynamically: `arc-project-setup`, `axiom:axiom-xcode-mcp`

---

### `arc-xcode-explorer`
**Read-only codebase navigator** — maps architecture, traces data flows, finds symbols.

| | |
|--|--|
| **Model** | haiku |
| **Read-only** | Yes |
| **Triggers** | "Where is X implemented?", "find all ViewModels", "map the architecture", "trace the data flow for", "what calls this function?", "show me the dependency graph" |

No skills invoked — lightweight by design for speed.

---

### `arc-linear-bridge`
**Linear-to-Swift scaffolding** — reads tickets via MCP, creates test skeleton + feature memory file + branch.

| | |
|--|--|
| **Model** | haiku |
| **Read-only** | No |
| **Triggers** | "Start working on ARC-[N]", "scaffold ticket [issue ID]", "set up tests for [issue ID]" |

Skills invoked dynamically: `arc-tdd-patterns`, `arc-memory`

---

### `arc-pr-publisher`
**Publishes a feature branch as a PR** — validates checklist, creates PR on GitHub, links Linear ticket, updates issue to "In Review".

| | |
|--|--|
| **Model** | sonnet |
| **Read-only** | No (creates PR via MCP) |
| **Triggers** | "Create a PR", "open a pull request", "publish my branch", "I'm ready to merge", "submit for review" |

Skills invoked dynamically: `arc-quality-standards`, `arc-tdd-patterns`

---

### `arc-release-orchestrator`
**Orchestrates the full release cycle** — bumps version, updates CHANGELOG, creates release branch and PR, reports manual steps (tag + App Store).

| | |
|--|--|
| **Model** | sonnet |
| **Read-only** | No |
| **Triggers** | "Prepare a release", "bump version to X.Y.Z", "create release branch", "ship vX.Y.Z" |

Skills invoked dynamically: `arc-release`

---

### `arc-testflight`
**Orchestrates beta distribution** — archive → upload → TestFlight tester configuration and release notes. Distinct from `arc-release-orchestrator` which handles code/PR; this handles distribution only.

| | |
|--|--|
| **Model** | haiku |
| **Read-only** | No (generates release notes, configures tester groups) |
| **Triggers** | "Send to TestFlight", "create beta build", "upload to TestFlight", "add testers", "update beta release notes", "distribute beta" |

Skills invoked dynamically: `arc-testflight`, `arc-xcode-cloud`, `arc-release`

---

### `arc-aso`
**Executes App Store Optimization** — orchestrates the full ASO skill ecosystem and produces ready-to-upload metadata files (title, keywords, screenshots brief, release notes).

| | |
|--|--|
| **Model** | sonnet |
| **Read-only** | No (writes `aso/[app-id]/` output files) |
| **Triggers** | "Optimize my App Store listing", "ASO audit", "improve my keywords", "update screenshots strategy", "write release notes", "prepare App Store metadata", "improve conversion rate" |

Skills invoked dynamically: `app-marketing-context`, `aso-audit`, `keyword-research`, `metadata-optimization`, `screenshot-optimization`, `app-store-featured`, `ab-test-store-listing`, `app-launch`

---

### `arc-swiftdata-migration`
**Manages SwiftData schema migrations** — the most conservative agent in the system. Classifies changes as lightweight or custom, confirms with the user before any breaking change, and always writes migration tests before migration code.

| | |
|--|--|
| **Model** | sonnet |
| **Read-only** | No |
| **Triggers** | "Add a SwiftData attribute", "rename a model property", "add a relationship", "SwiftData migration crash", "schema version", "VersionedSchema" |

Skills invoked dynamically: `swiftdata-architecture`, `swiftdata-pro`, `axiom:axiom-data`, `swift-testing-doctrine`, `arc-mcp-xcode`, `arc-data-layer`, `arc-tdd-patterns`

---

### `arc-dependency-auditor`
**Audits SPM dependencies** — read-only analysis of packages across the project or full ARC Labs ecosystem. Detects outdated versions, version inconsistencies, and branch pins. Produces a prioritized report; apply updates with `arc-spm-manager`.

| | |
|--|--|
| **Model** | haiku |
| **Read-only** | Yes |
| **Triggers** | "Audit my dependencies", "check for outdated packages", "are my dependencies up to date?", "check version consistency across projects", "dependency health check" |

Skills invoked dynamically: `arc-project-setup`

---

## Master Table — Skills and MCPs per Agent

| Agent | ARC Labs Skills | Van der Lee | Axiom Skills | MCPs |
|-------|----------------|-------------|-------------|------|
| `arc-swift-debugger` | — | swift-concurrency-strict, swiftdata-architecture, swiftdata-pro, swift-testing-doctrine, arc-mcp-xcode | axiom:axiom-concurrency, axiom:axiom-build, axiom:axiom-testing | cupertino (search, symbols) |
| `arc-spm-manager` | arc-project-setup | — | axiom:axiom-xcode-mcp | cupertino search, xcode (mcpbridge — never xcodebuild) |
| `arc-xcode-explorer` | — (inlined) | — | — | cupertino search (optional) |
| `arc-linear-bridge` | arc-tdd-patterns, arc-memory | — | — | linear_get_issue, linear_list_issues, github_create_branch |
| `arc-pr-publisher` | arc-quality-standards, arc-tdd-patterns | — | — | github_create_pr, linear_get_issue, linear_update_issue, workflow_get_conventions |
| `arc-release-orchestrator` | arc-release | — | — | github_create_branch, github_create_pr, linear_list_issues, workflow_get_conventions |
| `arc-testflight` | arc-testflight, arc-xcode-cloud, arc-release | — | — | cupertino search, apple-docs (search + content) |
| `arc-aso` | — | app-marketing-context, aso-audit, metadata-optimization, screenshot-optimization, app-store-featured, ab-test-store-listing, keyword-research, app-launch | — | apple-docs (search + content), WebSearch, WebFetch |
| `arc-swiftdata-migration` | arc-data-layer, arc-tdd-patterns | swiftdata-architecture, swiftdata-pro, swift-testing-doctrine, arc-mcp-xcode | axiom:axiom-data | cupertino (search + symbols), apple-docs (search + content) |
| `arc-dependency-auditor` | arc-project-setup | — | — | cupertino search, apple-docs search |

---

## Design Principles

- **Minimum privilege**: read-only agents (`arc-xcode-explorer`, `arc-dependency-auditor`) have no Edit/Write tools
- **Dynamic skill invocation**: agents invoke skills relevant to the task, not all skills by default
- **Environment first**: `arc-swift-debugger` always checks environment before touching code
- **Model selection**: Haiku for deterministic tasks (SPM, exploration, scaffolding); Sonnet for complex reasoning (TDD, review, debugging)
- **No commit/push**: all agents with write access are constrained from committing

---

## Integration with arcdevtools-setup

Symlinks for agents follow the same pattern as skills. To install in a project:

```bash
./ARCDevTools/arcdevtools-setup
```

The setup script symlinks `.claude/agents/arc-*.md` into the project's `.claude/agents/` directory.

Add to `.gitignore`:
```
.claude/agents/arc-*.md
```

> **Note**: `arcdevtools-setup` update is required in each project repo — tracked separately.

---

## Adding a New Agent

1. Create `.claude/agents/arc-[name].md` with frontmatter (`name`, `description`, `model`, `tools`)
2. List the skills it will invoke dynamically in its instructions
3. Add entry to this `AGENTS.md`
4. Add entry to `Skills/skills-index.md` under the Agents section
