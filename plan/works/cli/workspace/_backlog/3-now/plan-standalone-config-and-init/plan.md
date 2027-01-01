# Plan: Standalone Config and Init

**ID:** `standalone-config-and-init`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Make `@art-works/workspace-cli` work from a global install with no workspace-shaped config, `checkouts/`, or `_records/repositories/` by adopting ad-hoc config defaults and an ad-hoc `init` bootstrap while keeping existing Noodlestan workspace configs unchanged.

**Description:** Three iterations: switch config defaults to an ad-hoc user-level records store and config-root checkouts; evolve `init` to emit an ad-hoc plain default export with a `--workspace` opt-in for the workspace-shaped manifest; document the defaults and verify both modes with unit and integration tests.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable              | Resolved Path                                 | Purpose                                                  |
| --------------------- | --------------------------------------------- | -------------------------------------------------------- |
| `$WORKSPACE`          | Current working directory                     | Workspace root directory                                 |
| `$DOMAINS`            | `$WORKSPACE/.agents/domains`                  | Domain resources directory                               |
| `$ART_WORKS`          | `$WORKSPACE/checkouts/art-works`              | Art Works implementation repository                      |
| `$PACKAGE`            | `$ART_WORKS/cli/workspace`                    | Art Workspace Cli package                                |
| `$ART_WORKS_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/works` | Art Works planning package in the Artificials repository |

## Summary

Make the CLI immediately usable from a global install without a `.art-workspace.mts`, `checkouts/`, or `_records/repositories/` by defaulting to a user-level records store and `checkouts.path: '.'`, evolving `init` to bootstrap that ad-hoc setup with a `--workspace` opt-in, and documenting and testing both modes; scope is `$PACKAGE` as coordinated by the `standalone-art-workspace-cli` milestone.

## Scope

`$PACKAGE/src/config/*`, `$PACKAGE/src/commands/init/runInit.ts`, `$PACKAGE/src/index.ts` (init option wiring), package and knowledge documentation, and unit/integration tests. Existing `WorkspaceConfig` keys stay unchanged; existing Noodlestan workspace manifests keep resolving identically.

### (Scope) Package: Art Workspace Cli

**Record:** `$PACKAGE/_records/package.art`

**Role:** — Changes required.

**Partial:**

- `owner` — Project: Art Works
- `path` — `cli/workspace`
- `canonicalName` — `@art-works/workspace-cli`

**Changes:**

- Anchor ad-hoc defaults on `data.store`, `data.checkoutRecordsPath`, and `checkouts.path` with no new public config keys.
- Evolve `init` to write an ad-hoc manifest by default and retain the workspace-shaped manifest under `--workspace`.
- Update documentation and add unit/integration coverage for ad-hoc and workspace modes.

**Operations:**

- Run `npm run ci` from `$ART_WORKS` for each implementation iteration.

**Dependencies:**

- None.

## Execution Context

Execution occurs from `$WORKSPACE/`; implementation work happens in `$ART_WORKS` (`$PACKAGE`) and planning work in `$ART_WORKS_PLANNING/cli/workspace/_backlog/3-now/plan-standalone-config-and-init/`. Verification runs `npm run ci` from `$ART_WORKS`.

## Upstream Work

- Milestone: Standalone Art Workspace Cli – `$ART_WORKS_PLANNING/cli/workspace/_roadmap/3-now/milestone-standalone-art-workspace-cli/milestone.md`
- Parking Lot: Art Workspace Cli Planning – `$ART_WORKS_PLANNING/cli/workspace/_backlog/6-plan/_parking-lot.md`

## Required Skills

- `write-plan` – `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` – `$WORKSPACE/.agents/skills/render-template/SKILL.md`

## Domains

- Plans – `$DOMAINS/plans/index.md`
- Work – `$DOMAINS/work/index.md`

## Resource Kinds in Scope

- Package – `$DOMAINS/packages/structures/package.art`

## Workflows

- Planning Work – `$DOMAINS/work/workflows/planning-work/workflow.art`
- Executing Work – `$DOMAINS/work/workflows/executing-work/workflow.art`

## Knowledge

- Guide: Noodlestan Workspace – `$WORKSPACE/_guide.md`
- Guide: Art Works – `$ART_WORKS/_guide.md`
- Conventions: Writing Commit Message – `$WORKSPACE/knowledge/conventions/writing-commit-message.art`

---

## Items:

| Iteration / Instructions                                                                                   | Status  |
| ---------------------------------------------------------------------------------------------------------- | ------- |
| Iteration: Ad-hoc Config Defaults `./instructions/ad-hoc-config-defaults.md`                               | `READY` |
| Iteration: Evolve Init Command `./instructions/evolve-init-command.md`                                     | `READY` |
| Iteration: Document and Verify Standalone Config `./instructions/document-and-verify-standalone-config.md` | `READY` |

