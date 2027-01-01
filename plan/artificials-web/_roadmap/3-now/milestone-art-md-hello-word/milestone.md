# Milestone: Art MD Hello World

**ID:** `art-md-hello-world`

**Status:** `WORKING`

**Template:** `$DOMAINS/milestones/templates/milestone.tart`

**Skill:** `write-milestone`

**Purpose:** Coordinate the Art MD Website from hello world through POC demos to record integration.

**Description:** Phases group the plans that carry the Art MD Website from its scaffold to published API documentation, coordinated across the workspace checkouts that contribute to it; statuses are kept current as each plan lands.

## Mandatory Reading

::READ `$DOMAINS/milestones/structures/milestone.art` (Structure) — Defines the milestone structure and nested types.

---

## Path Variables

| Variable                    | Resolved Path                          | Purpose                                                  |
| --------------------------- | -------------------------------------- | -------------------------------------------------------- |
| `$WORKSPACE`                | Current working directory              | Workspace root directory                                 |
| `$DOMAINS`                  | `$WORKSPACE/.agents/domains`           | Domain resources directory                               |
| `$ARTIFICIALS`              | `$WORKSPACE/checkouts/artificials`     | Artificials planning repository                          |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web`    | Artificials Web planning package                         |
| `$ARTIFICIALS_WEB`          | `$WORKSPACE/checkouts/artificials-web` | Artificials Web implementation repository                |
| `$ART_MD_WEB`               | `$ARTIFICIALS_WEB/apps/art-md-web`     | Art MD Website application                               |
| `$ART_MD`                   | `$WORKSPACE/checkouts/art-md`          | Art MD project checkout — observe progress               |
| `$ART_MD_PLANNING`          | `$ARTIFICIALS/plan/md`                 | Art MD planning package (in `$ARTIFICIALS`)              |
| `$ART_JS`                   | `$WORKSPACE/checkouts/art-js`          | Art JS project checkout — observe progress               |
| `$PURRTRAIT`                | `$WORKSPACE/checkouts/purrtrait`       | Purrtrait project checkout — rendering packages          |
| `$PURRFILES`                | `$WORKSPACE/checkouts/purrfiles`       | Purrfiles project checkout — entity model and extraction |
| `$PURRCEPTION`              | `$WORKSPACE/checkouts/purrception`     | Purrception project checkout — TS extraction packages    |
| `$NOODLESTAN_WEB`           | `$WORKSPACE/checkouts/noodlestan-web`  | Noodlestan Web project checkout — shared Astro packages  |

## Summary

Coordinate the Art MD Website build from a hello-world scaffold through POC demos (code, design, interactions) to integrating records in the demo.

## Attachments

None.

## Context

### Upstream Work

| Kind        | Path                                                 | Role                                                            |
| ----------- | ---------------------------------------------------- | --------------------------------------------------------------- |
| Parking Lot | `$ARTIFICIALS_WEB_PLANNING/_backlog/_parking-lot.md` | Tracks short-term actionables, pending questions, and blockers. |

### Required Skills

- `write-milestone` — Generates milestones from sources and context. Required for Contextualizing, Drafting, Refining.
- `write-plan` — Generates plans from sources and context. Required for Contextualizing, Drafting, Refining.
- `render-template` — Renders milestone and plan artefacts. Required for Drafting, Refining.

### Domains

| Domain / Path                                       | Description                                                                        |
| --------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Domain: Roadmaps `$DOMAINS/roadmaps/index.md`       | Coordinates long-horizon work across projects by capturing milestones.             |
| Domain: Plans `$DOMAINS/plans/index.md`             | Planning lifecycle for contextualising, drafting, refining, and integrating plans. |
| Domain: Deployments `$DOMAINS/deployments/index.md` | Deployment lifecycle for pre-deploy, deploy, and post-deploy stages.               |

### Resource Kinds in Scope

| Kind        | Domain       | Structure Record Path                      |
| ----------- | ------------ | ------------------------------------------ |
| Project     | Projects     | `$DOMAINS/projects/structures/project.art` |
| Application | Applications | — WIP                                      |

### Workflows

| Workflow / Path                                                              | Purpose                                                                              |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Workflow: Roadmapping `$DOMAINS/roadmaps/workflows/roadmapping/workflow.art` | Organize roadmap creation and maintenance and coordination of downstream work items. |
| Workflow: Planning `$DOMAINS/plans/workflows/planning.art`                   | Planning lifecycle for contextualising, drafting, refining, and integrating plans.   |
| Workflow: Engineering `$DOMAINS/engineering/workflows/engineering.art`       | Engineering lifecycle for setting up, verifying, and committing work.                |

### Knowledge

::READ `$DOMAINS/milestones/structures/milestone.art` (Structure) — Defines milestone record fields and statuses. Relevant for stages Contextualizing, Drafting, Refining.

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Defines plan record fields and statuses. Relevant for stages Drafting, Refining.

::READ `$WORKSPACE/_guide.md` (Guide) — Defines workspace operations and verification. Relevant for stages Setting up, Verifying, Committing.

::READ `$ARTIFICIALS_WEB/_guide.md` (Guide) — Defines the Artificials project operations. Relevant for stages Setting up, Verifying.

::READ `$ART_MD/_guide.md` (Guide) — Defines the Art MD project operations. Relevant for stages Setting up, Verifying.

::READ `$ART_JS/_guide.md` (Guide) — Defines the Art JS project operations. Relevant for stages Setting up, Verifying.

## Scope

This milestone coordinates the Art MD Website build across three resources: the Art MD Website (implementation target) and the Art MD and Art JS projects (observed for progress).

### (Scope) Project: Art MD

**Record:** `$ART_MD_PLANNING/_records/project.art`

**Role:** — Observe progress, consume libraries in demos; implementation target for the constructs co-location refactor, tracked in `$ART_MD_PLANNING` under `milestone-art-constructs`.

**Partial:**

- `owner` — Project: Artificials
- `path` — `$ART_MD/`

**Dependencies:**

- None.

### (Scope) Project: Art JS

**Record:** `$ART_JS/_records/project.art`

**Role:** — Observe progress, consume libraries in demos.

**Partial:**

- `owner` — Project: Artificials
- `path` — `$ART_JS/`

**Dependencies:**

- None.

### (Scope) Application: Art MD Website

**Record:** `$ARTIFICIALS_WEB/apps/art-md-web/_records/package.art`

**Role:** — Implementation target.

**Partial:**

- `owner` — Project: Artificials Web
- `path` — `$ARTIFICIALS_WEB/apps/art-md-web/`

**Changes:**

- Scaffold the Art MD Website Astro package.
- Add home content and about page.
- Build code, design, and interaction POC demos.
- Integrate records in the demo.

**Dependencies:**

- None.

## Execution Context

Execution is coordinated from `$WORKSPACE`. The implementation target is `$ARTIFICIALS_WEB/apps/art-md-web`. The Art MD and Art JS projects are observed for progress.

---

## Phases

| Index | Name         | Status    |
| ----- | ------------ | --------- |
| #1    | Hello World  | `DONE`    |
| #2    | POC          | `DONE`    |
| #3    | Records Demo | `DRAFT`   |
| #4    | Docs         | `WORKING` |

### Phase: 1 — Hello World

**Goal:** Ship a hello-world Art MD Website.

**Description:** Scaffold the Art MD Website package and add home content and an about page.

**Status:** `DONE`

**Dependencies:**

- None.

### Phase: 2 — POC

**Goal:** Prove out code, design, and interaction demos.

**Description:** Build POC demos for code, design, and interactions, decomposing codec demo and style elements.

**Status:** `DONE`

**Dependencies:**

- None.

### Phase: 3 — Records Demo

**Goal:** Integrate records in the demo.

**Description:** Integrate records into the demo.

**Status:** `DRAFT`

**Dependencies:**

- None.

### Phase: 4 — Docs

**Goal:** Publish Art MD API documentation.

**Description:** Extract and publish meta with `@purrception` and the new `@noodlestan/purrfiles-*` packages. Publish in Art MD with Astro collections and components, along with usage pages authored in MDX.

**Status:** `WORKING`

**Dependencies:**

- None.

---

## Items:

| Phase | Resource / Record                                                                                                                                  | Status  |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| 1     | Plan: Scaffold Art MD Website `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-scaffold-art-md-website/plan.md`                                     | `DONE`  |
| 1     | Plan: Home content and about page `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-home-content-and-about-page/plan.md`                             | `DONE`  |
| -     |                                                                                                                                                    |         |
| 2     | Plan: Code Demo POC SolidJS `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-code-demo-poc-solidjs/plan.md`                                         | `DONE`  |
| 2     | Plan: Decompose Codec Demo `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-decompose-codec-demo/plan.md`                                           | `DONE`  |
| 2     | Plan: Design POC `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-design-poc/plan.md`                                                               | `DONE`  |
| 2     | Plan: Decompose Style Elements                                                                                                                     | -       |
| 2     | Plan: Demo Interactions POC                                                                                                                        | -       |
| -     |                                                                                                                                                    |         |
| 3     | Plan: Integrate Records in Demo                                                                                                                    | `DRAFT` |
| -     |                                                                                                                                                    |         |
| 4     | Plan: Art MD Docs `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-art-md-docs/plan.md`                                                             | `DONE`  |
| 4     | Plan: Add JSDoc Renderer Package `$PURRTRAIT/_backlog/1-done/plan-add-jsdoc-renderer-package/plan.md`                                              | `DONE`  |
| 4     | Plan: Astro Components `$PURRTRAIT/_backlog/1-done/plan-astro-components/plan.md`                                                                  | `DONE`  |
| 4     | Plan: Integrate Purrtrait and Shiki `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-integrate-purrtrait-and-shiki/plan.md`                         | `DONE`  |
| 4     | Plan: Componentize Docs `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-componentize-docs/plan.md`                                                 | `DONE`  |
| 4     | Plan: Docs Search `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-docs-search/plan.md`                                                             | `DRAFT` |
| 4     | Plan: Docs Sidebar `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-docs-sidebar/plan.md`                                                           | `DRAFT` |
| 4     | Plan: In-Code Symbol Links `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-in-code-symbol-links/plan.md`                                           | `DRAFT` |
| 4     | Plan: Non-Module Entities (rescoped: constructs extraction modelling) `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/plan.md` | `DONE`  |
| 4     | Plan: Distribute Meta JSON `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-distribute-meta-json/plan.md`                                           | `DONE`  |
| 4     | Plan: Author Art MD Docs `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-author-art-md-docs/plan.md`                                               | `DONE`  |
| 4     | Plan: Extraction Corrections (Purrception) `$PURRCEPTION/_backlog/4-next/plan-extraction-corrections/plan.md`                                      | `DONE`  |
| 4     | Plan: Code-Renderer Constant Declarations `$PURRTRAIT/_backlog/6-plan/plan-code-renderer-constant-declarations/plan.md`                            | `DONE`  |
| 4     | Plan: Extraction Corrections (Art MD Website) `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md`                      | `DONE`  |

The following items are not yet captured in a work item document.

### Plan: Decompose Style Elements

**Status:** `DRAFT`

**Purpose:** Decompose style elements.

**Description:** Decompose style elements into reusable parts.

**Changes:**

- Decompose style elements.

**Dependencies:**

- None.

### Plan: Demo Interactions POC

**Status:** `DRAFT`

**Purpose:** Prove out demo interactions.

**Description:** Build a demo interactions POC.

**Changes:**

- Build demo interactions POC.

**Dependencies:**

- None.

### Plan: Integrate Records in Demo

**Status:** `DRAFT`

**Purpose:** Integrate records in the demo.

**Description:** Integrate records into the demo.

**Changes:**

- Integrate records in demo.

**Dependencies:**

- None.

---

## Work

### Next

All Phase 2 plans DONE. Plan: Art MD Docs DONE (integrated as `00c5b97` in `$ARTIFICIALS`, not pushed). Plan: Add JSDoc Renderer Package DONE (integrated as `097ea8b` in `$PURRTRAIT`, not pushed; `@purrtrait/jsdoc-renderer@0.0.2` and `@purrtrait/solid-code@0.0.13` published; no-comply migrated as `878cd46`, not pushed). Plan: Astro Components DONE (integrated as `8d4a6bc` in `$PURRTRAIT`, not pushed; `@purrtrait/astro-components` 0.0.1 published with `CodeBlock.astro` and `JsDocBlock.astro`). Plan: Integrate Purrtrait and Shiki DONE — the renderers and the purrfiles packages are published and pinned exact in `apps/art-md-web/package.json` (zero `file:` links workspace-wide), `apps/art-md-web/src/lib/signature.ts` is deleted, and the docs render highlighted declarations plus JSDoc descriptions and tags at module, function, and type granularity. Phase 4 core delivery COMPLETE: Plan: Componentize Docs, Plan: Distribute Meta JSON, and Plan: Author Art MD Docs are all DONE (five packages published and documented — primitives 0.0.8, constructs 0.0.8, parser 0.0.8, serializer 0.0.7, codec 0.0.6 — five API routes plus three root docs pages, 78 pages total). Phase 4 remains WORKING only on three follow-ons: Plan: Docs Search, Plan: Docs Sidebar, and Plan: In-Code Symbol Links. Plan: Non-Module Entities is DONE (construct extraction + rendering on the decided IA, keyed ids, no fragment or duplicate routes). Extraction Corrections (all repos) DONE 2027-01-01 — interfaces render with descriptions, `constant` kind + Constants sections live, D3 registries on package pages, production verified; sequenced next is No-Interface (split plans: conventions-local + md), before Docs Sidebar. Phase 3 (Records Demo) is still untouched (status reconciled to `DONE` on 2026-12-30). Sequencing per the 2026-12-30 replan: the constructs co-location refactor comes first (Plan: Constructs Co-Location in `$ART_MD_PLANNING`, tracked by `milestone-art-constructs`), and the rescoped constructs extraction modelling is DONE on the decided IA; Docs Sidebar, Docs Search, and In-Code Symbol Links follow, now that entity ids and kinds are stable.

### Blockers

- None.

## Operating Instructions

### Writing Commit Message

**Purpose:** Write standardized message according to context conventions. Operation of Workflow: Planning Work, defined in `$DOMAINS/work/workflows/planning-work/ops/writing-commit-message.art`.

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the commit message following the rules defined there.

### Setting Up

**Purpose:** Prepare the execution environment. Operation of Workflow: Executing Work, defined in `$DOMAINS/work/workflows/executing-work/ops/setting-up.art`.

**Instructions:** (From `$WORKSPACE/_guide.md`)

Run from the `$WORKSPACE` root:

```bash
npm ci # to install dependencies.
```

### Verifying Completion

**Purpose:** Confirms that the work item has been completed and satisfies its intended outcome. Operation of Workflow: Executing Work, defined in `$DOMAINS/work/workflows/executing-work/ops/verifying-completion.art`.

**Instructions:** (From `$ARTIFICIALS_WEB/_guide.md`)

Run from the `$ARTIFICIALS_WEB` root:

```bash
npm run lint:fix # autofix formatting issues
npm run lint # report remaining issues
```

---

## Coordination

### Not In Scope

- **Deployment** — Deferred to follow-up plan.

### Evidence

- **Hello World** — Art MD Website renders a hello-world page.

### Findings

- None.

### Decisions

- **SolidJS** — Code demo POC uses SolidJS.

### Knowledge to Update

None.

### Follow Ups

- Deploy the Art MD Website. **DONE** — production live at `https://art-md.noodlestan.org` (2026-12-31, 40 pages incl. qualified `parser/context` / `serializer/context` routes).
- Distribute versioned `meta.json` with each `@art-md/parser` release and pin it in consumers — Plan: Distribute Meta JSON. **DONE** — plan completed, fetched pins live in `meta-docs.config.mts`.

### Feedback

None.
