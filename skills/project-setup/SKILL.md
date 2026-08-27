---
version: 3.1.0
name: project-setup
description: Scaffolds a new Claude Code project: CLAUDE.md, README.md, root PLAN.md (state hub — Roadmap-lite / open items / active task), .gitignore, git init. Folder structure follows ADR 0001. Triggers: "set up a new project", "initialize a project", "new project setup", "project setup", "/project-setup", "start a new project", "scaffold this project", "create a new project".
---

## Purpose

This skill scaffolds a Claude Code project so that every future session starts with full context — no re-explaining the stack, no re-deriving conventions, no "what is this project again?" overhead.

It is workflow-agnostic. It does not prescribe how you build, plan, or ship. It creates a context surface that any workflow — manual, conductor-based, or otherwise — can read and write to.

**What it produces:**

1. `CLAUDE.md` — project identity: what it is, how to run it, stack, structure, conventions (project root)
2. `README.md` — human-readable entry point for GitHub and collaborators (project root)
3. `PLAN.md` — orientation in 30 seconds, at the project root. Three sections: Roadmap-lite, Open — with me, Open — with AI
4. `.gitignore` — written **before** the first `git add` (ADR 0001 §9)
5. `git init` + first commit — version control from session one

**Folder structure is not this skill's to define.** It is fixed by
`~/.claude/docs/adr/0001-kanonische-repo-struktur.md`. Read it; do not reinterpret it.
The canonical folders are `docs/adr/`, `docs/agents/`, `research/`, `reports/`,
`sessions/`, `sandbox/`, `archive/`, plus `.scratch/` (reserved, owned by another
skill collection).

**No folder is created empty.** Per ADR 0001 §2, a folder is created when it gets
content — never in advance. This skill names the structure in `CLAUDE.md` so the
next session knows where things go; `repo-organiser` enforces it later.

**What it does not do:**

- It does not create `/context/` — ADR 0001 §2b retires that folder
- It does not `mkdir` the canonical folders in advance
- It does not prescribe a build workflow
- It does not create spec or vision documents (those come from separate tools or manual work)
- It does not configure CI, deployment, or any external service

---

## Phase 0 — Safety check

Before asking anything, inspect the current working directory:

- If `CLAUDE.md` exists: say — "CLAUDE.md already exists here. Do you want to **overwrite**, **merge** (I'll read it and add any missing sections), or **cancel**?" Wait for the answer before proceeding.
- If `PLAN.md` exists at the root: note it. Write fresh only if overwrite is chosen.
- If a legacy `/context/` folder exists: note it, do not touch it. Offer once — "This project predates ADR 0001. Want me to migrate `/context/`? (open items → root `PLAN.md`, found material → `research/`, session notes → `sessions/`, the tracker → `archive/`.)" Migrate only on yes. `repo-organiser` does the same job on a branch with an undo — prefer it for anything larger than one file.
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
[Leave blank for now — fill in as files are created]

## Structure
Fixed by `~/.claude/docs/adr/0001-kanonische-repo-struktur.md`. Not improvised.

| Folder | The one question that puts a file there |
|---|---|
| `research/` | Did I find this rather than make it? |
| `reports/` | Did I make this and want to keep it? |
| `sessions/` | Is this a record of what happened in a session? |
| `sandbox/` | Was this an attempt? |
| `docs/` | Does this explain how to use the project? |
| `docs/adr/` | Is this a decision? |
| `archive/YYYY-MM-DD/` | Is this dead? (never delete — move) |

A folder is created when it gets content. No empty folders.
If a file needs more than one of those questions, the structure is wrong — change the ADR, don't improvise a folder.

### Issue tracker
See `docs/agents/issue-tracker.md`.

---

## Constraints
[Locked-in technical decisions and prohibitions from answer 6.
Write each as a hard rule, e.g. "No X outside Y", "Do not Z".
Or: None locked in yet — add constraints here as decisions are made.]

---

## Pre-build checklist
Run before touching any component:

1. **State check** — Read `PLAN.md` (root) to confirm roadmap position, open items, and the active task.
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
**Read at session start, update before closing:**
- `PLAN.md` (root) — Roadmap-lite · Open — with me · Open — with AI. Three sections, nothing else.

**End of task (mandatory):** record the outcome where it closes — the issue file if this project has an issue tracker, `docs/adr/` for decisions, otherwise the commit message (git history is the changelog). Anything now waiting on the human → one line under `Open — with me`. At a milestone, run `/project-handoff`: it writes the session record to `sessions/` and replaces `HANDOFF.md`.

**Read only when relevant:**
[Add docs here as they are created — brief, art direction, concept, wireframes.
Found material lives in `research/`, produced results in `reports/`, decisions in `docs/adr/`.]

---

## Model
- Default: claude-sonnet-4-6
```

After showing the draft, ask: **"Does this look right? Any corrections before I write it?"**

Wait for confirmation. Apply any corrections. Then write `CLAUDE.md`.

---

## Phase 3 — Generate PLAN.md

Write root `PLAN.md` immediately after `CLAUDE.md` is confirmed. No separate confirmation needed.

No other folder is created here. Per ADR 0001 §2 a folder appears when it gets content — `research/`, `reports/`, `sessions/`, `sandbox/` and `docs/adr/` are named in `CLAUDE.md`, not scaffolded empty.

**Design rule behind this file:** every state doc needs one reader, one question, one *deletion moment* — an owner-event where entries get removed, not appended. A doc that only grows becomes a changelog nobody reads. Outcomes therefore never accumulate in PLAN.md; they close in issue files, ADRs, or commit messages. (Origin: Diptychon transferable-learnings §24.)

### PLAN.md (project root)

```markdown
# PLAN

