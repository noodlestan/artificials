# Instructions: `document-and-verify-standalone-config`

**Plan:** `standalone-config-and-init`

**Iteration Id:** `document-and-verify-standalone-config`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-standalone-config-and-init/instructions/document-and-verify-standalone-config__report.md` (under `$ART_WORKS_PLANNING/cli/workspace/_backlog/3-now/`). No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `document-and-verify-standalone-config`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face + up to 3 bullet points — done `document-and-verify-standalone-config`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Document the ad-hoc-first defaults (`checkouts.path: '.'`, user-level records store at `join(homedir(), '.art-workspace', 'records')`, `data.checkoutRecordsPath: 'checkouts'`, `gitignore: false` in the global store pattern), the `init` and `init --workspace` variants, and unchanged cwd→parent discovery with plain default export loading without local `node_modules`; add integration tests that isolate `HOME` and prove ad-hoc and workspace modes both work end to end.

## Mandatory Reading

- ::READ `$ART_WORKS_PLANNING/cli/workspace/_backlog/3-now/plan-standalone-config-and-init/plan.md` (Plan) — Full plan context, scope, decisions, and commit blueprint.
- ::READ `$WORKSPACE/_guide.md` (Guide) — Workspace setup and verification.
- ::READ `$ART_WORKS/_guide.md` (Guide) — Art Works conventions and verification commands.
- ::READ `$WORKSPACE/knowledge/conventions/writing-commit-message.art` (Convention) — Commit message format, allowed types, scopes, and rules.
- ::READ `$PACKAGE/README.md` (Documentation) — Current Config section to update.
- ::READ `$PACKAGE/knowledge/design/config.md` (Design) — Current shape/defaults doc to update.
- ::READ `$PACKAGE/src/config/README.md` (Documentation) — Source to consolidate into the design docs and delete.
- ::READ `$PACKAGE/knowledge/design/config.md` (Documentation) — Current Defaults and How It Is Used sections to update.
- ::READ `$PACKAGE/knowledge/index.md` (Documentation) — Global Install Execution Model and workspace config shape section to update.
- ::READ `$PACKAGE/src/config/constants.ts` (Source) — Authoritative ad-hoc and workspace default values.
- ::READ `$PACKAGE/src/config/defineConfig.ts` (Source) — Authoritative path resolution rules.
- ::READ `$PACKAGE/src/commands/init/runInit.ts` (Source) — Ad-hoc and `--workspace` manifest sources.
- ::READ `$PACKAGE/src/index.ts` (Source) — `init --workspace` option wiring.
- ::READ `$PACKAGE/test/helpers/types.ts` (Test helper) — `TestCliOptions`.
- ::READ `$PACKAGE/test/helpers/spawnCli.ts` (Test helper) — Spawn options for the CLI under test.
- ::READ `$PACKAGE/test/integration.test.ts` (Test) — Config and init integration suites.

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

- Update `$PACKAGE/README.md` and `$PACKAGE/knowledge/index.md` with ad-hoc defaults, global records store, `init` variants, and unchanged discovery semantics.
- Consolidate `$PACKAGE/src/config/README.md` into `knowledge/design/`: shape/defaults/record-discovery into `$PACKAGE/knowledge/design/config.md`, manifest/discovery/bundle-cache/process into new `$PACKAGE/knowledge/design/config-loading.md`; delete `$PACKAGE/src/config/README.md` and add the `config-loading.md` row to the knowledge index design table.
- Extend `$PACKAGE/test/helpers/types.ts` and `$PACKAGE/test/helpers/spawnCli.ts` with optional `env` support.
- Add integration tests for isolated `HOME`, no-config ad-hoc defaults, `init` ad-hoc and `--workspace` modes, plain default export loading without local `node_modules`, and cwd→parent discovery.
- Run `npm run ci` from `$ART_WORKS` and commit `document-and-verify-standalone-config`.

- Step 1 / 5 — Update package README
- Step 2 / 5 — Consolidate config docs into knowledge/design and delete src/config/README.md
- Step 3 / 5 — Extend `spawnCli` with env support
- Step 4 / 5 — Add integration tests
- Step 5 / 5 — Final verification and commit `document-and-verify-standalone-config`

## Steps

### Step `{1 / 5}` — Update package README

Goal: let a global-install user start without creating a config file, and document both `init` variants.

In `$PACKAGE/README.md`, update the `## Config` section (and `### Commands` if helpful):

