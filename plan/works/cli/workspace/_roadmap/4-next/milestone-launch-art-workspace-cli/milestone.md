# Milestone: Launch Art Workspace Cli

**ID:** `launch-art-workspace-cli`

**Status:** `DRAFT`

**Template:** `$DOMAINS/milestones/templates/milestone.tart`

**Has Context File:** `FALSE`

**Skill:** `write-milestone`

**Purpose:** Productise and publicly launch `@art-works/workspace-cli`: website, documentation, demos, and announcement.

**Description:** Milestone with 3 phases: establish the public documentation and site surface, build demos showing standalone and workspace usage, and publish the launch announcement in noodlestan-web. Can begin once Phase 2 of Milestone: Standalone Art Workspace Cli lands, with docs and site work starting earlier where not blocked by the final command surface.

## Mandatory Reading

::READ `$DOMAINS/milestones/structures/milestone.art` (Structure) — Defines the milestone structure and nested types.

---

## Path Variables

| Variable              | Resolved Path                                 | Purpose                                            |
| --------------------- | --------------------------------------------- | -------------------------------------------------- |
| `$WORKSPACE`          | Current working directory                     | Workspace root directory                           |
| `$DOMAINS`            | `$WORKSPACE/.agents/domains`                  | Domain resources directory                         |
| `$ART_WORKS`          | `$WORKSPACE/checkouts/art-works`              | Art Works implementation repository                |
| `$PACKAGE`            | `$ART_WORKS/cli/workspace`                    | Art Workspace Cli implementation package           |
| `$ART_WORKS_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/works` | Art Works planning package in the Artificials repo |
| `$NOODLESTAN_WEB`     | `$WORKSPACE/checkouts/noodlestan-web`         | Website and blog source                            |

## Summary

Create the product launch surface for `@art-works/workspace-cli`: a minimal static website, user documentation, runnable demos of standalone and workspace usage, and an announcement blog post in `$NOODLESTAN_WEB`, consolidating the discovery milestones `milestone-mvp-art-work-website` and `milestone-mvp-art-work-docs`.

## Scope

- `$PACKAGE` — user-facing docs, examples, demo fixtures/scripts.
- `$NOODLESTAN_WEB` — website page and launch blog post.
- `$ART_WORKS_PLANNING/cli/workspace` — launch plans.

### (Scope) Package: Art Workspace Cli

**Record:** `$PACKAGE/_records/package.art`

**Role:** — Changes required.

**Partial:**

- `owner` — Project: Art Works
- `path` — `cli/workspace`
- `canonicalName` — `@art-works/workspace-cli`

**Changes:**

— Produce user docs (install, config, commands, ad-hoc usage, workspace usage) and demos.
— Publish the website content and launch post in `$NOODLESTAN_WEB`.

**Operations:**

— Publish the new documentation/site and blog post; announce the CLI.

**Dependencies:**

- Stable standalone command surface from Milestone: Standalone Art Workspace Cli Phase 2 for final command docs and demos.

## Execution Context

Execution occurs from `$WORKSPACE/`; docs and demos live in `$PACKAGE` and `$ART_WORKS_PLANNING`; website and blog content live in `$NOODLESTAN_WEB`.

## Upstream Work

- Milestone: Standalone Art Workspace Cli – `$ART_WORKS_PLANNING/cli/workspace/_roadmap/3-now/milestone-standalone-art-workspace-cli/milestone.md`
- Discovery: Mvp Art Work Website – `$ART_WORKS_PLANNING/cli/workspace/_roadmap/8-discovery/milestone-mvp-art-work-website/milestone.md`
- Discovery: Mvp Art Work Docs – `$ART_WORKS_PLANNING/cli/workspace/_roadmap/8-discovery/milestone-mvp-art-work-docs/milestone.md`

## Required Skills

- `write-milestone` – `$WORKSPACE/.agents/skills/write-milestone/SKILL.md`
- `write-plan` – `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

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
- Conventions: Writing Commit Message – `$WORKSPACE/knowledge/conventions/writing-commit-message.art`

---

## Phases

| Index | Name                      | Status  |
| ----- | ------------------------- | ------- |
| 1     | Documentation and website | `DRAFT` |
| 2     | Demos                     | `DRAFT` |
| 3     | Announcement              | `DRAFT` |

### Phase: 1 — Documentation and website

**Goal:** Give the CLI a public face with install, config, and command docs.

**Description:** Decide the minimal documentation set, generate or write user docs, and stand up the minimal static website page (what it does, how to install and configure, where docs live). Consolidates `milestone-mvp-art-work-docs` and `milestone-mvp-art-work-website`.

**Status:** `DRAFT`

**Dependencies:**

- None — draft the docs/site structure now; final command reference waits on the stable command surface.

### Phase: 2 — Demos

**Goal:** Show real ad-hoc and workspace usage that readers can reproduce.

**Description:** Build small runnable demos: ad-hoc discovery from local `.git` folders, and full workspace mode (clone, sanity, pull/push/sync, branch).

**Status:** `DRAFT`

**Dependencies:**

- None.

### Phase: 3 — Announcement

**Goal:** Announce the launched CLI.

**Description:** Write and publish a launch blog post in `$NOODLESTAN_WEB`, linking the website, docs, and demos.

**Status:** `DRAFT`

**Dependencies:**

- None.

---

## Items:

| Phase | Resource / Record                                                                                          | Status   |
| ----- | ---------------------------------------------------------------------------------------------------------- | -------- |
| 1     | Plan: Write User Documentation and Generate API Reference (create) — absorbs `milestone-mvp-art-work-docs` | (create) |
| 1     | Plan: Build Minimal Website (create) — absorbs `milestone-mvp-art-work-website`                            | (create) |
| 2     | Plan: Build Ad-Hoc and Workspace Demos (create)                                                            | (create) |
| 3     | Plan: Announce Art Workspace Cli in noodlestan-web (create)                                                | (create) |

---

## Work

### Next

Refine Phase 1 plans (docs and website) so work can start before the standalone CLI command surface is final; sequence final command docs and demos after Phase 2 of Milestone: Standalone Art Workspace Cli.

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

- CLI implementation — Milestone: Standalone Art Workspace Cli.

### Evidence

- Discovery milestones `milestone-mvp-art-work-website` and `milestone-mvp-art-work-docs` exist in `_roadmap/8-discovery/` (`DRAFT`).
- `$NOODLESTAN_WEB` hosts the Noodlestan website and blog.

### Findings

- Website and docs discovery can be advanced independently of CLI implementation; final command reference and demos depend on the standalone command surface.

### Decisions

- Consolidate the two discovery milestones into this launch milestone rather than keeping them separate.

### Knowledge to Update

- `$PACKAGE/README.md` — link the website and docs once published.

### Follow Ups

- Announce subsequent major CLI releases through `$NOODLESTAN_WEB`.

### Feedback

- None.
