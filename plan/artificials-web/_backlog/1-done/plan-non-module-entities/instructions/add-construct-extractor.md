# Instructions: `add-construct-extractor`

**Plan:** `non-module-entities`

**Iteration Id:** `add-construct-extractor`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `./instructions/add-construct-extractor__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `add-construct-extractor`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable                    | Resolved Path                       | Purpose                                      |
| --------------------------- | ----------------------------------- | -------------------------------------------- |
| `$WORKSPACE`                | Current working directory           | Workspace root directory.                    |
| `$PURRFILES`                | `$WORKSPACE/checkouts/purrfiles`    | Checkout where execution takes place.        |
| `$EXTRACT`                  | `$PURRFILES/cli/purrfiles-extract`  | The package gaining the construct extractor. |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web` | This plan's home.                            |

## Working Agreements

The plan workflow runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `add-construct-extractor`, created `{artefacts}`, thumbs up. If something goes wrong, report the blocker instead of a summary.

## Goals

`@noodlestan/purrfiles-extract` can extract construct entities (with per-part symbols) from a configured constructs root, so a package with `src/constructs/{construct}/{factory,parser,serializer}/` layout emits construct entities instead of fragment modules.

## Mandatory Reading

- Guide: `$PURRFILES/_guide.md` — Setting Up, Verifying Completion.
- Conventions: TypeScript — `$PURRFILES/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Conventions: Unit Tests — `$PURRFILES/node_modules/@noodlestan/conventions-unit-tests/art/index.md`.
- Plan: `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-non-module-entities/plan.md` — Draft IA (decided), Decisions D1–D5.
- Reference: `$EXTRACT/src/entities/Module/` — `createModuleEntityExtractor.ts` and `private/{entityMatcher,fileResolver,entityExtractor}.ts`, the structure to mirror; plus its tests for fixture style.
- Reference: `$EXTRACT/src/utils/helpers/` — `findIndexFile`, `findModuleEntryFile`, `findModuleSourceFiles`, `findTypesFile`, `sourceFiles.ts` (signatures take a `DirectoryExtractContext`).
- Reference: `@purrception/source-fs` types in `$PURRFILES/node_modules/@purrception/source-fs/dist/contexts/types.d.ts` — `DirectoryExtractContext` (`readDir`, `hasDir`, `dirMeta`) and `createDirectoryExtractContext` for building part sub-contexts.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$PURRFILES/_guide.md`)

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Verifying Step

**Instructions:** (From `$EXTRACT/package.json`)

From `$EXTRACT/`:

```bash
npm run ci # build, lint, and test with coverage
```

### Verifying Completion

