# Instructions: `add-package-constants-extractor`

**Plan:** `purrfiles-extraction-corrections`

**Iteration Id:** `add-package-constants-extractor`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/add-package-constants-extractor__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `add-package-constants-extractor`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable           | Resolved Path                                                            | Purpose                                                                          |
| ------------------ | ------------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| `$WORKSPACE`       | Current working directory                                                | Workspace root directory.                                                        |
| `$PURRFILES`       | `$WORKSPACE/checkouts/purrfiles`                                         | Purrfiles monorepo checkout.                                                     |
| `$ENTITIES`        | `$PURRFILES/libs/purrfiles-entities`                                     | Model package declaring `PackageEntityData` and `PACKAGE_CONSTANTS_ENTITY_NAME`. |
| `$EXTRACT`         | `$PURRFILES/cli/purrfiles-extract`                                       | `@noodlestan/purrfiles-extract` package being changed.                           |
| `$PURRCEPTION`     | `$WORKSPACE/checkouts/purrception`                                       | Purrception checkout — published packages consumed.                              |
| `$ARTIFICIALS`     | `$WORKSPACE/checkouts/artificials`                                       | Artificials planning repository.                                                 |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`                                                   | Planning package holding this plan.                                              |
| `$PLAN`            | `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections` | This plan and its instructions.                                                  |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `add-package-constants-extractor`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

`createPackageEntityExtractor()` extracts a package's root `constants.ts` into a single entity of `type: 'package'`, `name: 'constants'` carrying the exported `UPPER_SNAKE_CASE` constants and their declarations, so decided D3 package-index sections have data. Composed with the module extractor, package-root constants are claimed once by the package extractor and module directories keep their own constants.

## Mandatory Reading

- Guide: `$PURRFILES/_guide.md` — Setting Up, Verifying Step, Verifying Completion.
- Conventions: TypeScript — `$PURRFILES/node_modules/@noodlestan/conventions-typescript/art/index.md` (Function Extraction, Verb Function Names, No Abbreviations).
- Conventions: Unit Tests — `$PURRFILES/node_modules/@noodlestan/conventions-unit-tests/art/index.md`.
- Plan: `$PLAN/plan.md` — Evidence, Decisions (package-level constants slot), and this iteration.
- Reference: `$ENTITIES/src/entities/Package/types.ts` and `createPackageEntityPartial.ts` — the `PackageEntityData` / `PackageEntityPartial` / `createPackageEntityPartial` contract.
- Reference: `$ENTITIES/src/constants.ts` — `PACKAGE_CONSTANTS_ENTITY_NAME`.
- Reference: `$EXTRACT/src/entities/Module/{createModuleEntityExtractor.ts, index.ts}` and `private/{entityMatcher.ts, fileResolver.ts, entityExtractor.ts, index.ts}` — the extractor structure to mirror.
- Reference: `$EXTRACT/src/entities/Construct/private/entityMatcher.test.ts` and `createConstructEntityExtractor.test.ts` — matcher and vendored-fixture test patterns.
- Reference: `$EXTRACT/src/utils/helpers/findTypesFile.ts`, `resolvers.test.ts`, and `index.ts` — the helper pattern to mirror for `findConstantsFile`.
- Reference: `$EXTRACT/src/entities/Module/private/entityExtractor.ts` and `$EXTRACT/src/entities/Construct/private/entityExtractor.ts` — the duplicated `uniqueDeclarations` helper to extract.
- Reference: `$PURRFILES/node_modules/@purrception/source-fs/dist/contexts/types.d.ts` — `DirectoryExtractContext`, `EntityFileResolver`, `DirectoryEntityProcessor`.
- Reference: `$PURRFILES/node_modules/@purrception/source-fs/dist/processors/private/processDirectory.d.ts` (or source) — confirms the root directory is itself passed to extractors, so a matcher can claim `relative === ''`.
- Reference: `$PURRCEPTION/_backlog/4-next/plan-extraction-corrections/plan.md` — constant extraction contract (`extractConstants`, gates, type derivation).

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

Add `findConstantsFile`, extract `uniqueDeclarations` to `utils/helpers` and reuse it, implement the `Package` entity extractor, and cover it with matcher, resolver, and vendored-fixture integration tests. No package version bump (the release iteration owns versions).

- Step 1 / 5 — Extract `uniqueDeclarations` to `utils/helpers` and reuse it
- Step 2 / 5 — Add `findConstantsFile` helper and tests
- Step 3 / 5 — Create the `Package` entity extractor
- Step 4 / 5 — Add fixtures and tests for the package extractor
- Step 5 / 5 — Commit `add-package-constants-extractor`

## Steps

Run commands from `$EXTRACT/` unless stated otherwise.

### Step `1 / 5` — Extract `uniqueDeclarations` to `utils/helpers` and reuse it

`uniqueDeclarations` is duplicated in `$EXTRACT/src/entities/Module/private/entityExtractor.ts` and `$EXTRACT/src/entities/Construct/private/entityExtractor.ts`, and the new `Package` extractor needs it too.

- Create `$EXTRACT/src/utils/helpers/uniqueDeclarations.ts` with the existing implementation and doc comment (collapses declarations sharing the same `name`, keeping the first canonical declaration).
- Export it from `$EXTRACT/src/utils/helpers/index.ts`.
- Replace the local definitions in `Module/private/entityExtractor.ts` and `Construct/private/entityExtractor.ts` with an import from `../../../utils/index.js`. Keep behaviour identical; all existing extractor tests must pass unchanged.
- Optionally add a small unit test `$EXTRACT/src/utils/helpers/uniqueDeclarations.test.ts` covering the first-wins rule.

### Step `2 / 5` — Add `findConstantsFile` helper and tests

Create `$EXTRACT/src/utils/helpers/findConstantsFile.ts` mirroring `findTypesFile.ts`:

```ts
import type { DirectoryExtractContext } from '@purrception/source-fs';

