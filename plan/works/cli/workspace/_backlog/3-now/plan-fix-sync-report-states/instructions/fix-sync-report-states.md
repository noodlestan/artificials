# Instructions: `fix-sync-report-states`

**Plan:** `fix-sync-report-states`

**Iteration Id:** `fix-sync-report-states`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `$WORKSPACE/.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-fix-sync-report-states/instructions/fix-sync-report-states__report.md` (under `$ART_WORKS_PLANNING/cli/workspace/_backlog/3-now/`). No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `fix-sync-report-states`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable              | Resolved Path                                 | Purpose                             |
| --------------------- | --------------------------------------------- | ----------------------------------- |
| `$WORKSPACE`          | Current working directory                     | Workspace root directory            |
| `$DOMAINS`            | `$WORKSPACE/.agents/domains`                  | Domain resources directory          |
| `$ART_WORKS`          | `$WORKSPACE/checkouts/art-works`              | Art Works implementation repository |
| `$PACKAGE`            | `$ART_WORKS/cli/workspace`                    | Art Workspace Cli package to modify |
| `$ART_WORKS_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/works` | Art Works planning package          |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `fix-sync-report-states`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make `push`, `pull`, and `sync` display the current blocking state (for example `uncommitted files`, `1 commit behind`, `1 commit ahead`) instead of `-` in the Checkout Report for every checkout whose push or pull failed, while successful checkouts display their post-operation state. Keep the `Checkout | null` failure contract of `doPushCheckout`/`doPullCheckout`, the operation-failure logging, and the `presentCheckoutReport` signature unchanged. Cover dirty checkouts, rejected/non-fast-forward pushes, and failed pulls with regression tests.

## Mandatory Reading

- ::READ `$ART_WORKS_PLANNING/cli/workspace/_backlog/3-now/plan-fix-sync-report-states/plan.md` (Plan) — Full plan context, scope, and commit blueprint.
- ::READ `$WORKSPACE/_guide.md` (Guide) — Workspace setup and verification.
- ::READ `$ART_WORKS/_guide.md` (Guide) — Art Works conventions and verification commands.
- ::READ `$WORKSPACE/knowledge/conventions/writing-commit-message.art` (Convention) — Commit message format, allowed types, scopes, and rules.
- ::READ `$PACKAGE/src/commands/push/runPush.ts` (Source) — Runner passing pre-operation `checkouts` to `presentCheckoutReport`.
- ::READ `$PACKAGE/src/commands/pull/runPull.ts` (Source) — Runner passing pre-operation `checkouts` to `presentCheckoutReport`.
- ::READ `$PACKAGE/src/commands/sync/runSync.ts` (Source) — Runner passing pre-operation `checkouts` to `presentCheckoutReport`; relies on `null` from `doPullCheckout` to skip push.
- ::READ `$PACKAGE/src/private/commands/checkouts/doPushCheckout.ts` (Source) — Updates `ctx.store` only on success; returns `null` on failure.
- ::READ `$PACKAGE/src/private/commands/checkouts/doPullCheckout.ts` (Source) — Updates `ctx.store` only on success; returns `null` on failure.
- ::READ `$PACKAGE/src/private/present/presentCheckoutReport.ts` (Source) — Renders `c.scan?.issues().join('; ') || '-'` from the passed `Checkout[]`.
- ::READ `$PACKAGE/src/private/scan/scanCheckoutState.ts` (Source) — Rescans a checkout with `refetch = true` and logs a `scan-checkout-state` pending operation.
- ::READ `$PACKAGE/src/private/scan/private/createCheckoutScan.ts` (Source) — Produces the issue strings used by the report (`uncommitted files`, `N commit(s) ahead`, `N commit(s) behind`, ...).
- ::READ `$PACKAGE/src/private/store/createCheckoutStore.ts` (Source) — `updateCheckout` and `getCheckoutForLocation` keyed by `record.location`.
- ::READ `$PACKAGE/src/commands/push/runPush.test.ts` (Test) — Runner test setup and mocks.
- ::READ `$PACKAGE/src/commands/pull/runPull.test.ts` (Test) — Runner test setup and mocks.
- ::READ `$PACKAGE/src/commands/sync/runSync.test.ts` (Test) — Runner test setup and mocks, including failed-pull-skips-push.
- ::READ `$PACKAGE/src/private/commands/checkouts/doPushCheckout.test.ts` (Test) — Helper test for push failures.
- ::READ `$PACKAGE/src/private/commands/checkouts/doPullCheckout.test.ts` (Test) — Real-git helper tests for pull success/failure.
- ::READ `$PACKAGE/src/test/helpers/checkout/makeCheckoutScanFixture.ts` (Helper) — Scan scenarios for tests.
- ::READ `$PACKAGE/src/test/helpers/context/createWorkspaceContextMock.ts` (Helper) — Context mock with `store` and `operations`.
- ::READ `$PACKAGE/src/test/helpers/git/makeGitBareRepo.ts` (Helper) — Bare repo fixture for non-fast-forward tests.
- ::READ `$PACKAGE/src/test/helpers/git/makeGitRepoFromBare.ts` (Helper) — Clone fixture for non-fast-forward tests.
- ::READ `$PACKAGE/src/test/helpers/git/advanceBareRepoByOneCommit.ts` (Helper) — Advance remote to trigger non-fast-forward rejection.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Purpose:** Prepare the execution environment. Operation of Workflow: Executing Work, defined in `$DOMAINS/work/workflows/executing-work/workflow.art`.

