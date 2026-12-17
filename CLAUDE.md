# CLAUDE.md

Guidance for Claude Code in this repository.

## Context
- Repo currently holds Kotlin Multiplatform docs (Writerside: `topics/`, `snippets/`, `images/`, `mpd.tree`, `writerside.cfg`).
- A new app will be built here; its stack and layout will be recorded below once planned.

## Workflow (plugins in `.claude/settings.json`)
1. **Idea → design**: `superpowers:brainstorming` before writing any code.
2. **Design → plan**: `superpowers:writing-plans`; save plans under `docs/plans/YYYY-MM-DD-<topic>.md`.
3. **Implement**: `superpowers:test-driven-development` (red → green → refactor); use `feature-dev` for larger features.
4. **Bugs**: `superpowers:systematic-debugging` — find root cause before fixing.
5. **Libraries**: look up current APIs with Context7 instead of relying on memory.
6. **UI**: `frontend-design` — distinctive, intentional design; avoid generic AI look (default fonts, purple gradients, card soup).
7. **Verify UI**: Playwright — drive real flows in the browser and screenshot before calling UI work done.
8. **Finish**: `code-simplifier` pass, then `/security-review` (security-guidance hook also flags unsafe patterns).

## Rules
- Never commit secrets; use env vars / `.env` (gitignored).
- Small, focused commits; tests must pass before commit.
- Prefer simple, readable architecture; no speculative abstractions.

## App (to be filled after planning)
- Stack: TBD
- Build / run / test commands: TBD
