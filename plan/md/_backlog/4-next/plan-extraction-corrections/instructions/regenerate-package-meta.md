# Instructions: `regenerate-package-meta`

**Plan:** `extraction-corrections`

**Iteration Id:** `regenerate-package-meta`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/regenerate-package-meta__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `regenerate-package-meta`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable           | Resolved Path                                                  | Purpose                                                      |
| ------------------ | -------------------------------------------------------------- | ------------------------------------------------------------ |
| `$WORKSPACE`       | Current working directory                                      | Workspace root directory.                                    |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md`                                  | Art MD monorepo checkout where extraction runs.              |
| `$ART_MD_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/md`                     | Planning package holding this plan.                          |
| `$PLAN`            | `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections` | This plan and its instructions.                              |
| `$BASELINE`        | `$WORKSPACE/temp/art-md-meta-baseline`                         | Gitignored scratch directory for pre-regeneration snapshots. |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `regenerate-package-meta`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

All five Art MD libraries extract against `@noodlestan/purrfiles-extract@0.0.4` (and parser against `@purrception/lang-ts-extract@0.2.0`), `libs/constructs/scripts/extract.ts` composes `createPackageEntityExtractor()`, and a per-package baseline diff proves the material-change classification: primitives, constructs, and parser are material; serializer and codec are additive-only (`constants: []`) and not material.

## Mandatory Reading

This section lists the documentation and reference files the sub-agent needs to read before making changes.

- Guide: `$WORKSPACE/_guide.md` — Setting Up, Writing Commit Message, Verifying Completion.
- Guide: `$ART_MD/_guide.md` — Setting Up, Verifying Step, Verifying Completion.
- Conventions: TypeScript — `$ART_MD/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Plan: `$PLAN/plan.md` — Summary, Evidence, Findings, Decisions, and this iteration.
- Plan: `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections/plan.md` — the `createPackageEntityExtractor()` and `constants` contract consumed here.
- Source: `$ART_MD/libs/primitives/scripts/extract.ts`, `$ART_MD/libs/constructs/scripts/extract.ts`, `$ART_MD/libs/parser/scripts/extract.ts`, `$ART_MD/libs/serializer/scripts/extract.ts`, `$ART_MD/libs/codec/scripts/extract.ts` — the five extract compositions.
- Source: `$ART_MD/libs/constructs/src/constants.ts` — package-root registries extracted by the new package extractor.
- Source: `$ART_MD/libs/parser/src/mdast/constants.ts` — module-level `BLOCK_TYPES` constant.
- Reference: `$ART_MD/turbo.json` and `$ART_MD/lefthook.yml` — `extract` task and pre-commit clean/ci behaviour.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$ART_MD/_guide.md`)

Run from the repository root (`$ART_MD/`):

```bash
npm ci # to install dependencies.
```

### Writing Commit Message

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the message following the rules defined there.

### Verifying Step

**Instructions:** (From `$ART_MD/_guide.md`)

From the repository root (`$ART_MD/`):

```bash
npm run extract # turbo run extract: regenerates libs/*/dist/meta.json
npm run lint:fix # auto-fix formatting
npm run lint # prettier check
npm run ci # lint, test and build (ci depends on extract)
npm run peer:check # enforces Noodlestan commons conventions
```

### Verifying Completion

**Instructions:** (From `$ART_MD/_guide.md`)

Runs automatically on pre-commit hook (from `$ART_MD/`):

```bash
npm run ci # lint, test and build
npm run peer:check # enforces Noodlestan commons conventions
```

---

## Changes

Bump the extraction pins in all five libraries, compose the package constants extractor in constructs, regenerate all five meta files, and prove by diff which packages materially changed. No version bump in this iteration (the release iteration owns versions).

- Step 1 / 8 — Snapshot the pre-regeneration baseline
- Step 2 / 8 — Bump extraction pins in all five libraries
- Step 3 / 8 — Compose the package constants extractor in constructs
- Step 4 / 8 — Install and verify the published toolchain versions
- Step 5 / 8 — Regenerate all five meta files
- Step 6 / 8 — Diff against baseline and classify material changes
- Step 7 / 8 — Verify meta contents for the three material packages
- Step 8 / 8 — Commit `regenerate-package-meta`

## Steps

Run commands from `$ART_MD/` unless stated otherwise.

### Step `1 / 8` — Snapshot the pre-regeneration baseline

The previous iteration's pre-commit hook already ran `npm run extract` with the current pins, but refresh and snapshot explicitly:

```bash
npm run extract
mkdir -p $BASELINE
for p in primitives constructs parser serializer codec; do
  cp libs/$p/dist/meta.json "$BASELINE/$p.before.json"
