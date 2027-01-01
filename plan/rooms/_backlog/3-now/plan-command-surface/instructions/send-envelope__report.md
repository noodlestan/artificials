# Sub-Agent REPORT (agent-worker)

**Plan:** `command-surface`

**Iteration Id:** `send-envelope`

**Outcome:** `COMPLETED`

## Evidence

### Changes

Implemented `send envelope` end-to-end: confirmation-window gate fix, registry upsert, envelope composition/validation/model parsing helpers, process-side resolve-or-create delivery pipeline with rollback, `POST /envelopes` route, and the thin CLI client with the stderr envelope log line.

#### Files changed

- `cli/rooms-poc/src/private/opencode/private/confirmDelivery.ts` — gated inspection on observing the acknowledged user message before inspecting `idle`/assistant messages; anchored the window at the observed user message timestamp; never falls back to timestamp `0`.
- `cli/rooms-poc/src/private/opencode/private/confirmDelivery.test.ts` — added the three `SHOULD-2` regression tests (pre-existing failed idle + delayed user visibility, older idle ignored, never-visible user times out as `DELIVERY_FAILED`).
- `cli/rooms-poc/src/private/opencode/types.ts` — added `ConfirmDeliveryOptions` and the optional `options` parameter on `OpencodeClient.confirmDelivered`.
- `cli/rooms-poc/src/private/opencode/index.ts` — exported `ConfirmDeliveryOptions`.
- `cli/rooms-poc/src/private/opencode/createOpencodeClient.ts` — `confirmDelivered` applies `options?.timeoutMs ?? config.confirmationTimeoutSeconds * 1000`.
- `cli/rooms-poc/src/private/opencode/createOpencodeClient.test.ts` — added the per-call `timeoutMs: 10` override test against a 30s config.
- `cli/rooms-poc/src/private/process/types.ts` — added `IdentityRegistry.register`, `SendEnvelopeRequest`, and `SendEnvelopeOptions`.
- `cli/rooms-poc/src/private/process/createIdentityRegistry.ts` — implemented upsert `register(entry)`.
- `cli/rooms-poc/src/private/process/createIdentityRegistry.test.ts` — added register/list/get, replace-without-duplicate, and seeded-entry refresh tests.
- `cli/rooms-poc/src/private/process/constants.ts` — added `PROCESS_ENVELOPES_PATH` and `HTTP_STATUS_BAD_REQUEST`.
- `cli/rooms-poc/src/private/process/index.ts` — exported the new constants, types, and `sendEnvelope`-related public types.
- `cli/rooms-poc/src/private/envelope/composeEnvelopeText.ts` (+ `.test.ts`) — composes the exact outer `<envelope from="…" to="…" report-to="…">` element around verbatim content.
- `cli/rooms-poc/src/private/envelope/parseModelRef.ts` (+ `.test.ts`) — parses `<provider/model>` at the first slash and rejects malformed values with `INVALID_PARAMS`.
- `cli/rooms-poc/src/private/envelope/validateEnvelopeRequest.ts` (+ `.test.ts`) — validates identity names, non-empty text, model/variant rules, and positive finite timeout.
- `cli/rooms-poc/src/private/envelope/index.ts` — barrel for the envelope helpers and types.
- `cli/rooms-poc/src/private/process/sendEnvelope.ts` — process-side send pipeline: validate, resolve/verify-on-use receiver, stale-entry removal, create-and-register on miss, deliver with per-envelope id, confirm with `--timeout`, rollback created sessions on failure with warning logging.
- `cli/rooms-poc/src/private/process/sendEnvelope.test.ts` — covers existing receiver, queue/steer, create-on-miss, stale identity, non-`UNKNOWN_IDENTITY` errors, create failure, delivery/confirmation rollback, existing-receiver failure, rollback failure, `UNKNOWN_IDENTITY` rollback, idempotency id, server-valid `msg_` default id, timeout override/default, invalid request.
- `cli/rooms-poc/src/private/process/private/readJsonBody.ts` (+ `.test.ts`) — reads and parses the JSON request body with the required `INVALID_PARAMS` messages.
- `cli/rooms-poc/src/private/process/createRoomsProcess.ts` — added `POST /envelopes` with body validation, `sendEnvelope` invocation, 200 success, 400 for `INVALID_PARAMS`, 500 otherwise, and `SERVER_ERROR` conversion for unknown errors; existing routes/outer catch unchanged.
- `cli/rooms-poc/src/private/process/createRoomsProcess.test.ts` — added route tests for seeded receiver, unknown identity creation, malformed JSON, invalid identity, and confirmation failure with rollback.
- `cli/rooms-poc/src/test/helpers/opencode/createOpencodeClientMock.ts` — `vi.fn()` mock helper for every `OpencodeClient` method.
- `cli/rooms-poc/src/commands/send-envelope/private/resolveEnvelopeContent.ts` (+ `.test.ts`) — resolves literal content or `-` from stdin.
- `cli/rooms-poc/src/commands/send-envelope/private/formatEnvelopeLogLine.ts` (+ `.test.ts`) — formats `from → to | intent` with first non-empty trimmed line and 80-char truncation including `…`.
- `cli/rooms-poc/src/commands/send-envelope/private/createErrorResult.ts` — maps `RoomsError` and unknown errors with the `Failed to send envelope: …` fallback.
- `cli/rooms-poc/src/commands/send-envelope/runSendEnvelope.ts` — rewritten as a thin client: defaults `reportTo`, validates params, resolves and composes content, lazily ensures the process, posts to `/envelopes`, renders the result, writes one stderr log line on success only.
- `cli/rooms-poc/src/commands/send-envelope/runSendEnvelope.test.ts` — rewritten to mirror `runListIdentities.test.ts` (spawn mock, fetch stub, stdout/stderr spies, stdin mock), covering all requested scenarios.
- `cli/rooms-poc/knowledge/design/opencode.md` — **drift noted**: documented that the per-envelope idempotency id is `msg_<uuid>` because the live server rejects message ids without the `msg_` prefix.

