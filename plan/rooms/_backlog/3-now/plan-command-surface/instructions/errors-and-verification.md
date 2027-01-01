# Instructions: `errors-and-verification`

**Plan:** `command-surface`

**Iteration Id:** `errors-and-verification`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-command-surface/instructions/errors-and-verification__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `errors-and-verification`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable             | Resolved Path                                  | Purpose                   |
| -------------------- | ---------------------------------------------- | ------------------------- |
| `$WORKSPACE`         | Current working directory                      | Workspace root directory  |
| `$ART_ROOMS`         | `$WORKSPACE/checkouts/art-rooms`               | Implementation repository |
| `$ART_ROOMS_POC`     | `$ART_ROOMS/cli/rooms-poc`                     | Package to modify         |
| `$ART_WORKSPACE_CLI` | `$WORKSPACE/checkouts/art-works/cli/workspace` | Test layout reference     |

## Working Agreements

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `errors-and-verification`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Finish the command surface error contract and prove it end-to-end:

- Under `--json`, both `send envelope` and `list identities` print exactly one JSON object on stdout for every outcome: `{ ok: true, identity }`, `{ ok: true, identities: [...] }`, or `{ ok: false, error: { code, message } }`. Human output formats stay unchanged.
- Both commands exit `0` on any `{ ok: true }` result and non-zero (`1`) on any `{ ok: false }` result. `list identities` currently never sets an exit code; wire it through the shared result presentation.
- Every failure path in both thin clients and the rooms server routes maps onto the taxonomy in `$ART_ROOMS_POC/knowledge/design/errors.md` (`UNKNOWN_IDENTITY`, `INVALID_MODEL`, `INVALID_PARAMS`, `SESSION_START_FAILED`, `DELIVERY_FAILED`, `SERVER_ERROR`). Do not invent new codes and do not remap settled ones. Preserve the code returned by the rooms server.
- Add an integration suite under `$ART_ROOMS_POC/test/`, separate from `test:unit`, that proves the built CLI round-trip against the running shared opencode service on the dedicated loopback endpoint `http://127.0.0.1:47875`, with complete finally-style cleanup.
- Bring the knowledge documents to their final state: `knowledge/design/opencode.md` resolved transport, `knowledge/design/cli.md`, and `knowledge/design/errors.md`.

Keep the two-commit blueprint: `add-error-contract` and `add-integration-roundtrip`, both `NOPUSH`. Do not commit before the relevant live verification passes.

## Mandatory Reading

