# Instructions: `release-typescript-conventions`

**Plan:** `no-interface-convention`

**Iteration Id:** `release-typescript-conventions`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/release-typescript-conventions__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `release-typescript-conventions`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable          | Resolved Path                                                                           | Purpose                         |
| ----------------- | --------------------------------------------------------------------------------------- | ------------------------------- |
| `$WORKSPACE`      | Current working directory                                                               | Workspace root directory.       |
| `$CONVENTIONS`    | `$WORKSPACE/checkouts/conventions`                                                      | Conventions monorepo checkout.  |
| `$CONVENTIONS_TS` | `$CONVENTIONS/packages/typescript`                                                      | Package to release as `0.3.0`.  |
| `$PLAN`           | `$WORKSPACE/checkouts/artificials/plan/md/_backlog/4-next/plan-no-interface-convention` | This plan and its instructions. |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `release-typescript-conventions`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Prepare `@noodlestan/conventions-typescript@0.3.0` with the reworked No Interface convention, create the release commit with ONLY `packages/typescript/package.json` and `packages/typescript/CHANGELOG.md`, commit the generated metadata and lockfile separately, and stop at the publish pause for the user to run `npm publish`.

## Mandatory Reading

- Guide: `$WORKSPACE/_guide.md` — workspace operations and commit conventions.
- Guide: `$CONVENTIONS/packages/typescript/_guide.md` — package layout and verification.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Plan: `$PLAN/plan.md` — Evidence, Findings, Decisions, and release mechanics.
- Source: `$CONVENTIONS_TS/package.json` — version `0.2.0`, files, lint-only `ci`.
- Source: `$CONVENTIONS_TS/CHANGELOG.md` — existing CHANGELOG format.
- Source: `$CONVENTIONS/package.json` — root scripts including `generate:package-index` and `check:package-index`.
- Source: `$CONVENTIONS/scripts/check-package-index/index.ts` — proves `meta/conventions.json` and `packages/index.md` must be in sync with package versions.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

Run from `$CONVENTIONS/`:

```bash
npm ci # to install dependencies.
```

### Writing Commit Message

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the message following the rules defined there. Bullet points must be consecutive, with no blank lines between them.

### Verifying Step

From `$CONVENTIONS_TS/`:

```bash
npm run lint
```

From `$CONVENTIONS/`:

```bash
npm run generate:package-index # updates meta/conventions.json and packages/index.md
npm run ci # lint, scripts tests, package-index check, turbo ci
npm run peer:check
```

### Verifying Completion

From `$CONVENTIONS_TS/`:

```bash
npm run lint
```

From `$CONVENTIONS/`:

```bash
npm run ci
npm run peer:check
```

---

## Changes

Bump `@noodlestan/conventions-typescript` from `0.2.0` to `0.3.0` and create the release commits. Generated metadata changes because `npm run ci` runs `npm run check:package-index`, which regenerates `$CONVENTIONS/meta/conventions.json` and `$CONVENTIONS/packages/index.md` from each package's `package.json` and `npm info` version. The release commit itself must remain ONLY `package.json` + `CHANGELOG.md`; use `--no-verify` only for that two-file release commit so the generated metadata can land in the next commit. Do not publish anything.

## Steps

Run commands from `$CONVENTIONS/` unless stated otherwise.

### Step `1 / 7` — Pre-flight checks

Confirm the working tree is clean and the expected versions are present:

```bash
git -C $CONVENTIONS status --short
git -C $CONVENTIONS log --oneline -4
node -p "require('$CONVENTIONS_TS/package.json').version"
```

Expected: clean tree (apart from unrelated user changes you must not discard), package version `0.2.0`. If unrelated changes exist, do not discard them; stage only the explicit paths below.

Confirm the previous iteration is present:

```bash
grep -n "Prefer \`type\` declarations" $CONVENTIONS_TS/art/src/types.md
grep -n "interface" $CONVENTIONS_TS/art/src/explicit-code.md || true
```

Expected: the first command matches the summary; the second returns no matches.

### Step `2 / 7` — Bump version and draft CHANGELOG

1. Edit `$CONVENTIONS_TS/package.json`: `"version": "0.2.0"` → `"version": "0.3.0"`.
2. Prepend this section to `$CONVENTIONS_TS/CHANGELOG.md`, above `## 0.2.0`:

   ```md
   ## 0.3.0

   ### Changed

   - **Types / No Interface** – Prefer `type` declarations and allow `interface` only where declaration merging is required.
   - **Explicit Code / Boolean Naming** – Replace `interface` examples with `type` declarations to match No Interface.
   ```

3. Do NOT edit `$CONVENTIONS_TS/_records/package.art` (its `Version` is pre-existing drift at `0.1.1`; out of scope).
4. Do NOT edit any other package's `package.json` or dependency pins in this iteration.

### Step `3 / 7` — Sync lockfile and generated metadata