**Instructions:** (From `$WORKSPACE/_guide.md`)

Run from the `$WORKSPACE` root:

```bash
npm ci # to install dependencies.
npm run ci # to verify build is green before starting
```

If any of these fail, resolve the issue before proceeding with implementation.

### Writing Commit Message

**Purpose:** Write standardized message according to context conventions. Operation of Workflow: Planning Work, defined in `$DOMAINS/work/workflows/planning-work/workflow.art`.

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the commit message following the rules defined there.

### Verifying Completion

**Purpose:** Confirm the work item satisfies its intended outcome. Operation of Workflow: Executing Work, defined in `$DOMAINS/work/workflows/executing-work/workflow.art`.

**Instructions:** (From `$ART_WORKS/_guide.md`)

Run from the `$ART_WORKS` root (this checks prettier formatting, lint, build, and tests):

```bash
npm run ci # lint (prettier), test and build
```

All steps MUST pass. No `it.todo()` tests may remain. Format touched files with prettier (`npm run lint:fix` from `$ART_WORKS`) before committing.

---

## Changes

- Re-scan and update `ctx.store` after a failed push/pull in `doPushCheckout`/`doPullCheckout`, keeping `null` on failure.
- Resolve targeted checkouts from `ctx.store` in `runPush`/`runPull`/`runSync` before calling `presentCheckoutReport`.
- Add regression tests for dirty checkout, rejected/non-fast-forward push, failed pull, and successful post-operation states.
- Run `npm run ci` from `$ART_WORKS` and commit `fix-sync-report-states`.

- Step 1 / 4 — Re-scan on push/pull failure
- Step 2 / 4 — Render reports from latest store state
- Step 3 / 4 — Add regression tests
- Step 4 / 4 — Commit `fix-sync-report-states`

## Steps

### Step `{1 / 4}` — Re-scan on push/pull failure

Goal: ensure `ctx.store` holds the checkout's current blocking state even when the push or pull throws.

In `$PACKAGE/src/private/commands/checkouts/doPushCheckout.ts` and `$PACKAGE/src/private/commands/checkouts/doPullCheckout.ts`, update the `catch (error)` block so the failure operation is logged first, then the checkout is re-scanned and written to `ctx.store`, and `null` is still returned:

```ts
} catch (error) {
	ctx.operations.log(createOperationFailure(pending, error));
	const rescanned = await scanCheckoutState(ctx, checkout, true);
	ctx.store.updateCheckout(rescanned);
	return null;
}
```

- Log the failure operation BEFORE the re-scan: `scanCheckoutState` logs a `scan-checkout-state` pending operation when the checkout path exists, and existing helper tests assert `pending` as call 1 and `push`/`pull` `failure` as call 2. Keep `createOperationFailure(pending, error)` unchanged.
- Keep the `Promise<Checkout | null>` signature and `return null` on failure. `runSync` uses `null` from `doPullCheckout` to skip pushing after a failed pull.
- `scanCheckoutState` handles missing paths (returns a `not cloned` scan) and catches git errors internally. Optionally wrap the re-scan in a nested `try/catch` so a rescan error can never mask the original operation failure; if you do, keep `ctx.operations.log(createOperationFailure(pending, error))` before the re-scan and always `return null`.

Expected outcome: after a failed push or pull, `ctx.store.getCheckoutForLocation(checkout.record.location)?.scan` reflects the current blocking state (for example `uncommitted files`, `1 commit behind`).

### Step `{2 / 4}` — Render reports from latest store state

Goal: stop passing the stale pre-operation `checkouts` array to `presentCheckoutReport`.

In each of `$PACKAGE/src/commands/push/runPush.ts`, `$PACKAGE/src/commands/pull/runPull.ts`, and `$PACKAGE/src/commands/sync/runSync.ts`, replace:

```ts
presentCheckoutReport(ctx.config, checkouts);
```

with a lookup of the current store objects for the same targeted checkouts:

```ts
presentCheckoutReport(
  ctx.config,
  checkouts.map(c => ctx.store.getCheckoutForLocation(c.record.location) ?? c),
);
```

- `checkouts` is still the selected set (`--all` → `ctx.store.getAllCheckouts()`, otherwise `ctx.store.getCheckoutsByPattern(options.checkouts ?? [])`), so selection semantics are preserved.
- `ctx.store.updateCheckout` stores the updated object under `checkout.record.location`; looking up by location returns the post-operation scan on success (updated in `do*` try block) and the re-scanned blocking state on failure (updated in Step 1).
- Do NOT change `$PACKAGE/src/private/present/presentCheckoutReport.ts` — it already renders `c.scan?.issues().join('; ') || '-'` from the passed `Checkout[]`.

