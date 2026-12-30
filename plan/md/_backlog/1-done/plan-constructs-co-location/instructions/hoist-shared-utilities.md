# Instructions: `hoist-shared-utilities`

**Plan:** `constructs-co-location`

**Iteration Id:** `hoist-shared-utilities`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `./instructions/hoist-shared-utilities__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `hoist-shared-utilities`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `hoist-shared-utilities`, created `{artefacts}`, thumbs up. If something goes wrong, report the blocker instead of a summary.

## Goals

Shared utilities live in `src/private/{fields,mdast,tags}/` (including the private `FIELD_TEXT_PATTERN` in `src/private/fields/constants.ts`), the exported registries in `src/constants.ts`, the public non-part unit `createArtDocumentFromNode` in `src/helpers/`, and `src/index.ts` is the sole public barrel with the old `factories/`, `parser/`, and `serializer/` directories (and their `public.ts` barrels) eliminated.

## Mandatory Reading

- Guide: `$ART_MD/_guide.md` — Setting Up, Verifying Completion.
- Conventions: TypeScript — `$ART_MD/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Conventions: Package — `$ART_MD/node_modules/@noodlestan/conventions-package/art/index.md`.
- Plan: `$ART_MD_PLANNING/_backlog/4-next/plan-constructs-co-location/plan.md` — scope and decisions (placement marks privacy; registries assembled in the barrel to avoid a constants↔constructs cycle).
- Reference: `$CONSTRUCTS/_records/package.art` — package scripts and exports.
- Reference: `$CONSTRUCTS/knowledge/api.md` — the public surface that must be preserved.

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

Move the shared utilities out of the per-layer directories into `src/private/{topic}/`, move `FIELD_TEXT_PATTERN` and `createArtDocumentFromNode` to their new homes, delete `src/factories/`, `src/parser/`, and `src/serializer/`, and rewrite `src/index.ts` as the sole barrel preserving today's export surface exactly (registries defined in `src/constants.ts` and re-exported; `FIELD_TEXT_PATTERN` stays private). This iteration assumes `move-construct-parts` has landed.

- Step 1 / 4 — Move utilities, constants, and the public helper
- Step 2 / 4 — Rewrite `src/index.ts` as the sole barrel
- Step 3 / 4 — Repoint imports and delete the old directories
- Step 4 / 4 — Commit `hoist-shared-utilities`

## Steps

Run all commands from `$CONSTRUCTS/` unless stated otherwise. Use `git mv` for every move. Co-located unit tests move with their units.

### Step `1 / 4` — Move utilities, constants, and the public helper

```bash
mkdir -p src/private/fields src/private/mdast src/private/tags src/helpers src/constructs

git mv src/parser/fields/isFieldStrong.ts src/private/fields/isFieldStrong.ts
git mv src/parser/fields/isFieldStrong.test.ts src/private/fields/isFieldStrong.test.ts
git mv src/parser/fields/stripStrong.ts src/private/fields/stripStrong.ts
git mv src/parser/fields/stripStrong.test.ts src/private/fields/stripStrong.test.ts

git mv src/parser/mdast/rawSlice.ts src/private/mdast/rawSlice.ts
git mv src/parser/mdast/rawSlice.test.ts src/private/mdast/rawSlice.test.ts

git mv src/parser/tags/extractTags.ts src/private/tags/extractTags.ts
git mv src/parser/tags/extractTags.test.ts src/private/tags/extractTags.test.ts
git mv src/serializer/tags/tagToMdast.ts src/private/tags/tagToMdast.ts
git mv src/serializer/tags/tagToMdast.test.ts src/private/tags/tagToMdast.test.ts
git mv src/serializer/tags/tagsToMdast.ts src/private/tags/tagsToMdast.ts
git mv src/serializer/tags/tagsToMdast.test.ts src/private/tags/tagsToMdast.test.ts

git mv src/parser/fields/constants.ts src/private/fields/constants.ts
git mv src/parser/fields/constants.test.ts src/private/fields/constants.test.ts

git mv src/parser/document/createArtDocumentFromNode.ts src/helpers/createArtDocumentFromNode.ts
git mv src/parser/document/createArtDocumentFromNode.test.ts src/helpers/createArtDocumentFromNode.test.ts
```

Create `src/helpers/index.ts`:

```ts
export { createArtDocumentFromNode } from './createArtDocumentFromNode.js';
```

### Step `2 / 4` — Create `src/constants.ts` and rewrite `src/index.ts` as the sole barrel

Create `src/constants.ts` defining the registries (imports and constants bullets below), then replace the entire contents of `src/index.ts` with a barrel that re-exports the preserved surface. Structure and content guidance:

- Header comment: keep the existing doc comment's intent ("The `@art-md/constructs` public surface"), updated: one barrel for factories, parsers, serializers, and the document entry point.
- Imports (in `src/constants.ts`): `createDocument`, `createFieldBlock`, `createFieldInline`, `createNaturalBlock`, `createNaturalExpression`, `createSectionBlock`, `createTag` from `./constructs/{Construct}/index.js`; `createFieldBlockParser`, `createFieldInlineParser`, `createNaturalBlockParser`, `createSectionBlockParser` from their construct indexes; the six `create{Construct}ToMdast` serializer factories likewise; `ConstructParserFactory` and `ConstructSerializerFactory` types from `./constructs/types.js`.
- Barrel re-exports (`src/index.ts`): `createArtDocumentFromNode` from `./helpers/index.js`; `export * from './constants.js';`; record types `FieldBlock`, `FieldInline`, `NaturalBlock`, `NaturalExpression`, `SectionBlock`, `Tag` (type-only) from their construct indexes — not `Document`, whose record type (`ArtDocument`) lives in `@art-md/primitives` and was never exported here; `export type * from './constructs/types.js';`.
- Constants defined in `src/constants.ts`, preserving today's exact contents and order:
  - `FACTORIES` — the seven `{ name, factory }` entries (`Document`, `FieldBlock`, `FieldInline`, `NaturalBlock`, `NaturalExpression`, `SectionBlock`, `Tag`).
  - `CONSTRUCT_PARSERS` — `[createFieldBlockParser, createFieldInlineParser, createSectionBlockParser]` (note: `NaturalBlock` is deliberately not in this list).
  - `DEFAULT_CONSTRUCT_PARSER` — `createNaturalBlockParser`.
  - `CONSTRUCT_SERIALIZERS` — the six serializer factories (`Document`, `FieldBlock`, `FieldInline`, `NaturalBlock`, `NaturalExpression`, `SectionBlock`).

Do not add named `create{Construct}` function exports — they are not part of today's root surface (only the `FACTORIES` registry is), and adding them is a separate plan's decision.

### Step `3 / 4` — Repoint imports and delete the old directories

Repoint every import of a moved unit in the surviving tree (`src/constructs/`, `src/private/`, `src/helpers/`, and the tests among them):

- `isFieldStrong`'s import of `FIELD_TEXT_PATTERN` from `./constants.js` is unchanged — both now sit in `src/private/fields/`.
- Imports of `fields/`, `mdast/`, and `tags/` utilities from parser construct `private/` helpers/processors/integrators and from serializer construct files now resolve under `src/private/{fields,mdast,tags}/` at the correct relative depth.
- `createArtDocumentFromNode`'s own imports (primitives and package-internal) resolve from `src/helpers/`; its test's dynamic import of `@art-md/primitives/test-helpers/...` is unchanged.

Then delete what remains of the old layout:

```bash
git rm -r src/factories src/parser src/serializer
```

(`src/factories/types.ts` and the per-layer type files were already deleted in `move-construct-parts`; everything else under the three directories has now moved.) Run the package lint and fix remaining import errors until `tsc` is clean. Paths only — no logic, signature, or assertion changes. A useful check: `grep -rn "from '.*\(factories\|parser\|serializer\)/" src/constructs src/private src/helpers src/index.ts` returns nothing.

### Step `4 / 4` — Commit `hoist-shared-utilities`

---

#### Commit: `hoist-shared-utilities`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
refactor(constructs): Hoist shared utilities to `src/private`; eliminate `public.ts` barrels.

- Move `createArtDocumentFromNode` to `src/helpers` as public API.
- House the exported registries in `src/constants.ts`; make `src/index.ts` the sole barrel.
```

Stage only changes under `$CONSTRUCTS/src/`. Format first with the package's own command:

```bash
cd $CONSTRUCTS && npm run lint:fix
```

The pre-commit hook runs `npm run ci` at the repository root; it must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that `src/` now contains only `index.ts`, `constructs/`, `private/`, `helpers/`, and `test/` — no `factories/`, `parser/`, `serializer/`, or `public.ts` anywhere under `src/`.
- Verify that `npm run ci` passes in `$CONSTRUCTS/` (build, prettier, eslint, `tsc`, and the full unit suite with coverage).
- Verify the preserved public surface: after `npm run build`, the built entry's exports include `FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, `CONSTRUCT_SERIALIZERS`, `createArtDocumentFromNode`, and the contract/registry types (`FIELD_TEXT_PATTERN` is not exported — private to `src/private/fields/`), with the registry contents identical to Step 2's lists.
- Report according to the "How to Report Back to the Delegator" instructions.
