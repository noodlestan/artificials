# Plan: Ergonomic Factories API

**ID:** `ergonomic-factories-api`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Skill:** `write-plan`

**Purpose:** Give the records layer a sanctioned path to build a document from pure data, and fix the inline-value serialization defects that block it.

**Description:** Re-scoped 2026-12-30 against the co-located `@art-md/constructs` layout (Plan: Constructs Co-Location, `DONE`), replacing the stale pre-migration draft. The consumer need stands: records are built from pure data (`## Checkout: X` heading plus `**Repository:**`, `**Location:**`, `**Branch:**` fields), so the construct factories must be importable by name and inline field values must serialize faithfully. Two defects are reproduced end-to-end through `@art-md/serializer`: an empty `FieldInline` emits `**Name:**&#x20;` (an unconditional separator space node), and a `FieldInline` whose children include a `list` is dropped or degraded inline instead of emitting a bullet list under the field. And the named `create{Construct}` factories are still not exported from the package entry — consumers reach them only through the `FACTORIES` registry. This plan fixes the `FieldInline` serializer, exports the named factories and their factory-data types from the root barrel, and proves the path with a records round-trip acceptance test in the codec suite. It adds no new construct and changes no parser behaviour. The codec-instance creation surface is Plan: Expose Construct Creation in Codec (`DONE`, archived); the two are complementary — this plan serves direct named imports by the records layer, that plan serves configured codec instances.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable           | Resolved Path                 | Purpose                                           |
| ------------------ | ----------------------------- | ------------------------------------------------- |
| `$WORKSPACE`       | Current working directory     | Workspace root directory.                         |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md` | Art MD implementation repository.                 |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`        | Art MD planning package (this package).           |
| `$CONSTRUCTS`      | `$ART_MD/libs/constructs`     | The package whose serializers and exports change. |
| `$CODEC`           | `$ART_MD/libs/codec`          | Hosts the round-trip acceptance test.             |
| `$DOMAINS`         | `$WORKSPACE/.agents/domains`  | Agent domains (plans, work, operations, ...).     |

## Summary

Fix `FieldInline` serialization (no stray space on empty fields; list children emitted as bullet lists), export the seven named construct factories and factory-data types from `@art-md/constructs`, and prove the records-layer path with a build → serialize → parse round-trip test.

## Context

### Upstream Work

| Kind      | Path                                                                               | Role                                                                           |
| --------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Milestone | `$ART_MD_PLANNING/_roadmap/6-plan/milestone-art-constructs/milestone.md`           | Owns the constructs package; this plan's home.                                 |
| Plan      | `$ART_MD_PLANNING/_backlog/1-done/plan-constructs-co-location/plan.md`             | Landed the co-located layout this plan is written against.                     |
| Plan      | `$ART_MD_PLANNING/_backlog/1-done/plan-expose-construct-creation-in-codec/plan.md` | `DONE` codec-instance creation API; this plan is its direct-import complement. |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions.

### Knowledge

::READ `$ART_MD/_guide.md` (Guide) — Repository setup, verification, and conventions.
::READ `$CONSTRUCTS/knowledge/api.md` (Knowledge) — The public API surface, including Exported Constants.
::READ `$CONSTRUCTS/src/constructs/FieldInline/serializer/createFieldInlineToMdast.ts` (Source) — The serializer being fixed.
::READ `$ART_MD/libs/serializer/src/artAstToMdast/artAstToMdast.ts` (Source) — The walk that unwraps `root` nodes into siblings.
::READ `$CODEC/src/codec/createArtCodec.test.ts` (Source) — The suite hosting the acceptance test.

## Scope

Implementation in `$ART_MD`: serializer and barrel changes in `@art-md/constructs`, one acceptance test in `@art-md/codec`. No new constructs; no parser changes; no changes to `primitives`, `parser`, or `serializer` packages.

### (Scope) Package: Constructs

**Record:** `$CONSTRUCTS/_records/package.art`

**Role:** Owns the `FieldInline` serializer and the root export surface.

**Changes:**

- In `createFieldInlineToMdast`: emit the separator space text node only when inline children are present; hoist block-level children (notably `list`) out of the label paragraph — return a `root` node of label paragraph plus block siblings, grouping consecutive `listItem` nodes into a `list`.
- Export the seven named factories (`createDocument`, `createFieldBlock`, `createFieldInline`, `createNaturalBlock`, `createNaturalExpression`, `createSectionBlock`, `createTag`) and their seven `{Construct}FactoryData` types from `src/index.ts`, alongside the existing registries.
- Update the `FieldInline` serializer unit tests for the corrected empty/tagged shapes and add coverage for inline children and list children; note the new root exports in `knowledge/api.md`.

