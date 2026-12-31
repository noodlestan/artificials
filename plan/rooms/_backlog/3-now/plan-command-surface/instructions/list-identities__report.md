# Sub-Agent REPORT (#producer)

**Plan:** `command-surface`

**Iteration Id:** `list-identities`

**Outcome:** `COMPLETED`

## Evidence

### Changes

| Goal                                   | Change                                                                                                                                                                                                                                                                                                                          |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Process responses carry fresh activity | `mapRegistryEntryToIdentity(entry, lastActivity?)` sets `lastActivity` only when provided. The `/identities` handler fetches fresh sessions, maps `session.id → time.updated`, and omits `lastActivity` when the registered session is no longer found.                                                                         |
| CLI can rely on the process running    | Added `ensureRoomsProcess(config, dependencies?)` with injectable health check, spawn, and delay. It checks `/health`, spawns `serve` detached with configured flags when unreachable, polls with a bounded 10s wait, and throws `RoomsError('SERVER_ERROR', ...)` naming the endpoint if never ready.                          |
| Command talks only to the process      | Rewrote `runListIdentities` to log the operation, call `ensureRoomsProcess(ctx.config)`, request `PROCESS_IDENTITIES_PATH` via `requestRoomsProcess`, and present/return the result. Direct `createOpencodeClient` usage is gone. Errors are returned/presented as `{ok:false,error}`; unexpected errors map to `SERVER_ERROR`. |
| Non-JSON output is a table             | Added `formatIdentitiesTable` and wired `formatHumanLine` to render aligned `identity \| agent \| model \| session \| last activity` columns, using `-` for missing values and ISO strings for `lastActivity`. Empty lists remain `identities: none`; error and single-identity lines are unchanged.                            |
| Live proof and cleanup                 | Ran the live probe against the real running service on endpoint `http://127.0.0.1:47871`: created the probe session, listed twice, confirmed no second process started, killed `serve` with SIGTERM, removed the probe session, verified `session.get` not found and a fresh list empty.                                        |
| Commit                                 | Created local commit `c46a5f1c81f781910125938eabaa1fe952af51cc` in `$ART_ROOMS` with policy `NOPUSH`; nothing was pushed.                                                                                                                                                                                                       |

#### Files changed

- `$ART_ROOMS_POC/src/private/process/private/mapRegistryEntryToIdentity.ts` and `.test.ts` — optional `lastActivity` mapping with tests for present/absent values.
- `$ART_ROOMS_POC/src/private/process/createRoomsProcess.ts` and `.test.ts` — `/identities` enrichment from fresh `listSessions()` and `time.updated`, preserving entries whose session is gone; tests for present activity, missing session, and list failure.
- `$ART_ROOMS_POC/src/private/process/constants.ts` — health/ready timeout and poll constants plus HTTP 500 status.
- `$ART_ROOMS_POC/src/private/process/ensureRoomsProcess.ts` and `.test.ts` — lazy process start helper with injectable dependencies and unit tests for healthy/no-spawn, spawn-then-healthy, and never-healthy `SERVER_ERROR`.
- `$ART_ROOMS_POC/src/private/process/index.ts` — barrel export for `ensureRoomsProcess`.
- `$ART_ROOMS_POC/src/private/present/formatIdentitiesTable.ts` and `.test.ts` — aligned identities table with populated, sparse, and empty-list tests.
- `$ART_ROOMS_POC/src/private/present/formatHumanLine.ts` and `.test.ts` — delegates non-empty identities to the table formatter.
- `$ART_ROOMS_POC/src/commands/list-identities/runListIdentities.ts`, `private/createErrorResult.ts`, and `runListIdentities.test.ts` — thin-client command, coded error mapping, and tests covering healthy/no-spawn, lazy start, unreachable process, process error result, unexpected errors, and JSON/human output.
- `$ART_ROOMS_POC/knowledge/design/cli.md` — documents that non-JSON `list identities` output is the aligned table (see knowledge update below).

### Verification

All required commands passed after the final commit:

