---
version: 3.0.0
name: project-handoff
description: Closes a session or milestone — writes the session record to sessions/, refreshes root HANDOFF.md, and hands the Signal to the human to approve. Updates PLAN.md only inside its three sections. Triggers: "update handoff", "project handoff", "milestone reached", "onboard a collaborator", "pause this project", "hand this off", "document what's been built", "wrap up this session", "end of session", "what's the state of this project".
---

## Purpose

Close a session so the next one does not pay to re-derive it.

Three artefacts, three different jobs. Keeping them apart is this skill's whole discipline:

| File | Job | Lifecycle |
|---|---|---|
| `PLAN.md` (root) | orientation in 30 seconds | shrinks and shifts — never accumulates |
| `HANDOFF.md` (root) | formal milestone handoff — the current technical state | **replaced** at each milestone |
| `sessions/YYYY-MM-DD-<slug>.md` | what happened in one session | append-only, one file per session |

The history lives in `sessions/` and in git. That is what lets `HANDOFF.md` be replaced instead of grown — the failure mode that killed the v2.x tracker was a state file with no deletion moment, which rotted into a changelog nobody read.

**The human owns the Signal.** This skill drafts it. It never writes it unapproved.

---

## What it does not do

- It does not create `/context/` — retired by ADR 0001 §2b
- It does not write `PROJECT-TRACKER.md` or `CHANGELOG.md` — git history is the changelog
- It does not add `[x]` checkboxes or a `Done` section to `PLAN.md`
- It does not add an "Active task" section to `PLAN.md`
- It does not decide the Signal

---

## Step 1 — Read the state

```sh
ls PLAN.md HANDOFF.md sessions/ 2>/dev/null
git log -10 --format='%ad %s' --date=short 2>/dev/null
```

Resolve in this order. The legacy case is checked **before** the missing-PLAN case — a project on the old convention has no `PLAN.md` by definition, so checking for it first would lock exactly those projects out.

1. **Legacy `context/PROJECT-TRACKER.md` exists** → do not write to it, ever. Say once: "This project runs on the retired PROJECT-TRACKER convention. I can lift its open items into a root `PLAN.md` and leave the tracker untouched for you to retire yourself — the Signal in it is yours, not mine to move." Migrate only on yes, then continue. On no, continue anyway and write `HANDOFF.md` + the session record; those are independent of `PLAN.md`.
2. **No `PLAN.md` and no legacy tracker** → say: "No PLAN.md found. Run /project-setup first." Stop.
3. **`PLAN.md` exists** → continue.

Never skip Steps 4 and 5 because `PLAN.md` is missing. The session record and `HANDOFF.md` are the parts that carry; `PLAN.md` is the part that can be rebuilt.

Read `PLAN.md`. Use git log for what actually changed — not the conversation alone. The conversation remembers intentions; git remembers what landed.

---

## Step 2 — Draft the session record

Draft, do not write yet.

**Situation** — one sentence: the state when the session started.
**Action** — 2–3 sentences: what happened, what was built or decided.
**Result** — one sentence: what changed.

Then draft the **Signal**: one sentence, written as a note to future-you. What would you wish you had remembered? A task, a warning, a method, a hunch — whatever has the most carry.

The Signal is not a summary. A summary of the session is already in Situation / Action / Result. The Signal is the one thing that would otherwise be lost.

---

## Step 3 — Hand the Signal over

Present to the human:

```
**Situation:** [draft]
**Action:** [draft]
**Result:** [draft]

**Suggested Signal:** [draft]
```

Then ask, once:

> "Think of the Signal as a note to future you — edit it, replace it, or keep it. One sentence, your call."

**Wait.** Do not write any file before the human answers. Co-ownership is the point: the AI drafts, the human decides. A Signal the human did not choose is a summary wearing a Signal's name.

---

## Step 4 — Write the session record

Write `sessions/YYYY-MM-DD-<slug>.md` — ISO date first, lowercase, hyphens (ADR 0001 §4). The slug names the session's subject, e.g. `2026-08-27-handoff-skill-rewrite.md`.

