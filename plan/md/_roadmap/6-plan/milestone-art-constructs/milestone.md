# Milestone: Art Constructs

**ID:** `art-constructs`

**Status:** `DRAFT`

**Template:** `$DOMAINS/milestones/templates/milestone.tart`

**Skill:** `write-milestone`

**Purpose:** Implement the next set of artificial constructs — `ExampleBlock`, `ExampleInline`, `VocabularyDefinition`, `Identifier`, `ContextSymbol` — and register them in the constructs package.

**Description:** Extend the `@art-js/artificial-constructs` package with the block and inline constructs the language spec calls for, following the existing factory pattern (parser + to-mdast + types per construct) and registering them in the open `ConstructMap` registry.

## Summary

The constructs package currently ships `Document`, `FieldBlock`, `FieldInline`, `NaturalBlock`, `NaturalExpression`, `SectionBlock`, and `Tag`. This milestone adds the next tier of constructs — `ExampleBlock`, `ExampleInline`, `VocabularyDefinition`, `Identifier`, and `ContextSymbol` — each implemented as a parser factory, a to-mdast serializer, and private types, then registered in `BlockConstructMap` / `InlineConstructMap`. Scope and exact construct set to be confirmed against the language spec (`spec/`) during planning.

## Source Tasks

- Briefing: `_backlog/_architect.md` — approach (POC-first, schema-first in TS, mdast substrate) and construct factory pattern.
- Parking Lot: `_backlog/_parking-lot.md` — grammar constructs WIP (`spec/grammar/_wip.md`), `TagReference` WIP.
- Spec: `spec/` — grammar and expression specs defining the constructs.
- Registry: `libs/constructs/src/registry.ts` — open `ConstructMap` to extend.

## Phases

| Index | Name                            | Status  |
| ----- | ------------------------------- | ------- |
| #1    | API Ergonomics                  | `DONE`  |
| #2    | Refine Grammar                  | `DRAFT` |
| #3    | Implement block constructs      | `DRAFT` |
| #4    | Implement inline constructs     | `DRAFT` |
| #5    | Implement expression constructs | `DRAFT` |

### Phase: 1 — API Ergonomics

**Goal:** Let consumers create construct instances through a codec instance API.

**Description:** Expose `getConstructFactory`, `create`, and `toText` on `ArtCodec` over the construct factory list the instance is configured with, keeping documents outside the creatable set, and republish `@art-md/primitives` and `@art-md/codec`.

**Status:** `DONE`

**Dependencies:**

- None.

### Phase: 2 — Refine Grammar

**Goal:** Confirm which constructs to implement and their shapes.

**Description:** Cross-check `ExampleBlock`, `ExampleInline`, `VocabularyDefinition`, `Identifier`, and `ContextSymbol` against the language spec and existing constructs; confirm whether `ResourceBlock` exists (it does not today) and finalise the construct set and their field/child shapes.

**Status:** `DRAFT`

**Dependencies:**

- Spec: `spec/grammar/`, `spec/expressions/`

### Phase: 3 — Implement block constructs

**Goal:** Implement the block-level constructs.

**Description:** Implement `ExampleBlock` as parser factories, to-mdast serializers, and private types, following the existing `FieldBlock` pattern.

**Status:** `DRAFT`

**Dependencies:**

- Phase 2 — Refine Grammar

### Phase: 4 — Implement inline constructs

**Goal:** Implement the inline constructs.

**Description:** Implement `ExampleInline` and `VocabularyDefinition` as inline constructs, following the `FieldInline` pattern.

**Status:** `DRAFT`

**Dependencies:**

- Phase 2 — Refine Grammar

### Phase: 5 — Implement expression constructs

**Goal:** Implement the expression-level constructs.

**Description:** Implement `Identifier` and `ContextSymbol` as inline constructs, following the `FieldInline`/`Tag` pattern.

**Status:** `DRAFT`

**Dependencies:**

- Phase 2 — Refine Grammar

## Items

- `$ART_MD_PLANNING/_backlog/1-done/plan-constructs-co-location/plan.md` (Plan: Constructs Co-Location, `DONE`) — highest priority, gating: inventory each construct's parts across the split layout and regroup them into one directory per construct, behaviour and exports unchanged. The docs IA and extraction modelling for constructs are defined only after this lands.
- `$ART_MD_PLANNING/_backlog/1-done/plan-expose-construct-creation-in-codec/plan.md` (Plan: Expose Construct Creation in Codec, `DONE`) — give `ArtCodec` `getConstructFactory`, `create`, and `toText` over the construct factory list the instance is configured with, then republish `@art-md/primitives` and `@art-md/codec`.
- `$ART_MD_PLANNING/_backlog/1-done/plan-ergonomic-factories-api/plan.md` (Plan: Ergonomic Factories API, `DONE`) — fix inline-value serialization (list + entity defects) and export the named construct factories for the records layer. Driven by `$ART_WORKS`'s clone-command use case, whose five requirements are folded in as the acceptance case.
- `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections/plan.md` (Plan: Extraction Corrections (Purrfiles), `READY`) — wire the corrected purrception extraction into the purrfiles entity model and extractors: interfaces in `getEntityTypes`, `constant` declarations from module `constants.ts` files, and the package-level constants entity for decided D3 registries (tracked here in md planning; no backlog in the purrfiles repo).
- `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md` (Plan: Extraction Corrections (Art MD), `READY`) — fix the stale `{@link}` context tokens in parser source, consume `@noodlestan/purrfiles-extract@0.0.4` and `@purrception/lang-ts-extract@0.2.0`, compose the package constants extractor in constructs, regenerate all five `dist/meta.json` files, and release `@art-md/primitives@0.0.11`, `@art-md/constructs@0.0.12`, and `@art-md/parser@0.0.11` (publish pause; serializer/codec unchanged).
- `$ART_MD_PLANNING/_backlog/4-next/plan-no-interface-convention/plan.md` (Plan: No-Interface Convention (Art MD), `READY`) — after the upstream conventions-local plan (`checkouts/conventions/_backlog/4-next/plan-no-interface-convention/plan.md`) is executed and the user publishes `@noodlestan/conventions-typescript@0.3.0`, bump the Art MD pin, convert 12 art-md interfaces to type aliases (keeping the 2 constructs map interfaces), and release `@art-md/primitives@0.0.12` with a publish pause; sequenced before Docs Sidebar.

Changes will typically involved:

- `libs/constructs/src/constructs/` — new construct directories
- `libs/constructs/src/registry.ts` — extend `ConstructMap`
- `libs/constructs/knowledge/*` — capture new examples and variants of construct. Eventually also applicable to `libs/primitives/`, `libs/parser`, and `libs/serializer` when planning uncovers changes required in these libraries as well.

## Work

### Next

Construct parts are co-located (Plan: Constructs Co-Location, `DONE`); confirm the construct scope against the language spec, then plan the implementation phases against the co-located layout.

### Blockers

None.

## Operating Instructions

### Setting Up

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Verifying Completion

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci # lint, test and build
```

### Verifying Step

When making changes to parser, serializer, or constructs packages, execute from `cli/pipeline-tests/`:

```bash
npm run test # runs test-parser and test-serializer against stable fixtures
```

## Follow ups

- Confirm whether `ResourceBlock` should alias or extend `SectionBlock`.
- Confirm the full construct set against `spec/grammar/_wip.md`.

## Feedback

No sub-agent reports yet.
