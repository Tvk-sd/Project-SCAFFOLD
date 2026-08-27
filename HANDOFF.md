# HANDOFF

Milestone: the three skills run on ADR 0001
Date: 2026-08-27

## Where this stands

Project SCAFFOLD is three Claude Code skills plus the philosophy behind them. As of today all three execute one shared decision record — `~/.claude/docs/adr/0001-kanonische-repo-struktur.md` — instead of each carrying its own idea of where files go. The state surface is now `PLAN.md` (orientation) + `HANDOFF.md` (this file) + `sessions/` (history), with git as the changelog; the old `PROJECT-TRACKER.md` convention is retired everywhere except this repo's own legacy copy.

`main` is pushed to the public remote. `PHILOSOPHY.md` — Thread 1, Pass 1 — is complete in substance but held back: Pass 2 is voice work and belongs to the human.

## Signal

ADR 0001 was correct for months and governed nothing, because the skills that execute it live at a second path and had drifted ahead. A decision is only in force where it runs — `diff -q` both paths before believing it.

## What is built

- `project-setup` v3.1.0 — scaffolds `CLAUDE.md`, `README.md`, three-section `PLAN.md`, `.gitignore`; creates no empty folders and no `/context/`
- `project-resume` v3.0.0 — freshness-checks `PLAN.md` against `docs/adr/` before quoting it
- `project-handoff` v3.0.0 — session record to `sessions/`, replaces `HANDOFF.md`, drafts the Signal and waits for the human
- All three verified identical to their installed copies in `~/.claude/skills/user/`
- ADR 0001 Open point #1 closed; contradiction table resolved except one deliberate row
- Repo structure per the ADR: `research/`, `reports/`, `sessions/`
- `PHILOSOPHY.md` Pass 1 — structurally complete, local only

## What is not built yet

- `PHILOSOPHY.md` Pass 2 — voice. Blocks Threads 2–4.
- Threads 2, 3, 4 — positioning piece, hot take, strategic narrative
- `project-resume` does not yet suggest which skill or pattern fits the next session
- This repo still carries `context/PROJECT-TRACKER.md`. Its open items were lifted into `PLAN.md`; the file itself is left for the human, because the Signal in it is theirs to move.

## Known traps

- **Two paths, one skill.** `skills/` here is the source; `~/.claude/skills/user/` is what actually runs. Change one, sync the other, or this repo documents behaviour that does not happen. `diff -q` is the check.
- **The remote is public.** `PHILOSOPHY.md` and `reports/substack-draft-the-re-entry-tax.md` are gitignored to keep them off it — which also means edits to them are **not** version-controlled. History up to today is on the local branch `local-drafts-2026-08-27`.
- **Retiring a skill means retiring its command.** `/project-handoff` pointed at nothing for weeks because only the skill was moved to `_deprecated/`.
- `PLAN.md` takes three sections and no checkboxes. A fourth section makes `project-resume` treat it as legacy and offer to migrate it.

## How to pick this up

Read `PLAN.md` — 30 seconds. Then either:

- **Content path:** `PHILOSOPHY.md` Pass 2. Voice, not structure — texture in the anchor story, heat in the opposition, self-implication throughout. Yours, not the AI's.
- **Tooling path:** decide whether to rename `project-*` → `scaffolding-*`. It is more accurate and it breaks all three `/project-*` commands, so it is a real cost, not a tidy-up.
