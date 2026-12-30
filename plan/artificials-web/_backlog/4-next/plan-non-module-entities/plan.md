# Plan: Non-Module Entities

**ID:** `non-module-entities`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Skill:** `write-plan`

**Purpose:** Model constructs as extractable entities, documented consistently alongside modules.

**Description:** Rescoped 2026-12-30. This plan no longer pursues the `components`/`props` kinds named in earlier drafts — that vocabulary was placeholder text written without the constructs challenge in view. The actual gap: only `module` entities exist today (`ENTITY_TYPES = ['module']` in `@noodlestan/purrfiles-entities`, one extractor `createModuleEntityExtractor` in `@noodlestan/purrfiles-extract`, website routes rendering modules with their functions and types). Constructs — each with its optional parts (factory, parser, serializer) — are not modelled as extractable entities at all, so they cannot be documented consistently with modules. This plan adds the constructs entity kind to the model and extraction, re-runs extraction so the meta carries them, and renders them in the website. The constructs docs information architecture is deliberately left open here: it is defined only after Plan: Constructs Co-Location (`$ART_MD_PLANNING`, tracked by `milestone-art-constructs`) lands, and the extractor design is committed only against that IA. The tooling must also be an installable, assemblable extraction pipeline, so packages publishing constructs later can run their own extraction and documentation websites. This plan keeps ownership of the bare-name collision fix: entity ids and routes are keyed by package+type+name, because the five-package merge dedupes first-match on bare names and renders only 16 of 33 `constructs` modules (recorded in Plan: Author Art MD Docs) — the collision is an id-scheme defect, not a data gap, and is not gated on the refactor.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable                    | Resolved Path                          | Purpose                                         |
| --------------------------- | -------------------------------------- | ----------------------------------------------- |
| `$WORKSPACE`                | Current working directory              | Workspace root directory.                       |
| `$ARTIFICIALS`              | `$WORKSPACE/checkouts/artificials`     | Artificials planning repository.                |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web`    | This plan's backlog and the milestone.          |
| `$ART_MD_PLANNING`          | `$ARTIFICIALS/plan/md`                 | Art MD planning package (roadmap and backlogs). |
| `$ARTIFICIALS_WEB`          | `$WORKSPACE/checkouts/artificials-web` | Artificials Web implementation repository.      |
| `$ART_MD_WEB`               | `$ARTIFICIALS_WEB/apps/art-md-web`     | The website that renders the new entity kinds.  |
| `$PURRFILES`                | `$WORKSPACE/checkouts/purrfiles`       | Entity model and extraction packages.           |
| `$ENTITIES`                 | `$PURRFILES/libs/purrfiles-entities`   | `ENTITY_TYPES` and the meta service.            |
| `$EXTRACT`                  | `$PURRFILES/cli/purrfiles-extract`     | Entity extractors.                              |
| `$ART_MD`                   | `$WORKSPACE/checkouts/art-md`          | Extraction source that regenerates `meta.json`. |
| `$NO_COMPLY`                | `$WORKSPACE/checkouts/no-comply`       | Reference granularity per entity kind.          |

## Summary

Add a `constructs` entity kind (with its parts) to the purrfiles model and extractors as a composable pipeline, fix keyed entity ids, publish both packages, regenerate the meta, and render constructs in the Art MD Website — with the docs IA defined after the co-location refactor, before the extractor design is committed.

## Attachments

- `./non-module-entities__audit-art-md-docs.md` (Audit) — Audit: Art MD Docs (evidence for the bare-name collision).

## Context

### Upstream Work

| Kind      | Path                                                                                   | Role                                                                                           |
| --------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Milestone | `$ARTIFICIALS_WEB_PLANNING/_roadmap/3-now/milestone-art-md-hello-word/milestone.md`    | Phase 4 (Docs) coordinates this plan.                                                          |
| Milestone | `$ART_MD_PLANNING/_roadmap/6-plan/milestone-art-constructs/milestone.md`               | Owns the constructs package; the co-location refactor tracked there gates this plan's IA.      |
| Plan      | `$ART_MD_PLANNING/_backlog/4-next/plan-constructs-co-location/plan.md`                 | Highest-priority gating refactor: one directory per construct before IA/extractor design.      |
| Plan      | `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-integrate-purrtrait-and-shiki/plan.md` | Delivered the rendering stack; recorded non-module entities as deliberately out of scope (v1). |

### Knowledge

::READ `$ARTIFICIALS_WEB/_guide.md` (Guide) — Website setup, verification, deployment.
::READ `$ART_MD_WEB/_guide.md` (Guide) — Documentation rendering stack and package layout.
::READ `$ENTITIES/src/constants.ts` (Source) — `ENTITY_TYPES = ['module']`, the gate to widen.
::READ `$EXTRACT/src/entities/Module/createModuleEntityExtractor.ts` (Source) — The extractor pattern the new kinds copy.
::READ `$ART_MD/libs/parser/scripts/extract.ts` (Source) — Where the extractors are composed into `meta.json`.
::READ `$ART_MD_PLANNING/_backlog/4-next/plan-constructs-co-location/plan.md` (Plan) — The gating refactor and its inventory outcome.
::READ `$NO_COMPLY/apps/standard-ui-demo/src/app/screens/ApiScreen/pages/ApiEntityPage/ApiEntityPage.tsx` (Reference) — The per-entity-kind granularity being matched.

## Scope

The model and extractors change in `$PURRFILES`, extraction re-runs in `$ART_MD`, and the website renders the result. The construct kind's shape (construct vs parts granularity, routing hierarchy) is an IA decision taken after the co-location refactor lands; nothing in this plan pre-empts it.

### (Scope) Package: Purrfiles Entities

**Record:** `$ENTITIES/_records/package.art`

**Role:** Owns the entity types and meta service queries.

**Changes:**

- Widen `ENTITY_TYPES` and the entity model with a `constructs` kind (parts granularity per the pending IA), keeping `module` behaviour unchanged.
- Key entity ids and routes by package+type+name, fixing the bare-name collision (16 of 33 `constructs` modules rendered today).
- Extend the meta service queries and `{@link …}` expression resolution so the new kind addresses and resolves.

**Dependencies:**

- Plan: Integrate Purrtrait and Shiki — `DONE`; the consumer this model feeds is in place.
- Plan: Constructs Co-Location — the IA it enables gates the construct kind's final shape (the keyed-id fix is not gated).

### (Scope) Package: Purrfiles Extract

**Record:** `$EXTRACT/_records/package.art`

**Role:** Extracts the new entity kinds from TypeScript source, as an installable pipeline.

**Changes:**

- Add construct extractors following `createModuleEntityExtractor`, composed alongside it.
- Shape the composition as an installable/assemblable pipeline — extractor factories plus a per-package composition point — so a package publishing constructs later can run extraction for its own documentation website without editing `art-md`-specific scripts.
- Vendor the test fixture so a purrfiles-only clone passes `createModuleEntityExtractor.test.ts` (currently reaches `$ART_MD/libs/parser/src`).

**Dependencies:**

- The `Package: Purrfiles Entities` change above (the model it emits).
- The constructs IA (after Plan: Constructs Co-Location) before the extractor design is committed.

### (Scope) Application: Art MD Website

**Record:** `$ART_MD_WEB/_records/package.art`

**Role:** Renders the new entity kinds.

**Changes:**

- Add routes and docs sections for `constructs` entities using the existing `CodeBlock.astro` / `JsDocBlock.astro` path, per the IA defined after the refactor.
- Pin the new purrfiles releases exact and re-run extraction.

**Dependencies:**

- Both purrfiles package releases, and `$ART_MD` re-running extraction with the new extractors so the meta carries the new kinds.

## Execution Context

Executed from `$WORKSPACE/`. Model and extractor work happens in `$PURRFILES` on branch `main`; extraction in `$ART_MD` on branch `main`; website work in `$ARTIFICIALS_WEB` on branch `main`. Both purrfiles packages are published `0.0.1`, so each change lands as a versioned release the consumers re-pin.

---

## Work

### Next

Draft only — no iterations, instructions, or commit blueprints yet; the earlier placeholder iterations were dropped in this rescope. Next: land Plan: Constructs Co-Location, define the constructs docs IA against the co-located layout, then contextualise and draft the iterations with `write-plan` (model first — keyed ids included — extractors and pipeline second, meta re-run third, rendering last), then delegate.

## Coordination

### Not In Scope

- **`components`/`props` kinds** — superseded placeholder vocabulary; the kind modelled here is `constructs` (with parts).
- **The docs IA itself** — construct/part granularity and the routing hierarchy (package → construct → part → symbol) are decided after the co-location refactor, before extractor design.
- **Entity kinds beyond `constructs`** — the reference renders more kinds; only constructs are in scope here.
- **In-code links** — token links inside rendered code are Plan: In-Code Symbol Links.
- **Layouts of other packages** — future construct packages consume the pipeline; migrating them is their own work.

### Follow Ups

- The moved purrfiles packages still declare `repository.url` `github.com/noodlestan/art-md.git` with their old `directory` — correct it with this plan's release (published-content invariant; carried from Plan: Integrate Purrtrait and Shiki).
- `libs/purrfiles-entities/package.json` `files` omits `CHANGELOG.md` while siblings include it — add it when releasing (carried from Plan: Integrate Purrtrait and Shiki).
- A purrfiles-only clone fails `createModuleEntityExtractor.test.ts` (reaches `$ART_MD/libs/parser/src`) — vendor a fixture when this plan touches the extract package.
