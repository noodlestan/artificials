# Plan: Constructs Co-Location

**ID:** `constructs-co-location`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Skill:** `write-plan`

**Purpose:** Co-locate each construct's parts in one directory per construct in `@art-md/constructs`.

**Description:** Scoped to the `@art-md/constructs` package's `src/` layout only. Today the 161 files under `src/` are split across three directories — `factories/`, `parser/`, `serializer/` — so a construct's parts (factory, parser, serializer) never live together, and shared utilities hide in per-layer topic folders (`parser/fields/`, `parser/mdast/`, `parser/tags/`, `serializer/tags/`). This plan regroups `src/` by construct: `src/constructs/{constructName}/` holding that construct's parts as `factory/`, `parser/`, and `serializer/` subdirectories, present only where the construct implements that part (not all constructs implement all three). Shared non-API code is hoisted to `src/private/{topic}/`; the one public unit that is not a construct part, `createArtDocumentFromNode`, moves to `src/helpers/`; exportable constants live in `src/constants.ts`, while internal constants such as `FIELD_TEXT_PATTERN` stay private under `src/private/fields/constants.ts`; the three `public.ts` barrels are eliminated in favour of `src/index.ts` as the sole public barrel, with module-private parts marked by placement under `private/` instead of a `public.ts` allowlist. Test helpers under `src/test/helpers/` are restructured to mirror the new layout, unit tests are updated, and the package knowledge is updated (the Layout sections of `factories.md`, `parsers.md`, and `serializers.md` removed; exported constants documented in `api.md`). Behaviour and the public export surface are preserved. This is the highest-priority constructs work: the documentation information architecture and extraction modelling for constructs are defined only after this refactor lands.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable           | Resolved Path                 | Purpose                                        |
| ------------------ | ----------------------------- | ---------------------------------------------- |
| `$WORKSPACE`       | Current working directory     | Workspace root directory.                      |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md` | Art MD implementation repository.              |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`        | Art MD planning package (this package).        |
| `$CONSTRUCTS`      | `$ART_MD/libs/constructs`     | The package whose `src/` layout is refactored. |
| `$DOMAINS`         | `$WORKSPACE/.agents/domains`  | Agent domains (plans, work, operations, ...).  |

## Summary

Regroup `@art-md/constructs` `src/` from three per-layer directories into per-construct directories with their parts co-located, hoist shared utilities to `src/private/{topic}/`, eliminate the `public.ts` barrels behind a sole `src/index.ts`, mirror the layout in test helpers and unit tests, and update the package knowledge.

## Context

### Upstream Work

| Kind      | Path                                                                         | Role                                                                                        |
| --------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Milestone | `$ART_MD_PLANNING/_roadmap/6-plan/milestone-art-constructs/milestone.md`     | Owns the constructs package; this plan is its gating first item.                            |
| Plan      | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-non-module-entities/plan.md` | Rescoped constructs extraction modelling; its docs IA stays open until this refactor lands. |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions.

### Knowledge

::READ `$ART_MD/_guide.md` (Guide) — Repository setup, verification, and conventions.
::READ `$CONSTRUCTS/_records/package.art` (Record) — Package identity, scripts, and exports.
::READ `$CONSTRUCTS/knowledge/api.md` (Knowledge) — The public API surface being preserved.
::READ `$CONSTRUCTS/knowledge/factories.md` (Knowledge) — Factory contract being regrouped.
::READ `$CONSTRUCTS/knowledge/parsers.md` (Knowledge) — Parser contract and scenarios.
::READ `$CONSTRUCTS/knowledge/serializers.md` (Knowledge) — Serializer contract.
::READ `$ART_MD/node_modules/@noodlestan/conventions-typescript/art/index.md` (Conventions) — TypeScript conventions for the moved code.
::READ `$ART_MD/node_modules/@noodlestan/conventions-package/art/index.md` (Conventions) — Package layout conventions.

## Scope

Implementation work happens in `$ART_MD`, scoped to `@art-md/constructs` `src/` (plus its `knowledge/` docs and the `package.json` exports map if a path changes). No other package changes; no behaviour change.

Target layout (part subdirectories exist only where the construct implements that part):

```
src/
  index.ts                  # sole public barrel (built in `hoist-shared-utilities`)
  constants.ts              # exported registries (built in `hoist-shared-utilities`)
  constructs/
    types.ts                # registry maps, Construct union, parser/serializer contract types
    Document/               # factory + serializer (no parser part)
    FieldBlock/             # factory + parser + serializer
    FieldInline/            # factory + parser + serializer
    NaturalBlock/           # factory + parser + serializer
    NaturalExpression/      # factory + parser + serializer
    SectionBlock/           # factory + parser + serializer
    Tag/                    # factory only (no parser/serializer parts)
  private/
    fields/                 # isFieldStrong, stripStrong, constants (FIELD_TEXT_PATTERN)
    mdast/                  # rawSlice
    tags/                   # extractTags, tagToMdast, tagsToMdast
  helpers/
    index.ts
    createArtDocumentFromNode.ts
  test/helpers/             # restructured to mirror the above (`mirror-test-helpers`)
