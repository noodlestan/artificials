# Instructions: `move-construct-parts`

**Plan:** `constructs-co-location`

**Iteration Id:** `move-construct-parts`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `./instructions/move-construct-parts__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `move-construct-parts`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `move-construct-parts`, created `{artefacts}`, thumbs up. If something goes wrong, report the blocker instead of a summary.

## Goals

Each construct's parts live together under `$CONSTRUCTS/src/constructs/{constructName}/` as `factory/`, `parser/`, and `serializer/` subdirectories (only where implemented), with registry and contract types merged into `src/constructs/types.ts`, and the public surface unchanged.

## Mandatory Reading

- Guide: `$ART_MD/_guide.md` — Setting Up, Verifying Completion.
- Conventions: TypeScript — `$ART_MD/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Conventions: Package — `$ART_MD/node_modules/@noodlestan/conventions-package/art/index.md`.
- Plan: `$ART_MD_PLANNING/_backlog/4-next/plan-constructs-co-location/plan.md` — scope, decisions, and target layout.
- Reference: `$CONSTRUCTS/_records/package.art` — package scripts and exports.
- Reference: `$CONSTRUCTS/knowledge/api.md` — the public surface that must not change.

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

Move the per-construct subtrees from `src/factories/`, `src/parser/`, and `src/serializer/` into `src/constructs/{construct}/`, merge the three per-layer type files into `src/constructs/types.ts`, rewrite each construct's `index.ts` to aggregate its parts, and repoint the six existing barrel files at the new locations without changing what they export. Shared utilities (`parser/fields/`, `parser/mdast/`, `parser/tags/`, `parser/document/`, `serializer/tags/`) stay in place in this iteration; they are hoisted next.

- Step 1 / 4 — Move factory and serializer subtrees
- Step 2 / 4 — Move parser subtrees
- Step 3 / 4 — Merge types hub, rewrite construct indexes, repoint barrels
- Step 4 / 4 — Commit `move-construct-parts`

## Steps

Run all commands from `$CONSTRUCTS/` unless stated otherwise. Use `git mv` for every move so history follows the files. Co-located unit tests move with their subtrees.

### Step `1 / 4` — Move factory and serializer subtrees

Create the target directories and move the factory subtrees of all seven constructs:

```bash
for c in Document FieldBlock FieldInline NaturalBlock NaturalExpression SectionBlock Tag; do
  mkdir -p src/constructs/$c
  git mv src/factories/constructs/$c/factory src/constructs/$c/factory
  git mv src/factories/constructs/$c/index.ts src/constructs/$c/index.ts
done
```

Move each construct-level record `types.ts` (all but `Document`, which has none — its record type lives in `@art-md/primitives`):

```bash
for c in FieldBlock FieldInline NaturalBlock NaturalExpression SectionBlock Tag; do
  git mv src/factories/constructs/$c/types.ts src/constructs/$c/types.ts
done
```

Move the serializer subtrees (all but `Tag`, which has no serializer part):

```bash
for c in Document FieldBlock FieldInline NaturalBlock NaturalExpression SectionBlock; do
  mkdir -p src/constructs/$c
  git mv src/serializer/constructs/$c src/constructs/$c/serializer
done
```

### Step `2 / 4` — Move parser subtrees

Move the four parser construct subtrees (including their `private/{processor,integrator,helpers}/` trees and tests):

```bash
for c in FieldBlock FieldInline NaturalBlock SectionBlock; do
  git mv src/parser/constructs/$c src/constructs/$c/parser
done
```

Move the anomalous top-level NaturalExpression parser into its construct:

```bash
git mv src/parser/naturalExpression src/constructs/NaturalExpression/parser
```

Do not move `src/parser/document/`, `src/parser/fields/`, `src/parser/mdast/`, or `src/parser/tags/` in this iteration. `Document` and `Tag` get no `parser/` subdirectory (note 2.1: not all constructs implement all parts).

### Step `3 / 4` — Merge types hub, rewrite construct indexes, repoint barrels