import { getFileStem, getSourceFiles } from './sourceFiles.js';

/**
 * Finds the module's `constants.ts` file, which declares its constants.
 */
export function findConstantsFile(
  ctx: DirectoryExtractContext,
  extensions?: string[],
): string | undefined {
  return getSourceFiles(ctx, extensions).find(file => getFileStem(file) === 'constants');
}
```

Export it from `$EXTRACT/src/utils/helpers/index.ts`.

Extend `$EXTRACT/src/utils/helpers/resolvers.test.ts` (reusing its `files` fixture and `makeContext` helper):

- `WHEN listing the constants file THEN returns it, ignoring test and declaration files` → `findConstantsFile(makeContext('/repo/src/module', files))` returns `'constants.ts'`.
- `WHEN the directory has no constants file THEN returns undefined`.
- `WHEN custom extensions are given THEN resolves constants only with those extensions` → `findConstantsFile(ctx, ['.mts'])` is `undefined` for the existing fixture.

### Step `3 / 5` — Create the `Package` entity extractor

Create `$EXTRACT/src/entities/Package/` mirroring `Module/`:

`createPackageEntityExtractor.ts`:

- Options: `type PackageEntityExtractorOptions = DirectoryExtractorOptions<PackageEntityPartial, PackageEntityFiles, PackageEntityData> & { extensions?: string[]; };`
- `export type PackageEntityExtractor = (options?: PackageEntityExtractorOptions) => DirectoryExtractAPI;`
- Factory returns `defineDirectoryExtractor({ match: options.matcher ?? createEntityMatcher(), resolve: options.resolver ?? createFileResolver({ extensions: options.extensions }), extract: entityExtractor, skipSubDirs: options.skipSubDirs ?? false })`.
- Doc comment: matches only the extraction root directory; pair it with `createModuleEntityExtractor` so the root `constants.ts` is claimed once by the package entity while module directories keep their own constants.

`private/entityMatcher.ts`:

- `createEntityMatcher(): EntityMetaMatcher<PackageEntityPartial>`
- Return `undefined` unless `ctx.dirMeta.relative === ''` (the extraction root).
- Read `packageName = ctx.fsContext.meta['package'] as string` (same `eslint-disable-next-line dot-notation` pattern as the Module matcher).
- `const partial = createEntityPartial('package', PACKAGE_CONSTANTS_ENTITY_NAME, packageName);`
- Return `createPackageEntityPartial(partial, ctx.dirMeta.path);` (module stays `undefined`).

`private/fileResolver.ts`:

- `createFileResolver(options: { extensions?: string[] } = {}): EntityFileResolver<PackageEntityPartial, PackageEntityFiles>`
- Resolve with `findConstantsFile(ctx, extensions)`; return `undefined` when no constants file exists, otherwise `{ constants }`.

`private/entityExtractor.ts`:

- `DirectoryEntityProcessor<PackageEntityPartial, PackageEntityFiles, PackageEntityData>`
- Create the entity extract context; create a program over `files` (a record with the single `constants` file).
- `const constants = uniqueDeclarations(program.extractConstants(files.constants));` (filter for `files.constants` defined; the resolver guarantees it).
- `const imported = program.extractImportedSymbols();`
- `const declared = program.indexDeclaredSymbols(constants);`
- Return `[{ context: entityContext, entity: { ...partial, constants: constants.map(constant => constant.name), symbols: { imported, declared } } }]`.
- Do NOT extract `docs` from `constants.ts`: `getFileJsDoc` returns the first JSDoc in the file, which would wrongly become the first constant's description as the entity description.

`private/index.ts`: barrel exporting `entityExtractor`, `createEntityMatcher`, `createFileResolver`.

`index.ts`: generated `// @index(…)` header comment plus `export * from './createPackageEntityExtractor.js';`.

