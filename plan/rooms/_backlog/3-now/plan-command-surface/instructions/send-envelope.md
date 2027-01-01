# Instructions: `send-envelope`

**Plan:** `command-surface`

**Iteration Id:** `send-envelope`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-command-surface/instructions/send-envelope__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `send-envelope`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable         | Resolved Path                    | Purpose                   |
| ---------------- | -------------------------------- | ------------------------- |
| `$WORKSPACE`     | Current working directory        | Workspace root directory  |
| `$ART_ROOMS`     | `$WORKSPACE/checkouts/art-rooms` | Implementation repository |
| `$ART_ROOMS_POC` | `$ART_ROOMS/cli/rooms-poc`       | Package to modify         |

## Working Agreements

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `send-envelope`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

`send envelope` works end-to-end. The CLI is a thin client of the long-running rooms process: it validates its parameters, resolves `--content` (value or stdin `-`), defaults `--report-to` to `--from`, composes the outer `<envelope from="…" to="…" report-to="…">` element around the content, lazily ensures the process is running, and posts the request to it. The process owns the send pipeline: it looks up the receiver in the in-memory registry, verifies it on use with `session.get` (falling back to create-and-register when the session no longer resolves), creates and registers a session on absence, delivers the message with a per-envelope idempotency id and correlation metadata (steer by default, `--queue` opt-in), confirms processing bounded by `--timeout` (default 30s), rolls back a session created for a failed delivery in the same invocation, and returns `{ ok: true, identity }`.

This iteration also fixes the confirmation window gate (`SHOULD-2`): confirmation must never attribute a pre-existing `idle` message to a delivery whose acknowledged user message has not been observed in `message.list` yet.

Success output is exactly one `{ ok: true, identity }` JSON object on stdout under `--json`, with the envelope log line `from → to | intent` on stderr. Full error-contract/exit-code integration across both commands remains iteration 4.

## Mandatory Reading

- `$ART_ROOMS_POC/knowledge/overview.md` — the tool transports envelopes and composes only the outer `<envelope>` element around `--content`.
- `$ART_ROOMS_POC/knowledge/design/cli.md` — command surface, parameters, output contract, `Identity` shape, configuration, envelope log line.
- `$ART_ROOMS_POC/knowledge/design/opencode.md` — server operations, identity mapping, flows, client wrapper specification, model handling, confirmation timeout, error mapping.
- `$ART_ROOMS_POC/knowledge/design/errors.md` — result contract and error taxonomy.
- `$ART_ROOMS_POC/knowledge/adr/opencode.md` — transport decisions (idempotency id, steer default, confirmation not the enqueue ack).
- `$WORKSPACE/.agents/skills/envelopes/SKILL.md` — the envelope contract owned by the workspace; the tool transports envelopes and never re-implements their semantics or parses their content.
- `$ART_ROOMS_POC/src/index.ts` — commander wiring for `send envelope` and the hidden `serve` subcommand.
- `$ART_ROOMS_POC/src/types.ts` and `$ART_ROOMS_POC/src/commands/types.ts` — result and command option types.
- `$ART_ROOMS_POC/src/commands/send-envelope/runSendEnvelope.ts` and `runSendEnvelope.test.ts` — current stub to replace.
- `$ART_ROOMS_POC/src/commands/list-identities/runListIdentities.ts`, `private/createErrorResult.ts`, and `runListIdentities.test.ts` — the thin-client pattern to mirror.
- `$ART_ROOMS_POC/src/private/process/createRoomsProcess.ts`, `createIdentityRegistry.ts`, `types.ts`, `constants.ts`, `requestRoomsProcess.ts`, `ensureRoomsProcess.ts`, `private/parseIdentityTitle.ts`, `private/mapRegistryEntryToIdentity.ts`, `private/formatModelRef.ts` — the process, registry, and helpers to extend.
- `$ART_ROOMS_POC/src/private/opencode/createOpencodeClient.ts`, `types.ts`, `constants.ts`, `index.ts`, `private/confirmDelivery.ts` and `confirmDelivery.test.ts` — the wrapper and confirmation logic to fix and call.
- `$ART_ROOMS_POC/src/config/constants.ts` and `src/config/types.ts` — `ROOM_NAME`, `SESSION_TITLE_PREFIX`, defaults, and process configuration.
- `$ART_ROOMS_POC/src/private/present/presentResult.ts` and `formatHumanLine.ts` — output rendering.
- `$ART_ROOMS_POC/src/test/helpers/` — config, session, and opencode mock helpers to reuse.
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

