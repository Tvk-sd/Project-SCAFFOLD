---
version: 2.0.0
name: project-setup
description: Scaffolds a new Claude Code project: CLAUDE.md, README.md, /context/ folder with PROJECT-TRACKER.md + CHANGELOG.md, git init. Triggers: "set up a new project", "initialize a project", "new project setup", "project setup", "/project-setup", "start a new project", "scaffold this project", "create a new project".
---

## Purpose

This skill scaffolds a Claude Code project so that every future session starts with full context — no re-explaining the stack, no re-deriving conventions, no "what is this project again?" overhead.

It is workflow-agnostic. It does not prescribe how you build, plan, or ship. It creates a context surface that any workflow — manual, conductor-based, or otherwise — can read and write to.

**What it produces:**

1. `CLAUDE.md` — project identity: what it is, how to run it, stack, structure, conventions (project root)
2. `README.md` — human-readable entry point for GitHub and collaborators (project root)
3. `/context/PROJECT-TRACKER.md` — living state: what is pending, what is next, how to resume
4. `/context/CHANGELOG.md` — history log: what changed and why
5. `git init` + first commit — version control from session one

**What it does not do:**

- It does not prescribe a build workflow
- It does not create spec or vision documents (those come from separate tools or manual work)
- It does not configure CI, deployment, or any external service

---

## Phase 0 — Safety check

Before asking anything, inspect the current working directory:

- If `CLAUDE.md` exists: say — "CLAUDE.md already exists here. Do you want to **overwrite**, **merge** (I'll read it and add any missing sections), or **cancel**?" Wait for the answer before proceeding.
- If `/context/PROJECT-TRACKER.md` exists: note it. Write fresh only if overwrite is chosen.
- If `.git/` exists: skip `git init` in Phase 4 — only add and commit the new files.

---

## Phase 1 — Gather context

Ask all questions as a single numbered list. Do NOT ask one at a time. Wait for all answers before proceeding.

> To scaffold your project, I need a few details:
>
> 1. **Project name + slug** — human name and a URL-safe slug, e.g. "Endless Tower" → `endless-tower`
> 2. **What is this project?** — 1–2 sentences: what it does, and for whom
> 3. **Project type** — web app / API / script / data pipeline / AI tool / other
> 4. **Tech stack** — language, frameworks, database — or "not decided yet"
> 5. **How to run it locally** — the exact command to start it — or "TBD"
> 6. **Any decisions already locked in?** — constraints or choices Claude should not second-guess — or "none yet"
> 7. **Is this going on GitHub?** — yes / no (determines whether README gets a public-facing description)

If the user provides partial answers, fill missing fields with `TBD` placeholders. Do not block on incomplete information.

---

## Phase 2 — Generate CLAUDE.md

Populate the template below from Phase 1 answers. Show the complete draft to the user before writing.

**Structure rules (apply to every generated CLAUDE.md):**
- No persona block — never write "You are a..." or role-framing language
- Every instruction must be a concrete rule, file reference, or prohibition — no adjectives or style guidance
- Constraints are written as prohibitions ("No X", "Do not Y") not preferences ("prefer X", "favour Y")
- Pre-build checklist is always a top-level section, never buried inside Rules

```markdown
# [Project Name]

## Project
[1–2 sentence description from answer 2]

---

## Stack
[Tech choices from answer 4, or: TBD — fill in after the first build session]

## Key files
[Leave blank for now — fill in once the folder structure is established]

---

## Constraints
[Locked-in technical decisions and prohibitions from answer 6.
Write each as a hard rule, e.g. "No X outside Y", "Do not Z".
Or: None locked in yet — add constraints here as decisions are made.]

---

## Pre-build checklist
Run before touching any component:

1. **State check** — Read PROJECT-TRACKER.md to confirm current stage, next task, and open blockers.
[Add further checks here as the project establishes its own review or design gates.]

Do not proceed with any component build until all checks are complete.

---

## Process
- Test after each individual change — never batch before testing
- Create a restore file (`filename-WORKING.ext`) before any risky edit

---

## Tool permissions
- Read / write files freely
- Allowed to run: [run command from answer 5, or: TBD]
- Ask before: `git commit`, `git push`, installing new packages

---

## Key documents
**Read at session start:**
- `context/PROJECT-TRACKER.md` — current status, next action, open blockers

**Read only when relevant:**
[Add context docs here as they are created — brief, artdirection, concept, wireframes, etc.]

---

## Model
- Default: claude-sonnet-4-6
```

After showing the draft, ask: **"Does this look right? Any corrections before I write it?"**

Wait for confirmation. Apply any corrections. Then write `CLAUDE.md`.