### Iteration: Ad-hoc Config Defaults

**Id:** `ad-hoc-config-defaults`

**Status:** `READY`

**Purpose:** Make default configuration ad-hoc-first so no `.art-workspace.mts`, `checkouts/`, or `_records/repositories/` is required.

**Description:** Add user-level global records store helpers in `src/config/constants.ts`, switch `defineConfig` and `loadWorkspaceConfig` defaults to `checkouts.path: '.'` and a user-level `data.store.basePath`, keep `data.checkoutRecordsPath: 'checkouts'` relative to the store, and update config unit tests while preserving path resolution, manifest compile/cache, cwd→parent discovery, and plain default export loading.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/ad-hoc-config-defaults.md`

**Changes:**

- Add `getDefaultGlobalRecordsBasePath()` and `createGlobalRecordsStoreOptions()` in `$PACKAGE/src/config/constants.ts`, using `join(homedir(), '.art-workspace', 'records')` and `gitignore: false` in the store pattern; keep `DEFAULT_RECORDS_PATTERN`, `DEFAULT_CHECKOUT_RECORDS_PATH`, and workspace store options available for explicit workspace configs.
- Change `$PACKAGE/src/config/defineConfig.ts` defaults to `checkouts.path: '.'` and the global records store options, without changing relative/absolute path resolution rules or `normalizeRecordPaths`.
- Change `$PACKAGE/src/config/loadWorkspaceConfig.ts` `DEFAULT_CONFIG` to reuse the shared constants and ad-hoc defaults; keep the manifest compile/cache pipeline and `defineConfig({ ...config, root: { path: rootPath } })` intact.
- Update `defineConfig.test.ts`, `loadWorkspaceConfig.test.ts`, and `createConfig.test.ts` for ad-hoc defaults and assert Noodlestan-shaped manifests still resolve `_records/` and `checkouts` unchanged.
- Verify `npm run ci` from `$ART_WORKS`.

**Dependencies:**

- None.

#### Commits:

| ID                       | Repository / Checkout / Branch    | Policy       | Hash  | Status     |
| ------------------------ | --------------------------------- | ------------ | ----- | ---------- |
| `ad-hoc-config-defaults` | Art Works / `$ART_WORKS` / `main` | `AUTONOMOUS` | (TBD) | `AUTHORED` |

##### Commit: `ad-hoc-config-defaults`

**Repository:** Art Works

**Message:**

```
build(art-workspace-cli): Default config to ad-hoc global records store.

- Add user-level records store defaults anchored on existing config keys.
- Switch defineConfig and loadWorkspaceConfig defaults without altering path resolution.
- Update config unit tests for ad-hoc defaults and workspace compatibility.
```

### Iteration: Evolve Init Command

**Id:** `evolve-init-command`

**Status:** `READY`

**Purpose:** Let `init` bootstrap an ad-hoc configuration by default and opt into the workspace-shaped manifest with `--workspace`.

**Description:** Replace the single workspace-shaped `INIT_MANIFEST_SOURCE` in `runInit.ts` with an ad-hoc plain default export containing no imports and a `--workspace` variant that preserves the existing Noodlestan starting manifest; wire the option in `src/index.ts` and update unit tests.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/evolve-init-command.md`

**Changes:**

- In `$PACKAGE/src/commands/init/runInit.ts`, emit an ad-hoc `.art-workspace.mts` by default with `checkouts.path: '.'`, `data.store.basePath` at the user-level records directory (interpolated with `JSON.stringify(getDefaultGlobalRecordsBasePath())`), `data.checkoutRecordsPath: 'checkouts'`, and a plain `export default { ... }` with no imports; keep refusing to overwrite an existing manifest.
- Add a `--workspace` mode that emits the existing workspace-shaped manifest (`checkouts.path: 'checkouts'`, `data.store.basePath: '_records/'`, `data.checkoutRecordsPath: 'checkouts'`, `discover.records.defaults`).
- Wire `init --workspace` in `$PACKAGE/src/index.ts` while keeping `init` argument-free usage intact.
- Update `$PACKAGE/src/commands/init/runInit.test.ts` for both modes, plain default export, no local `node_modules` dependency, and overwrite refusal.
- Update `$PACKAGE/test/integration.test.ts` default-`init` assertions to the ad-hoc content so `npm run ci` passes in this iteration; full `--workspace` and isolated-`HOME` coverage lands in the next iteration.
- Verify `npm run ci` from `$ART_WORKS`.

**Dependencies:**

- Iteration: Ad-hoc Config Defaults.

#### Commits:

| ID                    | Repository / Checkout / Branch    | Policy       | Hash  | Status     |
| --------------------- | --------------------------------- | ------------ | ----- | ---------- |
| `evolve-init-command` | Art Works / `$ART_WORKS` / `main` | `AUTONOMOUS` | (TBD) | `AUTHORED` |