- `$ART_ROOMS_POC/knowledge/design/errors.md` — source of truth for the result contract and the error taxonomy.
- `$ART_ROOMS_POC/knowledge/design/cli.md` — command surface, output contract, configuration, exit codes.
- `$ART_ROOMS_POC/knowledge/design/opencode.md` — connection, identity mapping, flows, verified surface, client wrapper specification, confirmation timeout, error mapping.
- `$ART_ROOMS_POC/knowledge/overview.md` — PoC purpose and boundaries.
- `$ART_ROOMS_POC/knowledge/adr/opencode.md` — transport decisions (idempotency id, steer default, confirmation not the enqueue ack).
- `$WORKSPACE/.agents/skills/envelopes/SKILL.md` — the envelope contract owned by the workspace.
- `$ART_ROOMS_POC/package.json` and `$ART_ROOMS_POC/vitest.config.ts` — script wiring (`test:unit` uses `--dir src`, `test:integration` uses `--dir test`, `ci` chains lint, build, and both suites) and test include/coverage configuration.
- `$ART_ROOMS_POC/src/index.ts` — commander wiring, current per-command exit-code handling, hidden `serve` subcommand.
- `$ART_ROOMS_POC/src/types.ts` and `$ART_ROOMS_POC/src/commands/types.ts` — shared result, error, and command option types.
- `$ART_ROOMS_POC/src/private/present/presentResult.ts`, `formatHumanLine.ts`, `types.ts`, and `presentResult.test.ts` — shared result presentation.
- `$ART_ROOMS_POC/src/commands/list-identities/runListIdentities.ts`, `private/createErrorResult.ts`, and `runListIdentities.test.ts` — the thin list client.
- `$ART_ROOMS_POC/src/commands/send-envelope/runSendEnvelope.ts`, `private/createErrorResult.ts`, and `runSendEnvelope.test.ts` — the thin send client.
- `$ART_ROOMS_POC/src/private/context/createCommandContextFromCommand.ts`, `createCommandContext.ts`, and `$ART_ROOMS_POC/src/options/parseTimeoutOption.ts` (plus `parseTimeoutOption.test.ts`) — option parsing and context creation before the command try/catch.
- `$ART_ROOMS_POC/src/private/process/createRoomsProcess.ts` and `createRoomsProcess.test.ts` — `readListenParameters`, `GET /health`, `GET /identities`, `POST /envelopes` routes, status and error mapping, outer catch.
- `$ART_ROOMS_POC/src/private/process/ensureRoomsProcess.ts` and `ensureRoomsProcess.test.ts` — lazy start and health polling.
- `$ART_ROOMS_POC/src/private/process/requestRoomsProcess.ts` — thin-client request helper.
- `$ART_ROOMS_POC/src/private/process/constants.ts` — `IDENTITY_NAME_PATTERN`, route paths, HTTP status constants, timing constants.
- `$ART_ROOMS_POC/src/private/envelope/validateEnvelopeRequest.ts` — parameter validation rules and messages.
- `$ART_ROOMS_POC/src/private/opencode/mapOpencodeError.ts`, `RoomsError.ts`, `createOpencodeClient.ts`, and `types.ts` — error mapping from opencode and `RoomsError`.
- `$ART_ROOMS_POC/src/test/helpers/` — existing unit-test helpers (config, session, opencode mocks).
- `$ART_ROOMS/node_modules/@noodlestan/conventions-typescript/art/index.md` — TypeScript conventions.
- `$ART_ROOMS/node_modules/@noodlestan/conventions-unit-tests/art/index.md` — unit test conventions (`WHEN`/`FOR`/`GIVEN` prefixes, fixture/mock naming, helper grouping).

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
npm run test:integration
```

Then run from `$ART_ROOMS`:

```bash
npm run lint
node $WORKSPACE/checkouts/commons/cli/peer/dist/index.mjs check --root $ART_ROOMS
```

All steps MUST pass.

---

## Changes

- Step 1 / 10 — Wire exit codes through shared result presentation
- Step 2 / 10 — Validate the process endpoint and rooms process responses in both thin clients
- Step 3 / 10 — Catch commander and context errors into the result contract
- Step 4 / 10 — Cover the error contract and routes with unit tests
- Step 5 / 10 — Align knowledge documents to actual behaviour
- Step 6 / 10 — Commit `add-error-contract`
- Step 7 / 10 — Add the integration harness and CLI result-contract tests
- Step 8 / 10 — Add the live rooms server round-trip test on port 47875
- Step 9 / 10 — Run the integration suite live and verify cleanup
- Step 10 / 10 — Commit `add-integration-roundtrip`

## Steps

### Step `1 / 10` — Wire exit codes through shared result presentation

Goal: every `{ ok: false }` result presented by either command sets a non-zero exit code; every `{ ok: true }` result leaves the process exit code at its default success value.

In `$ART_ROOMS_POC/src/private/present/presentResult.ts`, after writing the output (keep the output exactly as it is today), add:

```ts
if (!result.ok) {
  process.exitCode = 1;
}
```

Do not reset `process.exitCode` on success (leave it untouched).

In `$ART_ROOMS_POC/src/index.ts`, remove the `if (!result.ok) { process.exitCode = 1; }` block from the `send envelope` action (presentation now owns this); change the action to `await runSendEnvelope(...)` without keeping an unused `result` variable. `list identities` needs no per-command code: calling `runListIdentities` already presents its result, so it now exits non-zero on failure too.

Keep the stdout contract and the success-only stderr envelope log line intact: `presentResult` still writes exactly one line to stdout, and `runSendEnvelope` still writes `from → to | intent` to stderr only on success.

Update tests:

- `$ART_ROOMS_POC/src/private/present/presentResult.test.ts`: reset `process.exitCode = undefined` in `beforeEach` and `afterEach`; assert an error result sets exit code `1` and an identity/identities result leaves it `undefined`. Keep the existing output assertions.
- `$ART_ROOMS_POC/src/commands/list-identities/runListIdentities.test.ts`: reset `process.exitCode = undefined` in `beforeEach` and `afterEach`; add assertions that an error result (e.g. process error or unreachable process) sets exit code `1` and a success result leaves it `undefined`. This is the previously missing `list identities` exit-code wiring.
- `$ART_ROOMS_POC/src/commands/send-envelope/runSendEnvelope.test.ts`: reset `process.exitCode = undefined` in `beforeEach` and `afterEach`; assert error results set exit code `1`, success results leave it `undefined`, and the stderr envelope log line is still written only on success.

IMPORTANT: if a unit test leaves `process.exitCode = 1`, vitest exits non-zero even when every test passes. Always reset it in test teardown.

### Step `2 / 10` — Validate the process endpoint and rooms process responses in both thin clients

Goal: invalid process endpoints fail as `INVALID_PARAMS` before any network call or spawn, and malformed rooms process responses fail as `SERVER_ERROR` instead of leaking a malformed result object.

1. In `$ART_ROOMS_POC/src/types.ts`, expose the taxonomy at runtime so validation cannot drift from the types:

```ts
export const ROOMS_ERROR_CODES = [
  'UNKNOWN_IDENTITY',
  'INVALID_MODEL',
  'INVALID_PARAMS',
  'SESSION_START_FAILED',
  'DELIVERY_FAILED',
  'SERVER_ERROR',
] as const;

