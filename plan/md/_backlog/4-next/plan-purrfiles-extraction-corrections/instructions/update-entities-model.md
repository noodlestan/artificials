# Instructions: `update-entities-model`

**Plan:** `purrfiles-extraction-corrections`

**Iteration Id:** `update-entities-model`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/update-entities-model__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `update-entities-model`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable           | Resolved Path                                                            | Purpose                                                 |
| ------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------- |
| `$WORKSPACE`       | Current working directory                                                | Workspace root directory.                               |
| `$PURRFILES`       | `$WORKSPACE/checkouts/purrfiles`                                         | Purrfiles monorepo checkout.                            |
| `$ENTITIES`        | `$PURRFILES/libs/purrfiles-entities`                                     | `@noodlestan/purrfiles-entities` package being changed. |
| `$PURRCEPTION`     | `$WORKSPACE/checkouts/purrception`                                       | Purrception checkout — published packages consumed.     |
| `$ARTIFICIALS`     | `$WORKSPACE/checkouts/artificials`                                       | Artificials planning repository.                        |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`                                                   | Planning package holding this plan.                     |
| `$PLAN`            | `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections` | This plan and its instructions.                         |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `update-entities-model`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

`@noodlestan/purrfiles-entities` consumes `@purrception/lang-ts@0.2.0`, its `getEntityTypes` returns interface declarations with descriptions intact, `ModuleEntityData` carries `constants: string[]`, a `Package` entity kind models the package-level constants slot, and the meta service exposes `packageHasConstants(pkg)` and `getPackageConstantsMaybe(pkg)`.

## Mandatory Reading

- Guide: `$PURRFILES/_guide.md` — Setting Up, Verifying Step, Verifying Completion.
- Conventions: TypeScript — `$PURRFILES/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Conventions: Unit Tests — `$PURRFILES/node_modules/@noodlestan/conventions-unit-tests/art/index.md`.
- Plan: `$PLAN/plan.md` — Summary, Evidence, Decisions (package-level constants slot), and this iteration.
- Plan: `$PURRCEPTION/_backlog/4-next/plan-extraction-corrections/plan.md` — the predecessor contract (`isTypeDeclaration`, `isTypeAliasDeclaration`, `ConstantDeclaration`, `isConstantDeclaration`).
- Reference: `$ENTITIES/src/entities/helpers/getEntityTypes.ts` and `getEntityTypes.test.ts` — the helper and test to extend with an interface fixture.
- Reference: `$ENTITIES/src/entities/helpers/getEntityFunctions.ts` and `getEntityFunctions.test.ts` — the pattern `getEntityConstants` mirrors.
- Reference: `$ENTITIES/src/entities/Module/types.ts`, `$ENTITIES/src/entities/Construct/types.ts`, and `$ENTITIES/src/entities/Construct/createConstructEntityPartial.ts` — the entity-kind pattern to mirror.
- Reference: `$ENTITIES/src/constants.ts`, `$ENTITIES/src/types.ts`, `$ENTITIES/src/createMetaService.ts`, and `$ENTITIES/src/createMetaService.test.ts` — registry constant, meta API types, service implementation, and tests to extend.
- Reference: `$ENTITIES/src/entities/index.ts` and `$ENTITIES/src/entities/helpers/index.ts` — barrels to extend.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$PURRFILES/_guide.md`)

Run from the repository root (`$PURRFILES/`):

```bash
npm ci # to install dependencies.
```

### Verifying Step

**Instructions:** (From `$ENTITIES/package.json`)

From `$ENTITIES/`:

```bash
npm run lint:fix # to fix formatting issues automatically
npm run lint # to report other issues (prettier, eslint, tsc --noEmit)
npm run test:ci # to run the tests with coverage thresholds
npm run ci # to lint, build, and test with coverage
```

### Verifying Completion

**Instructions:** (From `$PURRFILES/_guide.md`)

Runs automatically on pre-commit hook (from the repository root `$PURRFILES/`):

```bash
npm run ci # lint, then every package's ci
npm run peer:check # enforces Noodlestan commons conventions
```

---

## Changes

Update `@noodlestan/purrfiles-entities` for the purrception `0.2.0` model: interface inclusion test, constants helpers, package entity kind, and meta service queries. No extractor changes in this iteration. No release version bump (the release iteration owns versions).

- Step 1 / 6 — Bump `@purrception/lang-ts` and verify the published API
- Step 2 / 6 — Prove `getEntityTypes` includes interfaces
- Step 3 / 6 — Add `ModuleEntityData.constants` and the `Package` entity kind
- Step 4 / 6 — Add `getEntityConstants` helper and tests
- Step 5 / 6 — Add meta service package-constants queries and tests
- Step 6 / 6 — Commit `update-entities-model`

## Steps

Run commands from `$ENTITIES/` unless stated otherwise.

### Step `1 / 6` — Bump `@purrception/lang-ts` and verify the published API

- In `$ENTITIES/package.json`: set `"@purrception/lang-ts": "0.2.0"`.
- From `$PURRFILES/`: run `npm install` to sync `$PURRFILES/package-lock.json`.
- Verify the installed package (`$PURRFILES/node_modules/@purrception/lang-ts/package.json`) reports version `0.2.0` and its `dist/index.d.ts` exports `isTypeAliasDeclaration`, `isConstantDeclaration`, `ConstantDeclaration`, and `ConstantTypeNode`. If the package is not published or the API is missing, STOP and REPORT A BLOCKER with the version and export output.

### Step `2 / 6` — Prove `getEntityTypes` includes interfaces

`getEntityTypes` needs no source change: it filters with `isTypeDeclaration`, which was widened in `@purrception/lang-ts@0.2.0` to match `kind === 'type' || kind === 'interface'`.

Update `$ENTITIES/src/entities/helpers/getEntityTypes.test.ts`:

- Add an interface declaration to `declared`:

  ```ts
  Sample: {
  	at: 'src/types.ts',
  	lang: '@purrception/lang-ts',
  	name: 'Sample',
  	private: false,
  	kind: 'interface',
  	node: { description: 'Sample interface.', members: {} },
  },
  ```

- Update the no-filter test to expect both `ParserConfig` (type) and `Sample` (interface), in `declared` insertion order; assert `Sample`'s `node.description` is `'Sample interface.'`.
- Keep the array-filter and predicate-filter tests explicit (the array filter should still exclude the interface when not named; add a case selecting `'Sample'` if useful).
- Keep the `parse` function fixture excluded from the results.

### Step `3 / 6` — Add `ModuleEntityData.constants` and the `Package` entity kind

In `$ENTITIES/src/constants.ts`:

```ts
export const ENTITY_TYPES: string[] = ['module', 'construct', 'package'];
export const PACKAGE_CONSTANTS_ENTITY_NAME = 'constants';
```

In `$ENTITIES/src/entities/Module/types.ts`, add `constants: string[];` to `ModuleEntityData`:

```ts
export type ModuleEntityData = ModuleEntityPartial &
  PurrfilesEntityData & {
    constants: string[];
    functions: string[];
  };
