---
name: arc-worktrees-workflow
description: |
  Git worktrees workflow for parallel feature development. Covers worktree
  creation, submodule initialization, cleanup procedures, shell aliases for
  quick navigation, and Linear ticketing integration (ARC-XXX format). Use
  when "starting isolated development", "parallel features", "managing
  worktrees", "cleaning up after merge", or "configuring shell aliases".
metadata:
  author: ARC Labs Studio
  version: "3.0.0"
---

# ARC Labs Studio - Git Worktrees Workflow

## Overview

Git worktrees allow you to have multiple working directories from the same repository, each on a different branch. This enables true parallel development without stashing or switching branches.

### Benefits
- Work on multiple features simultaneously
- Run tests in one worktree while coding in another
- Keep context separate per feature
- Run 3 Claude Code instances (one per worktree)
- No stashing, no branch switching

### ARC Labs Directory Structure

```
~/Developer/ARCLabsStudio/Apps/
├── MyApp/                    # Main worktree (develop branch)
│   ├── .git/                      # Git directory (shared)
│   └── Tools/ARCDevTools/         # Submodule
│       └── ARCKnowledge/          # Nested submodule
│
└── MyApp-worktrees/          # Feature worktrees
    ├── ARC-123/                  # Worktree for ticket ARC-123
    │   └── Tools/ARCDevTools/     # Initialized submodules
    ├── ARC-124/
    └── ARC-125/
```

## Instructions

### Creating a New Worktree

#### Step 1: Create Branch and Worktree

From the main repository (MyApp):

```bash
# Navigate to main repo
cd ~/Developer/ARCLabsStudio/Apps/MyApp

# Fetch latest changes
git fetch origin

# Create worktree with new branch from develop
git worktree add \
  ../MyApp-worktrees/ARC-123 \
  -b feature/ARC-123-description \
  origin/develop

# Or from main (for hotfixes)
git worktree add \
  ../MyApp-worktrees/ARC-123 \
  -b hotfix/ARC-123-description \
  origin/main
```

#### Step 2: Initialize Submodules

Submodules are NOT automatically initialized in new worktrees:

```bash
# Navigate to new worktree
cd ../MyApp-worktrees/ARC-123

# Initialize and update submodules recursively
git submodule update --init --recursive

# Verify submodules
git submodule status
```

#### Step 3: Open Claude Code

```bash
# Open Claude Code in the new worktree
claude
```

### Managing Worktrees

```bash
# List all worktrees
git worktree list

# Quick status of all worktrees
for wt in ~/Developer/ARCLabsStudio/Apps/MyApp-worktrees/*/; do
  echo "=== $(basename $wt) ==="
  git -C "$wt" status -sb
done
```

### Cleanup After PR Merge

```bash
# Navigate to main repo
cd ~/Developer/ARCLabsStudio/Apps/MyApp

# Remove worktree
git worktree remove ../MyApp-worktrees/ARC-123

# Or force remove if there are untracked files
git worktree remove --force ../MyApp-worktrees/ARC-123

# Delete local branch (if PR was merged)
git branch -d feature/ARC-123

# Prune stale entries
git worktree prune
```

## Shell Aliases for Quick Navigation

Add to `~/.zshrc`:

