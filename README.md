# Project SCAFFOLD

## Problem

AI-assisted work is session-based. Context windows reset. Humans step away and return days later with no shared record of where things stand.

Two failure modes:

- **For the AI:** every new session burns tokens on orientation instead of output — the human re-explains intent, constraints, and progress before anything useful happens.
- **For the human:** without a structured record, decisions blur, rationale fades, and projects drift from their original intent without anyone noticing.

Tools like context-mode reduce token burn. They don't solve the collaboration problem. The human still needs to re-orient themselves to the project — and that cost is theirs alone.

## Hypothesis

By creating standardized, lightweight documentation that both human and AI can read and write, context becomes durable and portable — reducing re-entry friction, improving output consistency, and giving both parties a shared checkpoint to build from.

## The answer

A standalone scaffold — three documents plus hooks — that standardizes the context reset point: the moment when a human or AI needs to stop, hand off, and resume cleanly.

Built on one philosophy: **context should be co-owned.** The AI maintains it. The human defines and corrects it.

---

## Skills

Three Claude Code skills that form a complete project lifecycle loop.

| Skill | Trigger | What it does |
|---|---|---|
| `project-setup` | `/project-setup` | Scaffolds CLAUDE.md, README, root PLAN.md, .gitignore, git init |
| `project-resume` | `/project-resume` | Orients at session start — checks PLAN.md is still true against the newest decision record, then reads it |
| `project-handoff` | `/project-handoff` | Closes a session or milestone — writes the session record to `sessions/`, replaces `HANDOFF.md`, hands the Signal to the human to approve |

Three files, three jobs, no overlap:

| File | Job | Lifecycle |
|---|---|---|
| `PLAN.md` | orientation in 30 seconds | shrinks and shifts — never accumulates |
| `HANDOFF.md` | current technical state at a milestone | replaced each time |
| `sessions/YYYY-MM-DD-<slug>.md` | what happened in one session | one file per session |

Git history is the changelog. Decisions close in `docs/adr/`.

Folder structure is fixed by ADR 0001, kept at `~/.claude/docs/adr/0001-kanonische-repo-struktur.md` so it is shared across all repos. Neither skill defines its own structure; both read that one.

## Workflow

```
/project-setup      ← first session, new project
/project-resume     ← every session start
/project-handoff    ← every session end (or at milestones)
/repo-organiser     ← when the folder drifts from ADR 0001
```

## Install

Copy any skill folder into `~/.claude/skills/user/` and restart Claude Code.

```
~/.claude/skills/user/
├── project-setup/SKILL.md
├── project-handoff/SKILL.md
└── project-resume/SKILL.md
```

All three are installed. `/project-handoff` resolves to `project-handoff/SKILL.md` by name — if you move or rename that folder, the `/project-handoff` command stops resolving silently.

## Scope

**In:** Three template documents, README, install instructions, optional Claude Code skills and hooks

**Out:** GUI, SaaS layer, cross-tool support beyond Claude Code, AI writing the Signal without human input
