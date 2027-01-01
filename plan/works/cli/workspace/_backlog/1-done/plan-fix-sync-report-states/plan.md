# Plan: Fix Sync Report States

**ID:** `fix-sync-report-states`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Fix `push`, `pull`, and `sync` showing `-` (no issues) in the Checkout Report for checkouts that could not be pushed or pulled.

**Description:** When a checkout fails to push (dirty, non-fast-forward, rejected) or fails to pull, the `do*` helper logs `createOperationFailure(...)` and returns `null` without updating `ctx.store`, while the command runners render the pre-operation `checkouts` array; the Checkout Report therefore prints stale `-` states. Re-scan failed checkouts into the store and render reports from the latest store state, with regression tests.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable              | Resolved Path                                 | Purpose                                                  |
| --------------------- | --------------------------------------------- | -------------------------------------------------------- |
| `$WORKSPACE`          | Current working directory                     | Workspace root directory                                 |
| `$DOMAINS`            | `$WORKSPACE/.agents/domains`                  | Domain resources directory                               |
| `$ART_WORKS`          | `$WORKSPACE/checkouts/art-works`              | Art Works implementation repository                      |
| `$PACKAGE`            | `$ART_WORKS/cli/workspace`                    | Art Workspace Cli package                                |
| `$ART_WORKS_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/works` | Art Works planning package in the Artificials repository |

## Summary

Fix the Checkout Report in `push`, `pull`, and `sync` so checkouts whose push or pull failed show their current blocking state instead of `-`, while successful checkouts show their post-operation state; scope is `$PACKAGE` and its planning artefacts in `$ART_WORKS_PLANNING/cli/workspace`, upstreamed by `standalone-art-workspace-cli`.

## Scope

`push`, `pull`, and `sync` command runners and `doPushCheckout` / `doPullCheckout` in `$PACKAGE/src`, plus their unit tests; report state must reflect the latest scanned state after the pull/push sequence, including failures.

### (Scope) Package: Art Workspace Cli

**Record:** `$PACKAGE/_records/package.art`

**Role:** — Changes required.

**Partial:**

- `owner` — Project: Art Works
- `path` — `cli/workspace`
- `canonicalName` — `@art-works/workspace-cli`

**Changes:**

- Re-scan and update `ctx.store` after a failed push/pull so the Checkout Report shows the blocking issue.
- Render the Checkout Report from the latest store state for targeted checkouts in `runPush`, `runPull`, and `runSync`.
- Add regression tests covering a dirty checkout, a rejected/non-fast-forward push, a failed pull, and successful post-operation states.

**Operations:**

- Run `npm run ci` from `$ART_WORKS` after the fix.

**Dependencies:**

- None.

## Execution Context

Execution occurs from `$WORKSPACE/`; implementation work happens in `$PACKAGE` and planning work in `$ART_WORKS_PLANNING/cli/workspace/_backlog/1-done/plan-fix-sync-report-states/`.

## Upstream Work

- Milestone: Standalone Art Workspace Cli – `$ART_WORKS_PLANNING/cli/workspace/_roadmap/3-now/milestone-standalone-art-workspace-cli/milestone.md`
- Parking Lot: Art Workspace Cli Backlog – `$ART_WORKS_PLANNING/cli/workspace/_backlog/_parking-lot.md`

## Required Skills

- `write-plan` – `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` – `$WORKSPACE/.agents/skills/render-template/SKILL.md`

## Domains

- Plans – `$DOMAINS/plans/index.md`
- Work – `$DOMAINS/work/index.md`

## Resource Kinds in Scope

- Package – `$DOMAINS/packages/structures/package.art`

## Workflows

- Planning Work – `$DOMAINS/work/workflows/planning-work/workflow.art`
- Executing Work – `$DOMAINS/work/workflows/executing-work/workflow.art`

## Knowledge

- Guide: Noodlestan Workspace – `$WORKSPACE/_guide.md`
- Guide: Art Works – `$ART_WORKS/_guide.md`
- Conventions: Writing Commit Message – `$WORKSPACE/knowledge/conventions/writing-commit-message.art`

---

## Items:

| Iteration / Instructions                                                     | Status |
| ---------------------------------------------------------------------------- | ------ |
| Iteration: Fix Sync Report States `./instructions/fix-sync-report-states.md` | `DONE` |

### Iteration: Fix Sync Report States

**Id:** `fix-sync-report-states`

**Status:** `DONE`

**Purpose:** Make `push`, `pull`, and `sync` render the latest scanned state for every targeted checkout, including failed operations, in the Checkout Report.

