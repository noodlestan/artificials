# Plan: Constructs Co-Location

**ID:** `constructs-co-location`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Skill:** `write-plan`

**Purpose:** Co-locate each construct's parts in one directory per construct.

**Description:** A previous layout split the library into separate directories/packages, so a construct's parts — factory, parser, to-mdast serializer, and private types — do not live together. This plan inventories where each construct's parts live today and regroups them into one directory per construct (for example `libs/constructs/src/constructs/{construct}/` holding its factory, parser, serializer, and types), keeping behaviour and the public export surface unchanged. It is the highest-priority constructs work: the documentation information architecture and the extraction modelling for constructs (Plan: Non-Module Entities, rescoped, in the Artificials Web planning package) are defined only after this refactor lands, and the new-construct phases of `milestone-art-constructs` build on the co-located layout.

## Path Variables

| Variable           | Resolved Path                 | Purpose                                       |
| ------------------ | ----------------------------- | --------------------------------------------- |
| `$WORKSPACE`       | Current working directory     | Workspace root directory.                     |
| `$ART_MD`          | `$WORKSPACE/checkouts/art-md` | Art MD implementation repository.             |
| `$ART_MD_PLANNING` | `$ARTIFICIALS/plan/md`        | Art MD planning package (this package).       |
| `$DOMAINS`         | `$WORKSPACE/.agents/domains`  | Agent domains (plans, work, operations, ...). |

## Summary

Inventory each construct's parts across the current layout, regroup them into one directory per construct, and keep the registry, exports, and codec round-trip behaviour unchanged.

## Context

### Upstream Work

| Kind      | Path                                                                         | Role                                                                                        |
| --------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Milestone | `$ART_MD_PLANNING/_roadmap/6-plan/milestone-art-constructs/milestone.md`     | Owns the constructs package; this plan is its gating first item.                            |
| Plan      | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-non-module-entities/plan.md` | Rescoped constructs extraction modelling; its docs IA stays open until this refactor lands. |

### Knowledge

::READ `$ART_MD/_guide.md` (Guide) — Repository setup, verification, and conventions.
::READ `$ART_MD/libs/constructs/knowledge/api.md` (Knowledge) — The Construct Factories API and current package surface.
::READ `$ART_MD/libs/constructs/src/registry.ts` (Source) — The open `ConstructMap` registry the refactor must keep stable.
::READ `$ART_MD_PLANNING/_roadmap/_architect.md` (Briefing) — Construct factory pattern and approach.

## Scope

Implementation work happens in `$ART_MD`. No behaviour change: this is a layout refactor whose outcome the docs IA and extractor design are defined against.

### (Scope) Package: Constructs

**Record:** `$ART_MD/libs/constructs/_records/package.art`

**Role:** Owns the construct factories, parsers, serializers, and types being co-located.

**Changes:**

- Inventory, per construct (`Document`, `FieldBlock`, `FieldInline`, `NaturalBlock`, `NaturalExpression`, `SectionBlock`, `Tag`), where its parts live today: factory, parser, to-mdast serializer, private types, tests, and knowledge.
- Regroup each construct's parts into one directory per construct, following the existing per-construct directory pattern under `libs/constructs/src/constructs/`.
- Decide during contextualisation which parts, if any, move across packages (`primitives`, `parser`, `serializer`, `codec`) versus only across directories within `constructs`; package boundaries and published entry points stay unchanged unless the inventory proves a part cannot be co-located in place.
- Keep `ConstructMap` registration, named factory exports, and package entry points stable; update imports accordingly.
- Move co-located tests and per-construct knowledge with their construct where the inventory shows them split.

**Dependencies:**

- None. This plan gates the rescoped extraction modelling and docs IA downstream.

## Execution Context

Executed from `$WORKSPACE/`. Implementation work happens in `$ART_MD` on branch `main`.

---

## Work

### Next

Draft only — no iterations, instructions, or commit blueprints yet. Next: contextualise (inventory part locations per construct and settle the package-boundary question), then draft the iterations with `write-plan` and delegate.

## Coordination

### Not In Scope

- **New constructs** — `milestone-art-constructs` phases 2–5 own the new construct set; this plan regroups the existing seven.
- **Documentation IA and extraction modelling** — defined after this refactor lands, in the rescoped Plan: Non-Module Entities (Artificials Web planning).
- **Public API or behaviour changes** — exports, registry shape, and serialization behaviour are preserved; defects found during the inventory are recorded as follow-ups, not fixed here.
- **Package renames or new packages** — publishing boundaries are a contextualisation decision; no new package is created by default.

### Evidence

- `milestone-art-constructs` Summary — each construct is a parser factory, a to-mdast serializer, and private types, today spread following the split library layout.
- Ergonomic Factories API plan — the seven named `create{Construct}` factories live in `libs/constructs/src/factories/public.ts` surface, separate from the construct directories.

### Findings

- None yet — the per-construct part inventory is the first contextualisation step.

### Decisions

- **Refactor before docs IA** — the constructs documentation information architecture and extractor design are not committed until each construct's parts are co-located (recorded 2026-12-30).
- **Tracked in the Art MD roadmap** — this plan is tracked by `milestone-art-constructs` in `$ART_MD_PLANNING`, not by the Artificials Web milestone.

### Follow Ups

- Define the constructs docs IA against the co-located layout, then finalise the rescoped extraction modelling plan.
- Record any behaviour defects the inventory surfaces as follow-up plans; do not fold fixes into the move.

### Feedback

- None.
