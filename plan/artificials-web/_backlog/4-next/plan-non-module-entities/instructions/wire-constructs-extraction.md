# Instructions: `wire-constructs-extraction`

**Plan:** `non-module-entities`

**Iteration Id:** `wire-constructs-extraction`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `./instructions/wire-constructs-extraction__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `wire-constructs-extraction`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable                    | Resolved Path                       | Purpose                                |
| --------------------------- | ----------------------------------- | -------------------------------------- |
| `$WORKSPACE`                | Current working directory           | Workspace root directory.              |
| `$ART_MD`                   | `$WORKSPACE/checkouts/art-md`       | Checkout where execution takes place.  |
| `$CONSTRUCTS`               | `$ART_MD/libs/constructs`           | The package whose extraction is wired. |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web` | This plan's home.                      |

## Working Agreements

The plan workflow runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `wire-constructs-extraction`, created `{artefacts}`, thumbs up. If something goes wrong, report the blocker instead of a summary.

## Goals

`@art-md/constructs` extraction emits seven `construct` entities with correct per-part symbols (and no fragment modules), ready to ship in the next constructs publish.

## Mandatory Reading

- Guide: `$ART_MD/_guide.md` — Setting Up, Verifying Completion.
- Plan: `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-non-module-entities/plan.md` — Draft IA (decided D1–D5) and this iteration.
- Reference: `$CONSTRUCTS/scripts/extract.ts` — the composition being changed.
- Reference: `$CONSTRUCTS/package.json` — scripts (`extract`, `ci`) and the `purrfiles-extract` pin.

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
npm run extract # regenerate dist/meta.json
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

Rewire `$CONSTRUCTS/scripts/extract.ts` to compose the construct extractor with the module extractor (constructs root claimed once, as constructs), bump the `purrfiles-extract` pin to `0.0.2`, regenerate `dist/meta.json`, verify the part matrix, then bump `@art-md/constructs` to `0.0.11` (CHANGELOG entry included) and align downstream `@art-md/constructs` pins to `0.0.11` in `parser`/`serializer`/`codec` manifests **without** republishing those packages (their published artifacts keep working against `0.0.10`; this only keeps the workspace consistent). Publishing `@art-md/constructs@0.0.11` itself is a later, separately greenlit step — do not publish anything in this iteration.

- Step 1 / 5 — Rewire the extract composition and pin
- Step 2 / 5 — Regenerate meta and verify the part matrix
- Step 3 / 5 — Bump constructs to 0.0.11; align downstream pins
- Step 4 / 5 — Verify the repository
- Step 5 / 5 — Commit `wire-constructs-extraction`

## Steps

Run commands from `$ART_MD/` unless stated otherwise.

### Step `1 / 5` — Rewire the extract composition and pin

In `$CONSTRUCTS/package.json`: set `@noodlestan/purrfiles-extract` devDependency to `"0.0.2"`.

Rewrite `$CONSTRUCTS/scripts/extract.ts` composition (keep the file-writing tail unchanged):

```ts
import {
  createConstructEntityExtractor,
  createModuleEntityExtractor,
} from '@noodlestan/purrfiles-extract';
import { extractEntitiesFromFileSystem } from '@purrception/source-fs';

// ...
const extracted = await extractEntitiesFromFileSystem({
  rootDir: 'src/',
  extractors: [
    createModuleEntityExtractor({ ignore: ['private', 'test', 'constructs'] }),
    createConstructEntityExtractor({ root: 'constructs' }),
  ],
  meta: { package: '@art-md/constructs' },
});
```

Then run `npm install` at `$ART_MD/` root to sync the lockfile. Confirm `node_modules/@noodlestan/purrfiles-extract` (or the hoisted copy) resolves version `0.0.2` and exports `createConstructEntityExtractor`; if the import fails, STOP and REPORT A BLOCKER with the resolution output.

### Step `2 / 5` — Regenerate meta and verify the part matrix

From `$CONSTRUCTS/`:

```bash
npm run extract
node -e "
const m = require('./dist/meta.json');
const cs = m.entities.filter(e => e.type === 'construct');
console.log('constructs:', cs.map(c => c.name + ':' + Object.keys(c.parts).sort().join('+')).sort().join(' '));
console.log('modules:', m.entities.filter(e => e.type === 'module').map(e => e.name).sort().join(' '));
const fb = cs.find(c => c.name === 'FieldBlock');
console.log('FieldBlock factory:', fb?.parts.factory?.functions, 'parser:', fb?.parts.parser?.functions, 'serializer:', fb?.parts.serializer?.functions);
console.log('Tag parts:', Object.keys(cs.find(c => c.name === 'Tag')?.parts ?? {}));
console.log('Document parts:', Object.keys(cs.find(c => c.name === 'Document')?.parts ?? {}).sort());
"
```

Expected: exactly 7 construct entities — `Document` (factory+serializer), `FieldBlock`/`FieldInline`/`NaturalBlock`/`NaturalExpression`/`SectionBlock` (factory+parser+serializer), `Tag` (factory only); modules contain `helpers` and no `factory`/`parser`/`serializer`/`constructs` fragment names. If the matrix differs, do not hand-edit `dist/meta.json` — investigate the extractor composition and REPORT A BLOCKER with this output if unresolved.

### Step `3 / 5` — Bump constructs to 0.0.11; align downstream pins

- `$CONSTRUCTS/package.json`: `"version": "0.0.11"`. Leave every `@art-md/*` dependency range as its exact pin (align only the constructs pins below — primitives stays `0.0.9`).
- `$CONSTRUCTS/CHANGELOG.md`: add a `## 0.0.11` section above `## 0.0.10`:

  ```md
  ## 0.0.11

  ### Changed

  - **Extraction** — `dist/meta.json` now emits `construct` entities with per-part symbols (`factory`/`parser`/`serializer`) instead of per-directory fragment modules; `helpers` remains a module entity.
  ```

- In `libs/parser/package.json`, `libs/serializer/package.json`, `libs/codec/package.json`: set `"@art-md/constructs"` pin to `"0.0.11"`. Do not bump those packages' own versions and do not add CHANGELOG entries for them (no republish in this iteration).
- Run `npm install` at `$ART_MD/` root to sync the lockfile, and delete any nested registry copies it may leave (`libs/*/node_modules/@art-md/` directories that are not symlinks) then re-run `npm install` if nested copies of `@art-md/constructs@0.0.10` appear — workspace resolution must point at local `0.0.11` source for Step 4.

### Step `4 / 5` — Verify the repository

From `$ART_MD/`: `npm run ci`. All 12 turbo tasks must pass (downstream packages resolve local constructs `0.0.11`; runtime code is unchanged from `0.0.10` except meta). If ci fails on version resolution, fix pins/lock per Step 3; if it fails on extraction output, REPORT A BLOCKER with the failing task output.

### Step `5 / 5` — Commit `wire-constructs-extraction`

---

#### Commit: `wire-constructs-extraction`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository. Publishing is forbidden in this iteration.

**Message:**

```text
build(constructs): Extract constructs as construct entities.

- Bump `@art-md/constructs` to 0.0.11; align downstream constructs pins.
```

Stage only: `$CONSTRUCTS/scripts/extract.ts`, `$CONSTRUCTS/package.json`, `$CONSTRUCTS/CHANGELOG.md`, `libs/parser/package.json`, `libs/serializer/package.json`, `libs/codec/package.json`, and `package-lock.json` at `$ART_MD/` root. Never stage `dist/`. Format first:

```bash
cd $ART_MD && npm run lint:fix
```

The pre-commit hook runs `npm run ci` at the repository root; it must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`), and that nothing was published (`npm view @art-md/constructs@0.0.11 version` still 404s).
- Verify Step 2's expected part matrix in the regenerated `dist/meta.json` before committing.
- Verify `npm run ci` passes at `$ART_MD/` root (hook output).
- Verify the commit contains no `dist/` files and no downstream version bumps (`git show --stat HEAD`).
- Report according to the "How to Report Back to the Delegator" instructions.
