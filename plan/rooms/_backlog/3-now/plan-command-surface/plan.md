# Plan: Command Surface

**ID:** `command-surface`

**Status:** `WORKING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Implement `send envelope` and `list identities` in `@art-rooms/poc` over the opencode server API.

**Description:** Plan record with 4 iterations, executed within `$ART_ROOMS_POC`.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Defines the plan structure and nested types.

---

## Path Variables

| Variable              | Resolved Path                                  | Purpose                               |
| --------------------- | ---------------------------------------------- | ------------------------------------- |
| `$WORKSPACE`          | Current working directory                      | Workspace root directory              |
| `$ARTIFICIALS`        | `$WORKSPACE/checkouts/artificials`             | Planning repository                   |
| `$ART_ROOMS_PLANNING` | `$ARTIFICIALS/plan/rooms`                      | The Art Rooms planning package        |
| `$ART_ROOMS`          | `$WORKSPACE/checkouts/art-rooms`               | Art Rooms implementation repository   |
| `$ART_ROOMS_POC`      | `$ART_ROOMS/cli/rooms-poc`                     | The Art Rooms PoC package (throwaway) |
| `$ART_WORKSPACE_CLI`  | `$WORKSPACE/checkouts/art-works/cli/workspace` | Layout and dependency reference       |

## Summary

Add the two entry points to `@art-rooms/poc`, mirroring `$ART_WORKSPACE_CLI` closely: commander index with nested commands, command context carrying config/logger/operations, and colocated unit tests. `send envelope` looks up or creates the receiver session in the process registry (single constant internal room), delivers the envelope, and returns an identity object; `list identities` lists the identities held in the process registry.

## Context

### Upstream Work

| Kind      | Path                                                                       | Role                                                                |
| --------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Milestone | `$ART_ROOMS_PLANNING/_roadmap/3-now/milestone-rooms-poc/milestone.md`      | Parent milestone; source of the plan outline.                       |
| Plan      | `$ART_ROOMS_PLANNING/_backlog/1-done/plan-client-wrapper-research/plan.md` | Blocking predecessor: verified transport + wrapper design.          |
| Spike     | `$ART_ROOMS_POC/knowledge/design/opencode.md` (Verification, 2026-12-30)   | Verified attach/identify/deliver surface and wrapper specification. |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions.

### Knowledge

::READ `$ART_WORKSPACE_CLI/src/index.ts` (Source) — Commander program layout, command registration, context creation. Relevant for Executing Work Step.

::READ `$ART_WORKSPACE_CLI/package.json` (Manifest) — dependency pins to mirror. Relevant for Executing Work Step.

::READ `$ART_ROOMS_POC/knowledge/design/cli.md` (Design) — Command surface, parameters, output contract, foundations. Relevant for Executing Work Step.

::READ `$ART_ROOMS_POC/knowledge/design/opencode.md` (Design) — Client connection, operations, identity mapping, spike findings. Relevant for Executing Work Step.

::READ `$ART_ROOMS_POC/knowledge/design/errors.md` (Design) — Error taxonomy and result contract. Relevant for Executing Work Step.

## Scope

The two commands against the running opencode service (discovered locally, or explicit remote URL), a single constant internal room, and identities held in memory by the long-running process. No room management (`list rooms`, create/delete), no cross-room sends, no multi-manager adapters, no publish.

## Iterations

| Index | Name                    | Status  |
| ----- | ----------------------- | ------- |
| 1     | client-foundation       | `DONE`  |
| 2     | list-identities         | `DONE`  |
| 3     | send-envelope           | `DONE`  |
| 4     | errors-and-verification | `READY` |

Iteration detail below is planned from the verified wrapper specification; refine each iteration just-in-time before executing it.

### Iteration: 1 — client-foundation

**Id:** `client-foundation`

**Status:** `DONE`

**Purpose:** The CLI skeleton mirrors the workspace CLI and can reach an opencode server, with the prompt transport resolved.

**Description:** Add runtime dependencies, commander index, options, config, command context, and the opencode client wrapper; resolve and verify message delivery against the running server version.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/client-foundation.md`

