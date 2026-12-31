# Instructions: `list-identities`

**Plan:** `command-surface`

**Iteration Id:** `list-identities`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-command-surface/instructions/list-identities__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `list-identities`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable             | Resolved Path                                  | Purpose                   |
| -------------------- | ---------------------------------------------- | ------------------------- |
| `$WORKSPACE`         | Current working directory                      | Workspace root directory  |
| `$ART_ROOMS`         | `$WORKSPACE/checkouts/art-rooms`               | Implementation repository |
| `$ART_ROOMS_POC`     | `$ART_ROOMS/cli/rooms-poc`                     | Package to modify         |
| `$ART_WORKSPACE_CLI` | `$WORKSPACE/checkouts/art-works/cli/workspace` | Layout reference          |

## Working Agreements

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `list-identities`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

`list identities` works for real: the CLI command is a thin client of the long-running process, lazily starting it when needed, and the process answers from its in-memory registry enriched with fresh `lastActivity` values. No `send envelope` behaviour yet (iteration 3); full error-contract/exit-code wiring stays iteration 4.

## Mandatory Reading

- `$ART_ROOMS_POC/knowledge/design/cli.md` — command surface, output contract (`{ok: true, identities: [...]}`), configuration.
- `$ART_ROOMS_POC/knowledge/design/opencode.md` — wrapper specification, identity mapping, flows.
- `$ART_ROOMS_POC/knowledge/design/errors.md` — result contract and error taxonomy.
- `$ART_ROOMS_POC/src/commands/list-identities/runListIdentities.ts` — current stub to replace.
- `$ART_ROOMS_POC/src/private/process/createRoomsProcess.ts` — process, `/identities` handler, seeding.
- `$ART_ROOMS_POC/src/private/process/createIdentityRegistry.ts` and `src/private/process/types.ts` — registry model.
- `$ART_ROOMS_POC/src/private/process/requestRoomsProcess.ts` — existing thin-client helper to reuse.
- `$ART_ROOMS_POC/src/private/present/presentResult.ts` and `formatHumanLine.ts` — output rendering.
- `$ART_ROOMS_POC/src/index.ts` — commander wiring and the hidden `serve` subcommand.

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

- Step 1 / 6 — Enrich `/identities` with `lastActivity`
- Step 2 / 6 — Add ensure-process helper (lazy start)
- Step 3 / 6 — Rewire `runListIdentities` as a thin client
- Step 4 / 6 — Human-readable identities table
- Step 5 / 6 — Live probe verification
- Step 6 / 6 — Commit `implement-list-identities`

## Steps

### Step `1 / 6` — Enrich `/identities` with `lastActivity`

Goal: process responses carry fresh activity without fabricating values.

- Extend `mapRegistryEntryToIdentity(entry, lastActivity?)` (or an equivalent signature in the same module) to set `lastActivity` only when provided.
- In the process `/identities` handler (`createRoomsProcess.ts`): fetch fresh sessions via the wrapper (`listSessions`), build a session-id → `time.updated` map, and pass each entry's activity when its session is found. When the session is no longer found, omit `lastActivity` and keep the entry (registry is a snapshot; iteration 3 verifies on use). Never invent a timestamp.
- Extend `createRoomsProcess.test.ts` (same mock helpers): identities include `lastActivity` from fixture `time.updated`; missing session omits the field.

### Step `2 / 6` — Add ensure-process helper (lazy start)

Goal: the CLI can rely on the process running, starting it on demand.

- Create `src/private/process/ensureRoomsProcess.ts` with injectable dependencies (follow the dependency-injection style of `createOpencodeClient.ts`: `fetch`-like health check, spawn, delay):
  1. `GET {endpoint}/health` with a short timeout — reachable → done, spawn nothing.
  2. Unreachable → spawn the same binary detached (`process.execPath` + `process.argv[1]` + `serve`, forwarding configured `--server`/`--endpoint`/`--expected-version` values when set), `detached: true`, `stdio: 'ignore'`, `unref()`.
  3. Poll `/health` until ready (bounded total wait, e.g. 10s) → done; still unreachable → throw `RoomsError('SERVER_ERROR', …)` naming the endpoint.
- Colocated unit tests: already-running (no spawn), spawn-on-miss then healthy, spawn-never-healthy → `SERVER_ERROR`. Mock fetch/spawn/delay; never spawn real processes in unit tests.

### Step `3 / 6` — Rewire `runListIdentities` as a thin client

Goal: the stub's direct opencode attach is gone; the command talks only to the process.

- Rewrite `runListIdentities`: log the operation, `ensureRoomsProcess(ctx.config)`, then `requestRoomsProcess(config.endpoint, PROCESS_IDENTITIES_PATH)` (reuse the constants module). Present `{ok: true, identities}` via `presentResult` and return it.
- Errors: `RoomsError` from ensure/request → return (and present) `{ok: false, error: {code, message}}`; unexpected errors → `SERVER_ERROR`. Exit-code wiring stays iteration 4 — do not touch `src/index.ts` exit handling in this iteration.
- Update `runListIdentities.test.ts` to the thin-client behaviour with the existing mock-helper patterns (`src/test/helpers/`): healthy process (no spawn), lazy start path, unreachable process → error result, JSON and human output. Remove the direct-client mocking.

### Step `4 / 6` — Human-readable identities table

Goal: non-JSON output is a table, per `design/cli.md`.

- In `src/private/present/`, render the identities result as aligned columns `identity | agent | model | session | last activity` (`-` for missing values; `lastActivity` as ISO string). Empty list keeps `identities: none`. Single-identity/error lines stay as they are.
- Colocated tests for the table formatting (populated, sparse fields, empty).

### Step `5 / 6` — Live probe verification (before the commit)

Goal: prove the command against the real running service, then clean up.

- Using a scratch script outside the repo (package `@opencode/client` from `$ART_ROOMS_POC/node_modules` is fine): create a probe session titled `envelope:main:probe-list-identities` in a scratch directory, with an explicit model.
- Start the process explicitly (`node $ART_ROOMS_POC/dist/index.mjs serve --endpoint http://127.0.0.1:47871` in background) so you control its lifecycle. Run the built CLI `list identities --json` twice: both succeed, the probe identity is listed with `lastActivity`, and the second run starts no new process.
- Kill the `serve` process you started (SIGTERM, clean exit), remove the probe session, and verify it is gone (`session.get` not found; a fresh `list` does not show it).
- Record trimmed outputs in your report (no secrets, no passwords).
- If implementation reveals drift from `design/opencode.md` or `design/cli.md`, update that document in this iteration's commit and call out the drift prominently in your report; otherwise do not touch knowledge files.

#### Commit: `implement-list-identities`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```
build(rooms-poc): Implement `list identities` from the process registry.
```

---

## Final Verification

- Verify the commit exists locally with policy `NOPUSH` (nothing pushed by you).
- Verify `npm run lint`, `npm run build`, and `npm run test:unit` pass from `$ART_ROOMS_POC`; `npm run lint` passes from `$ART_ROOMS`; peer check on `$ART_ROOMS` passes with no findings.
- Verify the live probe: lazy/explicit process start, `list identities --json` shows the probe identity with `lastActivity`, probe session and probe process both cleaned up afterwards.
- Verify no knowledge files changed unless drift was found (and if so, the change is in this commit and flagged in the report).
- Execute the **Verifying Completion** step as defined in the Operating Instructions.
- Report according to the "How to Report Back to the Delegator" instructions.