- Step 1 / 8 — Fix the confirmation window gate (`confirmDelivery`) and add a per-call `timeoutMs` option
- Step 2 / 8 — Add registry upsert and process send types/constants
- Step 3 / 8 — Add envelope composition, validation, and model parsing helpers
- Step 4 / 8 — Implement the process-side send pipeline
- Step 5 / 8 — Expose `POST /envelopes` on the process
- Step 6 / 8 — Rewrite `runSendEnvelope` as a thin client
- Step 7 / 8 — Live probe verification (before the commit)
- Step 8 / 8 — Commit `implement-send-envelope`

## Steps

### Step `1 / 8` — Fix the confirmation window gate

Goal: a pre-existing `idle` message can never be attributed to a delivery whose acknowledged user message has not been observed in `message.list` yet, and the confirmation timeout can be applied per invocation.

In `$ART_ROOMS_POC/src/private/opencode/private/confirmDelivery.ts`, change `inspectDelivery` so that:

1. Find the acknowledged user message in `message.list` (`message.id === messageId && message.type === 'user'`).
2. If it is not present, return `{ status: 'waiting' }` immediately. Do not inspect `idle` or assistant messages, and NEVER fall back to a window starting at timestamp `0`. This is the `SHOULD-2` gate: ignore `idle` messages until the acknowledged user message has been observed.
3. Compute whether the item left the inbox (`!inboxMessageIds.includes(messageId)`). If it is still in the inbox, keep waiting.
4. Once the user message is observed, anchor the confirmation window at that observation: `since = userMessage.time.created`. Only `idle` and assistant messages with `time.time.created >= since` count; older messages (including pre-existing failed `idle` messages) are ignored.
5. Keep the existing outcome mapping: the latest qualifying `idle` message with `outcome !== 'succeeded'` fails the delivery; `error.type === 'provider.no-route'` maps to `INVALID_MODEL`, any other outcome maps to `DELIVERY_FAILED` naming the session. Confirm when the message left the inbox and either an assistant reply or a succeeded `idle` message exists at or after the window start. Otherwise keep waiting.

In `$ART_ROOMS_POC/src/private/opencode/types.ts`, add and export:

```ts
export type ConfirmDeliveryOptions = {
  timeoutMs?: number;
};
```

Change `OpencodeClient.confirmDelivered` to `(sessionID: string, messageId: string, options?: ConfirmDeliveryOptions) => Promise<void>`, and export the type from `src/private/opencode/index.ts`.

In `$ART_ROOMS_POC/src/private/opencode/createOpencodeClient.ts`, make `confirmDelivered` accept the optional third argument and compute:

```ts
const timeoutMs = options?.timeoutMs ?? config.confirmationTimeoutSeconds * 1000;
```

Existing callers that pass no options keep using the configured default. The send path (Step 4) MUST call `client.confirmDelivered(sessionId, ack.id, { timeoutMs: timeoutSeconds * 1000 })` so `--timeout` applies per invocation even when the process was lazily started with default configuration.

Add these regression tests to `src/private/opencode/private/confirmDelivery.test.ts` (keep every existing test passing):

- `WHEN a pre-existing failed idle exists and the user message is not visible yet it keeps waiting and confirms once observed` — `session.inbox.list` resolves `[]`; `message.list` resolves `[idle @50 failed provider.no-route]` on the first poll and `[user msg_1 @100, assistant msg_2 @200]` on the second poll. `confirmDelivery(api, 'ses_1', 'msg_1', 1000)` resolves and `message.list` was called twice.
- `WHEN a pre-existing failed idle is older than the observed user message it is ignored` — a single response with `[idle @50 failed provider.no-route, user msg_1 @100, assistant msg_2 @200]` resolves (does not reject with `INVALID_MODEL`).
- `WHEN the user message never becomes visible and a pre-existing failed idle exists it times out with DELIVERY_FAILED` — inbox `[]`, `message.list` always returns `[idle @50 failed provider.no-route]`, timeout `20` → rejects with `RoomsError` code `DELIVERY_FAILED` and message `Timed out after 20ms...` (never `INVALID_MODEL`).

