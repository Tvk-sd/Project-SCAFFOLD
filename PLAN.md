# PLAN

## Roadmap-lite
<!-- 3–5 lines MAX: current bet + sequence — the why before the what.
     This is the first thing every future session reads. -->
The scaffold layer is the product; the writing is how it earns attention. Skills first, then the threads that argue for them.

1. ~~Skills~~ — landed 2026-08-27. All three run on ADR 0001; `main` is public.
2. **Thread 1** — PHILOSOPHY.md Pass 2 (voice). Anchors everything after it.
3. **Threads 2–4** — positioning, hot take, strategic narrative. Derive from Thread 1.

Governing decision: `~/.claude/docs/adr/0001-kanonische-repo-struktur.md` — one structure, all repos.

## Open — with me
<!-- Human decisions/actions. Persistent; DELETE each line the moment it's decided/done. -->
- PHILOSOPHY.md Pass 2 — bring voice: texture in the anchor story, heat in the opposition, self-implication throughout, find the one line too strong to keep. Pass-2 voice work is the human's, not the AI's.
- Retire `context/PROJECT-TRACKER.md` once its Signal has been carried over. The Signal is yours to move.
- Publish `PHILOSOPHY.md` and `reports/substack-draft-the-re-entry-tax.md` when they are ready. The remote is **public**, so both are gitignored and held back; their history is on the local-only branch `local-drafts-2026-08-27`. **While ignored they are not version-controlled** — to publish, delete the last two lines of `.gitignore` and commit.
- Decide: `context/PROJECT-TRACKER.md` is now on the public remote. It names the four content threads and quotes your Signal. Leave it, or take it down?
- Decide: one commit title on the public remote still reads *"docs: add CLAUDE.md, PHILOSOPHY.md, context tracker, and Substack draft"*. Title only, no content. Removing it needs another history rewrite + force-push.
- Decide: rename skills `project-*` → `scaffolding-*`? (More accurate — they describe the scaffold layer, not projects.) Breaks the `/project-*` commands, so it is a real cost.

## Open — with AI
<!-- Work queue POINTER. If the project has an issue tracker, point at it;
     otherwise list the next 1–3 tasks here. -->
Next: Draft Thread 2 — scaffolding as PM "leading with structure" (positioning piece). Blocked on PHILOSOPHY.md Pass 2.

Then: Threads 3 and 4. Then: teach `project-resume` to suggest which skill or pattern fits the next session.
