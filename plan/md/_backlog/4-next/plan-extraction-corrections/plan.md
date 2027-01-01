# Plan: Extraction Corrections (Art MD)

**ID:** `extraction-corrections`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Fix the stale `{@link}` token in parser source, consume the corrected extractors, regenerate all package meta, and republish the packages whose meta materially changed so the website renders complete documentation.

**Description:** Refined 2027-01-01 from the 2026-12-31 draft skeleton (Art MD three-layer docs audit, corrections 1–6 touchpoints in art-md). Cross-repo programme registered in `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Programme — Extraction Corrections"). Art-md is the consumer/producer hinge: all five libraries pin `@noodlestan/purrfiles-extract` (`0.0.1`/`0.0.2`/`0.0.3`) and parser also pins `@purrception/lang-ts-extract@0.1.1`; they are bumped to `0.0.4` and `0.2.0`, the `constructs` extract script composes `createPackageEntityExtractor()` for its package-root registries, all five `dist/meta.json` files are regenerated, and a baseline diff classifies material changes. Material changes are expected in `@art-md/primitives` (5 interface descriptions), `@art-md/constructs` (4 typed-arrow parser factory descriptions + package-level constants entity) and `@art-md/parser` (`mdast#BLOCK_TYPES` constant + qualified `parser/context#ParseContext` links); `@art-md/serializer` and `@art-md/codec` only gain the additive empty `constants: []` module field and are not republished. The three changed packages release as `0.0.11`, `0.0.12`, and `0.0.11`; the user publishes after the release iterations. Tracked by `milestone-art-constructs`.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

This section lists the path variables used throughout the Plan file and its downstream work items. All file references in the Plan and downstream work items MUST use these variables — never bare filesystem paths.

| Variable                    | Resolved Path                                                  | Purpose                                                               |
| --------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------- |
| `$WORKSPACE`                | Current working directory                                      | Workspace root directory.                                             |
| `$ART_MD`                   | `$WORKSPACE/checkouts/art-md`                                  | Art MD monorepo checkout where extraction and releases run.           |
| `$ART_MD_PLANNING`          | `$WORKSPACE/checkouts/artificials/plan/md`                     | Planning package holding this plan.                                   |
| `$ARTIFICIALS_WEB_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/artificials-web`        | Audit and milestone home.                                             |
| `$PLAN`                     | `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections` | This plan and its instructions.                                       |
| `$BASELINE`                 | `$WORKSPACE/temp/art-md-meta-baseline`                         | Gitignored scratch directory holding pre-regeneration meta snapshots. |
| `$DOMAINS`                  | `$WORKSPACE/.agents/domains`                                   | Agent domains (plans, work, commits, operations, ...).                |

## Summary

Fix the four stale `{@link @art-md/primitives:context#…}` links in `@art-md/parser` source to the qualified module `@art-md/primitives:parser/context#…`, bump all five libraries to `@noodlestan/purrfiles-extract@0.0.4` (and parser to `@purrception/lang-ts-extract@0.2.0`), compose `createPackageEntityExtractor()` in `libs/constructs/scripts/extract.ts`, regenerate all five `dist/meta.json` files, prove by baseline diff which packages materially changed, and release only those three packages with `package.json` + `CHANGELOG` in each `release(<scope>)` commit followed by a separate `package-lock.json` commit, then pause for the user's `npm publish`.

## Context

This section describes the upstream sources, guides, knowledge, required skills, and mandatory reading that define and support the Plan.

### Upstream Work