Add a test to `src/private/opencode/createOpencodeClient.test.ts`: with config `confirmationTimeoutSeconds: 30`, `client.confirmDelivered('ses_1', 'msg_1', { timeoutMs: 10 })` while the item remains in the inbox rejects with `DELIVERY_FAILED` and a message containing `Timed out after 10ms`.

### Step `2 / 8` — Add registry upsert and process send types/constants

Goal: the process can register newly created identities and refresh existing entries, and the send request contract is typed.

In `$ART_ROOMS_POC/src/private/process/types.ts`:

- Add `register(entry: IdentityRegistryEntry): void;` to `IdentityRegistry`, with upsert semantics by `entry.identity`.
- Add:

```ts
export type SendEnvelopeRequest = {
  from: string;
  to: string;
  reportTo: string;
  text: string;
  model?: string;
  variant?: string;
  queue?: boolean;
  timeoutSeconds?: number;
};
```

`text` is the already composed `<envelope …>` element; `model` is the raw `<provider/model>` value; `queue` defaults to `false` (steer); `timeoutSeconds` defaults to the process's configured confirmation timeout.

- Add:

```ts
export type SendEnvelopeOptions = {
  projectDirectory: string;
  timeoutSeconds: number;
  logger?: LoggerAPI;
  generateId?: () => string;
};
```

In `$ART_ROOMS_POC/src/private/process/createIdentityRegistry.ts`, implement `register(entry)` with `entries.set(entry.identity, entry)` so a new identity is added and an existing one is replaced with the fresh session data.

In `$ART_ROOMS_POC/src/private/process/constants.ts`, add:

```ts
export const PROCESS_ENVELOPES_PATH = '/envelopes';
export const HTTP_STATUS_BAD_REQUEST = 400;
```

Export `PROCESS_ENVELOPES_PATH`, `HTTP_STATUS_BAD_REQUEST`, `SendEnvelopeRequest`, and `SendEnvelopeOptions` from `src/private/process/index.ts`.

Extend `src/private/process/createIdentityRegistry.test.ts`: registering a new entry makes it listed and gettable; registering the same identity again replaces `sessionId`/`agent`/`model` without duplicating the entry; a seeded entry can be refreshed by `register`.

### Step `3 / 8` — Add envelope composition, validation, and model parsing helpers

Goal: envelope composition, parameter validation, and model parsing live in shared helpers used by both the thin CLI and the process.

Create `$ART_ROOMS_POC/src/private/envelope/` with:

- `composeEnvelopeText.ts` (plus colocated `.test.ts`):

```ts
export type ComposeEnvelopeTextInput = {
  from: string;
  to: string;
  reportTo: string;
  content: string;
};

export function composeEnvelopeText(input: ComposeEnvelopeTextInput): string;
```

It returns exactly:

```text
<envelope from="${from}" to="${to}" report-to="${reportTo}">

${content}

</envelope>
```

The blank line before and after `${content}` is required; attribute order is `from`, `to`, `report-to`; the content is inserted verbatim with no XML escaping or trimming (identity values are validated elsewhere). Test the exact string for single-line and multi-line content.

- `parseModelRef.ts` (plus colocated `.test.ts`):

```ts
export type ParsedModelRef = {
  providerID: string;
  id: string;
};

export function parseModelRef(value: string): ParsedModelRef;
```

Split at the FIRST `/`; both parts must be non-empty and contain no whitespace; otherwise throw a `RoomsError` with code `INVALID_PARAMS` and message `Invalid --model value '<value>': expected <provider/model>.`. Parsing `provider/model/sub` yields `{ providerID: 'provider', id: 'model/sub' }`. Test valid, nested-slash, and invalid (`''`, `'model'`, `'/model'`, `'provider/'`, `'provider /model'`, `'provider/model '`).

- `validateEnvelopeRequest.ts` (plus colocated `.test.ts`):

