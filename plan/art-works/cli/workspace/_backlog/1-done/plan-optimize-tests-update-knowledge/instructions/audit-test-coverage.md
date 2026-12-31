# Instructions: `audit-test-coverage`

**Plan:** `optimize-tests-update-knowledge`

**Iteration Id:** `audit-test-coverage`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/audit-test-coverage__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `audit-test-coverage`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable              | Resolved Path                                                                                                        | Purpose                                     |
| --------------------- | -------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `$WORKSPACE`          | Current working directory                                                                                            | Workspace root directory                    |
| `$DOMAINS`            | `$WORKSPACE/.agents/domains`                                                                                         | Domain resources directory                  |
| `$ART_WORKS`          | Provided with prompt. Example: `$WORKSPACE/checkouts/art-works`                                                      | Art Works (implementation) repository       |
| `$PACKAGE`            | `$ART_WORKS/cli/workspace`                                                                                           | Workspace CLI package to audit              |
| `$PLAN`               | `$WORKSPACE/checkouts/artificials/plan/art-works/cli/workspace/_backlog/4-next/plan-optimize-tests-update-knowledge` | This plan's directory (instructions, audit) |
| `$ART_WORKS_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/art-works`                                                                    | Art Works planning package                  |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `audit-test-coverage`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Identify overlap, gaps, and deviations in the test suite of `$PACKAGE/src`. Scan all `.test.ts` files for overlap between layers, list non-test-helper imports, list locally declared mock helpers, identify untested units, flag performance issues, and record deviations from established patterns. Produce `plan__test-coverage-audit.md` as a living attachment next to `$PLAN/plan.md`, covering per-test inventory, overlap analysis, untested units, performance flags, and pattern deviations, and commit it as `docs(tests): audit test coverage, overlap, and gaps`. The audit is descriptive, not prescriptive: leave recommendations for Iteration 4 (`remap-layers-redesign-tests`).

## Mandatory Reading

- ::READ `$PLAN/plan.md` (Plan) — Full plan context, scope, and commit blueprints. This iteration is "Iteration: Audit Test Coverage".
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

- Step 1 / 7 — Inventory every `.test.ts` file: non-test-helper imports, locally declared helpers, git fixture usage
- Step 2 / 7 — Overlap analysis between `run*`, `do*`, and `git` layers
- Step 3 / 7 — List untested units (including `private/git/`, `config/`, `private/async/`, `private/repositories/`, `private/resources/`)
- Step 4 / 7 — Performance flags (including the vitest timeout configuration for git-heavy tests)
- Step 5 / 7 — Pattern deviations (Checkout types, `scanCheckoutState` level, naming stragglers)
- Step 6 / 7 — Write `$PLAN/plan__test-coverage-audit.md`, verifying the seed data against the current tree
- Step 7 / 7 — Commit `audit-test-coverage`

## Steps

### Step `1 / 7` — Per-test inventory

Goal: For the test suite under `$PACKAGE/src` (plus `$PACKAGE/test` if it contains `.test.ts` files), record per test file:

- Files imported that are NOT test helpers (e.g., `scanCheckoutState`, `createOperationSuccess`).
- Locally declared helpers (`createSomethingMock`, `setupXyzScenario`, etc.) excluding before/after hooks and console spies.
- Git helpers used — count fixture setups per test case (each `makeGitRepo`, `makeGitBareRepo`, etc. costs ~200-500ms).

Preparatory instructions: list the test files first (e.g. `find $PACKAGE/src -name '*.test.ts'`), then read each file's imports and helper declarations. Record line counts per test file.

Expected outcome: a per-file inventory table/list in the audit attachment (Step 6) with imports, local helpers, and git fixture counts.

### Step `2 / 7` — Overlap analysis

Goal: Identify where layers duplicate each other:

- `run*` tests that also assert git state (integration overlap with `do*` layer).
- `do*` tests that repeat `git` layer assertions (e.g., asserting behind/ahead counts that `git` helpers already verify).
- Tests that verify the same behaviour through different entry points.

Expected outcome: an overlap section in the audit attachment naming the offending test files/cases and the duplicated assertions.

### Step `3 / 7` — Untested units

Goal: List source files without tests:

- Files in `private/git/` without tests: `cloneCheckout.ts`, `getRemoteUrl.ts`, `pushCheckout.ts`, `remoteFetch.ts`.
- Files in other dirs without tests (from prior scan): `config/private/normalizeRecordPaths.ts`, `private/async/runWithConcurrency.ts`, `private/repositories/*`, `private/resources/*/*`, etc.

Verify each named file against the current tree (some may have gained tests since the plan was drafted); correct the list with evidence rather than copying stale entries blindly, and note any discrepancies from the expected list.

Expected outcome: an untested-units section in the audit attachment, verified against the current tree.

### Step `4 / 7` — Performance flags

Goal: Flag expensive tests:

- Tests with >2 git fixture setups per test case.
- Tests that create full workspace contexts when a narrow unit would suffice.
- Vitest timeout configuration for git-heavy tests (5s default flakes under machine load in pre-commit CI; consider `testTimeout`/hook timeout) — folded in from the CLI backlog parking lot.

For the vitest item, inspect `$PACKAGE/vitest.config.ts` and note the current timeout settings and which git-heavy tests are nearest the limit; do not change configuration in this iteration — record the flag for Iteration 4.

Expected outcome: a performance-flags section in the audit attachment, including the vitest timeout sub-item with current config evidence.

### Step `5 / 7` — Pattern deviations

Goal: Record deviations from established patterns:

- Tests importing `Checkout` types when they should only use primitives.
- Tests using `scanCheckoutState` when the unit under test is a level above.
- Inconsistent naming (`createCheckoutMock` vs `makeCheckoutMock` — already fixed, but check for stragglers).

Expected outcome: a pattern-deviations section in the audit attachment naming each deviation found (or stating none found, with the search performed).

### Step `6 / 7` — Write the audit attachment

Goal: Create `$PLAN/plan__test-coverage-audit.md` (next to `$PLAN/plan.md`) as a living attachment covering: (1) per-test inventory, (2) overlap analysis, (3) untested units, (4) performance flags, (5) pattern deviations.

Verify the seed data against the current tree and correct it if stale:

- `pullCheckout.test.ts` is 68 lines for an 8-line function; it sets up `Checkout` mocks and calls `scanCheckoutState` before/after — integration test disguised as unit.
- `runCheckoutRun.test.ts` is 148 lines; each test creates 2 bare repos + 2 working repos + workspace context + records — ~6 git fixtures per test.
- `private/git/` has 4 untested functions.
- `private/repositories/` and `private/resources/*/` have zero tests.
- `private/commands/workspaces/scanWorkspaceCheckout.ts` has no test despite siblings having tests.

Note: Not married to any specific mock strategy — the audit should be descriptive, not prescriptive. Leave recommendations for Iteration 4.

Finalizing instructions: format the attachment with prettier; do not change any production or test code in this iteration.

Verification: confirm the attachment contains all five sections (inventory, overlap, untested units, performance flags including the vitest timeout bullet, pattern deviations) and the verified seed data.

### Step `7 / 7` — Commit

---

#### Commit: `audit-test-coverage`

**Repository / Checkout / Branch:** Art Works / `$ART_WORKS` / `main`

**Policy:** AUTONOMOUS — Agent should commit autonomously, push, and proceed to the next step.

**Message:**

```text
docs(tests): audit test coverage, overlap, and gaps
```

Note: the audit attachment lives next to `$PLAN/plan.md` in the planning checkout (`$WORKSPACE/checkouts/artificials`). Stage and commit the attachment in the repository that contains that file, using the blueprint message verbatim; if the blueprint repository (`$ART_WORKS`) does not contain the file, record the actual repository and commit hash in your report instead of committing nothing.

---

## Final Verification

**Instructions:**

- Verify that commits have been executed and pushed (or not pushed) according to the commit's policy.
- Verify that `$PLAN/plan__test-coverage-audit.md` exists and covers per-test inventory, overlap analysis, untested units, performance flags (including the vitest timeout bullet), and pattern deviations.
- Verify that no production or test code under `$PACKAGE` was changed by this iteration (git status in `$ART_WORKS` is clean apart from any pre-existing changes).
- Execute the **Verifying Completion** step as defined in the "Operating Instructions" section (from `$PACKAGE`: `npm run lint:fix`, `npm run lint`, `npm run build`, `npm run test`).
- Report according to the "How to Report Back to the Delegator" instructions.
