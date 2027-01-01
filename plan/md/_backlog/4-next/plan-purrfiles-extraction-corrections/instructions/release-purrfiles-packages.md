# Instructions: `release-purrfiles-packages`

**Plan:** `purrfiles-extraction-corrections`

**Iteration Id:** `release-purrfiles-packages`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/release-purrfiles-packages__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `release-purrfiles-packages`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable           | Resolved Path                                                            | Purpose                                            |
| ------------------ | ------------------------------------------------------------------------ | -------------------------------------------------- |
| `$WORKSPACE`       | Current working directory                                                | Workspace root directory.                          |
| `$PURRFILES`       | `$WORKSPACE/checkouts/purrfiles`                                         | Purrfiles monorepo checkout.                       |
| `$ENTITIES`        | `$PURRFILES/libs/purrfiles-entities`                                     | `@noodlestan/purrfiles-entities` package released. |
| `$EXTRACT`         | `$PURRFILES/cli/purrfiles-extract`                                       | `@noodlestan/purrfiles-extract` package released.  |
| `$ARTIFICIALS`     | `$WORKSPACE/checkouts/artificials`                                       | Artificials planning repository.                   |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`                                                   | Planning package holding this plan.                |
| `$PLAN`            | `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections` | This plan and its instructions.                    |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `release-purrfiles-packages`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

`@noodlestan/purrfiles-entities@0.0.3` and `@noodlestan/purrfiles-extract@0.0.4` are prepared as releases (versions, dependency pin, CHANGELOG entries, lockfile), committed but not published. Publishing pauses for the user before the art-md plan executes.

## Mandatory Reading

- Guide: `$PURRFILES/_guide.md` — Setting Up, Verifying Step, Verifying Completion.
- Plan: `$PLAN/plan.md` — Decisions and this iteration.
- Reference: `$ENTITIES/package.json` and `$ENTITIES/CHANGELOG.md` — current version `0.0.2` and changelog style.
- Reference: `$EXTRACT/package.json` and `$EXTRACT/CHANGELOG.md` — current version `0.0.3`, `@noodlestan/purrfiles-entities@0.0.2` pin, and changelog style.
- Reference: `$WORKSPACE/knowledge/conventions/writing-commit-message.art` — commit message conventions.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$PURRFILES/_guide.md`)

Run from the repository root (`$PURRFILES/`):

```bash
npm ci # to install dependencies.
```

### Verifying Step

**Instructions:** (From `$PURRFILES/_guide.md`)

From `$PURRFILES/`:

```bash
npm run ci # lint, then every package's ci
npm run peer:check # enforces Noodlestan commons conventions
```

### Verifying Completion

**Instructions:** (From `$PURRFILES/_guide.md`)

Runs automatically on pre-commit hook (from the repository root `$PURRFILES/`):

```bash
npm run ci # lint, then every package's ci
npm run peer:check # enforces Noodlestan commons conventions
```

---

## Changes

Prepare both releases (`purrfiles-entities` `0.0.3`, `purrfiles-extract` `0.0.4`), with CHANGELOG entries and a synced lockfile. Do not publish anything (publish pause).

- Step 1 / 5 — Release `@noodlestan/purrfiles-entities@0.0.3`
- Step 2 / 5 — Commit `release-purrfiles-entities`
- Step 3 / 5 — Release `@noodlestan/purrfiles-extract@0.0.4`
- Step 4 / 5 — Commit `release-purrfiles-extract`
- Step 5 / 5 — Final verification of the publish pause

## Steps

Run commands from `$PURRFILES/` unless stated otherwise.

### Step `1 / 5` — Release `@noodlestan/purrfiles-entities@0.0.3`