```ts
export function validateEnvelopeRequest(request: SendEnvelopeRequest): void;
```

Throws `RoomsError('INVALID_PARAMS', …)` when:

- `from`, `to`, or `reportTo` does not match `IDENTITY_NAME_PATTERN` (`/^[A-Za-z0-9][A-Za-z0-9_-]*$/`, exported from `src/private/process/constants.ts`); e.g. `Invalid identity 'bad name' for --to: expected to match ^[A-Za-z0-9][A-Za-z0-9_-]*$.`.
- `text.trim().length === 0`; message `Envelope content must not be empty.`.
- `model` is present but `parseModelRef` rejects it.
- `variant` is present while `model` is absent; message `--variant requires --model.`; or `variant` is whitespace-only.
- `timeoutSeconds` is present and not a finite number greater than `0`; message `Invalid --timeout value '${value}': expected a positive number of seconds.`.

Add tests for a valid request and for every rejection rule.

- Optionally add `src/private/envelope/index.ts` exporting the helpers and types.

### Step `4 / 8` — Implement the process-side send pipeline

Goal: one process-side function resolves the receiver, delivers the envelope, confirms processing, and rolls back a session it created when delivery fails.

Create `$ART_ROOMS_POC/src/private/process/sendEnvelope.ts` (plus `sendEnvelope.test.ts`):

```ts
export async function sendEnvelope(
  client: OpencodeClient,
  registry: IdentityRegistry,
  request: SendEnvelopeRequest,
  options: SendEnvelopeOptions,
): Promise<Identity>;
```

It throws `RoomsError` on failure and returns the `Identity` on success. Required behaviour, in order:

1. Call `validateEnvelopeRequest(request)`.
2. `const timeoutSeconds = request.timeoutSeconds ?? options.timeoutSeconds;` (must be finite and `> 0`).
3. Generate the per-envelope idempotency id once per invocation: `const envelopeId = (options.generateId ?? randomUUID)();` (`randomUUID` from `node:crypto`).
4. `const delivery = request.queue === true ? 'queue' : 'steer';`.
5. `const modelRef = request.model === undefined ? undefined : parseModelRef(request.model);`. Do not pass an `agent` field: the PoC command surface has no agent option, so the server default agent applies.
6. Receiver lookup and verify-on-use:
   - `let entry = registry.get(request.to);`
   - If `entry` exists, call `client.getSession(entry.sessionId)`.
     - If it resolves: build a fresh entry with `{ identity: request.to, room: ROOM_NAME, sessionId: session.id, agent: session.agent, model: formatModelRef(session.model) }`, call `registry.register(entry)`, and keep `created = false`. Any `--model`/`--variant` from the request are ignored for an existing receiver; the returned identity MUST report the session's actual `agent`/`model` from this fresh session.
     - If it rejects with a `RoomsError` whose code is `UNKNOWN_IDENTITY`: the session no longer resolves. Call `registry.remove(request.to)`, treat the receiver as absent, and continue to creation. Never deliver to the dead entry.
     - If it rejects with any other error: rethrow it and abort without creating anything.
7. Create-and-register when absent:
   - Call `client.createSession({ title, model, metadata, directory })` with:
     - `title`: `${SESSION_TITLE_PREFIX}:${ROOM_NAME}:${request.to}` — i.e. `envelope:main:{identity}` using `SESSION_TITLE_PREFIX` and `ROOM_NAME` from `src/config/constants.ts`;
     - `model`: `undefined` when `modelRef` is undefined, otherwise `{ providerID: modelRef.providerID, id: modelRef.id, variant: request.variant }`;
     - `metadata`: `{ source: CLI_NAME, room: ROOM_NAME, identity: request.to }` (`CLI_NAME` from `src/constants.ts`);
     - `directory`: `options.projectDirectory`.
   - Build the registry entry from the returned `SessionInfo` using the actual `session.agent` and `formatModelRef(session.model)` (never fabricate values), call `registry.register(entry)`, and set `created = true`.