##### Commit: `evolve-init-command`

**Repository:** Art Works

**Message:**

```
build(art-workspace-cli): Bootstrap ad-hoc config from init.

- Write an ad-hoc plain default export from init by default.
- Add --workspace for the existing workspace-shaped starting manifest.
- Update init unit tests for both modes and no local node_modules dependency.
```

### Iteration: Document and Verify Standalone Config

**Id:** `document-and-verify-standalone-config`

**Status:** `READY`

**Purpose:** Document the ad-hoc defaults and verify global-install config and init behaviour end to end.

**Description:** Update the package README and knowledge design docs — consolidating `src/config/README.md` into `knowledge/design/` (`config.md` for shape/defaults, new `config-loading.md` for discovery/cache/process) and deleting the in-source README — for ad-hoc and workspace defaults and `init` variants; add `env` support to the `spawnCli` test helper and integration tests covering isolated `HOME`, ad-hoc and `--workspace` init, parent discovery, and plain default export without local `node_modules`; run `npm run ci`.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/document-and-verify-standalone-config.md`

**Changes:**

- Update `$PACKAGE/README.md` and `$PACKAGE/knowledge/index.md` with the ad-hoc defaults, user-level records directory, `init` variants, and unchanged cwd→parent discovery semantics.
- Consolidate `$PACKAGE/src/config/README.md` into `knowledge/design/`: shape/defaults/record-discovery content into `$PACKAGE/knowledge/design/config.md`, manifest/discovery/bundle-cache/loading-process content into new `$PACKAGE/knowledge/design/config-loading.md`; delete `$PACKAGE/src/config/README.md` and add the `config-loading.md` row to the knowledge index design table.
- Extend `$PACKAGE/test/helpers/types.ts` and `$PACKAGE/test/helpers/spawnCli.ts` with optional `env` support so integration tests can isolate `HOME`.
- Add integration tests in `$PACKAGE/test/integration.test.ts` for no-config ad-hoc defaults with isolated `HOME`, `init` ad-hoc and `--workspace` variants, subsequent discovery of the plain default export with no local `node_modules`, and parent-directory discovery.
- Verify `npm run ci` from `$ART_WORKS`.

**Dependencies:**

- Iteration: Ad-hoc Config Defaults.
- Iteration: Evolve Init Command.

#### Commits:

| ID                                      | Repository / Checkout / Branch    | Policy       | Hash  | Status     |
| --------------------------------------- | --------------------------------- | ------------ | ----- | ---------- |
| `document-and-verify-standalone-config` | Art Works / `$ART_WORKS` / `main` | `AUTONOMOUS` | (TBD) | `AUTHORED` |

##### Commit: `document-and-verify-standalone-config`

**Repository:** Art Works

**Message:**

```
docs(art-workspace-cli): Document ad-hoc config defaults and init variants.

