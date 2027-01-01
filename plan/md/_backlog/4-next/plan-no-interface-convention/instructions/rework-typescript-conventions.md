# Instructions: `rework-typescript-conventions`

**Plan:** `no-interface-convention`

**Iteration Id:** `rework-typescript-conventions`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/rework-typescript-conventions__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `rework-typescript-conventions`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable          | Resolved Path                                                                           | Purpose                                 |
| ----------------- | --------------------------------------------------------------------------------------- | --------------------------------------- |
| `$WORKSPACE`      | Current working directory                                                               | Workspace root directory.               |
| `$CONVENTIONS`    | `$WORKSPACE/checkouts/conventions`                                                      | Conventions monorepo checkout.          |
| `$CONVENTIONS_TS` | `$CONVENTIONS/packages/typescript`                                                      | TypeScript conventions package to edit. |
| `$PLAN`           | `$WORKSPACE/checkouts/artificials/plan/md/_backlog/4-next/plan-no-interface-convention` | This plan and its instructions.         |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `rework-typescript-conventions`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Rework `@noodlestan/conventions-typescript` so Convention: No Interface prefers `type` declarations while explicitly allowing `interface` where declaration-merging semantics are required, and so no example under Convention: Boolean Naming contradicts that rule. This iteration changes only the convention source files; it does not bump versions, write CHANGELOG, or regenerate metadata.

## Mandatory Reading

This section lists the documentation and reference files the sub-agent needs to read before making changes.

- Guide: `$WORKSPACE/_guide.md` — workspace operations and commit conventions.
- Guide: `$CONVENTIONS/packages/typescript/_guide.md` — package layout and verification.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Convention: `$CONVENTIONS_TS/art/src/types.md` — current Convention: No Interface.
- Convention: `$CONVENTIONS_TS/art/src/explicit-code.md` — Convention: Boolean Naming examples to fix.
- Convention Index: `$CONVENTIONS_TS/art/index.md` — summary list to keep in sync.
- Plan: `$PLAN/plan.md` — Evidence, Findings, Decisions, and the exact proposed text.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$CONVENTIONS/packages/typescript/_guide.md`)

Run from `$CONVENTIONS/`:

```bash
npm ci # to install dependencies.
```

### Writing Commit Message

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the message following the rules defined there. Bullet points must be consecutive, with no blank lines between them.

### Verifying Step

From `$CONVENTIONS_TS/`:

```bash
npm run lint # prettier check
```

From `$CONVENTIONS/`:

```bash
npm run ci # lint, scripts tests, package-index check, turbo ci
npm run peer:check # Noodlestan commons conventions
```

### Verifying Completion

From `$CONVENTIONS_TS/`:

```bash
npm run lint
```

From `$CONVENTIONS/`:

```bash
npm run ci
npm run peer:check
```

---

## Changes

Update the three convention source files with the exact rule and examples below, verify, and create one commit containing only those three files. Do not edit `package.json`, `CHANGELOG.md`, metadata, or lockfiles in this iteration.

## Steps

### Step `1 / 3` — Rework Convention: No Interface in `types.md`

In `$CONVENTIONS_TS/art/src/types.md`, replace the entire `## Convention: No Interface` section (from its heading through the end of the second code fence, before `## Convention: No Nested Type Declarations`) with exactly:

````md
## Convention: No Interface

**Summary:** Prefer `type` declarations; use `interface` only where its declaration-merging semantics are required.

**Avoid:**

```ts
interface User {
  name: string;
  email: string;
}
```

**Prefer:**

```ts
type User = {
  name: string;
  email: string;
};
```

**Allowed:**

```ts
// Open registry: other modules or packages may augment this interface.
export interface BlockConstructMap {
  SectionBlock: SectionBlock;
}
```

Use `interface` only when the type must remain open to declaration merging, including module or global augmentation. Name the merge site in a comment and keep any repository convention-ignore annotation where the project requires one.
````

Do not change the convention title `No Interface`; it is referenced by existing `@conventions-ignore` annotations and documentation links.

### Step `2 / 3` — Replace `interface` examples in `explicit-code.md`

In `$CONVENTIONS_TS/art/src/explicit-code.md`, under `## Convention: Boolean Naming`, replace the **Avoid** code block with:

```ts
const isActive = true;
type Toggle = {
  readonly isVisible: boolean;
  active: () => boolean;
};
```

Replace the **Prefer** code block with:

```ts
const active = true;
type Toggle = {
  readonly visible: boolean;
  isActive: () => boolean;
};
```

Keep all surrounding prose unchanged.

### Step `3 / 3` — Update the index summary and commit

1. In `$CONVENTIONS_TS/art/index.md`, replace the No Interface line with:

   ```md
   - **No Interface** – Prefer `type` declarations; use `interface` only where its declaration-merging semantics are required.
   ```

2. Verify no `interface` remains in `$CONVENTIONS_TS/art/src/explicit-code.md` and that `$CONVENTIONS_TS/art/src/types.md` has `interface User` only under **Avoid** and `BlockConstructMap` only under **Allowed**.

3. Run from `$CONVENTIONS_TS/`:

   ```bash
   npm run lint
   ```

4. Run from `$CONVENTIONS/`:

   ```bash
   npm run ci
   npm run peer:check
   ```

5. Stage ONLY the three edited files and create the commit:

   - Stage:
     - `$CONVENTIONS_TS/art/src/types.md`
     - `$CONVENTIONS_TS/art/src/explicit-code.md`
     - `$CONVENTIONS_TS/art/index.md`
   - Commit message:

     ```text
     build(typescript): Allow interfaces where declaration merging is required.

     - Prefer type declarations; permit interface for declaration merging.
     - Replace interface examples in Boolean Naming with type literals.
     ```

   - Verify the commit's file list is exactly those three files and `git -C $CONVENTIONS status --short` has no remaining changes from this step.

## Final Verification

- Verify that the `rework-typescript-conventions` commit was executed and NOT pushed according to its `NOPUSH` policy.
- Verify `$CONVENTIONS_TS/art/src/types.md` has the reworked summary, **Avoid**/**Prefer**/**Allowed** blocks, and no version or metadata edits.
- Verify `$CONVENTIONS_TS/art/src/explicit-code.md` has no `interface` occurrences.
- Verify `$CONVENTIONS_TS/art/index.md` matches the new summary.
- Verify `$CONVENTIONS/package.json` and `$CONVENTIONS_TS/package.json` versions are unchanged in this iteration.
- Verify `npm run lint` in `$CONVENTIONS_TS/` and `npm run ci` and `npm run peer:check` in `$CONVENTIONS/` pass.
- Report according to the "How to Report Back to the Delegator" instructions.
