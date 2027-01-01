# Plan: Extraction Corrections (Purrfiles)

**ID:** `purrfiles-extraction-corrections`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Wire the corrected purrception extraction (interfaces, typed arrow consts, `constant` kind) into the purrfiles entity model and extractors, including a package-level constants slot for decided D3.

**Description:** Refined 2027-01-01 from the 2026-12-31 draft skeleton (Art MD three-layer docs audit, corrections 1, 3, 4, 6). Tracked here in md planning; **no backlog is created in the purrfiles repository**. Consumes `@purrception/lang-ts@0.2.0` and `@purrception/lang-ts-extract@0.2.0` from `$PURRCEPTION/_backlog/4-next/plan-extraction-corrections/plan.md`: `getEntityTypes` includes interfaces with descriptions intact; module extraction emits `constant` declarations from module `constants.ts` files; a new package-level entity (`type: 'package'`, `name: 'constants'`) captures package-root `src/constants.ts` registries so decided D3 package-index sections have data. Both purrfiles packages release after the work (publish pause). Cross-repo programme registered in `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Programme — Extraction Corrections").

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

This section lists the path variables used throughout the Plan file and its downstream work items. All file references in the Plan and downstream work items MUST use these variables — never bare filesystem paths.

| Variable                    | Resolved Path                        | Purpose                                                           |
| --------------------------- | ------------------------------------ | ----------------------------------------------------------------- |
| `$WORKSPACE`                | Current working directory            | Workspace root directory.                                         |
| `$PURRFILES`                | `$WORKSPACE/checkouts/purrfiles`     | Purrfiles monorepo checkout where execution takes place.          |
| `$ENTITIES`                 | `$PURRFILES/libs/purrfiles-entities` | `@noodlestan/purrfiles-entities` — entity model and meta service. |
| `$EXTRACT`                  | `$PURRFILES/cli/purrfiles-extract`   | `@noodlestan/purrfiles-extract` — entity extractors.              |
| `$PURRCEPTION`              | `$WORKSPACE/checkouts/purrception`   | Purrception monorepo checkout — published packages consumed here. |
| `$ARTIFICIALS`              | `$WORKSPACE/checkouts/artificials`   | Artificials planning repository.                                  |
| `$ART_MD_PLANNING`          | `$ARTIFICIALS/plan/md`               | Planning package holding this plan.                               |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web`  | Audit and milestone home.                                         |
| `$DOMAINS`                  | `$WORKSPACE/.agents/domains`         | Agent domains (plans, work, commits, operations, ...).            |

## Summary

Consume the corrected `@purrception/lang-ts`/`@purrception/lang-ts-extract` release in purrfiles: prove `getEntityTypes` returns interface declarations with descriptions, add constant declarations to the module entity model and extractor, add a package-level constants entity for registries at the package root (settling the D3 sub-decision in favour of a meta slot fed by package-root extraction), and release both purrfiles packages.

## Context

This section describes the upstream sources, guides, knowledge, required skills, and mandatory reading that define and support the Plan.

### Upstream Work

| Kind        | Path                                                                                                           | Role                                                                                                                               |
| ----------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Parking Lot | `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Programme — Extraction Corrections")                    | Cross-repo tracker, dependency order, publish pauses, and assignment of this plan.                                                 |
| Audit       | `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/non-module-entities__audit-art-md-docs.md` | Corrections 1–6 with evidence; D3 (registries/contract types as package-index sections).                                           |
| Plan        | `$PURRCEPTION/_backlog/4-next/plan-extraction-corrections/plan.md`                                             | Predecessor: `isTypeDeclaration`/`isTypeAliasDeclaration` split, JSDoc plumbing, `constant` kind and extraction; releases `0.2.0`. |
| Plan        | `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md`                                         | Downstream: art-md meta regeneration and republish.                                                                                |
| Plan        | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md`                                | Downstream: website rendering, including D3 package-index sections.                                                                |
| Milestone   | `$ART_MD_PLANNING/_roadmap/6-plan/milestone-art-constructs/milestone.md`                                       | Tracks this plan (item added on authoring).                                                                                        |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions. Required for Planning Work Item.
- `render-template` — Renders plan and instruction artefacts. Required for Drafting, Refining.

