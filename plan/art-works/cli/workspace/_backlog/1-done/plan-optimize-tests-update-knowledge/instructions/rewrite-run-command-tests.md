# Instructions: `rewrite-run-command-tests`

**Plan:** `optimize-tests-update-knowledge`

**Iteration Id:** `rewrite-run-command-tests`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/rewrite-run-command-tests__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `rewrite-run-command-tests`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable              | Resolved Path                                                                                                        | Purpose                                  |
| --------------------- | -------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| `$WORKSPACE`          | Current working directory                                                                                            | Workspace root directory                 |
| `$DOMAINS`            | `$WORKSPACE/.agents/domains`                                                                                         | Domain resources directory               |
| `$ART_WORKS`          | Provided with prompt. Example: `$WORKSPACE/checkouts/art-works`                                                      | Art Works (implementation) repository    |
| `$PACKAGE`            | `$ART_WORKS/cli/workspace`                                                                                           | Workspace CLI package to modify          |
| `$PLAN`               | `$WORKSPACE/checkouts/artificials/plan/art-works/cli/workspace/_backlog/4-next/plan-optimize-tests-update-knowledge` | This plan's directory (audit attachment) |
| `$ART_WORKS_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/art-works`                                                                    | Art Works planning package               |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `rewrite-run-command-tests`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Simplify `run*` command tests to focused orchestration tests: rewrite `runCheckoutRun.test.ts` and other `run*` command tests to validate orchestration only — argument parsing, checkout matching, iteration, delegating to `do*` ops, and reporting — mocking the `do*` layer and git state with no git fixtures. Update the audit attachment with a before/after comparison and commit as `test(commands): rewrite run tests as focused orchestration tests`.

## Mandatory Reading

- ::READ `$PLAN/plan.md` (Plan) — Full plan context, scope, and commit blueprints. This iteration is "Iteration: Rewrite Run Command Tests".
- ::READ `$PLAN/plan__test-coverage-audit.md` (Attachment) — Output of Iteration 1 (`audit-test-coverage`); tells you the current state of the run tests. This iteration depends on it.
- ::READ `$ART_WORKS/cli/workspace/knowledge/index.md` (Model) — Execution model, data model, reports. Relevant for all iterations.
- ::READ `$ART_WORKS/_guide.md` (Guide) — Origin of the Verifying Completion operating instructions.
- ::READ `$WORKSPACE/_guide.md` (Guide) — Origin of the Setting Up and Writing Commit Message operating instructions.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Purpose:** Prepare the execution environment. Operation of Workflow: Executing Work, defined in `$DOMAINS/work/workflows/executing-work/ops/setting-up.art`.

**Instructions:** (From `$WORKSPACE/_guide.md`)

Run from the `$WORKSPACE` root:

```bash
npm ci # to install dependencies.
npm run ci # to verify build is green before starting
```

### Writing Commit Message

**Purpose:** Write standardized message according to context conventions. Operation of Workflow: Planning Work, defined in `$DOMAINS/work/workflows/planning-work/ops/writing-commit-message.art`.

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

2. Write the commit message following: the rules defined there.

### Verifying Completion

**Purpose:** Confirms that the work item has been completed and satisfies its intended outcome. Operation of Workflow: Executing Work, defined in `$DOMAINS/work/workflows/executing-work/ops/verifying-completion.art`.

**Instructions:** (From `$ART_WORKS/_guide.md`)

Run from the package directory (`$PACKAGE`):

```bash
npm run lint:fix # to fix formatting issues automatically
npm run lint # to report other issues (prettier, eslint, tsc --noEmit)
npm run build
npm run test
```

All steps MUST pass. No `it.todo()` tests may remain.

---

## Changes

- Step 1 / 5 — Baseline the current `run*` tests (line counts, git fixture setups per test)
- Step 2 / 5 — Rewrite `commands/checkouts/runCheckoutRun.test.ts` as a mocked orchestration test (no git fixtures)
- Step 3 / 5 — Verify the other `run*` tests (`runPull`, `runPush`, `runSanity`, `runSync`) and simplify only where the audit shows fixture-heavy orchestration
- Step 4 / 5 — Update `$PLAN/plan__test-coverage-audit.md` with the before/after comparison and fixture eliminations
- Step 5 / 5 — Commit `rewrite-run-command-tests`

## Steps

### Step `1 / 5` — Baseline the current `run*` tests