**Dependencies:**

- Plan: Constructs Co-Location — `DONE`; instructions are written against `src/constructs/…` paths.

### (Scope) Package: Codec

**Record:** `$CODEC/_records/package.art`

**Role:** Hosts the end-to-end acceptance test (consumer-shaped usage of both fixes).

**Changes:**

- Add a round-trip test to `createArtCodec.test.ts`: build a checkout record (`createDocument` + `createSectionBlock` heading `Checkout: art-md` + `FieldInline` fields with plain-text and inline-code `NaturalExpression` children) using the named factories, serialize through the codec, parse back, and assert heading and field values survive.

**Dependencies:**

- The Constructs changes above (named factories must be importable).

## Execution Context

Executed from `$WORKSPACE/`. Implementation work happens in `$ART_MD` on branch `main`.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$ART_MD/_guide.md`)

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Verifying Step

**Instructions:** (From each touched package's `package.json`)

```bash
# from $CONSTRUCTS/ and from $CODEC/
npm run ci # build, lint, and test with coverage
```

### Verifying Completion

**Instructions:** (From `$ART_MD/_guide.md`)

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci # lint, test and build
```

---

## Items:

| Iteration / Instructions                                                                     | Status |
| -------------------------------------------------------------------------------------------- | ------ |
| Iteration: Fix Inline Value Serialization `./instructions/fix-inline-value-serialization.md` | `DONE` |
| Iteration: Export Named Factories `./instructions/export-named-factories.md`                 | `DONE` |
| Iteration: Add Records Round-Trip Test `./instructions/add-records-round-trip-test.md`       | `DONE` |

### Iteration: Fix Inline Value Serialization

**Id:** `fix-inline-value-serialization`

**Status:** `DONE`

**Purpose:** Field values that are not plain text serialize correctly.

**Description:** `createFieldInlineToMdast` unconditionally emits a separator space node (empty fields serialize as `**Name:**&#x20;`, tagged empty fields get a double space) and puts every child inside the label paragraph (a `list` child is dropped or degraded to inline text). Emit the space only when inline children exist, and hoist block-level children out of the paragraph: return a `root` node holding the label paragraph followed by the block nodes, grouping consecutive `listItem` nodes into a `list`. `FieldBlock` needs no change — the serializer walk already emits its children as siblings, verified end-to-end for list-valued `NaturalBlock` children.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/fix-inline-value-serialization.md`

**Changes:**

- In `src/constructs/FieldInline/serializer/createFieldInlineToMdast.ts`: partition converted children into inline and block-level (`list`, `listItem`, `paragraph`, `heading`, `blockquote`, `code`, `thematicBreak`, `table`); build the label paragraph as strong label + space (only when inline children exist) + inline children + tag node; when block children exist, return `{ type: 'root', children: [labelParagraph, ...blocks] }` with consecutive `listItem` nodes grouped into `{ type: 'list', ordered: false, spread: false, children: [...] }`.
- Update `createFieldInlineToMdast.test.ts`: empty field emits no space node; tagged empty field emits strong + tag node only; inline text child keeps the separator space; `list` child returns a root of label paragraph + list; bare `listItem` child is grouped into a list.

**Dependencies:**

- None.

#### Commits:

| ID                               | Repository / Checkout / Branch | Policy   | Hash      | Status      |
| -------------------------------- | ------------------------------ | -------- | --------- | ----------- |
| `fix-inline-value-serialization` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `6dabf43` | `COMMITTED` |

### Iteration: Export Named Factories

**Id:** `export-named-factories`

**Status:** `DONE`

**Purpose:** The records layer can import the factories by name.

**Description:** Re-export the seven `create{Construct}` functions and their `{Construct}FactoryData` types from `src/index.ts`, alongside `FACTORIES` (which stays, for the codec's configured registry). Additive only: no export is removed or renamed, and the registries in `src/constants.ts` are untouched. Note the new exports in `knowledge/api.md`'s Construct Factories API section.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/export-named-factories.md`

**Changes:**

- In `src/index.ts`: add value exports for `createDocument`, `createFieldBlock`, `createFieldInline`, `createNaturalBlock`, `createNaturalExpression`, `createSectionBlock`, `createTag` and type exports for `DocumentFactoryData`, `FieldBlockFactoryData`, `FieldInlineFactoryData`, `NaturalBlockFactoryData`, `NaturalExpressionFactoryData`, `SectionBlockFactoryData`, `TagFactoryData`, each from its construct index.
- In `knowledge/api.md`: state in the Construct Factories API section that all seven factories and factory-data types are exported by name from the package entry, alongside the `FACTORIES` registry.

**Dependencies:**

- None. (Independent of the serializer fix; sequenced after it.)

