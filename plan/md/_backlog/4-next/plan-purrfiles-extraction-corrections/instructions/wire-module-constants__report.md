# Sub-Agent REPORT (wire-module-constants)

**Plan:** `purrfiles-extraction-corrections`

**Iteration Id:** `wire-module-constants`

**Outcome:** `COMPLETED`

## Evidence

### Changes

#### Commit

- Repository: Purrfiles (`checkouts/purrfiles`), branch `main`
- Hash: `332572da88c0b73a78badbb3d7f9c4a19106b1f9`
- Message:

  ```text
  build(purrfiles-extract): Extract module constants into entity data.

  - Wire program.extractConstants in the module entity extractor.
  ```

- Policy: `NOPUSH` — commit created, not pushed (`main...origin/main [ahead 2]`).

#### Files changed

| File                                                                                                     | Change                                                                                                                                                                                                                                                                             |
| -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `cli/purrfiles-extract/package.json`                                                                     | Bumped `@purrception/lang-ts-extract` pin `0.1.1` → `0.2.0`.                                                                                                                                                                                                                       |
| `package-lock.json`                                                                                      | Synced by `npm install` after the pin bump (adds `@purrception/lang-ts-extract@0.2.0` and its `@purrception/lang-ts@0.2.0` dependency; removes the now-deduped nested `libs/purrfiles-entities/node_modules/@purrception/lang-ts` entry).                                          |
| `cli/purrfiles-extract/src/entities/Module/private/entityExtractor.ts`                                   | Replaced the temporary `constants: []` stub: calls `program.extractConstants(files.functions)`, passes constants to `indexDeclaredSymbols(functions, types, constants)`, and sets `constants: constants.map(constant => constant.name)`.                                           |
| `cli/purrfiles-extract/src/entities/Module/private/entityExtractor.test.ts`                              | New end-to-end test file with 5 tests covering constants names vs functions, `symbols.declared` constant declarations (`BLOCK_TYPES` `Set<string>` + JSDoc, `REGISTRY` array of `RegistryEntry`), interface JSDoc (same file and sibling types file), and typed arrow-const JSDoc. |
| `cli/purrfiles-extract/src/entities/Module/test/fixtures/src/registry/{types.ts,constants.ts,index.ts}`  | New vendored `registry` fixture module.                                                                                                                                                                                                                                            |
| `cli/purrfiles-extract/src/entities/Module/test/fixtures/src/parser/{types.ts,createParser.ts,index.ts}` | New vendored `parser` fixture module.                                                                                                                                                                                                                                              |

#### Deviation from literal instruction content

- The fixture file `registry/constants.ts` needed one added line, `// eslint-disable-next-line @typescript-eslint/no-unused-vars`, immediately before the non-exported `const PRIVATE_CONSTANT = 'private';`. Without it `npm run lint` failed with `'PRIVATE_CONSTANT' is assigned a value but never used  @typescript-eslint/no-unused-vars` (1 error). The constant stays non-exported and unreferenced, so extraction behaviour is unchanged.
- Tests assert declarations with `expect(...).toMatchObject(...)` (repo idiom) instead of accessing union-typed `declaration.node.type` directly; all required fields (including exact `node.type` and descriptions) are asserted.

#### Verification results

From `cli/purrfiles-extract/`:

- `npm run lint:fix` — passed (Prettier: all matched files use Prettier code style; ESLint clean).
- `npm run ci` — passed: lint (prettier + eslint + `tsc --noEmit`), build, and `vitest run --coverage`.
  - Test Files: 8 passed (8)
  - Tests: 45 passed (45) — includes 5 new tests in `src/entities/Module/private/entityExtractor.test.ts`
  - Coverage: Statements 98.17% (161/164), Branches 87% (87/100), Functions 100% (39/39), Lines 98.08% (154/157)

From `checkouts/purrfiles/` root:

- `npm run ci` — passed: `Tasks: 2 successful, 2 total`, 0 cached.
- `npm run peer:check` — passed: `apply-rules | apply rules | passed with no findings`.

API check (`@purrception/lang-ts-extract`):

- `node_modules/@purrception/lang-ts-extract/package.json` version: `0.2.0`.
- `ProgramAPI.extractConstants` present in `dist/program/types.d.ts`; `extractConstantsFromProgram` present in `dist/extractors/extractConstantsFromProgram.d.ts`.

Final checks:

- `findModuleSourceFiles.ts`, `findTypesFile.ts`, and `Module/private/fileResolver.ts`: unchanged (empty `git diff --name-only`).
- No package version changed (`cli/purrfiles-extract/package.json` version remains `0.0.3`; only the dependency pin changed).
- `git status --porcelain` in `checkouts/purrfiles` after commit: clean.
- Commit not pushed.

## Blockers

None.

## Feedback

- **For the planner:** the Step `3 / 5` fixture snippet for `registry/constants.ts` contains an intentionally unused non-exported `PRIVATE_CONSTANT`; under the repository's ESLint config (`@typescript-eslint/no-unused-vars` = error) it requires an eslint-disable comment in the fixture. Worth including that line in the instruction snippet in future plans.