### Domains

| Domain / Path                                 | Description                                                                  |
| --------------------------------------------- | ---------------------------------------------------------------------------- |
| Domain: Plans `$DOMAINS/plans/index.md`       | Planning lifecycle for contextualising, drafting, planning, and integrating. |
| Domain: Commits `$DOMAINS/commits/index.md`   | Commit blueprints, policies, and statuses.                                   |
| Domain: Packages `$DOMAINS/packages/index.md` | Represents publishable libraries and CLIs, their grouping and publications.  |

### Knowledge

::READ `$WORKSPACE/_guide.md` (Guide) — Defines workspace operations and verification. Relevant for Setting Up, Verifying Completion.
::READ `$PURRFILES/_guide.md` (Guide) — Defines purrfiles setup, conventions, and verification. Relevant for Setting Up, Verifying Step, Verifying Completion.
::READ `$PURRFILES/node_modules/@noodlestan/conventions-typescript/art/index.md` (Conventions) — TypeScript conventions (Constants Location, No Interface, Verb Function Names, No Abbreviations). Relevant for Implementing, Verifying Step.
::READ `$PURRFILES/node_modules/@noodlestan/conventions-unit-tests/art/index.md` (Conventions) — Unit test conventions (fixtures, prefixes, block spacing). Relevant for Implementing, Verifying Step.
::READ `$ENTITIES/src/entities/helpers/getEntityTypes.ts` (Source) — Filters `symbols.declared` with `isTypeDeclaration`; no source change needed once the guard includes interfaces.
::READ `$ENTITIES/src/entities/Module/types.ts` (Source) — `ModuleEntityFiles` / `ModuleEntityData` gaining `constants`.
::READ `$ENTITIES/src/constants.ts` (Source) — `ENTITY_TYPES` to widen with `'package'`; package constants entity name constant.
::READ `$ENTITIES/src/createMetaService.ts` (Source) — Meta service queries where `packageHasConstants` / `getPackageConstantsMaybe` are added.
::READ `$EXTRACT/src/utils/helpers/findModuleSourceFiles.ts` (Source) — Already includes `constants.ts` in the module functions bucket.
::READ `$EXTRACT/src/entities/Module/private/entityExtractor.ts` (Source) — Module extraction composing functions and types; constants are wired here.
::READ `$EXTRACT/src/entities/Construct/private/entityExtractor.ts` (Source) — Construct per-part extraction; shares the `uniqueDeclarations` helper.
::READ `$EXTRACT/src/entities/Module/private/fileResolver.ts` (Source) — Resolves index/types/functions; no change needed because `constants.ts` is in the functions list.
::READ `$EXTRACT/src/utils/helpers/resolvers.test.ts` (Source) — Documents that `constants.ts` is listed as a symbol source.
::READ `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/plan.md` (Plan) — Decided IA and D3 (registries and contract types as package-index sections).
::READ `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/non-module-entities__audit-art-md-docs.md` (Audit) — Evidence for corrections 1, 3, 4, 6.

## Scope

This section describes the working scope coordinated by the Plan.

Extend the entity model and extractors in `$PURRFILES` so module-level constants and package-root registries are extracted and exposed in meta, then release both packages. No changes to art-md extraction scripts, meta or rendering; those are downstream plans.

### (Scope) Package: Purrfiles Entities

**Record:** `$ENTITIES/_records/npm-deployment.art`

**Role:** Owns the entity types, canonical symbol helpers, and the meta service queries every docs consumer uses.

**Partial:**

- `owner` — Project: Purrfiles
- `path` — `$ENTITIES/`
- `canonicalName` — `@noodlestan/purrfiles-entities`

**Changes:**

