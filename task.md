# Task: Claude Work System Plugin

## Goal

Build a Claude Code plugin that provides a generic, project-agnostic task/worktree workflow system. Manage tasks as markdown files, work in isolated git worktrees, and track progress through the full lifecycle: create → start → continue → check → close.

## Background

This plugin is extracted from a real Flutter project (`/Users/robse/Projekte/Apps/muellmann_4/`) where it was implemented as project-specific custom commands. The working implementation lives in:

```
/Users/robse/Projekte/Apps/muellmann_4/.claude/commands/work-create.md
/Users/robse/Projekte/Apps/muellmann_4/.claude/commands/work-start.md
/Users/robse/Projekte/Apps/muellmann_4/.claude/commands/work-continue.md
/Users/robse/Projekte/Apps/muellmann_4/.claude/commands/work-check.md
/Users/robse/Projekte/Apps/muellmann_4/.claude/commands/work-close.md
/Users/robse/Projekte/Apps/muellmann_4/.claude/commands/work-list.md
```

**READ ONLY!** Browse these files for reference but do NOT modify them.

### What the system does

A lightweight task management workflow built on git worktrees:

| Command | Purpose |
|---------|---------|
| `/work-create` | Create a new task (markdown file with Goal/Context/Requirements) |
| `/work-list` | Overview of all tasks, worktrees, and status |
| `/work-start` | Start a task in an isolated git worktree |
| `/work-continue` | Resume work on current task, load context |
| `/work-check` | Check task status (PRs, branches, commits) |
| `/work-close` | Clean up after merge (worktree, branches, task file) |

### Key concepts

- Each task is a markdown file in `tasks/` directory
- Work happens in **git worktrees** for parallel, isolated development
- Branch naming: `task/<task-name>`
- Tasks flow through: 📋 Not Started → 🔄 In Progress → 🔍 In Review → ✅ Merged
- GitHub CLI (`gh`) used for PR integration

## Deliverables

### 1. Claude Code Plugin

Structure (analogous to `claude-knowledge-system` plugin at `/Users/robse/Projekte/Plugins/claude-knowledge-system/`):

```
plugins/work-system/
  .claude-plugin/
    plugin.json
  skills/
    work-create/SKILL.md
    work-start/SKILL.md
    work-continue/SKILL.md
    work-check/SKILL.md
    work-close/SKILL.md
    work-list/SKILL.md
```

### 2. Changes from the original (IMPORTANT — must be generic)

The original commands are muellmann_4-specific. The plugin must work with ANY project:

#### Worktree path
- **Original:** `../muellmann_4-task-<name>` (hardcoded project name)
- **Generic:** Derive from current directory name: `../${PWD##*/}-task-<name>`
- **Note:** Claude Code has built-in worktree support under `.claude/worktrees/` — investigate whether to use that convention or stick with sibling directories. Sibling dirs are more visible and easier to navigate in terminal.

#### Symlinks step (work-start, step 7)
- **Original:** Hardcoded symlinks for `.testflight_deploy`, `fastlane/appstore_api`, `android/key.properties`
- **Generic:** Remove hardcoded symlinks entirely. Instead, add a note: "Configure `symlinkDirectories` in `.claude/settings.json` for large directories (e.g. `node_modules`). For project-specific files needed in worktrees, add symlink instructions to your project's CLAUDE.md."

#### Dependency check (work-continue, step 3)
- **Original:** Only checks for Flutter (`.dart_tool` / `flutter pub get`)
- **Generic:** Auto-detect project type and suggest appropriate install command:

| Indicator | Command |
|-----------|---------|
| `pubspec.yaml` | `flutter pub get` |
| `package-lock.json` | `npm install` |
| `pnpm-lock.yaml` | `pnpm install` |
| `yarn.lock` | `yarn install` |
| `Gemfile.lock` | `bundle install` |
| `go.sum` | `go mod download` |
| `Cargo.lock` | `cargo build` |
| `requirements.txt` | `pip install -r requirements.txt` |

Only suggest if dependencies appear missing (e.g. `node_modules` doesn't exist).

#### Remember sections (work-continue, work-close)
- **Original:** Hardcoded Flutter/Dart tips (`flutter analyze`, `dart format`, `bin/rake check`)
- **Generic:** Replace with: "Check project CLAUDE.md and rules for project-specific checks and conventions."

#### Main branch detection
- **Original:** Assumes `main`
- **Generic:** Detect via `git symbolic-ref refs/remotes/origin/HEAD` or fall back to `main`/`master`

#### Knowledge Agent query (work-start, work-continue)
- **Original:** Uses Knowledge Agent for context loading
- **Generic:** Keep as optional — if `.claude/knowledge/` exists, query it. Otherwise skip.

#### PR checks (work-check, work-close)
- **Original:** Uses `gh` CLI
- **Generic:** Keep `gh` but handle gracefully if not installed or no GitHub remote

### 3. Task file template

Keep the proven markdown template:
```markdown
# <Task Title>

## Goal
<What should be accomplished>

## Context
<Background information, why this is needed>

## Requirements
- [ ] Requirement 1
- [ ] Requirement 2

## Relevant Files
- `<file-path>`

## Notes
<Additional context>
```

### 4. Distribution

**Phase 1 — GitHub repo:**
- Public repo at `github.com/gering/claude-work-system`
- README with usage examples and workflow diagram
- Install via marketplace config (same approach as knowledge-system plugin)

## Design Decisions

### Why sibling worktree directories (not `.claude/worktrees/`)
Sibling directories (`../project-task-name/`) are more visible in file managers and terminals. They make it obvious that parallel work is happening. `.claude/worktrees/` is hidden and harder to navigate.

### Why skills (not commands)
Skills are the plugin-native way to provide slash commands. Commands (`.claude/commands/`) are project-local. Since we want this globally available via plugin, skills are the right mechanism.

### Why tasks/ lives in the repo
Task files are committed to the repo so team members can see pending work. They're lightweight markdown — no build artifacts or generated content.

## Reference

- **Working implementation (READ ONLY):** `/Users/robse/Projekte/Apps/muellmann_4/.claude/commands/work-*.md`
- **Sister plugin (for structure reference):** `/Users/robse/Projekte/Plugins/claude-knowledge-system/`
  - Especially: `plugins/knowledge-system/.claude-plugin/plugin.json` for manifest format
  - And: `plugins/knowledge-system/skills/*/SKILL.md` for skill file format
- **Claude Code worktree docs:** Research built-in worktree support and `symlinkDirectories` setting
