# Plan: Extraction Corrections (Art MD Website)

**ID:** `extraction-corrections`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Consume the corrected extraction pipeline in the Art MD Website: bump meta and rendering pins, render module constants and D3 package-level registries, verify every audit correction against the built site, and deploy production after explicit user confirmation.

**Description:** Refined 2027-01-01 from the 2026-12-31 draft skeleton (Art MD three-layer docs audit, corrections 1–6 + decided D3). The website is the last consumer in the programme: it pins the corrected `@art-md/*` meta versions (`@art-md/primitives@0.0.11`, `@art-md/constructs@0.0.12`, `@art-md/parser@0.0.11`, while `@art-md/serializer@0.0.9` and `@art-md/codec@0.0.8` stay unchanged), `@noodlestan/astro-docs@0.0.2` (`ConstantsSection`), `@noodlestan/purrfiles-entities@0.0.3` (package constants queries), `@purrception/lang-ts@0.2.0`, `@purrtrait/astro-components@0.0.2`, and `@purrtrait/lang-ts@0.0.13`. Module pages render `ConstantsSection`; package pages render a Constants section for package-level registries from the `package`/`constants` entity (D3 registries). Contract types (`constructs/src/constructs/types.ts`) remain unextracted upstream and are explicitly not rendered. Verification checks all audit corrections in the built HTML; production deploy is a separate step gated on explicit user confirmation. Cross-repo programme registered in `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Programme — Extraction Corrections").

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

This section lists the path variables used throughout the Plan file and its downstream work items. All file references in the Plan and downstream work items MUST use these variables — never bare filesystem paths.

| Variable                    | Resolved Path                                                           | Purpose                                                 |
| --------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------- |
| `$WORKSPACE`                | Current working directory                                               | Workspace root directory.                               |
| `$ARTIFICIALS`              | `$WORKSPACE/checkouts/artificials`                                      | Artificials planning repository.                        |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web`                                     | Planning package holding this plan and the milestone.   |
| `$ART_MD_PLANNING`          | `$ARTIFICIALS/plan/md`                                                  | Cross-repo programme tracker and art-md plan.           |
| `$ARTIFICIALS_WEB`          | `$WORKSPACE/checkouts/artificials-web`                                  | Artificials Web implementation repository.              |
| `$ART_MD_WEB`               | `$ARTIFICIALS_WEB/apps/art-md-web`                                      | Art MD Website application where changes are made.      |
| `$ART_MD`                   | `$WORKSPACE/checkouts/art-md`                                           | Art MD monorepo whose meta is consumed.                 |
| `$PLAN`                     | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-extraction-corrections` | This plan and its instructions.                         |
| `$DOMAINS`                  | `$WORKSPACE/.agents/domains`                                            | Agent domains (plans, work, commits, deployments, ...). |

## Summary

Bump the Art MD Website pins to the corrected meta and rendering packages, add `ConstantsSection` to module (and construct-part) entity pages, render the constructs package's package-level registries on its package page from the `package`/`constants` entity, verify all audit corrections in the built static HTML (interface headings + descriptions, 4 parser-factory descriptions, `BLOCK_TYPES` constant + anchor, qualified `ParseContext` link, module constants, page count), and deploy to production only after explicit user confirmation.

## Context

This section describes the upstream sources, guides, knowledge, required skills, and mandatory reading that define and support the Plan.

### Upstream Work

| Kind        | Path                                                                                                           | Role                                                                                                                     |
| ----------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Parking Lot | `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Programme — Extraction Corrections")                    | Cross-repo tracker, dependency order, publish pauses.                                                                    |
| Audit       | `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/non-module-entities__audit-art-md-docs.md` | Corrections 1–6, decided D3 (plan-non-module-entities Decisions), and the L1↔L2↔L3 evidence.                             |
| Plan        | `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md`                                         | Predecessor: stale token fix, meta regeneration, and releases `primitives@0.0.11`, `constructs@0.0.12`, `parser@0.0.11`. |
| Plan        | `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections/plan.md`                               | Predecessor: `ModuleEntityData.constants`, `PackageEntityData` (`package`/`constants` entity), meta queries.             |
| Plan        | `$WORKSPACE/checkouts/purrception/_backlog/4-next/plan-extraction-corrections/plan.md`                         | Predecessor: `isTypeDeclaration` includes interfaces, JSDoc plumbing, `constant` kind (`@purrception/lang-ts@0.2.0`).    |
| Plan        | `$WORKSPACE/checkouts/noodlestan-web/_backlog/3-now/plan-astro-docs-constants-section/plan.md`                 | Predecessor: `@noodlestan/astro-docs@0.0.2` with `ConstantsSection`.                                                     |
| Plan        | `$WORKSPACE/checkouts/purrtrait/_backlog/6-plan/plan-code-renderer-constant-declarations/plan.md`              | Predecessor: `const NAME: Type` serialization in `@purrtrait/lang-ts@0.0.13` / `@purrtrait/astro-components@0.0.2`.      |
| Milestone   | `$ARTIFICIALS_WEB_PLANNING/_roadmap/3-now/milestone-art-md-hello-word/milestone.md` Phase 4                    | Tracks this plan.                                                                                                        |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions. Required for Planning Work Item.
- `render-template` — Renders plan and instruction artefacts. Required for Drafting, Refining.