- Bump `@purrception/lang-ts` from `0.1.1` to `0.2.0` so `isTypeDeclaration` includes interfaces and `ConstantDeclaration`/`isConstantDeclaration` exist.
- Prove by behaviour test that `getEntityTypes` returns interface declarations with their descriptions intact (no source change to `getEntityTypes`).
- Add `getEntityConstants` helper mirroring `getEntityFunctions`/`getEntityTypes`, using `isConstantDeclaration`.
- Add `constants: string[]` to `ModuleEntityData`.
- Add a `Package` entity kind (`type: 'package'`, name `constants`): `PackageEntityFiles`, `PackageEntityPartial`, `PackageEntityData`, `createPackageEntityPartial`.
- Widen `ENTITY_TYPES` with `'package'`; add `PACKAGE_CONSTANTS_ENTITY_NAME = 'constants'`.
- Add meta service queries `packageHasConstants(pkg)` and `getPackageConstantsMaybe(pkg)` (plus their `PurrfilesMetaAPI` types).

**Dependencies:**

- Plan: Extraction Corrections (Purrception) — `@purrception/lang-ts@0.2.0` published and pin resolvable.

### (Scope) Package: Purrfiles Extract

**Record:** `$EXTRACT/_records/npm-deployment.art`

**Role:** Owns the entity matchers, file resolvers, and extractors that turn TypeScript source into purrfiles entities.

**Partial:**

- `owner` — Project: Purrfiles
- `path` — `$EXTRACT/`
- `canonicalName` — `@noodlestan/purrfiles-extract`

**Changes:**

- Bump `@purrception/lang-ts-extract` from `0.1.1` to `0.2.0`.
- Wire `program.extractConstants(files.functions)` in the module entity extractor, index constants alongside functions and types, and populate `ModuleEntityData.constants`.
- Add `createPackageEntityExtractor()` (matcher on the extraction root, resolver for root `constants.ts`, extractor emitting the `package`/`constants` entity) and export it; add `findConstantsFile`.
- Extract the shared `uniqueDeclarations` helper to `utils/helpers` and reuse it in Module, Construct, and Package extractors.
- Add vendored-fixture tests for module constants, purrception JSDoc preservation end-to-end, package-root constants, matcher, and resolver.
- Release both packages (`purrfiles-entities` `0.0.3`, `purrfiles-extract` `0.0.4`); publishing pauses for the user.

**Dependencies:**

- Package: Purrfiles Entities — the model, `ModuleEntityData.constants`, `PackageEntityData`, and meta queries this extractor emits into.
- Plan: Extraction Corrections (Purrception) — `@purrception/lang-ts-extract@0.2.0` published and pin resolvable.

## Execution Context

Execution occurs from `$WORKSPACE/`; package work is performed in the purrfiles checkout `$PURRFILES` on branch `main`, under `$ENTITIES/` and `$EXTRACT/`. `@purrception/lang-ts` and `@purrception/lang-ts-extract` are pinned as exact registry dependencies in purrfiles `package.json` files (not workspace links), so execution is blocked until both `0.2.0` packages are published. Both purrfiles packages are published to npm; `@noodlestan/purrfiles-entities` and `@noodlestan/purrfiles-extract` are currently `0.0.2` and `0.0.3`.

---

## Items:

| Iteration / Instructions                                                                       | Status |
| ---------------------------------------------------------------------------------------------- | ------ |
| Iteration: Update Entities Model `./instructions/update-entities-model.md`                     | `DONE` |
| Iteration: Wire Module Constants `./instructions/wire-module-constants.md`                     | `DONE` |
| Iteration: Add Package Constants Extractor `./instructions/add-package-constants-extractor.md` | `DONE` |
| Iteration: Release Purrfiles Packages `./instructions/release-purrfiles-packages.md`           | `DONE` |

### Iteration: Update Entities Model

**Id:** `update-entities-model`

**Status:** `READY`

**Purpose:** The entity model carries `constant` declarations, includes interfaces in type lists, and has a package-level constants slot for decided D3 registries.

