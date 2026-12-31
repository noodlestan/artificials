# Plan: Consumer Helper Suite

**ID:** `consumer-helper-suite`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Provide first-party reader, parser, and validator helpers for `@art-js/records` field values so consumers stop reimplementing the markdown-to-value layer.

**Description:** Two architects consuming `@art-md/*` and `@art-js/*` independently reported the same gap: the published records facade hands values back as markdown or raw text and leaves scalar unwrapping, sentinel mapping, list splitting, key:value reconstruction, heading parsing, and typed validation to each consumer. Project-management's spike matched both existing Commons parsers 62/62 exact over 62 real fields through the markdown accessor with retained consumer helpers (the text accessor scored 61/62 — it strips mid-text inline backticks), and Art Works' workspace CLI ships all record kinds through `@art-js/records@0.2.1` on `@art-md/codec@0.0.7` while still keeping list splitting and prefix stripping consumer-side. This plan captures their requests — a scalar reader, boolean/number readers, sentinel/null mapping with `\-` unescape, a CRLF-aware list reader, a key:value list reader, a `Kind: Name` heading parser, and composable validators with field context — and the gaps they reported. The incoming envelopes are captured verbatim at `$ART_JS/knowledge/feedback/consumer-feedback.md`.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable           | Resolved Path                      | Purpose                                                                   |
| ------------------ | ---------------------------------- | ------------------------------------------------------------------------- |
| `$WORKSPACE`       | Current working directory          | Workspace root directory.                                                 |
| `$DOMAINS`         | `$WORKSPACE/.agents/domains`       | Domain resources directory.                                               |
| `$SKILLS`          | `$WORKSPACE/.agents/skills`        | Agent modes and skills.                                                   |
| `$ARTIFICIALS`     | `$WORKSPACE/checkouts/artificials` | Artificials repository hosting the planning packages.                     |
| `$ART_JS_PLANNING` | `$ARTIFICIALS/plan/js`             | Art JS planning package.                                                  |
| `$ART_JS`          | `$WORKSPACE/checkouts/art-js`      | Art JS implementation repository.                                         |
| `$PACKAGE`         | `$ART_JS/libs/records`             | The `@art-js/records` package.                                            |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md`      | Art MD implementation repository (`@art-md/constructs`, `@art-md/codec`). |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`             | Art MD planning package.                                                  |
| `$ART_LIB`         | `$WORKSPACE/checkouts/art-lib`     | Art Lib implementation repository (`@art-lib/fs-records`).                |
| `$MANAGEMENT`      | `$WORKSPACE/checkouts/management`  | Project Management repository (Commons).                                  |

## Summary

Capture the consumer feedback from the project-management and art-works architects and answer it: decide which helpers land in `@art-js/records`, which belong to `@art-md/constructs`, which are deliberately not standardised, and reply to both architects with the adoption plan, package/version, and priorities.

## Context

### Upstream Work

| Kind        | Path                                                                         | Role                                                                  |
| ----------- | ---------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Envelope    | `$ART_JS/knowledge/feedback/consumer-feedback.md`                            | Verbatim capture of the two incoming envelopes.                       |
| Plan        | `$MANAGEMENT/_backlog/3-now/plan-refine-indexer-and-update-registry/plan.md` | Project-management Phase 4 plan carrying the Commons spike gap table. |
| Parking Lot | `$ART_JS_PLANNING/_backlog/_parking-lot.md`                                  | Art JS backlog tracker; this plan is the highest priority.            |
| Milestone   | `$ART_JS_PLANNING/_roadmap/1-done/milestone-art-records/milestone.md`        | Art Records milestone; Phase 7 tracks this plan.                      |
| Whiteboard  | `$ART_JS_PLANNING/_backlog/whiteboard-art-records/whiteboard.md`             | Art Records chain coordination.                                       |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions. Required for Planning Work Item.
- `write-spec` — Writes the field/helper contract spec. Required for Planning Work Item.
- `render-template` — Renders plan artefacts. Required for Drafting, Refining.

### Domains

| Domain / Path                           | Description                                                                        |
| --------------------------------------- | ---------------------------------------------------------------------------------- |
| Domain: Plans `$DOMAINS/plans/index.md` | Planning lifecycle for contextualising, drafting, planning, and integrating plans. |
| Domain: Work `$DOMAINS/work/index.md`   | Abstract work-item model shared by planning domains.                               |

### Knowledge

::READ `$ART_JS/knowledge/feedback/consumer-feedback.md` (Feedback) — The two incoming envelopes, verbatim.
::READ `$ART_JS/_guide.md` (Guide) — Art JS setup and verification.
::READ `$PACKAGE/_records/package.art` (Record) — Records package identity and publication state.
::READ `$PACKAGE/knowledge/design/fields.md` (Design) — The field API contract the helpers wrap.
::READ `$PACKAGE/knowledge/design/records.md` (Design) — The records API, sections, and types.
::READ `$ART_JS_PLANNING/_backlog/whiteboard-art-records/whiteboard.md` (Whiteboard) — Chain agreements and contracts.
::READ `$ART_MD_PLANNING/_roadmap/1-done/milestone-art-codec/milestone.md` (Milestone) — Upstream codec and primitives contracts.

## Scope

The work is planned in `$ART_JS_PLANNING` and, when planned, implemented in `$PACKAGE` (`@art-js/records`). Constructs and codec behaviour is evaluated against `$ART_MD` as upstream reference; `@art-lib/fs-records` gaps are routed to Art Lib.

