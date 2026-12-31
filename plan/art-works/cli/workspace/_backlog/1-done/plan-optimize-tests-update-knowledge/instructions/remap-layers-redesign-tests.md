# Instructions: `remap-layers-redesign-tests`

**Plan:** `optimize-tests-update-knowledge`

**Iteration Id:** `remap-layers-redesign-tests`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/remap-layers-redesign-tests__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `remap-layers-redesign-tests`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `remap-layers-redesign-tests`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Document the operation/git/scan layers and redesign mocking boundaries: create architecture knowledge files for the `do*` operations, `private/git/`, and scan layers; redesign the test strategy so git fixtures are used only where directly testing git integration or where mocking would be more costly than fixtures; design mock patterns for groups of related tests; and add the missing tests identified by the audit. Commits: `docs(architecture): document operations layer`, `docs(architecture): document git layer and add missing tests`, `docs(architecture): document scan layer`, and `test: add missing tests and adopt mock patterns`.

## Mandatory Reading

- ::READ `$PLAN/plan.md` (Plan) — Full plan context, scope, and commit blueprints. This iteration is "Iteration: Remap Layers and Redesign Test Strategy".
- ::READ `$PLAN/plan__test-coverage-audit.md` (Attachment) — Output of Iteration 1 (`audit-test-coverage`), updated by Iteration 3 (`rewrite-run-command-tests`); source of the untested-units list and redesign decisions. This iteration depends on both.
- ::READ `$ART_WORKS/cli/workspace/knowledge/index.md` (Model) — Execution model, data model, reports. Relevant for all iterations.
- ::READ `$ART_WORKS/cli/workspace/knowledge/commands.md` (Model) — Command surface, BDD, edge cases. Updated by Iteration 2; commands map to operations here. If that path does not exist, the file currently lives at `$PACKAGE/knowledge/design/commands.md`.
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

- Step 1 / 8 — Create `cli/workspace/knowledge/operations.md` documenting the `do*` operation layer
- Step 2 / 8 — Commit `remap-operations-layer`
- Step 3 / 8 — Create `cli/workspace/knowledge/git.md` documenting the `private/git/` layer, and add the missing `private/git/` tests
- Step 4 / 8 — Commit `remap-git-layer`
- Step 5 / 8 — Create `cli/workspace/knowledge/scan.md` documenting the scan layer
- Step 6 / 8 — Commit `remap-scan-layer`
- Step 7 / 8 — Redesign the test strategy and mock patterns, add the remaining missing tests, and update the audit attachment with redesign decisions
- Step 8 / 8 — Commit `redesign-test-strategy`

## Steps

### Step `1 / 8` — Create `cli/workspace/knowledge/operations.md`

Goal: Create `$ART_WORKS/cli/workspace/knowledge/operations.md`:

- Document the `do*` operation layer: logic, gates, side effects (store updates, logging), error handling.
- List each `do*` function, its guards, and what it delegates to.
- Map operations to commands (which command calls which operation).

Read the `do*` implementations under `$PACKAGE/src` (and their callers in `$PACKAGE/src/commands/`) before documenting; describe the code as it is, not as intended.

Expected outcome: `operations.md` exists, lists every `do*` function with its guards/delegations, and maps operations to commands.

### Step `2 / 8` — Commit

---

#### Commit: `remap-operations-layer`

**Repository / Checkout / Branch:** Art Works / `$ART_WORKS` / `main`

**Policy:** AUTONOMOUS — Agent should commit autonomously, push, and proceed to the next step.

**Message:**

```text
docs(architecture): document operations layer
```

---

### Step `3 / 8` — Create `cli/workspace/knowledge/git.md` and add the missing `private/git/` tests

Goal: Create `$ART_WORKS/cli/workspace/knowledge/git.md`:

- Document the `private/git/` layer: pure git wrappers, signatures, error handling.
- List each helper, what it wraps, and what it returns.
- Note which helpers take `Checkout` vs primitives (post-refactor).

Then add the missing tests from the audit for the git layer (verify each file first; if a test file already exists, extend/verify it instead of overwriting it):

- `private/git/cloneCheckout.test.ts`
- `private/git/getRemoteUrl.test.ts`
- `private/git/pushCheckout.test.ts`
- `private/git/remoteFetch.test.ts`

Expected outcome: `git.md` exists documenting every `private/git/` helper, and each named test file exists covering its helper (git fixtures allowed here — this is direct git integration testing).

### Step `4 / 8` — Commit

---

#### Commit: `remap-git-layer`