- Document ad-hoc defaults, global records store, and --workspace; consolidate config docs in knowledge/design.
- Add spawnCli env support and integration tests for isolated global-install usage.
- Verify plain default export loading without a local node_modules.
```

---

## Work

### Next

Delegate iteration `ad-hoc-config-defaults` using `./instructions/ad-hoc-config-defaults.md`.

### Blockers

- None.

---

## Operating Instructions

| Operation              | Source                                                        | Origin | Overrides | Workflow       | Purpose                                                      |
| ---------------------- | ------------------------------------------------------------- | ------ | --------- | -------------- | ------------------------------------------------------------ |
| Setting Up             | `$WORKSPACE/_guide.md`                                        |        |           | Executing Work | Prepare the execution environment.                           |
| Writing Commit Message | `$WORKSPACE/knowledge/conventions/writing-commit-message.art` |        |           | Planning Work  | Write standardized message according to context conventions. |
| Verifying Completion   | `$ART_WORKS/_guide.md`                                        |        |           | Executing Work | Confirm the work item satisfies its intended outcome.        |

::READ `$WORKSPACE/knowledge/conventions/writing-commit-message.art` — Commit message conventions.

---

## Coordination

### Not In Scope

- **Repository discovery and synthesized records** — `repos discover <path>` and minimal repository record synthesis belong to the companion Phase 1 plan `plan-repo-discovery-and-synthesized-records`.
- **Command restructure** — `repos`/`checkouts`/`checkout` groups, `checkouts clone`, and removal commands belong to Phase 2 of the milestone.
- **Public config schema redesign** — no new keys on `WorkspaceConfig` or `PartialWorkspaceConfig`; no new config file names or discovery locations.
- **Publishing** — releasing `@art-works/workspace-cli` follows the milestone follow-up once the standalone surface is stable.

### Evidence

- `$PACKAGE/src/config/types.ts` defines `WorkspaceConfig` with `root`, `checkouts.path`, `data.store`, `data.checkoutRecordsPath`, and `discover.records.paths`; no new fields are needed for ad-hoc use.
- `$PACKAGE/src/config/constants.ts` fixes `DEFAULT_RECORDS_STORE_OPTIONS` at `_records/` with `gitignore: true`, and `$PACKAGE/src/config/defineConfig.ts` resolves a relative `data.store.basePath` against `root.path` and a relative `data.checkoutRecordsPath` against `storeBasePath`.
- `$PACKAGE/src/config/loadWorkspaceConfig.ts` uses `DEFAULT_CONFIG` only when no manifest exists; when a manifest exists it passes the default export through `defineConfig({ ...config, root: { path: rootPath } })`.
- `$PACKAGE/src/private/cli/createConfig.ts` walks cwd→parents for `.art-workspace.mts`, reports `Running from config at <path>` / `running without config`, and calls `loadWorkspaceConfig`; `$PACKAGE/src/config/README.md` documents plain default export loading without local `node_modules`.
- `$PACKAGE/src/commands/init/runInit.ts` emits a single workspace-shaped manifest constant and refuses to overwrite an existing one; `$PACKAGE/test/integration.test.ts` verifies `init` and subsequent `sanity` discovery in a temp directory.
- `$WORKSPACE/.art-workspace.mts` sets `data.store.basePath: '_records/'`, `gitignore: false`, `data.checkoutRecordsPath: 'checkouts'`, and `checkouts.path: 'checkouts'` explicitly, so existing Noodlestan workspace configs are unaffected by default changes.

### Findings

- `DEFAULT_CONFIG` in `loadWorkspaceConfig.ts` duplicates `DEFAULT_RECORDS_PATTERN` inline; centralising constants removes the drift risk between no-manifest defaults, `defineConfig` defaults, and `init` output.
- `checkouts.path` is consumed as `join(config.root.path, config.checkouts.path)` in `createCheckout.ts`, `scanExtraneousCheckouts.ts`, `cloneSpecific.ts`, and `presentCheckoutReport.ts`; `'.'` therefore points at the config root without requiring a `checkouts/` directory.
- `makeCheckoutFilename.ts`, `upsertCheckoutRecord.ts`, and `createFSRecordsAdapter(config.data.store)` rely on checkout records staying inside `data.store.basePath`; keeping `data.checkoutRecordsPath: 'checkouts'` relative to the global store preserves that invariant.
- `spawnCli` in `$PACKAGE/test/helpers/spawnCli.ts` does not currently accept an `env` override, so integration tests cannot isolate `HOME` without a helper extension.

### Decisions

- **No config shape change** — `WorkspaceConfig`, `PartialWorkspaceConfig`, `.art-workspace.mts`, and cwd→parent discovery stay as-is; only default values and `init` output evolve.
- **Ad-hoc records store** — `getDefaultGlobalRecordsBasePath()` returns `join(homedir(), '.art-workspace', 'records')` so synthesized and checkout records live in a user-level directory outside any workspace; the store pattern overrides `gitignore` to `false`. This path is the shared store boundary for the companion repository-discovery plan.
- **Ad-hoc checkouts path** — `checkouts.path` defaults to `'.'` for ad-hoc mode; existing workspace manifests that declare `'checkouts'` keep their layout.
- **Init variants** — `init` writes an ad-hoc plain default export (Node builtins only) by default; `init --workspace` writes the existing workspace-shaped starting manifest.
- **Config docs in knowledge/design** — split by aspect (`config.md` shape/defaults, `config-loading.md` discovery/cache/process) instead of one merged file; `src/config/README.md` is deleted in Iteration 3.
- **Path resolution unchanged** — a relative `data.store.basePath` resolves against `root.path`, an absolute basePath is kept as-is, and a relative `data.checkoutRecordsPath` resolves against the store basePath.

### Knowledge to Update

- `$PACKAGE/README.md` — Config and `init` usage for ad-hoc and workspace modes.
- `$PACKAGE/knowledge/design/config.md` — Config shape, defaults, record discovery, and `init` variants (absorbed from `src/config/README.md` Defaults/Record Discovery).
- `$PACKAGE/knowledge/design/config-loading.md` (new) — Manifest file, discovery, bundle cache, and loading pipeline (absorbed from `src/config/README.md` Manifest/Discovery/Bundle Cache).
- `$PACKAGE/src/config/README.md` — Deleted after consolidation (a README inside `src/` is unprecedented in this package).
- `$PACKAGE/knowledge/index.md` — Global install execution model and workspace config shape section.

### Follow Ups

- Align the companion repo-discovery plan with `join(homedir(), '.art-workspace', 'records')` as the global-install records store boundary.
- Publish `@art-works/workspace-cli` once standalone discovery and the Phase 2 command restructure land.

### Feedback

- None.