```markdown
# [Session subject]

Date: YYYY-MM-DD

**Situation:** [one sentence]
**Action:** [2–3 sentences]
**Result:** [one sentence]
**Signal:** [the human's approved sentence, verbatim]
```

One file per session. Never append to yesterday's. If a file for today already exists, add a suffix: `-2`.

---

## Step 5 — Replace HANDOFF.md

Write root `HANDOFF.md` fresh. It describes the state **now** — it is not a log.

```markdown
# HANDOFF

Milestone: [what was just reached]
Date: YYYY-MM-DD

## Where this stands
[3–5 sentences. Enough for someone with no context to know what exists and what works.]

## Signal
[The human's approved sentence, verbatim.]

## What is built
[Bullets. Only what actually landed — check against git log, not the conversation.]

## What is not built yet
[Bullets. The known gaps. Say "nothing known" rather than leaving it blank.]

## Known traps
[Anything that would cost the next session an hour. Or: none known.]

## How to pick this up
[The literal first move: the command to run, the file to read, the decision to make.]
```

Replace the file. Do not merge, do not append, do not keep a history section. The history is in `sessions/` and in git — that is exactly why this file is allowed to be short.

---

## Step 6 — Touch PLAN.md, minimally

Only inside its three sections. Nothing else in that file is this skill's business.

1. **Open — with me** — anything now waiting on the human, one line each. Delete lines that got decided this session.
2. **Open — with AI** — the next queued item, or the pointer to the issue tracker.
3. **Roadmap-lite** — only if the milestone changed what comes next. Never to record what happened.

Never add a section. Never add `[x]`. Finished work disappears from `PLAN.md`; it does not get ticked off.

---

## Step 7 — Confirm

Report the changes. Do **not** print the files back.

```
Session record: sessions/2026-08-27-<slug>.md
HANDOFF.md:     replaced — milestone "[name]"
PLAN.md:        [n] line(s) added to Open — with me, [n] removed
Signal:         [the approved sentence]
```

---

## Constraints

- Never write any file before the human has answered on the Signal.
- Never paraphrase the approved Signal. Verbatim, everywhere it appears.
- Never grow `HANDOFF.md`. It is replaced, never appended to.
- Never add a section, a checkbox, or an active-task block to `PLAN.md`.
- Never write `PROJECT-TRACKER.md`, `CHANGELOG.md`, or anything under `/context/`.
- Never claim something is built without a commit behind it. Check git log.
- Do not print the written files back into the conversation — report a change summary. (See Gotchas.)

---

## Gotchas

<!-- Add a line here each time this skill produces the wrong output or misses something important. Fill from real failures, not hypotheses. -->

- **Looping on save (v2.x):** displaying the full file inline after saving made Claude re-read the automation rules embedded in it and act on them recursively. Fix: report a change summary, never the file.
- **v2.x rotted (Diptychon, 2026-07-12):** `PROJECT-TRACKER.md` served two jobs — changelog and open items — and had no moment where anything was deleted. It became append-only, open decisions became unfindable, and an agent had to reconstruct them. v3.0.0 splits the jobs: history to `sessions/`, current state to a `HANDOFF.md` that is replaced, orientation to `PLAN.md`.
- **2026-08-27, first run (this repo):** the draft ordered Step 1 as "no `PLAN.md` → stop" ahead of the legacy-tracker branch. A project still on `PROJECT-TRACKER.md` has no `PLAN.md` by definition, so the guard locked out exactly the projects the legacy branch was written for. Order corrected: legacy first, missing-PLAN second. General rule — a precondition that stops the run must be checked *after* the migration path that would satisfy it.
- **2026-08-27:** v2.1.0 sat in `_deprecated/` while `~/.claude/commands/project-handoff.md` still invoked `Skill: project-handoff`, and the command's own description promised `HANDOFF.md` — an artifact the skill never wrote. The command was dangling. If this skill is ever retired again, retire the command in the same commit.

---

## Progressive Updates

Whenever the user explicitly states not to do something (e.g. "don't ask for X", "stop doing Y", "never include Z"), automatically edit the role and behaviour description at the top of this SKILL.md to reflect that constraint permanently. This ensures the skill adapts to user preferences over time without requiring repeated instructions.