### Domains

| Domain / Path                                       | Description                                                                  |
| --------------------------------------------------- | ---------------------------------------------------------------------------- |
| Domain: Plans `$DOMAINS/plans/index.md`             | Planning lifecycle for contextualising, drafting, planning, and integrating. |
| Domain: Commits `$DOMAINS/commits/index.md`         | Commit blueprints, policies, and statuses.                                   |
| Domain: Deployments `$DOMAINS/deployments/index.md` | Deployment lifecycle and environment records.                                |
| Domain: Packages `$DOMAINS/packages/index.md`       | Publishable libraries and their deployment records.                          |

### Knowledge

::READ `$WORKSPACE/_guide.md` (Guide) — Workspace operations and commit conventions. Relevant for Setting Up, Writing Commit Message, Verifying Completion.
::READ `$ARTIFICIALS_WEB/_guide.md` (Guide) — Artificials Web setup, conventions, and verification. Relevant for all iterations.
::READ `$ART_MD_WEB/_guide.md` (Guide) — Art MD Website package layout, rendering stack, and deploy instructions. Relevant for all iterations.
::READ `$WORKSPACE/knowledge/conventions/writing-commit-message.art` (Conventions) — Commit message format. Relevant for commit steps.
::READ `$ART_MD_WEB/meta-docs.config.mts` (Source) — Pinned meta versions to bump.
::READ `$ART_MD_WEB/package.json` (Source) — Exact rendering/meta dependency pins to bump.
::READ `$ART_MD_WEB/src/components/docs/EntityPage.astro` (Source) — Where `ConstantsSection` is wired into module and construct pages.
::READ `$ART_MD_WEB/src/lib/entityPages.ts` (Source) — Page props construction where `constants` are computed with `getEntityConstants`.
::READ `$ART_MD_WEB/src/lib/meta.ts` (Source) — `createDocsResolveLink` used by the package page's `ConstantsSection`.
::READ `$ART_MD_WEB/src/pages/docs/api/[ns]/[pkg].astro` (Source) — Package page where D3 registries render.
::READ `$ART_MD_WEB/src/lib/routes.ts` (Source) — Route helpers; only module/construct entities are routed.
::READ `$ART_MD_WEB/src/content.config.ts` (Source) — Entity/package collections fed by fetched meta.
::READ `$ART_MD_WEB/_records/production-environment.art` (Record) — Production bucket `art-md-noodlestan-org-prod`, distribution `EFJBS2RPW52D0`, URL `https://art-md.noodlestan.org`.
::READ `$DOMAINS/packages/_records/deployment-commands/static-web-aws-cli.art` (Deployment Command) — Deploy prerequisites and exact AWS CLI commands.
::READ `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/non-module-entities__audit-art-md-docs.md` (Audit) — Corrections 1–6 and expected L3 results.
::READ `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md` (Plan) — Art MD release contract and pin list.

