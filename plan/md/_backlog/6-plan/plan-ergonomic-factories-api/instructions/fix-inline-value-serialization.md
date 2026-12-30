# Instructions: `fix-inline-value-serialization`

**Plan:** `ergonomic-factories-api`

**Iteration Id:** `fix-inline-value-serialization`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `./instructions/fix-inline-value-serialization__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `fix-inline-value-serialization`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable           | Resolved Path                 | Purpose                               |
| ------------------ | ----------------------------- | ------------------------------------- |
| `$WORKSPACE`       | Current working directory     | Workspace root directory.             |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md` | Checkout where execution takes place. |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`        | Art MD planning package.              |
| `$CONSTRUCTS`      | `$ART_MD/libs/constructs`     | The package being fixed.              |

## Working Agreements

The plan workflow runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `fix-inline-value-serialization`, created `{artefacts}`, thumbs up. If something goes wrong, report the blocker instead of a summary.

## Goals

`createFieldInlineToMdast` serializes field values faithfully: no separator space on empty fields, and block-level children (notably lists) emitted as real sibling nodes under the field instead of being dropped or degraded inside the label paragraph.

## Mandatory Reading

- Guide: `$ART_MD/_guide.md` — Setting Up, Verifying Completion.
- Conventions: TypeScript — `$ART_MD/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Plan: `$ART_MD_PLANNING/_backlog/6-plan/plan-ergonomic-factories-api/plan.md` — scope and the reproduced defects.
- Reference: `$CONSTRUCTS/src/constructs/FieldInline/serializer/createFieldInlineToMdast.ts` — the serializer being fixed.
- Reference: `$CONSTRUCTS/src/constructs/FieldInline/serializer/createFieldInlineToMdast.test.ts` — the tests being updated.
- Reference: `$ART_MD/libs/serializer/src/artAstToMdast/artAstToMdast.ts` — the walk: a returned `root` node's children are unwrapped as siblings.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$ART_MD/_guide.md`)

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Verifying Step

**Instructions:** (From `$CONSTRUCTS/package.json`)

From `$CONSTRUCTS/`:

```bash
npm run ci # build, lint (prettier, eslint, tsc), and test with coverage
```

### Verifying Completion

**Instructions:** (From `$ART_MD/_guide.md`)

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci # lint, test and build
```

---

## Changes

Rewrite the `toMdast` body of `createFieldInlineToMdast` per the spec in Step 1, and update/extend its unit tests per Step 2. Do not touch the `FieldBlock` serializer (verified correct) or any other file.

- Step 1 / 3 — Fix `createFieldInlineToMdast`
- Step 2 / 3 — Update and extend the unit tests
- Step 3 / 3 — Commit `fix-inline-value-serialization`

## Steps

### Step `1 / 3` — Fix `createFieldInlineToMdast`

Edit `$CONSTRUCTS/src/constructs/FieldInline/serializer/createFieldInlineToMdast.ts`. Keep the factory shape (`name: 'FieldInline'`) and the doc comment's intent. Implement exactly this partitioning logic:

1. Define a module-level block-type set: `list`, `listItem`, `paragraph`, `heading`, `blockquote`, `code`, `thematicBreak`, `table`.
2. Partition the `children` parameter (already-converted mdast nodes) into `inlineChildren` (type not in the set) and `blockChildren` (type in the set), preserving order within each partition.
3. Build the label paragraph's children as: the strong label node; then, only if `inlineChildren` is non-empty, `{ type: 'text', value: ' ' }` followed by `...inlineChildren`; then the tag node (`tagsToMdast(field.tags)`) when tags exist. (The tag node already carries its own leading space — never add a separator for it.)
4. If `blockChildren` is empty, return the label paragraph as today.
5. Otherwise, group runs of consecutive `listItem` nodes into `{ type: 'list', ordered: false, spread: false, children: [...items] }`; keep other block nodes as-is, in order. Return `{ type: 'root', children: [labelParagraph, ...blocks] }` cast as `Node` (the walk unwraps `root` children as siblings — see mandatory reading).

### Step `2 / 3` — Update and extend the unit tests

Edit `$CONSTRUCTS/src/constructs/FieldInline/serializer/createFieldInlineToMdast.test.ts`:

- Existing empty-children case: expect only the strong label node (no space text node).
- Existing tagged case: expect strong label + tag node (`' (#test)'`), with no bare space node before it.
- Add a case: an inline text child (`{ type: 'text', value: 'hello' }` passed as the children argument) yields strong + space + text.
- Add a case: a `list` child node yields a `root` whose children are the label paragraph (strong only) followed by the list node unchanged.
- Add a case: a bare `listItem` child yields a `root` whose second child is a `list` grouping that item.

Pass child nodes directly as the second `toMdast` argument (as the existing tests do with `[]`); do not construct full documents here.

### Step `3 / 3` — Commit `fix-inline-value-serialization`

---

#### Commit: `fix-inline-value-serialization`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
fix(constructs): Emit list children as bullet lists under the field.

- Omit the separator space on empty fields.
```

Stage only the two changed files under `$CONSTRUCTS/src/constructs/FieldInline/serializer/`. Format first with the package's own command:

```bash
cd $CONSTRUCTS && npm run lint:fix
```

The pre-commit hook runs `npm run ci` at the repository root; it must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that `npm run ci` passes in `$CONSTRUCTS/` (build, prettier, eslint, `tsc`, full unit suite).
- Verify manually via the unit tests: empty field → strong only; tagged empty → strong + tag node; inline child → separator space kept; `list`/`listItem` children → `root` with label paragraph plus bullet list.
- Verify that no other serializer or source file changed (`git show --stat HEAD` lists only the two serializer files).
- Report according to the "How to Report Back to the Delegator" instructions.