```

Create `$ENTITIES/src/entities/Package/types.ts`:

```ts
import type { PurrfilesEntityData, PurrfilesEntityPartial } from '../types.js';

export type PackageEntityFiles = {
  constants?: string;
};

export type PackageEntityPartial = PurrfilesEntityPartial & {
  type: 'package';
};

export type PackageEntityData = PackageEntityPartial &
  PurrfilesEntityData & {
    constants: string[];
  };
```

Create `$ENTITIES/src/entities/Package/createPackageEntityPartial.ts`:

```ts
import type { EntityDataBasePartial } from '@purrception/primitives';

import type { PackageEntityPartial } from './types.js';

export function createPackageEntityPartial(
  partial: EntityDataBasePartial<'package'>,
  path: string,
): PackageEntityPartial {
  return {
    ...partial,
    module: undefined,
    path,
  };
}
```

Create `$ENTITIES/src/entities/Package/index.ts` with the same `// @index(…)` header comment as `Construct/index.ts`, exporting `./createPackageEntityPartial.js` and `./types.js`.

In `$ENTITIES/src/entities/index.ts`, add `export * from './Package/index.js';` keeping the generated-index header and alphabetical order (Construct, helpers, Module, Package, types).

### Step `4 / 6` — Add `getEntityConstants` helper and tests

Create `$ENTITIES/src/entities/helpers/getEntityConstants.ts` mirroring `getEntityFunctions.ts`:

```ts
import { type ConstantDeclaration, isConstantDeclaration } from '@purrception/lang-ts';

import type { PurrfilesEntityData } from '../types.js';

type FilterFunction = (constant: ConstantDeclaration) => boolean;
type Filter = string[] | FilterFunction;

export function getEntityConstants(
  entity: PurrfilesEntityData,
  filter?: Filter,
): ConstantDeclaration[] {
  const items = Object.values(entity.symbols.declared).filter(isConstantDeclaration);

  if (Array.isArray(filter)) {
    return items.filter(item => filter.includes(item.name));
  }
  if (typeof filter === 'function') {
    return items.filter(filter);
  }

  return items;
}
```

Add `export * from './getEntityConstants.js';` to `$ENTITIES/src/entities/helpers/index.ts` (alphabetical: getEntityConstants, getEntityFunctions, getEntityTypes).