- From `$ART_ROOMS_POC`: `npm run lint` — passed (`prettier`, `eslint`, `tsc --noEmit`).
- From `$ART_ROOMS_POC`: `npm run build` — passed; built `dist/index.mjs` and `dist/config/index.mjs`.
- From `$ART_ROOMS_POC`: `npm run test:unit` — `27` test files passed, `112` tests passed; coverage: `96.82%` statements, `92.12%` branches, `98.96%` functions, `96.74%` lines.
- From `$ART_ROOMS`: `npm run lint` — passed (`prettier . -c`).
- Peer check: `node $WORKSPACE/checkouts/commons/cli/peer/dist/index.mjs check --root $ART_ROOMS` — `apply-rules | apply rules | passed with no findings`.
- Pre-commit hook also ran `ci`, including `test:integration` (no test files, exit `0`).
- `git status --short` in `$ART_ROOMS` is clean after commit `c46a5f1`.
- `git diff --name-only HEAD~1..HEAD` contains only `cli/rooms-poc/src/**` plus the flagged knowledge file below.

### Live probe evidence

Scratch script (outside the repo, using the workspace-installed `@opencode/client@2.2.5`) created the probe session in a scratch directory with explicit model `opencode-go/subq-savant-1.5`:

```text
{"id":"ses_d32fa01f5ffer2k1QEZ7j3Wwvs","title":"envelope:main:probe-list-identities","agent":"build","model":{"id":"subq-savant-1.5","providerID":"opencode-go","variant":"default"},"location":{"directory":"$SCRATCH/session"},"time":{"created":1798736051725,"updated":1798736051725}}
```

Started the process explicitly and checked health:

```text
$ node dist/index.mjs serve --endpoint http://127.0.0.1:47871
stderr: Rooms process listening at http://127.0.0.1:47871.
GET http://127.0.0.1:47871/health -> 200 {"ok":true}
```

Ran the built CLI twice; both exited `0`, listed the probe with `lastActivity`, and the only `dist/index.mjs serve` process remained PID `47045` (no new process started):

```text
$ node dist/index.mjs list identities --endpoint http://127.0.0.1:47871 --json
{"ok":true,"identities":[{"identity":"probe-list-identities","room":"main","sessionId":"ses_d32fa01f5ffer2k1QEZ7j3Wwvs","agent":"build","model":"opencode-go/subq-savant-1.5","lastActivity":1798736051725}]}
$ node dist/index.mjs list identities --endpoint http://127.0.0.1:47871 --json
{"ok":true,"identities":[{"identity":"probe-list-identities","room":"main","sessionId":"ses_d32fa01f5ffer2k1QEZ7j3Wwvs","agent":"build","model":"opencode-go/subq-savant-1.5","lastActivity":1798736051725}]}
```

Killed the process with SIGTERM and confirmed cleanup:

```text
kill -TERM 47045
ps -p 47045 -> EXITED
lsof -nP -iTCP:47871 -sTCP:LISTEN -> NOT LISTENING
```

Removed the probe session and verified it was gone:

```text
$ node probe.mjs remove ses_d32fa01f5ffer2k1QEZ7j3Wwvs
REMOVED ses_d32fa01f5ffer2k1QEZ7j3Wwvs
$ node probe.mjs get ses_d32fa01f5ffer2k1QEZ7j3Wwvs
ERROR SessionNotFoundError Session not found: ses_d32fa01f5ffer2k1QEZ7j3Wwvs
$ node probe.mjs find
[]
```

Started a fresh `serve` process on the same endpoint and confirmed a fresh list did not show the probe:

```text
$ node dist/index.mjs list identities --endpoint http://127.0.0.1:47871 --json
EXIT=0
{"ok":true,"identities":[]}
probe occurrences in output: 0
kill -TERM 95485
ps -p 95485 -> EXITED
lsof -nP -iTCP:47871 -sTCP:LISTEN -> NOT LISTENING
```

### Deviations and knowledge updates

- **Knowledge update (documented drift):** `knowledge/design/cli.md` said "Without `--json`, a short human line goes to stdout", while this iteration's table output is multi-line for `list identities`. Updated `knowledge/design/cli.md` to document the aligned `identity | agent | model | session | last activity` table, `-` missing values, and ISO `lastActivity` strings. This change is included in commit `c46a5f1`.
- No drift was found in `knowledge/design/opencode.md`; no other knowledge files were touched.
- The `ensureRoomsProcess` helper exposes injectable `checkHealth`, `spawnProcess`, and `delay` dependencies so unit tests never spawn real processes.

## Blockers (if any)

None.

## Feedback

Not requested.
