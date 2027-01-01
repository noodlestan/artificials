# Instructions: `release-primitives-package`

**Plan:** `no-interface-convention`

**Iteration Id:** `release-primitives-package`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/release-primitives-package__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `release-primitives-package`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable      | Resolved Path                                                                           | Purpose                         |
| ------------- | --------------------------------------------------------------------------------------- | ------------------------------- |
| `$WORKSPACE`  | Current working directory                                                               | Workspace root directory.       |
| `$ART_MD`     | `$WORKSPACE/checkouts/art-md`                                                           | Art MD monorepo checkout.       |
| `$PRIMITIVES` | `$ART_MD/libs/primitives`                                                               | Package to release as `0.0.12`. |
| `$PLAN`       | `$WORKSPACE/checkouts/artificials/plan/md/_backlog/4-next/plan-no-interface-convention` | This plan and its instructions. |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `release-primitives-package`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Prepare `@art-md/primitives@0.0.12` with a CHANGELOG entry and synced lockfile, using the released convention of one `release(primitives): 0.0.12.` commit containing ONLY `package.json` + `CHANGELOG.md` followed by a separate `package-lock.json` commit; then stop at the publish pause for the user to run `npm publish`. Do not bump or republish any other Art MD package.

## Mandatory Reading

- Guide: `$WORKSPACE/_guide.md` — workspace operations and commit conventions.
- Guide: `$ART_MD/_guide.md` — Art MD setup, extraction, and verification.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Plan: `$PLAN/plan.md` — Evidence, Findings, Decisions, and release sequence.
- Source: `$PRIMITIVES/package.json` — version `0.0.11`, scripts (no `prepack`), files.
- Source: `$PRIMITIVES/CHANGELOG.md` — existing CHANGELOG format.
- Source: `$ART_MD/package.json` — root conventions pin now `0.3.0`.
- Source: `$ART_MD/libs/constructs/package.json`, `$ART_MD/libs/parser/package.json`, `$ART_MD/libs/serializer/package.json`, `$ART_MD/libs/codec/package.json` — versions that MUST NOT change.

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

### Verifying Completion

From `$ART_MD/`:

```bash
npm run extract
npm run ci
npm run peer:check
```

---

## Changes

Bump `@art-md/primitives` from `0.0.11` to `0.0.12`, add the CHANGELOG entry, sync the lockfile, create the two release commits, and pause for the user to publish. Only `$PRIMITIVES/package.json` + `$PRIMITIVES/CHANGELOG.md` go in the release commit; only `$ART_MD/package-lock.json` goes in the lockfile commit.

## Steps

Run commands from `$ART_MD/` unless stated otherwise.

### Step `1 / 7` — Pre-flight checks

Confirm the tree is clean and versions are as expected:

```bash
git -C $ART_MD status --short
for p in primitives constructs parser serializer codec; do
  node -p "'$p ' + require('./libs/$p/package.json').version"
done
node -p "'codec-tests ' + require('./tests/codec/package.json').version"
```

Expected:

- `primitives 0.0.11`
- `constructs 0.0.12`
- `parser 0.0.11`
- `serializer 0.0.9`
- `codec 0.0.8`
- `codec-tests 0.0.4`

If unrelated changes exist, do not discard them; stage only the explicit paths below. Confirm the previous conversion commits are present:

```bash
git -C $ART_MD log --oneline -6
```

Expected includes `refactor(codec-tests): Use type aliases instead of interfaces.` and `refactor(primitives): Use type aliases instead of interfaces.`.

### Step `2 / 7` — Bump primitives and draft CHANGELOG

1. Edit `$PRIMITIVES/package.json`: `"version": "0.0.11"` → `"version": "0.0.12"`.
2. Prepend this section to `$PRIMITIVES/CHANGELOG.md`, above `## 0.0.11`:

   ```md
   ## 0.0.12

   ### Changed

   - **Type declarations:** `ArtCodec`, `ParseResult`, `SerializeResult`, `ArtContentSource`, and `ArtDocumentSource` are declared as `type` aliases instead of `interface` declarations.
   ```

3. Do NOT edit any other package's `package.json` or `CHANGELOG.md`.

### Step `3 / 7` — Sync lockfile and regenerate meta

Run:

```bash
npm install # sync package-lock.json
npm run extract # refresh all libs/*/dist/meta.json
```

Verify the primitives meta is current and the five contracts are `type` declarations:

```bash
node <<'NODE'
const fs = require('node:fs');
const meta = JSON.parse(fs.readFileSync('libs/primitives/dist/meta.json', 'utf8'));
const names = ['ArtCodec', 'ParseResult', 'SerializeResult', 'ArtContentSource', 'ArtDocumentSource'];
const found = {};
for (const entity of meta.entities) {
  for (const [name, decl] of Object.entries(entity.symbols?.declared ?? {})) {
    if (names.includes(name)) found[name] = { kind: decl.kind, hasDescription: Boolean(decl.node?.description) };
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

- All five primitives names report `"kind": "type"` and `"hasDescription": true`.
- `BlockConstructMap` and `InlineConstructMap` report `"interface"`.

### Step `4 / 7` — Commit `release-primitives` (ONLY package.json + CHANGELOG.md)

1. Stage ONLY:

   - `$PRIMITIVES/package.json`
   - `$PRIMITIVES/CHANGELOG.md`

2. Create the commit:

   ```bash
   git -C $ART_MD commit \
     --only libs/primitives/package.json libs/primitives/CHANGELOG.md \
     -m "release(primitives): 0.0.12." \
     -m "- Convert public contracts from interface to type aliases."
   ```

3. Verify the commit contains ONLY those two files:

   ```bash
   git -C $ART_MD show --stat --oneline HEAD
   ```

### Step `5 / 7` — Commit `update-lockfile-primitives`

1. Stage ONLY:

   - `$ART_MD/package-lock.json`

2. Verify the staged diff is the lockfile sync for `@art-md/primitives` `0.0.12`:

   ```bash
   git -C $ART_MD diff --cached -- package-lock.json | head -80
   ```

3. Create the commit:

   ```bash
   git -C $ART_MD commit \
     --only package-lock.json \
     -m "chore(art-md): Update package-lock.json for primitives 0.0.12."
   ```

4. Verify:

   ```bash
   git -C $ART_MD show --stat --oneline HEAD
   ```

   Expected: only `package-lock.json` changed.

### Step `6 / 7` — Verify release artifacts

Run from `$ART_MD/`:

```bash
git log --oneline -8
for p in primitives constructs parser serializer codec; do
  node -p "'$p ' + require('./libs/$p/package.json').version"
done
node -p "'codec-tests ' + require('./tests/codec/package.json').version"
npm run extract
npm pack --dry-run --workspace @art-md/primitives 2>&1 | grep -E "dist/meta.json|name:|version:"
npm run ci
npm run peer:check
```

Expected:

- Latest commits are `release(primitives): 0.0.12.` followed by `chore(art-md): Update package-lock.json for primitives 0.0.12.`.
- Versions: `primitives 0.0.12`, `constructs 0.0.12`, `parser 0.0.11`, `serializer 0.0.9`, `codec 0.0.8`, `codec-tests 0.0.4`.
- `npm pack --dry-run` lists `dist/meta.json` for `@art-md/primitives@0.0.12`.
- `npm run ci` and `npm run peer:check` pass.
- `git -C $ART_MD status --short` has no uncommitted changes from this work.

### Step `7 / 7` — Pause for the user to publish

Confirm `@art-md/primitives@0.0.12` is NOT yet published:

```bash
npm view @art-md/primitives@0.0.12 version 2>&1 || true
```

Expected: a not-found/404 response.

**STOP HERE. Do NOT run `npm publish`.** Hand the release to the user:

```bash
cd $PRIMITIVES && npm publish
```

Note: `$PRIMITIVES/package.json` has no `prepack: npm run extract`; `npm run extract` has just been run so `dist/meta.json` is fresh for the publish. Report both commit hashes, the verification outcome, and state that the publish pause is reached. The Art MD Website pin bump is a separate artificials-web handoff and is not executed by this plan.

## Final Verification

- Verify that both commits were executed and NOT pushed according to their `NOPUSH` policy.
- Verify the release commit contains ONLY `$PRIMITIVES/package.json` and `$PRIMITIVES/CHANGELOG.md`.
- Verify the lockfile update is a separate commit containing ONLY `$ART_MD/package-lock.json`.
- Verify `$PRIMITIVES/package.json` is `0.0.12` and `$PRIMITIVES/CHANGELOG.md` has the `0.0.12` entry.
- Verify `constructs` is still `0.0.12`, `parser` is still `0.0.11`, `serializer` is still `0.0.9`, `codec` is still `0.0.8`, and `codec-tests` is still `0.0.4`.
- Verify `libs/primitives/dist/meta.json` contains the five contracts as `type` with descriptions.
- Verify `@art-md/primitives@0.0.12` is not yet published (`npm view` 404).
- Report according to the "How to Report Back to the Delegator" instructions and stop at the publish pause.