Create `$ENTITIES/src/entities/helpers/getEntityConstants.test.ts` mirroring `getEntityFunctions.test.ts`:

- Fixture `declared` includes a type alias (`ParserConfig`), a function (`parse`), and a constant (`PACKAGE_TYPES`, `kind: 'constant'`, `node: { type: { kind: 'ref', ref: 'Set', params: [{ kind: 'primitive', primitive: 'string' }] } }`).
- `FOR an entity it returns only constant declarations`.
- `FOR an entity and an array filter it returns matching constants`.
- `FOR an entity and a predicate filter it returns matching constants`.

### Step `5 / 6` — Add meta service package-constants queries and tests

In `$ENTITIES/src/types.ts`:

- Import `PackageEntityData` from `./entities/index.js`.
- Add to `PurrfilesMetaAPI`:

  ```ts
  packageHasConstants(pkg: string): boolean;
  getPackageConstantsMaybe(pkg: string): PackageEntityData | undefined;
  ```

In `$ENTITIES/src/createMetaService.ts`:

- Import `PACKAGE_CONSTANTS_ENTITY_NAME` from `./constants.js`.
- Import `PackageEntityData` from `./entities/index.js`.
- Implement, mirroring `getModuleMaybe`/`packageHasModule`:

  ```ts
  const getPackageConstantsMaybe = (pkg: string) => {
    // eslint-disable-next-line dot-notation
    return index[pkg]?.['package']?.[PACKAGE_CONSTANTS_ENTITY_NAME] as
      PackageEntityData | undefined;
  };

  const packageHasConstants = (pkg: string) => {
    return getPackageConstantsMaybe(pkg) !== undefined;
  };
  ```

- Return both from the API object.

Update `$ENTITIES/src/createMetaService.test.ts`:

- Add `constants: []` to `makeModuleEntityFixture` (keep the rest unchanged).
- Add a `makePackageEntityFixture` helper with `{ type: 'package', name: 'constants', package: '@art-md/constructs', module: undefined, path: 'src', constants: ['FACTORIES'], symbols: { imported: {}, declared: {} } }`.
- Add tests:
  - `FOR packageHasConstants checks whether a package has package constants` — true for a fixture package with the entity, false for a package without it.
  - `FOR getPackageConstantsMaybe returns the package constants entity or undefined`.
  - `FOR createMetaService throws when package constants are duplicated` — two package entities with the same package/type/name throw `'Duplicate entity constants of type package.'`.
  - `FOR resolveEntityExpression matches package constants by package, type, and name` — `resolveEntityExpression('@art-md/constructs:package:constants')` returns the fixture.
  - `FOR getPackageNames includes the package of a package constants entity` — with `[...entities, packageEntity]`, expect `['@art-md/parser', '@art-md/serializer', '@art-md/constructs']`; `getPackageModuleNames('@art-md/constructs')` and `getPackageConstructNames('@art-md/constructs')` stay empty (the package entity is neither a module nor a construct).

Run from `$ENTITIES/`:

```bash
npm run test:ci
npm run ci
```

Then from `$PURRFILES/`:

```bash
npm run ci
npm run peer:check
```

### Step `6 / 6` — Commit `update-entities-model`

---

#### Commit: `update-entities-model`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(purrfiles-entities): Add constants model and package constants slot.

- Include interfaces in getEntityTypes; add getEntityConstants.
- Add Package entity kind and package constants meta queries.
```

Stage only:

- `$ENTITIES/package.json`
- `$PURRFILES/package-lock.json`
- `$ENTITIES/src/` (only files created or modified in this iteration)

Format first:

```bash
cd $ENTITIES && npm run lint:fix
```

The pre-commit hook runs `npm run peer:check` and `npm run ci` at the repository root; they must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that `npm run ci` passes in `$ENTITIES/` and at `$PURRFILES/` root (via the pre-commit hook), and that `npm run peer:check` passes at `$PURRFILES/` root.
- Verify `@purrception/lang-ts` is pinned to `0.2.0` and the installed package reports `0.2.0`.
- Verify `getEntityTypes` returns interface declarations with `node.description` intact, and still excludes functions and constants.
- Verify `getEntityConstants` returns only constant declarations and supports array and predicate filters.
- Verify `ENTITY_TYPES` includes `'package'`, `PACKAGE_CONSTANTS_ENTITY_NAME === 'constants'`, `ModuleEntityData` declares `constants: string[]`, and the meta service exposes `packageHasConstants` / `getPackageConstantsMaybe`.
- Verify no package version was changed in this iteration.
- Report according to the "How to Report Back to the Delegator" instructions.