**Description:** In `@noodlestan/purrfiles-entities`: bump `@purrception/lang-ts` to `0.2.0`; update the `getEntityTypes` behaviour test to include an interface fixture with a description; add `getEntityConstants`; add `ModuleEntityData.constants`; create the `Package` entity kind (`type: 'package'`, name `'constants'`, `constants: string[]`); widen `ENTITY_TYPES`; add `packageHasConstants` and `getPackageConstantsMaybe` to the meta service and its tests.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/update-entities-model.md`

**Changes:**

- `$ENTITIES/package.json`: `@purrception/lang-ts` `0.1.1` → `0.2.0`.
- `$ENTITIES/src/constants.ts`: `ENTITY_TYPES = ['module', 'construct', 'package']`; `PACKAGE_CONSTANTS_ENTITY_NAME = 'constants'`.
- `$ENTITIES/src/entities/Module/types.ts`: add `constants: string[]` to `ModuleEntityData`.
- Create `$ENTITIES/src/entities/Package/{types.ts, createPackageEntityPartial.ts, index.ts}` and export from `$ENTITIES/src/entities/index.ts`.
- Create `$ENTITIES/src/entities/helpers/getEntityConstants.ts` and export from the helpers barrel; add `getEntityConstants.test.ts`.
- Update `$ENTITIES/src/entities/helpers/getEntityTypes.test.ts` with an interface declaration fixture.
- Update `$ENTITIES/src/types.ts` and `$ENTITIES/src/createMetaService.ts` with `packageHasConstants` and `getPackageConstantsMaybe`; update `createMetaService.test.ts`.

**Dependencies:**

- Plan: Extraction Corrections (Purrception) — `@purrception/lang-ts@0.2.0` published.

#### Commits:

| ID                      | Repository / Checkout / Branch    | Policy   | Hash      | Status      |
| ----------------------- | --------------------------------- | -------- | --------- | ----------- |
| `update-entities-model` | Purrfiles / `$PURRFILES` / `main` | `NOPUSH` | `cfb7f7b` | `COMMITTED` |

##### Commit: `update-entities-model`

**Repository:** Purrfiles

**Message:**

```text
build(purrfiles-entities): Add constants model and package constants slot.

- Include interfaces in getEntityTypes; add getEntityConstants.
- Add Package entity kind and package constants meta queries.
```

### Iteration: Wire Module Constants

**Id:** `wire-module-constants`

**Status:** `READY`

**Purpose:** Module extraction emits `constant` declarations declared in a module's `constants.ts` and records their names on the module entity.

**Description:** In `@noodlestan/purrfiles-extract`: bump `@purrception/lang-ts-extract` to `0.2.0`; call `program.extractConstants(files.functions)` in the module entity extractor, index constants alongside functions and types, and populate `constants` with their names. Add a vendored fixture tree and tests covering constants extraction, the `constants.ts`/`UPPER_SNAKE_CASE` gate, `BLOCK_TYPES`-like Set derivation, and end-to-end preservation of interface and typed-arrow JSDoc.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/wire-module-constants.md`

**Changes:**

- `$EXTRACT/package.json`: `@purrception/lang-ts-extract` `0.1.1` → `0.2.0`.
- `$EXTRACT/src/entities/Module/private/entityExtractor.ts`: extract constants from `files.functions`, add them to `indexDeclaredSymbols`, and set `constants: constants.map(constant => constant.name)` on the entity.
- Create vendored fixture tree `$EXTRACT/src/entities/Module/test/fixtures/src/` with a `registry` module (`constants.ts`, `types.ts`, `index.ts`) and a `parser` module (`createParser.ts`, `types.ts`, `index.ts`).
- Add `$EXTRACT/src/entities/Module/private/entityExtractor.test.ts` proving module constants, gates, interface JSDoc, and typed-arrow JSDoc end-to-end.
- Do not change `findModuleSourceFiles`, `findTypesFile`, or the module file resolver — `constants.ts` already routes through the functions bucket.

**Dependencies:**