export type RoomsErrorCode = (typeof ROOMS_ERROR_CODES)[number];
```

2. In `$ART_ROOMS_POC/src/private/process/ensureRoomsProcess.ts`, validate the endpoint at the very top of `ensureRoomsProcess` by calling `readListenParameters(config.endpoint)` (import it from `./createRoomsProcess.js`; there is no import cycle, and `readListenParameters` stays exported from `createRoomsProcess.ts` so existing tests keep working). This throws `RoomsError('INVALID_PARAMS', …)` with the existing messages (`Invalid process endpoint '…'.`, `…: expected an http URL.`, `…: expected a loopback host.`) before `new URL(PROCESS_HEALTH_PATH, config.endpoint)` is evaluated, so no fetch or spawn happens.

3. In `$ART_ROOMS_POC/src/private/process/requestRoomsProcess.ts`, validate the parsed response after `response.json()`:
   - Keep `fetch` rejection behavior unchanged: a rejected fetch must still bubble as-is, so existing `Failed to list identities: …` / `Failed to send envelope: …` tests keep passing.
   - If `response.json()` rejects, throw a `RoomsError` with code `SERVER_ERROR` and message `Rooms process at ${endpoint} returned a malformed response.`.
   - Reject as malformed (same `SERVER_ERROR` message) unless the body is a non-null, non-array object with a boolean `ok`, and:
     - when `ok === false`, `error` is a non-null, non-array object with `code` one of `ROOMS_ERROR_CODES` and `message` a string;
     - when `ok === true`, pass the object through (each command checks its own success shape).
   - Use a small local type guard (e.g. `isRoomsResult`) instead of casts.

4. Tighten the success-shape checks in both thin clients:
   - `$ART_ROOMS_POC/src/commands/list-identities/runListIdentities.ts`: reject when `!('identities' in response) || !Array.isArray(response.identities)`, throwing the existing `RoomsError` with code `SERVER_ERROR` and message `Rooms process at ${ctx.config.endpoint} returned an unexpected identity result.` (keep the existing message unchanged; existing tests assert it).
   - `$ART_ROOMS_POC/src/commands/send-envelope/runSendEnvelope.ts`: reject when `!('identity' in response) || typeof response.identity !== 'object' || response.identity === null`, throwing the existing `RoomsError` with code `SERVER_ERROR` and message `Rooms process at ${ctx.config.endpoint} returned an unexpected identity result.`.

5. Add `$ART_ROOMS_POC/src/private/process/requestRoomsProcess.test.ts` (stub the global `fetch` with `vi.stubGlobal`, restore it after each test) covering: valid identity result, valid identities result, valid error result, non-JSON body, `null`/array/string body, missing/non-boolean `ok`, `ok: false` missing `error`, unknown error code, non-string error message, and that the endpoint + pathname + init are passed to `fetch`.

6. Extend the unit tests:
   - `ensureRoomsProcess.test.ts`: invalid endpoint (`not-a-url`), non-http endpoint, and non-loopback endpoint reject with `RoomsError` code `INVALID_PARAMS` and the existing messages; `checkHealth` and `spawnProcess` are never called. Valid endpoints keep existing behavior.
   - `runListIdentities.test.ts` and `runSendEnvelope.test.ts`: invalid `--endpoint` via `createCommandContext({ endpoint: 'not-a-url' }, 'quiet')` returns `INVALID_PARAMS` with `fetch` never called and stderr empty; malformed process payloads (`{ ok: false }`, `[]`, `{ ok: true, identities: 'nope' }` for list, `{ ok: true, identity: null }` for send) return `SERVER_ERROR` and stdout still carries exactly one JSON object.

### Step `3 / 10` — Catch commander and context errors into the result contract

Goal: under `--json`, missing/unknown commander options, an invalid `--timeout`, and any other error escaping a command action still print exactly one `{ ok: false, error: { code, message } }` object on stdout and exit non-zero; `--help` and `--version` still exit `0` with their usual output.

1. In `$ART_ROOMS_POC/src/options/parseTimeoutOption.ts`, throw a `RoomsError` with code `INVALID_PARAMS` and message `Invalid --timeout value '${timeout}': expected a positive number of seconds.` instead of a plain `Error` (import `RoomsError` from `../private/opencode/RoomsError.js`). Keep the exact message. Update `parseTimeoutOption.test.ts` to assert `RoomsError` with code `INVALID_PARAMS` for the invalid cases; keep the valid/absent cases.

2. Create `$ART_ROOMS_POC/src/private/present/handleCliError.ts` (plus `handleCliError.test.ts`) exporting:

```ts
export function handleCliError(error: unknown, argv: readonly string[] = process.argv): void;
```

Behavior:

- If `error` is a `CommanderError` (imported from `commander`):
  - If `error.code` is `'commander.helpDisplayed'`, `'commander.help'`, or `'commander.version'`: set `process.exitCode = error.exitCode` and return without writing anything (commander already wrote help/version).
  - Otherwise (missing required option, unknown option, unknown command, missing argument, etc.): if `argv.includes('--json')`, call `presentResult({ ok: false, error: { code: 'INVALID_PARAMS', message: error.message } }, { json: true })`; if not `--json`, write nothing extra (commander already wrote the diagnostic to stderr, preserving the human output). Always leave a non-zero exit code (`process.exitCode = error.exitCode || 1`; under `--json` `presentResult` also sets it to `1`).
- Otherwise (errors escaping actions, e.g. context creation): build an `ErrorResult`: `RoomsError` preserves `code`/`message`; any other error becomes `SERVER_ERROR` with message `Failed to run command: ${detail}` (`detail` from `Error.message` or `String(error)`). Call `presentResult(result, { json: argv.includes('--json') })`.

3. In `$ART_ROOMS_POC/src/index.ts`:
   - Immediately after `const program = new Command();`, call `program.exitOverride();`. It MUST be called before the `.command()` definitions so subcommands inherit the override.
   - Replace `program.parse();` with `program.parseAsync().catch(handleCliError);` (or `void program.parseAsync().catch(handleCliError);` if lint requires it). `parseAsync` awaits async actions and surfaces their rejections; do not keep `program.parse()`.
   - Import `handleCliError` from `./private/present/handleCliError.js`.

4. Unit tests in `handleCliError.test.ts` (spy on `process.stdout.write`, reset `process.exitCode = undefined` in `beforeEach`/`afterEach`):
   - `CommanderError` for a missing required option with `argv` containing `--json` → stdout is one JSON object `{ok:false,error:{code:'INVALID_PARAMS',message:…}}`, `process.exitCode === 1`.
   - Same commander error without `--json` → no stdout, `process.exitCode === 1`.
   - `CommanderError` with code `'commander.helpDisplayed'` and exit code `0` → no stdout, `process.exitCode === 0`.
   - `CommanderError` with code `'commander.version'` and exit code `0` → no stdout, `process.exitCode === 0`.
   - `RoomsError('INVALID_PARAMS', 'Invalid --timeout …')` with `--json` → same code/message printed as one JSON object, exit `1`.
   - Plain `Error('boom')` with `--json` → `SERVER_ERROR` with message `Failed to run command: boom`, exit `1`.

5. Verify by running the built CLI in `$ART_ROOMS_POC` (after `npm run build`):
   - `node dist/index.mjs send envelope --from b --content x --json` → exit `1`, stdout exactly one JSON object with `INVALID_PARAMS`.
   - `node dist/index.mjs list identities --bogus --json` → exit `1`, stdout exactly one JSON object with `INVALID_PARAMS`.
   - `node dist/index.mjs send envelope --to a --from b --content x --timeout 0 --json` → exit `1`, stdout exactly one JSON object with `INVALID_PARAMS` and the `Invalid --timeout value '0'` message.
   - `node dist/index.mjs --help` and `node dist/index.mjs --version` → exit `0`, usual output.

### Step `4 / 10` — Cover the error contract and routes with unit tests

Goal: every documented error code and every existing route mapping is proven by automated tests, with no unverified error path left.

- In both `runListIdentities.test.ts` and `runSendEnvelope.test.ts`, add a table-driven test over all six codes:

```ts
const codes = [
  'UNKNOWN_IDENTITY',
  'INVALID_MODEL',
  'INVALID_PARAMS',
  'SESSION_START_FAILED',
  'DELIVERY_FAILED',
  'SERVER_ERROR',
] as const;
```

For each code, stub the process to return an error result with `{ ok: false, error: { code, message } }` where `message` is `boom ${code}`, and assert: the returned result equals that payload, stdout contains exactly that JSON object on one line, exit code is `1`, and stderr is empty (no envelope log line for `send envelope`).

- In `$ART_ROOMS_POC/src/private/process/createRoomsProcess.test.ts`, keep every existing test passing and add a `POST /envelopes` route case proving a non-`INVALID_PARAMS` code is preserved with status `500`: make `mocks.sessionCreate.mockRejectedValueOnce(makeDeclaredError('ModelNotFoundError', 'missing model'))` (the same `_tag` shape used by `mapOpencodeError.test.ts`) and assert `500` with `{ ok: false, error: { code: 'INVALID_MODEL', message: 'missing model' } }`, no identity registered. Also assert the existing settled mappings remain: malformed JSON and invalid identity → `400` `INVALID_PARAMS`; delivery/confirmation failure → `500` preserving code with rollback; `GET /identities` failure → `500` `SERVER_ERROR` `Failed to read identities: …`.

Do not change the settled server route behavior beyond what is already specified: `POST /envelopes` returns `400` only for `INVALID_PARAMS`, `500` for other `RoomsError` codes preserving the code, and `500` `SERVER_ERROR` with `Failed to send envelope: …` for unknown errors; unknown routes stay `404` `INVALID_PARAMS`; `GET /health` stays `200 {ok:true}`.

### Step `5 / 10` — Align knowledge documents to actual behaviour

Goal: the three design documents match what the code actually does after iterations 1–4, removing research-time wording and correcting drift from iterations 2–3. Drift corrections belong in this commit (`add-error-contract`) and MUST be listed prominently in the report under a "Knowledge drift corrected" heading (file, before, after, why).

1. `$ART_ROOMS_POC/knowledge/design/opencode.md`:
   - Bring the resolved-transport record to its final state: rename/replace the research-time `## Verification (2026-12-30)` section with a final `## Resolved Transport` section recording the settled transport: attach via `Service.discover()` reading the registration file (`$XDG_STATE_HOME/opencode/service.json`, default `~/.local/state/opencode/service.json`), `server.info().version` checked against the exact `@opencode/client@2.2.5` pin, auth via `Service.headers(endpoint)`, remote mode `--server` + `OPENCODE_SERVER_PASSWORD` (basic auth `opencode:<password>`), never launch or stop the shared service; operations used (`session.list` paginated via `cursor.next` with client-side exact title match, `session.get`, `session.create` with title/metadata/location and create-time model, `session.remove`, `session.prompt` with id `msg_<uuid>` because the server requires the `msg_` prefix, `delivery: steer` default / `queue` opt-in, correlation metadata, `resume` unset); processing confirmation (inbox→message transition, assistant reply, succeeded idle anchored at the observed user message timestamp; pre-existing idle ignored; `provider.no-route` idle → `INVALID_MODEL`; other failure/timeout → `DELIVERY_FAILED`; `experimental.session.wait` alone never confirms delivery); probed error shapes (`SessionNotFoundError` → `UNKNOWN_IDENTITY`; unknown model creation succeeds then execution fails idle with `provider.no-route`; rollback removes the created session).
   - Fix the drift about agent mode: session creation MUST be documented as leaving `agent` unset because the PoC has no `--agent` option (server default agent applies). Remove the stale claims that "agent mode" is part of create and that "the addressed identity's agent mode maps to create-time `agent`". The returned identity reports the session's actual `agent`/`model` when the server returns them and omits them (never fabricates) when absent; note that the live `session.get` response for a created session may return `model` without `agent`.
   - Keep the error mapping table consistent with `design/errors.md`; note `SERVER_ERROR` also covers malformed rooms process responses and `INVALID_PARAMS` covers invalid process endpoints/CLI parameters.

