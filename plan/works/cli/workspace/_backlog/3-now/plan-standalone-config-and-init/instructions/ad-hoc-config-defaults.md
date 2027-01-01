# Instructions: `ad-hoc-config-defaults`

**Plan:** `standalone-config-and-init`

**Iteration Id:** `ad-hoc-config-defaults`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-standalone-config-and-init/instructions/ad-hoc-config-defaults__report.md` (under `$ART_WORKS_PLANNING/cli/workspace/_backlog/3-now/`). No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `ad-hoc-config-defaults`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable              | Resolved Path                                 | Purpose                             |
| --------------------- | --------------------------------------------- | ----------------------------------- |
| `$WORKSPACE`          | Current working directory                     | Workspace root directory            |
| `$DOMAINS`            | `$WORKSPACE/.agents/domains`                  | Domain resources directory          |
| `$ART_WORKS`          | `$WORKSPACE/checkouts/art-works`              | Art Works implementation repository |
| `$PACKAGE`            | `$ART_WORKS/cli/workspace`                    | Art Workspace Cli package to modify |
| `$ART_WORKS_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/works` | Art Works planning package          |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `ad-hoc-config-defaults`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make the default config ad-hoc-first so `@art-works/workspace-cli` runs from a global install without `.art-workspace.mts`, `checkouts/`, or `_records/repositories/`, by defaulting `checkouts.path` to `'.'` and `data.store` to a user-level records directory at `join(homedir(), '.art-workspace', 'records')`, while preserving all existing path resolution, manifest compile/cache behaviour, cwd→parent discovery, plain default export loading, and unchanged behaviour for existing Noodlestan workspace configs. Add unit tests covering both ad-hoc defaults and workspace compatibility.

## Mandatory Reading

- ::READ `$ART_WORKS_PLANNING/cli/workspace/_backlog/3-now/plan-standalone-config-and-init/plan.md` (Plan) — Full plan context, scope, decisions, and commit blueprint.
- ::READ `$WORKSPACE/_guide.md` (Guide) — Workspace setup and verification.
- ::READ `$ART_WORKS/_guide.md` (Guide) — Art Works conventions and verification commands.
- ::READ `$WORKSPACE/knowledge/conventions/writing-commit-message.art` (Convention) — Commit message format, allowed types, scopes, and rules.
- ::READ `$PACKAGE/src/config/types.ts` (Source) — `WorkspaceConfig` and `PartialWorkspaceConfig` (must stay unchanged).
- ::READ `$PACKAGE/src/config/constants.ts` (Source) — `DEFAULT_RECORDS_PATTERN`, `DEFAULT_RECORDS_STORE_OPTIONS`, `DEFAULT_CHECKOUT_RECORDS_PATH`.
- ::READ `$PACKAGE/src/config/defineConfig.ts` (Source) — Current defaults and relative/absolute path resolution.
- ::READ `$PACKAGE/src/config/loadWorkspaceConfig.ts` (Source) — `DEFAULT_CONFIG`, manifest compile/cache pipeline, `defineConfig` call.
- ::READ `$PACKAGE/src/config/private/normalizeRecordPaths.ts` (Source) — Discovery pattern normalisation (must stay unchanged).
- ::READ `$PACKAGE/src/private/cli/createConfig.ts` (Source) — cwd→parent discovery and run banner (must stay unchanged).
- ::READ `$PACKAGE/src/config/defineConfig.test.ts` (Test) — Existing `defineConfig` unit tests.
- ::READ `$PACKAGE/src/config/loadWorkspaceConfig.test.ts` (Test) — Existing loader and bundle-cache unit tests.
- ::READ `$PACKAGE/src/private/cli/createConfig.test.ts` (Test) — Existing discovery tests.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Purpose:** Prepare the execution environment. Operation of Workflow: Executing Work, defined in `$DOMAINS/work/workflows/executing-work/setting-up/operation.art`.

**Instructions:** (From `$WORKSPACE/_guide.md`)

Run from the `$WORKSPACE` root:

```bash
npm ci # to install dependencies.
npm run ci # to verify build is green before starting
```

If any of these fail, resolve the issue before proceeding with implementation. Do NOT run `npm install` inside `$ART_WORKS` (the package directory) — a local `node_modules` there shadows the monorepo resolution and breaks the build.

### Writing Commit Message

**Purpose:** Write standardized message according to context conventions. Operation of Workflow: Planning Work, defined in `$DOMAINS/work/workflows/planning-work/writing-commit-message/operation.art`.

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the commit message following the rules defined there.

### Verifying Completion

**Purpose:** Confirm the work item satisfies its intended outcome. Operation of Workflow: Executing Work, defined in `$DOMAINS/work/workflows/executing-work/verifying-completion/operation.art`.

**Instructions:** (From `$ART_WORKS/_guide.md`)

Run from the `$ART_WORKS` root (this checks prettier formatting, lint, build, and tests):

```bash
npm run ci # lint (prettier), test and build
npm run peer:check # enforces Noodlestan commons conventions
```

All steps MUST pass. No `it.todo()` tests may remain. Format touched files with prettier (`npm run lint:fix` from `$ART_WORKS`) before committing.

---

## Changes

- Add user-level global records store helpers in `$PACKAGE/src/config/constants.ts`.
- Switch `$PACKAGE/src/config/defineConfig.ts` defaults to `checkouts.path: '.'` and the global records store without changing path resolution.
- Switch `$PACKAGE/src/config/loadWorkspaceConfig.ts` `DEFAULT_CONFIG` to the shared ad-hoc defaults without changing the manifest compile/cache pipeline.
- Update `defineConfig.test.ts`, `loadWorkspaceConfig.test.ts`, and `createConfig.test.ts` for ad-hoc defaults and workspace compatibility.
- Run `npm run ci` from `$ART_WORKS` and commit `ad-hoc-config-defaults`.

- Step 1 / 5 — Add global records store helpers
- Step 2 / 5 — Switch `defineConfig` defaults
- Step 3 / 5 — Switch `loadWorkspaceConfig` defaults
- Step 4 / 5 — Update config unit tests
- Step 5 / 5 — Commit `ad-hoc-config-defaults`

## Steps

### Step `{1 / 5}` — Add global records store helpers

Goal: define the ad-hoc global store boundary once, using existing config fields only.

In `$PACKAGE/src/config/constants.ts`, add `import { homedir } from 'node:os';` and `import { join } from 'node:path';`, then add:

```ts
export const DEFAULT_CHECKOUTS_PATH = '.';
export const WORKSPACE_CHECKOUTS_PATH = 'checkouts';