- Iteration `update-entities-model`.
- Plan: Extraction Corrections (Purrception) — `@purrception/lang-ts-extract@0.2.0` published.

#### Commits:

| ID                      | Repository / Checkout / Branch    | Policy   | Hash      | Status      |
| ----------------------- | --------------------------------- | -------- | --------- | ----------- |
| `wire-module-constants` | Purrfiles / `$PURRFILES` / `main` | `NOPUSH` | `332572d` | `COMMITTED` |

##### Commit: `wire-module-constants`

**Repository:** Purrfiles

**Message:**

```text
build(purrfiles-extract): Extract module constants into entity data.

- Wire program.extractConstants in the module entity extractor.
```

### Iteration: Add Package Constants Extractor

**Id:** `add-package-constants-extractor`

**Status:** `READY`

**Purpose:** Package-root `src/constants.ts` registries are extracted as the package-level constants slot (type `package`, name `constants`) so the website can render decided D3 package-index sections.

**Description:** Add `createPackageEntityExtractor()` to `@noodlestan/purrfiles-extract` mirroring the `Module` extractor's matcher/resolver/extractor: the matcher claims only the extraction root directory (`dirMeta.relative === ''`), the resolver finds the root `constants.ts` through a new `findConstantsFile` helper, and the extractor runs `extractConstants` over that file to produce a `PackageEntityData` with constant names and declared symbols. Extract the shared `uniqueDeclarations` helper to `utils/helpers` and reuse it in the Module, Construct, and Package extractors. Add matcher and resolver unit tests plus a vendored-fixture integration test, including composition with the module extractor to prove root constants are claimed once.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/add-package-constants-extractor.md`

**Changes:**

- Create `$EXTRACT/src/utils/helpers/uniqueDeclarations.ts`, export it, and reuse it from `Module`, `Construct`, and `Package` entity extractors.
- Create `$EXTRACT/src/utils/helpers/findConstantsFile.ts` and export it; add cases to `resolvers.test.ts`.
- Create `$EXTRACT/src/entities/Package/{createPackageEntityExtractor.ts, index.ts, private/{entityMatcher.ts, entityMatcher.test.ts, fileResolver.ts, entityExtractor.ts, index.ts}}` and export from `$EXTRACT/src/entities/index.ts`.
- Create vendored fixture `$EXTRACT/src/entities/Package/test/fixtures/src/` (root `constants.ts` with registries and a `BLOCK_TYPES`-like Set; `module/` with its own `constants.ts`) plus `$EXTRACT/src/entities/Package/test/fixtures/no-constants/src/` (no root constants).
- Add `$EXTRACT/src/entities/Package/createPackageEntityExtractor.test.ts` covering the package entity, root-only claiming, absence behaviour, and composition with `createModuleEntityExtractor`.

**Dependencies:**

- Iteration `update-entities-model`.
- Iteration `wire-module-constants`.

#### Commits:

| ID                                | Repository / Checkout / Branch    | Policy   | Hash      | Status      |
| --------------------------------- | --------------------------------- | -------- | --------- | ----------- |
| `add-package-constants-extractor` | Purrfiles / `$PURRFILES` / `main` | `NOPUSH` | `a62454b` | `COMMITTED` |

##### Commit: `add-package-constants-extractor`

**Repository:** Purrfiles

**Message:**

```text
build(purrfiles-extract): Add package constants extractor.

- Extract package-root constants.ts into a package entity named constants.
```

### Iteration: Release Purrfiles Packages

**Id:** `release-purrfiles-packages`

**Status:** `READY`

**Purpose:** Release `@noodlestan/purrfiles-entities@0.0.3` and `@noodlestan/purrfiles-extract@0.0.4` so art-md and the website can consume the corrected model and extractors.

**Description:** Bump both package versions, align `purrfiles-extract`'s `@noodlestan/purrfiles-entities` pin to `0.0.3`, write CHANGELOG entries, and sync `package-lock.json`. Do not publish: publishing pauses for the user before the art-md plan executes.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/release-purrfiles-packages.md`