2. `$ART_ROOMS_POC/knowledge/design/cli.md`:
   - In the Output Contract, state explicitly: under `--json` every outcome — including invalid or missing CLI parameters, invalid `--endpoint`, invalid `--timeout`, and malformed rooms process responses — prints exactly one result object on stdout; both commands exit `0` on any `{ ok: true }` result and non-zero (`1`) on any `{ ok: false }` result; without `--json`, commander-level option errors stay on stderr and the human output formats are unchanged.
   - In Foundations, keep `Integration tests — vitest under test/, against the built bundle` and note they run via `npm run test:integration` (`vitest run --dir test --passWithNoTests`, already wired in `package.json`, separate from `test:unit`) and use the dedicated loopback endpoint `http://127.0.0.1:47875`.
   - Correct any other statement that disagrees with the implemented behavior.

3. `$ART_ROOMS_POC/knowledge/design/errors.md`:
   - Result Contract: state that `--json` guarantees exactly one object on stdout for every failure, including commander-level missing/unknown options (`INVALID_PARAMS`).
   - Error Codes table: align each row with actual behavior:
     - `UNKNOWN_IDENTITY`: ambiguous identities at attach are skipped with a warning and not registered (not an error result); `SessionNotFoundError` maps to this code; on `send envelope` a stale registry entry is treated as absent and recreated (create-on-miss); codes returned by the rooms process are preserved.
     - `INVALID_MODEL`: model syntax errors are rejected before any request (`INVALID_PARAMS`-style parameter validation in the envelope helper); create-time model errors and `provider.no-route` execution failures map to `INVALID_MODEL`; a session created in the same invocation is rolled back.
     - `INVALID_PARAMS`: missing/invalid CLI parameters, commander missing/unknown options, invalid `--endpoint` (non-URL, non-http, non-loopback), malformed request bodies; messages state the expected value.
     - `SESSION_START_FAILED`: session creation rejected/failed.
     - `DELIVERY_FAILED`: prompt rejected, execution failed, or confirmation timed out; includes the session id where applicable.
     - `SERVER_ERROR`: no service discovered, version mismatch, unreachable server, malformed rooms process response, unexpected failure; includes expected/observed versions when relevant.
   - Rules: exit code `0` on success and `1` on any `{ ok: false }` result in both commands; no retries; best-effort rollback.
   - Record the rooms server route mapping in the doc: `POST /envelopes` returns `400` for `INVALID_PARAMS`, `500` for other `RoomsError` codes preserving the code, and `500` `SERVER_ERROR` for unknown errors; `GET /identities` failures return `500` `SERVER_ERROR` (`Failed to read identities: …`); unknown routes return `404` `INVALID_PARAMS`.