export function getDefaultGlobalRecordsBasePath(): string {
  return join(homedir(), '.art-workspace', 'records');
}

export function createGlobalRecordsStoreOptions(): FSRecordsAdapterOptions {
  return {
    basePath: getDefaultGlobalRecordsBasePath(),
    patterns: [{ ...DEFAULT_RECORDS_PATTERN, gitignore: false }],
  };
}
```

- Keep `DEFAULT_RECORDS_PATTERN` (`pattern: '*.art'`, `ignored: ['node_modules/', '.git/', 'dist/']`, `gitignore: true`), `DEFAULT_RECORDS_STORE_OPTIONS`, and `DEFAULT_CHECKOUT_RECORDS_PATH = 'checkouts'` intact so explicit workspace configs and `discover.records` behaviour do not change.
- Call `getDefaultGlobalRecordsBasePath()` at config-load time rather than at module import time, so tests can isolate `HOME` via `vi.stubEnv('HOME', ...)` or a spawned process env without reloading modules.
- `gitignore: false` in the global store pattern ensures records remain discoverable regardless of any `.gitignore` in the user's home directory; checkout records stay under `data.store.basePath` as required by `makeCheckoutFilename.ts` and `createFSRecordsAdapter(config.data.store)`.

Expected outcome: constants expose the user-level store and ad-hoc checkout path without changing any config type.

### Step `{2 / 5}` — Switch `defineConfig` defaults

Goal: make omitted config fields resolve to ad-hoc defaults.

In `$PACKAGE/src/config/defineConfig.ts`:

- Import `DEFAULT_CHECKOUTS_PATH` and `createGlobalRecordsStoreOptions` from `./constants.js`.
- Replace `const checkoutsPath = config.checkouts?.path || 'checkouts';` with `const checkoutsPath = config.checkouts?.path || DEFAULT_CHECKOUTS_PATH;`.
- Replace `const storeOptions = config.data?.store ?? DEFAULT_RECORDS_STORE_OPTIONS;` with `const storeOptions = config.data?.store ?? createGlobalRecordsStoreOptions();`.
- Leave `rootPath`, `storeBasePath` resolution, `checkoutRecordsPathInput` / `checkoutRecordsPath` resolution, `normalizeRecordPaths(config.discover?.records)`, and the returned `WorkspaceConfig` shape unchanged.

Do NOT change `src/config/types.ts`, `normalizeRecordPaths.ts`, or `loadWorkspaceConfig.ts`'s `defineConfig({ ...config, root: { path: rootPath } })` call in this step. Because `defineConfig` fills omitted fields, an existing Noodlestan manifest that explicitly declares `checkouts.path`, `data.store`, and `data.checkoutRecordsPath` resolves exactly as before.

Expected outcome: `defineConfig({})` returns `checkouts.path: '.'`, `data.store.basePath: join(homedir(), '.art-workspace', 'records')`, and `data.checkoutRecordsPath: join(homedir(), '.art-workspace', 'records', 'checkouts')`.

### Step `{3 / 5}` — Switch `loadWorkspaceConfig` defaults

Goal: make running without a manifest use the same ad-hoc defaults, without duplicating constants.

In `$PACKAGE/src/config/loadWorkspaceConfig.ts`:

- Import `DEFAULT_CHECKOUTS_PATH`, `DEFAULT_RECORDS_PATTERN` from `./constants.js` and remove the unused `DEFAULT_RECORDS_STORE_OPTIONS` import.
- Replace the inline `discover.records.defaults` object in `DEFAULT_CONFIG` with `DEFAULT_RECORDS_PATTERN`.
- Remove `checkouts.path: 'checkouts'` and the entire `data` block from `DEFAULT_CONFIG`, leaving:

```ts
const DEFAULT_CONFIG: PartialWorkspaceConfig = {
  root: { path: process.cwd() },
  checkouts: { path: DEFAULT_CHECKOUTS_PATH },
  discover: {
    records: {
      defaults: DEFAULT_RECORDS_PATTERN,
    },
  },
};
```

- `defineConfig({ ...DEFAULT_CONFIG, root: { path: rootPath } })` then fills `data.store` and `data.checkoutRecordsPath` from the Step 2 defaults.
- Leave the warning `🟨 ${MANIFEST_FILE} not found at ${rootPath}; Using default config.`, `findReusableBundle` / `compileConfig` / `importConfigModule` / `removeLegacyBundle`, `CONFIG_EXTERNALS`, and `defineConfig({ ...config, root: { path: rootPath } })` for the manifest-present path untouched.

Expected outcome: no-manifest runs use the ad-hoc defaults; manifest-present runs keep cwd→parent discovery, plain default export loading without local `node_modules`, and the existing bundle cache.

### Step `{4 / 5}` — Update config unit tests

Goal: lock in ad-hoc defaults and prove workspace configs are unchanged.

1. In `$PACKAGE/src/config/defineConfig.test.ts`:
   - Keep all existing explicit-config tests passing unchanged.
   - Add tests that `defineConfig({})` (with `vi.stubEnv('HOME', tempDir)`) returns `checkouts.path === '.'`, `data.store.basePath === join(tempDir, '.art-workspace', 'records')`, `data.checkoutRecordsPath === join(tempDir, '.art-workspace', 'records', 'checkouts')`, and `data.store.patterns[0].gitignore === false`. Use `vi.unstubAllEnvs()` in `afterEach`.
   - Add a test that a Noodlestan-shaped input (`checkouts.path: 'checkouts'`, `data.store.basePath: '_records/'`, `data.checkoutRecordsPath: 'checkouts'`) resolves to `resolve(rootPath, '_records/')` and `resolve(rootPath, '_records/checkouts')`.
2. In `$PACKAGE/src/config/loadWorkspaceConfig.test.ts`:
   - Update the two "config is missing" tests to expect `checkouts.path === '.'`, `data.store.basePath === join(homedir(), '.art-workspace', 'records')`, `data.checkoutRecordsPath === join(homedir(), '.art-workspace', 'records', 'checkouts')`, and `discover.records.paths[0].pattern === '*.art'`. Stub `HOME` to an isolated temp dir so assertions do not depend on the host home directory.
   - Add a test that a Noodlestan workspace manifest (explicit `_records/`, `gitignore: false`, `checkoutRecordsPath: 'checkouts'`, `checkouts.path: 'checkouts'`) still resolves `data.store.basePath` and `data.checkoutRecordsPath` under the config root.
   - Keep all bundle-cache tests unchanged.
3. In `$PACKAGE/src/private/cli/createConfig.test.ts`:
   - Update the "parent dir" test expectation `config.data.store.basePath` and `config.data.checkoutRecordsPath` to the ad-hoc global store (stub `HOME`), while keeping `config.root.path === parent` and `config.checkouts.path === 'manifest-checkouts'`.
   - Update the "no manifest" test to expect `config.checkouts.path === '.'` and the global store path, while keeping `running without config` and the `not found at` warning assertions.
   - Keep the parent-directory walk and `Running from config at <path>` assertions intact.

Run `npm run ci` from `$ART_WORKS` to verify lint/format, build, and all unit/integration tests pass.

---

#### Commit: `ad-hoc-config-defaults`

**Policy:** AUTONOMOUS — Agent should commit autonomously, push, and proceed to the next step.

**Message:**

```
build(art-workspace-cli): Default config to ad-hoc global records store.

- Add user-level records store defaults anchored on existing config keys.
- Switch defineConfig and loadWorkspaceConfig defaults without altering path resolution.
- Update config unit tests for ad-hoc defaults and workspace compatibility.
```

---

## Final Verification

**Instructions:**

- Verify that commits have been executed and pushed (or not pushed) according to the commit's policy.
- Verify `WorkspaceConfig`, `PartialWorkspaceConfig`, `normalizeRecordPaths.ts`, `createConfig.ts` discovery, and the manifest bundle-cache pipeline are unchanged.
- Verify `defineConfig({})` and no-manifest `loadWorkspaceConfig` both yield `checkouts.path: '.'` and `data.store.basePath: join(homedir(), '.art-workspace', 'records')`, with `data.checkoutRecordsPath` inside that store.
- Verify existing Noodlestan workspace configs still resolve `_records/` and `_records/checkouts` with `checkouts.path: 'checkouts'`.
- Execute the **Verifying Completion** step as defined in the "Operating Instructions" section.
- Report according to the "How to Report Back to the Delegator" instructions.
