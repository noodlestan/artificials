# Sub-Agent REPORT (#producer)

**Plan:** `command-surface`

**Iteration Id:** `client-foundation`

**Outcome:** `COMPLETED`

## Evidence

### Changes

| Goal                                                      | Change                                                                                                                                                                                                                                                                                                                                                   |
| --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The package installs, builds, tests, and lints locally    | Added the exact runtime pins, mirrored the multi-entry build surface and `./config` export, and added colocated unit tests covering config, options, context, presentation, registry, process, wrapper, and command stubs. Verification passes locally.                                                                                                  |
| CLI skeleton mirrors the workspace CLI                    | Added the commander entry point with global `--output`, nested `send envelope` and `list identities` commands, flags from `design/cli.md`, and a hidden `serve` command. Added typed config loading (flag > environment > built-in default) and a per-command context carrying config, logger, and operations log.                                       |
| OpenCode client wrapper attaches and verifies the service | Added `src/private/opencode/` with one `RoomsError` coded error type, `Service.discover()` or remote URL attachment, basic-auth headers, `server.info()` version verification, paginated session listing, session operations, inbox/message/event/wait operations, delivery, and the bounded confirmation helper. Probe against the live service passed. |
| No real `send envelope`/`list identities` behaviour yet   | Wired both commands as stubs through the context and wrapper: `list identities` presents `{ ok: true, identities: [] }`; `send envelope` presents `{ ok: false, error: { code: "INVALID_PARAMS", message: "send envelope is not implemented until iteration 3." } }` and exits non-zero.                                                                 |
| Minimal long-running process exists                       | Added an explicit `serve` process on the configured loopback endpoint with an in-memory identity registry seeded from `envelope:main:{identity}` session titles, ambiguity skipped and reported, a health endpoint, and graceful `SIGINT`/`SIGTERM` shutdown that never stops the shared OpenCode service.                                               |
| Probe and commits are complete                            | Ran the live-service probe (create, deliver, confirm, bogus-model failure, remove, verify gone), removed the temporary probe test, and created both required local commits with policy `NOPUSH`.                                                                                                                                                         |

#### Files changed

- `$ART_ROOMS_POC/package.json` and `$ART_ROOMS/package-lock.json` — Added the exact runtime dependencies (`commander`, `@art-lib/config`, `@art-lib/logger`, `@art-lib/operations`, `@opencode/client`), the `./config` export, and `vitest` `5.0.5` as a dev dependency for test helpers.
- `$ART_ROOMS_POC/build.config.mjs`, `$ART_ROOMS_POC/tsconfig.types.json`, `$ART_ROOMS_POC/src/globals.d.ts` — Mirrored the workspace multi-entry build, `__BUILD_VERSION__` define, and declaration build for the `./config` subpath.
- `$ART_ROOMS_POC/src/index.ts`, `$ART_ROOMS_POC/src/index.test.ts`, `$ART_ROOMS_POC/src/types.ts`, `$ART_ROOMS_POC/src/commands/` — Added the commander program, shared result contract types, command option types, the `send envelope` and `list identities` stubs, and the hidden `serve` command.
- `$ART_ROOMS_POC/src/config/` — Added typed config (`RoomsConfig`, `PartialRoomsConfig`, `RoomsConfigOptions`), constants, `defineConfig`, `loadRoomsConfig`, the optional-value helper, and unit tests for defaults and precedence.
- `$ART_ROOMS_POC/src/options/` — Added `parseOutputModeOption`, `parseServerOption`, `parseEndpointOption`, `parseExpectedVersionOption`, `parseTimeoutOption`, and colocated tests.
- `$ART_ROOMS_POC/src/private/logger/` and `$ART_ROOMS_POC/src/private/context/` — Added stderr logger, operations log formatter, command context construction, command-to-context option extraction, and tests.
- `$ART_ROOMS_POC/src/private/present/` — Added JSON and human-line result presentation helpers and tests.
- `$ART_ROOMS_POC/src/private/opencode/` — Added wrapper types, `RoomsError`, error mapping, endpoint resolution, delivery confirmation, the client factory, a barrel export, and colocated tests with a mocked client.
- `$ART_ROOMS_POC/src/private/process/` — Added identity title parsing, model reference formatting, registry seeding with ambiguity detection, the loopback HTTP process, process request helper, constants/types, and tests.
- `$ART_ROOMS_POC/src/test/helpers/` — Added config, OpenCode API/dependency, and session fixtures for unit tests.

