# Instructions: `fix-stale-context-links`

**Plan:** `extraction-corrections`

**Iteration Id:** `fix-stale-context-links`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/fix-stale-context-links__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `fix-stale-context-links`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable           | Resolved Path                                                  | Purpose                                          |
| ------------------ | -------------------------------------------------------------- | ------------------------------------------------ |
| `$WORKSPACE`       | Current working directory                                      | Workspace root directory.                        |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md`                                  | Art MD monorepo checkout where changes are made. |
| `$ART_MD_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/md`                     | Planning package holding this plan.              |
| `$PLAN`            | `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections` | This plan and its instructions.                  |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `fix-stale-context-links`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Every `{@link @art-md/primitives:context#…}` token in `@art-md/parser` source points at the qualified module `parser/context` (`@art-md/primitives:parser/context#…`), so the public `parse` description's `ParseContext` link resolves and no stale `:context#` target remains in `libs/*/src`.

## Mandatory Reading

This section lists the documentation and reference files the sub-agent needs to read before making changes.

- Guide: `$WORKSPACE/_guide.md` — Setting Up, Writing Commit Message, Verifying Completion.
- Guide: `$ART_MD/_guide.md` — Setting Up, Verifying Step, Verifying Completion.
- Conventions: TypeScript — `$ART_MD/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Plan: `$PLAN/plan.md` — Evidence, Decisions, and this iteration.
- Source: `$ART_MD/libs/parser/src/parse/parse.ts` — the two public occurrences (lines 12 and 31).
- Source: `$ART_MD/libs/parser/src/private/createDocumentVisitContext.ts` — private hygiene occurrence (line 15).
- Source: `$ART_MD/libs/parser/src/private/types.ts` — private hygiene occurrence (line 7).
- Reference: `$WORKSPACE/checkouts/purrfiles/libs/purrfiles-entities/src/private/resolveEntityExpressionParts.ts` — confirms `pkg:name` resolves `@art-md/primitives` + `parser/context` without any basename fallback.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$ART_MD/_guide.md`)

Run from the repository root (`$ART_MD/`):

```bash
npm ci # to install dependencies.
```

### Writing Commit Message

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the message following the rules defined there.

### Verifying Step

**Instructions:** (From `$ART_MD/_guide.md`)

Run from `$ART_MD/libs/parser/`:

```bash
npm run lint:fix # to fix formatting issues automatically
npm run lint # to report other issues (prettier, eslint, tsc --noEmit)
npm run test # to run the package's tests
npm run ci # build, lint, and test
```

### Verifying Completion

**Instructions:** (From `$ART_MD/_guide.md`)

Runs automatically on pre-commit hook (from the repository root `$ART_MD/`):

```bash
npm run ci # lint, test and build
npm run peer:check # enforces Noodlestan commons conventions
```

---

## Changes

Fix the four stale `{@link @art-md/primitives:context#…}` tokens in parser source to the qualified `parser/context` module path.

- Step 1 / 4 — Locate every stale token in Art MD source
- Step 2 / 4 — Replace the tokens in the three parser files
- Step 3 / 4 — Verify no stale `:context#` token remains and parser checks pass
- Step 4 / 4 — Commit `fix-stale-context-links`

## Steps

Run commands from `$ART_MD/` unless stated otherwise.

### Step `1 / 4` — Locate every stale token in Art MD source

Run from `$ART_MD/`:

```bash
grep -rn ":context#" --include='*.ts' libs/*/src | grep -v test
```

Expected pre-fix output (4 occurrences):

- `libs/parser/src/parse/parse.ts:12` — `{@link @art-md/primitives:context#ParseContext}`
- `libs/parser/src/parse/parse.ts:31` — `{@link @art-md/primitives:context#ParseContext}`
- `libs/parser/src/private/types.ts:7` — `{@link @art-md/primitives:context#ParserVisitContext}`
- `libs/parser/src/private/createDocumentVisitContext.ts:15` — `{@link @art-md/primitives:context#ParseContext}`

Also confirm the target module exists in primitives and not in parser:

```bash
ls libs/primitives/src/parser/context/index.ts
ls libs/parser/src/parser/context 2>&1 || true
```

The first must exist; the second must fail (parser has no `context` module).

### Step `2 / 4` — Replace the tokens in the three parser files

- In `$ART_MD/libs/parser/src/parse/parse.ts`, replace both occurrences of
  `{@link @art-md/primitives:context#ParseContext}` with
  `{@link @art-md/primitives:parser/context#ParseContext}`.
- In `$ART_MD/libs/parser/src/private/createDocumentVisitContext.ts`, replace
  `{@link @art-md/primitives:context#ParseContext}` with
  `{@link @art-md/primitives:parser/context#ParseContext}`.
- In `$ART_MD/libs/parser/src/private/types.ts`, replace
  `{@link @art-md/primitives:context#ParserVisitContext}` with
  `{@link @art-md/primitives:parser/context#ParserVisitContext}`.

Do not change any source code, resolver code, imports, or other link tokens. Keep the `@art-md/primitives:` package prefix and do not add any basename fallback in the resolver.

### Step `3 / 4` — Verify no stale `:context#` token remains and parser checks pass

Run from `$ART_MD/`:

```bash
grep -rn ":context#" --include='*.ts' libs/*/src | grep -v test
```

Expected output: no matches (exit status 1 from grep).

Then run from `$ART_MD/libs/parser/`:

```bash
npm run lint:fix
npm run lint
npm run ci
```

All MUST pass.

### Step `4 / 4` — Commit `fix-stale-context-links`

---

#### Commit: `fix-stale-context-links`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
fix(parser): Qualify parser/context in ParseContext links.

- Point ParseContext and ParserVisitContext links at @art-md/primitives:parser/context.
```

Stage only:

- `$ART_MD/libs/parser/src/parse/parse.ts`
- `$ART_MD/libs/parser/src/private/createDocumentVisitContext.ts`
- `$ART_MD/libs/parser/src/private/types.ts`

Format first:

```bash
cd $ART_MD/libs/parser && npm run lint:fix
```

The pre-commit hook runs `npm run peer:check` and `npm run ci` at the repository root; they must pass for the commit to be created. Do not stage any other file and do not push.

## Final Verification

- Verify that the commit was executed and NOT pushed according to the commit's policy (`NOPUSH`).
- Verify `grep -rn ":context#" --include='*.ts' libs/*/src | grep -v test` returns no matches.
- Verify the public `parse` description in `libs/parser/src/parse/parse.ts` contains `{@link @art-md/primitives:parser/context#ParseContext}` twice, and the private links use `parser/context`.
- Verify `npm run ci` and `npm run peer:check` pass at `$ART_MD/` root.
- Verify no package version was changed in this iteration.
- Report according to the "How to Report Back to the Delegator" instructions.
