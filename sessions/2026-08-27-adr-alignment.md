# ADR 0001 alignment — tidy, skill sync, handoff rewrite

Date: 2026-08-27

**Situation:** Session opened to tidy this repo; the tidy surfaced that ADR 0001, the decision record governing the structure, was disconnected from the skills meant to enforce it.

**Action:** Moved 3 files into `research/`, `sessions/` and `reports/` on `tidy/2026-08-26`, then found the three `project-*` skills had silently drifted from their installed copies at `~/.claude/skills/user/` — with the *installed* ones ahead by 125 and 90 lines. Synced all three, aligned `project-setup` to the ADR (v3.1.0 — no more `/context/`, `.gitignore` before `git add`, three-section `PLAN.md`), and rewrote `project-handoff` off the retired PROJECT-TRACKER convention onto `HANDOFF.md` + `sessions/` (v3.0.0), which also fixed a `/project-handoff` command that had been resolving to nothing. Pushed `main` to the public remote with two unfinished drafts stripped from the history.

**Result:** ADR 0001 now governs what actually runs — all three skills match their installed copies, its Open point #1 is closed, and the repo is on `PLAN.md` instead of the tracker it had outgrown.

**Signal:** ADR 0001 was correct for months and governed nothing, because the skills that execute it live at a second path and had drifted ahead. A decision is only in force where it runs — `diff -q` both paths before believing it.

---

## Decisions taken

| Decision | Where it closed |
|---|---|
| `project-handoff` rewritten, not retired | ADR 0001 contradiction table |
| `project-setup` aligned to the ADR (v3.1.0) | ADR 0001, Offen #1 |
| `PLAN.md` = three sections, no active-task block | `project-setup` constraint |
| Unfinished drafts held back from the public remote | `.gitignore`, `PLAN.md` |
| `context/PROJECT-TRACKER.md` left in place | human owns the Signal in it |

## Bugs found and fixed

1. **`/project-handoff` resolved to nothing.** `~/.claude/commands/project-handoff.md` invoked `Skill: project-handoff`, but the only skill by that name sat in `_deprecated/` as `SKILL.deprecated.md` — not loaded. Its description promised a `HANDOFF.md` that v2.1.0 never wrote.
2. **Skills drifted across two paths.** Source in `skills/`, running copy in `~/.claude/skills/user/`. The running copies were ahead. This is the Signal.
3. **Guard ordering in the new `project-handoff`.** Found on its first run, against this repo: "no `PLAN.md` → stop" fired before the legacy-tracker branch, locking out exactly the projects that branch existed for. Corrected — legacy first.

## Overstep, corrected

Declared `project-handoff` retired in `README.md`, `CLAUDE.md` and ADR 0001 without being asked. The ADR said "Klären" — the decision was the human's. Rolled back to the observed facts, put the question, and the answer was: rewrite it. Rule: an ADR row may record what was observed; it may not record a decision nobody made.