Update `$EXTRACT/src/entities/index.ts` to add `export * from './Package/index.js';` (alphabetical: Construct, Module, Package; keep the generated `// @index(…)` header).

### Step `4 / 5` — Add fixtures and tests for the package extractor

`private/entityMatcher.test.ts` (mirror `Module/private/entityMatcher.test.ts`'s `makeContext(relative, path)` with `fsContext: { meta: { package: '@art-md/constructs' } }`):

- `WHEN the directory is the root dir THEN yields a package entity named constants` — relative `''`, path `'src/'` returns `{ type: 'package', name: 'constants', package: '@art-md/constructs', module: undefined, path: 'src/' }`.
- `WHEN the directory is a module dir THEN yields no package entity` — relative `'parse'` returns `undefined`.

Vendored fixture `$EXTRACT/src/entities/Package/test/fixtures/src/`:

`constants.ts`:

```ts
import type { ConstructParserFactory } from './module/types.js';

/** The list of construct factories. */
export const FACTORIES = [{ name: 'Document' }];

/** The construct parsers. */
export const CONSTRUCT_PARSERS: ConstructParserFactory[] = [];

/**
 * The set of block node types.
 */
export const BLOCK_TYPES = new Set(['paragraph', 'code']);
```

`module/types.ts`:

```ts
/** Creates a parser. */
export type ConstructParserFactory = () => { name: string };
```

`module/constants.ts`:

```ts
/** A module-level constant. */
export const MODULE_CONSTANT = 1;
```

`module/index.ts`:

```ts
/**
 * A fixture module.
 */
export const MODULE_NAME = 'module';
```

Second fixture `$EXTRACT/src/entities/Package/test/fixtures/no-constants/src/index.ts`:

```ts
/** A package root with no constants file. */
export const PACKAGE_NAME = 'no-constants';
```

Create `$EXTRACT/src/entities/Package/createPackageEntityExtractor.test.ts`:

- Helper `extractFixturePackages(rootDir)` calling `extractEntitiesFromFileSystem({ rootDir, extractors: [createPackageEntityExtractor()], meta: { package: '@art-fixture/registries' } })`.
- `WHEN extracting a package with root constants THEN yields one package entity named constants` — over `src/entities/Package/test/fixtures/src/`: exactly one entity, `type: 'package'`, `name: 'constants'`, `package: '@art-fixture/registries'`.
- `WHEN root constants are extracted THEN exposes their names and declarations` — `constants` equals `['FACTORIES', 'CONSTRUCT_PARSERS', 'BLOCK_TYPES']`; `symbols.declared.BLOCK_TYPES` has `kind: 'constant'`, `node.type` equal to `{ kind: 'ref', ref: 'Set', params: [{ kind: 'primitive', primitive: 'string' }] }`, `node.description` equal to `'The set of block node types.'`; `CONSTRUCT_PARSERS` type is an array of `ConstructParserFactory`.
- `WHEN module constants exist in a subdirectory THEN the package entity ignores them` — `constants` does not include `MODULE_CONSTANT`.
- `WHEN the package root has no constants file THEN yields no package entity` — over `src/entities/Package/test/fixtures/no-constants/src/`, zero entities.
- `WHEN composed with the module extractor THEN root constants are claimed by the package entity and module constants by the module` — compose `[createModuleEntityExtractor(), createPackageEntityExtractor()]` over `src/entities/Package/test/fixtures/src/`; expect one entity of type `package` named `constants` and one entity of type `module` named `module` whose `constants` is `['MODULE_CONSTANT']`; no other entities.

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

### Step `5 / 5` — Commit `add-package-constants-extractor`

---

#### Commit: `add-package-constants-extractor`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(purrfiles-extract): Add package constants extractor.

- Extract package-root constants.ts into a package entity named constants.
```

Stage only changes under `$EXTRACT/src/` made by this iteration (including the `uniqueDeclarations` refactor in Module/Construct). Format first:

```bash
cd $EXTRACT && npm run lint:fix
```

The pre-commit hook runs `npm run peer:check` and `npm run ci` at the repository root; they must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that `npm run ci` passes in `$EXTRACT/` and at `$PURRFILES/` root (via the pre-commit hook), and that `npm run peer:check` passes at `$PURRFILES/` root.
- Verify `createPackageEntityExtractor` is exported from `@noodlestan/purrfiles-extract` and `findConstantsFile` is exported from the utils helpers barrel.
- Verify the integration test assertions in Step `4 / 5` pass, including the root-only claiming and composition with the module extractor.
- Verify the existing `Module` and `Construct` extractor tests still pass unchanged after the `uniqueDeclarations` extraction.
- Verify no package version was changed in this iteration.
- Report according to the "How to Report Back to the Delegator" instructions.
