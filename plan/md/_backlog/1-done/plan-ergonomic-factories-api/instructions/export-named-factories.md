# Instructions: `export-named-factories`

**Plan:** `ergonomic-factories-api`

**Iteration Id:** `export-named-factories`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `./instructions/export-named-factories__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `export-named-factories`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable           | Resolved Path                 | Purpose                               |
| ------------------ | ----------------------------- | ------------------------------------- |
| `$WORKSPACE`       | Current working directory     | Workspace root directory.             |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md` | Checkout where execution takes place. |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`        | Art MD planning package.              |
| `$CONSTRUCTS`      | `$ART_MD/libs/constructs`     | The package gaining named exports.    |

## Working Agreements

The plan workflow runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `export-named-factories`, created `{artefacts}`, thumbs up. If something goes wrong, report the blocker instead of a summary.

## Goals

All seven construct factories and their factory-data types are importable by name from `@art-md/constructs`, alongside the existing `FACTORIES` registry (which is unchanged).

## Mandatory Reading

- Guide: `$ART_MD/_guide.md` — Setting Up, Verifying Completion.
- Conventions: TypeScript — `$ART_MD/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Plan: `$ART_MD_PLANNING/_backlog/6-plan/plan-ergonomic-factories-api/plan.md` — scope and decisions.
- Reference: `$CONSTRUCTS/src/index.ts` — the barrel being extended.
- Reference: `$CONSTRUCTS/knowledge/api.md` — the Construct Factories API section being updated.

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

Add the named value and type exports to `src/index.ts` (additive only), and note them in `knowledge/api.md`. Do not touch `src/constants.ts`, any construct index, or any export that exists today.

- Step 1 / 4 — Add named factory and factory-data exports to the barrel
- Step 2 / 4 — Note the exports in `knowledge/api.md`
- Step 3 / 4 — Verify the built entry exposes the names
- Step 4 / 4 — Commit `export-named-factories`

## Steps

### Step `1 / 4` — Add named factory and factory-data exports to the barrel

Edit `$CONSTRUCTS/src/index.ts`. After the existing `export * from './constants.js';` block (keep its current exports exactly), add one value export and one type export per construct, from each construct's index:

```ts
export { createDocument } from './constructs/Document/index.js';
export { createFieldBlock } from './constructs/FieldBlock/index.js';
export { createFieldInline } from './constructs/FieldInline/index.js';
export { createNaturalBlock } from './constructs/NaturalBlock/index.js';
export { createNaturalExpression } from './constructs/NaturalExpression/index.js';
export { createSectionBlock } from './constructs/SectionBlock/index.js';
export { createTag } from './constructs/Tag/index.js';

export type { DocumentFactoryData } from './constructs/Document/index.js';
export type { FieldBlockFactoryData } from './constructs/FieldBlock/index.js';
export type { FieldInlineFactoryData } from './constructs/FieldInline/index.js';
export type { NaturalBlockFactoryData } from './constructs/NaturalBlock/index.js';
export type { NaturalExpressionFactoryData } from './constructs/NaturalExpression/index.js';
export type { SectionBlockFactoryData } from './constructs/SectionBlock/index.js';
export type { TagFactoryData } from './constructs/Tag/index.js';
```

Do not duplicate the record-type exports that already exist in the barrel (`FieldBlock`, `FieldInline`, etc.), and do not export parser/serializer factories by name — they remain reachable through the registries only.

### Step `2 / 4` — Note the exports in `knowledge/api.md`

In `$CONSTRUCTS/knowledge/api.md`, in the **Construct Factories API** section, after the paragraph introducing the per-construct factory functions (the text ending with the `FieldBlockFactoryData` example), add a sentence stating that all seven factories and their `{Construct}FactoryData` types are exported by name from the package entry, alongside the `FACTORIES` registry. Adjust wording to the document's voice; keep the claim exact (named exports exist; `FACTORIES` remains).

### Step `3 / 4` — Verify the built entry exposes the names

From `$CONSTRUCTS/`:

```bash
npm run build
node -e "import('./dist/index.mjs').then(m => console.log(['createDocument','createFieldBlock','createFieldInline','createNaturalBlock','createNaturalExpression','createSectionBlock','createTag','FACTORIES','CONSTRUCT_PARSERS'].map(n => n + ':' + typeof m[n]).join(' ')))"
```

Expected: every listed name reports `function` except `FACTORIES` and `CONSTRUCT_PARSERS`, which report `object`. If any name is `undefined`, fix the barrel before committing.

### Step `4 / 4` — Commit `export-named-factories`

---

#### Commit: `export-named-factories`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(constructs): Export named construct factories from the package entry.

- Export `{Construct}FactoryData` types alongside the factories.
```

Stage only `$CONSTRUCTS/src/index.ts` and `$CONSTRUCTS/knowledge/api.md` (never `dist/`). Format first with the package's own command:

```bash
cd $CONSTRUCTS && npm run lint:fix
```

The pre-commit hook runs `npm run ci` at the repository root; it must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that `npm run ci` passes in `$CONSTRUCTS/` (build, prettier, eslint, `tsc`, full unit suite).
- Verify the Step 3 node check lists all seven factories as `function` from the built entry.
- Verify that the diff is additive only: no existing export removed, renamed, or reordered in `src/index.ts`; `src/constants.ts` untouched.
- Report according to the "How to Report Back to the Delegator" instructions.