**Report:** `./instructions/client-foundation__report.md`

**Changes:**

- Add to `package.json` dependencies (mirroring `$ART_WORKSPACE_CLI/package.json`): `commander` `12.0.0`, `@art-lib/config` `0.0.2`, `@art-lib/logger` `0.0.5`, `@art-lib/operations` `0.0.4`, and `@opencode/client` pinned exactly to `2.2.5` (matching the installed server generation — see `$ART_ROOMS_POC/knowledge/design/opencode.md`).
- Create `src/index.ts` as a commander program mirroring the workspace CLI: program name/version (build version), global `--output` option, nested `send envelope` and `list identities` commands delegating to run functions with a per-command context.
- Create `src/options/` with `parseOutputModeOption.ts` (mirrored) plus `parseServerOption.ts` and `parseEndpointOption.ts`.
- Create `src/config/` (`defineConfig`, types, loader): attach configuration — service registration file path override, remote `--server` URL plus credentials from environment, expected version defaulting to the client pin, process loopback endpoint (`--endpoint`), confirmation timeout.
- Create `src/private/context/createCommandContext.ts` mirroring the workspace CLI: logger (`@art-lib/logger`), operations log (`@art-lib/operations`), config, and the opencode client.
- Create `src/private/opencode/` implementing the Client Wrapper Specification in `$ART_ROOMS_POC/knowledge/design/opencode.md`: `Service.discover()` attach with `server.info()` version verification (never spawn/stop the shared service); paginated `session.list` with `session.get` verification; `session.create` with agent/model/metadata/location; `session.prompt` delivery with caller idempotency id, correlation metadata, and steer/`--queue` delivery; processing confirmation via inbox/message/event signals; structured error mapping.
- Implement the long-running process: started explicitly or lazily on first CLI invocation, loopback endpoint for thin CLI clients, in-memory identity registry seeded at attach and extended at creation; the process never launches an opencode server.
- Verify delivery end-to-end against the discovered running service with a probe session in a scratch directory (create with agent/model/metadata, deliver, confirm execution, remove, verify gone); the expected surface is documented in `$ART_ROOMS_POC/knowledge/design/opencode.md`.
- Scaffold `src/commands/send-envelope/runSendEnvelope.ts` and `src/commands/list-identities/runListIdentities.ts` stubs wired through the context.
- Mirror the workspace build surface: `src/globals.d.ts` declaring `__BUILD_VERSION__`; `build.config.mjs` with entry points `src/index.ts` and `src/config/index.ts`, the version define, and the types post-build step; `tsconfig.types.json`; and the `./config` subpath export in `package.json` (`types` + `import` to `dist/config/`). Organise helpers under `src/private/` (`context/`, `opencode/`, `present/`).
- Resolve the esbuild question while wiring the build: the workspace CLI carries a direct `esbuild` dependency; add `esbuild` to devDependencies only if the multi-entry/types build requires it locally, otherwise rely on the root `@noodlestan/esbuild` tooling — record the outcome in the iteration report.

**Dependencies:**

- None.

#### Commits:

| ID                         | Repository / Checkout / Branch        | Policy   | Hash      | Status      |
| -------------------------- | ------------------------------------- | -------- | --------- | ----------- |
| `add-runtime-dependencies` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `2fcfd12` | `COMMITTED` |
| `add-cli-foundation`       | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `eaa48b6` | `COMMITTED` |

##### Commit: `add-runtime-dependencies`

**Repository:** Art Rooms

**Message:**

build(rooms-poc): Add commander, Art Lib, and opencode SDK dependencies.

##### Commit: `add-cli-foundation`

**Repository:** Art Rooms

**Message:**

build(rooms-poc): Add commander index, config, context, and opencode client.

### Iteration: 2 — list-identities

**Id:** `list-identities`

**Status:** `DONE`

**Purpose:** `list identities` returns the process registry: who can I talk to from here.

**Description:** Implement the command over the wrapper's in-memory registry: seeded from matching sessions at attach, extended at creation, mapped to identity objects.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/list-identities.md`

**Report:** `./instructions/list-identities__report.md`

**Changes:**