Goal: Record the before-state from `$PLAN/plan__test-coverage-audit.md` and the current files: line counts and git fixture setups (`makeGitRepo`, `makeGitBareRepo`, workspace contexts) per test case for each file to rewrite in Step 3. Seed expectation: `runCheckoutRun.test.ts` is 148 lines with ~6 git fixtures per test (2 bare repos + 2 working repos + workspace context + records) — verify and correct against the current tree.

Expected outcome: baseline numbers to quote in Step 4's before/after comparison.

### Step `2 / 5` — Rewrite `runCheckoutRun.test.ts`

Goal: In `$ART_WORKS/cli/workspace/src/commands/checkouts/runCheckoutRun.test.ts`, rewrite the tests to validate orchestration only, with no git fixtures.

**Test cases to cover** (no git fixtures):

- Validates arguments (e.g., `-c` or `--all` required).
- Runs "on" matching checkouts with "param" (command string).
- Reports success/failure per checkout.
- Happy path: command runs, operation logged as success.
- Unhappy path: no matching checkouts → warning, no operation.
- Unhappy path: checkout not cloned → failure operation logged.
- Unhappy path: command exits non-zero → failure operation logged.

**Mock strategy:**

- Mock `doPullCheckout`, `doPushCheckout`, `runCheckoutsRun` internals, etc. using `vi.fn()`.
- Provide a pre-built `Checkout[]` array to the run function — no `scanCheckoutState`, no `makeGitRepo`, no `makeCommandContextMock` with full workspace setup.
- Use minimal `Checkout` objects created inline (not via `makeCheckoutMock` unless necessary).

Read the handler under test (`$PACKAGE/src/commands/checkouts/`) and the `do*` operations it delegates to before mocking, so the mocks match the real delegation points. Do not change production code in this iteration unless a mock seam is missing — if so, stop and report that in your report rather than expanding scope silently.

Expected outcome: `runCheckoutRun.test.ts` reduced from 148 lines to ~60, zero git fixture setups, all cases above covered, tests passing.

### Step `3 / 5` — Verify the remaining `run*` tests

Goal: Check each of the following `run*` command tests under `$ART_WORKS/cli/workspace/src/commands/*/*.test.ts`; `commands/pull/runPull.test.ts`, `commands/push/runPush.test.ts`, `commands/sanity/runSanity.test.ts`, and `commands/sync/runSync.test.ts` are already migrated to new git helpers — verify each doesn't need further simplification, applying the same orchestration-only mock strategy as Step 2 only where the audit shows remaining fixture-heavy setup.

Expected outcome: each listed file is either confirmed already-focused (with the evidence noted for Step 4) or rewritten to the Step 2 standard; no file is left with git fixtures asserting orchestration.

### Step `4 / 5` — Update the audit attachment

Goal: In `$PLAN/plan__test-coverage-audit.md`, record which run tests were simplified and how many git fixtures were eliminated, with the before/after comparison from Step 1 (line counts and fixture setups per test).

Verification: confirm the attachment's run-test entries match the final test files, and that every rewritten file from Steps 2–3 is recorded.

Note: the attachment lives in the planning checkout. The blueprint commit in Step 5 covers the `$PACKAGE` test changes in `$ART_WORKS`; include the attachment path and its before/after figures in your report so the delegator can commit the attachment in its own repository.

### Step `5 / 5` — Commit

---

#### Commit: `rewrite-run-command-tests`

**Repository / Checkout / Branch:** Art Works / `$ART_WORKS` / `main`

**Policy:** AUTONOMOUS — Agent should commit autonomously, push, and proceed to the next step.

**Message:**

```text
test(commands): rewrite run tests as focused orchestration tests
```

---

## Final Verification

**Instructions:**

- Verify that commits have been executed and pushed (or not pushed) according to the commit's policy.
- Verify that `commands/checkouts/runCheckoutRun.test.ts` contains zero git fixture setups (`makeGitRepo`, `makeGitBareRepo`, full workspace contexts), covers the argument-validation, matching, reporting, happy-path, and three unhappy-path cases listed in Step 2, and is approximately 60 lines.
- Verify that `runPull`, `runPush`, `runSanity`, and `runSync` tests were each verified (and simplified where needed) per Step 3.
- Verify that `$PLAN/plan__test-coverage-audit.md` records which run tests were simplified and how many git fixtures were eliminated.
- Execute the **Verifying Completion** step as defined in the "Operating Instructions" section (from `$PACKAGE`: `npm run lint:fix`, `npm run lint`, `npm run build`, `npm run test`). All steps MUST pass; no `it.todo()` tests may remain.
- Report according to the "How to Report Back to the Delegator" instructions.
