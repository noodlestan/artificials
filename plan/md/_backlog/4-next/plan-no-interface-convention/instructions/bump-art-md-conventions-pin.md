# Instructions: `bump-art-md-conventions-pin`

**Plan:** `no-interface-convention`

**Iteration Id:** `bump-art-md-conventions-pin`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/bump-art-md-conventions-pin__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `bump-art-md-conventions-pin`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable     | Resolved Path                                                                           | Purpose                         |
| ------------ | --------------------------------------------------------------------------------------- | ------------------------------- |
| `$WORKSPACE` | Current working directory                                                               | Workspace root directory.       |
| `$ART_MD`    | `$WORKSPACE/checkouts/art-md`                                                           | Art MD monorepo checkout.       |
| `$PLAN`      | `$WORKSPACE/checkouts/artificials/plan/md/_backlog/4-next/plan-no-interface-convention` | This plan and its instructions. |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `bump-art-md-conventions-pin`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Update the Art MD root development dependency pin from `@noodlestan/conventions-typescript@0.2.0` to `0.3.0` after the conventions release has been published, sync the lockfile, and commit both files using the repository's existing pin-bump pattern.

## Mandatory Reading

- Guide: `$WORKSPACE/_guide.md` — workspace operations and commit conventions.
- Guide: `$ART_MD/_guide.md` — Art MD setup and verification.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Plan: `$PLAN/plan.md` — Evidence, Findings, Decisions, and iteration scope.
- Source: `$ART_MD/package.json` — root devDependency pin.
- Source: `$ART_MD/_guide.md` — conventions references point at `./node_modules/@noodlestan/conventions-typescript/art/index.md`.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

Run from `$ART_MD/`:

```bash
npm ci # to install dependencies.
```

### Writing Commit Message

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the message following the rules defined there. Bullet points must be consecutive, with no blank lines between them.

### Verifying Step

From `$ART_MD/`:

```bash
npm ls @noodlestan/conventions-typescript
npm run ci
npm run peer:check
```

### Verifying Completion

From `$ART_MD/`:

```bash
npm run ci
npm run peer:check
```

---

## Changes

Bump only the Art MD root devDependency pin for `@noodlestan/conventions-typescript` from `0.2.0` to `0.3.0`, sync `package-lock.json`, and commit both files. Do not change any `libs/*/package.json`; the libraries do not pin conventions.

## Steps

Run commands from `$ART_MD/` unless stated otherwise.

### Step `1 / 5` — Confirm the new conventions version is published

Run:

```bash
npm view @noodlestan/conventions-typescript@0.3.0 version
```

Expected: prints `0.3.0`. If it fails with 404, STOP and REPORT A BLOCKER: the conventions publish pause has not cleared. Do not edit the pin against an unpublished version.

### Step `2 / 5` — Bump the root devDependency

In `$ART_MD/package.json`, under `"devDependencies"`, change:

```json
"@noodlestan/conventions-typescript": "0.2.0",
```

to:

```json
"@noodlestan/conventions-typescript": "0.3.0",
```

Make no other manifest changes.

### Step `3 / 5` — Sync the lockfile

Run from `$ART_MD/`:

```bash
npm install
```

Verify:

```bash
npm ls @noodlestan/conventions-typescript
git diff -- package.json package-lock.json --stat
```

Expected: `@noodlestan/conventions-typescript@0.3.0` resolved; diff limited to the root pin and the matching lockfile entries.

### Step `4 / 5` — Commit the pin bump

Stage ONLY:

- `$ART_MD/package.json`
- `$ART_MD/package-lock.json`

Create the commit:

```bash
git -C $ART_MD commit \
  --only package.json package-lock.json \
  -m "records(art-md): Bump conventions-typescript devDependency."
```

Verify:

```bash
git -C $ART_MD show --stat --oneline HEAD
```

Expected: exactly `package.json` and `package-lock.json` changed.

### Step `5 / 5` — Verify Art MD after the bump

Run from `$ART_MD/`:

```bash
node -p "require('./node_modules/@noodlestan/conventions-typescript/package.json').version"
npm run ci
npm run peer:check
git status --short
```

Expected: version `0.3.0`; `npm run ci` and `npm run peer:check` pass; no uncommitted changes from this iteration.

## Final Verification

- Verify that the `bump-art-md-conventions-pin` commit was executed and NOT pushed according to its `NOPUSH` policy.
- Verify `$ART_MD/package.json` has `"@noodlestan/conventions-typescript": "0.3.0"` and no `libs/*/package.json` was changed.
- Verify `$ART_MD/package-lock.json` is synced to `0.3.0`.
- Verify `npm run ci` and `npm run peer:check` pass from `$ART_MD/`.
- Report according to the "How to Report Back to the Delegator" instructions.