done
ls -l "$BASELINE"
```

All five snapshot files MUST exist and be non-empty. If `npm run extract` fails, STOP and REPORT A BLOCKER with the failing package's output.

### Step `2 / 8` — Bump extraction pins in all five libraries

Edit the `devDependencies` of these five manifests:

- `$ART_MD/libs/primitives/package.json`: `"@noodlestan/purrfiles-extract": "0.0.3"` → `"0.0.4"`.
- `$ART_MD/libs/constructs/package.json`: `"@noodlestan/purrfiles-extract": "0.0.2"` → `"0.0.4"`.
- `$ART_MD/libs/parser/package.json`: `"@noodlestan/purrfiles-extract": "0.0.1"` → `"0.0.4"`; `"@purrception/lang-ts-extract": "0.1.1"` → `"0.2.0"`.
- `$ART_MD/libs/serializer/package.json`: `"@noodlestan/purrfiles-extract": "0.0.1"` → `"0.0.4"`.
- `$ART_MD/libs/codec/package.json`: `"@noodlestan/purrfiles-extract": "0.0.1"` → `"0.0.4"`.

Do not change any other dependency, version, or script in this step.

### Step `3 / 8` — Compose the package constants extractor in constructs

Only `libs/constructs/src/constants.ts` exists at a package root (verify with `find libs -path '*/src/*' -name 'constants.ts' -not -path '*node_modules*'`; the other matches are `constructs/src/private/fields/constants.ts`, ignored by `private`, and `parser/src/mdast/constants.ts`, a module-level file). If any other library has `src/constants.ts`, add the extractor there as well and record it in the report.

In `$ART_MD/libs/constructs/scripts/extract.ts`:

- Add `createPackageEntityExtractor` to the `@noodlestan/purrfiles-extract` import.
- Add `createPackageEntityExtractor()` to the `extractors` array, alongside the module and construct extractors:

```ts
extractors: [
	createModuleEntityExtractor({ ignore: ['private', 'test', 'constructs'] }),
	createConstructEntityExtractor({ root: 'constructs' }),
	createPackageEntityExtractor(),
],
```

Do not change the module or construct extractor options.

### Step `4 / 8` — Install and verify the published toolchain versions

Run from `$ART_MD/`:

```bash
npm install
node -p "require('./node_modules/@noodlestan/purrfiles-extract/package.json').version"
node -p "require('./node_modules/@purrception/lang-ts-extract/package.json').version"
```

Expected output: `0.0.4` and `0.2.0`, in that order. If either version is not published or does not match, STOP and REPORT A BLOCKER with the version output (the upstream purrfiles/purrception publish pauses must clear first).

### Step `5 / 8` — Regenerate all five meta files

Run from `$ART_MD/`:

```bash
npm run extract
```

Expected: five `Wrote : …/libs/<pkg>/dist/meta.json` lines, one per package, with no errors. Confirm all five files exist and are newer than the baseline:

```bash
ls -l libs/*/dist/meta.json
```

### Step `6 / 8` — Diff against baseline and classify material changes

Run this Node script from `$ART_MD/` to classify each package. It ignores only the additive empty `constants: []` field added to module entities; any other added, removed, or changed entity is reported as material.

```bash
BASELINE="$BASELINE" node - <<'EOF'
const fs = require('node:fs');
const pkgs = ['primitives', 'constructs', 'parser', 'serializer', 'codec'];
const index = meta => new Map(meta.entities.map(e => [`${e.type}:${e.name}`, e]));
const stripAdditive = entity => {
  const copy = JSON.parse(JSON.stringify(entity));
  if (copy.type === 'module' && Array.isArray(copy.constants) && copy.constants.length === 0) {
    delete copy.constants;
  }
  return copy;
};
for (const p of pkgs) {
  const before = JSON.parse(fs.readFileSync(`${process.env.BASELINE}/${p}.before.json`, 'utf8'));
  const after = JSON.parse(fs.readFileSync(`libs/${p}/dist/meta.json`, 'utf8'));
  const b = index(before);
  const a = index(after);
  const added = [...a.keys()].filter(k => !b.has(k));
  const removed = [...b.keys()].filter(k => !a.has(k));
  const changed = [...b.keys()]
    .filter(k => a.has(k))
    .filter(k => JSON.stringify(stripAdditive(b.get(k))) !== JSON.stringify(stripAdditive(a.get(k))));
  console.log(p, JSON.stringify({ added, removed, changed }));
}
EOF
```

Also prove serializer and codec changed only by additive empty constants (byte diff lines):

```bash
for p in serializer codec; do
  echo "== $p"
  diff -u "$BASELINE/$p.before.json" "libs/$p/dist/meta.json" | grep '^+' | grep -v '^+++' | sort | uniq -c
done
```

Expected classification, which you MUST record verbatim in the report:

| Package    | Expected `added`/`removed`/`changed`                                               | Classification | Version action    |
| ---------- | ---------------------------------------------------------------------------------- | -------------- | ----------------- |
| primitives | no added/removed; changed modules holding the 5 interface descriptions (4 modules) | material       | bump to `0.0.11`  |
| constructs | added `package:constants`; changed 4 parser-factory constructs                     | material       | bump to `0.0.12`  |
| parser     | no added/removed; changed `module:parse` and `module:mdast`                        | material       | bump to `0.0.11`  |
| serializer | no added/removed/changed (only `"constants": []` lines in byte diff)               | non-material   | no bump (`0.0.9`) |
| codec      | no added/removed/changed (only `"constants": []` lines in byte diff)               | non-material   | no bump (`0.0.8`) |

If the classification differs from the table (for example serializer or codec has a changed/added/removed entity, or primitives/constructs/parser is reported non-material), STOP and REPORT A BLOCKER with the script output and the byte diff; the release iteration expects this fixed set.

### Step `7 / 8` — Verify meta contents for the three material packages

Run this Node assertion script from `$ART_MD/`. Every check MUST pass.

```bash
node - <<'EOF'
const fs = require('node:fs');
const read = p => JSON.parse(fs.readFileSync(`libs/${p}/dist/meta.json`, 'utf8'));
const fail = msg => {
  throw new Error(msg);
};
const declarations = meta =>
  meta.entities.flatMap(e => Object.values(e.symbols?.declared ?? {}));

const primitives = read('primitives');
const pDecls = Object.fromEntries(declarations(primitives).map(d => [d.name, d]));
const expectedInterfaces = {
  ArtCodec: 'Parses markdown to an `ArtDocument` and serializes it back, over a named construct registry.',
  ParseResult: 'The `ArtDocument` a parse produced, paired with the `ParseContext` it was built from.',
  SerializeResult:
    'The serialized markdown `content` paired with the `SerializeContext` it was produced with.',
  ArtContentSource: 'Reads and writes raw markdown content at a `uri`.',
  ArtDocumentSource:
    'Reads and writes an `ArtDocument` at a `uri`, parsing and serializing through a codec.',
};
for (const [name, desc] of Object.entries(expectedInterfaces)) {
  const decl = pDecls[name];
  if (!decl || decl.kind !== 'interface') fail(`primitives ${name}: not an interface`);
  if (decl.node?.description !== desc) fail(`primitives ${name}: description mismatch: ${decl.node?.description}`);
}

const constructs = read('constructs');
const pkg = constructs.entities.find(e => e.type === 'package' && e.name === 'constants');
if (!pkg) fail('constructs: missing package entity constants');
if (JSON.stringify(pkg.constants) !== JSON.stringify(['FACTORIES', 'CONSTRUCT_PARSERS', 'DEFAULT_CONSTRUCT_PARSER', 'CONSTRUCT_SERIALIZERS'])) {
  fail(`constructs: constants mismatch: ${JSON.stringify(pkg.constants)}`);
}
for (const name of pkg.constants) {
  const decl = pkg.symbols.declared[name];
  if (!decl || decl.kind !== 'constant') fail(`constructs: ${name} is not a constant declaration`);
  if (!decl.node?.type) fail(`constructs: ${name} has no type`);
}
const cDecls = declarations(constructs);
const parserFactoryHints = {
  createFieldBlockParser: ['Creates the `FieldBlock` parser', 'captures label', 'integrator that nests them'],
  createFieldInlineParser: ['Creates the `FieldInline` parser', 'captures inline label'],
  createNaturalBlockParser: ['Creates the `NaturalBlock` parser', 'captures unclaimed block content'],
  createSectionBlockParser: ['Creates the `SectionBlock` parser', 'captures headings', 'integrator that nests content under them'],
};
for (const [name, hints] of Object.entries(parserFactoryHints)) {
  const decl = cDecls.find(d => d.name === name && d.kind === 'function');
  if (!decl) fail(`constructs: missing function ${name}`);
  const desc = String(decl.node?.description ?? '');
  for (const hint of hints) if (!desc.includes(hint)) fail(`constructs ${name}: description missing "${hint}": ${desc}`);
}

const parser = read('parser');
const mdast = parser.entities.find(e => e.name === 'mdast');
if (!mdast) fail('parser: missing mdast entity');
if (JSON.stringify(mdast.constants) !== JSON.stringify(['BLOCK_TYPES'])) {
  fail(`parser: mdast constants mismatch: ${JSON.stringify(mdast.constants)}`);
}
const blockTypes = mdast.symbols.declared.BLOCK_TYPES;
if (!blockTypes || blockTypes.kind !== 'constant') fail('parser: BLOCK_TYPES is not a constant declaration');
if (JSON.stringify(blockTypes.node.type) !== JSON.stringify({ kind: 'ref', ref: 'Set', params: [{ kind: 'primitive', primitive: 'string' }] })) {
  fail(`parser: BLOCK_TYPES type mismatch: ${JSON.stringify(blockTypes.node.type)}`);
}
if (!String(blockTypes.node.description ?? '').includes('The set of mdast node types that carry block-level content.')) {
  fail(`parser: BLOCK_TYPES description mismatch: ${blockTypes.node.description}`);
}
const parseDecl = parser.entities.find(e => e.name === 'parse').symbols.declared.parse;
const parseDesc = String(parseDecl.node.description ?? '');
if (!parseDesc.includes('@art-md/primitives:parser/context#ParseContext')) fail('parser: parse description not qualified');
if (parseDesc.includes('@art-md/primitives:context#ParseContext')) fail('parser: parse description still has stale token');

for (const p of ['serializer', 'codec']) {
  const meta = read(p);
  for (const e of meta.entities) {
    if (e.type === 'module' && (!Array.isArray(e.constants) || e.constants.length !== 0)) {
      fail(`${p}: module ${e.name} expected empty constants, got ${JSON.stringify(e.constants)}`);
    }
  }
}
console.log('meta assertions: OK');
EOF
```

Expected output: `meta assertions: OK`.

### Step `8 / 8` — Commit `regenerate-package-meta`

---

#### Commit: `regenerate-package-meta`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(art-md): Bump purrfiles-extract to 0.0.4 and compose package extractor.

- Pin @purrception/lang-ts-extract@0.2.0 in parser and regenerate all meta.
```

Stage only:

- `$ART_MD/libs/primitives/package.json`
- `$ART_MD/libs/constructs/package.json`
- `$ART_MD/libs/parser/package.json`
- `$ART_MD/libs/serializer/package.json`
- `$ART_MD/libs/codec/package.json`
- `$ART_MD/libs/constructs/scripts/extract.ts`
- `$ART_MD/package-lock.json`

Do not stage `dist/` (gitignored) or any other file. Do not push.

The pre-commit hook runs `npm run clean`, `npm run peer:check`, and `npm run ci` (which depends on `extract`); they must pass and will leave fresh `libs/*/dist/meta.json` files after the commit.

## Final Verification

- Verify that the commit was executed and NOT pushed according to the commit's policy (`NOPUSH`).
- Verify all five manifests pin `@noodlestan/purrfiles-extract` `0.0.4`, and `libs/parser/package.json` pins `@purrception/lang-ts-extract` `0.2.0`.
- Verify `libs/constructs/scripts/extract.ts` composes `createPackageEntityExtractor()` and no other extract script changed.
- Verify the classification script output matches the expected table (primitives/constructs/parser material; serializer/codec non-material).
- Verify the meta assertion script prints `meta assertions: OK`.
- Verify `npm run ci` and `npm run peer:check` pass at `$ART_MD/` root.
- Verify no package version was changed in this iteration.
- Report according to the "How to Report Back to the Delegator" instructions.