### (Scope) Package: Records

**Record:** `$PACKAGE/_records/package.art`

**Role:** Owner of the consumer helper suite: scalar/boolean/number readers, sentinel mapping, list and key:value list readers, heading parser, and composable validators.

**Partial:**

- `owner` — Project: Art JS
- `path` — `$PACKAGE/`
- `canonicalName` — `@art-js/records`

**Changes:**

- Plan and specify the helper suite (naming, signatures, package/version, exports) against the incoming feedback.
- Reply by envelope to `peer-architect` and `art-works-architect` with the adoption plan, package/version, priorities, and what is deliberately not standardised.

### (Scope) Package: Constructs

**Record:** `$ART_MD/libs/constructs/_records/package.art`

**Role:** Upstream field constructs (`FieldBlock`, `FieldInline`, `SectionBlock`) and markdown/text rendering semantics; evaluate whether any requested helper belongs here.

**Partial:**

- `owner` — Project: Art MD
- `path` — `$ART_MD/libs/constructs/`
- `canonicalName` — `@art-md/constructs`

**Changes:**

- Assess the `constructs`-scope part of the feedback (heading shape, backticked markdown vs text accessors) and route anything needed to Art MD planning.

## Execution Context

Planning happens from `$WORKSPACE/`; planning edits are in `$ARTIFICIALS` (`plan/js/`), implementation (when planned) is in `$ART_JS`. Nothing is delegated until the adoption plan and the reply to the two architects are settled.

---

## Work

### Next

Draft only — no iterations, instructions, or commit blueprints yet. Next: contextualise and draft the iterations with `write-plan`, starting from the seven requested helpers and the two architects' reported gaps, then reply by envelope to `peer-architect` and `art-works-architect` with the adoption plan.

## Coordination

### Not In Scope

- **`@art-lib/fs-records` gaps** — `create()` not creating parent directories and hand-rolled `FSRecordFile` construction (no exported helper in `@art-lib/fs-records@0.0.4`) belong to Art Lib, not Art JS or Art MD.
- **Discovery gitignore semantics** — pattern-based discovery dropping gitignored files (`gitignore: true`) is `@art-lib/fs-records` scope.
- **Parser-level surfaces** — the Art Works architect never calls `@art-md/parser` directly (codec + primitives types only); parser-level behaviour remains unverified until a consumer reports it.
- **Implementing the helpers** — this draft captures the feedback and the planning seed only; iterations, instructions, and commitments are drafted next.

### Evidence

- None yet.

### Findings

- **Both consumers repeat the same conversion layer** — Project-management's spike matched both Commons parsers 62/62 exact on the markdown accessor route with retained local helpers; the text accessor scored 61/62 because it strips mid-text inline backticks.
- **List and key:value list reading is entirely consumer code** — `readList` is absent from `@art-js/records@0.2.1` types; `getFieldText` returns the raw block and each consumer splits and prefix-strips it; `getFieldValue` returns one `list` construct with no key:value semantics.
- **Typed scalars are string-only in practice** — every scalar is read through `getFieldText`; boolean/number coercion is consumer code.
- **Kind routing and heading splitting is consumer code** — `extract()` returns every section and `record.name` is the whole `Kind: Name` heading.
- **Backticked scalars are the default on read** — the default accessor and `getFieldMarkdown` return markdown with backticks and writes are non-backticked; readers must tolerate both.
- **Requested helper suite (peer-architect envelope):**
  1. scalar reader: markdown in, whole-value backticks stripped, mid-text backticks preserved (the 62/62 route);
  2. boolean/number readers: string-only facade values with explicit consumer-chosen coercion;
  3. sentinel/null mapping, including `\-` unescape;
  4. list reader: CRLF-aware raw-block splitting + item parsing;
  5. key:value list reader (`readList` equivalent: `{key, value}` items and faithful reconstruction);
  6. heading parser: whole `Kind: Name` heading → `{kind, name}`;
  7. composable validators wired around those readers (required, enum, item-shape), failing with field context consumers can map to their diagnostics.
- **Open architecture question** — which package owns each helper (`@art-js/records` additions vs a sibling helper package; whether any part belongs in `@art-md/constructs`), and which helpers should deliberately not be standardised.

### Decisions

- **Capture the envelopes verbatim** — both incoming messages are recorded as received at `$ART_JS/knowledge/feedback/consumer-feedback.md`; summaries in this plan are derived from them.
- **Art JS owns the bulk** — the requested helper suite is mostly `@art-js/records` scope; Constructs/Codec is evaluated as upstream reference; `@art-lib/fs-records` gaps are routed to Art Lib.

### Knowledge to Update

- `$ART_JS/knowledge/feedback/consumer-feedback.md` — the verbatim envelopes (created).
- `$ART_JS/knowledge/index.md` — index the feedback document.
- `$PACKAGE/knowledge/design/fields.md` — helper suite contract when planned.

### Follow Ups

- Reply by envelope to `peer-architect` (report-to `peer-architect`) with which suggestions would be planned as additions to our libs, package/version, priorities, and anything deliberately not standardised.
- Reply by envelope to `art-works-architect` (report-to `art-works-architect`) with the adoption plan pointers and any gaps confirmed or refuted on the Art MD side, especially lists and typed scalars.
- Share the `@art-lib/fs-records` gaps (`create()` parent directories, exported `FSRecordFile` helper, discovery gitignore semantics) with Art Lib.