- State that `.art-workspace.mts` is **optional** — from a global install the CLI works immediately with ad-hoc defaults: `checkouts.path: '.'` (repositories in the current directory), `data.store.basePath` at `join(homedir(), '.art-workspace', 'records')` with `gitignore: false`, and `data.checkoutRecordsPath: 'checkouts'` under that store.
- Show the ad-hoc `init` command (`art-workspace-cli init`) and the minimal ad-hoc `.art-workspace.mts` it writes (plain `export default { ... }` with no imports).
- Document `art-workspace-cli init --workspace` for Noodlestan-style workspaces and show that existing workspace manifests (explicit `checkouts.path: 'checkouts'`, `data.store.basePath: '_records/'`, `data.checkoutRecordsPath: 'checkouts'`, `discover.records.defaults`) keep working unchanged.
- Keep the global-install semantics explicit: cwd→parent discovery of `.art-workspace.mts`, reporting `Running from config at <path>` / `running without config`, and plain default export loading with no local `node_modules` required.
- Keep the `## Usage`, commands list, `--no-config-cache`, and development sections accurate.

Do not add new config keys or change the `WorkspaceConfig` shape in examples.

### Step `{2 / 5}` — Consolidate config docs into knowledge/design and delete the in-source README

Goal: make all config documentation agree with the implemented defaults.

1. In `$PACKAGE/knowledge/design/config.md` (shape/defaults):
   - Update `## Defaults` to ad-hoc values: `root.path` = config root or `process.cwd()`; `checkouts.path` = `'.'` (ad-hoc); `data.store` = `{ basePath: join(homedir(), '.art-workspace', 'records'), patterns: [{ ...recordsPattern, gitignore: false }] }`; `data.checkoutRecordsPath` = `'checkouts'` resolved against `data.store.basePath`; `discover.records` = `{ defaults: recordsPattern }`.
   - Add a short "Ad-hoc vs Workspace Defaults" subsection: ad-hoc defaults need no `.art-workspace.mts`, `checkouts/`, or `_records/repositories/` and keep records in the user-level directory; workspace mode sets `data.store.basePath: '_records/'`, `checkouts.path: 'checkouts'`, and `gitignore: false` on the store pattern explicitly, so all existing Noodlestan configs keep resolving unchanged. Mention `getDefaultGlobalRecordsBasePath()` and `createGlobalRecordsStoreOptions()` in `src/config/constants.ts` as the shared store boundary.
   - Absorb `## Record Discovery` merge semantics (`defaults`/`paths`, `entry ?? defaults ?? built-in`, `excluded` concatenation) from `$PACKAGE/src/config/README.md`; keep `## Configuration Shape` identical to `src/config/types.ts`, path resolution rules (relative `data.store.basePath` against `root.path`, absolute kept as-is, relative `data.checkoutRecordsPath` against resolved store basePath), and the gitignore caveat (gitignored checkout records need `gitignore: false` in the store pattern).
2. Create `$PACKAGE/knowledge/design/config-loading.md` (process):
   - Absorb `## Manifest File` from `$PACKAGE/src/config/README.md`: manifest optional, plain `export default { ... }` needs no imports/local `node_modules` under a global install, `defineConfig` optional for type checking; document `init` (ad-hoc plain default export) and `init --workspace` (workspace-shaped starting manifest).
   - Absorb `## Discovery`: cwd→parent walk, `Running from config at <path>` / `running without config` banners, no-manifest fallback to ad-hoc defaults, config root anchoring relative paths (note the global default `basePath` is absolute, so it is not anchored to the config root).
   - Absorb `## Bundle Cache`: cache directory `<config-root>/node_modules/.art-workspace/`, reuse on unchanged inputs, rebuild on miss, `--no-config-cache` bypass, legacy-bundle cleanup, `simple-git` external.
   - Absorb/refresh `## How It Is Used` (currently in `config.md`): `findReusableBundle` → `compileConfig` → `importConfigModule` → `defineConfig({ ...config, root: { path: rootPath } })`, with manifest-present loading unchanged by ad-hoc defaults.
3. Delete `$PACKAGE/src/config/README.md` (`git rm`); verify no references to it remain in `$PACKAGE` (excluding `node_modules`/`dist`).
4. In `$PACKAGE/knowledge/index.md`:
   - Update the `### Global vs local modes` `init` bullet and the `### Workspace config shape` default bullets (`checkouts` default `'.'` in ad-hoc mode, `'checkouts'` in workspace mode; `data.store.basePath` default user-level global records dir with `gitignore: false` in ad-hoc mode, `_records/` in workspace mode), while keeping cwd→parent discovery and plain default export semantics unchanged.
   - Replace the "documented in [design/config.md](design/config.md) and in `src/config/README.md`" reference with references to `design/config.md` and `design/config-loading.md`, and add a `config-loading.md` row to the Design Documents table.