- In `$ENTITIES/package.json`: set `"version": "0.0.3"`.
- In `$ENTITIES/CHANGELOG.md`: add a new section above `## 0.0.2`:

  ```md
  ## 0.0.3

  ### Added

  - **Constants model:** `ModuleEntityData` carries a `constants` names list; `getEntityConstants` returns a module's `constant` declarations (array or predicate filter), and `isConstantDeclaration` from `@purrception/lang-ts` is the underlying guard.
  - **Package entity kind:** `package` added to `ENTITY_TYPES`; `PackageEntityData` carries package-level `constants` declarations, with `createPackageEntityPartial` and meta-service queries `packageHasConstants` and `getPackageConstantsMaybe` (entity name `constants`).

  ### Changed

  - **Interfaces in type lists:** `getEntityTypes` now returns `interface` declarations as well as type aliases (through `@purrception/lang-ts@0.2.0`), preserving their descriptions.
  ```

- Run `npm install` from `$PURRFILES/` to sync `package-lock.json`.

### Step `2 / 5` — Commit `release-purrfiles-entities`

---

#### Commit: `release-purrfiles-entities`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
release(purrfiles-entities): 0.0.3.

- Add Package entity kind and package constants meta queries.
- Add constants helpers and ModuleEntityData.constants.
```

Stage only `libs/purrfiles-entities/package.json`, `libs/purrfiles-entities/CHANGELOG.md`, and `package-lock.json`. Do not publish.

Run the pre-commit verification:

```bash
cd $PURRFILES && npm run ci && npm run peer:check
```

### Step `3 / 5` — Release `@noodlestan/purrfiles-extract@0.0.4`

- In `$EXTRACT/package.json`:
  - set `"version": "0.0.4"`;
  - set `"@noodlestan/purrfiles-entities": "0.0.3"`.
- In `$EXTRACT/CHANGELOG.md`: add a new section above `## 0.0.3`:

  ```md
  ## 0.0.4

  ### Added

  - **Module constants:** `createModuleEntityExtractor` extracts exported `UPPER_SNAKE_CASE` constants from a module's `constants.ts` as `constant` declarations in `symbols.declared` and records their names in `ModuleEntityData.constants`. Derives types from annotation, `@type` JSDoc, literal inference, or `unknown`.
  - **Package constants extractor:** `createPackageEntityExtractor()` extracts the package root's `constants.ts` into a `package` entity named `constants`, so package-level registries are available in meta. Add `findConstantsFile` to the file-resolution helpers.
  - **Shared helper:** `uniqueDeclarations` moved to `utils/helpers` and reused by the Module, Construct, and Package extractors.

  ### Fixed

  - **JSDoc preservation:** interface declarations and typed arrow-const functions extracted through this pipeline now carry `description`, `templateTags`, and `tags` (from `@purrception/lang-ts-extract@0.2.0`).
  ```

- Run `npm install` from `$PURRFILES/` to sync `package-lock.json`.

### Step `4 / 5` — Commit `release-purrfiles-extract`

---

#### Commit: `release-purrfiles-extract`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
release(purrfiles-extract): 0.0.4.

- Pin @noodlestan/purrfiles-entities@0.0.3.
- Extract module constants and package-root constants.
```

Stage only `cli/purrfiles-extract/package.json`, `cli/purrfiles-extract/CHANGELOG.md`, and `package-lock.json`. Do not publish.

### Step `5 / 5` — Final verification of the publish pause

Confirm nothing was published (both packages should still resolve only to the previous published versions on npm):

```bash
npm view @noodlestan/purrfiles-entities@0.0.3 version 2>&1 || true
npm view @noodlestan/purrfiles-extract@0.0.4 version 2>&1 || true
```

Both commands must fail with a not-found/404 response. Do not run `npm publish` in this iteration: the user publishes after reviewing the commits, and the art-md plan starts only after both packages are published.

## Final Verification

- Verify that commits have been executed and not pushed according to the commits' policy (`NOPUSH`).
- Verify that `npm run ci` and `npm run peer:check` pass at `$PURRFILES/` root.
- Verify `$ENTITIES/package.json` is `0.0.3`, `$EXTRACT/package.json` is `0.0.4` and pins `@noodlestan/purrfiles-entities` to `0.0.3`, both CHANGELOGs have their new sections, and `package-lock.json` is committed in sync.
- Verify that neither package was published (`npm view` 404s for the new versions).
- Report according to the "How to Report Back to the Delegator" instructions.