## Roadmap-lite
<!-- 3–5 lines MAX: current bet + sequence — the why before the what.
     This is the first thing every future session reads. -->
[Stage sequence, or: TBD — set in the first planning session]

## Open — with me
<!-- Human decisions/actions. Persistent; DELETE each line the moment it's decided/done.
     Anything a session leaves waiting on the human lands here — even work done in a worktree. -->
*(nothing open)*

## Open — with AI
<!-- Work queue POINTER. If the project has an issue tracker, point at it;
     otherwise list the next 1–3 tasks here. -->
Next: [top task, or TBD]
```

**Three sections. Nothing else.** No fourth section, no active-task block, no `[x]` anywhere. Finished work *disappears* from this file — it is not ticked off. Git history is the record of what happened.

Working state for the task in progress belongs in the ticket being worked on. Current technical state belongs in `HANDOFF.md` (written by `/project-handoff`). If either one leaks into `PLAN.md`, the file starts accumulating and stops being readable in 30 seconds — which is its only job.

---

## Phase 4 — Generate README.md

Write a thin README in the project root. No confirmation needed.

```markdown
# [Project Name]

[1–2 sentence description from Phase 1 answer 2]

## Getting started

[Run command from answer 5, or: See CLAUDE.md for setup instructions.]

## Docs

Project state lives in [`PLAN.md`](./PLAN.md). Folder structure follows ADR 0001.
```

If answer 7 was "no" (not on GitHub), keep the README even shorter — just the name and how to run it.

---

## Phase 5 — Git init + first commit

Show the proposed commit message and ask: **"Ready to commit? I'll run git init and make the first commit."**

Wait for confirmation. Then run, **in this order** (ADR 0001 §9 — never `git add` before `.gitignore` exists):

```bash
git init
# .gitignore FIRST. Generated artefacts only:
printf 'node_modules/\n__pycache__/\n.DS_Store\ndist/\nbuild/\n' > .gitignore
git add .gitignore CLAUDE.md README.md PLAN.md
git commit -m "chore: initial project setup — CLAUDE.md, README, PLAN.md"
```

`sandbox/` is **tracked, not ignored** (ADR 0001 §6). Untracked files have no history, do not show in a diff, and are not covered by an undo. Only generated artefacts without information value go in `.gitignore`.

If `.git/` already existed, skip `git init`. Add and commit only the files just created.

---

## Phase 6 — Summary

Output a brief completion block:

```
## Project scaffolded

Created:
- CLAUDE.md          project identity, stack, and conventions
- README.md          human-readable entry point
- PLAN.md            orientation in 30s: Roadmap-lite · Open — with me · Open — with AI
- .gitignore         generated artefacts only (sandbox/ stays tracked)
- .git/              version control initialised

Folder structure follows ADR 0001. Folders appear when they get content —
research/ reports/ sessions/ sandbox/ docs/adr/. Run /repo-organiser to enforce it.

To resume any future session: open Claude Code in this directory.
CLAUDE.md loads automatically.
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
- Never define folder structure here. ADR 0001 is the only source. If a file has no home in it, say so — do not invent a folder.
- Never create `/context/`. ADR 0001 §2b retired it: "Is this context?" is true of almost every file, so the folder collects everything and creates the problem the ADR solves.
- Never create an empty folder.
- Never `git add` before `.gitignore` exists.
- Never give `PLAN.md` a fourth section, an active-task block, or a checkbox. Three sections, nothing else — `project-resume` treats anything more as a legacy format and offers to migrate it.

---

## Workflow integrations

This skill is designed to be workflow-agnostic. The files it creates are plain markdown — readable and writable by any tool or process.

### Conductor (deprecated 2026-07-12)

Conductor was retired to `_deprecated/` — it targeted the retired PROJECT-TRACKER convention. If an old project contains a `<!-- CONDUCTOR STATE -->` block in CLAUDE.md or a `context/PROJECT-TRACKER.md`, treat both as legacy: fold open items into root `PLAN.md`, archive the tracker.

`project-handoff` was retired alongside it, then **rewritten to v3.0.0 on 2026-08-27** and is live again: it writes the session record to `sessions/` and replaces root `HANDOFF.md`. It is the counterpart to this skill — `project-setup` opens a project, `project-handoff` closes a session or milestone in it.

---

## Gotchas

<!-- Add a line here each time this skill produces the wrong output or misses something important. Fill from real failures, not hypotheses. -->

- 2026-08-27: v3.0.0 still scaffolded `/context/`, which ADR 0001 §2b had already retired. The ADR listed this as open point #1 — "riskantester offener Punkt" — because two structures were in circulation at once: this skill's and `repo-organiser`'s. v3.1.0 removes `/context/` and points at the ADR instead of restating a structure. If a future version needs a new folder, change the ADR first, then this file.
- The v2.x PROJECT-TRACKER scaffold rotted into an append-only changelog on Diptychon (2026-07-12): open decisions became unfindable and had to be reconstructed by an agent. Root cause: the doc had no deletion moment and served two jobs (changelog + open items). Fix: v3.0.0 scaffolds root `PLAN.md` with a deletion moment per section; outcomes close in issues/ADRs/commits. See Diptychon `context/transferable-learnings.md` §24 + §26.

---

## Progressive Updates

Whenever the user explicitly states not to do something (e.g. "don't ask for X", "stop doing Y", "never include Z"), automatically edit the role and behaviour description at the top of this SKILL.md to reflect that constraint permanently. This ensures the skill adapts to user preferences over time without requiring repeated instructions.
