# Project SCAFFOLD — Tracker
**Status:** In Progress
**Last updated:** 2026-05-14

---

## How Claude should update this tracker

<!-- These rules apply during regular project sessions, not during the project-handoff skill execution itself. -->

Rules that apply in every session — follow automatically, no instruction needed:

1. **On task complete** → mark `[x]`, move item to `### Done` within the same stage block
2. **Ad-hoc tasks** → any work done mid-session that was not pre-tracked must be added to `### Done` immediately when shipped — do not leave untracked work out of the record
3. **Now is empty** → pull the top item from Next into Now
4. **Stage complete** → collapse the stage block to a one-line summary under `## Completed Stages`
5. **Done section > 8 items** → oldest items move to `CHANGELOG.md` (append entry, dated, 1–3 sentences)
6. **Update `Last updated`** at the end of every session that touches the tracker

---

## Stage 1 — Repo + Philosophy — Active

### Now
- [ ] PHILOSOPHY.md Pass 2 — bring voice: texture in the anchor story, heat in the opposition, self-implication throughout, find the one line too strong to keep

### Next
- [ ] Push PHILOSOPHY.md to the GitHub remote once Pass 2 lands
- [ ] Draft Thread 2 — scaffolding as PM "leading with structure" (positioning piece)

### Later
- [ ] Draft Thread 3 — "AI collaboration is a discipline, not a vibe" (hot take)
- [ ] Draft Thread 4 — the bet / why now / the seam (strategic narrative)
- [ ] Rename skills `project-*` → `scaffolding-*` (more accurate — they're about the scaffold layer, not projects)
- [ ] Add `project-resume` capability to suggest *which skill/pattern* to use next session

### Done
- [x] Pushed `project-setup`, `project-handoff`, `project-resume` to github.com/Tvk-sd/Project-SCAFFOLD — 2026-05-14
- [x] Wrote README — Problem → Hypothesis → Answer framing — 2026-05-14
- [x] Grilled Thread 1 (philosophy of re-orientation) — 8 branches resolved — 2026-05-14
- [x] Produced PHILOSOPHY.md Pass 1 — substance complete, voice pending — 2026-05-14
- [x] Spun Project SCAFFOLD out to its own repo/folder + tracker — 2026-05-14

---

## Completed Stages
*(none yet)*

---

## Resume

**Prompt:** "Resume Project SCAFFOLD. Read CLAUDE.md and PROJECT-TRACKER.md."

Key context:
- Repo: github.com/Tvk-sd/Project-SCAFFOLD — local clone *is* this folder
- `PHILOSOPHY.md` (project root) — Thread 1, Pass 1 done. Pass 2 is voice work and belongs to the human. Held local — not yet pushed to the remote.
- Philosophy spine: three pillars (stakes, priority, attention) · three layers (systematic, structural, individual) · three decision points (setup, handoff, resume) · boundary = "stakes meet continuity"
- Named opposition: vibe-coding camp (cultural), "just use Notion" camp (substitutional). Not the memory camp — different axis.
- Four content threads (see CLAUDE.md) — Threads 2–4 derive from PHILOSOPHY.md
- Spun out from `12 - claude-infrastructure` on 2026-05-14

---

## Session Log

<!-- Most recent entry at top. AI writes Situation, Action, Result and suggests Signal. Human owns the Signal. -->

### 2026-05-14
**Situation:** Session opened to get the three scaffolding skills onto GitHub; expanded into positioning and philosophy work, then spun Project SCAFFOLD out as its own project.
**Action:** Pushed all three skills to github.com/Tvk-sd/Project-SCAFFOLD with a Problem → Hypothesis → Answer README. Ran a grill-me session on "Thread 1 — the philosophy of re-orientation," resolving eight branches (cost unit, cause, session definition, why the human owns the Signal, the three-layer model, the three decision points, named opposition, the boundary). Produced PHILOSOPHY.md Pass 1. Cloned the repo to a permanent sibling folder and scaffolded it with CLAUDE.md + this tracker.
**Result:** Project SCAFFOLD is a standalone project — GitHub repo, local folder, CLAUDE.md, tracker. PHILOSOPHY.md exists as a structurally complete first draft.
**Signal:** PHILOSOPHY.md has the bones — Pass 2 is voice, not structure: add texture, heat, and self-implication, then it can anchor Threads 2–4.
