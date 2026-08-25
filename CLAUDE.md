# Project SCAFFOLD

## Project
Three Claude Code skills — `project-setup`, `project-handoff`, `project-resume` — plus the philosophy behind them. A co-owned context protocol that standardizes the stop/handoff/resume points in AI-assisted work, so re-entry stops costing a session.

---

## Stack
Markdown skill files. Plain text. No build step, no dependencies.

## Key files
- `skills/project-setup/SKILL.md` — scaffolds CLAUDE.md, README, /context/, git init
- `skills/project-handoff/SKILL.md` — creates/updates PROJECT-TRACKER.md, session log, Signal
- `skills/project-resume/SKILL.md` — orients to current state at session start
- `README.md` — repo entry point: Problem → Hypothesis → Answer
- The folder structure these skills scaffold is fixed by `~/.claude/docs/adr/0001-kanonische-repo-struktur.md`. All three skills still deviate from it — they scaffold and read `/context/`, which the ADR retires.
- `PHILOSOPHY.md` — foundational POV (Thread 1). Pass 1 done; Pass 2 = voice, pending

---

## Constraints
- Plain text in the project root — never a separate tool or web service. Locality is part of the design.
- The scaffold must be lightweight enough to retrofit mid-stream. If adoption takes 45 minutes, no one will.
- The human owns the Signal. The AI drafts, the human decides. Co-ownership is not negotiable.
- Not in the memory business — in the attention business. Do not reframe this as an AI-memory tool.
- Workflow-agnostic. The skills create a context surface; they do not prescribe how to build or ship.

---

## Pre-build checklist
Run before touching any skill or doc:

1. **State check** — Read `context/PROJECT-TRACKER.md` for current stage, Signal, and open threads.
2. **Voice check** — PHILOSOPHY.md and any content thread must sound like the human, not the AI. Pass-2 voice work is the human's.

---

## Process
- Test changes to a skill by running it before committing.
- Ask before committing or pushing to the GitHub remote.

---

## Tool permissions
- Read / write files freely
- Ask before: `git commit`, `git push`

---

## Key documents
**Read at session start:**
- `context/PROJECT-TRACKER.md` — current status, Signal, open threads

**Read only when relevant:**
- `PHILOSOPHY.md` — the foundational POV; the four content threads derive from it

---

## The four threads
Content work derives from the philosophy in this order:
1. **Philosophy of re-orientation** — PHILOSOPHY.md (foundation)
2. **Scaffolding as PM "leading with structure"** — positioning piece
3. **"AI collaboration is a discipline, not a vibe"** — hot take
4. **The bet / why now / the seam** — strategic narrative

---

## Model
- Default: claude-sonnet-4-6

<!-- Repo: github.com/Tvk-sd/Project-SCAFFOLD -->