```bash
# =============================================================================
# ARC Labs Worktrees Navigation
# =============================================================================

# Base paths
export ARC_APPS="$HOME/Developer/ARCLabsStudio/Apps"
export ARC_APP="$ARC_APPS/MyApp"
export ARC_WORKTREES="$ARC_APPS/MyApp-worktrees"

# Quick navigation to main worktree
alias zf="cd $ARC_APP && pwd"

# Quick navigation to worktrees (za, zb, zc pattern)
alias za="cd $ARC_WORKTREES/\$(ls $ARC_WORKTREES | head -1) 2>/dev/null && pwd || echo 'No worktrees'"
alias zb="cd $ARC_WORKTREES/\$(ls $ARC_WORKTREES | sed -n '2p') 2>/dev/null && pwd || echo 'No second worktree'"
alias zc="cd $ARC_WORKTREES/\$(ls $ARC_WORKTREES | sed -n '3p') 2>/dev/null && pwd || echo 'No third worktree'"

# Navigate to specific worktree by ticket ID
zw() {
  local ticket="$1"
  if [ -z "$ticket" ]; then
    echo "Usage: zw ARC-123"
    echo "Available worktrees:"
    ls "$ARC_WORKTREES" 2>/dev/null || echo "No worktrees found"
    return 1
  fi

  local path="$ARC_WORKTREES/$ticket"
  if [ -d "$path" ]; then
    cd "$path" && pwd
  else
    echo "Worktree not found: $path"
    echo "Available: $(ls $ARC_WORKTREES 2>/dev/null | tr '\n' ' ')"
    return 1
  fi
}

# List all worktrees with status
zwl() {
  echo "=== MyApp Worktrees ==="
  git -C "$ARC_APP" worktree list
}

# Create new worktree (from develop)
zwn() {
  local ticket="$1"
  local desc="$2"

  if [ -z "$ticket" ]; then
    echo "Usage: zwn ARC-123 [description]"
    return 1
  fi

  local branch_name="feature/$ticket"
  if [ -n "$desc" ]; then
    branch_name="feature/$ticket-$(echo $desc | tr ' ' '-' | tr '[:upper:]' '[:lower:]')"
  fi

  cd "$ARC_APP" || return 1
  git fetch origin

  git worktree add \
    "$ARC_WORKTREES/$ticket" \
    -b "$branch_name" \
    origin/develop

  if [ $? -eq 0 ]; then
    cd "$ARC_WORKTREES/$ticket"
    git submodule update --init --recursive
    echo ""
    echo "Worktree created: $ARC_WORKTREES/$ticket"
    echo "Branch: $branch_name"
    echo "Run 'claude' to start coding"
  fi
}

# Remove worktree after PR merge
zwr() {
  local ticket="$1"

  if [ -z "$ticket" ]; then
    echo "Usage: zwr ARC-123"
    echo "Available worktrees:"
    ls "$ARC_WORKTREES" 2>/dev/null || echo "No worktrees found"
    return 1
  fi

  local path="$ARC_WORKTREES/$ticket"

  if [ ! -d "$path" ]; then
    echo "Worktree not found: $path"
    return 1
  fi

  echo "Removing worktree: $path"
  cd "$ARC_APP" || return 1

  git worktree remove "$path" --force
  git worktree prune

  echo "Worktree removed"
  echo "Don't forget to delete the branch if PR was merged:"
  echo "   git branch -d feature/$ticket-*"
}
```

After adding, reload shell:
```bash
source ~/.zshrc
```

## Linear Integration

### Branch Naming Convention

| Type | Format | Example |
|------|--------|---------|
| Feature | `feature/ARC-XXX-description` | `feature/ARC-123-add-search` |
| Bugfix | `bugfix/ARC-XXX-description` | `bugfix/ARC-456-fix-crash` |
| Hotfix | `hotfix/ARC-XXX-description` | `hotfix/ARC-789-critical-fix` |

### Workflow with Linear

1. **Get ticket from Linear** (e.g., ARC-123)
2. **Create worktree**: `zwn ARC-123 add-restaurant-search`
3. **Open Claude Code**: `claude`
4. **Code and commit**: Follow conventional commits
5. **Create PR**: Link to Linear ticket
6. **After merge**: `zwr ARC-123`

## Best Practices

- **Maximum 3 active worktrees** (matches Ghostty tabs 1-3)
- **Complete and clean up** before creating new ones
- **Keep develop branch clean** - only merge via PR

## Common Mistakes

| Issue | Solution |
|-------|----------|
| Submodules not showing | Run `git submodule update --init --recursive` |
| "Already exists" error | Remove stale entry: `git worktree prune` |
| Can't remove worktree | Use `--force` flag or check for running processes |
| Branch already exists | Delete branch first or use existing branch |

## Examples

### Starting parallel development on two features
User says: "I need to work on ARC-123 and ARC-124 in parallel"

1. `zwn ARC-123 restaurant-search` - creates first worktree
2. `zwn ARC-124 map-integration` - creates second worktree
3. Open Ghostty tabs: Tab 1 = main, Tab 2 = ARC-123, Tab 3 = ARC-124
4. Run `claude` in each tab
5. Result: Three independent development environments

### Cleaning up after feature merge
User says: "ARC-123 was merged, clean up"

1. `zwr ARC-123` - removes worktree and prunes
2. `git branch -d feature/ARC-123-restaurant-search` - deletes local branch
3. `git push origin --delete feature/ARC-123-restaurant-search` - deletes remote
4. Result: Clean worktree state

## Related Skills

| If you need... | Use |
|----------------|-----|
| Memory directories | `/arc-memory` |
| Git workflow | `/arc-workflow` |
| Project setup | `/arc-project-setup` |
| Feature development | `/arc-create-feature` |
