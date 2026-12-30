# Instructions: `add-records-round-trip-test`

**Plan:** `ergonomic-factories-api`

**Iteration Id:** `add-records-round-trip-test`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `./instructions/add-records-round-trip-test__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `add-records-round-trip-test`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable           | Resolved Path                 | Purpose                               |
| ------------------ | ----------------------------- | ------------------------------------- |
| `$WORKSPACE`       | Current working directory     | Workspace root directory.             |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md` | Checkout where execution takes place. |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`        | Art MD planning package.              |
| `$CODEC`           | `$ART_MD/libs/codec`          | Hosts the acceptance test.            |

## Working Agreements

The plan workflow runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `add-records-round-trip-test`, created `{artefacts}`, thumbs up. If something goes wrong, report the blocker instead of a summary.

## Goals

A consumer-shaped acceptance test proves the records-layer path: build a checkout record from pure data with the named construct factories, serialize it through the codec, parse it back, and assert the heading and field values survive verbatim.

## Mandatory Reading

- Guide: `$ART_MD/_guide.md` — Setting Up, Verifying Completion.
- Conventions: TypeScript — `$ART_MD/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Conventions: Unit Tests — `$ART_MD/node_modules/@noodlestan/conventions-unit-tests/art/index.md`.
- Plan: `$ART_MD_PLANNING/_backlog/6-plan/plan-ergonomic-factories-api/plan.md` — scope and acceptance shape.
- Reference: `$CODEC/src/codec/createArtCodec.test.ts` — the suite being extended (existing parse/serialize/toText usage patterns).
- Reference: `$ART_MD/libs/primitives/src/codec/types.ts` — the `ArtCodec` surface (`serialize`, `parse`, `toText`).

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

**Instructions:** (From `$CODEC/package.json`)

From `$CODEC/`:

```bash
npm run ci # build, lint, and test with coverage
```

### Verifying Completion

**Instructions:** (From `$ART_MD/_guide.md`)

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci # lint, test and build
```

---

## Changes

Add one round-trip test to `$CODEC/src/codec/createArtCodec.test.ts` using the named `@art-md/constructs` factories. Prerequisites: named factories exported (previous iteration) and faithful inline serialization (first iteration) — if either import or serialization fails, stop and REPORT A BLOCKER rather than working around it in the test.

- Step 1 / 3 — Add the round-trip test
- Step 2 / 3 — Verify through the codec suite and the repository
- Step 3 / 3 — Commit `add-records-round-trip-test`

## Steps

### Step `1 / 3` — Add the round-trip test

Edit `$CODEC/src/codec/createArtCodec.test.ts`:

1. Add to the imports from `@art-md/constructs`: `createDocument`, `createFieldInline`, `createNaturalExpression`, `createSectionBlock` (value imports; keep the existing type imports intact).
2. Add a test (name it in the suite's existing `WHEN ...` style) that:
   - Builds the document:
     - `createDocument({ children: [section] })` where `section` is `createSectionBlock({ name: 'Checkout: art-md', depth: 2, children: [repositoryField, locationField, branchField] })`.
     - `repositoryField` = `createFieldInline({ name: 'Repository', children: [createNaturalExpression({ type: 'text', value: 'noodlestan/art-md' })] })`.
     - `locationField` = `createFieldInline({ name: 'Location', children: [createNaturalExpression({ type: 'inlineCode', value: 'checkouts/art-md' })] })`.
     - `branchField` = same shape with `Branch` / `inlineCode` / `main`.
   - Serializes with `createArtCodec().serialize(document)` and asserts the content contains `## Checkout: art-md`, `**Repository:** noodlestan/art-md`, `` **Location:** `checkouts/art-md` ``, and `` **Branch:** `main` ``.
   - Parses the content back with `codec.parse(content)`, takes `result.document`, finds the `SectionBlock`, and asserts its `name` is exactly `'Checkout: art-md'`.
   - For each of the three fields (found by `name` among the section's children), asserts `codec.toText(field)` contains the expected value (`noodlestan/art-md`, `checkouts/art-md`, `main` respectively).
3. Keep assertions on heading text and field values verbatim — heading fidelity is the load-bearing property for records consumers. Do not assert whole-document string equality (whitespace normalisation is not byte-identity).

### Step `2 / 3` — Verify through the codec suite and the repository

From `$CODEC/`: `npm run ci`. Then from `$ART_MD/`: `npm run ci`. Both must pass. If the round-trip assertion fails on fidelity (heading or values mangled), do not weaken the test — fix is out of this iteration's scope; REPORT A BLOCKER with the serialized content and the parsed result.

### Step `3 / 3` — Commit `add-records-round-trip-test`

---

#### Commit: `add-records-round-trip-test`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
test(codec): Add records round-trip acceptance test for named factories.

- Build a checkout record from data, serialize, parse back, assert fidelity.
```

Stage only `$CODEC/src/codec/createArtCodec.test.ts`. Format first with the package's own command:

```bash
cd $CODEC && npm run lint:fix
```

The pre-commit hook runs `npm run ci` at the repository root; it must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that `npm run ci` passes in `$CODEC/` (including the new test) and that the repository-root `npm run ci` passes (via the pre-commit hook).
- Verify the test builds the record exclusively through named `@art-md/constructs` factory imports — no `FACTORIES` lookup, no hand-built construct literals for the built document.
- Report according to the "How to Report Back to the Delegator" instructions.