- Enrich the process `/identities` response with fresh `lastActivity` from current session data (omitted when the session is gone; never fabricated).
- Add an ensure-process helper: health-check the loopback endpoint, lazily spawn the hidden `serve` process when unreachable, bounded wait, `SERVER_ERROR` when it never comes up.
- Rewire `runListIdentities` as a thin client of the process (ensure + `GET /identities` via `requestRoomsProcess`); coded error results on failure.
- Human output as a table (`identity | agent | model | session | last activity`); `--json` prints exactly one `{ok: true, identities: [...]}` object.
- Colocated unit tests: registry enrichment, ensure-process paths, thin-client command, table formatting. Live probe against the running service with full cleanup before committing.

**Dependencies:**

- Iteration: `client-foundation` — provides the context and client wrapper.

#### Commits:

| ID                          | Repository / Checkout / Branch        | Policy   | Hash      | Status      |
| --------------------------- | ------------------------------------- | -------- | --------- | ----------- |
| `implement-list-identities` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `c46a5f1` | `COMMITTED` |

##### Commit: `implement-list-identities`

**Repository:** Art Rooms

**Message:**

build(rooms-poc): Implement `list identities` from the process registry.

### Iteration: 3 — send-envelope

**Id:** `send-envelope`

**Status:** `DONE`

**Purpose:** `send envelope` delivers an envelope to a registered or newly created receiver session through the long-running process and returns its identity object.