| Kind        | Path                                                                                                           | Role                                                                                                                                                           |
| ----------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Parking Lot | `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Programme — Extraction Corrections")                    | Cross-repo tracker, dependency order, and publish pauses.                                                                                                      |
| Audit       | `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/non-module-entities__audit-art-md-docs.md` | Corrections 1–6; evidence for "done" here.                                                                                                                     |
| Plan        | `$WORKSPACE/checkouts/purrception/_backlog/4-next/plan-extraction-corrections/plan.md`                         | Predecessor: `isTypeDeclaration` widened, `isTypeAliasDeclaration`, JSDoc plumbing, `constant` kind/extraction; releases `0.2.0`.                              |
| Plan        | `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections/plan.md`                               | Predecessor: purrfiles entities/extract wiring, module `constants`, package constants slot; releases `purrfiles-entities@0.0.3` and `purrfiles-extract@0.0.4`. |
| Plan        | `$WORKSPACE/checkouts/noodlestan-web/_backlog/3-now/plan-astro-docs-constants-section/plan.md`                 | Parallel: `@noodlestan/astro-docs@0.0.2` with `ConstantsSection`.                                                                                              |
| Plan        | `$WORKSPACE/checkouts/purrtrait/_backlog/6-plan/plan-code-renderer-constant-declarations/plan.md`              | Parallel: `constant` serialization in `@purrtrait/lang-ts@0.0.13` / `@purrtrait/astro-components@0.0.2`.                                                       |
| Plan        | `$WORKSPACE/checkouts/artificials/plan/artificials-web/_backlog/4-next/plan-extraction-corrections/plan.md`    | Downstream website consumer of the published meta.                                                                                                             |
| Milestone   | `$ART_MD_PLANNING/_roadmap/6-plan/milestone-art-constructs/milestone.md`                                       | Tracks this plan.                                                                                                                                              |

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

::READ `$WORKSPACE/_guide.md` (Guide) — Defines workspace operations, commit conventions, and verification. Relevant for Setting Up, Writing Commit Message, Verifying Completion.
::READ `$ART_MD/_guide.md` (Guide) — Defines Art MD setup, extraction, and verification. Relevant for Setting Up, Verifying Step, Verifying Completion.
::READ `$WORKSPACE/knowledge/conventions/writing-commit-message.art` (Conventions) — Allowed commit types, scopes, and message format. Relevant for commit steps.
::READ `$ART_MD/libs/parser/src/parse/parse.ts` (Source) — The two public stale `{@link @art-md/primitives:context#ParseContext}` tokens (lines 12 and 31).
::READ `$ART_MD/libs/parser/src/private/createDocumentVisitContext.ts` (Source) — Private stale `ParseContext` link (line 15).
::READ `$ART_MD/libs/parser/src/private/types.ts` (Source) — Private stale `ParserVisitContext` link (line 7).
::READ `$ART_MD/libs/primitives/scripts/extract.ts` (Source) — Module extractor composition (pattern shared by the five libraries).
::READ `$ART_MD/libs/constructs/scripts/extract.ts` (Source) — Construct + module extractors; receives `createPackageEntityExtractor()`.
::READ `$ART_MD/libs/constructs/src/constants.ts` (Source) — Package-root registries `FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, `CONSTRUCT_SERIALIZERS`.
::READ `$ART_MD/libs/parser/src/mdast/constants.ts` (Source) — Module-level `BLOCK_TYPES` constant.
::READ `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections/plan.md` (Plan) — The `createPackageEntityExtractor()` and `constants` contract consumed here.

## Scope

This section describes the working scope coordinated by the Plan.

Fix the source link tokens, update extraction toolchain pins and extraction composition, regenerate the meta of all five Art MD libraries, classify material changes, and release the three changed packages. Website rendering is owned by the artificials-web plan.

### (Scope) Repository: Art MD

**Record:** `$ART_MD/_records/repository.art`

**Role:** Owns the five publishable libraries and their `dist/meta.json` extraction scripts and release artifacts.

**Changes:**

- Fix `{@link @art-md/primitives:context#ParseContext}` → `{@link @art-md/primitives:parser/context#ParseContext}` in `libs/parser/src/parse/parse.ts` (public occurrences), and the matching `:context#` links in `libs/parser/src/private/createDocumentVisitContext.ts` and `libs/parser/src/private/types.ts` (hygiene; `private/` is ignored by extraction). The package prefix stays because `ParseContext` and `ParserVisitContext` live in `@art-md/primitives` module `parser/context`; the resolver must resolve the qualified module name, not a basename fallback.
- Bump `@noodlestan/purrfiles-extract` to `0.0.4` in all five libraries' `devDependencies`; bump `@purrception/lang-ts-extract` to `0.2.0` in `libs/parser/package.json`; sync `package-lock.json`.
- Compose `createPackageEntityExtractor()` in `libs/constructs/scripts/extract.ts` (the only library with a package-root `src/constants.ts`).
- Regenerate `dist/meta.json` for all five libraries and diff each against a pre-regeneration baseline to determine which packages materially changed.
- Release `@art-md/primitives@0.0.11`, `@art-md/constructs@0.0.12`, and `@art-md/parser@0.0.11`; do not bump or republish `@art-md/serializer@0.0.9` or `@art-md/codec@0.0.8`.
- Verification pass: re-run the audit's L1↔L2 comparison for the three changed packages and record evidence.

### Out of Scope

- **Interface→`type` conversion / conventions rework** — sequenced follow-up plan in md planning after this programme.
- **Website rendering and D3 package-index sections** — owned by `$WORKSPACE/checkouts/artificials/plan/artificials-web/_backlog/4-next/plan-extraction-corrections/plan.md`.
- **Contract types (`libs/constructs/src/constructs/types.ts`)** — remain unextracted; recorded as a purrfiles follow-up.
- **Re-targeting internal `@art-md/*` runtime dependency pins** — no runtime code changes in these libraries; existing pins stay as they are.
- **Publishing** — the release iteration prepares the three packages; the user runs `npm publish`.

## Execution Context

Execution occurs from `$WORKSPACE/`; all package work is performed in the Art MD checkout `$ART_MD` on branch `main`, under `libs/primitives/`, `libs/constructs/`, `libs/parser/`, `libs/serializer/`, and `libs/codec/`. Current versions and pins: `@art-md/primitives@0.0.10` (`@noodlestan/purrfiles-extract@0.0.3`), `@art-md/constructs@0.0.11` (`@noodlestan/purrfiles-extract@0.0.2`), `@art-md/parser@0.0.10` (`@noodlestan/purrfiles-extract@0.0.1`, `@purrception/lang-ts-extract@0.1.1`), `@art-md/serializer@0.0.9` (`@noodlestan/purrfiles-extract@0.0.1`), `@art-md/codec@0.0.8` (`@noodlestan/purrfiles-extract@0.0.1`). All five libraries define `npm run extract` writing `dist/meta.json` (`dist` is gitignored); only `libs/parser` defines `prepack: npm run extract`. Publishing the prepared releases is a user stop point before the website plan executes.

---

## Items:

| Iteration / Instructions                                                       | Status |
| ------------------------------------------------------------------------------ | ------ |
| Iteration: Fix Stale Context Links `./instructions/fix-stale-context-links.md` | `DONE` |
| Iteration: Regenerate Package Meta `./instructions/regenerate-package-meta.md` | `DONE` |
| Iteration: Release Art MD Packages `./instructions/release-art-md-packages.md` | `DONE` |

### Iteration: Fix Stale Context Links

**Id:** `fix-stale-context-links`

**Status:** `READY`

**Purpose:** Every `{@link @art-md/primitives:…}` token pointing at the old bare `context` module names the qualified `parser/context` module instead, so the parser's public `parse` description resolves its `ParseContext` link.

**Description:** In `libs/parser/src/parse/parse.ts` replace both public occurrences of `{@link @art-md/primitives:context#ParseContext}` with `{@link @art-md/primitives:parser/context#ParseContext}`. In the same pass fix the private hygiene occurrences: `{@link @art-md/primitives:context#ParseContext}` in `libs/parser/src/private/createDocumentVisitContext.ts` and `{@link @art-md/primitives:context#ParserVisitContext}` in `libs/parser/src/private/types.ts`, both to `@art-md/primitives:parser/context#…`. No resolver change: the qualified module name resolves through the existing `[pkg:]name` expression parser; a basename fallback is explicitly rejected.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/fix-stale-context-links.md`

**Changes:**

- Update `$ART_MD/libs/parser/src/parse/parse.ts`: two occurrences of `{@link @art-md/primitives:context#ParseContext}` → `{@link @art-md/primitives:parser/context#ParseContext}`.
- Update `$ART_MD/libs/parser/src/private/createDocumentVisitContext.ts`: `{@link @art-md/primitives:context#ParseContext}` → `{@link @art-md/primitives:parser/context#ParseContext}`.
- Update `$ART_MD/libs/parser/src/private/types.ts`: `{@link @art-md/primitives:context#ParserVisitContext}` → `{@link @art-md/primitives:parser/context#ParserVisitContext}`.

**Dependencies:**

- None.

#### Commits:

| ID                        | Repository / Checkout / Branch | Policy   | Hash      | Status      |
| ------------------------- | ------------------------------ | -------- | --------- | ----------- |
| `fix-stale-context-links` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `d9aa024` | `COMMITTED` |

##### Commit: `fix-stale-context-links`

**Repository:** Art MD

**Message:**

```text
fix(parser): Qualify parser/context in ParseContext links.

- Point ParseContext and ParserVisitContext links at @art-md/primitives:parser/context.
```

### Iteration: Regenerate Package Meta

**Id:** `regenerate-package-meta`

**Status:** `READY`

**Purpose:** All five libraries extract against the corrected purrfiles/purrception releases, `constructs` extracts its package-root registries, and a baseline diff proves which packages materially changed before any version bump.

**Description:** Bump `@noodlestan/purrfiles-extract` to `0.0.4` in all five `package.json` files and `@purrception/lang-ts-extract` to `0.2.0` in parser, sync the lockfile, add `createPackageEntityExtractor()` to `libs/constructs/scripts/extract.ts`, regenerate all five `dist/meta.json` files, and diff each against the pre-regeneration baseline. The classification is expected to be: primitives (5 interface descriptions), constructs (4 typed-arrow parser factory descriptions + `package`/`constants` entity), parser (`mdast.BLOCK_TYPES` constant + corrected `parse` description) are material; serializer and codec gain only the additive empty `constants: []` field on module entities and are not material. No version bump in this iteration.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/regenerate-package-meta.md`

**Changes:**

- `$ART_MD/libs/{primitives,constructs,parser,serializer,codec}/package.json`: `@noodlestan/purrfiles-extract` → `0.0.4`.
- `$ART_MD/libs/parser/package.json`: `@purrception/lang-ts-extract` `0.1.1` → `0.2.0`.
- `$ART_MD/libs/constructs/scripts/extract.ts`: import `createPackageEntityExtractor` and add it to the `extractors` array.
- Run `npm install` at `$ART_MD/` and commit the updated `$ART_MD/package-lock.json`.
- Regenerate `$ART_MD/libs/*/dist/meta.json` with `npm run extract`; capture and record the per-package diff against the baseline.

**Dependencies:**

- Iteration `fix-stale-context-links`.
- Plan: Extraction Corrections (Purrception) — `@purrception/lang-ts-extract@0.2.0` published.
- Plan: Extraction Corrections (Purrfiles) — `@noodlestan/purrfiles-extract@0.0.4` published.

#### Commits:

| ID                        | Repository / Checkout / Branch | Policy   | Hash      | Status      |
| ------------------------- | ------------------------------ | -------- | --------- | ----------- |
| `regenerate-package-meta` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `16f9369` | `COMMITTED` |

##### Commit: `regenerate-package-meta`

**Repository:** Art MD

**Message:**

```text
build(art-md): Bump purrfiles-extract to 0.0.4 and compose package extractor.

- Pin @purrception/lang-ts-extract@0.2.0 in parser and regenerate all meta.
```

### Iteration: Release Art MD Packages

**Id:** `release-art-md-packages`

**Status:** `READY`

**Purpose:** Release the three packages whose meta materially changed so the Art MD Website can fetch the corrected `dist/meta.json` files from the npm CDN.

**Description:** Bump `@art-md/primitives` `0.0.10` → `0.0.11`, `@art-md/constructs` `0.0.11` → `0.0.12`, and `@art-md/parser` `0.0.10` → `0.0.11`, with CHANGELOG entries. For each package, create a `release(<scope>): x.x.x.` commit containing only that package's `package.json` and `CHANGELOG.md`, then a separate commit updating `package-lock.json`; stop at the publish pause for the user to run `npm publish`. Do not bump or republish `@art-md/serializer` or `@art-md/codec`.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/release-art-md-packages.md`

**Changes:**

- `$ART_MD/libs/primitives/package.json`: version `0.0.10` → `0.0.11`; `$ART_MD/libs/primitives/CHANGELOG.md`: add `## 0.0.11`.
- `$ART_MD/libs/constructs/package.json`: version `0.0.11` → `0.0.12`; `$ART_MD/libs/constructs/CHANGELOG.md`: add `## 0.0.12`.
- `$ART_MD/libs/parser/package.json`: version `0.0.10` → `0.0.11`; `$ART_MD/libs/parser/CHANGELOG.md`: add `## 0.0.11`.
- Per package: `npm install` at `$ART_MD/`, commit `release(<scope>): x.x.x.` with only `package.json` + `CHANGELOG.md`, then commit `package-lock.json` separately.

**Dependencies:**

- Iteration `regenerate-package-meta`.

#### Commits:

| ID                           | Repository / Checkout / Branch | Policy   | Hash      | Status      |
| ---------------------------- | ------------------------------ | -------- | --------- | ----------- |
| `release-primitives`         | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `9c57180` | `COMMITTED` |
| `update-lockfile-primitives` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `964d788` | `COMMITTED` |
| `release-constructs`         | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `b5759b6` | `COMMITTED` |
| `update-lockfile-constructs` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `964d788` | `COMMITTED` |
| `release-parser`             | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `d108bc6` | `COMMITTED` |
| `update-lockfile-parser`     | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `964d788` | `COMMITTED` |

##### Commit: `release-primitives`

**Repository:** Art MD

**Message:**

```text
release(primitives): 0.0.11.

- Capture interface descriptions in dist/meta.json.
```

##### Commit: `update-lockfile-primitives`

**Repository:** Art MD

**Message:**

```text
chore(art-md): Update package-lock.json for primitives 0.0.11.
```

##### Commit: `release-constructs`

**Repository:** Art MD

**Message:**

```text
release(constructs): 0.0.12.

- Capture parser factory descriptions and package constants in dist/meta.json.
```

##### Commit: `update-lockfile-constructs`

**Repository:** Art MD

**Message:**

```text
chore(art-md): Update package-lock.json for constructs 0.0.12.
```

##### Commit: `release-parser`

**Repository:** Art MD

**Message:**

```text
release(parser): 0.0.11.

- Capture the mdast BLOCK_TYPES constant and qualify ParseContext links.
```

##### Commit: `update-lockfile-parser`

**Repository:** Art MD

**Message:**

```text
chore(art-md): Update package-lock.json for parser 0.0.11.
```

## Work

### Next

Delegate Iteration: Fix Stale Context Links (`fix-stale-context-links`), then Iteration: Regenerate Package Meta (`regenerate-package-meta`) once `@noodlestan/purrfiles-extract@0.0.4` and `@purrception/lang-ts-extract@0.2.0` are published. Delegate Iteration: Release Art MD Packages (`release-art-md-packages`) and pause for the user to run `npm publish` in `$ART_MD/libs/primitives`, `$ART_MD/libs/constructs`, and `$ART_MD/libs/parser` before the website plan executes.

### Blockers

- **`@noodlestan/purrfiles-extract@0.0.4` and `@purrception/lang-ts-extract@0.2.0`** must be published (purrfiles and purrception release publish pauses) before the regeneration iteration's pin bump can resolve.
- **`@art-md/primitives@0.0.11`, `@art-md/constructs@0.0.12`, and `@art-md/parser@0.0.11`** must be published by the user after the release iteration before the website plan can pin their meta.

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

**Instructions:** (From `$ART_MD/_guide.md`)

Run from the `$ART_MD` root:

```bash
npm ci # to install dependencies.
```

### Verifying Step

**Purpose:** Confirms that a step is correct before continuing.

**Instructions:** (From `$ART_MD/_guide.md`)

From the repository root (`$ART_MD/`):

```bash
npm run extract # runs turbo run extract: regenerates libs/*/dist/meta.json
npm run lint:fix # auto-fix formatting
npm run lint # prettier check
npm run ci # lint, test, build, and extract
npm run peer:check # enforces Noodlestan commons conventions
```

From a package directory (`$ART_MD/libs/<pkg>/`):

```bash
npm run lint:fix # to fix formatting issues automatically
npm run lint # to report other issues (prettier, eslint, tsc --noEmit)
npm run test # to run the package's tests
npm run build # to produce a full build
npm run extract # to regenerate that package's dist/meta.json
npm run ci # build, lint, and test
```

### Verifying Completion

**Purpose:** Confirms that the work item has been completed and satisfies its intended outcome.

**Instructions:** (From `$ART_MD/_guide.md`)

Runs automatically on pre-commit hook (from the repository root `$ART_MD/`):

```bash
npm run ci # lint, test and build (turbo ci depends on extract)
npm run peer:check # enforces Noodlestan commons conventions
```

---

## Coordination

### Not In Scope

- **Website rendering and D3 package-index sections** — owned by `$WORKSPACE/checkouts/artificials/plan/artificials-web/_backlog/4-next/plan-extraction-corrections/plan.md`.
- **Interface→`type` conversion and conventions rework** — sequenced follow-up plan in md planning after this programme.
- **Contract types at `libs/constructs/src/constructs/types.ts`** — remain unextracted until a purrfiles package-level types source exists (recorded follow-up in the purrfiles plan).
- **Publishing** — the user runs `npm publish` from each released package directory; the execution sub-agents stop at the publish pause.

### Evidence

- **Stale tokens** — `$ART_MD/libs/parser/src/parse/parse.ts` lines 12 and 31 contain `{@link @art-md/primitives:context#ParseContext}`; `$ART_MD/libs/parser/src/private/createDocumentVisitContext.ts` line 15 contains the same; `$ART_MD/libs/parser/src/private/types.ts` line 7 contains `{@link @art-md/primitives:context#ParserVisitContext}`. The only `context` module in `@art-md/primitives` is now `src/parser/context` (entity name `parser/context`); `@art-md/parser` has no `context` module (its modules are `buildDocument`, `config`, `mdast`, `parse`).
- **Resolver contract** — `$WORKSPACE/checkouts/purrfiles/libs/purrfiles-entities/src/private/resolveEntityExpressionParts.ts` splits `[pkg:][type:]name`; `@art-md/primitives:parser/context` has two segments and the first is not an entity type, so it resolves to `{ pkg: '@art-md/primitives', name: 'parser/context' }`, matching the entity in `@art-md/primitives`.
- **Current versions and pins** — `libs/primitives/package.json` `0.0.10` (purrfiles-extract `0.0.3`), `libs/constructs/package.json` `0.0.11` (`0.0.2`), `libs/parser/package.json` `0.0.10` (`0.0.1`, purrception/lang-ts-extract `0.1.1`), `libs/serializer/package.json` `0.0.9` (`0.0.1`), `libs/codec/package.json` `0.0.8` (`0.0.1`). Registry `npm view` reports the same five as the current published versions.
- **Root constants** — `find $ART_MD/libs -path '*/src/*' -name 'constants.ts'` (excluding tests/node_modules) returns only `libs/constructs/src/constants.ts` (package root), `libs/constructs/src/private/fields/constants.ts` (ignored: `private`), and `libs/parser/src/mdast/constants.ts` (module-level `BLOCK_TYPES`, claimed by the module extractor). Only constructs needs `createPackageEntityExtractor()`.
- **Interfaces in source** — primitives has 5 interfaces: `ArtCodec` (`src/codec/types.ts:18`), `ParseResult` (`src/parser/types.ts:46`), `SerializeResult` (`src/serializer/types.ts:4`), `ArtContentSource` (`src/source/types.ts:4`), `ArtDocumentSource` (`src/source/types.ts:13`). Constructs has 2 contract-type interfaces in `src/constructs/types.ts` (`BlockConstructMap:18`, `InlineConstructMap:30`) which stay unextracted. Serializer and codec have none.
- **Typed arrow consts** — constructs has exactly 4: `createFieldBlockParser:9`, `createFieldInlineParser:9`, `createNaturalBlockParser:6`, `createSectionBlockParser:9`.
- **Current meta state** — `libs/primitives/dist/meta.json` has 9 module entities and 5 `interface` declarations without `node.description`; `libs/constructs/dist/meta.json` has 8 entities (7 construct + module `helpers`) and the 4 parser factories have no description, with no `package` entity; `libs/parser/dist/meta.json` has 4 module entities and `mdast` declares only `isBlockType` (no `BLOCK_TYPES`); `libs/serializer/dist/meta.json` has 3 module entities; `libs/codec/dist/meta.json` has 1 module entity.
- **Additive `constants` field** — the purrfiles plan's module extractor always writes `constants: constants.map(constant => constant.name)`, so every module entity in every regenerated meta gains a `constants` array. Only parser's `mdast` module has a non-empty one (`['BLOCK_TYPES']`); the constructs root constants land on the `package` entity named `constants`.
- **Extraction invocation** — `turbo.json` defines `extract` (`cache: false`, outputs `dist/meta.json`) and `ci` depends on `extract`; `lefthook.yml` runs `npm run clean`, `npm run peer:check`, and `npm run ci` on pre-commit, so each Art MD commit rebuilds and regenerates `dist/meta.json` from installed pin versions. `dist` is gitignored.
- **Parser `prepack`** — only `libs/parser/package.json` defines `"prepack": "npm run extract"`; the other four packages rely on the local regenerated `dist/meta.json` existing when the user runs `npm publish`.

### Findings

- **All five meta files change byte-wise, only three materially.** Because `ModuleEntityData.constants` is always emitted, serializer and codec module entities gain `"constants": []`; this changes no rendered documentation and is classified as non-material. Primitives, constructs, and parser have render-affecting changes and are the only packages that need a version bump and republish.
- **The package extractor is a constructs-only composition today.** Only `libs/constructs/src/constants.ts` exists at a package root; `libs/parser/src/mdast/constants.ts` is module-level and already arrives through the module extractor's functions bucket.
- **The parser source fix is meta-visible only in the public `parse` description.** `private/` is ignored by extraction, so the two private fixes are hygiene and do not change meta.
- **Internal `@art-md/*` dependency pins are not re-targeted.** No runtime TypeScript code changes in this plan (only JSDoc comments, devDependencies, extract scripts, versions, and gitignored meta); constructs/parser/serializer/codec keep their existing `@art-md/primitives` and `@art-md/constructs` pins.
- **`prepack` freshness is incomplete.** Parser regenerates meta on pack, but primitives, constructs, serializer, and codec do not; execution must run `npm run extract` (or rely on the pre-commit hook) before the user publishes. Recorded as a follow-up.

### Decisions

- **Source of the `ParseContext` link is `@art-md/primitives:parser/context#ParseContext`** — the package prefix is kept because the symbol lives in `@art-md/primitives`, and the module is the qualified `parser/context`. A resolver basename fallback is explicitly rejected.
- **Bump `@noodlestan/purrfiles-extract` to `0.0.4` in all five libraries** — regeneration runs across all five to prove the classification; all five extraction scripts must use the same extractor release. Parser's direct `@purrception/lang-ts-extract` devDependency is aligned to `0.2.0`.
- **Compose `createPackageEntityExtractor()` only in `libs/constructs/scripts/extract.ts`** — it is the only package with a package-root `src/constants.ts`; the matcher/resolver would produce no entity in the other four.
- **Material-change criterion** — a package's regenerated meta is material if it changes anything rendered by the docs site (entities, declarations, kinds, names, descriptions, tags, function/constant lists, package entities). Additive empty `constants: []` arrays on module entities with no constants are non-material.
- **Release only `@art-md/primitives@0.0.11`, `@art-md/constructs@0.0.12`, and `@art-md/parser@0.0.11`** — 0.x patch bumps matching the repository's release history; serializer (`0.0.9`) and codec (`0.0.8`) are not bumped.
- **Release convention per package** — commit `release(<scope>): x.x.x.` containing ONLY `package.json` and `CHANGELOG.md`, followed by a separate commit updating `package-lock.json`; then pause for the user's `npm publish` (execution sub-agents never publish).

### Knowledge to Update

- `$ART_MD/libs/primitives/CHANGELOG.md` — `0.0.11` entry (interface descriptions in meta).
- `$ART_MD/libs/constructs/CHANGELOG.md` — `0.0.12` entry (parser factory descriptions + package constants entity).
- `$ART_MD/libs/parser/CHANGELOG.md` — `0.0.11` entry (`BLOCK_TYPES` meta constant + qualified `parser/context` links).

### Follow Ups

- **Add `prepack: npm run extract` to primitives, constructs, serializer, and codec** — currently only parser regenerates meta at pack time; a follow-up should make freshness automatic in all five packages.
- **Contract types at `libs/constructs/src/constructs/types.ts`** — remain unextracted; purrfiles follow-up.
- **Interface→`type` conversion** — sequenced follow-up plan in md planning after this programme.

### Feedback

- None.
