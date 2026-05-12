# Project SCAFFOLD

Three Claude Code skills that form a complete project lifecycle loop.

| Skill | Trigger | What it does |
|---|---|---|
| `project-setup` | `/project-setup` | Scaffolds CLAUDE.md, README, /context/ folder, git init |
| `project-handoff` | `/project-handoff` | Creates or updates PROJECT-TRACKER.md — session log, Signal, CHANGELOG sync |
| `project-resume` | `/project-resume` | Orients to current state at session start — reads last Signal, Now/Next queue |

## Install

Copy any skill folder into `~/.claude/skills/user/` and restart Claude Code.

```
~/.claude/skills/user/
├── project-setup/SKILL.md
├── project-handoff/SKILL.md
└── project-resume/SKILL.md
```

## Workflow

```
/project-setup      ← first session, new project
/project-resume     ← every session start
/project-handoff    ← every session end (or at milestones)
```

The three skills share a common state surface: `context/PROJECT-TRACKER.md` and `context/CHANGELOG.md`.