Expected outcome: the Checkout Report prints current `states` for both successful and failed checkouts, and still prints `-` only when `scan.issues()` is genuinely empty.

### Step `{3 / 4}` — Add regression tests

Goal: prove failing checkouts display blocking states in the Checkout Report and successful checkouts display post-operation states. Use the existing vitest mocks and helpers; assert on the `console.info` table lines emitted by `presentCheckoutReport` (`vi.spyOn(console, 'info')` is already installed in the runner tests) and avoid `it.todo()`.

1. In `$PACKAGE/src/commands/push/runPush.test.ts`, add a regression test for a failing push alongside a successful one:
   - Add `clean` (`['ahead']`) and `dirty` (`['ahead', 'uncommitted']`) checkouts via `addCheckout`.
   - Configure `scanCheckoutState` and `doPushCheckout` mocks so `clean` gets a clean post-operation scan in `ctx.store` (e.g. `makeCheckoutScanFixture([])` → `issues()` empty) while `dirty` (or a rejected push) gets a blocking scan in `ctx.store` (e.g. `makeCheckoutScanFixture(['ahead', 'uncommitted'])` → `uncommitted files; 1 commit ahead`, or `['behind']` → `1 commit behind`) and `doPushCheckout` returns `null`.
   - Run `runPush(ctx, { all: true })` and assert the `console.info` report output contains the blocking state on the failing checkout's row and does NOT show `-` for that row; assert the successful checkout's row reflects its post-operation state.
2. In `$PACKAGE/src/commands/pull/runPull.test.ts`, add a regression test for a failed pull:
   - Configure `doPullCheckout` to write a blocking scan (e.g. `['behind', 'uncommitted']` → `uncommitted files; 1 commit behind`) into `ctx.store` and return `null`, with another checkout succeeding to a clean post-op scan.
   - Run `runPull(ctx, { all: true })` and assert the Checkout Report shows the blocking state for the failed checkout and the post-operation state for the successful one.
3. In `$PACKAGE/src/commands/sync/runSync.test.ts`, add or extend regression tests for failed push and failed pull:
   - Non-fast-forward push: `doPullCheckout` succeeds, `doPushCheckout` writes a `['behind']` scan (`1 commit behind`) to `ctx.store` and returns `null`; assert `doPushCheckout` was called and the Checkout Report shows `1 commit behind`, not `-`.
   - Failed pull: extend the existing "WHEN pulling a checkout fails, sync skips its push" scenario (or add a new test) so `doPullCheckout` writes a blocking scan to `ctx.store` and returns `null`; assert `doPushCheckout` is not called and the Checkout Report shows the blocking state.
   - Successful checkout: assert its row shows its post-operation scan.
4. In `$PACKAGE/src/private/commands/checkouts/doPushCheckout.test.ts`, add a real-git test for a rejected/non-fast-forward push using `makeGitBareRepo`, `makeGitRepoFromBare`, and `advanceBareRepoByOneCommit` (plus a local commit via the git helpers): assert `doPushCheckout` returns `null`, logs `pending` then `push` `failure`, and `ctx.store.getCheckoutForLocation(checkout.record.location)?.scan?.issues()` contains the blocking state (for example `1 commit behind`). Also cover a dirty checkout (`uncommitted files`) if practical with the existing helpers.
5. In `$PACKAGE/src/private/commands/checkouts/doPullCheckout.test.ts`, extend the existing "WHEN the pull fails, it returns null and logs pending and failure" test (or add a sibling) to assert `ctx.store.getCheckoutForLocation(checkout.record.location)?.scan` was refreshed by the failure path while the result is `null` and the `pending`/`failure` operations remain calls 1 and 2.

Run `npm run ci` from `$ART_WORKS` to verify lint/format, build, and all tests pass.

---

#### Commit: `fix-sync-report-states`

**Policy:** AUTONOMOUS — Agent should commit autonomously, push, and proceed to the next step.

**Message:**

```
fix(workspace-cli): Show blocking checkout states when push or pull fails.

- Re-scan and update the store on push/pull failure in doPushCheckout/doPullCheckout.
- Render Checkout Report from latest store state in runPush/runPull/runSync.
- Add regression tests for dirty, rejected push, failed pull, and successful states.
```

---

## Final Verification

**Instructions:**

- Verify that commits have been executed and pushed (or not pushed) according to the commit's policy.
- Verify that a failed push (dirty checkout and rejected/non-fast-forward), a failed pull, and successful checkouts are all covered by passing regression tests in the runner and helper suites.
- Verify that `doPushCheckout`/`doPullCheckout` still return `null` on failure and log `pending` → `failure` in order, and that `runSync` still skips push after a failed pull.
- Verify that `presentCheckoutReport` displays current block states for failing checkouts and post-operation states for successful checkouts, with `-` only for genuinely clean checkouts.
- Execute the **Verifying Completion** step as defined in the "Operating Instructions" section (`npm run ci` from `$ART_WORKS`).
- Report according to the "How to Report Back to the Delegator" instructions.
