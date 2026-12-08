# Agent Entry Point

This file is the entry point for a coding agent working in this repository.
It is orientation only: it points at the authoritative files and defines no
rule of its own. Where this file and an authoritative file differ, the
authoritative file governs (`rules.out/prompts/01-contract.md` section 2).

## Read First

- `rules.out/prompts/01-contract.md` — authority, precedence, interaction, output, safety.
- `rules.out/prompts/02-workflow.md` — the execution sequence; its section 1 lists the
  mandatory baseline, in order, and the task-relevant files to load after it.
- `rules.out/prompts/03-conventions.md` — formatting, naming, and repository structure.

## Then

- Project-local rules: `prompts/10-project.md` (and any `prompts/2*-*.md` deviation file when present).
- The task: `rules.out/prompts/how-to-write-tasks.md` defines the format a task must
  have.
- The feature requirements the task references: `prompts/features/` and
  `rules.out/prompts/features/`.
- The state: `TODO.md` (status, not authorization).
- The record forms: `rules.out/records/README.md`.

## Commands

- `make rules` — import the pinned shared-rules bundle into `rules.out/`.
- `make test` — import `rules.out/` if needed and run the repository check suite;
  it writes a log under `logs/`.
- `make status` — the next open TODO item, the last test result, and the
  working-tree state, in one screen.
- `make site`, `make release`, `make install` — see the `Makefile`.

## Shared vs Project-Specific Rules

- `rules.lock` records the `00-project-rules` bundle version and SHA-256 digests
  this project pins.
- `scripts/rules-import.sh` unpacks that bundle into `rules.out/` (gitignored
  except `rules.out/.gitkeep`). Never edit files under `rules.out/`: a shared
  rule change belongs in `00-project-rules`, followed by a bundle release and a
  recorded `rules.lock` update.
- `prompts/` holds only project-specific rules, glossary terms, features, tasks,
  and episodes. A recorded deviation (`prompts/2*-*.md`) quotes the shared line
  it replaces from `rules.out/...`, so a later bundle version detects when the
  override has gone stale.
- `make test` runs `rules.out/scripts/rules-check.sh`, which fails on a missing,
  edited, or tracked file in `rules.out/`, a local file that restates shared
  text, or a stale deviation anchor.

## Tool-Specific Files

- A tool-specific file (`.aider.conf.yml`, `CLAUDE.md`,
  `.github/copilot-instructions.md`, or similar) points here or holds
  mechanical configuration; it must not restate a rule.
- `rules.out/prompts/` and `prompts/` are the only places rules are defined.