**Changes:**

- `$ENTITIES/package.json`: version `0.0.2` → `0.0.3`; `$ENTITIES/CHANGELOG.md`: add `## 0.0.3` entry.
- `$EXTRACT/package.json`: version `0.0.3` → `0.0.4`; `@noodlestan/purrfiles-entities` pin `0.0.2` → `0.0.3`; `$EXTRACT/CHANGELOG.md`: add `## 0.0.4` entry.
- Run `npm install` at `$PURRFILES/` after each manifest bump and commit the updated `$PURRFILES/package-lock.json`.

**Dependencies:**

- Iteration `update-entities-model`.
- Iteration `wire-module-constants`.
- Iteration `add-package-constants-extractor`.

#### Commits:

| ID                           | Repository / Checkout / Branch    | Policy   | Hash      | Status      |
| ---------------------------- | --------------------------------- | -------- | --------- | ----------- |
| `release-purrfiles-entities` | Purrfiles / `$PURRFILES` / `main` | `NOPUSH` | `b5d48d0` | `COMMITTED` |
| `release-purrfiles-extract`  | Purrfiles / `$PURRFILES` / `main` | `NOPUSH` | `e6bcb20` | `COMMITTED` |

##### Commit: `release-purrfiles-entities`

**Repository:** Purrfiles

**Message:**

```text
release(purrfiles-entities): 0.0.3.

- Add Package entity kind and package constants meta queries.
- Add constants helpers and ModuleEntityData.constants.
```

##### Commit: `release-purrfiles-extract`

**Repository:** Purrfiles

**Message:**

```text
release(purrfiles-extract): 0.0.4.

- Pin @noodlestan/purrfiles-entities@0.0.3.
- Extract module constants and package-root constants.
```

## Work

### Next

Delegate Iteration: Update Entities Model (`update-entities-model`) once the purrception plan's `0.2.0` releases are published. Publish pause after the release iteration, before the art-md plan pins the new purrfiles packages.

### Blockers

- `@purrception/lang-ts@0.2.0` and `@purrception/lang-ts-extract@0.2.0` must be published (purrception plan `release-purrception-packages`, publish pause) before this plan can execute.
- Contract types at `constructs/src/constructs/types.ts` remain unextracted (second half of audit correction 6) — out of scope here, tracked as a follow-up.

---

## Operating Instructions

### Writing Commit Message

**Purpose:** Write standardized message according to context conventions.

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the commit message following the rules defined there.

### Setting Up

**Purpose:** Prepare the execution environment.

**Instructions:** (From `$WORKSPACE/_guide.md`)

Run from the `$WORKSPACE` root:

```bash
npm ci # to install workspace dependencies.
```

**Instructions:** (From `$PURRFILES/_guide.md`)

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Verifying Step

**Purpose:** Confirms that a step is correct before continuing.

**Instructions:** (From `$PURRFILES/_guide.md`)

From each package directory (`$ENTITIES/` or `$EXTRACT/`):

```bash
npm run lint:fix # to fix formatting issues automatically
npm run lint # to report other issues (prettier, eslint, tsc --noEmit)
npm run test:ci # to run the package's tests with coverage thresholds
npm run build # to produce a full build
npm run ci # to lint, build, and test with coverage
```

### Verifying Completion

**Purpose:** Confirms that the work item has been completed and satisfies its intended outcome.

**Instructions:** (From `$PURRFILES/_guide.md`)

Runs automatically on pre-commit hook (from the repository root `$PURRFILES/`):

```bash
npm run ci # lint, then every package's ci
npm run peer:check # enforces Noodlestan commons conventions
```

---

## Coordination

### Not In Scope

