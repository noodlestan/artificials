# Instructions: `evolve-init-command`

**Plan:** `standalone-config-and-init`

**Iteration Id:** `evolve-init-command`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-standalone-config-and-init/instructions/evolve-init-command__report.md` (under `$ART_WORKS_PLANNING/cli/workspace/_backlog/3-now/`). No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `evolve-init-command`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `evolve-init-command`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make `art-workspace-cli init` bootstrap an ad-hoc configuration by default — a plain `export default { ... }` with no imports and no required `checkouts/`, `_records/repositories/`, or local `node_modules` — while `init --workspace` preserves the existing workspace-shaped starting manifest for Noodlestan-style workspaces. Keep the no-overwrite contract and all existing config keys (`root.path`, `checkouts.path`, `data.store`, `data.checkoutRecordsPath`, `discover.records`).

## Mandatory Reading

- ::READ `$ART_WORKS_PLANNING/cli/workspace/_backlog/3-now/plan-standalone-config-and-init/plan.md` (Plan) — Full plan context, scope, decisions, and commit blueprint.
- ::READ `$WORKSPACE/_guide.md` (Guide) — Workspace setup and verification.
- ::READ `$ART_WORKS/_guide.md` (Guide) — Art Works conventions and verification commands.
- ::READ `$WORKSPACE/knowledge/conventions/writing-commit-message.art` (Convention) — Commit message format, allowed types, scopes, and rules.
- ::READ `$PACKAGE/src/commands/init/runInit.ts` (Source) — Current `INIT_MANIFEST_SOURCE` and `runInit`.
- ::READ `$PACKAGE/src/index.ts` (Source) — `init` command registration and option parsing pattern.
- ::READ `$PACKAGE/src/config/constants.ts` (Source) — `getDefaultGlobalRecordsBasePath()`, `DEFAULT_RECORDS_PATTERN`, `DEFAULT_CHECKOUT_RECORDS_PATH`, `DEFAULT_CHECKOUTS_PATH`.
- ::READ `$PACKAGE/src/config/defineConfig.ts` (Source) — Target defaults normalised by `defineConfig`.
- ::READ `$PACKAGE/src/config/loadWorkspaceConfig.ts` (Source) — Manifest compile/cache pipeline and plain default export loading.
- ::READ `$PACKAGE/src/commands/init/runInit.test.ts` (Test) — Existing init unit tests.
- ::READ `$PACKAGE/test/integration.test.ts` (Test) — Existing init integration expectations (updated in the following iteration).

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

- Replace `INIT_MANIFEST_SOURCE` in `$PACKAGE/src/commands/init/runInit.ts` with an ad-hoc plain default export anchored on `checkouts.path`, `data.store`, and `data.checkoutRecordsPath`, interpolating `getDefaultGlobalRecordsBasePath()` with `JSON.stringify`.
- Keep the existing workspace-shaped manifest as `WORKSPACE_MANIFEST_SOURCE` emitted by `init --workspace`.
- Wire `--workspace` in `$PACKAGE/src/index.ts` and pass `workspace` in `runInit` options.
- Update `$PACKAGE/src/commands/init/runInit.test.ts` for both modes, plain default export, no imports, and overwrite refusal.
- Update `$PACKAGE/test/integration.test.ts` default-`init` assertions to ad-hoc content so `npm run ci` passes; full `--workspace` and isolated-`HOME` coverage lands in the next iteration.
- Run `npm run ci` from `$ART_WORKS` and commit `evolve-init-command`.

- Step 1 / 5 — Emit ad-hoc and workspace manifest sources
- Step 2 / 5 — Wire `--workspace` in the CLI entry
- Step 3 / 5 — Update `runInit` unit tests
- Step 4 / 5 — Verify build and note integration test drift
- Step 5 / 5 — Commit `evolve-init-command`

## Steps

### Step `{1 / 5}` — Emit ad-hoc and workspace manifest sources

Goal: keep one `init` implementation with two plain default export templates and no new config keys.

In `$PACKAGE/src/commands/init/runInit.ts`:

- Import `DEFAULT_CHECKOUTS_PATH`, `DEFAULT_CHECKOUT_RECORDS_PATH`, and `getDefaultGlobalRecordsBasePath` from `../../config/constants.js` (the emitted pattern fields below mirror `DEFAULT_RECORDS_PATTERN` with `gitignore: false`; do not import `DEFAULT_RECORDS_PATTERN` if it would be unused).
- Rename the existing `INIT_MANIFEST_SOURCE` to `WORKSPACE_MANIFEST_SOURCE` and keep its source verbatim (workspace-shaped defaults: `root: { path: process.cwd() }`, `checkouts: { path: 'checkouts' }`, `data.store.basePath: '_records/'`, `data.checkoutRecordsPath: 'checkouts'`, `discover.records.defaults`).
- Add `createAdHocManifestSource(): string` that returns a plain `export default { ... }` with NO imports at all (no `@art-works/workspace-cli/config`, no `node:os`, no `node:path`), built from the shared constants:

```ts
function createAdHocManifestSource(): string {
  const basePath = JSON.stringify(getDefaultGlobalRecordsBasePath());
  return `export default {
	root: { path: process.cwd() },
	checkouts: { path: ${JSON.stringify(DEFAULT_CHECKOUTS_PATH)} },
	data: {
		store: {
			basePath: ${basePath},
			patterns: [
				{
					base: '.',
					pattern: '*.art',
					ignored: ['node_modules/', '.git/', 'dist/'],
					excluded: [],
					gitignore: false,
				},
			],
		},
		checkoutRecordsPath: ${JSON.stringify(DEFAULT_CHECKOUT_RECORDS_PATH)},
	},
};
`;
}
```

- `JSON.stringify` keeps the emitted path literal safe on POSIX and Windows paths; the generated file needs no local `node_modules` when the CLI is installed globally.
- Update the `runInit` signature to `options: { root: string; workspace?: boolean }` (backwards compatible with existing `{ root }` callers), choose `const source = options.workspace ? WORKSPACE_MANIFEST_SOURCE : createAdHocManifestSource();`, and write `source` to `join(options.root, MANIFEST_FILE)`.
- Keep the `existsSync(manifestPath)` guard, `${MANIFEST_FILE} already exists at ${options.root}` warning, `Created ${MANIFEST_FILE} at ${options.root}` info, `return false` / `return true`, and `createGenericOperation('command', ['init', options])` log intact.

Expected outcome: `init` writes an ad-hoc manifest with `checkouts.path: '.'` and the global records store; `init --workspace` writes the original workspace manifest.

### Step `{2 / 5}` — Wire `--workspace` in the CLI entry

Goal: expose the `--workspace` opt-in on `init` without changing any other command.

In `$PACKAGE/src/index.ts`, update the `init` command registration only:

- Change `type InitOptions = Record<string, never>;` to `type InitOptions = { workspace?: boolean };`.
- Add `.option('--workspace', 'Create a workspace-shaped configuration file')` before `.action(...)`.
- Pass `workspace: options.workspace ?? false` in the `runInit(ctx, { root, ... })` call.

Keep `const root = process.cwd();`, `createCommandContext(...)`, and `if (!created) { process.exitCode = 1; }` unchanged.

Expected outcome: `art-workspace-cli init` and `art-workspace-cli init --workspace` both work; no other command signature changes.

### Step `{3 / 5}` — Update `runInit` unit tests

Goal: cover both modes and the global-install constraints at the unit level.

In `$PACKAGE/src/commands/init/runInit.test.ts`:

- Update the default-mode test to stub `HOME` (`vi.stubEnv('HOME', tempDir)` with `vi.unstubAllEnvs()` in `afterEach`) and assert:
  - `created === true` and `.art-workspace.mts` exists.
  - Content contains `export default {`, `checkouts: { path: '.' }`, `checkoutRecordsPath: 'checkouts'`, `"${join(tempDir, '.art-workspace', 'records')}"`, `store:`, `gitignore: false`.
  - Content does NOT contain `import `, `@art-works/workspace-cli/config`, `discover:`, `clone`, or `template`.
  - `Created .art-workspace.mts at ${root}` was logged.
- Add a `--workspace` test calling `runInit(ctx, { root, workspace: true })` and asserting the workspace-shaped content: `checkouts: { path: 'checkouts' }`, `basePath: '_records/'`, `checkoutRecordsPath: 'checkouts'`, `discover:`, `records:`, and no `import `.
- Keep the overwrite-refusal test for default mode and add one for `workspace: true` verifying the existing manifest is untouched and `false` is returned.

Use the existing `createWorkspaceContextMock`, `makeTempDir`, and `removeTempDirs` helpers; no new helper files are needed.

### Step `{4 / 5}` — Verify build and note integration test drift

Goal: ensure implementation is green before the integration/docs iteration.

Run `npm run ci` from `$ART_WORKS`. The existing `$PACKAGE/test/integration.test.ts` `init` test still asserts workspace-shaped content (`checkouts: { path: 'checkouts' }`, `discover:`, `records:`); update those assertions in this step so `npm run ci` passes:

- In the "WHEN invoked in an empty directory, creates the manifest with the default values" test, assert ad-hoc content (`checkouts: { path: '.' }`, `checkoutRecordsPath: 'checkouts'`, `store:`, `gitignore: false`, no `import `) and leave the `--workspace` and isolated-`HOME` integration coverage to the next iteration.
- Keep the overwrite-refusal and "subsequent runs discover and load it" tests passing.

Do NOT change `spawnCli` or documentation in this iteration.

### Step `{5 / 5}` — Commit `evolve-init-command`

---

#### Commit: `evolve-init-command`

**Policy:** AUTONOMOUS — Agent should commit autonomously, push, and proceed to the next step.

**Message:**

```
build(art-workspace-cli): Bootstrap ad-hoc config from init.

- Write an ad-hoc plain default export from init by default.
- Add --workspace for the existing workspace-shaped starting manifest.
- Update init unit tests for both modes and no local node_modules dependency.
```

---

## Final Verification

**Instructions:**

- Verify that commits have been executed and pushed (or not pushed) according to the commit's policy.
- Verify the generated ad-hoc manifest is a plain default export containing no imports, no local `node_modules` dependency, `checkouts.path: '.'`, and the user-level `data.store.basePath`.
- Verify `init --workspace` emits the original workspace-shaped manifest verbatim and that both modes refuse to overwrite an existing manifest.
- Verify `runInit` options remain backwards compatible for `{ root }` callers and that `WorkspaceConfig` is unchanged.
- Execute the **Verifying Completion** step as defined in the "Operating Instructions" section.
- Report according to the "How to Report Back to the Delegator" instructions.
