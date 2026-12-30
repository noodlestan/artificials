# Plan: Command Surface

**ID:** `command-surface`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Implement `send envelope` and `list identities` in `@art-rooms/poc` over the opencode server API.

**Description:** Plan record with 4 iterations, executed within `$ART_ROOMS_POC`. Iterations are an outline until Plan: Client Wrapper Research closes out.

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

Add the two entry points to `@art-rooms/poc`, mirroring `$ART_WORKSPACE_CLI` closely: commander index with nested commands, command context carrying config/logger/operations, and colocated unit tests. `send envelope` resolves or creates the receiver session in the addressed room (default `main`), delivers the envelope, and returns an identity object; `list identities` lists identities known in a room.

## Context

### Upstream Work

| Kind      | Path                                                                       | Role                                                       |
| --------- | -------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Milestone | `$ART_ROOMS_PLANNING/_roadmap/3-now/milestone-rooms-poc/milestone.md`      | Parent milestone; source of the plan outline.              |
| Plan      | `$ART_ROOMS_PLANNING/_backlog/4-next/plan-client-wrapper-research/plan.md` | Blocking predecessor: verified transport + wrapper design. |
| Spike     | `$ART_ROOMS_POC/knowledge/design/opencode.md` (Spike Findings, 2026-12-30) | Verified API surface and prompt-transport gap.             |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions.

### Knowledge

::READ `$ART_WORKSPACE_CLI/src/index.ts` (Source) — Commander program layout, command registration, context creation. Relevant for Executing Work Step.

::READ `$ART_WORKSPACE_CLI/package.json` (Manifest) — dependency pins to mirror. Relevant for Executing Work Step.

::READ `$ART_ROOMS_POC/knowledge/design/cli.md` (Design) — Command surface, parameters, output contract, foundations. Relevant for Executing Work Step.

::READ `$ART_ROOMS_POC/knowledge/design/opencode.md` (Design) — Client connection, operations, identity mapping, spike findings. Relevant for Executing Work Step.

::READ `$ART_ROOMS_POC/knowledge/design/errors.md` (Design) — Error taxonomy and result contract. Relevant for Executing Work Step.

## Scope

The two commands over one opencode server (spawned or external), room-scoped addressing with implicit rooms. No room management (`list rooms`, create/delete), no cross-room sends, no multi-manager adapters, no publish.

## Iterations

| Index | Name                    | Status  |
| ----- | ----------------------- | ------- |
| 1     | client-foundation       | `DRAFT` |
| 2     | list-identities         | `DRAFT` |
| 3     | send-envelope           | `DRAFT` |
| 4     | errors-and-verification | `DRAFT` |

Iteration detail below is provisional. This plan is fully planned only after Plan: Client Wrapper Research closes out; refine each iteration just-in-time from its verified knowledge.

### Iteration: 1 — client-foundation

**Id:** `client-foundation`

**Status:** `DRAFT`

**Purpose:** The CLI skeleton mirrors the workspace CLI and can reach an opencode server, with the prompt transport resolved.

**Description:** Add runtime dependencies, commander index, options, config, command context, and the opencode client wrapper; resolve and verify message delivery against the running server version.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add to `package.json` dependencies (mirroring `$ART_WORKSPACE_CLI/package.json`): `commander` `12.0.0`, `@art-lib/config` `0.0.2`, `@art-lib/logger` `0.0.5`, `@art-lib/operations` `0.0.4`, and `@opencode-ai/sdk` pinned to `1.19.6` (the verified matched pair with the `opencode-ai@1.19.6` server — see `$ART_ROOMS_POC/knowledge/design/opencode.md`).
- Create `src/index.ts` as a commander program mirroring the workspace CLI: program name/version (build version), global `--output` option, nested `send envelope` and `list identities` commands delegating to run functions with a per-command context.
- Create `src/options/` with `parseOutputModeOption.ts` (mirrored) plus `parseServerOption.ts` and `parseRoomOption.ts`.
- Create `src/config/` (`defineConfig`, types, loader): server URL resolution (`--server` > `OPENCODE_SERVER_URL` > spawned server), credentials (`OPENCODE_SERVER_PASSWORD` or captured spawn password), default room `main`.
- Create `src/private/context/createCommandContext.ts` mirroring the workspace CLI: logger (`@art-lib/logger`), operations log (`@art-lib/operations`), config, and the opencode client.
- Create `src/private/opencode/` implementing the Client Wrapper Specification in `$ART_ROOMS_POC/knowledge/design/opencode.md`: external connection with basic auth, or spawn `opencode-ai@1.19.6` (binary from `OPENCODE_BIN`/`PATH`) capturing the listening line and generated password; `probe()` via `session.list({limit: 1})`; list/create/get/delete; `config.providers()` model validation; `deliver` via sync `session.prompt` with explicit `model`/`agent`/`variant` (v1 parameters are per-prompt; create accepts only `title`).
- Verify delivery end-to-end with a probe prompt against a spawned 1.19.6 server (create probe session, deliver with explicit model, observe recorded messages, delete); the expected surface is documented in `$ART_ROOMS_POC/knowledge/design/opencode.md`.
- Scaffold `src/commands/send-envelope/runSendEnvelope.ts` and `src/commands/list-identities/runListIdentities.ts` stubs wired through the context.
- Mirror the workspace build surface: `src/globals.d.ts` declaring `__BUILD_VERSION__`; `build.config.mjs` with entry points `src/index.ts` and `src/config/index.ts`, the version define, and the types post-build step; `tsconfig.types.json`; and the `./config` subpath export in `package.json` (`types` + `import` to `dist/config/`). Organise helpers under `src/private/` (`context/`, `opencode/`, `present/`).
- Resolve the esbuild question while wiring the build: the workspace CLI carries a direct `esbuild` dependency; add `esbuild` to devDependencies only if the multi-entry/types build requires it locally, otherwise rely on the root `@noodlestan/esbuild` tooling — record the outcome in the iteration report.

