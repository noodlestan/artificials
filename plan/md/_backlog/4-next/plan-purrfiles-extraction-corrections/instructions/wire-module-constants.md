# Instructions: `wire-module-constants`

**Plan:** `purrfiles-extraction-corrections`

**Iteration Id:** `wire-module-constants`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/wire-module-constants__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `wire-module-constants`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable           | Resolved Path                                                            | Purpose                                                                              |
| ------------------ | ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `$WORKSPACE`       | Current working directory                                                | Workspace root directory.                                                            |
| `$PURRFILES`       | `$WORKSPACE/checkouts/purrfiles`                                         | Purrfiles monorepo checkout.                                                         |
| `$ENTITIES`        | `$PURRFILES/libs/purrfiles-entities`                                     | Model package whose `ModuleEntityData` gained `constants` in the previous iteration. |
| `$EXTRACT`         | `$PURRFILES/cli/purrfiles-extract`                                       | `@noodlestan/purrfiles-extract` package being changed.                               |
| `$PURRCEPTION`     | `$WORKSPACE/checkouts/purrception`                                       | Purrception checkout — published packages consumed.                                  |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md`                                            | Art MD checkout — only referenced as the pre-existing test dependency.               |
| `$ARTIFICIALS`     | `$WORKSPACE/checkouts/artificials`                                       | Artificials planning repository.                                                     |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`                                                   | Planning package holding this plan.                                                  |
| `$PLAN`            | `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections` | This plan and its instructions.                                                      |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `wire-module-constants`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

`createModuleEntityExtractor` emits a module's exported `UPPER_SNAKE_CASE` constants from its `constants.ts` as `constant` declarations in `symbols.declared` and records their names in `ModuleEntityData.constants`, while preserving interface and typed arrow-const JSDoc end-to-end.

## Mandatory Reading

- Guide: `$PURRFILES/_guide.md` — Setting Up, Verifying Step, Verifying Completion.
- Conventions: TypeScript — `$PURRFILES/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Conventions: Unit Tests — `$PURRFILES/node_modules/@noodlestan/conventions-unit-tests/art/index.md`.
- Plan: `$PLAN/plan.md` — Evidence, Decisions, and this iteration.
- Reference: `$EXTRACT/src/entities/Module/private/entityExtractor.ts` — the module extractor to change.
- Reference: `$EXTRACT/src/utils/helpers/findModuleSourceFiles.ts` and `$EXTRACT/src/utils/helpers/resolvers.test.ts` — `constants.ts` already routes through the `functions` bucket.
- Reference: `$EXTRACT/src/entities/Construct/createConstructEntityExtractor.test.ts` and `$EXTRACT/src/entities/Construct/test/fixtures/` — the vendored-fixture test pattern.
- Reference: `$ENTITIES/src/entities/Module/types.ts` — `ModuleEntityData.constants` added by the previous iteration.
- Reference: `$PURRCEPTION/_backlog/4-next/plan-extraction-corrections/plan.md` — the extraction contract (`extractConstants`, `ConstantDeclaration`, gate rules, type derivation).
- Reference: `$EXTRACT/src/entities/Module/private/fileResolver.ts` and `$EXTRACT/src/entities/Module/createModuleEntityExtractor.test.ts` — existing resolver and test style.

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

**Instructions:** (From `$EXTRACT/package.json`)

From `$EXTRACT/`:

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

Bump the `@purrception/lang-ts-extract` pin, extract constants in the module extractor, add a vendored fixture tree, and cover constants and JSDoc preservation end-to-end. No package version bump (the release iteration owns versions).

- Step 1 / 5 — Bump `@purrception/lang-ts-extract` and verify the API
- Step 2 / 5 — Wire constant extraction in the module entity extractor
- Step 3 / 5 — Create the vendored module fixture tree
- Step 4 / 5 — Add end-to-end module extraction tests
- Step 5 / 5 — Commit `wire-module-constants`

## Steps

Run commands from `$EXTRACT/` unless stated otherwise.

### Step `1 / 5` — Bump `@purrception/lang-ts-extract` and verify the API

- In `$EXTRACT/package.json`: set `"@purrception/lang-ts-extract": "0.2.0"`.
- From `$PURRFILES/`: run `npm install` to sync `$PURRFILES/package-lock.json`.
- Verify `$PURRFILES/node_modules/@purrception/lang-ts-extract/package.json` reports version `0.2.0` and its declarations include `extractConstants` on `ProgramAPI` and `extractConstantsFromProgram`. If not, STOP and REPORT A BLOCKER with the version and declaration output.

### Step `2 / 5` — Wire constant extraction in the module entity extractor

In `$EXTRACT/src/entities/Module/private/entityExtractor.ts`:

- Extract constants from the same file list that already includes `constants.ts`:

  ```ts
  const functions = uniqueDeclarations(program.extractFunctions(files.functions));
  const constants = uniqueDeclarations(program.extractConstants(files.functions));
  const types = files.types ? program.extractTypes(files.types) : [];

  const imported = program.extractImportedSymbols();
  const declared = program.indexDeclaredSymbols(functions, types, constants);
  ```

- Include the constants names in the returned entity:

  ```ts
  entity: {
  	...partial,
  	...docs,
  	functions: functions.map(fn => fn.name),
  	constants: constants.map(constant => constant.name),
  	symbols: {
  		imported,
  		declared,
  	},
  },
  ```

Do not change `$EXTRACT/src/utils/helpers/findModuleSourceFiles.ts`, `findTypesFile.ts`, or `Module/private/fileResolver.ts` — `constants.ts` is already part of the `functions` bucket and is asserted by existing tests (`resolvers.test.ts`, `Module/private/fileResolver.test.ts`). Keep `files` shape (`ModuleEntityFiles`) unchanged.

### Step `3 / 5` — Create the vendored module fixture tree

Create a self-contained fixture under `$EXTRACT/src/entities/Module/test/fixtures/src/` (no imports reaching outside `$PURRFILES`):

`registry/types.ts`:

```ts
/** A registry entry. */
export interface RegistryEntry {
  /** The entry name. */
  name: string;
}
```

`registry/constants.ts`:

```ts
import type { RegistryEntry } from './types.js';