```

### (Scope) Package: Constructs

**Record:** `$CONSTRUCTS/_records/package.art`

**Role:** Owns the construct factories, parsers, serializers, types, and test helpers being regrouped.

**Changes:**

- Move each construct's factory, parser, and serializer subtrees into `src/constructs/{constructName}/{factory,parser,serializer}/`, preserving each subtree's internal shape (including parser `private/{processor,integrator,helpers}/`).
- Merge the registry maps (`BlockConstructMap`, `InlineConstructMap`, `ConstructMap`, `BlockContent`, `InlineContent`, `Construct`) and the parser/serializer contract types into `src/constructs/types.ts`.
- Hoist shared utilities to `src/private/{fields,mdast,tags}/`; keep `FIELD_TEXT_PATTERN` private at `src/private/fields/constants.ts` (its only consumer is `isFieldStrong`); move `createArtDocumentFromNode` to `src/helpers/` as public API.
- Eliminate `src/factories/`, `src/parser/`, `src/serializer/` and their `public.ts` barrels; make `src/index.ts` the sole public barrel, preserving today's export surface (`FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, `CONSTRUCT_SERIALIZERS`, `createArtDocumentFromNode`, construct record types, and contract types) exactly; the registries are defined in `src/constants.ts` and re-exported by the barrel, and `FIELD_TEXT_PATTERN` remains private, not exported.
- Restructure `src/test/helpers/` to mirror the new layout and update unit-test imports (tests stay co-located with the units they test and move with them).
- Update package knowledge: remove the Layout sections of `factories.md`, `parsers.md`, and `serializers.md` (and the stale Layout section of `index.md`), update remaining layout path references, and document the exported constants in `api.md`.

**Dependencies:**

- None. This plan gates the rescoped extraction modelling and docs IA downstream.

## Execution Context

Executed from `$WORKSPACE/`. Implementation work happens in `$ART_MD` on branch `main`, package `@art-md/constructs`.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$ART_MD/_guide.md`)

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Verifying Step

**Instructions:** (From `$CONSTRUCTS/package.json`)

From `$CONSTRUCTS/`:

```bash
npm run ci # build, lint (prettier, eslint, tsc), and test with coverage
```

### Verifying Completion

**Instructions:** (From `$ART_MD/_guide.md`)

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci # lint, test and build
```

---

## Items:

| Iteration / Instructions                                                     | Status |
| ---------------------------------------------------------------------------- | ------ |
| Iteration: Move Construct Parts `./instructions/move-construct-parts.md`     | `DONE` |
| Iteration: Hoist Shared Utilities `./instructions/hoist-shared-utilities.md` | `DONE` |
| Iteration: Mirror Test Helpers `./instructions/mirror-test-helpers.md`       | `DONE` |
| Iteration: Update Knowledge `./instructions/update-knowledge.md`             | `DONE` |

### Iteration: Move Construct Parts

**Id:** `move-construct-parts`

**Status:** `DONE`

**Purpose:** Each construct's parts live together under `src/constructs/{constructName}/`.