**Description:** Implement the process-side send pipeline (verify-on-use lookup, create-and-register, model mapping, delivery, confirmation, rollback), the `POST /envelopes` process endpoint, the thin `runSendEnvelope` client that composes the envelope and logs it to stderr, a registry upsert, the confirmation-window gate fix, and colocated unit tests.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/send-envelope.md`

**Report:** `./instructions/send-envelope__report.md`

**Changes:**

- Fix `confirmDelivery` in `src/private/opencode/private/confirmDelivery.ts`: ignore `idle` messages until the acknowledged user message is observed in `message.list` (anchor the confirmation window at that observation) and expose a per-call `timeoutMs` override on `confirmDelivered`; add the regression test with a pre-existing failed `idle` and delayed user-message visibility.
- Add `register(entry)` (upsert) to the identity registry, plus the `SendEnvelopeRequest`/`SendEnvelopeOptions` types and the `PROCESS_ENVELOPES_PATH` constant.
- Add shared envelope helpers: `<envelope from="…" to="…" report-to="…">` composition around `--content`, `provider/model` parsing, and request validation (`INVALID_PARAMS` for identity names outside `^[A-Za-z0-9][A-Za-z0-9_-]*$`, empty content, malformed model, variant without model, non-positive timeout).
- Implement the process-side `sendEnvelope` pipeline: look up the receiver in the in-memory registry, verify on use with `session.get` (a session that no longer resolves is treated as absent), create-and-register on absence (title `envelope:{room}:{identity}`, model/variant/metadata at creation, location `projectDirectory`, no agent option), deliver with a per-envelope idempotency id, correlation metadata, steer default / `--queue` opt-in, confirm bounded by `--timeout` (default 30s), map timeout/execution failure to `DELIVERY_FAILED` and `provider.no-route` to `INVALID_MODEL`, and roll back a session created in the same invocation on delivery failure (best-effort `session.remove`).
- Expose `POST /envelopes` on the rooms process: read the JSON body, validate, run the send pipeline, and return `{ok: true, identity}` or `{ok: false, error}` with the documented shapes.
- Rewrite `runSendEnvelope` as a thin client: validate CLI parameters, resolve `--content` (value or stdin `-`), default `--report-to` to `--from`, compose the envelope, lazily start the process (`ensureRoomsProcess`), POST to it, present the result, and write exactly one `from → to | intent` envelope log line to stderr on success (`--json` stdout carries exactly one result object).
- Colocated unit tests with mocked clients: confirmation-window regression, registry upsert, envelope helpers, send pipeline (existing receiver, create-on-miss, stale identity, model mapping and model params ignored on existing receivers, queue/steer, rollback, error mapping, idempotency, timeout), process route, and thin-client command (lazy start, JSON/human output, stderr line, invalid params, process errors).
- Live probe against the running service using `envelope:main:probe-send-envelope` (plus a bogus-model probe), verifying create + deliver + confirm, existing-receiver reuse with model ignored, `INVALID_MODEL` + rollback, composed envelope text and correlation metadata, and full cleanup of every probe session and process.

**Dependencies:**

- Iteration: `list-identities` — shares session resolution and identity mapping.

#### Commits:

| ID                        | Repository / Checkout / Branch        | Policy   | Hash      | Status      |
| ------------------------- | ------------------------------------- | -------- | --------- | ----------- |
| `implement-send-envelope` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `6068542` | `COMMITTED` |

##### Commit: `implement-send-envelope`

**Repository:** Art Rooms

**Message:**

build(rooms-poc): Implement `send envelope` with resolve-or-create delivery.

### Iteration: 4 — errors-and-verification

**Id:** `errors-and-verification`

**Status:** `READY`

**Purpose:** Both commands honour the documented result contract and exit codes on every outcome, every failure maps to the settled error taxonomy, and the package verifies the built CLI round-trip end-to-end against the running opencode service.

**Description:** Close the error-mapping gaps found by auditing both thin clients and the rooms process routes, wire exit codes through shared result presentation, add a self-contained integration suite under `test/` (separate from `test:unit`) on a dedicated loopback endpoint, and bring the knowledge documents to their final state.

Error-mapping audit outcome:

- `list identities` never set a non-zero exit code on `{ok:false}` — only `send envelope` did; wire it through the shared `presentResult`.
- Invalid `--timeout` threw a plain `Error` from `parseTimeoutOption` inside `createCommandContextFromCommand`, before the command try/catch, producing a stack trace and no `--json` result object; throw `RoomsError('INVALID_PARAMS', …)` and catch commander/context errors at the CLI entry.
- Commander-level missing/unknown options under `--json` printed no stdout result object; use `exitOverride()` plus `parseAsync().catch(handleCliError)` to emit one `INVALID_PARAMS` object, while keeping `--help`/`--version` exiting `0` with their usual output.
- An invalid `--endpoint` surfaced as `SERVER_ERROR: Invalid URL` instead of `INVALID_PARAMS`; validate with `readListenParameters` in `ensureRoomsProcess` before health/spawn.
- Malformed rooms process responses could emit `{ok:false}` without an `error` object (or accept non-array identities / null identity); validate responses in `requestRoomsProcess` against the taxonomy and reject malformed success shapes in both commands as `SERVER_ERROR`.
- Settled mappings are unchanged: `POST /envelopes` returns `400` for `INVALID_PARAMS`, `500` for other `RoomsError` codes preserving the code, and `500` `SERVER_ERROR` for unknown errors; `GET /identities` failures return `500` `SERVER_ERROR` (`Failed to read identities: …`); unknown routes return `404` `INVALID_PARAMS`. All six documented codes are preserved by both thin clients; no new codes are introduced.

Integration approach: dedicated endpoint `http://127.0.0.1:47875`; start the rooms server once, `send envelope` to a disposable identity in a scratch directory via a built-CLI subprocess, confirm processing through the opencode client, prove a second CLI invocation lists it from the same registry, restart the server on the same endpoint/config and prove re-seeding at attach, then clean up the probe session, stop the server, confirm the port is free, and remove the scratch directory in finally-style cleanup with bounded timeouts; the shared opencode service is never stopped.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/errors-and-verification.md`

**Changes:**

