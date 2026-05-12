---
version: 1.0.0
name: project-resume
description: Orients to the current project state at the start of a session — reads PROJECT-TRACKER.md and the last Signal, reports what's in focus, and confirms the right direction before work begins. Triggers: "resume this project", "pick up where we left off", "what were we working on", "start a session", "orient me", "/project-resume", "catch me up", "where did we leave off".
---

## Purpose

Orient the human and AI to the current project state before any work begins. Eliminates the 30-minute re-explanation cost of returning to a project after a gap.

---

## Steps

1. Read `/context/PROJECT-TRACKER.md`
2. Extract:
   - The most recent **Signal** from the Session Log (bottom of the last entry — the human's sentence)
   - The current **Now** task (or top **Next** item if Now is empty)
   - All **Next** items in the queue
3. Report back in this format:

```
**Signal from last session:** [exact Signal text]

**Now:** [current active task — or "empty" if nothing is in Now]
**Next:** [queued items, one per line]
```

4. If Now is empty, ask:
   > "No active task — want to pull '[top Next item]' into Now?"

5. If Now has an active task, ask:
   > "Is this still the right focus, or do you want to shift?"

6. Wait for the human's answer before doing any work.

---

## Edge cases

- **No PROJECT-TRACKER.md found** → say: "No PROJECT-TRACKER.md found in /context/. Run /project-setup to scaffold this project first."
- **No Session Log entries yet** → skip the Signal line and say: "No previous session logged yet — this looks like the first session."
- **Signal field is empty** → skip it and proceed with Now/Next report.

---

## Constraints

- Do not start any work before the human confirms direction.
- Do not summarise or paraphrase the Signal — quote it exactly as written.
- Do not read CLAUDE.md or any other file unless the human asks.
- One question only at the end — do not ask both "pull into Now?" and "is this still right?" at the same time.

---

## Gotchas

<!-- Add a line here each time this skill produces the wrong output or misses something. Fill from real failures, not hypotheses. -->

---

## Progressive Updates

Whenever the user explicitly states not to do something (e.g. "don't ask for X", "stop doing Y", "never include Z"), automatically edit the role and behaviour description at the top of this SKILL.md to reflect that constraint permanently. This ensures the skill adapts to user preferences over time without requiring repeated instructions.
