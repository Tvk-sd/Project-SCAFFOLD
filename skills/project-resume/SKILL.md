---
version: 3.0.0
name: project-resume
description: Orients to the current project state at the start of a session — checks whether PLAN.md is still true against the newest decision record and commit, then reads it (Roadmap-lite, Open — with me, Open — with AI; legacy fallback to PROJECT-TRACKER.md), reports what's in focus, and confirms the right direction before work begins. Triggers: "resume this project", "pick up where we left off", "what were we working on", "start a session", "orient me", "/project-resume", "catch me up", "where did we leave off".
---

## Purpose

Orient the human and AI to the current project state before any work begins. Eliminates the 30-minute re-explanation cost of returning to a project after a gap.

A state file is a claim about the present, not proof of it. Establish that it is still true before quoting it — a confidently reported stale plan is worse than no report, because it sends the session after voided work.

---

## Steps

**1. Freshness check — before reading PLAN.md for content.**

Compare modification times and dates:

```sh
ls -la PLAN.md docs/adr/ 2>/dev/null | tail -20
git log -5 --format='%ad %s' --date=short 2>/dev/null
```

Establish two facts:
- Is any decision record (`docs/adr/`, spec, PRD) **newer** than `PLAN.md`?
- Does the most recent commit describe a decision `PLAN.md` does not mention?

If either is true, read the newer record and continue at Step 4. If both are false, `PLAN.md` is current — continue at Step 2.

**2. Read `PLAN.md`** at the project root and extract its three sections:
   - **Roadmap-lite** — the governing decision in one line + the ordered next steps (quote it, don't paraphrase)
   - **Open — with me** / **Offen — bei Till** — every open human decision/action
   - **Open — with AI** / **Offen — bei AI** — the next queued item (follow the pointer to the issue tracker if there is one and count what's `ready-for-agent`)

**3. Report** in this format:

```
**Roadmap:** [Roadmap-lite, verbatim]

**Open — with you:** [open items, one per line — or "nothing open"]
**Next (AI):** [top queued item]
```

Then ask one question:
> "Is this still the right focus, or do you want to shift?"

**4. Contradiction path** — only if Step 1 found a newer record.

Report the conflict *instead of* the plan. Do not present both as equally true:

```
⚠️ **PLAN.md may be stale.** [ADR/record] ([date]) is newer than PLAN.md ([date]).

**It decided:** [the decision, one line, quoted]
**PLAN.md still says:** [the specific contradicting lines]
```

Then ask:
> "Update PLAN.md to match, or is the plan right and the record outdated?"

Do not proceed with any work until that is resolved. A contradiction is the most valuable thing this skill can find — it costs one session to fix and several to work around.

**5. Wait** for the human's answer before doing any work.

---

## Legacy mode (pre-v3 projects)

If there is no root `PLAN.md` but `/context/PROJECT-TRACKER.md` exists, this is a pre-2026-07 project:

1. Read the tracker; extract the last **Signal** (Session Log), the **Now** task, and **Next** items; report those instead (quote the Signal exactly).
2. Then offer once: "This project still uses the retired PROJECT-TRACKER convention — want me to migrate it? (Open items → root PLAN.md, tracker → context/archive/.)" Migrate only on yes.

---

## Edge cases

- **Neither PLAN.md nor PROJECT-TRACKER.md found** → say: "No PLAN.md found at the root. Run /project-setup to scaffold this project first."
- **Roadmap-lite is TBD/empty** → skip that line and flag: "No roadmap set yet — worth 3 lines before starting?"
- **Open items reference dates > 2 weeks old** → report them normally but flag the oldest as possibly stale.
- **PLAN.md still has an "Aktiver Task" / "Active task" section or `[x]` checkboxes** → it predates the current three-section spec. Report normally, then offer once: "PLAN.md uses the retired active-task format — want me to migrate it to the three-section spec?"
- **No git repo and no decision folder** → say so in one line ("no ADRs or git history to check freshness against") and continue at Step 2. Never silently skip the check.

---

## Constraints

- Do not start any work before the human confirms direction.
- Quote Roadmap-lite and any legacy Signal exactly — never paraphrase them.
- Never report `PLAN.md` as current without having run Step 1. Reporting a stale plan confidently is this skill's main failure mode.
- Read decision records and git history freely — that is Step 1's job. Do not read anything else unless the human asks.
- When a record and the plan disagree, the newer one is the lead and the plan is the suspect — but report both and let the human decide. Never edit `PLAN.md` unasked.
- One question only at the end.

---

## Gotchas

<!-- Add a line here each time this skill produces the wrong output or misses something. Fill from real failures, not hypotheses. -->

- On Diptychon (2026-07-12) the answer to "what's open?" was scattered across chat, memory, and tracker prose — the resume report above only works if end-of-task discipline keeps PLAN.md true. If the report looks thin, distrust it and say so rather than presenting it as complete.
- 2026-08-04 (Diptychon): `PLAN.md` listed a Reach-Test and a demand test that ADR 0008 had voided the night before. v2.0.0 would have reported both as live work and sent the session after dead tasks — its constraints actively forbade reading the ADR that said so. Step 1 exists because of this.

---

## Progressive Updates

Whenever the user explicitly states not to do something (e.g. "don't ask for X", "stop doing Y", "never include Z"), automatically edit the role and behaviour description at the top of this SKILL.md to reflect that constraint permanently. This ensures the skill adapts to user preferences over time without requiring repeated instructions.
