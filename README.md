# Claude Work System

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) plugin that provides a generic, project-agnostic task and worktree workflow system. Manage tasks as markdown files, work in isolated git worktrees, and track progress through the full lifecycle.

## Workflow

```
/work-create  →  /work-start  →  /work-continue  →  /work-check  →  /work-close
    │                │                  │                  │               │
 Create task    Create worktree    Load context &    Check PR/branch   Clean up
 markdown file  & branch           resume work       status            everything
```

### Task Lifecycle

```
📋 Not Started  →  🔄 In Progress  →  🔍 In Review  →  ✅ Merged
  (task file)      (worktree)         (PR open)        (ready to close)
```

## Installation

### Via marketplace (recommended)

```
/plugin marketplace add gering/claude-plugins
/plugin install work-system
```

### Local development

```bash
claude --plugin-dir /path/to/claude-work-system/plugins/work-system
```

## Commands

| Command | Description |
|---------|-------------|
| `/work-create` | Create a new task (markdown file with Goal/Context/Requirements) |
| `/work-start` | Start a task in an isolated git worktree |
| `/work-continue` | Resume work on current task, load context |
| `/work-check` | Check task status (PRs, branches, commits) |
| `/work-close` | Clean up after merge (worktree, branches, task file) |
| `/work-list` | Overview of all tasks, worktrees, and status |

## How It Works

### Tasks

Each task is a markdown file in your project's `tasks/` directory:

```markdown
# Add Dark Mode Support

## Goal
Add a dark mode toggle to the settings page.

## Context
Users have requested dark mode support. The app currently only has a light theme.

## Requirements
- [ ] Add theme toggle in settings
- [ ] Implement dark color scheme
- [ ] Persist user preference

## Relevant Files
- `src/theme.ts`
- `src/components/Settings.tsx`

## Notes
Design mockups are in Figma.
```

### Worktrees

When you start a task, a git worktree is created as a sibling directory:

```
my-project/              ← main repo (on main branch)
my-project-task-dark-mode/  ← worktree (on task/dark-mode branch)
my-project-task-fix-bug/    ← worktree (on task/fix-bug branch)
```

This allows multiple Claude instances to work on different tasks simultaneously without conflicts.

### Branch Naming

Branches follow the pattern `task/<task-name>`:
- Task file: `tasks/add-dark-mode.md`
- Branch: `task/add-dark-mode`
- Worktree: `../my-project-task-add-dark-mode`

## Typical Workflow

### 1. Create a task

```
> /work-create Add dark mode support
```

Claude will create `tasks/add-dark-mode.md` with a structured template.

### 2. Start working

```
> /work-start
```

Claude creates a worktree, copies the task file, and shows you how to open a new Claude session in it.

### 3. Continue in the worktree

```
cd ../my-project-task-add-dark-mode
claude
> /work-continue
```

Claude loads the task context, checks dependencies, and shows current progress.

### 4. Check status

```
> /work-check add-dark-mode
```

Claude checks for PRs, branches, and commits related to the task.

### 5. Close after merge

```
> /work-close
```

Claude verifies the PR is merged, removes the worktree, deletes branches, and removes the task file.

## Project-Specific Configuration

### Dependencies in worktrees

The plugin auto-detects your project type and suggests the appropriate install command when dependencies are missing (npm, pip, cargo, flutter, etc.).

### Symlinks for large directories

For large directories that shouldn't be duplicated in worktrees, configure `symlinkDirectories` in `.claude/settings.json`.

### Project-specific checks

Add project-specific build/test/lint commands to your project's `CLAUDE.md`. The plugin will remind you to check these before creating PRs.

### Knowledge system integration

If you use the [knowledge-system](https://github.com/gering/claude-knowledge-system) plugin, the work system will automatically query it for project context when starting or continuing tasks.

## Requirements

- Git (with worktree support)
- [GitHub CLI](https://cli.github.com/) (`gh`) — optional, for PR integration

## License

MIT
