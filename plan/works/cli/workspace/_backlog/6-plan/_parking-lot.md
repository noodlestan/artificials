# Parking Lot: Art Workspace Cli Planning

This file is a temp tracker and parking lot. Column convention: **ACTIONABLE** / **PENDING** / **BLOCKER** / **FOLLOW-UPS** (not in scope). No done items here — completed work is recorded in `_backlog/`.

## Parking Lot

### ACTIONABLE

- **Fix stale Checkout Report on failed push/pull/sync** — captured as `plan-fix-sync-report-states` in `_backlog/4-next/`; plan and fix before feature work.
- **Standalone config and `init`** — evolve config so no workspace root, `checkouts/`, or `_records/repositories/` is required; `init` bootstraps ad-hoc setup. Phase 1 of `milestone-standalone-art-workspace-cli`.
- **`repos discover <path>` and synthesized repository records** — locate `.git` folders, read optional `repository.art`, store minimal synthesized records in a global-install records directory. Phase 1 of `milestone-standalone-art-workspace-cli`.
- **Restructure `repo` into repos management** — `repos add <path>`, `repos discover <path>`, `repos clone <remote>`, `repos remove <name>`. Phase 2 of `milestone-standalone-art-workspace-cli`; relocate current `repo` listing to `packages list` / `packages status`.
- **Replace flat `clone` with `checkouts clone`** — `checkout clone [--all] [-c, --checkouts <PATTERN...>]`; noop unless `--all` or `--checkouts` given; add `--location`. Phase 2 of `milestone-standalone-art-workspace-cli`.
- **`checkouts remove` / `repos remove`** — `-c`/`-r` pattern selection, `--wipe`, `--force`, shared safe-stop helper for uncommitted/behind. Phase 2 of `milestone-standalone-art-workspace-cli`.

### PENDING

- **Nest `pull`/`push`/`sync`/`branch` under `checkout`** — they operate on checkouts; Phase 2 of `milestone-standalone-art-workspace-cli`.
- **Launch product surface** — website, user docs, demos, and announcement in `noodlestan-web`; `milestone-launch-art-workspace-cli` in `_roadmap/4-next/`.

### BLOCKER

- None current.

### FOLLOW-UPS (not in scope)

- **`link` / `links` / `unlink` / `packages run`** — drafts archived on 2027-01-01; not part of current milestones.