- Wire exit codes in shared result presentation: `presentResult` sets `process.exitCode = 1` on any `{ok:false}` result; remove the per-command assignment so both `send envelope` and `list identities` exit `0` on success and non-zero on failure, keeping the `--json` stdout contract and the success-only stderr envelope log line.
- Close the thin-client and process-route error gaps listed in the audit above: `parseTimeoutOption` throws `RoomsError('INVALID_PARAMS', …)`; `src/index.ts` uses `program.exitOverride()` and `parseAsync().catch(handleCliError)` to render commander and context errors as one result object; `ensureRoomsProcess` validates the endpoint with `readListenParameters`; `requestRoomsProcess` validates the parsed response and both commands validate their success shapes; `ROOMS_ERROR_CODES` exposes the taxonomy at runtime.
- Cover the contract with unit tests: exit codes in `presentResult` and both thin clients (with `process.exitCode` reset in test teardown), all six error codes preserved by both thin clients, malformed response and invalid endpoint paths, `handleCliError` (commander errors, help/version, context errors), and `POST /envelopes` route mappings (400 `INVALID_PARAMS`, 500 preserved code e.g. `INVALID_MODEL`/`DELIVERY_FAILED`, unknown error `SERVER_ERROR`).
- Add `$ART_ROOMS_POC/test/` integration suite (separate from `test:unit`; keep the existing `package.json` `test:integration` script `vitest run --dir test --passWithNoTests`, also chained by `ci`): helpers for spawning the built CLI with bounded timeout, starting/stopping the rooms server, discovering the shared opencode service, and scratch directories; `result-contract.test.ts` for CLI-level `--json`/exit-code errors; `roundtrip.test.ts` for the live send → confirm processing → list → restart/re-seed flow on `http://127.0.0.1:47875` with complete finally-style cleanup.
- Knowledge write-back: bring `knowledge/design/opencode.md`'s resolved-transport record to final state (incl. `msg_` id requirement, confirmation-window gate, and the drift that session creation leaves `agent` unset); align `knowledge/design/cli.md` and `knowledge/design/errors.md` with actual behavior and exit codes, recording the route mappings. Drift corrections land in `add-error-contract` and are flagged in the report.
- Final verification: `npm run lint`, `npm run build`, `npm run test:unit`, and `npm run test:integration` from `$ART_ROOMS_POC`; `npm run lint` from `$ART_ROOMS`; `commons-peer-cli check` on `$ART_ROOMS`; integration run leaves no probe sessions, no listener on port `47875`, and no scratch directory.

**Dependencies:**

- Iterations: `list-identities`, `send-envelope` — the contract wraps both commands.

#### Commits:

| ID                          | Repository / Checkout / Branch        | Policy   | Hash  | Status        |
| --------------------------- | ------------------------------------- | -------- | ----- | ------------- |
| `add-error-contract`        | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | (TBD) | `PLACEHOLDER` |
| `add-integration-roundtrip` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | (TBD) | `PLACEHOLDER` |

##### Commit: `add-error-contract`

**Repository:** Art Rooms

**Message:**

build(rooms-poc): Add the error contract and exit codes to both commands.

##### Commit: `add-integration-roundtrip`

**Repository:** Art Rooms

**Message:**

test(rooms-poc): Add server round-trip integration test for rooms and envelopes.

## Work

### Next

- Iteration 4 `errors-and-verification` READY; delegate it.

### Blockers

- None. The blocking predecessor (Plan: Client Wrapper Research) closed out with a verified transport — see `$ART_ROOMS_POC/knowledge/design/opencode.md`.

---

## Operating Instructions

### Setting Up

**Purpose:** Prepare the repository environment.

**Instructions:** Run from `$ART_ROOMS`:

```bash
npm ci
```

### Writing Commit Message

**Purpose:** Follow workspace commit conventions.