**Description:** Re-scan failed checkouts into `ctx.store` in `doPushCheckout`/`doPullCheckout` while keeping their `null` return and operation-failure logging, and resolve the targeted checkouts from `ctx.store` before calling `presentCheckoutReport` in `runPush`/`runPull`/`runSync`; add regression tests for dirty checkouts, rejected/non-fast-forward pushes, failed pulls, and successful post-operation states.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/fix-sync-report-states.md`

**Changes:**

- In `doPushCheckout` and `doPullCheckout` catch blocks, after logging `createOperationFailure(pending, error)`, re-scan the checkout with `scanCheckoutState(ctx, checkout, true)` and call `ctx.store.updateCheckout(...)`, then return `null` (keep `null` contract and operation log order).
- In `runPush`, `runPull`, and `runSync`, pass the latest store objects for the targeted checkouts (looked up by `record.location`) to `presentCheckoutReport` instead of the pre-operation `checkouts` array.
- Add regression tests in `runPush.test.ts`, `runPull.test.ts`, `runSync.test.ts`, `doPushCheckout.test.ts`, and `doPullCheckout.test.ts` asserting that failing checkouts display their blocking state (`uncommitted files`, `1 commit behind`, etc.) in the Checkout Report and successful checkouts display their post-operation state.
- Verify `npm run ci` from `$ART_WORKS`.

**Dependencies:**

- None.

#### Commits:

| ID                       | Repository / Checkout / Branch    | Policy       | Hash      | Status      |
| ------------------------ | --------------------------------- | ------------ | --------- | ----------- |
| `fix-sync-report-states` | Art Works / `$ART_WORKS` / `main` | `AUTONOMOUS` | `fb6293e` | `COMMITTED` |

##### Commit: `fix-sync-report-states`

**Repository:** Art Works

**Message:**

```
fix(workspace-cli): Show blocking checkout states when push or pull fails.

- Re-scan and update the store on push/pull failure in doPushCheckout/doPullCheckout.
- Render Checkout Report from latest store state in runPush/runPull/runSync.
- Add regression tests for dirty, rejected push, failed pull, and successful states.
```

---

## Work

### Next

Plan complete. Follow-ups in the Coordination section cover whether `presentCheckoutReport` should read from the store directly.

### Blockers

- None.

---

## Operating Instructions

| Operation              | Source                                                        | Origin | Overrides | Workflow       | Purpose                                                      |
| ---------------------- | ------------------------------------------------------------- | ------ | --------- | -------------- | ------------------------------------------------------------ |
| Setting Up             | `$WORKSPACE/_guide.md`                                        |        |           | Executing Work | Prepare the execution environment.                           |
| Writing Commit Message | `$WORKSPACE/knowledge/conventions/writing-commit-message.art` |        |           | Planning Work  | Write standardized message according to context conventions. |
| Verifying Completion   | `$ART_WORKS/_guide.md`                                        |        |           | Executing Work | Confirm the work item satisfies its intended outcome.        |

::READ `$WORKSPACE/knowledge/conventions/writing-commit-message.art` — Commit message conventions.

---

## Coordination

### Not In Scope

- **Command restructure and naming** — `repos`/`checkouts`/`checkout` command groups and `repo`/`clone` changes belong to upcoming milestone phases.
- **Report format changes** — `presentCheckoutReport` keeps its signature, columns, and `states` formatting.

### Evidence

- **User report (2027-01-01)** — running `push`/`pull`/`sync` when some repos cannot be pushed/pulled (dirty or non-fast-forward) prints "no issues" on every checkout in the Checkout Report.
- **Source inspection** — `runPush.ts`, `runPull.ts`, and `runSync.ts` pass the pre-operation `checkouts` array to `presentCheckoutReport`; `doPushCheckout`/`doPullCheckout` update `ctx.store` only on success and log a failure operation with `null` on error.

### Findings

- **Pre-operation array rendered** — `presentCheckoutReport` renders `c.scan?.issues().join('; ') || '-'` from the passed `Checkout[]`, not from `ctx.store`.
- **No re-scan on failure** — `scanCheckoutState(ctx, checkout, true)` runs before the operation; on failure there is no re-scan, so a checkout whose pre-op scan is clean/ahead can show `-` despite a rejected push.

### Decisions

- **Fix before feature work** — plan and execute this correctness fix as the first item of `standalone-art-workspace-cli` Phase 1 before new CLI features.
- **Keep `null` failure contract** — `doPushCheckout`/`doPullCheckout` continue to return `null` on failure so `runSync` skips the push after a failed pull; failing checkouts refresh `ctx.store` in their catch blocks.

### Knowledge to Update

- None.

### Follow Ups

- **Report source refactor** — consider whether `presentCheckoutReport` should read from `ctx.store.getAllCheckouts()` (or an updated by-location map) so all reports always render the latest scanned state.

### Feedback

- None.