### Commit

- `6068542` `build(rooms-poc): Implement \`send envelope\` with resolve-or-create delivery.`
- Policy: `NOPUSH` — local commit created in `$ART_ROOMS` and **not pushed**.

### Verification

All required commands passed after the final changes.

- `$ART_ROOMS_POC`: `npm run lint` → passed (`prettier . -c && eslint . && tsc --noEmit`; "All matched files use Prettier code style!").
- `$ART_ROOMS_POC`: `npm run build` → passed (`dist/index.mjs`, `dist/config/index.mjs`; post-build success).
- `$ART_ROOMS_POC`: `npm run test:unit` → 34 test files passed, 172 tests passed; coverage 96.09% statements / 91.01% branches.
- `$ART_ROOMS`: `npm run lint` → passed (prettier check).
- `$ART_ROOMS`: `node $WORKSPACE/checkouts/commons/cli/peer/dist/index.mjs check --root $ART_ROOMS` → passed with no findings.
- Pre-commit `@art-rooms/poc:ci` hook → passed (including the peer check, lint, build, and tests).

### Live probe (opencode v2.2.5 discovered at `http://127.0.0.1:49374`)

Probe process started explicitly from a scratch directory with `serve --endpoint http://127.0.0.1:47872`; health returned `{"ok":true}`.

**Probe A — create + deliver + confirm:**

```text
EXIT=0
{"ok":true,"identity":{"identity":"probe-send-envelope","room":"main","sessionId":"ses_d2e3a86f2ffeKWGcm7snSgMI3i","model":"opencode-go/subq-savant-1.5","created":true}}
probe-sender → probe-send-envelope | Reply with the single word: pong.
```

**Probe B — existing receiver ignores model params:**

```text
EXIT=0
{"ok":true,"identity":{"identity":"probe-send-envelope","room":"main","sessionId":"ses_d2e3a86f2ffeKWGcm7snSgMI3i","model":"opencode-go/subq-savant-1.5","created":false}}
probe-sender → probe-send-envelope | Follow-up probe.
```

Same session id, `created: false`, and the actual `opencode-go/subq-savant-1.5` model retained instead of the requested `opencode-go/other-model`.