**Repository / Checkout / Branch:** Art Works / `$ART_WORKS` / `main`

**Policy:** AUTONOMOUS — Agent should commit autonomously, push, and proceed to the next step.

**Message:**

```text
docs(architecture): document git layer and add missing tests
```

---

### Step `5 / 8` — Create `cli/workspace/knowledge/scan.md`

Goal: Create `$ART_WORKS/cli/workspace/knowledge/scan.md`:

- Document the scan layer: `scanCheckoutState`, `scanWorkspaceCheckout`, `scanAllCheckoutsStates`.
- What they scan, what states they produce, how they use `remoteFetch`.
- Note performance implications (fetching on every scan).

Expected outcome: `scan.md` exists documenting what each scan function scans, the states it produces, its `remoteFetch` use, and the performance implications.

### Step `6 / 8` — Commit

---

#### Commit: `remap-scan-layer`

**Repository / Checkout / Branch:** Art Works / `$ART_WORKS` / `main`

**Policy:** AUTONOMOUS — Agent should commit autonomously, push, and proceed to the next step.

**Message:**

```text
docs(architecture): document scan layer
```

---

### Step `7 / 8` — Redesign test strategy, add remaining missing tests, update audit attachment

Goal: Redesign the test strategy and adopt the mock patterns (document the strategy where the knowledge files live, e.g. in `knowledge/index.md` or the new layer files, and record the decisions in the audit attachment):

- **Git fixtures allowed when:**
  1. Directly testing git integration (e.g., `getBehindAheadCount`, `hasRemote`).
  2. Mocking would require >20 lines of `vi.mock`/`vi.spyOn` setup + cleanup.
- **Mocking preferred when:**
  1. Testing a layer above git (e.g., `doPullCheckout` should mock `pullCheckout`, not create a bare repo).
  2. The same fixture setup repeats across >3 tests.
- **Mock patterns to design:**
  - `mockGitRepo(dir)` — returns a `SimpleGit` mock with common methods spied.
  - `mockCheckout(overrides)` — minimal `Checkout` object factory for tests.
  - `mockWorkspaceContext()` — minimal context with stubbed store and log.

Add the remaining missing tests from the audit (verify first; do not overwrite existing tests):

- `private/repositories/*` (if deemed valuable — flag as low priority if too complex).

Also address the audit's performance flags that belong to the redesign, including the vitest timeout configuration for git-heavy tests recorded in Iteration 1 (apply `testTimeout`/hook timeout if the audit evidence supports it).

Update `$PLAN/plan__test-coverage-audit.md` with redesign decisions and mock patterns adopted.

Note: the attachment lives in the planning checkout. The blueprint commit in Step 8 covers the `$PACKAGE` changes in `$ART_WORKS`; include the attachment path in your report so the delegator can commit the attachment in its own repository.

Expected outcome: the git-fixture/mock rules and the three mock patterns are documented and adopted where applicable, remaining missing tests are added (or explicitly flagged low priority with reasoning in the report), and the audit attachment records the redesign decisions.

### Step `8 / 8` — Commit

---

#### Commit: `redesign-test-strategy`

**Repository / Checkout / Branch:** Art Works / `$ART_WORKS` / `main`

**Policy:** AUTONOMOUS — Agent should commit autonomously, push, and proceed to the next step.

**Message:**

```text
test: add missing tests and adopt mock patterns
```

---

## Final Verification

**Instructions:**

- Verify that commits have been executed and pushed (or not pushed) according to the commit's policy (all four commits: `remap-operations-layer`, `remap-git-layer`, `remap-scan-layer`, `redesign-test-strategy`).
- Verify that `cli/workspace/knowledge/operations.md`, `cli/workspace/knowledge/git.md`, and `cli/workspace/knowledge/scan.md` exist and document the `do*`, `private/git/`, and scan layers respectively, including the command→operation mapping, Checkout-vs-primitive notes, `remoteFetch` use, and scan performance implications.
- Verify that the missing tests named in Steps 3 and 7 exist (or, for `private/repositories/*` only, are explicitly flagged low priority in the report/audit attachment), and that no `it.todo()` tests remain.
- Verify that `$PLAN/plan__test-coverage-audit.md` records the redesign decisions and mock patterns adopted.
- Execute the **Verifying Completion** step as defined in the "Operating Instructions" section (from `$PACKAGE`: `npm run lint:fix`, `npm run lint`, `npm run build`, `npm run test`). All steps MUST pass.
- Report according to the "How to Report Back to the Delegator" instructions.