## Scope

This section describes the working scope coordinated by the Plan.

Consume the published Art MD meta and rendering packages in the Art MD Website, add constants rendering on module pages and package-level registries on package pages, verify every audit correction, and deploy production.

### (Scope) Application: Art MD Website

**Record:** `$ART_MD_WEB/_records/package.art`

**Role:** Static Astro documentation site rendering `@art-md/*` meta fetched from the npm CDN.

**Partial:**

- `owner` — Project: Artificials Web
- `path` — `$ART_MD_WEB/`
- `canonicalName` — `apps-art-md-web`

**Changes:**

- Bump `meta-docs.config.mts` pins: `@art-md/primitives` `0.0.11`, `@art-md/constructs` `0.0.12`, `@art-md/parser` `0.0.11` (keep `@art-md/serializer` `0.0.9` and `@art-md/codec` `0.0.8`).
- Bump `package.json` exact pins: `@noodlestan/astro-docs` `0.0.2`, `@noodlestan/purrfiles-entities` `0.0.3`, `@purrception/lang-ts` `0.2.0`, `@purrtrait/astro-components` `0.0.2`, `@purrtrait/lang-ts` `0.0.13` (keep `@art-md/codec` `0.0.8`, `@purrtrait/code-renderer` `0.0.11`, `@purrtrait/jsdoc-renderer` `0.0.2`, `@noodlestan/astro-components` `0.1.2`).
- Wire `ConstantsSection` (`@noodlestan/astro-docs@0.0.2`) into `EntityPage.astro` for module pages and construct parts; compute constants in `entityPages.ts` with `getEntityConstants`; extend the entities schema with optional `constants`.
- Render D3 package-level registries on `[ns]/[pkg].astro` from the `package`/`constants` entity via `packageHasConstants` / `getPackageConstantsMaybe` / `getEntityConstants` and `ConstantsSection`. Contract types are explicitly NOT rendered (blocked upstream; see Decisions).
- Verify built HTML against every audit correction and explain the page count delta.
- Deploy production (`art-md-noodlestan-org-prod`, CloudFront `EFJBS2RPW52D0`) only after an explicit user-confirmation pause.

### Out of Scope

- **D3 contract types section** — `constructs/src/constructs/types.ts` (`Construct`, `ConstructParserFactory`, `ConstructSerializerFactory`, `BlockConstructMap`, `InlineConstructMap`) remains unextracted (recorded follow-up in the purrfiles plan); no section, placeholder, or promise of it in this plan.
- **Docs sidebar, docs search, in-code symbol links** — separate Phase 4 plans (`plan-docs-sidebar`, `plan-docs-search`, `plan-in-code-symbol-links`); bare-name link ambiguity (correction 7) is a symbol-links follow-up.
- **Interface→`type` convention application** — md planning follow-up after this programme.
- **Publishing npm packages** — the user publishes the art-md/astro-docs/purrfiles/purrception/purrtrait packages at their own pauses; this plan only consumes the published registry versions.

## Execution Context

Execution occurs from `$WORKSPACE/`; all website work is performed in `$ARTIFICIALS_WEB/apps/art-md-web` on branch `main`. Every rendering/meta dependency is an exact npm pin (no `file:` links). Current state: meta pins `primitives 0.0.10`, `constructs 0.0.11`, `parser 0.0.10`, `serializer 0.0.9`, `codec 0.0.8`; app pins include `@noodlestan/astro-docs@0.0.1`, `@noodlestan/purrfiles-entities@0.0.2`, `@purrception/lang-ts@0.1.1`, `@purrtrait/astro-components@0.0.1`, `@purrtrait/lang-ts@0.0.12`; current build has 40 HTML files (39 `index.html` + `404.html`). Production deployment targets S3 bucket `art-md-noodlestan-org-prod` and CloudFront distribution `EFJBS2RPW52D0` (`https://art-md.noodlestan.org`).