### Commits

Both commits were created locally in `$ART_ROOMS` with policy `NOPUSH`; nothing was pushed.

- `2fcfd12` — `build(rooms-poc): Add commander, Art Lib, and opencode SDK dependencies.`
- `eaa48b6` — `build(rooms-poc): Add commander index, config, context, and opencode client.`

`git log --oneline -3` confirmed:

```text
eaa48b6 build(rooms-poc): Add commander index, config, context, and opencode client.
2fcfd12 build(rooms-poc): Add commander, Art Lib, and opencode SDK dependencies.
4e11ee0 docs(rooms-poc): Settle list result shape and drop config-file precedence.
```

### Verification

All required verification commands passed after the second commit:

- From `$ART_ROOMS_POC`: `npm run lint` — passed (`prettier`, `eslint`, `tsc --noEmit`).
- From `$ART_ROOMS_POC`: `npm run build` — passed; emitted `dist/index.mjs` and `dist/config/index.mjs`; post-build types step succeeded.
- From `$ART_ROOMS_POC`: `npm run test:unit` — 25 test files passed, 94 tests passed; coverage: 96.96% statements, 93.17% branches, 98.75% functions, 96.91% lines.
- From `$ART_ROOMS`: `npm run lint` — passed (`prettier . -c`).
- From `$ART_ROOMS`: `node $WORKSPACE/checkouts/commons/cli/peer/dist/index.mjs check --root $ART_ROOMS` — passed with no findings (`apply-rules | apply rules | passed with no findings`).
- `git diff --name-only 4e11ee0..HEAD | grep -E 'knowledge|\.md$'` — none; no knowledge files changed.

Built-CLI checks against the live service:

- `node $ART_ROOMS_POC/dist/index.mjs --help` — exit `0`; showed the global option and `send`/`list` command surface, with `serve` hidden.
- `node $ART_ROOMS_POC/dist/index.mjs list identities --json` — exit `0`; stdout exactly `{"ok":true,"identities":[]}`; stderr empty.
- `node $ART_ROOMS_POC/dist/index.mjs send envelope --to alpha --from beta --content hello --json` — exit `1`; stdout `{"ok":false,"error":{"code":"INVALID_PARAMS","message":"send envelope is not implemented until iteration 3."}}`.
- Importing `$ART_ROOMS_POC/dist/config/index.mjs` and calling `defineConfig({ expectedVersion: '2.2.5' })` / `loadRoomsConfig({ server: 'http://127.0.0.1:4096' }, {})` returned the expected defaults and server override, confirming the `./config` subpath export.

Long-running process lifecycle check against the live service:

```text
READY=1 PID=64133
HEALTH={"ok":true}
IDENTITIES={"ok":true,"identities":[]}
SERVE_EXIT=0
--- STDOUT
--- STDERR
⏳ | boot |  |
⏳ | serve |  |
Rooms process listening at http://127.0.0.1:48991.
--- SERVICE_PROCESS
 5893 /Users/andretorgal/.opencode/bin/opencode
```

The process started explicitly with `serve`, attached and seeded, served health and identity requests, exited `0` on `SIGTERM`, and left the shared OpenCode process (pid `5893`) running.

### Probe evidence

The temporary probe test was run with the wrapper against the discovered `opencode` service (`2.2.5`, pid `5893`) in a temporary scratch directory. Trimmed output:

```text
PROBE attach: version=2.2.5 pid=5893 urls=http://127.0.0.1:49374
PROBE create main: {"id":"ses_d3450511affe883jUpfWQqHoY0","title":"envelope:main:probe-client-foundation","agent":"build","model":{"id":"subq-savant-1.5","providerID":"opencode-go","variant":"default"},"location":{"directory":"$SCRATCH_DIR"}}
PROBE deliver ack: {"id":"msg_7b2f3093-98c3-41f5-855b-0488e8f0e291","type":"user","sessionID":"ses_d3450511affe883jUpfWQqHoY0","delivery":"steer"}
PROBE messages: [{"id":"msg_7b2f3093-98c3-41f5-855b-0488e8f0e291","type":"user","created":1798713618820,"text":"Reply with the single word: pong."},{"id":"msg_2cbafb188001BJCB9iWXWZWbrV","type":"assistant","created":1798713618827,"contentTypes":["text"]},{"id":"msg_2cbafbc1b001F87jsZtCyXaj1R","type":"idle","created":1798713621531}]
PROBE create bogus: {"id":"ses_d345043d8ffeM28nrtcT3Jn6yq","title":"envelope:main:probe-client-foundation-bogus","model":{"id":"nonexistent-model","providerID":"bogus","variant":"default"}}
PROBE deliver bogus ack: {"id":"msg_84c457d1-20a0-4795-b642-bf38944e362d","type":"user","sessionID":"ses_d345043d8ffeM28nrtcT3Jn6yq"}
PROBE bogus error: {"name":"RoomsError","code":"INVALID_MODEL","message":"Model unavailable: bogus/nonexistent-model"}
PROBE verify removed ses_d3450511affe883jUpfWQqHoY0: {"code":"UNKNOWN_IDENTITY","message":"Session not found: ses_d3450511affe883jUpfWQqHoY0"}
PROBE verify removed ses_d345043d8ffeM28nrtcT3Jn6yq: {"code":"UNKNOWN_IDENTITY","message":"Session not found: ses_d345043d8ffeM28nrtcT3Jn6yq"}
PROBE remaining probe sessions: []
```

Post-probe check against the live service:

```text
SERVICE {"version":"2.2.5","pid":5893,"urls":["http://127.0.0.1:49374"]}
TOTAL_SESSIONS 1289
PROBE_SESSIONS []
 5893 /Users/andretorgal/.opencode/bin/opencode
```

All probe sessions were deleted and none remain; the temporary probe test file was deleted before the commit.

### Deviations and decisions

- **SDK method name:** `design/opencode.md` names `session.wait` (experimental); `@opencode/client@2.2.5` exposes it as `experimental.session.wait`. The wrapper calls `api.experimental.session.wait({ sessionID }, { signal })` and exposes `waitForSession()`.
- **Confirmation mechanism:** `confirmDelivered(sessionID, messageId)` polls `session.inbox.list` and `message.list` until the acknowledged id has transitioned out of the inbox into the user message, plus an assistant reply or a succeeded idle marker, bounded by `confirmationTimeoutSeconds` (default 30). Timeout and failed/interrupted idle map to `DELIVERY_FAILED`; an idle error of type `provider.no-route` maps to `INVALID_MODEL`. It does not rely on the enqueue acknowledgement alone and does not require `experimental.session.wait`.
- **Process start mode:** Implemented the explicit `serve` path (hidden subcommand) rather than lazy spawning. It listens on the configured endpoint (default `http://127.0.0.1:47870`), serves `GET /health` and `GET /identities`, seeds the registry from exact `envelope:main:{identity}` titles (client-side after pagination, ambiguous titles skipped and logged), and shuts down cleanly on signal without calling `Service.stop()`. Lazy startup and command-to-process wiring remain for iterations 2–3.
- **Command wiring in this iteration:** Per the instruction, `runListIdentities` and `runSendEnvelope` create context, log the operation, and attach through the wrapper directly; they are stubs and are not yet thin clients of the `serve` process.
- **Configuration defaults:** Default expected version `2.2.5`, endpoint `http://127.0.0.1:47870`, confirmation timeout `30` seconds, service file `$XDG_STATE_HOME/opencode/service.json` (fallback `~/.local/state/opencode/service.json`), project directory `process.cwd()`. Environment override for remote auth is `OPENCODE_SERVER_PASSWORD` (basic auth username `opencode`).
- **Esbuild:** Root `@noodlestan/esbuild` tooling sufficed for the multi-entry and types build; no direct `esbuild` dev dependency was added.
- **Vitest dev dependency:** Added `vitest` `5.0.5` to `$ART_ROOMS_POC/package.json` devDependencies (mirroring `$ART_WORKSPACE_CLI`) so the test helper modules can import `vitest` without violating `import/no-extraneous-dependencies`; root `package-lock.json` gained the corresponding workspace devDependency entry.
- **TypeScript index-signature access:** Option parsers and config constants destructure `optsWithGlobals()` and `process.env` to satisfy the package tsconfig's `noPropertyAccessFromIndexSignature` while keeping the same runtime behavior as the workspace mirror.
- **Knowledge files:** Not modified; the only surface difference is the SDK namespace noted above, which is reported here per Step 6.

## Blockers (if any)

None.

## Feedback

Not requested.