**Instructions:** Read `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and follow `$WORKSPACE/_guide.md`.

### Verifying Completion

**Purpose:** Verify the package and the repository.

**Instructions:** Run from `$ART_ROOMS_POC`:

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

## Coordination

### Not In Scope

- **Room management** — no `list rooms`, create, or delete; rooms are implicit. Cross-room sends are deferred to the product.
- **Native tool exposure** — wrapping the CLI as an opencode custom tool (allow/deny tool ID) is a follow-up decision after the command surface works.
- **Multi-manager adapters** — opencode only (PoC scoping in `knowledge/adr/opencode.md`).
- **npm publish** — the PoC is never published.

### Evidence

- Research (2026-12-30) in Plan: Client Wrapper Research: `Service.discover()` attach to the running 2.2.5 service verified end-to-end with `@opencode/client@2.2.5` (list/create/prompt, idempotent re-send, confirmed processing) — see `$ART_ROOMS_POC/knowledge/design/opencode.md`.
- `client-foundation` — Runtime pins, multi-entry build with the `./config` export, config/options, command context, opencode client wrapper (attach, version check, paginated listing, session operations, delivery and confirmation), and the `serve` process with the in-memory identity registry; both command stubs wired. Local verification passed (package lint/build/unit — 25 files, 94 tests; repository lint; peer check with no findings). Live probe against opencode 2.2.5 confirmed create/deliver/confirm and `bogus/nonexistent-model` → `INVALID_MODEL`, and both probe sessions were removed.
- `list-identities` — Process `/identities` enriched with fresh `lastActivity` from `session.list` (`time.updated`, omitted when the session is gone), `ensureRoomsProcess` lazy start with bounded health polling, `runListIdentities` rewritten as a thin client, aligned identities table (`identity | agent | model | session | last activity`), and `knowledge/design/cli.md` updated for the table output. Local verification passed (package lint/build/unit — 27 files, 112 tests; repository lint; peer check with no findings). Live probe against opencode 2.2.5 confirmed the probe identity listed with `lastActivity` across two runs without starting a second process, and the probe process and session were removed.
- `send-envelope` — Confirmation-window gate fix (`idle` ignored until the acknowledged user message is observed, window anchored at its timestamp, per-call `timeoutMs`), registry `register` upsert, envelope composition/validation/model-parsing helpers, process-side `sendEnvelope` pipeline (verify-on-use lookup, create-and-register on miss, steer default / `--queue`, idempotency id, confirmation timeout, rollback on failure), `POST /envelopes` route, and `runSendEnvelope` rewritten as a thin client with the stderr envelope log line; `knowledge/design/opencode.md` updated for the server-required `msg_` id prefix. Local verification passed (package lint/build/unit — 34 files, 172 tests; repository lint; peer check with no findings). Live probe against opencode 2.2.5 confirmed create/deliver/confirm, existing-receiver reuse with model ignored, `INVALID_MODEL` + rollback, invalid params, and composed envelope text with correlation metadata; the probe process and all probe sessions were removed.

### Findings

- The v2 API is experimental — exact pinning plus a startup version check contain the risk; events are live-only (resync by polling), and standalone sessions are invisible to discovery.
- The confirmation window must never fall back to timestamp `0` before the acknowledged user message is visible in `message.list`; otherwise a pre-existing `idle` message (including a failed `provider.no-route` idle) is attributed to the new delivery. The window is anchored at the observed user message's `time.created`.
- The PoC command surface has no `--agent` option: session creation leaves `agent` unset (server default) and the returned identity reports the session's actual `agent`/`model` from the server.

### Decisions

- **Mirror the workspace CLI closely** — commander index/layout, command context, and the pinned Art Lib dependencies listed in iteration 1; deviations need a recorded reason.
- **Attach via discovery** — the wrapper implements the verified `@opencode/client` specification against the running service; it never spawns, replaces, or stops the shared service.
- **Long-running process, in-memory registry** — CLI commands are thin clients of the process; identities are derived at creation/attach and held in memory only (lost on restart); the room is a constant internal detail, not a CLI parameter; launching an opencode server is out of PoC scope.
- **Process-side send pipeline** — the CLI validates parameters, composes the `<envelope>` element, and posts to the process (`POST /envelopes`); lookup, verify-on-use, create-and-register, delivery, confirmation, and rollback run inside the long-running process so the in-memory registry stays authoritative.
- **Verify-on-use** — a registered identity is confirmed with `session.get` before delivery; a missing session (`UNKNOWN_IDENTITY`) is treated as absent and re-created, while any other error aborts without creating a session.
- **Envelope log line** — `from → to | intent`, where `intent` is the first non-empty line of `--content`, trimmed and truncated to 80 characters with `…`; written to stderr by the CLI on success only, because the lazily started process may have `stdio: 'ignore'`.

### Knowledge to Update

- `$ART_ROOMS_POC/knowledge/design/opencode.md` — update only if implementation reveals drift from the verified surface.

### Follow Ups

- None.

### Feedback

- None.
