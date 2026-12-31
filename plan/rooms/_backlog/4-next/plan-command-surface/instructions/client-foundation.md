# Instructions: `client-foundation`

**Plan:** `command-surface`

**Iteration Id:** `client-foundation`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-command-surface/instructions/client-foundation__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `client-foundation`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable             | Resolved Path                                  | Purpose                         |
| -------------------- | ---------------------------------------------- | ------------------------------- |
| `$WORKSPACE`         | Current working directory                      | Workspace root directory        |
| `$ART_ROOMS`         | `$WORKSPACE/checkouts/art-rooms`               | Implementation repository       |
| `$ART_ROOMS_POC`     | `$ART_ROOMS/cli/rooms-poc`                     | Package to modify               |
| `$ART_WORKSPACE_CLI` | `$WORKSPACE/checkouts/art-works/cli/workspace` | Layout and dependency reference |

## Working Agreements

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `client-foundation`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

The package installs, builds, tests, and lints locally, and its CLI skeleton mirrors the workspace CLI: commander index, config, command context (logger/operations), and an opencode client wrapper that attaches to the running service, verifies its version, and can deliver a confirmed probe message. No real `send envelope`/`list identities` behaviour yet — stubs only.

## Mandatory Reading

- `$ART_ROOMS_POC/knowledge/design/cli.md` — command surface, output contract, configuration, foundations.
- `$ART_ROOMS_POC/knowledge/design/opencode.md` — connection, operations, identity mapping, verified surface, client wrapper specification.
- `$ART_ROOMS_POC/knowledge/design/errors.md` — result contract and error taxonomy.
- `$ART_ROOMS_POC/knowledge/adr/opencode.md` — transport decisions.
- `$ART_WORKSPACE_CLI/src/index.ts` — commander program layout to mirror.
- `$ART_WORKSPACE_CLI/src/private/context/createCommandContext.ts` — command context pattern.
- `$ART_WORKSPACE_CLI/src/config/index.ts` and `$ART_WORKSPACE_CLI/src/config/defineConfig.ts` — config subpath to mirror.
- `$ART_WORKSPACE_CLI/build.config.mjs` and `$ART_WORKSPACE_CLI/tsconfig.types.json` — multi-entry build to mirror.
- `$ART_ROOMS/node_modules/@noodlestan/conventions-typescript/art/index.md` — TypeScript conventions (follow links in case of ambiguity).

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

Run from `$ART_ROOMS`:

```bash
npm ci
```

### Writing Commit Message

