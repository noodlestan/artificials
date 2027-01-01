# Instructions: `release-art-md-packages`

**Plan:** `extraction-corrections`

**Iteration Id:** `release-art-md-packages`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/release-art-md-packages__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `release-art-md-packages`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable           | Resolved Path                                                  | Purpose                                               |
| ------------------ | -------------------------------------------------------------- | ----------------------------------------------------- |
| `$WORKSPACE`       | Current working directory                                      | Workspace root directory.                             |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md`                                  | Art MD monorepo checkout where releases are prepared. |
| `$ART_MD_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/md`                     | Planning package holding this plan.                   |
| `$PLAN`            | `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections` | This plan and its instructions.                       |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `release-art-md-packages`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Prepare `@art-md/primitives@0.0.11`, `@art-md/constructs@0.0.12`, and `@art-md/parser@0.0.11` with CHANGELOG entries and a synced lockfile, using the release convention of one `release(<scope>): x.x.x.` commit containing ONLY `package.json` + `CHANGELOG.md` followed by a separate `package-lock.json` commit; then stop at the publish pause for the user to run `npm publish`. Do not bump or republish `@art-md/serializer@0.0.9` or `@art-md/codec@0.0.8`.

## Mandatory Reading

This section lists the documentation and reference files the sub-agent needs to read before making changes.

- Guide: `$WORKSPACE/_guide.md` — Setting Up, Writing Commit Message, Verifying Completion.
- Guide: `$ART_MD/_guide.md` — Setting Up, Verifying Step, Verifying Completion.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Plan: `$PLAN/plan.md` — Evidence, Findings, Decisions, and this iteration.
- Source: `$ART_MD/libs/primitives/CHANGELOG.md`, `$ART_MD/libs/constructs/CHANGELOG.md`, `$ART_MD/libs/parser/CHANGELOG.md` — existing CHANGELOG format.
- Source: `$ART_MD/libs/primitives/package.json`, `$ART_MD/libs/constructs/package.json`, `$ART_MD/libs/parser/package.json` — versions to bump.
- Source: `$ART_MD/libs/serializer/package.json`, `$ART_MD/libs/codec/package.json` — versions that MUST NOT change.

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
npm run extract # regenerates libs/*/dist/meta.json with current pins
npm run ci # lint, test and build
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

Bump the three packages whose meta materially changed and create one release commit + one lockfile commit per package. Do not publish anything: publishing pauses for the user.

- Step 1 / 6 — Pre-flight checks
- Step 2 / 6 — Release `@art-md/primitives@0.0.11`
- Step 3 / 6 — Release `@art-md/constructs@0.0.12`
- Step 4 / 6 — Release `@art-md/parser@0.0.11`
- Step 5 / 6 — Verify release artifacts and unchanged packages
- Step 6 / 6 — Pause for the user to publish

## Steps

Run commands from `$ART_MD/` unless stated otherwise.

### Step `1 / 6` — Pre-flight checks

Confirm the working tree is clean and the versions are as expected before editing:

```bash
git -C $ART_MD status --short
for p in primitives constructs parser serializer codec; do
  node -p "'$p ' + require('./libs/$p/package.json').version"
done
```

Expected versions: `primitives 0.0.10`, `constructs 0.0.11`, `parser 0.0.10`, `serializer 0.0.9`, `codec 0.0.8`. If the tree has unrelated changes, do not discard them; stage only the explicit paths listed below. Run `npm run extract` once so `dist/meta.json` is current before releasing.

### Step `2 / 6` — Release `@art-md/primitives@0.0.11`

1. Edit `$ART_MD/libs/primitives/package.json`: `"version": "0.0.10"` → `"version": "0.0.11"`.
2. Prepend this section to `$ART_MD/libs/primitives/CHANGELOG.md` (above `## 0.0.10`):

   ```md
   ## 0.0.11

   ### Fixed

   - **Interface descriptions in meta:** `ArtCodec`, `ParseResult`, `SerializeResult`, `ArtContentSource`, and `ArtDocumentSource` now carry their descriptions in `dist/meta.json`.
   ```

3. Run from `$ART_MD/`:

   ```bash
   npm install # sync package-lock.json
   npm run extract # refresh all dist/meta.json files
   ```

4. Verify `libs/primitives/dist/meta.json` declares the five interface descriptions (the assertion script in iteration `regenerate-package-meta` Step `7 / 8` can be re-run).
5. Create commit `release-primitives`:

   - Stage ONLY `$ART_MD/libs/primitives/package.json` and `$ART_MD/libs/primitives/CHANGELOG.md`.
   - Commit message:

     ```text
     release(primitives): 0.0.11.

     - Capture interface descriptions in dist/meta.json.
     ```

6. Create commit `update-lockfile-primitives`:

   - Stage ONLY `$ART_MD/package-lock.json`.
   - Verify the staged diff is the lockfile sync for `@art-md/primitives` `0.0.11`.
   - Commit message:

     ```text
     chore(art-md): Update package-lock.json for primitives 0.0.11.
     ```

### Step `3 / 6` — Release `@art-md/constructs@0.0.12`

