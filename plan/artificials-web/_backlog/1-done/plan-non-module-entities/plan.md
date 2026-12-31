# Plan: Non-Module Entities

**ID:** `non-module-entities`

**Status:** `DONE`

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

## Draft IA: Constructs Documentation

**Status:** `DECIDED` 2026-12-31 — the recommendations under Open decisions are adopted (see Decisions); extractor design proceeds on Option A. Evidence: live route audit of the just-republished site (70 pages; doubled segments such as `/docs/api/art-md/codec/codec/module/codec/`, directory fragments `factory`/`parser`/`serializer` listed as peer modules, part pages colliding on bare names so only `Document` and `FieldBlock` render part children).

### Principles

- **Configured-root discovery, entry-filtered symbols** — module discovery follows per-package configured roots (so internal-but-documented modules such as parser's `buildDocument` remain module pages), while construct discovery is by configured construct root and part symbols are entry-reachable public exports. `src/private/` and `src/test/` are never extracted; directory fragments (`factory`, `parser`, `serializer` as bare names) are never entities.
- **One construct directory = one construct entity** — the co-located `src/constructs/{construct}/` directory is the unit of documentation; its `factory`/`parser`/`serializer` subdirectories are facets (parts), present only where implemented.
- **Keyed identity everywhere** — ids are `{package}:{kind}:{name}` (below); routes derive from ids, never from bare file or directory names.
- **Symbol anchors preserved** — symbols keep `#symbol` fragments on their owning entity page, so existing `{@link …}` description links keep resolving.

### Target routes (Option A, recommended)

| Route                                        | Page                                                                                                                   |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `/docs/api/{ns}/{pkg}/`                      | Package index: constructs, modules, registries/constants, contract types                                               |
| `/docs/api/{ns}/{pkg}/{construct}/`          | Construct page: record type + factory, with `Factory` / `Parser` / `Serializer` part sections (only implemented parts) |
| `/docs/api/{ns}/{pkg}/{module}/`             | Module page (non-construct packages; named public modules such as `helpers` in constructs)                             |
| `/docs/api/{ns}/{pkg}/{construct}/#{symbol}` | Symbol anchor on its construct (or module) page                                                                        |

Examples: `/docs/api/art-md/constructs/FieldBlock/` (one page for the construct, parts as sections), `/docs/api/art-md/parser/parse/`, `/docs/api/art-md/codec/codec/` replaced by `/docs/api/art-md/codec/` package page with its module listed once — no doubled segments, no `module/` infix, no fragment pages.

### Entity kinds and ids

- **construct** (new kind) — one per co-located construct directory; carries nested `parts: [{ kind: 'factory' | 'parser' | 'serializer', symbols }]`, presence by implementation (`Tag`: factory only; `Document`: no parser part; `NaturalExpression` parser part is its from-node helper).
- **module** (existing) — `ENTITY_TYPES` today; retained for `primitives`, `parser`, `serializer`, `codec`, and named public modules inside a constructs package.
- **symbol** (nested) — public functions/types/constants listed under their construct part or module; addressed by page anchor, not own route.
- Ids: `@art-md/constructs:construct:FieldBlock`, `@art-md/constructs:part:FieldBlock.factory`, `@art-md/parser:module:parse`, symbol links as `{@link @art-md/constructs:construct:FieldBlock#createFieldBlock}`-style qualified targets (extending the qualified-link form already used cross-package).

### Options considered

- **A. Construct page with part sections (recommended)** — reader's unit is the construct; parts are facets with anchored sections. Fewest pages, no fragment or collision surface, asymmetry (`Tag`) handled naturally. Cost: part symbols share one long page (mitigated by section anchors and sidebar).
- **B. Part pages flat** — `/​{construct}/{part}/` pages per implemented part. Uniform entity model and deep-linkable parts, but page explosion (up to 3 pages per construct) and the bare-name collision risk returns unless routes are construct-prefixed.
- **C. Symbol-first flat** — every public symbol its own route. Maximum deep-linking, but loses construct cohesion and multiplies pages far beyond the construct count; rejected unless readers demand per-symbol URLs.

### Open decisions

- **D1. URL naming** — verbatim names (`FieldBlock`, `buildDocument`, matching today's routes and symbol names) vs kebab-case slugs (`field-block`). Recommendation: verbatim; deterministic, no slug table, least churn.
- **D2. Parts as sections vs pages** — Option A vs B above. Recommendation: A.
- **D3. Cross-cutting public files in a constructs package** — `helpers/` (public `createArtDocumentFromNode`) as a normal module page; registries (`src/constants.ts`) and contract types (`src/constructs/types.ts`) as sections on the package index rather than module pages. Recommendation: as stated.
- **D4. Namespace segment** — keep `{ns}` (`art-md`) and generate a namespace index (today `/docs/api/art-md/` 404s), vs drop the segment in the new scheme. Recommendation: keep (future scopes) + generate the index.

### Implications if A is decided

- **Model (`$ENTITIES`)** — widen `ENTITY_TYPES` with `construct`; meta-service queries by package+kind; `{@link …}` resolution for construct/part/symbol targets; keyed ids replace bare-name dedupe everywhere (the collision fix).
- **Extract (`$EXTRACT`)** — a `constructExtractor` (root `src/constructs/`; discovers construct directories; parts by subdirectory presence; symbols from each part filtered to entry-reachable public exports) composed alongside `createModuleEntityExtractor` in an installable per-package pipeline (entry point + provider list), so a future construct package publishes its own docs without `art-md`-specific scripts.
- **Rendering (`$ART_MD_WEB`)** — construct page template (record type + part sections) beside the existing module template; routes derived from entity ids; sidebar/search consume kinds once stable.

## Scope

The model and extractors change in `$PURRFILES`, extraction re-runs in `$ART_MD`, and the website renders the result. The construct kind's shape follows the Draft IA above once its decisions are taken; until then no extractor design in this plan is committed. The keyed-id fix is not gated on the IA choice.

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

## Items:

| Iteration / Instructions                                                             | Status |
| ------------------------------------------------------------------------------------ | ------ |
| Iteration: Add Construct Entity Kind `./instructions/add-construct-entity-kind.md`   | `DONE` |
| Iteration: Add Construct Extractor `./instructions/add-construct-extractor.md`       | `DONE` |
| Iteration: Wire Constructs Extraction `./instructions/wire-constructs-extraction.md` | `DONE` |
| Iteration: Render Construct Entities `./instructions/render-construct-entities.md`   | `DONE` |

### Iteration: Add Construct Entity Kind

**Id:** `add-construct-entity-kind`

**Status:** `DONE`

**Purpose:** The entity model can represent a construct with parts, keyed by package+type+name.

**Description:** In `@noodlestan/purrfiles-entities`, add the `construct` kind mirroring `Module/`: `ConstructPartKind` (`factory`/`parser`/`serializer`), `ConstructPartData` (per-part `functions` + `symbols` in the module symbols shape), `ConstructPartFiles`/`ConstructEntityFiles`, `ConstructEntityPartial`/`ConstructEntityData` (parts record plus aggregated top-level `functions`/`symbols` for consumers), and `createConstructEntityPartial`. Widen `ENTITY_TYPES` with `'construct'`. Extend the meta service with construct queries mirroring the module ones (`getPackageConstructNames`, `packageHasConstruct`, `getConstructMaybe`). The service index already keys by package→type→name and throws on duplicates — no bare-name surface remains in the model.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/add-construct-entity-kind.md`

**Changes:**

- Create `src/entities/Construct/{types.ts, createConstructEntityPartial.ts, index.ts}` mirroring `Module/`; export from `entities/index.ts`.
- Widen `ENTITY_TYPES` in `src/constants.ts` to `['module', 'construct']`.
- Add construct queries to `createMetaService.ts` and `PurrfilesMetaAPI` in `src/types.ts`.
- Cover with tests in `createMetaService.test.ts` (construct indexing/query, duplicate construct throws).

**Dependencies:**

- None.

#### Commits:

| ID                          | Repository / Checkout / Branch    | Policy   | Hash      | Status      |
| --------------------------- | --------------------------------- | -------- | --------- | ----------- |
| `add-construct-entity-kind` | Purrfiles / `$PURRFILES` / `main` | `NOPUSH` | `72e512b` | `COMMITTED` |

### Iteration: Add Construct Extractor

**Id:** `add-construct-extractor`

**Status:** `DONE`

**Purpose:** Packages with a constructs root extract construct entities with parts, instead of fragment modules.

**Description:** In `@noodlestan/purrfiles-extract`, add `createConstructEntityExtractor({ root = 'constructs', parts = ['factory', 'parser', 'serializer'] })` mirroring the Module extractor's matcher/resolver/extractor structure: the matcher accepts only direct children of the configured root; the resolver builds per-part file sets (via `createDirectoryExtractContext` + `readDir` and the existing find-helper utils); the extractor runs the TS program per part and composes `parts` plus aggregated top-level `functions`/`symbols`. Vendored fixture tests (no reach into `$ART_MD`) cover matcher scope and end-to-end part detection, including a factory-only construct. Claim-exclusion for the module extractor stays at composition level (its `ignore` list), documented in the extractor's doc comment.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/add-construct-extractor.md`

**Changes:**

- Create `src/entities/Construct/{createConstructEntityExtractor.ts, index.ts, private/{entityMatcher, fileResolver, entityExtractor, index}.ts}` mirroring `Module/`; export from `entities/index.ts`.
- Matcher: relative path is exactly `{root}/{name}`; longer/shorter paths never match.
- Resolver: construct index file plus, per configured part present as a subdirectory, that part's index/types/function files.
- Extractor: per-part program extraction (docs from the construct index), `uniqueDeclarations` per part, aggregated top-level symbols.
- Tests: matcher unit tests and an extractor integration test over a vendored fixture tree in the package.

**Dependencies:**

- Iteration `add-construct-entity-kind`.

#### Commits:

| ID                        | Repository / Checkout / Branch    | Policy   | Hash      | Status      |
| ------------------------- | --------------------------------- | -------- | --------- | ----------- |
| `add-construct-extractor` | Purrfiles / `$PURRFILES` / `main` | `NOPUSH` | `f98e49e` | `COMMITTED` |

### Iteration: Wire Constructs Extraction

**Id:** `wire-constructs-extraction`

**Status:** `DONE`

**Purpose:** `@art-md/constructs` meta emits construct entities with parts, and no fragment modules.

**Description:** After the purrfiles `0.0.2` release (stop point): pin the new purrfiles releases in `$ART_MD`, compose `createConstructEntityExtractor({ root: 'constructs' })` alongside `createModuleEntityExtractor({ ignore: ['private', 'test', 'constructs'] })` in `libs/constructs/scripts/extract.ts`, re-run extraction, and verify the meta carries 7 construct entities with the correct part matrix (`Tag` factory-only, `Document` no parser), one `helpers` module, and no `factory`/`parser`/`serializer` fragment modules.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/wire-constructs-extraction.md`

**Dependencies:**

- Iteration `add-construct-extractor`, published and pinned exact (release stop point).

#### Commits:

| ID                           | Repository / Checkout / Branch | Policy   | Hash      | Status      |
| ---------------------------- | ------------------------------ | -------- | --------- | ----------- |
| `wire-constructs-extraction` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `32ac930` | `COMMITTED` |

### Iteration: Render Construct Entities

**Id:** `render-construct-entities`

**Status:** `DONE`

**Purpose:** Construct pages render per the decided IA, keyed by package+type+name, with no doubled routes.

**Description:** In `$ART_MD_WEB`: key the fetched-meta merge by `{package}:{type}:{name}` (no bare-name dedupe); derive routes from entity kind (construct and module share the `/{pkg}/{name}/` page shape, branched in the `[mod]` template); render the construct page as record type + factory data + per-part sections (`Factory`/`Parser`/`Serializer`, implemented parts only) with symbol anchors; list constructs separately from modules on the package page; generate the namespace index; retire the `[mod]/[type]/[ent]` duplicate surface for module/construct entities. Verify the build and report the new page count against the 70-page baseline.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/render-construct-entities.md`

**Dependencies:**

- Iteration `wire-constructs-extraction`.

#### Commits:

| ID                          | Repository / Checkout / Branch                | Policy   | Hash      | Status      |
| --------------------------- | --------------------------------------------- | -------- | --------- | ----------- |
| `render-construct-entities` | Artificials Web / `$ARTIFICIALS_WEB` / `main` | `NOPUSH` | `94e1807` | `COMMITTED` |

## Work

### Next

Execute `wire-construct-extraction` in `$ART_MD` (purrfiles `0.0.2` published), then stop at the `@art-md/constructs@0.0.11` republish point before `render-construct-entities`.

## Coordination

### Not In Scope

- **`components`/`props` kinds** — superseded placeholder vocabulary; the kind modelled here is `constructs` (with parts).
- **IA Options B and C** — part-pages and symbol-first routing, decided against in favour of Option A (see Decisions).
- **Entity kinds beyond `constructs`** — the reference renders more kinds; only constructs are in scope here.
- **In-code links** — token links inside rendered code are Plan: In-Code Symbol Links.
- **Layouts of other packages** — future construct packages consume the pipeline; migrating them is their own work.

### Decisions

- **D1. URL naming** — verbatim entity names (`FieldBlock`, `buildDocument`); no slug table.
- **D2. Parts as sections** — Option A: one construct page with `Factory`/`Parser`/`Serializer` sections; symbols anchored on the owning page.
- **D3. Cross-cutting public files** — `helpers/` remains a module page; registries and contract types are package-index sections, not module pages.
- **D4. Namespace segment** — kept (`art-md`), with a generated namespace index replacing today's 404.
- **D5. Home** — the `construct` kind and extractor live in `@noodlestan/purrfiles-entities` / `@noodlestan/purrfiles-extract` beside `Module/` (generic, config-driven mechanism; art-specific composition stays in each package's extract script). No new `art-meta` repo and nothing in the `artificials` planning repo; revisit a dedicated art-meta layer only if a second art-specific kind family appears.
- **One generic module kind** — the existing `module` entity serves both the no-comply nested pattern (entities owned via their `module` field) and simple packages (module owns its symbols); no second module type. Construct is a peer owning kind, not an entity owned by a module.

### Follow Ups

- The moved purrfiles packages still declare `repository.url` `github.com/noodlestan/art-md.git` with their old `directory` — correct it with this plan's release (published-content invariant; carried from Plan: Integrate Purrtrait and Shiki).
- `libs/purrfiles-entities/package.json` `files` omits `CHANGELOG.md` while siblings include it — add it when releasing (carried from Plan: Integrate Purrtrait and Shiki).
- A purrfiles-only clone fails `createModuleEntityExtractor.test.ts` (reaches `$ART_MD/libs/parser/src`) — vendor a fixture when this plan touches the extract package.