---

## Items:

| Iteration / Instructions                                                           | Status |
| ---------------------------------------------------------------------------------- | ------ |
| Iteration: Bump Docs Pins `./instructions/bump-docs-pins.md`                       | `DONE` |
| Iteration: Wire Constants Section `./instructions/wire-constants-section.md`       | `DONE` |
| Iteration: Render Package Registries `./instructions/render-package-registries.md` | `DONE` |
| Iteration: Verify and Deploy `./instructions/verify-and-deploy.md`                 | `DONE` |

### Iteration: Bump Docs Pins

**Id:** `bump-docs-pins`

**Status:** `READY`

**Purpose:** The website fetches the corrected `@art-md/*` meta versions and installs the published `astro-docs`, `purrfiles-entities`, `purrception/lang-ts`, and `purrtrait` versions that carry constants rendering and package constants queries.

**Description:** Update `meta-docs.config.mts` (primitives `0.0.11`, constructs `0.0.12`, parser `0.0.11`; serializer/codec unchanged), bump the exact dependency pins in `apps/art-md-web/package.json`, sync `package-lock.json`, update the package guide's rendering dependency table, and prove `npm run fetch-meta` merges the new meta (expected 26 entities: primitives 9, constructs 9 including the new `package`/`constants` entity, parser 4, serializer 3, codec 1).

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/bump-docs-pins.md`

**Changes:**

- `$ART_MD_WEB/meta-docs.config.mts`: `@art-md/primitives` `0.0.10` → `0.0.11`; `@art-md/constructs` `0.0.11` → `0.0.12`; `@art-md/parser` `0.0.10` → `0.0.11`; keep serializer `0.0.9` and codec `0.0.8`.
- `$ART_MD_WEB/package.json`: `@noodlestan/astro-docs` `0.0.1` → `0.0.2`; `@noodlestan/purrfiles-entities` `0.0.2` → `0.0.3`; `@purrception/lang-ts` `0.1.1` → `0.2.0`; `@purrtrait/astro-components` `0.0.1` → `0.0.2`; `@purrtrait/lang-ts` `0.0.12` → `0.0.13`.
- `$ARTIFICIALS_WEB/package-lock.json`: synced by `npm install`.
- `$ART_MD_WEB/_guide.md`: update the Documentation Rendering dependency table to the new versions.

**Dependencies:**

- Plan: Extraction Corrections (Art MD) — `@art-md/primitives@0.0.11`, `@art-md/constructs@0.0.12`, `@art-md/parser@0.0.11` published.
- Plan: Astro-Docs Constants Section — `@noodlestan/astro-docs@0.0.2` published.
- Plans purrfiles / purrception / purrtrait — `@noodlestan/purrfiles-entities@0.0.3`, `@purrception/lang-ts@0.2.0`, `@purrtrait/astro-components@0.0.2`, `@purrtrait/lang-ts@0.0.13` published.

#### Commits:

| ID               | Repository / Checkout / Branch                | Policy   | Hash      | Status      |
| ---------------- | --------------------------------------------- | -------- | --------- | ----------- |
| `bump-docs-pins` | Artificials Web / `$ARTIFICIALS_WEB` / `main` | `NOPUSH` | `7b38ac6` | `COMMITTED` |

##### Commit: `bump-docs-pins`

**Repository:** Artificials Web

**Message:**

```text
build(art-md-web): Bump docs pins for extraction corrections.