### Step `{3 / 5}` — Extend `spawnCli` with env support

Goal: let integration tests isolate `HOME` so they never read or write the host user's records directory.

In `$PACKAGE/test/helpers/types.ts`, add `env?: NodeJS.ProcessEnv;` to `TestCliOptions` with a short doc comment (`/** Extra environment variables for the spawned CLI. */`).

In `$PACKAGE/test/helpers/spawnCli.ts`, pass `env: { ...process.env, ...options.env }` alongside `cwd` in the `spawn(...)` options. Keep the default behaviour identical when `options.env` is omitted.

### Step `{4 / 5}` — Add integration tests

Goal: prove end-to-end that ad-hoc and workspace modes work from a global-install-like temp directory.

In `$PACKAGE/test/integration.test.ts`:

1. In `describe('config')`:
   - Update the existing "WHEN no manifest exists in the cwd or any parent, advertises running without config" test to pass `env: { HOME: root }` and additionally assert `_records` was NOT created in `root` (`expect(existsSync(join(root, '_records'))).toBe(false)`).
   - Add a test for parent discovery: write a plain default export `.art-workspace.mts` in a parent temp dir (e.g. `export default { checkouts: { path: 'nested-checkouts' } };`), create a nested `child` working directory, run `spawnCli({ args: ['sanity'], cwd: child, env: { HOME: child } })`, and assert code `0` and `Running from config at ${join(realpathSync(parent), MANIFEST_FILE)}` (and no `not found at`).
   - Keep the existing cwd manifest and malformed manifest tests unchanged.
2. In `describe('commands')` → `describe('init')`:
   - Update the default `init` test to pass `env: { HOME: root }` and assert ad-hoc content: `root: { path: process.cwd() }`, `checkouts: { path: '.' }`, `checkoutRecordsPath: 'checkouts'`, `store:`, `gitignore: false`, the resolved isolated global basePath literal (`join(root, '.art-workspace', 'records')`), no `import `, and `existsSync(join(root, 'node_modules')) === false`.
   - Add a `--workspace` test (`args: ['init', '--workspace']`) asserting workspace-shaped content: `checkouts: { path: 'checkouts' }`, `basePath: '_records/'`, `checkoutRecordsPath: 'checkouts'`, `discover:`, `records:`, and no `import `.
   - Update the "WHEN the manifest was created, subsequent runs discover and load it" test to pass `env: { HOME: root }` to both `spawnCli` calls, keeping `Running from config at ...` assertion and no `not found at`.
   - Keep the overwrite-refusal test unchanged.

Use the existing `makeTempDir`, `removeTempDirs`, `spawnCli`, and `output` helpers; do not introduce `it.todo()`. On macOS, `process.cwd()` reports the symlink-resolved temp path — use `realpathSync` where comparing paths, as existing tests do.

### Step `{5 / 5}` — Final verification and commit `document-and-verify-standalone-config`

Run `npm run ci` and `npm run peer:check` from `$ART_WORKS` and confirm all lint/format, build, unit, and integration suites pass.

---

#### Commit: `document-and-verify-standalone-config`

**Policy:** AUTONOMOUS — Agent should commit autonomously, push, and proceed to the next step.

**Message:**

```
docs(art-workspace-cli): Document ad-hoc config defaults and init variants.

- Document ad-hoc defaults, global records store, and --workspace; consolidate config docs in knowledge/design.
- Add spawnCli env support and integration tests for isolated global-install usage.
- Verify plain default export loading without a local node_modules.
```

---

## Final Verification

**Instructions:**

- Verify that commits have been executed and pushed (or not pushed) according to the commit's policy.
- Verify `$PACKAGE/README.md`, `$PACKAGE/knowledge/design/config.md`, `$PACKAGE/knowledge/design/config-loading.md`, and `$PACKAGE/knowledge/index.md` consistently describe ad-hoc defaults, the user-level records store, `init` / `init --workspace`, and unchanged cwd→parent discovery with plain default export loading; verify `$PACKAGE/src/config/README.md` is deleted and no references to it remain in `$PACKAGE` (excluding `node_modules`/`dist`).
- Verify integration coverage proves no `_records/` in cwd with no config, isolated `HOME` behaviour, ad-hoc and `--workspace` init, subsequent manifest discovery without local `node_modules`, and parent-directory discovery.
- Verify `WorkspaceConfig`, `loadWorkspaceConfig` manifest compile/cache, and `discoverConfigRoot` remain unchanged.
- Execute the **Verifying Completion** step as defined in the "Operating Instructions" section.
- Report according to the "How to Report Back to the Delegator" instructions.