- **Art MD extraction scripts, meta regeneration, and republishing** — owned by `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md`. The consumer `extract.ts` scripts must add `createPackageEntityExtractor()` to their composition when they consume this release; that wiring is not done here.
- **Website rendering, astro-docs `ConstantsSection`, and D3 package-index sections** — owned by the artificials-web and noodlestan-web plans.
- **Construct part constants** — `construct` entity parts keep extracting only functions and types; a part's `constants.ts` is not wired in this plan (no audit gap requires it).
- **Package-level contract types (`constructs/src/constructs/types.ts`)** — D3 also names contract types as package-index sections; `src/constructs/types.ts` is neither a module nor a construct part and is not extracted here. The `package` entity's `symbols.declared` is ready to carry them once a package-level types source is defined.
- **Publishing releases** — the release iteration prepares `0.0.3`/`0.0.4` and the user publishes (publish pause).

### Evidence

- **`getEntityTypes` excludes interfaces today** — `$ENTITIES/src/entities/helpers/getEntityTypes.ts` line 9 filters `Object.values(entity.symbols.declared).filter(isTypeDeclaration)`; `isTypeDeclaration` in `@purrception/lang-ts@0.1.1` checks only `dec.kind === 'type'`, so interface declarations (`kind: 'interface'`) are invisible even when their meta has descriptions. Audit Round 1 L3: 5 `interface` symbols (`ArtCodec`, `ParseResult`, `SerializeResult`, `ArtContentSource`, `ArtDocumentSource`) are absent from type sections entirely.
- **`constants.ts` already routes through the module functions bucket** — `$EXTRACT/src/utils/helpers/findModuleSourceFiles.ts` excludes only `index` and `types` stems and documents "any other source file is a symbol source, including `constants.ts`"; `resolvers.test.ts` and `Module/private/fileResolver.test.ts` assert `constants.ts` lands in `functions`. `Module/private/entityExtractor.ts` calls only `program.extractFunctions(files.functions)` and `program.extractTypes(files.types)`, and `getProgramFunctions` accepts only function declarations and arrow/function variable statements — so a module's `constants.ts` is read but its constants are dropped. Audit Round 3: `BLOCK_TYPES` (`parser/src/mdast/constants.ts`) is missing from meta and `{@link mdast#BLOCK_TYPES}` is a dead anchor.
- **Package-root registries are outside every module** — `$EXTRACT/src/entities/Module/private/entityMatcher.ts` returns `undefined` when `ctx.dirMeta.relative` is empty (root dir test in `Module/private/entityMatcher.test.ts`). `@art-md/constructs`' registries live in `src/constants.ts` (`FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, `CONSTRUCT_SERIALIZERS`) and are claimed by no entity. Audit correction 6 + decided D3: registries and contract types are package-index sections.
- **Typed arrow consts and interfaces reach purrfiles through `ProgramAPI`** — `Module/private/entityExtractor.ts` calls `program.extractFunctions(files.functions)` and `program.extractTypes(files.types)`, so the purrception JSDoc fixes flow into module and construct entity `symbols.declared` once the `0.2.0` packages are pinned.
- **purrfiles pins registry copies** — `checkouts/purrfiles/node_modules/@purrception/{lang-ts,lang-ts-extract}` are installed registry copies (not workspace symlinks), currently `0.1.1`; both `package.json` pins must be bumped and `npm install` run after publish.

### Findings

- `ModuleEntityData` has `functions: string[]` but no `constants` array; consumers reading meta without walking `symbols.declared` need the names list mirroring `functions`. Adding it is additive.
- `PackageEntityFiles` only needs `constants?: string`; the root directory itself is passed to every extractor by `processDirectory` (`processRootDir` calls `processDirectory(ctx, ctx.rootDir)`), so a directory extractor can match `relative === ''` without changing `@purrception/source-fs`.
- `getFileJsDoc` returns the first JSDoc node anywhere in a file (`getFirstJsDocNode` recurses); extracting package entity docs from `constants.ts` would wrongly capture the first constant's JSDoc, so the package entity does not extract `docs` from the constants file.
- `getPackageNames()` derives from entity packages; adding a `package` entity does not change `getPackageModuleNames` / `getPackageConstructNames` (they filter by `type`) nor website routes (only `module` and `construct` kinds produce pages).
- `no-comply`'s `libs/meta` also consumes `isTypeDeclaration` from `@purrception/lang-ts`; its behaviour will change when it pins `0.2.0` (downstream, out of scope).