Create `src/constructs/types.ts` by merging, in this order, the contents of `src/factories/types.ts` (registry maps, `Construct` union, `BlockContent`/`InlineContent`), `src/parser/types.ts` (`ConstructProcessor`, `ConstructIntegrator`, `ConstructParser`, `ConstructParserFactory`), and `src/serializer/types.ts` (`ConstructSerializer`, `ConstructSerializerFactory`). Merge the import blocks: the registry section imports each construct record type from `./{Construct}/index.js`; the parser section keeps its `@art-md/primitives` type imports; the serializer section keeps its `mdast` `Node` import. Preserve the `@conventions-ignore` comments on the registry interfaces. Then delete the three original type files.

Rewrite each `src/constructs/{construct}/index.ts` starting from the exports its factory-era index declares today (read the moved file first), keeping every export name and adding the parser/serializer factory exports where the part exists. Target export names:

- `Document`: `createDocument`, `DocumentFactoryData` (no record type, no parser)
- `FieldBlock`: `createFieldBlock`, `FieldBlockFactoryData`, `FieldBlock`, `createFieldBlockParser`, `createFieldBlockToMdast`
- `FieldInline`: `createFieldInline`, `FieldInlineFactoryData`, `FieldInline`, `createFieldInlineParser`, `createFieldInlineToMdast`
- `NaturalBlock`: `createNaturalBlock`, `NaturalBlockFactoryData`, `NaturalBlock`, `createNaturalBlockParser`, `createNaturalBlockToMdast`
- `NaturalExpression`: `createNaturalExpression`, `NaturalExpressionFactoryData`, `NaturalExpression`, `createNaturalExpressionFromNode`, `createNaturalExpressionToMdast`
- `SectionBlock`: `createSectionBlock`, `SectionBlockFactoryData`, `SectionBlock`, `createSectionBlockParser`, `createSectionBlockToMdast`
- `Tag`: `createTag`, `TagFactoryData`, `Tag` (no parser/serializer parts)

Source the factory exports from `./factory/index.js`, parser exports from `./parser/index.js`, serializer exports from `./serializer/index.js`, the record type from `./types.js`, and the factory-data type from `./factory/types.js` — adjusting to the specifier style the moved files already use.

Repoint the six surviving barrel files at the new locations, changing paths only, never the exported names:

- `src/factories/public.ts` and `src/factories/index.ts`: `./constructs/{C}/index.js` → `../constructs/{C}/index.js`; `./types.js` → `../constructs/types.js`.
- `src/parser/public.ts` and `src/parser/index.ts`: construct imports → `../constructs/{C}/index.js`; `./types.js` → `../constructs/types.js`; the `createArtDocumentFromNode` export from `./document/index.js` stays as is in this iteration.
- `src/serializer/public.ts` and `src/serializer/index.ts`: construct imports → `../constructs/{C}/index.js`; `./types.js` → `../constructs/types.js`.

Fix imports inside moved files by running the package lint and following the compiler: factory subtrees moved one level shallower (an import of `../../types.js` from a factory file may now need one more `../`), the `NaturalExpression` parser subtree moved one level deeper, and every import of the deleted per-layer `types.ts` files (notably `Construct` from `factories/index.js` in the old parser/serializer type files' consumers) now resolves to `constructs/types.ts` at the correct relative depth. Do not change any logic, signatures, or test assertions — paths only.

### Step `4 / 4` — Commit `move-construct-parts`

---

#### Commit: `move-construct-parts`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
refactor(constructs): Move construct parts into per-construct directories.

- Group factory, parser, and serializer parts under `src/constructs/{construct}`.
- Merge registry and contract types into `src/constructs/types.ts`.
```

Stage only changes under `$CONSTRUCTS/src/`. Format first with the package's own command:

```bash
cd $CONSTRUCTS && npm run lint:fix
```

The pre-commit hook runs `npm run ci` at the repository root; it must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that `src/factories/constructs/`, `src/parser/constructs/`, `src/parser/naturalExpression/`, and `src/serializer/constructs/` no longer exist, and that every construct directory under `src/constructs/` contains exactly the parts it implemented before (Tag: `factory/` only; Document: no `parser/`).
- Verify that `npm run ci` passes in `$CONSTRUCTS/` (build, prettier, eslint, `tsc`, and the full unit suite with coverage).
- Verify that the root export surface is unchanged: `src/index.ts` still re-exports the same three `public.ts` surfaces and no export name was added or dropped in the barrels (paths only).
- Report according to the "How to Report Back to the Delegator" instructions.
