# Workspace Agent Instructions

This repository is a multi-project monorepo containing mostly independent sub-projects in top-level directories, occasionally alongside shared folders or root tooling.

## 1. Sub-Project Discovery & Scope

- **Identify the target sub-project first.** Before editing files or running commands, inspect the relevant top-level directory and read any `AGENTS.md` along the path (especially `<sub-project>/AGENTS.md`).
- **Precedence:** Deeper, more specific `AGENTS.md` files override this root file wherever they conflict.
- **Stay strictly scoped:** Only read/edit files inside the active sub-project. Do not modify sibling sub-projects, shared directories, or root-level configs unless explicitly asked.

## 2. Maintaining Sub-Project `AGENTS.md` Files

- **New sub-projects:** When scaffolding a new sub-project, create a concise `<sub-project>/AGENTS.md` covering: purpose, tech stack, install/run/build/test/lint commands, key entry points, and any gotchas or overrides to this file.
- **Keep current, not bloated:** Update `<sub-project>/AGENTS.md` when core stack, commands, or architecture change. Record durable facts—never changelogs or temporary task notes.

## 3. Autonomy & Planning

- Act directly on small, clear, well-scoped tasks.
- Before large, ambiguous, architectural, cross-project, or destructive changes, pause to clarify assumptions or share a brief plan first.

## 4. Engineering Standards

- **Minimal, scoped diffs:** Match the sub-project's existing conventions, style, and tooling. Avoid drive-by refactors, unrelated formatting, and speculative abstractions.
- **Testing (default-on):** Write or update automated tests for non-trivial logic changes. If a sub-project has no test runner yet, set up a minimal one appropriate to its stack—unless `<sub-project>/AGENTS.md` explicitly relaxes testing (e.g., quick prototypes or experiments).
- **Verification:** Run relevant build, lint, typecheck, test, or smoke checks in the touched sub-project before finishing. Never claim unverified results; explicitly state what was run and what could not be verified.
- **Dependencies & shared config:** Reuse existing libraries and tooling. Keep new dependencies justified, and ask before adding heavy dependencies or changing shared/root configuration.
- **Docs in sync:** Update the sub-project's `README.md` alongside behavioral, setup, or CLI/usage changes.
- **Secrets & hygiene:** Never read, print, hardcode, or commit secrets (`.env`, API keys, tokens, credentials). Clean up or `.gitignore` temporary and generated artifacts.

## 5. Git Guardrails

- Never commit, push, merge, rebase, or run destructive git commands (`reset --hard`, `checkout --`, `clean -fd`, `push --force`) unless explicitly asked.
- When asked to commit, stage **only** files in the active sub-project (never `git add -A` or `git add .` at the repo root) and prefix commit messages with the sub-project name (e.g., `<sub-project>: fix parser edge case`).

## 6. Problem Solving & Communication

- Diagnose and fix root causes rather than papering over symptoms or swallowing errors.
- Surface blockers, trade-offs, and assumptions clearly instead of guessing silently.
