# Plan: Fix Sync Report States

**ID:** `fix-sync-report-states`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Fix `push`, `pull`, and `sync` showing `-` (no issues) in the Checkout Report for checkouts that could not be pushed or pulled.

**Description:** Capture the reported bug where a checkout that fails to push (dirty, non-fast-forward, rejected) or fails to pull still appears clean in the Checkout Report because the failing `do*` helper returns `null` and the report reuses the pre-operation `scan`. Draft plan in `4-next`, to be planned and fixed before other CLI work.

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

Fix the Checkout Report in `push`, `pull`, and `sync` so checkouts whose push or pull failed show their current state and failure instead of `-`; scope is the CLI implementation package and its planning artefacts in `$ART_WORKS_PLANNING/cli/workspace`.

## Scope

`push`, `pull`, and `sync` command runners and `doPushCheckout` / `doPullCheckout` in `$PACKAGE/src`, plus their unit tests; report state must reflect the post-operation scan when an operation fails.

### (Scope) Package: Art Workspace Cli

**Record:** `$PACKAGE/_records/package.art`

**Role:** — Changes required.

**Partial:**

- `owner` — Project: Art Works
- `path` — `cli/workspace`
- `canonicalName` — `@art-works/workspace-cli`

**Changes:**

— Re-scan checkouts after a failed push/pull so the Checkout Report shows the blocking issue; ensure `sync` reports the state after the pull/push sequence.
— Add regression tests covering a dirty checkout, a rejected/non-fast-forward push, and a failed pull.

**Operations:**

— Run `npm run ci` from `$ART_WORKS` after the fix.

**Dependencies:**

- None.

## Execution Context

Execution occurs from `$WORKSPACE/`; implementation work happens in `$PACKAGE` and planning work in `$ART_WORKS_PLANNING/cli/workspace/_backlog/4-next/plan-fix-sync-report-states/`.

## Upstream Work

- Milestone: Art Work CLi One – `$ART_WORKS_PLANNING/cli/workspace/_roadmap/3-now/milestone-art-work-cli-one/milestone.md`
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

| Iteration / Instructions | Status  |
| ------------------------ | ------- |
| (plan iterations)        | `DRAFT` |

### Bug: `push`/`pull`/`sync` report `-` (no issues) when an operation fails

**Bug.id:** `sync-report-stale-on-failure`

**Description:** When `push`, `pull`, or `sync` cannot push or pull a checkout (for example dirty checkout or non-fast-forward rejection), the Checkout Report shows no issues (`-`) for that checkout instead of its current state.

**Scenario:** In a workspace with checkouts, run `push --all`, `pull --all`, or `sync --all` where at least one checkout cannot be pushed (dirty or non-fast-forward) or cannot be pulled.

**Expected:** The Checkout Report shows the checkout's current issues (for example `uncommitted files`, `N commits ahead`, `N commits behind`) for every checkout whose operation failed, alongside the failure operation in the Operations Report.

**Happened:** The Checkout Report prints `-` in the `states` column for the failing checkout. The Operations Report records the failure operation, but the checkout row does not reflect why it could not be synchronised.

**Root Cause (preliminary):** In `src/commands/push/runPush.ts`, `runPull.ts`, and `runSync.ts`, each checkout is passed to `presentCheckoutReport(ctx.config, checkouts)` from the array captured before the operations. On success, `doPushCheckout` / `doPullCheckout` return the re-scanned `Checkout` and call `ctx.store.updateCheckout(updated)`, but the local `checkouts` array still holds the pre-operation object; on failure the `do*` helper logs `createOperationFailure(...)` and returns `null`, leaving no updated scan at all. Consequently the report displays the stale pre-operation `scan` (often `-`) for failed checkouts and for checkouts whose state changed during the command.

**Test:** Add regression tests for `runPush`, `runPull`, and `runSync` asserting that a checkout whose push/pull fails appears with its blocking state (e.g. `uncommitted files`, `1 commit ahead`) in the Checkout Report, and that successful checkouts report their post-operation state.

**Follow Ups:** Consider whether `presentCheckoutReport` should read from `ctx.store.getAllCheckouts()` (or the updated by-location map) rather than a pre-command array, so all reports always render the latest scanned state.

---

## Work

### Next

Plan the fix iteration, write its instructions, and execute before other CLI work.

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

- Feature work on command naming, `repo`/`repos` restructure, or global/ad-hoc usage — those belong to upcoming milestones.

### Evidence

- User report (2027-01-01): running `push`/`pull`/`sync` when some repos cannot be pushed/pulled (dirty or non-fast-forward) shows "no issues" on every checkout in the report.
- Source inspection: `runPush.ts`, `runPull.ts`, `runSync.ts` pass the pre-operation `checkouts` array to `presentCheckoutReport`; `doPushCheckout`/`doPullCheckout` update `ctx.store` only on success and log a failure operation with `null` on error.

### Findings

- `presentCheckoutReport` renders `c.scan?.issues().join('; ') || '-'` from the passed `Checkout[]`, not from `ctx.store`.
- `scanCheckoutState(ctx, checkout, true)` is called before the operation; on failure there is no re-scan, so the report reflects the pre-operation state, which can be `-` when the checkout was clean/ahead and the push was rejected for a non-fast-forward remote change.

### Decisions

- Plan the fix as the first item of `4-next` before starting any new feature plans.

### Knowledge to Update

- None yet.

### Follow Ups

- None.

### Feedback

- None.