Read `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and follow `$WORKSPACE/_guide.md`.

### Verifying Completion

Run from `$ART_ROOMS_POC`:

```bash
npm run lint
npm run build
npm run test:unit
```

Then run from `$ART_ROOMS`:

```bash
npm run lint
node $WORKSPACE/checkouts/commons/cli/peer/dist/index.mjs check --root $ART_ROOMS
```

All steps MUST pass.

---

## Changes

- Step 1 / 8 — Add runtime dependencies
- Step 2 / 8 — Commit `add-runtime-dependencies`
- Step 3 / 8 — Mirror the workspace build surface
- Step 4 / 8 — Add config and options
- Step 5 / 8 — Add command context
- Step 6 / 8 — Implement the opencode client wrapper
- Step 7 / 8 — Add commander index, command stubs, and the long-running process
- Step 8 / 8 — Commit `add-cli-foundation`

## Steps

### Step `1 / 8` — Add runtime dependencies

Goal: `package.json` carries the exact runtime pins. In `$ART_ROOMS_POC/package.json` add to `dependencies` (exact versions, no ranges):

- `commander`: `12.0.0`
- `@art-lib/config`: `0.0.2`
- `@art-lib/logger`: `0.0.5`
- `@art-lib/operations`: `0.0.4`
- `@opencode/client`: `2.2.5`

Run `npm install` from `$ART_ROOMS` to regenerate the lockfile. Do not add anything else in this step.

#### Commit: `add-runtime-dependencies`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```
build(rooms-poc): Add commander, Art Lib, and opencode SDK dependencies.
```

### Step `3 / 8` — Mirror the workspace build surface

Goal: the build matches `$ART_WORKSPACE_CLI` so the `./config` subpath export works.

- Create `src/globals.d.ts` declaring `__BUILD_VERSION__` (mirror the workspace file).
- Replace `build.config.mjs` with the workspace pattern: `entryPoints: ['src/index.ts', 'src/config/index.ts']`, `define: { __BUILD_VERSION__: JSON.stringify(version) }`, `external` for runtime deps that must stay external (mirror the workspace list, adapted), and the `postBuildPlugin` types step from `@noodlestan/esbuild/plugins`.
- Create `tsconfig.types.json` mirroring the workspace file.
- In `package.json`, add the `./config` export (`types: ./dist/config/index.d.ts`, `import: ./dist/config/index.mjs`).
- Esbuild question: try `npm run build`. If the multi-entry/types build fails locally, add `esbuild` `0.28.2` to `devDependencies` (mirroring the workspace CLI) and record the outcome in your report; otherwise record that root `@noodlestan/esbuild` tooling suffices. Do not add it speculatively.

### Step `4 / 8` — Add config and options

Goal: typed configuration with the documented resolution order (flag > environment > built-in default; no config file in the PoC).

- Create `src/config/` mirroring the workspace layout: `types.ts` (config shape: service file path, remote server URL, expected version default `2.2.5`, process endpoint, project directory, confirmation timeout default `30`), `constants.ts`, `defineConfig.ts`, `loadRoomsConfig.ts` (merge CLI options over environment over defaults), and `index.ts` exporting `defineConfig`, the loader, and types.
- Create `src/options/`: `parseOutputModeOption.ts` (mirror the workspace file), `parseServerOption.ts` (`--server`), `parseEndpointOption.ts` (`--endpoint`).
- Colocated unit test for the loader: precedence flag > env > default, expected-version default.

### Step `5 / 8` — Add command context

Goal: every command run gets logger, operations log, config, and output mode exactly like the workspace CLI.

- Create `src/private/context/types.ts` (`RoomsContext`: config, logger, operations) and `src/private/context/createCommandContext.ts` mirroring the workspace pattern: create the logger (`@art-lib/logger`), open the operations log (`@art-lib/operations`) and log the boot operation, load config, set the output mode.
- Keep the opencode client out of the context for this iteration if the wrapper (next step) prefers lazy creation; otherwise construct it there. Either way, commands receive one context object.

### Step `6 / 8` — Implement the opencode client wrapper

Goal: `src/private/opencode/` implementing the Client Wrapper Specification in `$ART_ROOMS_POC/knowledge/design/opencode.md`. Commands never call `@opencode/client` directly.

- Attach: `Service.discover()` from `@opencode/client/service` (local mode) or explicit remote URL from config; basic auth via `Service.headers(endpoint)` / configured password. Verify with `server.info()`; version mismatch throws a coded error (`SERVER_ERROR`, naming expected/observed). Absent service throws `SERVER_ERROR`. Never spawn, replace, or stop any service.
- Operations: paginated `session.list` (cursor), `session.get`, `session.create` (title/agent/model/metadata/location), `session.remove`, `session.active`, `message.list`, inbox listing, `session.prompt` delivery (caller idempotency id, correlation metadata, `delivery` steer/queue, `resume` unset), `session.wait`, and `event.subscribe` with `AbortSignal`. Discover exact method names from the installed `@opencode/client@2.2.5` types; if a named method differs, adapt and record the deviation in your report.
- Errors: one coded error type carrying the `design/errors.md` codes. Map: network/discovery/version failures → `SERVER_ERROR`; thrown `SessionNotFoundError` → `UNKNOWN_IDENTITY`; creation rejection → `SESSION_START_FAILED`. Full result-contract wiring lands in iteration 4; this iteration only needs the wrapper-level mapping correct for the probe (step 8).
- Confirmation helper: given a prompt acknowledgement, confirm processing by inbox→message transition (same message id) and/or `session.wait` plus assistant reply, bounded by the configured timeout (default 30s); timeout or an `idle`/`failed` message throws `DELIVERY_FAILED` (an `idle` error of type `provider.no-route` maps to `INVALID_MODEL`).
- Colocated unit tests with a mocked client: attach/version-mismatch, error mapping, confirmation timeout, `provider.no-route` mapping.

### Step `7 / 8` — Add commander index, command stubs, and the long-running process

Goal: the binary runs, commands are wired through the context, and the process model exists (behaviour lands in iterations 2–3).

- Replace `src/index.ts` with the commander program mirroring the workspace CLI: shebang, program name `art-rooms-poc`, version from `__BUILD_VERSION__`, global `--output` option, nested `send envelope` and `list identities` commands with the flags from `design/cli.md` (including `--queue`, `--timeout`, `--server`, `--endpoint`, `--json`), each delegating to its run function with a created context. Add a hidden/internal way to run the process (e.g. a `serve` subcommand) if your process design needs one — record the choice in your report.
- Create `src/commands/send-envelope/runSendEnvelope.ts` and `src/commands/list-identities/runListIdentities.ts` stubs: create context, log the command operation, attach via the wrapper. `list identities` stub returns `{ok: true, identities: []}` through the present helper; `send envelope` stub returns `{ok: false, error: {code: "INVALID_PARAMS", message: "…not implemented until iteration 3"}}`. Real behaviour replaces these in iterations 2–3.
- Create `src/private/present/` output helpers: print exactly one `{ok, …}` JSON object on stdout under `--json`, human line otherwise; log lines to stderr only.
- Implement the long-running process minimally: started explicitly or lazily on first CLI invocation, loopback endpoint for the thin CLI clients, in-memory identity registry seeded at attach from sessions matching the `envelope:{room}:{identity}` title convention (exact-match client-side after full pagination; ambiguity is skipped and reported, never guessed), extended at creation (iteration 3 wires creation). The process never launches an opencode server. Keep the registry/process code small — iterations 2–3 fill in behaviour; this step proves the lifecycle (start, attach, serve one list call, shutdown cleanly without touching the shared service).
- Update `src/constants.ts` only if needed (`CLI_NAME` stays `@art-rooms/poc`).

#### Commit: `add-cli-foundation`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```
build(rooms-poc): Add commander index, config, context, and opencode client.
```

### Step `8 / 8` — Probe verification (before the second commit)

Goal: prove the wrapper against the real running service, then clean up.

- Write a temporary probe (scratch script outside the repo, or a temporary `test/probe-wrapper.test.ts` that you delete before committing) using the wrapper against the discovered service (scratch directory as location):
  1. attach + version check,
  2. create a probe session titled `envelope:main:probe-client-foundation` with explicit model/agent,
  3. deliver a short prompt and confirm processing (message transition/reply),
  4. prompt with a bogus model on a second probe session and capture the `provider.no-route` failure mapping,
  5. remove both probe sessions and verify `session.get` reports not found.
- Record probe outputs (trimmed) in your report. Delete all probe sessions — verify none remain.
- If implementation reveals drift from `design/opencode.md`, update that document in the `add-cli-foundation` commit and call out the drift prominently in your report; otherwise do not touch knowledge files.

---

## Final Verification

- Verify both commits exist locally with policy `NOPUSH` (nothing pushed).
- Verify `npm run lint`, `npm run build`, and `npm run test:unit` pass from `$ART_ROOMS_POC`; `npm run lint` passes from `$ART_ROOMS`; peer check on `$ART_ROOMS` passes with no findings.
- Verify the probe ran against the discovered service and every probe session was deleted.
- Verify no knowledge files changed unless drift was found (and if so, the change is in the foundation commit and flagged in the report).
- Execute the **Verifying Completion** step as defined in the Operating Instructions.
- Report according to the "How to Report Back to the Delegator" instructions.
