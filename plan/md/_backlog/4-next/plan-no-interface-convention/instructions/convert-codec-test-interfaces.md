# Instructions: `convert-codec-test-interfaces`

**Plan:** `no-interface-convention`

**Iteration Id:** `convert-codec-test-interfaces`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/convert-codec-test-interfaces__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `convert-codec-test-interfaces`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable       | Resolved Path                                                                           | Purpose                                     |
| -------------- | --------------------------------------------------------------------------------------- | ------------------------------------------- |
| `$WORKSPACE`   | Current working directory                                                               | Workspace root directory.                   |
| `$ART_MD`      | `$WORKSPACE/checkouts/art-md`                                                           | Art MD monorepo checkout.                   |
| `$CODEC_TESTS` | `$ART_MD/tests/codec`                                                                   | `@art-md/codec-tests` test harness package. |
| `$PLAN`        | `$WORKSPACE/checkouts/artificials/plan/md/_backlog/4-next/plan-no-interface-convention` | This plan and its instructions.             |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `convert-codec-test-interfaces`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Convert the 7 remaining `interface` declarations in `$CODEC_TESTS/scripts/test/**` to `type` aliases so the Art MD repository has no unnecessary `interface` declarations. These are internal test-harness types; `@art-md/codec-tests` is not version-bumped or published by this plan.

## Mandatory Reading

- Guide: `$WORKSPACE/_guide.md` — workspace operations and commit conventions.
- Guide: `$ART_MD/_guide.md` — Art MD setup and verification.
- Guide: `$ART_MD/tests/codec/_guide.md` — codec-tests setup and test commands.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Plan: `$PLAN/plan.md` — Interface inventory, evidence, and decisions.
- Source: `$CODEC_TESTS/scripts/test/serializer/types.ts` — `SerializerCliArgs`, `SerializeResult`.
- Source: `$CODEC_TESTS/scripts/test/shared/get-fixture-pairs.ts` — `FixturePair`.
- Source: `$CODEC_TESTS/scripts/test/shared/printSummary.ts` — `SummaryOpts`.
- Source: `$CODEC_TESTS/scripts/test/shared/diffLines.ts` — `DiffEntry`.
- Source: `$CODEC_TESTS/scripts/test/parser/types.ts` — `ParserCliArgs`, `ParseResult`.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

Run from `$ART_MD/`:

```bash
npm ci # to install dependencies.
```

### Writing Commit Message

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the message following the rules defined there. Bullet points must be consecutive, with no blank lines between them.

### Verifying Step

From `$CODEC_TESTS/`:

```bash
npm run ci # build, lint, and test-parser/test-serializer
```

From `$ART_MD/`:

```bash
npm run ci
npm run peer:check
```

### Verifying Completion

From `$CODEC_TESTS/`:

```bash
npm run ci
```

From `$ART_MD/`:

```bash
npm run ci
npm run peer:check
```

---

## Changes

Convert the following exported declarations to `type` aliases without changing their members or names:

| File                                                    | Interfaces                             |
| ------------------------------------------------------- | -------------------------------------- |
| `$CODEC_TESTS/scripts/test/serializer/types.ts`         | `SerializerCliArgs`, `SerializeResult` |
| `$CODEC_TESTS/scripts/test/shared/get-fixture-pairs.ts` | `FixturePair`                          |
| `$CODEC_TESTS/scripts/test/shared/printSummary.ts`      | `SummaryOpts`                          |
| `$CODEC_TESTS/scripts/test/shared/diffLines.ts`         | `DiffEntry`                            |
| `$CODEC_TESTS/scripts/test/parser/types.ts`             | `ParserCliArgs`, `ParseResult`         |

Do not rename these files or symbols, and do not change `@art-md/codec-tests` `package.json`/`CHANGELOG.md`.

## Steps

Run commands from `$ART_MD/` unless stated otherwise.

### Step `1 / 4` — Convert the 7 test interfaces

For each declaration, change:

```ts
export interface Name {
  // members
}
```

to:

```ts
export type Name = {
  // members
};
```

Preserve every property, optionality, and type exactly. In particular:

- `$CODEC_TESTS/scripts/test/serializer/types.ts`: `SerializerCliArgs` has `doWriteDebug`, `filterFixture`, `fixturesDir`; `SerializeResult` has `durationMs`, `success`, optional `error`.
- `$CODEC_TESTS/scripts/test/shared/get-fixture-pairs.ts`: `FixturePair` has `input` and optional `snapshot`.
- `$CODEC_TESTS/scripts/test/shared/printSummary.ts`: `SummaryOpts` has `fixturesTotal`, `tested`, `totalTimeMs`, `operationTimeMs`, `operationLabel`, `failed`.
- `$CODEC_TESTS/scripts/test/shared/diffLines.ts`: `DiffEntry` has `line`, `expected`, `actual`.
- `$CODEC_TESTS/scripts/test/parser/types.ts`: `ParserCliArgs` has `doWrite`, `doWriteDebug`, `filterFixture`, `fixturesDir`; `ParseResult` has `success`, optional `document`, optional `error`, `durationMs`.

### Step `2 / 4` — Verify no interface remains in the test harness

Run:

```bash
grep -RnE --include='*.ts' --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=.git '^\s*(export\s+)?interface\s+' $CODEC_TESTS || true
```

Expected: no matches.

### Step `3 / 4` — Validate

From `$CODEC_TESTS/`:

```bash
npm run ci
```

From `$ART_MD/`:

```bash
npm run ci
npm run peer:check
```

Expected: all pass, fixture tests unchanged.

### Step `4 / 4` — Commit the test-harness conversion

Stage ONLY these five files:

- `$CODEC_TESTS/scripts/test/serializer/types.ts`
- `$CODEC_TESTS/scripts/test/shared/get-fixture-pairs.ts`
- `$CODEC_TESTS/scripts/test/shared/printSummary.ts`
- `$CODEC_TESTS/scripts/test/shared/diffLines.ts`
- `$CODEC_TESTS/scripts/test/parser/types.ts`

Create the commit:

```bash
git -C $ART_MD commit \
  --only tests/codec/scripts/test/serializer/types.ts tests/codec/scripts/test/shared/get-fixture-pairs.ts tests/codec/scripts/test/shared/printSummary.ts tests/codec/scripts/test/shared/diffLines.ts tests/codec/scripts/test/parser/types.ts \
  -m "refactor(codec-tests): Use type aliases instead of interfaces."
```

Verify:

```bash
git -C $ART_MD show --stat --oneline HEAD
git -C $ART_MD status --short
```

Expected: commit changes exactly those five files; no version, CHANGELOG, or published meta changes.

## Final Verification

- Verify that the `convert-codec-test-interfaces` commit was executed and NOT pushed according to its `NOPUSH` policy.
- Verify all 7 named declarations are `type` aliases and retain their members.
- Verify no `interface` declaration remains under `$CODEC_TESTS` and that `@art-md/codec-tests` version remains `0.0.4`.
- Verify `npm run ci` passes in `$CODEC_TESTS/` and `$ART_MD/`, and `npm run peer:check` passes in `$ART_MD/`.
- Report according to the "How to Report Back to the Delegator" instructions.