**Description:** Move the factory subtree of all seven constructs, the parser subtrees of `FieldBlock`, `FieldInline`, `NaturalBlock`, `SectionBlock`, and `NaturalExpression`, and the serializer subtrees of all but `Tag` into per-construct `factory/`, `parser/`, and `serializer/` subdirectories. Merge `factories/types.ts` with the parser and serializer contract types into `src/constructs/types.ts`. Repoint the existing `factories/`, `parser/`, and `serializer/` barrels (`index.ts`, `public.ts`) at the new locations so the public surface is unchanged; the barrels are eliminated in the next iteration. Co-located unit tests move with their subtrees.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/move-construct-parts.md`

**Changes:**

- `git mv` each construct's `factory/` subtree from `src/factories/constructs/{construct}/` to `src/constructs/{construct}/factory/` (all seven constructs), keeping its `create{Construct}.ts`, `types.ts`, `index.ts`, and co-located test.
- `git mv` each construct-level `types.ts` from `src/factories/constructs/{construct}/` to `src/constructs/{construct}/types.ts` (all but `Document`, which has none).
- `git mv` parser subtrees: `src/parser/constructs/{FieldBlock,FieldInline,NaturalBlock,SectionBlock}/` to `src/constructs/{construct}/parser/`, and `src/parser/naturalExpression/` to `src/constructs/NaturalExpression/parser/`.
- `git mv` serializer subtrees: `src/serializer/constructs/{construct}/` to `src/constructs/{construct}/serializer/` (all but `Tag`).
- Rewrite each `src/constructs/{construct}/index.ts` to aggregate its parts (`factory`, plus `parser`/`serializer` where implemented) and export the construct record and factory-data types.
- Create `src/constructs/types.ts` merging `src/factories/types.ts` (registry maps and `Construct` union), `src/parser/types.ts` (parser contracts), and `src/serializer/types.ts` (serializer contracts); delete the three originals.
- Repoint imports in moved files (depth changes: factory subtrees move one level shallower; `NaturalExpression` parser moves one level deeper; the two `constructs/` swaps keep depth) and repoint the six existing barrel files (`factories/{index,public}.ts`, `parser/{index,public}.ts`, `serializer/{index,public}.ts`) at the new locations without changing what they export.

**Dependencies:**

- None.

#### Commits:

| ID                     | Repository / Checkout / Branch | Policy   | Hash      | Status      |
| ---------------------- | ------------------------------ | -------- | --------- | ----------- |
| `move-construct-parts` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `83380f8` | `COMMITTED` |

### Iteration: Hoist Shared Utilities

**Id:** `hoist-shared-utilities`

**Status:** `DONE`

**Purpose:** Shared utilities live in `src/private/{topic}/`, public helpers in `src/helpers/`, and `src/index.ts` is the sole barrel.

**Description:** Move the shared parser/serializer utilities (`fields`, `mdast`, `tags`) out of the per-layer directories into `src/private/{topic}/`, keep `FIELD_TEXT_PATTERN` private under `src/private/fields/`, and move the public non-part unit `createArtDocumentFromNode` to `src/helpers/`. Delete `src/factories/`, `src/parser/`, and `src/serializer/` entirely (eliminating the three `public.ts` barrels), and rewrite `src/index.ts` as the sole public barrel preserving today's export surface exactly, with the registries defined in `src/constants.ts`. Module-private parts are henceforth marked private by placement under `private/` (per-construct parser `private/` dirs already follow this; package-shared private code sits in `src/private/{topic}/`).

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/hoist-shared-utilities.md`

**Changes:**