### Decisions

- **Package-level constants slot (D3 sub-decision): Option (i) — package-level constants entity.** Decided in favour of extracting package-root `constants.ts` into a meta slot rather than deferring registries.
  - **Why the slot is required:** Plan: Non-Module Entities D3 ("Cross-cutting public files in a constructs package") decided that registries (`src/constants.ts`) and contract types (`src/constructs/types.ts`) render as sections on the package index rather than as module pages. Registries sit at the package root, outside any module directory: the module extractor's matcher rejects the root (`relative === ''`), so no module entity can ever expose them, and module-only extraction (option ii) would leave D3's registries permanently absent.
  - **Why not defer (option ii):** D3 is already decided, not pending, and audit correction 6 is exactly this gap. Deferring would leave the website plan unable to build the package-index sections and force a second purrfiles release, art-md meta regeneration, and website pin cycle for the same files.
  - **Shape:** an entity of `type: 'package'`, `name: 'constants'` (`PACKAGE_CONSTANTS_ENTITY_NAME`), carrying `constants: string[]` plus `symbols.declared` (the `ConstantDeclaration` records) and `package`/`path`. The meta file shape stays `{ entities: [...] }`, so `fetch-meta.mjs` concatenation, the Astro content schema, `createMetaService` indexing/duplicate checks, and link resolution keep working with only additive type changes.
  - **Access:** `packageHasConstants(pkg)` and `getPackageConstantsMaybe(pkg)` on the meta service, and `getEntityConstants(entity)` to read the declarations. `ENTITY_TYPES` gains `'package'` so two-segment link expressions can name the type.
  - **Boundary:** only package-root `constants.ts` is extracted now. Contract types remain a recorded follow-up; the entity's `symbols.declared` can carry them when a package-level types source is defined.
- **Module constants are modelled as `ModuleEntityData.constants: string[]` plus `symbols.declared`** — mirrors `functions: string[]` and keeps `symbols.declared` as the canonical store for declarations; no new declaration kind beyond `constant` (owned by purrception).
- **No module file-resolver change** — `findModuleSourceFiles` already includes `constants.ts` in the functions bucket and is asserted by existing tests; the module extractor simply also calls `program.extractConstants(files.functions)` on the same file list.
- **Package extractor is a separate factory (`createPackageEntityExtractor`)** — composed by consumer `extract.ts` scripts rather than folded into `createModuleEntityExtractor`, matching the `construct` extractor's composition model and keeping the generic module extractor unchanged for packages without root constants.
- **Extract `uniqueDeclarations` to `utils/helpers`** — three extractors need it; follows the shared-helper convention and avoids a third copy.

### Knowledge to Update

- `$ENTITIES/CHANGELOG.md` and `$EXTRACT/CHANGELOG.md` — release entries for `0.0.3` and `0.0.4` (done by the release iteration).

### Follow Ups

- **Contract types at `src/constructs/types.ts`** — audit correction 6's second half: `Construct`, `ConstructParserFactory`, `ConstructSerializerFactory`, `BlockConstructMap`, `InlineConstructMap` are still extracted by no entity. Define a package-level types source/extractor and render them as package-index sections.
- **Art MD extract scripts must compose `createPackageEntityExtractor()`** — owned by `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md` when it bumps `@noodlestan/purrfiles-extract` to `0.0.4`; otherwise no `package` entity appears in meta.
- **Construct part constants** — if a construct part declares `constants.ts`, it is still ignored; add when a real need appears.
- **Vendor a fixture for `createModuleEntityExtractor.test.ts`** — the existing test still reaches into `$ART_MD/libs/parser/src/` (carried from Plan: Non-Module Entities); the new fixture test in this plan does not reach outside `$PURRFILES`.

### Feedback

- None.