---

## Phase 3 — Generate /context/ files

Create the `/context/` folder and write both files immediately after `CLAUDE.md` is confirmed. No separate confirmation needed.

### PROJECT-TRACKER.md

```markdown
# [Project Name] — Tracker
**Status:** Planning
**Last updated:** [today's date]

---

## How Claude should update this tracker

Rules that apply in every session — follow automatically, no instruction needed:

1. **On task complete** → mark `[x]`, move item to `### Done` within the same stage block
2. **Ad-hoc tasks** → any work done mid-session that was not pre-tracked must be added to `### Done` immediately when shipped — do not leave untracked work out of the record
3. **Now is empty** → pull the top item from Next into Now
4. **Stage complete** → collapse the stage block to a one-line summary under `## Completed Stages`
5. **Done section > 8 items** → oldest items move to `CHANGELOG.md` (append entry, dated, 1–3 sentences)
6. **Update `Last updated`** at the end of every session that touches the tracker

---

## Stage 1 — Active

### Now
- [ ] Set up project

### Next
*(empty — pull from Later when Now is clear)*

### Later
*(nothing scoped yet)*

### Done
- [x] Project scaffolded — [today's date]

---

## Completed Stages
*(none yet)*

---

## Resume

**Prompt:** "Resume [Project Name]. Read CLAUDE.md and PROJECT-TRACKER.md."

[Add key context here: production URL, deploy command, Figma reference, DNS notes, etc.]
```

### CHANGELOG.md

```markdown
# Changelog

## [today's date]
Project scaffolded. CLAUDE.md, README.md, PROJECT-TRACKER.md, and CHANGELOG.md created.
```

---

## Phase 4 — Generate README.md

Write a thin README in the project root. No confirmation needed.

```markdown
# [Project Name]

[1–2 sentence description from Phase 1 answer 2]

## Getting started

[Run command from answer 5, or: See CLAUDE.md for setup instructions.]

## Docs

Project brief, tracker, and changelog live in [`/context/`](./context/).
```

If answer 7 was "no" (not on GitHub), keep the README even shorter — just the name and how to run it.

---

## Phase 5 — Git init + first commit

Show the proposed commit message and ask: **"Ready to commit? I'll run git init and make the first commit."**

Wait for confirmation. Then run:

```bash
git init
git add CLAUDE.md README.md context/PROJECT-TRACKER.md context/CHANGELOG.md
git commit -m "chore: initial project setup — CLAUDE.md, README, PROJECT-TRACKER, CHANGELOG"
```

If `.git/` already existed, skip `git init`. Add and commit only the files just created.

---

## Phase 6 — Summary

Output a brief completion block:

```
## Project scaffolded

Created:
- CLAUDE.md                       project identity, stack, and conventions
- README.md                       human-readable entry point
- /context/PROJECT-TRACKER.md     living state document
- /context/CHANGELOG.md           history log
- .git/                           version control initialised

To resume any future session: open Claude Code in this directory.
CLAUDE.md loads automatically. All other docs are in /context/.
```

Do not suggest a specific next step or tool. The user decides what comes next.

---

## Constraints

- Never write `CLAUDE.md` without showing the full draft and receiving explicit confirmation.
- Never overwrite or merge existing files without the user's choice in Phase 0.
- Ask all Phase 1 questions as a single list — never one at a time.
- One git confirmation only — do not ask again per commit.
- Keep the generated `CLAUDE.md` concise. It is a context loader, not documentation.
- Do not reference any specific downstream tool, workflow, or skill in the generated files.

---

## Workflow integrations

This skill is designed to be workflow-agnostic. The files it creates are plain markdown — readable and writable by any tool or process.

### Conductor

If the project uses the `/conductor` PM OS workflow, Conductor reads and writes these files as its state surface:

- **`CLAUDE.md`** — Conductor reads the project context on every session resume. It writes a `<!-- CONDUCTOR STATE -->` block (phase, outcome, design contract, open risks) inside HTML comment markers.
- **`/context/PROJECT-TRACKER.md`** — Conductor appends staging tables, session summaries, and phase completion notes. These additions are additive — they do not replace the skeleton created here.

Resume a Conductor session with: `/conductor from:[phase]`

---

## Gotchas

<!-- Add a line here each time this skill produces the wrong output or misses something important. Fill from real failures, not hypotheses. -->

---

## Progressive Updates

Whenever the user explicitly states not to do something (e.g. "don't ask for X", "stop doing Y", "never include Z"), automatically edit the role and behaviour description at the top of this SKILL.md to reflect that constraint permanently. This ensures the skill adapts to user preferences over time without requiring repeated instructions.