- `git mv` `src/parser/fields/{isFieldStrong,stripStrong}.ts` (and tests) to `src/private/fields/`; `src/parser/mdast/rawSlice.ts` (and test) to `src/private/mdast/`; `src/parser/tags/extractTags.ts` and `src/serializer/tags/{tagToMdast,tagsToMdast}.ts` (and tests) to `src/private/tags/`; `src/parser/document/createArtDocumentFromNode.ts` (and test) to `src/helpers/`.
- `git mv` `src/parser/fields/constants.ts` (and test) to `src/private/fields/constants.ts`; add `src/helpers/index.ts` exporting `createArtDocumentFromNode`.
- Create `src/constants.ts` defining the registries `FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, and `CONSTRUCT_SERIALIZERS` from the per-construct index exports (preserving today's exact lists), and rewrite `src/index.ts` as the sole barrel re-exporting them with `createArtDocumentFromNode`, the construct record types, and `export type * from './constructs/types.js'`.
- Repoint all imports of the moved utilities and of the deleted barrels/types files; delete `src/factories/`, `src/parser/`, and `src/serializer/`.

**Dependencies:**

- Iteration `move-construct-parts`.

#### Commits:

| ID                       | Repository / Checkout / Branch | Policy   | Hash      | Status      |
| ------------------------ | ------------------------------ | -------- | --------- | ----------- |
| `hoist-shared-utilities` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `440743f` | `COMMITTED` |

### Iteration: Mirror Test Helpers

**Id:** `mirror-test-helpers`

**Status:** `DONE`

**Purpose:** `src/test/helpers/` mirrors the new `src/` layout.

**Description:** Restructure test helpers so their layout mirrors the units they mock: construct mocks/fixtures stay under `test/helpers/constructs/{construct}/` (gaining `NaturalExpression`'s from-node mock from the old `parsers/natural-expression/`), and shared-utility mocks move from `test/helpers/parsers/{fields,mdast,tags}/` to `test/helpers/private/{fields,mdast,tags}/`. The `parsers/` helper tree is eliminated. Update every unit-test import of `test/helpers` to the new relative paths; the `./test-helpers/*` package export prefix is unchanged, but deep paths under it change.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/mirror-test-helpers.md`

**Changes:**

- `git mv` `src/test/helpers/parsers/fields/stripStrongMock.ts` to `src/test/helpers/private/fields/`; `src/test/helpers/parsers/mdast/rawSliceMock.ts` to `src/test/helpers/private/mdast/`; `src/test/helpers/parsers/tags/{extractTagsMock,tagToMdastMock}.ts` to `src/test/helpers/private/tags/`; `src/test/helpers/parsers/natural-expression/createNaturalExpressionFromNodeMock.ts` to `src/test/helpers/constructs/NaturalExpression/`.
- Update `src/test/helpers/{index,constructs/index}.ts` barrels and delete `src/test/helpers/parsers/` (its `index.ts` barrel goes with it).
- Update the relative `test/helpers` imports in every unit test under `src/constructs/` and `src/private/` (named imports unchanged).

**Dependencies:**

- Iteration `hoist-shared-utilities`.

#### Commits:

| ID                    | Repository / Checkout / Branch | Policy   | Hash      | Status      |
| --------------------- | ------------------------------ | -------- | --------- | ----------- |
| `mirror-test-helpers` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `1d76e75` | `COMMITTED` |

### Iteration: Update Knowledge

**Id:** `update-knowledge`

**Status:** `DONE`

**Purpose:** Package knowledge describes the co-located layout and documents the exported constants.

**Description:** Remove the now-obsolete Layout sections from `knowledge/factories.md`, `knowledge/parsers.md`, `knowledge/serializers.md`, and `knowledge/index.md`; update the remaining layout path references in the knowledge documents to the new `src/constructs/`, `src/private/`, and `src/helpers/` locations; and document every exported constant (`FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, `CONSTRUCT_SERIALIZERS`) in `knowledge/api.md`.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/update-knowledge.md`

**Changes:**

- Delete the `## Layout` section from `factories.md` (through the line before `## The Factory Contract`), `parsers.md` (the whole Layout block including `### Construct Layout` and `### Helpers`, through the line before `## The Parser Contract`), and `serializers.md` (through the line before `## The Serializer Contract`); fix dangling references to the removed layout text.
- Delete the stale `## Layout` section from `knowledge/index.md` (three-layer description), keeping the Documents table.
- Update remaining `src/factories/`, `src/parser/`, and `src/serializer/` path references in `knowledge/*.md` examples to the new locations (construct parts under `src/constructs/{construct}/…`, shared utilities under `src/private/{topic}/`).
- Add an `## Exported Constants` section to `knowledge/api.md` documenting `FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, and `CONSTRUCT_SERIALIZERS` with their shapes and definitions; correct the stale `CONSTRUCTS` registry name to `FACTORIES`.

**Dependencies:**

- Iteration `mirror-test-helpers`.

#### Commits:

| ID                 | Repository / Checkout / Branch | Policy   | Hash      | Status      |
| ------------------ | ------------------------------ | -------- | --------- | ----------- |
| `update-knowledge` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `73a6384` | `COMMITTED` |

## Work

### Next

Plan complete. Co-location refactor landed in four commits; the constructs docs IA and extraction modelling follow in the rescoped Plan: Non-Module Entities.

## Coordination

### Not In Scope

- **Other packages** — `primitives`, `parser`, `serializer`, and `codec` layouts are unchanged; this plan is scoped to `@art-md/constructs` `src/` (plus its knowledge and, if needed, its `package.json` exports map).
- **New constructs or new parts** — `milestone-art-constructs` owns the new construct set; constructs keep exactly the parts they implement today.
- **Behaviour or API changes** — exports, registry contents (`CONSTRUCT_PARSERS` excludes `NaturalBlock`, which is `DEFAULT_CONSTRUCT_PARSER`), and serialization behaviour are preserved. One deliberate exception: deep `@art-md/constructs/test-helpers/*` paths change with the helper layout.
- **Version bump or publish** — the release/version decision for the test-helper path change is a follow-up for the maintainer, not part of this refactor.
- **Docs IA and extraction modelling** — defined after this refactor, in the rescoped Plan: Non-Module Entities (Artificials Web planning).

### Evidence

- Inventory of `libs/constructs/src/` (161 files): seven constructs (`Document`, `FieldBlock`, `FieldInline`, `NaturalBlock`, `NaturalExpression`, `SectionBlock`, `Tag`) split across `factories/constructs/`, `parser/constructs/` (4 constructs + anomalies), and `serializer/constructs/` (6 constructs).
- Parts matrix: `Tag` has a factory only (parser side is the shared `extractTags`, serializer side the shared `tagToMdast`/`tagsToMdast`); `Document` has factory + serializer (its from-node entry `createArtDocumentFromNode` in `parser/document/` is public API, not a parser part); `NaturalExpression`'s parser sits at `parser/naturalExpression/` outside `parser/constructs/`.
- `src/index.ts` re-exports three `public.ts` barrels; `createArtDocumentFromNode` is exported from `parser/public.ts` and is not a construct part.
- No in-repo consumer imports `@art-md/constructs/test-helpers/*` (checked `libs/`, `tests/`, `cli/`); unit tests import helpers by relative path.

### Findings

- Parser construct subtrees already use the desired `private/` pattern (`private/{processor,integrator,helpers}/`); the refactor generalises placement-based privacy package-wide and drops the `public.ts` allowlist pattern.
- `FIELD_TEXT_PATTERN` (`parser/fields/constants.ts`) is used only by `isFieldStrong` internally today; it is not root-exported today.

### Decisions

- **Placement marks privacy** — no `public.ts` files; `src/index.ts` is the sole barrel, per-construct `index.ts` files export only their construct's public parts, and everything else lives under a `private/` directory (per-construct parser `private/`, or package-shared `src/private/{topic}/`).
- **Constants home** — the exported registries (`FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, `CONSTRUCT_SERIALIZERS`) are defined in `src/constants.ts` and re-exported by the barrel; `FIELD_TEXT_PATTERN` stays private in `src/private/fields/constants.ts` (only `isFieldStrong` consumes it), keeping the graph acyclic: `constants.ts` → construct indexes → parts → `private/` topics, with no edge back to `constants.ts`.
- **Contract types hub** — registry maps and the parser/serializer contract types merge into `src/constructs/types.ts` (the location `knowledge/api.md` already references for the registry).
- **Refactor before docs IA** — the constructs documentation IA and extractor design are defined only after this lands (recorded 2026-12-30).

### Follow Ups

- **Release decision** — bump version and note the breaking `@art-md/constructs/test-helpers/*` deep-path change in `CHANGELOG.md` when this refactor is next published.
- **Docs IA** — define the constructs documentation information architecture against the co-located layout, then finalise the rescoped extraction modelling plan.

### Feedback

- None.
