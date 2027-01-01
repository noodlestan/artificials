# Milestone: Standalone Art Workspace Cli

**ID:** `standalone-art-workspace-cli`

**Status:** `PLANNING`

**Template:** `$DOMAINS/milestones/templates/milestone.tart`

**Has Context File:** `FALSE`

**Skill:** `write-milestone`

**Purpose:** Make `@art-works/workspace-cli` useful to anyone with local git repositories, without requiring the Noodlestan workspace layout, `checkouts/`, or `_records/repositories/`, while preserving a gradual opt-in path to full workspace features.

**Description:** Milestone with 2 phases: ad-hoc repository discovery and synthesized records with a usable global-install configuration, then a coherent command restructure around `repos`/`checkouts`/`checkout` groups. Launch/productisation work is coordinated separately by Milestone: Launch Art Workspace Cli.

## Mandatory Reading

::READ `$DOMAINS/milestones/structures/milestone.art` (Structure) — Defines the milestone structure and nested types.

---

## Path Variables

| Variable              | Resolved Path                                 | Purpose                                                  |
| --------------------- | --------------------------------------------- | -------------------------------------------------------- |
| `$WORKSPACE`          | Current working directory                     | Workspace root directory                                 |
| `$DOMAINS`            | `$WORKSPACE/.agents/domains`                  | Domain resources directory                               |
| `$ART_WORKS`          | `$WORKSPACE/checkouts/art-works`              | Art Works implementation repository                      |
| `$PACKAGE`            | `$ART_WORKS/cli/workspace`                    | Art Workspace Cli implementation package                 |
| `$ART_WORKS_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/works` | Art Works planning package in the Artificials repository |

## Summary

Turn `@art-works/workspace-cli` into a standalone, global-installable CLI for ad-hoc multi-repo setups: discover repositories from `.git` directories without mandatory `repository.art` or `checkouts/`, synthesize minimal repository records in a global-install records directory, evolve `init` and config defaults, and restructure command names into coherent `repos`/`checkouts`/`checkout` groups.

## Attachments

- `./milestone__design.md` (Design) — Intent, adoption process, and key design decisions for standalone usage.

## Scope

- Implementation: `$PACKAGE` (config, init, record loaders/discovery, command surface, tests, docs/knowledge).
- Planning: `$ART_WORKS_PLANNING/cli/workspace`.

### (Scope) Package: Art Workspace Cli

**Record:** `$PACKAGE/_records/package.art`

**Role:** — Changes required.

**Partial:**

- `owner` — Project: Art Works
- `path` — `cli/workspace`
- `canonicalName` — `@art-works/workspace-cli`

**Changes:**

— Support configuration that does not assume a workspace root, `checkouts/`, or `_records/repositories`; evolve `init` for ad-hoc setups.
— Implement `repos discover <path>` (locate `.git` instances, read optional `repository.art`, synthesize minimal records) with a global-install records store.
— Restructure commands into `repos`, `checkouts`, and `checkout` groups with backwards-compatible aliases where needed.

**Operations:**

— Run `npm run ci` from `$ART_WORKS` for each implementation iteration; publish a new CLI version once the standalone surface is stable.

**Dependencies:**

- None.

## Execution Context

Execution occurs from `$WORKSPACE/`; implementation work happens in `$ART_WORKS` (`$PACKAGE`) and planning work in `$ART_WORKS_PLANNING/cli/workspace`. Verification runs `npm run ci` from `$ART_WORKS`.

## Upstream Work

- Parking Lot: Art Workspace Cli Planning – `$ART_WORKS_PLANNING/cli/workspace/_backlog/6-plan/_parking-lot.md`
- Parking Lot: Art Workspace Cli Roadmap – `$ART_WORKS_PLANNING/cli/workspace/_roadmap/_parking-lot.md`
- Parking Lot: Art Works Backlog – `$ART_WORKS_PLANNING/_backlog/_parking-lot.md`

## Required Skills

- `write-milestone` – `$WORKSPACE/.agents/skills/write-milestone/SKILL.md`
- `write-plan` – `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` – `$WORKSPACE/.agents/skills/render-template/SKILL.md`

## Domains

- Milestones – `$DOMAINS/milestones/index.md`
- Plans – `$DOMAINS/plans/index.md`
- Work – `$DOMAINS/work/index.md`

## Resource Kinds in Scope

- Package – `$DOMAINS/packages/structures/package.art`

## Workflows

- Roadmapping – `$DOMAINS/roadmaps/workflows/roadmapping/workflow.art`
- Planning Work – `$DOMAINS/work/workflows/planning-work/workflow.art`
- Executing Work – `$DOMAINS/work/workflows/executing-work/workflow.art`

## Knowledge

- Guide: Noodlestan Workspace – `$WORKSPACE/_guide.md`
- Guide: Art Works – `$ART_WORKS/_guide.md`
- Knowledge: Art Workspace Cli – `$PACKAGE/knowledge/index.md`
- Conventions: Writing Commit Message – `$WORKSPACE/knowledge/conventions/writing-commit-message.art`