**Dependencies:**

- None.

#### Commits:

| ID                         | Repository / Checkout / Branch        | Policy   | Hash  | Status        |
| -------------------------- | ------------------------------------- | -------- | ----- | ------------- |
| `add-runtime-dependencies` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | (TBD) | `PLACEHOLDER` |
| `add-cli-foundation`       | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | (TBD) | `PLACEHOLDER` |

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

**Status:** `DRAFT`

**Purpose:** `list identities` returns the identities known in the addressed room.

**Description:** Implement the command over the client wrapper: list sessions, keep the addressed room's `envelope:{room}:{identity}` titles, map to identity objects.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Implement `runListIdentities`: resolve room (default `main`), list sessions via the wrapper, filter by the room-qualified title convention, map to `{identity, room, agent, model, sessionId, lastActivity}` (agent/model from session fields when present; never fabricate).
- Output: `--json` prints one JSON array; otherwise a human-readable table.
- Colocated unit tests with a mocked client wrapper: title parsing, room filtering, activity mapping, empty room.

**Dependencies:**

- Iteration: `client-foundation` — provides the context and client wrapper.

#### Commits:

| ID                          | Repository / Checkout / Branch        | Policy   | Hash  | Status        |
| --------------------------- | ------------------------------------- | -------- | ----- | ------------- |
| `implement-list-identities` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | (TBD) | `PLACEHOLDER` |

##### Commit: `implement-list-identities`

**Repository:** Art Rooms

**Message:**

build(rooms-poc): Implement `list identities` scoped to a room.

### Iteration: 3 — send-envelope

**Id:** `send-envelope`

**Status:** `DRAFT`

**Purpose:** `send envelope` delivers to an existing or newly created receiver session in the addressed room and returns its identity object.

**Description:** Implement resolve-or-create, model-parameter mapping, delivery, rollback on failure, and the stdout envelope log line.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Implement `runSendEnvelope`: validate `--to`/`--from`/`--content` (content from value or stdin `-`), resolve `--room` (default `main`), `--report-to` defaults to `--from` (carried in content; the tool does not inject envelope XML).
- Resolve the receiver in the room via the title convention; if absent, create the session with title `envelope:{room}:{identity}`, mapping `--model <provider/model>` to `{providerID, id}` and `--variant` to `variant` on create.
- Deliver the content as a text-part message via the resolved transport; on delivery failure after creation, best-effort delete the created session.
- Return the identity object (`created` true only when this invocation created the session); print the one-line envelope log to stdout.
- Colocated unit tests with a mocked client: existing receiver, create-on-miss, model mapping, rollback on delivery failure.

**Dependencies:**

- Iteration: `list-identities` — shares session resolution and identity mapping.

#### Commits:

| ID                        | Repository / Checkout / Branch        | Policy   | Hash  | Status        |
| ------------------------- | ------------------------------------- | -------- | ----- | ------------- |
| `implement-send-envelope` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | (TBD) | `PLACEHOLDER` |

##### Commit: `implement-send-envelope`

**Repository:** Art Rooms

**Message:**

build(rooms-poc): Implement `send envelope` with resolve-or-create delivery.

### Iteration: 4 — errors-and-verification

**Id:** `errors-and-verification`

**Status:** `DRAFT`

**Purpose:** Failures return the documented error contract, and the package verifies end-to-end.

**Description:** Map client/server failures to the error taxonomy, wire exit codes, and add the integration round-trip.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Implement the result contract in both commands: `--json` prints exactly one `{ok, identity}` or `{ok, error: {code, message}}` object; map failures to `UNKNOWN_IDENTITY`, `INVALID_MODEL`, `INVALID_PARAMS`, `SESSION_START_FAILED`, `DELIVERY_FAILED`, `SERVER_ERROR`; non-zero exit on error.
- Add `test/` integration: spawn a local server, `send envelope` to a new identity, `list identities` shows it in the room (not in another room), delete the probe session.
- Update `knowledge/design/opencode.md` with the resolved transport; run package `npm run ci`, root lint, and `commons-peer-cli check` on `$ART_ROOMS`.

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

- Blocked on Plan: Client Wrapper Research close-out; then refine the iterations and write implementation instructions.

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

- Research (2026-12-30) in Plan: Client Wrapper Research: matched `opencode-ai@1.19.6` + `@opencode-ai/sdk@1.19.6` verified end-to-end; opencode v2.2.5 prompt routes 404 against SDK 1.19.6 — see `$ART_ROOMS_POC/knowledge/design/opencode.md`.
- V2 follow-up evaluation (2026-12-30): `@opencode/sdk@2.7.0` embedded store is per-host ephemeral and bare hosts load no agents; `@opencode/client@2.7.0` vs 2.2.5 enqueues prompts without observed execution. The 1.19.6 pin stands for the PoC (ADR: V2 Embedded SDK Deferred To The Product Service).

### Findings

- The installed server (v2.2.5) prints `server listening` (SDK spawn parser expects `opencode server listening`) and auto-generates a password printed at startup; there is no fixed default port.

### Decisions

- **Mirror the workspace CLI closely** — commander index/layout, command context, and the pinned Art Lib dependencies listed in iteration 1; deviations need a recorded reason.
- **Transport decided by research** — the wrapper implements the verified 1.19.6 specification; no transport discovery remains in this plan.

### Knowledge to Update

- `$ART_ROOMS_POC/knowledge/design/opencode.md` — update only if implementation reveals drift from the verified surface.

### Follow Ups

- None.

### Feedback

- None.
