# Instructions: `update-knowledge`

**Plan:** `constructs-co-location`

**Iteration Id:** `update-knowledge`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `./instructions/update-knowledge__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `update-knowledge`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable           | Resolved Path                 | Purpose                               |
| ------------------ | ----------------------------- | ------------------------------------- |
| `$WORKSPACE`       | Current working directory     | Workspace root directory.             |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md` | Checkout where execution takes place. |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`        | Art MD planning package.              |
| `$CONSTRUCTS`      | `$ART_MD/libs/constructs`     | The package being refactored.         |

## Working Agreements

The plan workflow runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `update-knowledge`, created `{artefacts}`, thumbs up. If something goes wrong, report the blocker instead of a summary.

## Goals

The package knowledge no longer describes the removed three-directory layout: the Layout sections of `factories.md`, `parsers.md`, `serializers.md`, and `index.md` are gone, remaining path references point at `src/constructs/`, `src/private/`, and `src/helpers/`, and `api.md` documents every exported constant.

## Mandatory Reading

- Guide: `$ART_MD/_guide.md` — Setting Up, Verifying Completion.
- Conventions: Knowledge — `$ART_MD/node_modules/@noodlestan/conventions-knowledge/art/index.md`.
- Conventions: TypeScript — `$ART_MD/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Plan: `$ART_MD_PLANNING/_backlog/4-next/plan-constructs-co-location/plan.md` — target layout and decisions.
- Reference: `$CONSTRUCTS/src/index.ts` — the exported constants to document (read after `hoist-shared-utilities`).
- Reference: `$CONSTRUCTS/src/constants.ts` — the exported registries to document.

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

Delete the four obsolete Layout sections, update the surviving layout path references across `knowledge/*.md`, and add the Exported Constants documentation to `api.md`. Assumes `mirror-test-helpers` has landed. No `src/` code changes in this iteration.

- Step 1 / 4 — Remove the Layout sections
- Step 2 / 4 — Update remaining layout path references
- Step 3 / 4 — Document exported constants in `api.md`
- Step 4 / 4 — Commit `update-knowledge`

## Steps

All paths below are under `$CONSTRUCTS/knowledge/` unless stated otherwise.

### Step `1 / 4` — Remove the Layout sections

Delete by heading boundaries (line numbers are from the pre-refactor documents; verify by heading, not by number):

- `factories.md`: delete the entire `## Layout` section — from the `## Layout` heading up to (not including) `## The Factory Contract`. Also fix the dangling reference above it ("add its factory folder here following the layout below") so it no longer points at removed text.
- `parsers.md`: delete the entire `## Layout` section including its `### Construct Layout` and `### Helpers` subsections — from the `## Layout` heading up to (not including) `## The Parser Contract`.
- `serializers.md`: delete the entire `## Layout` section — from the `## Layout` heading up to (not including) `## The Serializer Contract`.
- `index.md`: delete the trailing `## Layout` section (the three-layer `src/` description) from its heading to the end of the file, keeping the Documents table intact.

Do not delete or rewrite the contract, scenario, or checklist content that followed those sections, except for the path-reference updates in Step 2.

### Step `2 / 4` — Update remaining layout path references

Find every remaining reference to the old layout:

```bash
grep -rn "src/factories\|src/parser/\|src/serializer/\|public\.ts" knowledge/
```

Update each hit to the new homes: construct parts under `src/constructs/{construct}/` (`factory/`, `parser/`, `serializer/` subdirectories, per-construct parser `private/` unchanged), contract/registry types at `src/constructs/types.ts`, shared utilities at `src/private/{fields,mdast,tags}/`, and `createArtDocumentFromNode` at `src/helpers/`. Known spots include the `SectionBlock` examples in `factories.md`, the parser example paths and the `extractTags` scenario in `parsers.md`, and the `tags/` folder references in `serializers.md` (now `src/private/tags/`). References to a deleted per-layer `types.ts` point at `src/constructs/types.ts`. Preserve each document's prose and examples; change paths and folder names only, plus any sentence that becomes false (for example a reference to "the package's public parser surface declared in `public.ts`" now points at `src/index.ts`).

### Step `3 / 4` — Document exported constants in `api.md`

Read `$CONSTRUCTS/src/index.ts` and `$CONSTRUCTS/src/constants.ts` as they stand, then insert a new `## Exported Constants` section in `api.md` immediately before `## Construct Types`. Transcribe shapes from the code — do not invent signatures. The section must document, with name, type/shape, and one-line purpose each:

- `FACTORIES` — the seven-entry registry of `{ name, factory }` pairs (`Document`, `FieldBlock`, `FieldInline`, `NaturalBlock`, `NaturalExpression`, `SectionBlock`, `Tag`) defined in `src/constants.ts`.
- `CONSTRUCT_PARSERS` (`ConstructParserFactory[]`) — `[createFieldBlockParser, createFieldInlineParser, createSectionBlockParser]`; note `NaturalBlock` is deliberately excluded.
- `DEFAULT_CONSTRUCT_PARSER` (`ConstructParserFactory`) — `createNaturalBlockParser`, the fallback parser.
- `CONSTRUCT_SERIALIZERS` (`ConstructSerializerFactory[]`) — the six `create{Construct}ToMdast` factories (all constructs but `Tag`).

Also correct the stale registry name in the Construct Factories API section: "collected in the `CONSTRUCTS` registry" → "collected in the `FACTORIES` registry". Leave the Registry section's `constructs/types.ts` reference as is (it now reads as `src/constructs/types.ts`, which is correct after the refactor).

### Step `4 / 4` — Commit `update-knowledge`

---

#### Commit: `update-knowledge`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
docs(constructs): Remove layout sections; document exported constants in API.

- Point knowledge paths at `src/constructs`, `src/private`, and `src/helpers`.
```

Stage only changes under `$CONSTRUCTS/knowledge/`. Format first with the package's own command:

```bash
cd $CONSTRUCTS && npm run lint:fix
```

The pre-commit hook runs `npm run ci` at the repository root; it must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that no `## Layout` heading remains in `factories.md`, `parsers.md`, `serializers.md`, or `index.md`, and that `grep -rn "src/factories\|src/parser/\|src/serializer/\|public\.ts" knowledge/` returns nothing.
- Verify that `api.md` contains an `## Exported Constants` section naming all four constants (`FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, `CONSTRUCT_SERIALIZERS`) with shapes matching `src/constants.ts` (re-exported by `src/index.ts`), and not presenting `FIELD_TEXT_PATTERN` as exported (it is private to `src/private/fields/constants.ts`).
- Verify that `npm run ci` passes in `$CONSTRUCTS/` (prettier covers the knowledge documents).
- Report according to the "How to Report Back to the Delegator" instructions.