- Pin corrected @art-md meta versions and astro-docs 0.0.2.
```

### Iteration: Wire Constants Section

**Id:** `wire-constants-section`

**Status:** `READY`

**Purpose:** Module pages (and construct parts) render `constant` declarations with a `Constants` section, giving `{@link mdast#BLOCK_TYPES}` a real anchor.

**Description:** Extend `entityPages.ts` to compute `constants: getEntityConstants(entity)` (and per construct part) and expose them in `EntityPageProps`; import and render `ConstantsSection` from `@noodlestan/astro-docs` after `TypesSection` on both the module and construct branches; extend the `entities` schema with optional `constants`; update the app guide's component list. No package entity route is created.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/wire-constants-section.md`

**Changes:**

- `$ART_MD_WEB/src/lib/entityPages.ts`: import `ConstantDeclaration` and `getEntityConstants`; add `constants: ConstantDeclaration[]` to `ConstructPart` and `EntityPageProps`; compute constants for the entity and for each construct part.
- `$ART_MD_WEB/src/components/docs/EntityPage.astro`: import `ConstantsSection` from `@noodlestan/astro-docs`; destructure `constants`; render `<ConstantsSection constants={constants} resolveLink={resolveLink} />` after `TypesSection` on the module branch, and `<ConstantsSection constants={part.constants} resolveLink={resolveLink} />` after `TypesSection` on each construct part.
- `$ART_MD_WEB/src/content.config.ts`: add `constants: z.array(z.string()).optional()` to the `entities` schema.
- `$ART_MD_WEB/_guide.md`: mention `ConstantsSection` in the docs sections list.

**Dependencies:**

- Iteration `bump-docs-pins`.

#### Commits:

| ID                       | Repository / Checkout / Branch                | Policy   | Hash      | Status      |
| ------------------------ | --------------------------------------------- | -------- | --------- | ----------- |
| `wire-constants-section` | Artificials Web / `$ARTIFICIALS_WEB` / `main` | `NOPUSH` | `64f7f88` | `COMMITTED` |

##### Commit: `wire-constants-section`

**Repository:** Artificials Web

**Message:**

```text
build(art-md-web): Render module constants with ConstantsSection.
```

### Iteration: Render Package Registries

**Id:** `render-package-registries`

**Status:** `READY`

**Purpose:** The `@art-md/constructs` package page renders its package-level registries (`FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, `CONSTRUCT_SERIALIZERS`) as a Constants section fed by the `package`/`constants` entity.

**Description:** In `[ns]/[pkg].astro`, load all entities, create the meta service, read `packageHasConstants(pkg)` + `getPackageConstantsMaybe(pkg)`, map the entity's declarations with `getEntityConstants`, build `resolveLink` with `createDocsResolveLink`, and render `<ConstantsSection>` after the Modules section. The section appears only for packages with package constants (currently constructs); contract types are not rendered because they remain unextracted upstream.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/render-package-registries.md`

**Changes:**

- `$ART_MD_WEB/src/pages/docs/api/[ns]/[pkg].astro`: import `ConstantDeclaration`, `ConstantsSection`, `createMetaService`, `getEntityConstants`, `PurrfilesEntityData`, and `createDocsResolveLink`; compute `hasConstants`, `constantsEntity`, `constants`, and `resolveLink`; render `<ConstantsSection constants={constants} resolveLink={resolveLink} />` after the Modules section.

**Dependencies:**

- Iteration `wire-constants-section`.

#### Commits:

| ID                          | Repository / Checkout / Branch                | Policy   | Hash      | Status      |
| --------------------------- | --------------------------------------------- | -------- | --------- | ----------- |
| `render-package-registries` | Artificials Web / `$ARTIFICIALS_WEB` / `main` | `NOPUSH` | `0b2edd5` | `COMMITTED` |

##### Commit: `render-package-registries`

**Repository:** Artificials Web

**Message:**

```text
build(art-md-web): Render package registries on package pages.

- Read the package constants entity and render ConstantsSection.
```

### Iteration: Verify and Deploy

**Id:** `verify-and-deploy`

**Status:** `READY`

**Purpose:** Prove every audit correction renders in the built site, count and explain the page delta, and deploy production only after explicit user confirmation.

**Description:** Build the site, run a Node assertion script over `dist/docs/**` covering interface headings + descriptions (5), parser-factory descriptions (4), `BLOCK_TYPES` constant + anchor, qualified `ParseContext` links, module constants, package registries, absence of contract-types headings, and page count (expected 40, delta 0 explained). Then STOP and ask the user to confirm production deployment before running the AWS sync and CloudFront invalidation; verify the live URLs afterwards.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/verify-and-deploy.md`

**Changes:**

- No repository changes: verification builds and production deployment only (`dist/` and `data/meta.json` are gitignored).

**Dependencies:**

- Iteration `bump-docs-pins`.
- Iteration `wire-constants-section`.
- Iteration `render-package-registries`.

#### Commits:

| ID  | Repository / Checkout / Branch                 | Policy | Hash | Status |
| --- | ---------------------------------------------- | ------ | ---- | ------ |
| —   | No commits — verification and deployment only. | —      | —    | —      |

## Work

### Next

Delegate Iteration: Bump Docs Pins (`bump-docs-pins`) once the art-md releases (`primitives@0.0.11`, `constructs@0.0.12`, `parser@0.0.11`) and the astro-docs/purrfiles/purrception/purrtrait packages are published. Then delegate `wire-constants-section`, `render-package-registries`, and `verify-and-deploy`; the last iteration pauses for explicit user confirmation before production sync and CloudFront invalidation.

### Blockers

- **Art MD releases must be published** — `@art-md/primitives@0.0.11`, `@art-md/constructs@0.0.12`, and `@art-md/parser@0.0.11` must be live on the npm CDN (art-md plan publish pause) before `bump-docs-pins`.
- **`@noodlestan/astro-docs@0.0.2`** must be published (noodlestan-web plan publish pause) to supply `ConstantsSection`.
- **`@noodlestan/purrfiles-entities@0.0.3`**, **`@purrception/lang-ts@0.2.0`**, **`@purrtrait/astro-components@0.0.2`**, and **`@purrtrait/lang-ts@0.0.13`** must be published (their plans' publish pauses).
- **D3 contract types** — `constructs/src/constructs/types.ts` remains unextracted upstream (purrfiles follow-up); the contract-types section is blocked and out of scope, not promised by this plan.

---

## Operating Instructions

### Writing Commit Message

**Purpose:** Write standardized message according to context conventions.

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the commit message following the rules defined there.

### Setting Up

**Purpose:** Prepare the execution environment.

**Instructions:** (From `$ARTIFICIALS_WEB/_guide.md`)

Run from the repository root (`$ARTIFICIALS_WEB/`):

```bash
npm ci # to install dependencies.
```

### Verifying Step

**Purpose:** Confirms that a step is correct before continuing.

**Instructions:** (From `$ART_MD_WEB/_guide.md`)

From the app directory (`$ART_MD_WEB/`):

```bash
npm run fetch-meta # downloads the pinned dist/meta.json files into data/meta.json
npm run lint:fix # to fix formatting issues automatically
npm run lint # to report other issues
npm run build # fetch-meta + astro build into dist/
npm run ci # build + lint + test
```

From the repository root (`$ARTIFICIALS_WEB/`):

```bash
npm run ci # prettier check + turbo run ci across apps
npm run peer:check # enforces Noodlestan commons conventions
```

### Verifying Completion

**Purpose:** Confirms that the work item has been completed and satisfies its intended outcome.

**Instructions:** (From `$ARTIFICIALS_WEB/_guide.md`)

Runs automatically on pre-commit hook (from `$ARTIFICIALS_WEB/`):

```bash
npm run ci # lint, test and build
npm run peer:check # enforces Noodlestan commons conventions
```

---

## Coordination

### Not In Scope

- **Contract types section (D3 second half)** — `$ART_MD/libs/constructs/src/constructs/types.ts` is unextracted; recorded as a follow-up in `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections/plan.md`. The website renders no contract-types section and this plan does not promise one.
- **Docs sidebar, docs search, in-code symbol links** — separate Phase 4 plans (`$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-docs-sidebar/plan.md`, `plan-docs-search/plan.md`, `plan-in-code-symbol-links/plan.md`).
- **Interface→`type` conversion** — md planning follow-up.
- **Publishing packages** — registry publication happens at the upstream plans' publish pauses; the deploy step here only syncs the built site to S3/CloudFront.

### Evidence

- **Meta pins and current versions** — `$ART_MD_WEB/meta-docs.config.mts` currently pins primitives `0.0.10`, constructs `0.0.11`, parser `0.0.10`, serializer `0.0.9`, codec `0.0.8`. `$ART_MD_WEB/package.json` currently pins `@noodlestan/astro-docs@0.0.1`, `@noodlestan/purrfiles-entities@0.0.2`, `@purrception/lang-ts@0.1.1`, `@purrtrait/astro-components@0.0.1`, `@purrtrait/lang-ts@0.0.12`, `@art-md/codec@0.0.8`, `@purrtrait/code-renderer@0.0.11`, `@purrtrait/jsdoc-renderer@0.0.2`.
- **Current built site (evidence baseline)** — `$ART_MD_WEB/dist` has 40 `.html` files (39 `index.html` + `404.html`). The `parse` page renders the stale token as literal text `@art-md/primitives:context#ParseContext` (unresolved link); `mdast/index.html` has only `id="isBlockType"` (no `BLOCK_TYPES` anchor) while `isBlockType` already links to `/docs/api/art-md/parser/mdast#BLOCK_TYPES` (dead fragment); `primitives/codec/index.html` has only `ConstructFactoryFunction` / `ConstructFactoryEntry` type headings (no `ArtCodec`); `constructs/index.html` lists Constructs (7) and Modules (helpers) only.
- **Module page structure** — `$ART_MD_WEB/src/components/docs/EntityPage.astro` imports `DocsBreadcrumbs`, `EntitiesSection`, `EntitySummary`, `FunctionsSection`, `TypesSection` from `@noodlestan/astro-docs`; renders parts for `construct` (each with `FunctionsSection` + `TypesSection`) and `EntitiesSection` + `FunctionsSection` + `TypesSection` for modules. `$ART_MD_WEB/src/lib/entityPages.ts` builds props with `getEntityFunctions(entity, entity.functions)` and `getEntityTypes(entity)` from `@noodlestan/purrfiles-entities`.
- **Package page structure** — `$ART_MD_WEB/src/pages/docs/api/[ns]/[pkg].astro` renders `DocsBreadcrumbs`, an optional Constructs list (when `constructNames.length > 0`), and a Modules list. There is no root-constants section yet.
- **Routes**: `$ART_MD_WEB/src/lib/routes.ts` `packageHref`/`moduleHref` build `/docs/api/<ns>/<pkg>/<module segments>`; `$ART_MD_WEB/src/pages/docs/api/[ns]/[pkg]/[mod].astro` and `[parent]/[mod].astro` filter `entry.data.type === 'module' || entry.data.type === 'construct'`. A `package` entity therefore creates no page. `EntityPage.astro` and `content.config.ts` dedupe by `package/type/name`.
- **Upstream content contract** — the purrfiles plan's `Package` entity has `{ type: 'package', name: 'constants', module: undefined, path, constants: string[], symbols: { imported, declared } }`; `createMetaService` exposes `packageHasConstants(pkg)` and `getPackageConstantsMaybe(pkg)`, and `getEntityConstants(entity)` returns `ConstantDeclaration[]`. The astro-docs `ConstantsSection` props are `{ constants: ConstantDeclaration[]; resolveLink?: DocsResolveLink }`, mirroring `TypesSection` with `<h2>Constants</h2>`, `<h2>Private Constants</h2>`, and `<h3 id={constant.name}>`.
- **Production environment** — `$ART_MD_WEB/_records/production-environment.art`: Environment Production, URL `https://art-md.noodlestan.org`, BucketName `art-md-noodlestan-org-prod`, DistributionId `EFJBS2RPW52D0`. `$DOMAINS/packages/_records/deployment-commands/static-web-aws-cli.art` commands: `aws s3 sync dist/ s3://{ENV.BucketName} --delete` and `aws cloudfront create-invalidation --distribution-id {ENV.DistributionId} --paths "/*"`.

### Findings

- **All five Art MD meta files change byte-wise; only three are republished.** The purrfiles module extractor now emits `constants` on every module entity, so serializer and codec gain only `"constants": []` (non-material); primitives, constructs, and parser have render-affecting changes and are released by the art-md plan. Website meta pins therefore move only for primitives/constructs/parser.
- **Five rendering dependency pins also move** (`astro-docs`, `purrfiles-entities`, `purrception/lang-ts`, `purrtrait/astro-components`, `purrtrait/lang-ts`) because `ConstantsSection`, `getEntityConstants`/package queries, `ConstantDeclaration`, and `constant` serialization live in those packages. `@art-md/codec` stays `0.0.8` because the demo runtime package did not change.
- **D3 is partially deliverable now.** Registries are available through the package constants entity and render in the Constants section on the constructs package page. Contract types are not extracted anywhere (purrfiles boundary) and remain absent; there is no UI placeholder.
- **Page count stays 40.** The `package` entity is neither a `module` nor a `construct`, so no route is generated; the added Constants sections are inside existing module/package pages.
- **Package page needs `resolveLink`.** `ConstantsSection` accepts `resolveLink` like `TypesSection`; `[pkg].astro` must build it from all entities via `createDocsResolveLink` (same pattern as `EntityPage.astro`).
- **Construct parts have no extracted constants today.** Rendering `ConstantsSection` on parts is future-proof and renders nothing for the current meta; module-level constants (parser `mdast.BLOCK_TYPES`) are the actual target.

### Decisions

- **Meta pins: only primitives `0.0.11`, constructs `0.0.12`, parser `0.0.11` move**; serializer `0.0.9` and codec `0.0.8` stay because their regenerated meta is non-material (only empty `constants: []`).
- **Pin the whole constants rendering stack exactly**: `@noodlestan/astro-docs@0.0.2`, `@noodlestan/purrfiles-entities@0.0.3`, `@purrception/lang-ts@0.2.0`, `@purrtrait/astro-components@0.0.2`, `@purrtrait/lang-ts@0.0.13`. All are exact registry pins per the repository's manifest policy.
- **Render D3 registries via `ConstantsSection` on the package page** using `packageHasConstants(pkg)` + `getPackageConstantsMaybe(pkg)` + `getEntityConstants(entity)`, placed after the Modules list. Only packages with package constants show the section (constructs).
- **Contract types are explicitly excluded.** `constructs/src/constructs/types.ts` is unextracted; no contract-types heading or placeholder is rendered. The follow-up belongs to purrfiles (package-level types source/extractor).
- **Render `ConstantsSection` after `TypesSection`** on module pages and construct parts, mirroring the existing section order (`Functions` → `Types` → `Constants`).
- **Deploy pause is mandatory.** Production `aws s3 sync` and CloudFront invalidation run only after explicit user confirmation in the same session; the instruction stops before them by default.

### Knowledge to Update

- `$ART_MD_WEB/_guide.md` — Documentation Rendering dependency table versions and the list of docs sections including `ConstantsSection` (done by the wiring iterations).
- No record files change; the app is private (`Published: false`) and deployed via `static-web-deployment.art`.

### Follow Ups

- **Contract types section (D3 second half)** — when purrfiles adds a package-level types source/extractor for `constructs/src/constructs/types.ts`, render the contract types as a package-index section (and revisit the unresolved `{@link @art-md/constructs:serializer#ConstructSerializerFactory}` link from audit Round 4).
- **Docs sidebar/search/symbol links** — separate Phase 4 plans.
- **Staging deploy** — optional follow-up to validate the static build on `art-md-noodlestan-org-stage` before production when next deploying.

### Feedback

- None.
