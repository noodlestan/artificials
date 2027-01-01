# Sub-Agent REPORT (add-package-constants-extractor)

**Plan:** `purrfiles-extraction-corrections`

**Iteration Id:** `add-package-constants-extractor`

**Outcome:** `COMPLETED`

## Evidence

### Changes

#### Commit

- Repository: Purrfiles (`checkouts/purrfiles`), branch `main`
- Hash: `a62454bd7bad40a7f1b1a3c458ae2e3bc8a0c80b`
- Message:

  ```text
  build(purrfiles-extract): Add package constants extractor.

  - Extract package-root constants.ts into a package entity named constants.
  ```

- Policy: `NOPUSH` — commit created, not pushed (`main...origin/main [ahead 3]`).

#### Files changed

| File                                                                                 | Change                                                                                                                                             |
| ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cli/purrfiles-extract/src/utils/helpers/uniqueDeclarations.ts`                      | Extracted the shared first-wins declaration deduplication helper with its doc comment.                                                             |
| `cli/purrfiles-extract/src/utils/helpers/uniqueDeclarations.test.ts`                 | Added unit test covering the first-wins rule.                                                                                                      |
| `cli/purrfiles-extract/src/utils/helpers/findConstantsFile.ts`                       | Added `findConstantsFile` mirroring `findTypesFile`.                                                                                               |
| `cli/purrfiles-extract/src/utils/helpers/index.ts`                                   | Exported `findConstantsFile` and `uniqueDeclarations`.                                                                                             |
| `cli/purrfiles-extract/src/utils/helpers/resolvers.test.ts`                          | Added fixtures/assertions for constants file discovery, absence, and custom extensions.                                                            |
| `cli/purrfiles-extract/src/entities/Module/private/entityExtractor.ts`               | Replaced local `uniqueDeclarations` with the shared helper.                                                                                        |
| `cli/purrfiles-extract/src/entities/Construct/private/entityExtractor.ts`            | Replaced local `uniqueDeclarations` with the shared helper.                                                                                        |
| `cli/purrfiles-extract/src/entities/Package/createPackageEntityExtractor.ts`         | Added `createPackageEntityExtractor` factory and options types.                                                                                    |
| `cli/purrfiles-extract/src/entities/Package/index.ts`                                | Added package barrel export.                                                                                                                       |
| `cli/purrfiles-extract/src/entities/Package/private/entityMatcher.ts`                | Added root-only matcher yielding the `package`/`constants` partial.                                                                                |
| `cli/purrfiles-extract/src/entities/Package/private/entityMatcher.test.ts`           | Added matcher tests for the extraction root and module directories.                                                                                |
| `cli/purrfiles-extract/src/entities/Package/private/fileResolver.ts`                 | Added resolver using `findConstantsFile`, returning `{ constants }` or `undefined`.                                                                |
| `cli/purrfiles-extract/src/entities/Package/private/entityExtractor.ts`              | Extracts unique constants, imported symbols, and declared symbols into a `PackageEntityData`; does not extract `docs`.                             |
| `cli/purrfiles-extract/src/entities/Package/private/index.ts`                        | Added private barrel exports.                                                                                                                      |
| `cli/purrfiles-extract/src/entities/Package/test/fixtures/src/```                    | Added package-root constants fixture (`FACTORIES`, `CONSTRUCT_PARSERS`, `BLOCK_TYPES`) plus `module/` fixture with its own constants.              |
| `cli/purrfiles-extract/src/entities/Package/test/fixtures/no-constants/src/index.ts` | Added package-root fixture without a `constants.ts` file.                                                                                          |
| `cli/purrfiles-extract/src/entities/Package/createPackageEntityExtractor.test.ts`    | Added integration tests for the package entity, declarations, subdirectory isolation, absence, and composition with `createModuleEntityExtractor`. |
| `cli/purrfiles-extract/src/entities/index.ts`                                        | Exported `./Package/index.js`.                                                                                                                     |

#### Deviation from literal instruction content

- `PACKAGE_CONSTANTS_ENTITY_NAME` is declared in `libs/purrfiles-entities/src/constants.ts` but is not exported from the `@noodlestan/purrfiles-entities` package entry point (`libs/purrfiles-entities/src/index.ts` exports only `createMetaService`, `entities`, and `types`). Since staging was restricted to `$EXTRACT/src/`, the matcher defines a local non-exported `const PACKAGE_CONSTANTS_ENTITY_NAME = 'constants';` instead of importing it from the package.
- `PackageEntityExtractorOptions` includes `skipSubDirs?: boolean;` (documented like `Module` and `Construct` options). `DirectoryExtractorOptions` in `@purrception/source-fs` does not declare `skipSubDirs`, and the instructed factory body reads `options.skipSubDirs ?? false`; without adding the option, `tsc --noEmit` failed with `Property 'skipSubDirs' does not exist on type 'PackageEntityExtractorOptions'`.

#### Verification results

From `checkouts/purrfiles/cli/purrfiles-extract/`:

- `npm run lint:fix` — passed (Prettier fixed formatting in `createPackageEntityExtractor.test.ts`; ESLint clean).
- `npm run lint` — passed (Prettier, ESLint, `tsc --noEmit` all clean).
- `npm run test:ci` — passed:
  - Test Files: 11 passed (11)
  - Tests: 56 passed (56)
  - Coverage: Statements 98.91% (182/184), Branches 88.39% (99/112), Functions 100% (46/46), Lines 98.86% (174/176)
- `npm run ci` — passed (lint, build, test with coverage).

From `checkouts/purrfiles/` root:

- `npm run ci` — passed: `Tasks: 2 successful, 2 total`, 0 cached (`@noodlestan/purrfiles-entities` 4 test files / 40 tests passed; `@noodlestan/purrfiles-extract` 11 test files / 56 tests passed).
- `npm run peer:check` — passed: `apply-rules | apply rules | passed with no findings`.

Final checks:

- Built `cli/purrfiles-extract/dist/index.mjs` exports `createPackageEntityExtractor`, `findConstantsFile`, and `uniqueDeclarations`.
- Existing `Module` and `Construct` extractor tests pass unchanged (part of the 56 passing tests).
- No package version changed (`cli/purrfiles-extract/package.json` remains `0.0.3`; `libs/purrfiles-entities/package.json` remains `0.0.2`).
- `git status --porcelain` in `checkouts/purrfiles` after commit: clean.
- Commit not pushed.
- Note: the repository's pre-commit hook is not installed in this checkout (`lefthook` hook absent), so root `npm run ci` and `npm run peer:check` were run manually before committing.

## Blockers

None.

## Feedback

### For the planner

- Step `3 / 5` asks the matcher to use `PACKAGE_CONSTANTS_ENTITY_NAME`, but `@noodlestan/purrfiles-entities` does not export `constants.ts` from its package entry point. Either export `./constants.js` from the entities package in a future iteration or state explicitly that the extractor should use the `'constants'` literal.
- `PackageEntityExtractorOptions` must declare `skipSubDirs?: boolean` for the prescribed factory body (`options.skipSubDirs ?? false`) to type-check; the option type in the instruction only mentioned `extensions`.
