# Project SCAFFOLD

## Project
Three Claude Code skills — `project-setup`, `project-handoff`, `project-resume` — plus the philosophy behind them. A co-owned context protocol that standardizes the stop/handoff/resume points in AI-assisted work, so re-entry stops costing a session.

---

## Stack
Markdown skill files. Plain text. No build step, no dependencies.

## Key files
- `skills/project-setup/SKILL.md` (v3.1.0) — scaffolds CLAUDE.md, README, root PLAN.md, .gitignore, git init
- `skills/project-resume/SKILL.md` (v3.0.0) — orients at session start; freshness-checks PLAN.md against `docs/adr/` before quoting it
- `skills/project-handoff/SKILL.md` (v3.0.0) — closes a session or milestone: session record to `sessions/`, replaces root `HANDOFF.md`, drafts the Signal and waits for the human. Touches `PLAN.md` only inside its three sections.
- `README.md` — repo entry point: Problem → Hypothesis → Answer
- `PHILOSOPHY.md` — foundational POV (Thread 1). Pass 1 done; Pass 2 = voice, pending

## Structure
Fixed by `~/.claude/docs/adr/0001-kanonische-repo-struktur.md`. Not improvised, not redefined in a skill.

`research/` found · `reports/` produced · `sessions/` what happened · `sandbox/` attempts · `docs/adr/` decisions · `archive/YYYY-MM-DD/` dead (moved, never deleted).

State files, three jobs, no overlap: `PLAN.md` orients in 30 seconds (three sections, no checkboxes, no active-task block) · `HANDOFF.md` is the current technical state, replaced at each milestone · `sessions/` holds the history. Git is the changelog.

The skills in this repo must stay consistent with that ADR. When the ADR changes, `skills/` changes with it — and the copies in `~/.claude/skills/user/` get re-synced, or the running behaviour silently diverges from the source here.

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

1. **State check** — Read `context/PROJECT-TRACKER.md` for current stage, Signal, and open threads. **Legacy:** this repo has no root `PLAN.md` yet, so the retired tracker is still the state file. Migrating it is a human decision — the Signal is the human's.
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
- `context/PROJECT-TRACKER.md` — current status, Signal, open threads. Legacy format (see Pre-build checklist); this repo's own skills have moved on to root `PLAN.md`.

**Read only when relevant:**
- `reports/transferable-learnings.md` — what this project taught about work in general. Canonical location; other repos cite it as `project-scaffold#N` and never copy it.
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