**Instructions:** (From `$PURRFILES/_guide.md`)

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci # lint, then every package's ci
```

---

## Changes

Create the `Construct/` extractor mirroring `Module/` (factory + private matcher/resolver/extractor), export it, and cover it with matcher unit tests and a vendored-fixture integration test. Claim-exclusion stays at composition level: document in the factory's doc comment that consumers must add the constructs root to the module extractor's `ignore` list (as the following iteration does in `@art-md/constructs`).

- Step 1 / 4 — Create the construct extractor (matcher, resolver, extractor)
- Step 2 / 4 — Export it; document composition claim-exclusion
- Step 3 / 4 — Tests with a vendored fixture
- Step 4 / 4 — Commit `add-construct-extractor`

## Steps

Run commands from `$EXTRACT/` unless stated otherwise. The construct entity types come from the previous iteration (`@noodlestan/purrfiles-entities` workspace link provides them; if the import fails, that iteration has not landed — stop and REPORT A BLOCKER).

### Step `1 / 4` — Create the construct extractor

Create `src/entities/Construct/createConstructEntityExtractor.ts` mirroring `createModuleEntityExtractor.ts`:

- Options type: `DirectoryExtractorOptions<ConstructEntityPartial, ConstructEntityFiles, ConstructEntityData>` plus `{ root?: string; parts?: ConstructPartKind[]; extensions?: string[]; ignore?: string[] }` with defaults `root = 'constructs'`, `parts = ['factory', 'parser', 'serializer']`.
- Factory returns `defineDirectoryExtractor({ match, resolve, extract, skipSubDirs })` wired to the private modules below (pass options through). Doc comment must state the composition contract: consumers pair this extractor with `createModuleEntityExtractor({ ignore: [..., root] })` so construct directories are claimed once, as constructs.

Create `src/entities/Construct/private/entityMatcher.ts` (`createEntityMatcher({ root, ignore })`):

- Split `ctx.dirMeta.relative` into segments; match only when there are exactly two segments and the first equals the configured root. The second segment is the construct name. Apply the same ignore check as the module matcher.
- Return `createConstructEntityPartial(createEntityPartial('construct', name, packageName), ctx.dirMeta.path, undefined)` — constructs are a peer owning kind, `module` stays `undefined`.

Create `src/entities/Construct/private/fileResolver.ts`:

- Construct index: `findIndexFile(ctx, extensions) ?? findModuleEntryFile(ctx, extensions)` on the construct directory context.
- For each configured part kind: if `ctx.hasDir(partKind)`, build the part context with `createDirectoryExtractContext(ctx.fsContext, await ctx.readDir(partKind))` and resolve that part's `index`/`types`/`functions` with the same find helpers as the module resolver.
- If no index and no parts resolved, return `undefined` (not a construct). Otherwise return `{ index, parts }` with only the present parts.

Create `src/entities/Construct/private/entityExtractor.ts` (mirror `Module`'s `entityExtractor`, including its `uniqueDeclarations` helper — reuse or replicate locally in `private/`):

- Create the entity extract context from the construct context/partial as the module extractor does.
- Docs: extract from the construct index file when present (program over the construct directory files: index + part files).
- Per part present: create a program for the part directory (`createProgramFilesContext(partDirPath, partCtx.readFile)` — obtain the part context the same way as the resolver), extract functions/types with the part's files, dedupe declarations, and collect `functions` names plus `symbols` (`extractImportedSymbols` + `indexDeclaredSymbols`).
- Compose the entity: `{ ...partial, ...docs, parts, functions: <aggregated part function names in parts order>, symbols: <aggregated imported/declared across parts, first part wins on key collision> }`.

Create `src/entities/Construct/private/index.ts` and `src/entities/Construct/index.ts` with the same `// @index(…)` header pattern as `Module/`.

### Step `2 / 4` — Export it; document composition claim-exclusion

- Add `export * from './Construct/index.js';` to `src/entities/index.ts`.
- Ensure the factory doc comment (Step 1) states the pairing requirement with the module extractor's `ignore` list including the constructs root.

### Step `3 / 4` — Tests with a vendored fixture

- Matcher tests (mirror `Module/private/entityMatcher.test.ts` and its context mocking): direct child of root matches with name = directory; the root itself, a part subdirectory (`constructs/FieldBlock/factory`), a nested path (`constructs/FieldBlock/parser/private`), and a different root do not match.
- Extractor integration test (mirror `createModuleEntityExtractor.test.ts`'s approach but with a **vendored fixture tree inside this package** — e.g. `src/entities/Construct/test/fixtures/` with a minimal `constructs/Widget/{index.ts, factory/{index.ts,createWidget.ts,types.ts}, parser/{index.ts,createWidgetParser.ts}}` and a factory-only `constructs/Tag/`): run `extractEntitiesFromFileSystem` (or the extractor directly, mirroring the module test) and assert one `construct` entity per fixture construct, `Widget` has `factory`+`parser` parts with the expected function names, `Tag` has only `factory`. The fixture must not import from outside this package (in particular not from `$ART_MD`).
- Do not modify the existing module extractor test or its fixture situation in this iteration.

### Step `4 / 4` — Commit `add-construct-extractor`

---

#### Commit: `add-construct-extractor`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(purrfiles-extract): Add construct entity extractor.

- Discover constructs by configured root; extract per-part symbols.
```

Stage only changes under `$EXTRACT/src/`. Format first with the package's own command:

```bash
cd $EXTRACT && npm run lint:fix
```

The pre-commit hook runs `npm run ci` at the repository root; it must pass for the commit to be created. Note: in this workspace `createModuleEntityExtractor.test.ts` passes because the sibling `art-md` checkout exists; a purrfiles-only clone failure there is pre-existing and out of scope.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that `npm run ci` passes in `$EXTRACT/` and at the repository root (via the pre-commit hook).
- Verify the fixture test proves the part matrix (multi-part construct and factory-only construct) with no imports reaching outside `$PURRFILES`.
- Verify the module extractor is unchanged (its tests unmodified and green).
- Report according to the "How to Report Back to the Delegator" instructions.