#### Commits:

| ID                       | Repository / Checkout / Branch | Policy   | Hash      | Status      |
| ------------------------ | ------------------------------ | -------- | --------- | ----------- |
| `export-named-factories` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `3e86d85` | `COMMITTED` |

### Iteration: Add Records Round-Trip Test

**Id:** `add-records-round-trip-test`

**Status:** `DONE`

**Purpose:** Prove the real consumer shape works end-to-end.

**Description:** In the codec suite, build a checkout record from pure data with the named factories — `createDocument` wrapping a depth-2 `createSectionBlock` (`Checkout: art-md`) whose children are `FieldInline` fields: `Repository` with a plain-text `NaturalExpression`, `Location` and `Branch` with `inlineCode` expressions. Serialize through `createArtCodec().serialize(...)`, assert the markdown carries the heading and all three fields, parse it back with `codec.parse(...)`, and assert the heading text and each field's text (via `codec.toText`) survive.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/add-records-round-trip-test.md`

**Changes:**

- In `libs/codec/src/codec/createArtCodec.test.ts`: import `createDocument`, `createFieldInline`, `createNaturalExpression`, `createSectionBlock` from `@art-md/constructs` and add the round-trip test described above.

**Dependencies:**

- Iteration `export-named-factories` (named imports must resolve).
- Iteration `fix-inline-value-serialization` (inline-code and text values must serialize faithfully).

#### Commits:

| ID                            | Repository / Checkout / Branch | Policy   | Hash      | Status      |
| ----------------------------- | ------------------------------ | -------- | --------- | ----------- |
| `add-records-round-trip-test` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | `43afe17` | `COMMITTED` |

## Work

### Next

Plan complete. Serializer fix, named exports, and round-trip acceptance test landed in three commits; release as `@art-md/constructs@0.0.10` is the next step.

## Coordination

### Not In Scope

- **New constructs** — `milestone-art-constructs` owns new construct types; this plan makes the existing seven reachable and faithful.
- **Parser changes** — the parser already handles headings and inline values correctly.
- **The codec-instance API** — delivered by Plan: Expose Construct Creation in Codec (`DONE`); this plan does not change `ArtCodec` or `FACTORIES` contents.
- **Raw-markdown list values** — a `NaturalExpression` carrying unparsed markdown in `value` with `type: 'list'` is invalid mdast construction (lists are built from `listItem` children); that shape is a follow-up if a consumer needs it, not fixed here.
- **FieldBlock serializer** — verified correct for list-valued children via the walk's sibling emission; untouched.

### Evidence

- Reproduced end-to-end through `@art-md/serializer` (2026-12-30): empty `FieldInline` → `**Files:**&#x20;`; tagged empty `FieldInline` → `**Files:**  (#test)` (double space); `FieldInline` list child with `value` → dropped (`**Files:** `); `list` child with `listItem` children → degraded inline (`**Files:** * one`); `FieldBlock` with `NaturalBlock` list value → correct (`**Files:**\n\n- one\n- two`).
- Root entry today exports `FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, `CONSTRUCT_SERIALIZERS`, `createArtDocumentFromNode`, and types — no named `create{Construct}` function (verified in `src/index.ts` and the expose plan's findings).
- `artAstToMdast` unwraps a returned `root` node's children as siblings — the mechanism the `FieldInline` fix uses to emit block children under the field.

### Findings

- The factories are complete for all seven constructs; the gaps are the export surface and the `FieldInline` serializer, not missing implementations.
- Heading fidelity is load-bearing on both ends for records consumers (the read side matches on `## Checkout:` heading text), so the acceptance test asserts the heading survives the round-trip verbatim.

### Decisions

- **Named exports serve direct consumers; the codec serves configured instances** — both surfaces coexist; `FACTORIES` remains the codec's registry input, and named exports are additive.
- **Block children hoist via a `root` return** — the serializer contract already supports multiple top-level nodes through `root` unwrapping (the `NaturalBlock` serializer uses it); inline children before a block keep their position on the label line, block children follow in order.
- **Acceptance test lives in the codec suite** — `tests/codec` is a fixture runner without a unit-test harness; `libs/codec` tests already exercise serialize/parse over the default registry and may import `@art-md/constructs` directly.

### Follow Ups

- **Raw-markdown list values** — if a consumer builds lists as `NaturalExpression { type: 'list', value: '- a\n- b' }`, the `NaturalExpression` serializer needs a parse-the-value path; recorded, not in scope.
- **Release** — bump `@art-md/constructs` and re-pin downstream (`parser`, `serializer`, `codec`, `codec-tests`, `bin`, website) — handled at the release step after this plan, per its consumers' exact pins.

### Feedback

- None.
