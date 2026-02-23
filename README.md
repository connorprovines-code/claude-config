# Claude Code Config

Portable behavioral instructions for Claude Code CLI.

## Setup

Copy `CLAUDE.md` to your Claude Code config directory:

```bash
# macOS / Linux
cp CLAUDE.md ~/.claude/CLAUDE.md

# Windows (Git Bash / MSYS2)
cp CLAUDE.md ~/.claude/CLAUDE.md
```

## What This Does

`~/.claude/CLAUDE.md` is loaded as global instructions for every Claude Code session. It defines:

- **Workflow Orchestration** — Plan-first, subagent strategy, self-improvement loops
- **Verification Standards** — Never mark done without proof
- **Task Management** — `tasks/todo.md` and `tasks/lessons.md` conventions
- **Core Principles** — Simplicity, no laziness, minimal impact

## Pulling Updates

```bash
cd ~/claude-config && git pull && cp CLAUDE.md ~/.claude/CLAUDE.md
```