/**
 * The set of block node types.
 */
export const BLOCK_TYPES = new Set(['paragraph', 'code']);

/** The registry entries. */
export const REGISTRY: RegistryEntry[] = [];

/** Whether the registry is enabled. */
export const ENABLED = true;

/** Not a constant by naming convention. */
export const notAConstant = 1;

const PRIVATE_CONSTANT = 'private';
```

`registry/index.ts`:

```ts
/**
 * The registry module.
 */
export * from './constants.js';
export type { RegistryEntry } from './types.js';
```

`parser/types.ts`:

```ts
/** The parser options. */
export interface ParserOptions {
  /** Whether to parse blocks. */
  blocks?: boolean;
}
```

`parser/createParser.ts`:

```ts
/** Creates a block parser. */
export type ParserFactory = () => { name: string };

/**
 * Creates the block parser.
 */
export const createBlockParser: ParserFactory = () => ({ name: 'block' });
```

`parser/index.ts`:

```ts
/**
 * The parser module.
 */
export * from './createParser.js';
export type { ParserOptions } from './types.js';
```

### Step `4 / 5` — Add end-to-end module extraction tests

Create `$EXTRACT/src/entities/Module/private/entityExtractor.test.ts` extracting the fixture through the public extractor:

```ts
import type { ModuleEntityData } from '@noodlestan/purrfiles-entities';
import { extractEntitiesFromFileSystem } from '@purrception/source-fs';
import { describe, expect, it } from 'vitest';

import { createModuleEntityExtractor } from '../createModuleEntityExtractor.js';

async function extractFixtureModules(): Promise<ModuleEntityData[]> {
  const extracted = await extractEntitiesFromFileSystem({
    rootDir: 'src/entities/Module/test/fixtures/src/',
    extractors: [createModuleEntityExtractor()],
    meta: { package: '@fixture/modules' },
  });

  return extracted.map(({ entity }) => entity as ModuleEntityData);
}
```

Cover:

- `WHEN extracting a module with constants THEN records constant names and keeps them out of functions` — module `registry`: `constants` equals `['BLOCK_TYPES', 'REGISTRY', 'ENABLED']` in source order (excludes `notAConstant` and the non-exported `PRIVATE_CONSTANT`); `functions` is `[]`.
- `WHEN constants are extracted THEN indexes them as constant declarations in symbols.declared` — `registry.symbols.declared.BLOCK_TYPES` has `kind: 'constant'`, `node.type` equal to `{ kind: 'ref', ref: 'Set', params: [{ kind: 'primitive', primitive: 'string' }] }`, `node.description` equal to `'The set of block node types.'`; `REGISTRY` type is an array of `RegistryEntry` refs.
- `WHEN a module declares an interface THEN preserves its description through extraction` — `registry.symbols.declared.RegistryEntry` has `kind: 'interface'` and `node.description === 'A registry entry.'`.
- `WHEN a module declares a typed arrow const THEN preserves its JSDoc through extraction` — `parser.symbols.declared.createBlockParser` has `kind: 'function'`, `node.kind: 'ref'`, `node.ref: 'ParserFactory'`, and `node.description === 'Creates the block parser.'`.
- `WHEN a module declares an interface in a sibling types file THEN preserves its description` — `parser.symbols.declared.ParserOptions` has `kind: 'interface'` and `node.description === 'The parser options.'`.
- Do not modify `$EXTRACT/src/entities/Module/createModuleEntityExtractor.test.ts` (it still reaches `$ART_MD/libs/parser/src/`; that pre-existing debt is tracked as a follow-up).

Run from `$EXTRACT/`:

```bash
npm run test:ci
npm run ci
```

Then from `$PURRFILES/`:

```bash
npm run ci
npm run peer:check
```

### Step `5 / 5` — Commit `wire-module-constants`

---

#### Commit: `wire-module-constants`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(purrfiles-extract): Extract module constants into entity data.

- Wire program.extractConstants in the module entity extractor.
```

Stage only:

- `$EXTRACT/package.json`
- `$PURRFILES/package-lock.json`
- `$EXTRACT/src/entities/Module/private/entityExtractor.ts`
- `$EXTRACT/src/entities/Module/private/entityExtractor.test.ts`
- `$EXTRACT/src/entities/Module/test/fixtures/`

Format first:

```bash
cd $EXTRACT && npm run lint:fix
```

The pre-commit hook runs `npm run peer:check` and `npm run ci` at the repository root; they must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that `npm run ci` passes in `$EXTRACT/` and at `$PURRFILES/` root (via the pre-commit hook), and that `npm run peer:check` passes at `$PURRFILES/` root.
- Verify the fixture module's `constants` names, `symbols.declared` constant declaration, `BLOCK_TYPES` `Set<string>` type, and JSDoc descriptions all match Step `4 / 5` assertions.
- Verify `findModuleSourceFiles.ts`, `findTypesFile.ts`, and `Module/private/fileResolver.ts` are unchanged.
- Verify no package version was changed in this iteration.
- Report according to the "How to Report Back to the Delegator" instructions.