**Probe C — invalid model + rollback:**

```text
EXIT=1
{"ok":false,"error":{"code":"INVALID_MODEL","message":"Model unavailable: bogus/nonexistent-model"}}
```

No session titled `envelope:main:probe-send-envelope-bogus` was found afterwards.

**Probe D — invalid params:**

```text
EXIT=1
{"ok":false,"error":{"code":"INVALID_PARAMS","message":"Invalid identity 'bad name' for --to: expected to match ^[A-Za-z0-9][A-Za-z0-9_-]*$."}}
```

No session was created.

**Probe E — delivered content and correlation metadata (via `Service.discover()` + `OpenCode.make(...)`):**

```text
discovered http://127.0.0.1:49374 version 2.2.5
total sessions: 1328
probe sessions found: [{"id":"ses_d2e3a86f2ffeKWGcm7snSgMI3i","title":"envelope:main:probe-send-envelope"}]
SESSION: {"id":"ses_d2e3a86f2ffeKWGcm7snSgMI3i","title":"envelope:main:probe-send-envelope","location":{"directory":"/private/var/folders/5q/zjq2411n1j18lm38s8qfntg00000gn/T/tmp.DkMJQanmDM"},"model":{"id":"subq-savant-1.5","providerID":"opencode-go","variant":"default"}}
messages: 6
USER MESSAGE: {"id":"msg_658412b3-4fd3-44ae-b15a-5273e38d3ae0","text":"<envelope from=\"probe-sender\" to=\"probe-send-envelope\" report-to=\"probe-sender\">\n\nReply with the single word: pong.\n\n</envelope>","metadata":{"source":"@art-rooms/poc","room":"main","envelopeId":"msg_658412b3-4fd3-44ae-b15a-5273e38d3ae0","from":"probe-sender","to":"probe-send-envelope","reportTo":"probe-sender"}}
USER MESSAGE: {"id":"msg_2173f1ed-5e9a-47e5-b1b0-dd465ba2d401","text":"<envelope from=\"probe-sender\" to=\"probe-send-envelope\" report-to=\"probe-sender\">\n\nFollow-up probe.\n\n</envelope>","metadata":{"source":"@art-rooms/poc","room":"main","envelopeId":"msg_2173f1ed-5e9a-47e5-b1b0-dd465ba2d401","from":"probe-sender","to":"probe-send-envelope","reportTo":"probe-sender"}}
```

The session title matched, its location directory matched the scratch directory (via the `/private/var` canonical path), and each delivered user message had the composed envelope text and correlation metadata (`envelopeId`, `from`, `to`, `reportTo`, `room`, `source`).

**Cleanup:**

- Sent `SIGTERM` to the `serve` process; it exited and `lsof -nP -iTCP:47872 -sTCP:LISTEN` was empty (`PORT 47872 FREE`).
- Removed the probe session and verified removal:

```text
discovered http://127.0.0.1:49374 version 2.2.5
probe sessions to remove: 1
removing ses_d2e3a86f2ffeKWGcm7snSgMI3i (envelope:main:probe-send-envelope)
removed check ses_d2e3a86f2ffeKWGcm7snSgMI3i: name=SessionNotFoundError tag=SessionNotFoundError message=Session not found: ses_d2e3a86f2ffeKWGcm7snSgMI3i
fresh scan total: 1327
remaining probe sessions: 0
```

- Removed the scratch directory.
- `Service.stop()` was never called; the shared opencode service stayed running.

### Drift and notes

- **Knowledge file updated (drift found):** The live server validates `session.prompt` message ids with `SessionMessage.ID` (`isStartingWith("msg_")`). A raw `randomUUID()` was rejected by the live server (`Expected a string starting with "msg_"`), so the default generator now produces `msg_<uuid>`. This is documented in `cli/rooms-poc/knowledge/design/opencode.md` and covered by a unit test.
- The live `session.get` response for the created session returned `model` but no `agent` field, so the returned identity omits `agent` (per the contract: omits unknown values, never fabricates). `model` is reported from the session.

## Blockers (if any)

None.

## Feedback

Not requested.
