# Instructions: `update-command-knowledge`

**Plan:** `optimize-tests-update-knowledge`

**Iteration Id:** `update-command-knowledge`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/update-command-knowledge__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `update-command-knowledge`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `update-command-knowledge`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Sync `cli/workspace/knowledge/commands.md` with the current implementation: review all implemented commands against `commands.md`, update BDD scenarios, edge cases, and implementation status, remove stale references, and ensure `commands.md` accurately reflects the current command surface. Commit as `docs(architecture): sync commands.md with current implementation`.

## Mandatory Reading

- ::READ `$PLAN/plan.md` (Plan) — Full plan context, scope, and commit blueprints. This iteration is "Iteration: Update Command Knowledge".
- ::READ `$PLAN/plan__test-coverage-audit.md` (Attachment) — Output of Iteration 1 (`audit-test-coverage`); tells you which command scenarios are actually tested. This iteration depends on it.
- ::READ `$ART_WORKS/cli/workspace/knowledge/commands.md` (Model) — Command surface, BDD, edge cases. The file this iteration updates. If that path does not exist, the file currently lives at `$PACKAGE/knowledge/design/commands.md` — update that file and use it as the target throughout.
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

- Step 1 / 3 — Review every implemented command in `$PACKAGE/src/commands/` against `commands.md`
- Step 2 / 3 — Update `knowledge/commands.md`: Implementation Status, BDD scenarios, edge cases, tested/untested flags, remove stale TODO content
- Step 3 / 3 — Commit `update-command-knowledge`

## Steps

### Step `1 / 3` — Review implemented commands against `commands.md`

Goal: Establish the current command surface from the implementation before editing knowledge. Read the command handlers under `$PACKAGE/src/commands/*/` and compare each against its section in `$ART_WORKS/cli/workspace/knowledge/commands.md` (current location: `$PACKAGE/knowledge/design/commands.md` if the planned path does not exist). Use `$PLAN/plan__test-coverage-audit.md` to know which command scenarios are actually tested.

Expected outcome: a working list of discrepancies — missing scenarios, stale statuses, outdated edge cases, stubbed/TODO content since implemented — to apply in Step 2.

### Step `2 / 3` — Update `knowledge/commands.md`

Goal: In `$ART_WORKS/cli/workspace/knowledge/commands.md` (or `$PACKAGE/knowledge/design/commands.md` if that is where the file currently lives):

1. Update **Implementation Status** section to reflect current state.
2. Review each command's BDD — add missing scenarios discovered during testing (e.g., `checkouts run` inner flags after `--`).
3. Update edge cases to match actual implementation (e.g., `push` tries pull first if behind).
4. Verify all described behaviour is tested or flagged as untested (cross-check against `$PLAN/plan__test-coverage-audit.md`).
5. Remove any stubbed/TODO content that has since been implemented.

Finalizing instructions: change documentation only — do not modify production or test code in this iteration. Format the edited file with prettier (via `npm run lint:fix` in `$PACKAGE` during verification).

Verification: re-read the edited sections and confirm each command's status, BDD, and edge cases match the implementation read in Step 1, with untested behaviour explicitly flagged.

### Step `3 / 3` — Commit

---

#### Commit: `update-command-knowledge`

**Repository / Checkout / Branch:** Art Works / `$ART_WORKS` / `main`

**Policy:** AUTONOMOUS — Agent should commit autonomously, push, and proceed to the next step.

**Message:**

```text
docs(architecture): sync commands.md with current implementation
```

---

## Final Verification

**Instructions:**

- Verify that commits have been executed and pushed (or not pushed) according to the commit's policy.
- Verify that `commands.md` (at `$ART_WORKS/cli/workspace/knowledge/commands.md`, or `$PACKAGE/knowledge/design/commands.md` if that is its current location) has an up-to-date Implementation Status section, BDD scenarios including `checkouts run` inner flags after `--`, edge cases matching the implementation (e.g., `push` tries pull first if behind), tested/untested flags for described behaviour, and no stale stubbed/TODO content.
- Verify that no production or test code under `$PACKAGE/src` was changed by this iteration.
- Execute the **Verifying Completion** step as defined in the "Operating Instructions" section (from `$PACKAGE`: `npm run lint:fix`, `npm run lint`, `npm run build`, `npm run test`).
- Report according to the "How to Report Back to the Delegator" instructions.
