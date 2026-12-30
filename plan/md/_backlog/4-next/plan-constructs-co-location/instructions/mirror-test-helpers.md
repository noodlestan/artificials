# Instructions: `mirror-test-helpers`

**Plan:** `constructs-co-location`

**Iteration Id:** `mirror-test-helpers`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `./instructions/mirror-test-helpers__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `mirror-test-helpers`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable           | Resolved Path                 | Purpose                               |
| ------------------ | ----------------------------- | ------------------------------------- |
| `$WORKSPACE`       | Current working directory     | Workspace root directory.             |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md` | Checkout where execution takes place. |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`        | Art MD planning package.              |
| `$CONSTRUCTS`      | `$ART_MD/libs/constructs`     | The package being refactored.         |

## Working Agreements

The plan workflow runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `mirror-test-helpers`, created `{artefacts}`, thumbs up. If something goes wrong, report the blocker instead of a summary.

## Goals

`src/test/helpers/` mirrors the new `src/` layout: construct mocks under `test/helpers/constructs/{construct}/`, shared-utility mocks under `test/helpers/private/{fields,mdast,tags}/`, the old `test/helpers/parsers/` tree eliminated, and every unit-test import updated.

## Mandatory Reading

- Guide: `$ART_MD/_guide.md` — Setting Up, Verifying Completion.
- Conventions: TypeScript — `$ART_MD/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Conventions: Package — `$ART_MD/node_modules/@noodlestan/conventions-package/art/index.md`.
- Plan: `$ART_MD_PLANNING/_backlog/4-next/plan-constructs-co-location/plan.md` — decisions on placement-based privacy.
- Reference: `$CONSTRUCTS/_records/package.art` — note the published `./test-helpers/*` subpath export.
- Reference: `$CONSTRUCTS/package.json` — the `exports` map entry `"./test-helpers/*": "./src/test/helpers/*"` and the `files` entry for `src/test/helpers`.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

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

## Changes

Move the four topic-mock groups out of `src/test/helpers/parsers/` into their mirrored locations (`private/{fields,mdast,tags}/` for shared utilities, `constructs/NaturalExpression/` for the from-node mock), update the helper barrels without changing any exported name, and update every unit-test `test/helpers` import for the new unit locations from the previous iterations. Assumes `hoist-shared-utilities` has landed.

- Step 1 / 4 — Move helper files to mirrored locations
- Step 2 / 4 — Update helper barrels
- Step 3 / 4 — Update unit-test imports
- Step 4 / 4 — Commit `mirror-test-helpers`

## Steps

Run all commands from `$CONSTRUCTS/` unless stated otherwise. Use `git mv` for every move.

### Step `1 / 4` — Move helper files to mirrored locations

Construct helper folders already mirror the new layout and stay put (`src/test/helpers/constructs/{FieldBlock,FieldInline,NaturalBlock,NaturalExpression,SectionBlock,Tag}/` with their mocks and fixtures). Move the parser-topic mocks:

```bash
mkdir -p src/test/helpers/private/fields src/test/helpers/private/mdast src/test/helpers/private/tags

git mv src/test/helpers/parsers/fields/stripStrongMock.ts src/test/helpers/private/fields/stripStrongMock.ts
git mv src/test/helpers/parsers/mdast/rawSliceMock.ts src/test/helpers/private/mdast/rawSliceMock.ts
git mv src/test/helpers/parsers/tags/extractTagsMock.ts src/test/helpers/private/tags/extractTagsMock.ts
git mv src/test/helpers/parsers/tags/tagToMdastMock.ts src/test/helpers/private/tags/tagToMdastMock.ts
git mv src/test/helpers/parsers/natural-expression/createNaturalExpressionFromNodeMock.ts src/test/helpers/constructs/NaturalExpression/createNaturalExpressionFromNodeMock.ts
```

Adjust the moved files' own relative imports (what they import from `@art-md/constructs` internals or sibling helpers) to the new depths.

### Step `2 / 4` — Update helper barrels

Read `src/test/helpers/index.ts` and `src/test/helpers/constructs/index.ts` before editing. Update their re-export paths to the moves above — preserving every exported name exactly — add the `createNaturalExpressionFromNodeMock` export to the constructs barrel, and give `src/test/helpers/private/` an `index.ts` barrel if the top-level helpers barrel aggregates topic folders (mirror how `parsers/index.ts` aggregated the old topics: same exported names, new locations). Then delete the emptied tree:

```bash
git rm -r src/test/helpers/parsers
```

Confirm in `$CONSTRUCTS/package.json` that the exports map still reads `"./test-helpers/*": "./src/test/helpers/*"` and the `files` array still includes `src/test/helpers` — both are prefix-based and need no edit. Deep paths under the prefix change; that is expected (see the plan's Follow Ups).

### Step `3 / 4` — Update unit-test imports

Find every test import of the helpers barrel:

```bash
grep -rn "test/helpers" src/constructs src/private src/helpers --include="*.test.ts"
```

For each hit (static imports and dynamic `await import(...)` alike), recompute the relative path from the test file's directory to `src/test/helpers/index.js` at its new depth and update only the path — imported names do not change. Most factory tests moved one level shallower in `move-construct-parts` and parser/serializer tests changed prefix segments, so expect most paths to change by one `../` or by segment names. Run the package lint (`tsc` in Step 4 verification) and fix any stragglers it reports; do not change test logic or assertions.

### Step `4 / 4` — Commit `mirror-test-helpers`

---

#### Commit: `mirror-test-helpers`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
test(constructs): Mirror test-helper layout on the new `src/` layout.

- Move parser-topic mocks under `test/helpers/private/{topic}`.
```

Stage only changes under `$CONSTRUCTS/src/`. Format first with the package's own command:

```bash
cd $CONSTRUCTS && npm run lint:fix
```

The pre-commit hook runs `npm run ci` at the repository root; it must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that `src/test/helpers/parsers/` no longer exists and the helper tree mirrors `src/`: `constructs/{construct}/` for construct mocks, `private/{fields,mdast,tags}/` for shared-utility mocks.
- Verify that no file under `src/` imports a `test/helpers/parsers/` path (`grep -rn "test/helpers/parsers" src/` is empty) and that helper barrel export names are unchanged.
- Verify that `npm run ci` passes in `$CONSTRUCTS/` (build, prettier, eslint, `tsc`, and the full unit suite with coverage — every test that consumes helpers still runs).
- Report according to the "How to Report Back to the Delegator" instructions.