8. Deliver and confirm inside one `try`/`catch`:
   - `const ack = await client.deliver(entry.sessionId, { id: envelopeId, text: request.text, metadata, delivery });` where `metadata` is `{ source: CLI_NAME, room: ROOM_NAME, envelopeId, from: request.from, to: request.to, reportTo: request.reportTo }`.
   - `await client.confirmDelivered(entry.sessionId, ack.id, { timeoutMs: timeoutSeconds * 1000 });` — this is the send path that must exercise the fixed `confirmDelivery` from Step 1. Confirm using the acknowledged id (`ack.id`).
   - In the `catch`, if `created` is true, roll back best-effort: try `await client.removeSession(entry.sessionId)`.
     - If removal resolves, or rejects with `RoomsError` code `UNKNOWN_IDENTITY` (already gone), call `registry.remove(request.to)`.
     - If removal fails for any other reason, log a warning through `options.logger` (`{ level: 'warning', text: …, ts: Date.now() }`) and leave the registry entry in place.
     - Always rethrow the original delivery/confirmation error; a rollback failure must never mask it.
     - If `created` is false, do not remove the pre-existing session; just rethrow the error.
9. Return `{ ...mapRegistryEntryToIdentity(entry), created }` so the identity shape is `identity`, `room`, `agent?`, `model?`, `sessionId`, `created` (with `created` true only when this invocation created the session).

Add a unit-test helper `$ART_ROOMS_POC/src/test/helpers/opencode/createOpencodeClientMock.ts` with `vi.fn()` mocks for every `OpencodeClient` method, returning `{ client, mocks }` (mirror the shape of `createOpencodeApiMock.ts`).

Add `sendEnvelope.test.ts` covering at least:

- existing receiver: no `createSession`; `getSession` called with the registered session id; `--model`/`--variant` ignored; result `created: false` and `agent`/`model` from the fresh session; `deliver` with steer by default; `confirmDelivered` called with the acknowledged id and `{ timeoutMs: timeoutSeconds * 1000 }`;
- `queue: true` → `delivery: 'queue'`;
- create-on-miss: exact title `envelope:main:{identity}`, parsed model plus `variant`, metadata, `directory: projectDirectory`, no `agent`; registry updated; `created: true`;
- stale registry entry: `getSession` rejects `RoomsError('UNKNOWN_IDENTITY', …)` → old entry removed, new session created, `created: true`, old session not delivered to;
- `getSession` rejects with another code (e.g. `SERVER_ERROR`) → rejects, no create/deliver, registry unchanged;
- `createSession` rejects (e.g. `SESSION_START_FAILED`) → rejects, nothing registered, no deliver/remove;
- delivery rejects after creation → `removeSession` called, registry entry removed, original error rethrown;
- confirmation rejects after creation (e.g. `INVALID_MODEL`) → rollback called, original `INVALID_MODEL` rethrown;
- delivery rejects for an existing receiver → no `removeSession`, registry entry kept;
- rollback `removeSession` rejects with a non-`UNKNOWN_IDENTITY` error → warning logged, original delivery error rethrown, registry entry kept;
- idempotency: injected `generateId` is used as the `session.prompt` id and as `metadata.envelopeId`; regeneration does not happen during confirmation;
- timeout: `request.timeoutSeconds` overrides `options.timeoutSeconds` for the confirmation call; absent request value uses `options.timeoutSeconds`;
- invalid request → `INVALID_PARAMS` before any client call.

### Step `5 / 8` — Expose `POST /envelopes` on the process

Goal: the thin CLI reaches the send pipeline through the process loopback endpoint.

Add `$ART_ROOMS_POC/src/private/process/private/readJsonBody.ts` (plus colocated `.test.ts`) that reads an `IncomingMessage` body into a parsed JSON value: an empty body throws `RoomsError('INVALID_PARAMS', 'Request body must be a JSON object.')`; invalid JSON throws `RoomsError('INVALID_PARAMS', 'Request body must be valid JSON.')`.

Extend `$ART_ROOMS_POC/src/private/process/createRoomsProcess.ts`:

- Give `handleRequest` access to the process `config` and the process `log` function (pass them as arguments or use a closure inside `createRoomsProcess`).
- Add a `POST /envelopes` (`PROCESS_ENVELOPES_PATH`) route, checked together with the existing `GET /health` and `GET /identities` routes:
  - Parse the body with `readJsonBody`; require a non-null, non-array object (otherwise throw `RoomsError('INVALID_PARAMS', 'Request body must be a JSON object.')`).
  - Call `sendEnvelope(client, registry, body as SendEnvelopeRequest, { projectDirectory: config.projectDirectory, timeoutSeconds: config.confirmationTimeoutSeconds, logger })`.
  - On success respond `200` with `{ ok: true, identity }`.
  - On failure respond with `{ ok: false, error: { code, message } }`: use status `400` when the `RoomsError` code is `INVALID_PARAMS`, status `500` otherwise. Convert unknown errors to `SERVER_ERROR` with message `Failed to send envelope: ${detail}`. The route must always write a response and never leave it hanging.
- Do not change the behaviour or messages of `GET /health`, `GET /identities`, or the existing outer catch (`Failed to read identities: …`), which existing tests assert.

Extend `createRoomsProcess.test.ts` (keep every existing test passing):

- `POST /envelopes` to an identity seeded at start → `200`, `{ ok: true, identity: { …, created: false } }`; `sessionGet`, `sessionPrompt` (steer), `sessionInboxList`, and `messageList` were used; `sessionCreate` was not.
- `POST /envelopes` to an unknown identity → `200`, `created: true`, and `process.registry.get('alpha')` holds the created session.
- `POST /envelopes` with malformed JSON → `400`, `INVALID_PARAMS`.
- `POST /envelopes` with an invalid identity name → `400`, `INVALID_PARAMS`, no session created.
- `POST /envelopes` when delivery/confirmation fails after creation → `500`, the error code is preserved (e.g. `DELIVERY_FAILED`), `sessionRemove` was called with the created session, and the registry no longer holds the identity.

### Step `6 / 8` — Rewrite `runSendEnvelope` as a thin client

Goal: the command validates its own inputs, composes the envelope, posts to the process, renders the result, and writes the envelope log line to stderr; it never attaches to opencode or touches the registry directly.

Create:

- `$ART_ROOMS_POC/src/commands/send-envelope/private/resolveEnvelopeContent.ts` (plus test):
  - `resolveEnvelopeContent(content: string, readStdin: () => Promise<string> = defaultReadStdin): Promise<string>`.
  - If `content !== '-'` return `content` verbatim.
  - If `content === '-'` read all of `process.stdin` as UTF-8 and return it.
  - Tests: a plain value is returned unchanged without calling the reader; `'-'` returns the reader's value.

- `$ART_ROOMS_POC/src/commands/send-envelope/private/formatEnvelopeLogLine.ts` (plus test):
  - `formatEnvelopeLogLine(input: { from: string; to: string; content: string }): string`.
  - `intent` is the first non-empty line of `content` (split on `/\r?\n/`, first line with `line.trim().length > 0`), trimmed, truncated to 80 characters (`MAX_INTENT_LENGTH = 80`) with a trailing `…` when longer.
  - Returns `${from} → ${to} | ${intent}` (U+2192 arrow, one space on each side of `→`, one space on each side of `|`, then the intent).
  - Tests: single line, leading blank lines/multi-line content (first non-empty line wins), truncation at 80 characters including the ellipsis.

- `$ART_ROOMS_POC/src/commands/send-envelope/private/createErrorResult.ts` mirroring `src/commands/list-identities/private/createErrorResult.ts`: `RoomsError` preserves `code`/`message`; any other error becomes an error payload with code `SERVER_ERROR` and message `Failed to send envelope: <detail>`.

Rewrite `$ART_ROOMS_POC/src/commands/send-envelope/runSendEnvelope.ts` to return `Promise<IdentityResult | ErrorResult>` and:

1. Log the `send-envelope` operation with `{ from: options.from, to: options.to }` (same as the current stub).
2. Inside `try`:
   - Default `const reportTo = options.reportTo ?? options.from;`.
   - Validate identity names (`from`, `to`, `reportTo`) against `IDENTITY_NAME_PATTERN` and validate `model`/`variant`/`timeout` rules (reuse the envelope helpers from Step 3; reject with `INVALID_PARAMS`).
   - Resolve content with `resolveEnvelopeContent(options.content)`; reject whitespace-only content with `RoomsError('INVALID_PARAMS', 'Envelope content must not be empty.')`.
   - Compose the envelope text with `composeEnvelopeText({ from: options.from, to: options.to, reportTo, content })`.
   - Build the `SendEnvelopeRequest` `{ from: options.from, to: options.to, reportTo, text, model: options.model, variant: options.variant, queue: options.queue, timeoutSeconds: options.timeout }` and validate it with `validateEnvelopeRequest`.
   - Call `await ensureRoomsProcess(ctx.config)` (reuse the iteration-2 lazy start).
   - Call `requestRoomsProcess(ctx.config.endpoint, PROCESS_ENVELOPES_PATH, { method: 'POST', headers: { 'content-type': 'application/json' }, body: JSON.stringify(request) })`.
   - If `!response.ok`, present and return `{ ok: false, error: response.error }`.
   - If `!('identity' in response)`, throw a `RoomsError` with code `SERVER_ERROR` and message `Rooms process at <endpoint> returned an unexpected identity result.`.
   - Present `{ ok: true, identity: response.identity }` with `presentResult` (exactly one JSON object on stdout under `--json`; human line otherwise), then write exactly one envelope log line to stderr: `formatEnvelopeLogLine({ from: options.from, to: options.to, content })` followed by a newline via `process.stderr.write`. Write the stderr line only on success.
   - Return the result.
3. In `catch`, map the error with `createErrorResult`, present it, and return it. Do not write an envelope log line on failure.

`src/index.ts` needs no new flags: it already passes `reportTo`, `model`, `variant`, `queue`, `timeout` (from `ctx.config.confirmationTimeoutSeconds`) and `json`, and already sets a non-zero exit code when the run result is not ok. Verify that wiring and leave it intact.

Rewrite `src/commands/send-envelope/runSendEnvelope.test.ts` to mirror `runListIdentities.test.ts` (mock `node:child_process` spawn, stub global `fetch`, spy on `process.stdout.write` and `process.stderr.write`; remove the `createOpencodeClient` mock):

- healthy process + success response for an existing receiver: returns `{ ok: true, identity }`; stdout exactly one JSON line; stderr exactly `beta → alpha | hello\n`; POST body carries `from`, `to`, `reportTo` (default `from`), composed `<envelope from="beta" to="alpha" report-to="beta">\n\nhello\n\n</envelope>`, `queue`, `timeoutSeconds`; no spawn.
- explicit `--report-to` is used in the request body and the envelope text.
- `--model`, `--variant`, `queue: true`, `--timeout` values are forwarded to the process request.
- `--content -` resolves from stdin and is wrapped in the envelope (stub `resolveEnvelopeContent` with `vi.mock` to supply the stdin text).
- lazy start: `/health` returns 503 once then 200 → spawn called with the same `serve` arguments as the list-identities tests, then the POST succeeds.
- process returns `{ ok: false, error: { code, message } }` → same error result presented; stderr empty.
- unexpected success shape (e.g. `{ ok: true, identities: [] }`) → `SERVER_ERROR` with `returned an unexpected identity result`.
- `fetch` rejects → `SERVER_ERROR` with `Failed to send envelope: …`.
- invalid params (bad identity name, empty content, malformed `--model`, `--variant` without `--model`) → `INVALID_PARAMS`; `fetch` is never called.
- `--json` false → stdout is the human line (`identity: alpha (ses_1)`); the stderr envelope log line is still written on success.

### Step `7 / 8` — Live probe verification (before the commit)

Goal: prove the built CLI against the real running opencode service (`2.2.5`, discovered at its registered URL), then clean up every probe artifact.

- Run `npm run build` in `$ART_ROOMS_POC`.
- Create a scratch directory outside the repository (`SCRATCH=$(mktemp -d)`) and start the process explicitly from it on a scratch endpoint so you control the lifecycle and the session location:
  - `cd "$SCRATCH" && node "$ART_ROOMS_POC/dist/index.mjs" serve --endpoint http://127.0.0.1:47872 &`
  - Wait until `GET http://127.0.0.1:47872/health` returns `{"ok":true}`.