Do not make unrelated knowledge edits; if anything else is discovered during the integration work, fix it in the owning commit and flag it in the report.

### Step `6 / 10` — Commit `add-error-contract`

Stage only the files you changed (do not stage unrelated workspace changes). Run `npm run lint`, `npm run build`, and `npm run test:unit` from `$ART_ROOMS_POC` before committing; all must pass.

#### Commit: `add-error-contract`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```
build(rooms-poc): Add the error contract and exit codes to both commands.
```

### Step `7 / 10` — Add the integration harness and CLI result-contract tests

Goal: the package has a real integration suite under `$ART_ROOMS_POC/test/`, separate from `test:unit`, that spawns the built CLI bundle and checks the result contract and exit codes without depending on a live rooms server.

Check `$ART_ROOMS_POC/package.json`: `test:integration` is already wired as `vitest run --dir test --passWithNoTests`, and `ci` already runs `lint`, `build`, `test:unit`, `test:integration`. Keep this convention (do not merge integration into `test:unit`; if the entry is somehow missing, add it consistently). The worker runs it from `$ART_ROOMS_POC` with `npm run test:integration` after `npm run build`.

Follow the `test/` layout conventions from `$ART_WORKSPACE_CLI` (`test/helpers/constants.ts`, `test/helpers/types.ts`, `test/helpers/spawnCli.ts`) and the unit test conventions (fixture factories `make…Fixture`, mock factories `create…Mock`; `WHEN`/`FOR`/`GIVEN` test prefixes).

Create under `$ART_ROOMS_POC/test/`:

- `helpers/constants.ts`: `PACKAGE_ROOT` (resolved from `import.meta.url`), `BUNDLE = join(PACKAGE_ROOT, 'dist', 'index.mjs')`, `BUILD_HINT` (the message `run 'npm run build' in the @art-rooms/poc package first`), `ENCODING = 'utf8'`, and `INTEGRATION_ENDPOINT = 'http://127.0.0.1:47875'` (dedicated; never the default `47870` and never the probe ports `47871`/`47872`). Add bounded timeout constants, e.g. `HEALTH_TIMEOUT_MS = 15_000`, `HEALTH_POLL_MS = 100`, `CLI_TIMEOUT_MS = 90_000`, `SERVER_STOP_TIMEOUT_MS = 10_000`, `PROCESSING_TIMEOUT_MS = 30_000`, and a probe title/identity prefix `envelope:main:probe-integration`.
- `helpers/types.ts`: `TestCliOptions` (`args`, optional `cwd`, `stdin`, `env`, `timeoutMs`), `TestCliResult` (`code`, `stdout`, `stderr`), and a `RoomsServer` handle type.
- `helpers/spawnCli.ts`: verify `BUNDLE` exists (throw with `BUILD_HINT` otherwise); spawn `process.execPath` with `[BUNDLE, ...args]`; stdin ends with `options.stdin ?? ''`; collect stdout/stderr as UTF-8; enforce a bounded timeout that kills the child and rejects with a clear timeout error.
- `test/result-contract.test.ts`:
  - `send envelope` with an invalid identity (`--to 'bad name' --from beta --content x --json`) → exit `1`, stdout is exactly one JSON object `{ ok: false, error: { code: 'INVALID_PARAMS', message: expect.stringContaining("Invalid identity 'bad name'") } }`, stderr contains no envelope log line.
  - `list identities --endpoint not-a-url --json` → exit `1`, stdout exactly one JSON object with `INVALID_PARAMS` (this proves the list command's exit code and endpoint validation).
  - `send envelope --to a --from b --content x --timeout 0 --json` → exit `1`, stdout exactly one JSON object with `INVALID_PARAMS` and the `Invalid --timeout value '0'` message.
  - `send envelope --from b --content x --json` (missing required `--to`) → exit `1`, stdout exactly one JSON object with `INVALID_PARAMS`.
  - `--help` → exit `0` and the usual help output on stdout.
  - None of these invocations may require or start a rooms server or contact opencode; use `timeoutMs` well below the default lazy-start wait so a regression fails fast.

### Step `8 / 10` — Add the live rooms server round-trip test on port 47875

Goal: one integration test proves the built CLI round-trip against the shared running opencode service with a dedicated rooms server, a disposable identity in a scratch directory, restart re-seeding, and complete finally-style cleanup.

Create `$ART_ROOMS_POC/test/helpers/` helpers:

- `helpers/startRoomsServer.ts`: spawn `process.execPath [BUNDLE, 'serve', '--endpoint', endpoint]` with `cwd: scratchDir` and piped stdout/stderr (capture diagnostics). Poll `GET ${endpoint}/health` until HTTP 200 and JSON `{"ok":true}` within `HEALTH_TIMEOUT_MS`; if the child exits early, reject with its exit code plus captured stdout/stderr. Return a handle whose `stop()` sends `SIGTERM`, waits for child exit within `SERVER_STOP_TIMEOUT_MS` (force kill on timeout), then confirms the port is no longer accepting connections (e.g. `fetch(`${endpoint}/health`)` rejects, or a `net` connect/listen check fails) within a bounded deadline. `stop()` must be idempotent.
- `helpers/opencode.ts`: discover the shared opencode service with `Service.discover()` from `@opencode/client/service` and build the client with `Service.headers(endpoint)` + `OpenCode.make({ baseUrl: endpoint.url, headers })` (mirroring `createOpencodeClient`). Export helpers to:
  - paginate `session.list` fully and find sessions by exact title (no wildcard trust),
  - remove sessions by title prefix (bounded with a timeout helper),
  - `waitForProcessedMessage(api, sessionId, expectedText, timeoutMs)`: poll `message.list({ sessionID })` until a user message with the composed envelope text exists and either an assistant message or an `idle` message with `outcome === 'succeeded'` exists at or after that user message timestamp; throw on timeout or on a failed `idle` (`provider.no-route` or other failure).
  - Never import or call `Service.stop()`, and never stop/restart the shared opencode service.
- `helpers/tempDir.ts`: create a scratch directory with `mkdtemp(join(tmpdir(), 'art-rooms-poc-integration-'))` (outside the repository) and remove it recursively in cleanup.

Create `$ART_ROOMS_POC/test/roundtrip.test.ts` with a test named with a `WHEN` prefix, executing this flow:

1. Pick a disposable identity, e.g. `probe-integration-${process.pid}`, sender `probe-integration-sender`, title `envelope:main:${identity}` (matching `^[A-Za-z0-9][A-Za-z0-9_-]*$`). Create the scratch directory.
2. Discover opencode and remove any stale probe session whose title starts with `envelope:main:probe-integration-` before starting (safe cleanup of a previous failed run; never touch non-probe sessions).
3. Start rooms server #1 on `INTEGRATION_ENDPOINT = 'http://127.0.0.1:47875'` with `cwd: scratchDir`; wait for health.
4. Run the built CLI via subprocess from `scratchDir`:

   ```bash
   node $ART_ROOMS_POC/dist/index.mjs send envelope \
     --to <identity> --from probe-integration-sender \
     --content "Reply with the single word: pong." \
     --endpoint http://127.0.0.1:47875 --timeout 30 --json
   ```

   Do not pass `--model`/`--variant` (the server default model applies at creation). Assert: exit `0`; stdout is exactly one JSON line; parsed object has `ok: true`, `identity.identity === identity`, `identity.room === 'main'`, `identity.created === true`, `identity.sessionId` matching `^ses_`; stderr is exactly `probe-integration-sender → <identity> | Reply with the single word: pong.\n`. Capture `sessionId`.

5. Confirm processing through the opencode client: `session.get({ sessionID: sessionId })` has title `envelope:main:${identity}` and `location.directory` equal to the scratch directory (compare with `realpathSync` for macOS `/var` vs `/private/var`); use `waitForProcessedMessage` to confirm the delivered user message text is `<envelope from="probe-integration-sender" to="<identity>" report-to="probe-integration-sender">\n\nReply with the single word: pong.\n\n</envelope>` (metadata carries `from`, `to`, `reportTo`, `envelopeId`, `room`, `source`) and the session completed successfully (assistant reply or succeeded idle), bounded by `PROCESSING_TIMEOUT_MS`.

6. Run a second CLI invocation from `scratchDir`:

   ```bash
   node $ART_ROOMS_POC/dist/index.mjs list identities --endpoint http://127.0.0.1:47875 --json
   ```

   Assert exit `0`, stdout exactly one JSON object with `ok: true`, and the `identities` array contains `{ identity, room: 'main', sessionId, lastActivity }` where `sessionId` matches the one from step 4 and `typeof lastActivity === 'number'`.

7. Restart the rooms server on the SAME endpoint and config: `await server.stop()` (verify exit and port free), then start server #2 with the same endpoint and `cwd: scratchDir`, wait for health, and run the same `list identities --json` command again. Assert exit `0` and the disposable identity is present again with the same `sessionId` and `room: 'main'` — proving the identity was re-seeded at attach from the persisted `envelope:main:{identity}` session title.

8. Wrap the whole flow in `try { … } finally { … }` with complete cleanup that must run even on failure:
   - Remove the probe session (`session.remove({ sessionID: sessionId })` and any leftovers whose title starts with `envelope:main:probe-integration-`), bounded by a timeout; verify removal by a fresh full `session.list` scan finding no matching titles and `session.get` rejecting with `SessionNotFoundError` for removed ids.
   - Stop the rooms server (SIGTERM, wait for exit, verify port `47875` free, bounded timeout).
   - Remove the scratch directory.
   - Structure nested `try`/`finally` blocks so a failure in one cleanup action still runs the remaining cleanup.
   - Never stop or restart the shared opencode service; only remove the probe sessions.

### Step `9 / 10` — Run the integration suite live and verify cleanup

Run from `$ART_ROOMS_POC`:

```bash
npm run build
npm run test:integration
```

All tests must pass. Then verify no leftovers:

- `lsof -nP -iTCP:47875 -sTCP:LISTEN` is empty (port free).
- A fresh full `session.list` scan finds no session titled with prefix `envelope:main:probe-integration-`.
- No `art-rooms-poc-integration-*` scratch directory remains under the OS temp directory.
- The shared opencode service is still running (it was never stopped or restarted).

Capture trimmed outputs (no passwords or secrets) in your report, including the round-trip assertions and cleanup evidence.

### Step `10 / 10` — Commit `add-integration-roundtrip`

Stage only the files you changed. Run `npm run lint`, `npm run build`, `npm run test:unit`, and `npm run test:integration` from `$ART_ROOMS_POC` before committing; all must pass.

#### Commit: `add-integration-roundtrip`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```
test(rooms-poc): Add server round-trip integration test for rooms and envelopes.
```

---

## Final Verification

- Verify both commits exist locally in `$ART_ROOMS` with policy `NOPUSH` (nothing pushed by you); `git log --oneline -3` shows `add-error-contract` and `add-integration-roundtrip` on top of the previous iteration commits.
- Verify `npm run lint`, `npm run build`, `npm run test:unit`, and `npm run test:integration` pass from `$ART_ROOMS_POC`; `npm run lint` passes from `$ART_ROOMS`; `node $WORKSPACE/checkouts/commons/cli/peer/dist/index.mjs check --root $ART_ROOMS` passes with no findings.
- Verify the unit tests cover: `presentResult` sets exit code `1` on error and leaves it unset on success; both thin clients preserve all six error codes, set exit codes on error (including `list identities`), keep exactly one stdout JSON object, and keep the stderr envelope log line success-only; `requestRoomsProcess` rejects malformed responses as `SERVER_ERROR`; invalid endpoints reject as `INVALID_PARAMS` before fetch/spawn; `handleCliError` maps commander/context errors to the contract (with help/version preserved); route mappings (`POST /envelopes` 400 `INVALID_PARAMS` / 500 preserved code / 500 unknown error `SERVER_ERROR`; `GET /identities` 500 `SERVER_ERROR`; unknown route 404).
- Verify the integration suite under `test/` is separate from `test:unit` and covers: CLI result-contract errors (invalid identity, invalid endpoint, invalid timeout, missing required option, help) and the live round-trip on `http://127.0.0.1:47875` (send to new identity in scratch dir, confirm processing, second invocation lists from same registry, restart re-seeds at attach), with finally-style cleanup leaving no probe session, no listener on 47875, and no scratch directory, while the shared opencode service stayed running.
- Verify the knowledge write-back: `knowledge/design/opencode.md` resolved transport is final and the agent-unset drift is corrected; `knowledge/design/cli.md` and `knowledge/design/errors.md` match actual behavior and exit codes; any drift corrections are in `add-error-contract` and listed in the report under "Knowledge drift corrected".
- Verify `package.json` keeps `test:unit` scoped to `--dir src` and `test:integration` scoped to `--dir test`; `ci` chains lint, build, both suites.
- Execute the **Verifying Completion** step as defined in the Operating Instructions.
- Report according to the "How to Report Back to the Delegator" instructions.