1. Run from `$CONVENTIONS/`:

   ```bash
   npm install # sync package-lock.json for the workspace package version bump
   npm run generate:package-index # regenerate meta/conventions.json and packages/index.md
   npm run ci
   npm run peer:check
   ```

2. Verify the generated metadata shows the new package version and still shows the published version from the registry:

   ```bash
   node -e "
   const fs = require('node:fs');
   const meta = JSON.parse(fs.readFileSync('$CONVENTIONS/meta/conventions.json', 'utf8'));
   const entry = meta.find(p => p.name === '@noodlestan/conventions-typescript');
   console.log(entry);
   "
   grep -n "conventions-typescript" $CONVENTIONS/packages/index.md
   ```

   Expected before publish: `entry.version` is `0.3.0`; the package index row for TypeScript shows Version `0.3.0` and Published `0.2.0`.

3. Verify `git status --short` shows edited `packages/typescript/package.json`, `packages/typescript/CHANGELOG.md`, `meta/conventions.json`, `packages/index.md`, and `package-lock.json` (plus no unrelated changes from this work). Note: `package-lock.json` is expected to gain nested registry `@noodlestan/conventions-typescript@0.2.0` entries under `packages/jsx` and `packages/typescript-testing` because those workspace consumers remain pinned to `0.2.0` and are out of scope; do NOT edit their `package.json` pins.

### Step `4 / 7` — Commit `release-typescript` (ONLY package.json + CHANGELOG.md)

1. Stage ONLY:

   - `$CONVENTIONS_TS/package.json`
   - `$CONVENTIONS_TS/CHANGELOG.md`

2. Create the commit without running the pre-commit index check, because the intentionally separate generated-metadata commit has not landed yet:

   ```bash
   git -C $CONVENTIONS commit --no-verify \
     --only packages/typescript/package.json packages/typescript/CHANGELOG.md \
     -m "release(typescript): 0.3.0." \
     -m "- Allow interface where declaration merging is required; align Boolean Naming examples."
   ```

3. Verify the commit contains ONLY the two files:

   ```bash
   git -C $CONVENTIONS show --stat --oneline HEAD
   ```

   Expected: exactly `packages/typescript/package.json` and `packages/typescript/CHANGELOG.md`.

### Step `5 / 7` — Commit `sync-conventions-meta-typescript`

1. Stage ONLY:

   - `$CONVENTIONS/meta/conventions.json`
   - `$CONVENTIONS/packages/index.md`

2. Commit (hooks enabled; `check:package-index` must pass because the generated files are now staged and match):

   ```bash
   git -C $CONVENTIONS commit \
     --only meta/conventions.json packages/index.md \
     -m "configs(conventions): Sync generated package metadata for typescript 0.3.0."
   ```

3. Verify the commit contains ONLY those two files and `npm run ci` passes at the time of the commit.

### Step `6 / 7` — Commit `update-lockfile-typescript`

1. Stage ONLY:

   - `$CONVENTIONS/package-lock.json`

2. Commit:

   ```bash
   git -C $CONVENTIONS commit \
     --only package-lock.json \
     -m "chore(conventions): Update package-lock.json for typescript 0.3.0."
   ```

3. Verify:

   ```bash
   git -C $CONVENTIONS status --short
   git -C $CONVENTIONS log --oneline -4
   git -C $CONVENTIONS show --stat --oneline HEAD
   ```

   Expected: clean tree; latest three commits are `release(typescript): 0.3.0.`, `configs(conventions): Sync generated package metadata for typescript 0.3.0.`, and `chore(conventions): Update package-lock.json for typescript 0.3.0.`; lockfile commit contains only `package-lock.json`.

### Step `7 / 7` — Pause for the user to publish

Confirm `@noodlestan/conventions-typescript@0.3.0` is NOT yet published:

```bash
npm view @noodlestan/conventions-typescript@0.3.0 version 2>&1 || true
```

Expected: a not-found/404 response.

**STOP HERE. Do NOT run `npm publish`.** Hand the release to the user:

```bash
cd $CONVENTIONS_TS && npm publish
```

Report the three commit hashes and state that the publish pause is reached. The next iteration (`bump-art-md-conventions-pin`) waits for the user to confirm that `0.3.0` is published.

## Final Verification

- Verify that all three commits were executed and NOT pushed according to their `NOPUSH` policy.
- Verify the release commit contains ONLY `$CONVENTIONS_TS/package.json` and `$CONVENTIONS_TS/CHANGELOG.md`.
- Verify `$CONVENTIONS_TS/package.json` is `0.3.0` and `$CONVENTIONS_TS/CHANGELOG.md` has the `0.3.0` entry.
- Verify generated metadata and lockfile are in separate commits after the release commit.
- Verify `npm run lint` in `$CONVENTIONS_TS/`, and `npm run ci` and `npm run peer:check` in `$CONVENTIONS/` pass on the final tree.
- Verify `@noodlestan/conventions-typescript@0.3.0` is not yet published (`npm view` 404).
- Report according to the "How to Report Back to the Delegator" instructions and stop at the publish pause.