- Probe A — create + deliver + confirm: run the built CLI with `--to probe-send-envelope --from probe-sender --content "Reply with the single word: pong." --model opencode-go/subq-savant-1.5 --endpoint http://127.0.0.1:47872 --json`.
  - Expect exit `0`; stdout exactly one JSON object with `ok: true` and `identity` containing `identity: "probe-send-envelope"`, `room: "main"`, `created: true`, a `sessionId`, and the actual `agent`/`model`; stderr contains `probe-sender → probe-send-envelope | Reply with the single word: pong.`.
- Probe B — existing receiver ignores model params: run again to the same `--to probe-send-envelope` with a different well-formed `--model` (e.g. `opencode-go/other-model`) and a short content.
  - Expect exit `0`, `created: false`, the same `sessionId`, and the same actual `agent`/`model` as Probe A (not `opencode-go/other-model`).
- Probe C — invalid model + rollback: send to a fresh identity `probe-send-envelope-bogus` with `--model bogus/nonexistent-model` and a short content.
  - Expect exit `1`; stdout `{ "ok": false, "error": { "code": "INVALID_MODEL", … } }`; afterwards no session titled `envelope:main:probe-send-envelope-bogus` exists.
- Probe D — invalid params: send with an invalid identity (e.g. `--to 'bad name'`).
  - Expect exit `1`, `INVALID_PARAMS`, and no session created.
- Probe E — delivered content and correlation metadata: with a scratch script outside the repository using `@opencode/client` from the installed workspace packages (`Service.discover()` + `OpenCode.make(...)`), inspect the Probe A session:
  - `session.get`: title is `envelope:main:probe-send-envelope`, location directory is the scratch directory.
  - `message.list`: the delivered user message `text` is the composed `<envelope from="probe-sender" to="probe-send-envelope" report-to="probe-sender">` around the content, and its `metadata` carries the envelope id plus `from`, `to`, `reportTo`, `room`, `source`.
- Cleanup (required, complete):
  - Send `SIGTERM` to the `serve` process you started, wait for exit, and confirm nothing listens on port `47872` (for example `lsof -nP -iTCP:47872 -sTCP:LISTEN` is empty).
  - Using the scratch script, discover the shared service, paginate `session.list` fully, and `session.remove` every session whose title matches `envelope:main:probe-send-envelope` or `envelope:main:probe-send-envelope-bogus`.
  - Verify each removed session id rejects `session.get` with `SessionNotFoundError` and a fresh full `session.list` scan finds no matching probe titles.
  - Remove the scratch directory.
  - Never call `Service.stop()` and never stop or restart the shared opencode service.
- Record trimmed outputs (no passwords or secrets) in your report.
- If implementation reveals drift from `design/opencode.md` or `design/cli.md`, update that knowledge document in this iteration's commit and call it out prominently in your report; otherwise do not touch knowledge files.

#### Commit: `implement-send-envelope`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```
build(rooms-poc): Implement `send envelope` with resolve-or-create delivery.
```

---

## Final Verification

- Verify the commit exists locally with policy `NOPUSH` (nothing pushed by you).
- Verify `npm run lint`, `npm run build`, and `npm run test:unit` pass from `$ART_ROOMS_POC`; `npm run lint` passes from `$ART_ROOMS`; peer check on `$ART_ROOMS` passes with no findings.
- Verify the unit tests cover: the confirmation-window regression (pre-existing failed `idle` + delayed user-message visibility), registry `register` upsert, envelope composition/validation/model parsing, the process send pipeline (existing receiver, create-on-miss, stale identity, create-time model params ignored for an existing receiver, steer/queue, idempotency id, timeout override, `provider.no-route` → `INVALID_MODEL`, rollback on delivery failure), the `POST /envelopes` route, and the thin-client command (lazy start, JSON/human output, stderr log line, invalid params, process errors).
- Verify the live probe: create + deliver + confirm, existing-receiver reuse with model ignored, `INVALID_MODEL` + rollback, invalid params, composed envelope text and correlation metadata, and that every probe session and the probe process were removed while the shared service kept running.
- Verify no knowledge files changed unless drift was found (and if so, the change is in this commit and flagged in the report).
- Execute the **Verifying Completion** step as defined in the Operating Instructions.
- Report according to the "How to Report Back to the Delegator" instructions.