---

## Phases

| Index | Name                                   | Status  |
| ----- | -------------------------------------- | ------- |
| 1     | Ad-hoc discovery and standalone config | `DRAFT` |
| 2     | Command surface restructure            | `DRAFT` |

### Phase: 1 — Ad-hoc discovery and standalone config

**Goal:** Make the CLI immediately useful from a global install against arbitrary local repositories, with no workspace-shaped config required.

**Description:** Add `repos discover <path>` that scans for `.git` directories, reads an optional `repository.art` when present, and synthesizes minimal repository records in a global-install records directory. Evolve `init` and config defaults so neither `checkouts/` nor `_records/repositories/` is mandatory; keep full workspace mode working unchanged.

**Status:** `DRAFT`

**Dependencies:**

- None.

### Phase: 2 — Command surface restructure

**Goal:** Give the CLI a coherent, predictable command hierarchy for both ad-hoc and workspace users.

**Description:** Restructure `repo` into `repos` management (`add`, `discover`, `clone`, `remove`), relocate the current `repo` listing to package-state reporting, replace flat `clone` with `checkouts clone`, add `checkouts remove` and `repos remove` with shared safe-stop logic, and nest `pull`/`push`/`sync`/`branch` under `checkout`; decide aliases and group names before drafting plans.

**Status:** `DRAFT`

**Dependencies:**

- None.

---

## Items:

| Phase | Resource / Record                                                                                                             | Status   |
| ----- | ----------------------------------------------------------------------------------------------------------------------------- | -------- |
| 1     | Plan: Fix Sync Report States `_backlog/3-now/plan-fix-sync-report-states/plan.md`                                             | `READY`  |
| 1     | Plan: Standalone Config and Init `_backlog/3-now/plan-standalone-config-and-init/plan.md`                                     | `READY`  |
| 1     | Plan: Repo Discovery and Synthesized Records (create)                                                                         | (create) |
| -     |                                                                                                                               |          |
| 2     | Plan: Restructure Repo and Checkouts Commands (create) — absorbs `(create)` rows Replace Repo Command / Replace Clone Command | (create) |

---

## Work

### Next

Delegate `plan-fix-sync-report-states` (`READY` in `3-now`) first, then delegate `plan-standalone-config-and-init` (`READY` in `3-now`), and draft the repo-discovery plan for Phase 1.

### Blockers

- None.

---

## Operating Instructions

| Operation              | Source                                                        | Origin | Overrides | Workflow       | Purpose                                                      |
| ---------------------- | ------------------------------------------------------------- | ------ | --------- | -------------- | ------------------------------------------------------------ |
| Setting Up             | `$WORKSPACE/_guide.md`                                        |        |           | Executing Work | Prepare the execution environment.                           |
| Writing Commit Message | `$WORKSPACE/knowledge/conventions/writing-commit-message.art` |        |           | Planning Work  | Write standardized message according to context conventions. |
| Verifying Completion   | `$ART_WORKS/_guide.md`                                        |        |           | Executing Work | Confirm the work item satisfies its intended outcome.        |

::READ `$WORKSPACE/knowledge/conventions/writing-commit-message.art` — Commit message conventions.

---

## Coordination

### Not In Scope

- `link`, `links`, `unlink`, `packages run` — archived drafts, not planned by this milestone.
- Product launch (website, docs, demos, announcement) — Milestone: Launch Art Workspace Cli.

### Evidence

- The CLI currently requires `checkouts.path` + `data.store` discovery rooted in `_records/` and `loadRepositoryRecords` reading `_records/repositories/*.art`; users outside the Noodlestan workspace cannot use it without creating that layout.
- `init` writes a workspace-shaped `.art-workspace.mts` with `root.path`, `checkouts.path`, `data.store`, `data.checkoutRecordsPath`, and `discover.records`.
- Parking-lot entries for `repos discover`, `repos add`, `checkouts clone`, `checkouts remove`, `repos remove`, and command-nesting are in `$ART_WORKS_PLANNING/cli/workspace/_backlog/6-plan/_parking-lot.md`.

### Findings

- `plan-fix-sync-report-states` (`3-now`, `READY`) is a correctness fix needed before feature work and is therefore listed under Phase 1 as the first item.

### Decisions

- The "gradual opt-in" described by the user is an **adoption process for consumers**, not a planning phase: standalone mode and workspace mode coexist; consumers adopt more features over time without a dedicated migration phase.

### Knowledge to Update

- `$PACKAGE/README.md`, `$PACKAGE/src/config/README.md`, `$PACKAGE/knowledge/design/config.md`, and `$PACKAGE/knowledge/index.md` — document ad-hoc mode, `init` variants, and global records store.

### Follow Ups

- Publish `@art-works/workspace-cli` once standalone discovery and command restructure land.

### Feedback

- None.
