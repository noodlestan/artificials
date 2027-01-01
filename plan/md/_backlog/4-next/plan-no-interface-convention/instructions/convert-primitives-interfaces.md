# Instructions: `convert-primitives-interfaces`

**Plan:** `no-interface-convention`

**Iteration Id:** `convert-primitives-interfaces`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/convert-primitives-interfaces__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `convert-primitives-interfaces`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable         | Resolved Path                                                                           | Purpose                                                  |
| ---------------- | --------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| `$WORKSPACE`     | Current working directory                                                               | Workspace root directory.                                |
| `$ART_MD`        | `$WORKSPACE/checkouts/art-md`                                                           | Art MD monorepo checkout.                                |
| `$META_BASELINE` | `$WORKSPACE/temp/art-md-meta-baseline-no-interface`                                     | Scratch copies of pre-conversion `dist/meta.json` files. |
| `$PLAN`          | `$WORKSPACE/checkouts/artificials/plan/md/_backlog/4-next/plan-no-interface-convention` | This plan and its instructions.                          |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `convert-primitives-interfaces`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Convert the five published `interface` declarations in `@art-md/primitives` to `type` aliases while preserving every member, method overload, and JSDoc description, then prove by regenerated meta diff that only `@art-md/primitives` changes and the two constructs map interfaces remain exempt.

## Mandatory Reading

- Guide: `$WORKSPACE/_guide.md` — workspace operations and commit conventions.
- Guide: `$ART_MD/_guide.md` — Art MD setup, extraction, and verification.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Plan: `$PLAN/plan.md` — Interface inventory, evidence, findings, and decisions.
- Source: `$ART_MD/libs/primitives/src/codec/types.ts` — `ArtCodec`.
- Source: `$ART_MD/libs/primitives/src/parser/types.ts` — `ParseResult`.
- Source: `$ART_MD/libs/primitives/src/serializer/types.ts` — `SerializeResult`.
- Source: `$ART_MD/libs/primitives/src/source/types.ts` — `ArtContentSource`, `ArtDocumentSource`.
- Source: `$ART_MD/libs/constructs/src/constructs/types.ts` — exempt `BlockConstructMap` and `InlineConstructMap`; DO NOT edit.
- Source: `$ART_MD/libs/primitives/src/index.ts` and the module barrels — public re-exports must remain unchanged.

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

From `$ART_MD/`:

```bash
npm run extract # regenerates libs/*/dist/meta.json
npm run ci # lint, test, and build (turbo ci depends on extract)
npm run peer:check
```

From `$ART_MD/tests/codec/`:

```bash
npm run test # fixture round-trip against primitives
```

### Verifying Completion

From `$ART_MD/`:

```bash
npm run extract
npm run ci
npm run peer:check
```

---

## Changes

Convert only the five `interface` declarations in `$ART_MD/libs/primitives/src/**/types.ts` to `type` aliases and commit those five source files. Do not bump versions, change exports, edit constructs, or touch the test-harness interfaces yet. Capture a meta baseline and prove the primitives-only diff.

## Steps

Run commands from `$ART_MD/` unless stated otherwise.

### Step `1 / 6` — Capture a pre-conversion meta baseline

```bash
META_BASELINE="$WORKSPACE/temp/art-md-meta-baseline-no-interface"
mkdir -p "$META_BASELINE"
npm run extract
for p in primitives constructs parser serializer codec; do
  cp libs/$p/dist/meta.json "$META_BASELINE/$p.meta.json"
done
git status --short
```

Expected: `git status --short` shows no tracked changes; `$META_BASELINE` holds the five baseline files.

### Step `2 / 6` — Convert the five `interface` declarations

Apply these exact conversions, preserving all JSDoc, `readonly`, optionality, and members:

1. `$ART_MD/libs/primitives/src/serializer/types.ts`:
   - `export interface SerializeResult {` → `export type SerializeResult = {`
   - Keep the closing `}` and change it to `};` (the file currently ends at line 7 with `}`).

2. `$ART_MD/libs/primitives/src/codec/types.ts`:
   - `export interface ArtCodec {` → `export type ArtCodec = {`
   - Keep both `parse(...)` overload signatures and both `serialize(...)` overload signatures verbatim; a type literal supports repeated method signatures and preserves the overloads.
   - Keep `getConstructFactory`, generic `create<C extends ConstructBase = ConstructBase>(...)`, and `toText` verbatim.
   - Close with `};`.

3. `$ART_MD/libs/primitives/src/source/types.ts`:
   - `export interface ArtContentSource {` → `export type ArtContentSource = {`; close with `};`.
   - `export interface ArtDocumentSource {` → `export type ArtDocumentSource = {`; close with `};`.

4. `$ART_MD/libs/primitives/src/parser/types.ts`:
   - `export interface ParseResult {` → `export type ParseResult = {`
   - Close with `};`.

Resulting declarations must be, in shape:

```ts
export type SerializeResult = {
  content: string;
  context: SerializeContext;
};

export type ArtCodec = {
  parse(markdown: string): ParseResult;
  parse(context: ParseContext, markdown: string): ParseResult;
  serialize(document: ArtDocument): SerializeResult;
  serialize(context: SerializeContext, document: ArtDocument): SerializeResult;
  getConstructFactory(name: string): ConstructFactoryFunction | undefined;
  create<C extends ConstructBase = ConstructBase>(name: string, ...args: readonly unknown[]): C;
  toText(construct: ConstructBase): string;
};

export type ArtContentSource = {
  readonly type: string;
  readonly uri: string;
  readonly maybeContent: string | undefined;
  readContent(): Promise<string>;
  writeContent(content: string): Promise<void>;
};

export type ArtDocumentSource = {
  readonly type: string;
  readonly uri: string;
  readonly maybeDocument: ArtDocument | undefined;
  readDocument(): Promise<ArtDocument>;
  writeDocument(doc: ArtDocument): Promise<void>;
};

export type ParseResult = {
  document: ArtDocument;
  context: ParseContext;
};
```

Do NOT edit `$ART_MD/libs/constructs/src/constructs/types.ts`; `BlockConstructMap` and `InlineConstructMap` remain `interface` with their `@conventions-ignore` comments.

### Step `3 / 6` — Regenerate meta and compare against baseline

```bash
npm run extract
node <<'NODE'
const fs = require('node:fs');
const baseline = process.env.META_BASELINE ?? '$WORKSPACE/temp/art-md-meta-baseline-no-interface';
for (const p of ['primitives', 'constructs', 'parser', 'serializer', 'codec']) {
  const before = fs.readFileSync(`${baseline}/${p}.meta.json`, 'utf8');
  const after = fs.readFileSync(`libs/${p}/dist/meta.json`, 'utf8');
  console.log(`${p}: ${before === after ? 'unchanged' : 'CHANGED'}`);
}
const prim = JSON.parse(fs.readFileSync('libs/primitives/dist/meta.json', 'utf8'));
const names = ['ArtCodec', 'ParseResult', 'SerializeResult', 'ArtContentSource', 'ArtDocumentSource'];
const found = {};
for (const entity of prim.entities) {
  for (const [name, decl] of Object.entries(entity.symbols?.declared ?? {})) {
    if (names.includes(name)) found[name] = decl.kind;
  }
}
console.log(found);
const constructs = JSON.parse(fs.readFileSync('libs/constructs/dist/meta.json', 'utf8'));
const maps = {};
for (const entity of constructs.entities) {
  for (const [name, decl] of Object.entries(entity.symbols?.declared ?? {})) {
    if (name.endsWith('ConstructMap')) maps[name] = decl.kind;
  }
}
console.log(maps);
NODE
```

Expected:

- `primitives: CHANGED`; `constructs: unchanged`; `parser: unchanged`; `serializer: unchanged`; `codec: unchanged`.
- The five primitive names report `"kind": "type"` (printed as `type`).
- `BlockConstructMap` and `InlineConstructMap` report `interface`.
- The five primitive descriptions and member lists are still present in `libs/primitives/dist/meta.json`.

If another package's meta changes materially, STOP and REPORT A BLOCKER with the diff.

### Step `4 / 6` — Run validation

From `$ART_MD/`:

```bash
npm run ci
npm run peer:check
```

From `$ART_MD/tests/codec/`:

```bash
npm run test
```

Expected: all pass, and no test snapshot changes are needed (the declarations are type-only).

### Step `5 / 6` — Commit the primitives conversion

Stage ONLY these five files:

- `$ART_MD/libs/primitives/src/codec/types.ts`
- `$ART_MD/libs/primitives/src/parser/types.ts`
- `$ART_MD/libs/primitives/src/serializer/types.ts`
- `$ART_MD/libs/primitives/src/source/types.ts`

(That is four files for five declarations: `ArtContentSource` and `ArtDocumentSource` share `source/types.ts`.)

Create the commit:

```bash
git -C $ART_MD commit \
  --only libs/primitives/src/codec/types.ts libs/primitives/src/parser/types.ts libs/primitives/src/serializer/types.ts libs/primitives/src/source/types.ts \
  -m "refactor(primitives): Use type aliases instead of interfaces." \
  -m "- Convert ArtCodec, ParseResult, SerializeResult, ArtContentSource, and ArtDocumentSource."
```

Verify:

```bash
git -C $ART_MD show --stat --oneline HEAD
git -C $ART_MD status --short
```

Expected: commit changes exactly the four files above; no version or CHANGELOG changes.

### Step `6 / 6` — Final checks

```bash
grep -RnE --include='*.ts' --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=.git '^\s*(export\s+)?interface\s+' libs/primitives || true
grep -RnE --include='*.ts' --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=.git '^\s*(export\s+)?interface\s+' libs/constructs
```

Expected: no interface declarations in `libs/primitives`; the only two in `libs/constructs` remain `BlockConstructMap` and `InlineConstructMap` with their `@conventions-ignore` comments.

## Final Verification

- Verify that the `convert-primitives-interfaces` commit was executed and NOT pushed according to its `NOPUSH` policy.
- Verify all five primitive contracts are `type` aliases, all five are still exported through their module barrels and `libs/primitives/src/index.ts`, and `ArtCodec` retains its two `parse` and two `serialize` overload signatures.
- Verify no `libs/constructs` file changed and both `@conventions-ignore` annotations remain.
- Verify `npm run ci` and `npm run peer:check` pass in `$ART_MD/`, and `npm run test` passes in `$ART_MD/tests/codec/`.
- Report according to the "How to Report Back to the Delegator" instructions.