1. Edit `$ART_MD/libs/constructs/package.json`: `"version": "0.0.11"` → `"version": "0.0.12"`.
2. Prepend this section to `$ART_MD/libs/constructs/CHANGELOG.md` (above `## 0.0.11`):

   ```md
   ## 0.0.12

   ### Added

   - **Package constants in meta:** `dist/meta.json` includes a `package` entity named `constants` with `FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, and `CONSTRUCT_SERIALIZERS`.

   ### Fixed

   - **Parser factory descriptions in meta:** `createFieldBlockParser`, `createFieldInlineParser`, `createNaturalBlockParser`, and `createSectionBlockParser` now carry their descriptions in `dist/meta.json`.
   ```

3. Run from `$ART_MD/`:

   ```bash
   npm install # sync package-lock.json
   npm run extract # refresh all dist/meta.json files
   ```

4. Verify `libs/constructs/dist/meta.json` contains the `package`/`constants` entity with the four registries and the four parser factory descriptions.
5. Create commit `release-constructs`:

   - Stage ONLY `$ART_MD/libs/constructs/package.json` and `$ART_MD/libs/constructs/CHANGELOG.md`.
   - Commit message:

     ```text
     release(constructs): 0.0.12.

     - Capture parser factory descriptions and package constants in dist/meta.json.
     ```

6. Create commit `update-lockfile-constructs`:

   - Stage ONLY `$ART_MD/package-lock.json`.
   - Verify the staged diff is the lockfile sync for `@art-md/constructs` `0.0.12`.
   - Commit message:

     ```text
     chore(art-md): Update package-lock.json for constructs 0.0.12.
     ```

### Step `4 / 6` — Release `@art-md/parser@0.0.11`

1. Edit `$ART_MD/libs/parser/package.json`: `"version": "0.0.10"` → `"version": "0.0.11"`.
2. Prepend this section to `$ART_MD/libs/parser/CHANGELOG.md` (above `## 0.0.10`):

   ```md
   ## 0.0.11

   ### Added

   - **Constants in meta:** the `mdast` module now declares `BLOCK_TYPES` (`Set<string>`) with its description in `dist/meta.json`.

   ### Fixed

   - **Qualified context links:** `ParseContext` and `ParserVisitContext` links now target `@art-md/primitives:parser/context`.
   ```

3. Run from `$ART_MD/`:

   ```bash
   npm install # sync package-lock.json
   npm run extract # refresh all dist/meta.json files
   ```

4. Verify `libs/parser/dist/meta.json` contains `mdast.constants` `['BLOCK_TYPES']`, the `BLOCK_TYPES` constant declaration, and the qualified `parser/context#ParseContext` description.
5. Create commit `release-parser`:

   - Stage ONLY `$ART_MD/libs/parser/package.json` and `$ART_MD/libs/parser/CHANGELOG.md`.
   - Commit message:

     ```text
     release(parser): 0.0.11.

     - Capture the mdast BLOCK_TYPES constant and qualify ParseContext links.
     ```

6. Create commit `update-lockfile-parser`:

   - Stage ONLY `$ART_MD/package-lock.json`.
   - Verify the staged diff is the lockfile sync for `@art-md/parser` `0.0.11`.
   - Commit message:

     ```text
     chore(art-md): Update package-lock.json for parser 0.0.11.
     ```

### Step `5 / 6` — Verify release artifacts and unchanged packages

Run from `$ART_MD/`:

```bash
git log --oneline -8
for p in primitives constructs parser serializer codec; do
  node -p "'$p ' + require('./libs/$p/package.json').version"
done
npm run extract
for p in primitives constructs parser; do
  echo "== $p"
  npm pack --dry-run --workspace @art-md/$p 2>&1 | grep -E "dist/meta.json|name:|version:"
done
npm run ci
npm run peer:check
```

Expected:

- The six commits created in order: `release(primitives): 0.0.11.`, `chore(art-md): Update package-lock.json for primitives 0.0.11.`, `release(constructs): 0.0.12.`, `chore(art-md): Update package-lock.json for constructs 0.0.12.`, `release(parser): 0.0.11.`, `chore(art-md): Update package-lock.json for parser 0.0.11.`
- Versions: primitives `0.0.11`, constructs `0.0.12`, parser `0.0.11`, serializer `0.0.9`, codec `0.0.8`.
- Every `npm pack --dry-run` output lists `dist/meta.json` and the expected package name/version.
- `npm run ci` and `npm run peer:check` pass.
- `git -C $ART_MD status --short` shows no uncommitted changes to the staged release files.

### Step 6 / 6 — Pause for the user to publish

Confirm the three new versions are NOT yet published:

```bash
npm view @art-md/primitives@0.0.11 version 2>&1 || true
npm view @art-md/constructs@0.0.12 version 2>&1 || true
npm view @art-md/parser@0.0.11 version 2>&1 || true
```

All three commands MUST fail with a not-found/404 response.

**STOP HERE. Do NOT run `npm publish`.** Hand the release to the user: they run `npm publish` from each package directory:

```bash
cd $ART_MD/libs/primitives && npm publish
cd $ART_MD/libs/constructs && npm publish
cd $ART_MD/libs/parser && npm publish
```

The downstream website plan starts only after those three packages are published and resolvable on the npm CDN. Report back with the six commit hashes and the publish-pause outcome.

## Final Verification

- Verify that all six commits were executed and NOT pushed according to their `NOPUSH` policy.
- Verify the release convention was followed per package: each `release(<scope>): x.x.x.` commit contains ONLY `package.json` + `CHANGELOG.md`, and each lockfile update is a separate commit containing ONLY `package-lock.json`.
- Verify `$ART_MD/libs/primitives/package.json` is `0.0.11`, `$ART_MD/libs/constructs/package.json` is `0.0.12`, and `$ART_MD/libs/parser/package.json` is `0.0.11`, each with a CHANGELOG section.
- Verify `$ART_MD/libs/serializer/package.json` is still `0.0.9` and `$ART_MD/libs/codec/package.json` is still `0.0.8` (neither bumped nor republished).
- Verify `dist/meta.json` exists for primitives, constructs, and parser and passes the meta assertions.
- Verify neither new version was published (`npm view` 404s).
- Report according to the "How to Report Back to the Delegator" instructions and stop at the publish pause.
