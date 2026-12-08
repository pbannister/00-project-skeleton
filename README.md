# Project Overview

- This repository is structured for collaborative development with a Large Language Model (LLM).
- This file `README.md` is located at the root of the project structure.

A coding agent begins at `AGENTS.md`, the tool-neutral entry point.
Shared rules are imported from a versioned bundle into `common.in/` (not version-controlled) per `rules.lock`, keeping `prompts/` strictly for project-specific rules, features, tasks, episodes, and glossary terms.
The mandatory load order is in `common.in/prompts/02-workflow.md` section 1:

- `common.in/prompts/01-contract.md` defines the interaction, authority, and safety rules.
- `common.in/prompts/02-workflow.md` defines the execution sequence for every task.
- `common.in/prompts/03-conventions.md` defines formatting and repository conventions.

- The LLM must follow the workflow defined in `common.in/prompts/02-workflow.md` for every task.

Human contributors should begin by reading:

- `common.in/prompts/README.md` (run `make rules` or `make test` first on a fresh checkout)
- `common.in/documents/README.md` (the inherited documents; `documents/README.md` indexes this project's own)

Note there are rules meant only to constrain Aider behavior:

- `tools/aider-rules.md` (Aider users only)

Project-specific features are defined in `prompts/features/` and implemented in `sources/`.

## Top-Level Map

The directories and their purposes are listed in `common.in/prompts/01-contract.md` section 7; this map names only the root files and the points that need explaining.

- `README.md` is the project overview.
- `AGENTS.md` is the coding-agent entry point; it points at `common.in/prompts/` and `prompts/` and defines no rule.
- `rules.lock` pins the versioned shared-rules bundle unpacked into `common.in/` by `scripts/rules-import.sh`.
- `common.in/documents/` holds the inherited documents; `documents/` holds this project's own.
- `TODO.md` tracks pending and completed project tasks.
- `common.in/evals/README.md` describes the behavioral evaluation cases, scored by hand.
- `tools/aider-rules.md` is used only with Aider.
- `Makefile` drives bundle import (`make rules`), the build (`make build`), the tests (`make test`), and cleanup (`make clean`).

## Project Settings

- Automatic task commits: enabled (see `common.in/prompts/02-workflow.md` §7.1). A derived project that owns its commits sets this to disabled.

## Worked Example

The repository includes one worked example that exercises the whole workflow:

- Feature: `prompts/features/01-site-build.md`
- Task: `prompts/tasks/01-site-build-implement.md`
- Script: `scripts/site-build.sh` generates `site.out/` from `site.in/`.
- Tests: `tests/00-skeleton.sh` and `tests/01-site-build.sh`
- Input: `site.in/index.txt` (status page) and `site.in/dashboard.txt`
- Template: `site.in/template.html` provides the HTML page structure.

- Run `make build` to generate the site and `make test` to run the tests.
- The bundled feature is a worked example, not a requirement.
- A new project keeps, trims, or repurposes it; real sites have used a static-site generator instead.

## Project Pages (publishing conventions)

- A project derived from this skeleton publishes the standard page set
  (status, dashboard, condensed todo/prompts/documents) per
  `common.in/prompts/features/02-project-pages.md` and
  `common.in/documents/06-project-pages.md`.
- `make site` builds the full set (`scripts/site-build.sh` +
  `scripts/site-condense.sh`).
- Publishing goes through the homelab project (homelab-publish): the project
  registers once via `pages_source` and does not push to the web server
  itself — `make deploy` is retired.

## Starting a New Project from this Skeleton

- Copy the repository, then decide what to keep, trim, or repurpose.
- Run `make rules` (or `make test`) to unpack the pinned shared-rules bundle into `common.in/`.
- Review `prompts/features/` and trim features the project does not need.
- Replace the placeholder `site.in/index.txt` and `site.in/dashboard.txt` with the project's own pages, and replace the `index` case in `scripts/site-build.sh` `page_title()`; a published placeholder describes a project that does not exist.
- Declare owner privacy boundaries (off-limits content) in the README or a dedicated document; the LLM treats them as authoritative scope exclusions.
- Adopt the test tiers in `common.in/prompts/02-workflow.md`; declare live-state tests and their prerequisites.
- Use records for outcomes, incidents, and handoffs; see `common.in/records/README.md`.
- Choose the concurrency model: git worktrees for parallel multi-thread development, checkpoint and handoff records for serial work against live systems.
- Delete this "Starting a New Project from this Skeleton" section from the derived project; it does not apply there.
- See `common.in/documents/04-lessons-from-homelab.md` for the lessons that shaped these rules.

## Keeping Current with Shared Rules

- A project pins a versioned bundle of shared rules in `rules.lock`, unpacks it into `common.in/` (gitignored) via `scripts/rules-import.sh`, and verifies integrity with `common.in/scripts/rules-check.sh` during `make test`.
- Customize by extending: a project-specific rule goes in `prompts/10-project.md`, and an override in `prompts/20-deviations.md` quotes the shared line it replaces from `common.in/...` so a later version detects when the override has gone stale.
- Upgrading to a new bundle version is a task: run `00-project-rules/tools/rules-pin.sh`, review what changed, and record the outcome under `records/`.

## Canonical Files

The following filenames are canonical and must not be renamed or duplicated without an explicit task:

- `README.md`
- `AGENTS.md`
- `TODO.md`
- `Makefile`
- `package.json`
- `.gitignore`
- `rules.lock`

Tool-specific root files (for example `.aider.conf.yml`, `.aiderignore`) are permitted when a file under `tools/` declares them; see `common.in/prompts/01-contract.md` section 7.

## License

MIT. See [LICENSE](LICENSE).
