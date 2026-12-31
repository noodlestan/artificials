# Plan: Extraction Corrections (Purrfiles)

**ID:** `purrfiles-extraction-corrections`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Skill:** `write-plan`

**Purpose:** Wire the corrected purrception extraction (interfaces, typed arrow consts, `constant` kind) into the purrfiles entity model and extractors, including a package-level constants slot for decided D3.

**Description:** Draft skeleton (2026-12-31) from the Art MD three-layer docs audit (corrections 1, 3, 4, 6). Tracked **here in md planning** per user (no backlog created in the purrfiles repo); cross-repo programme registered in `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Programme — Extraction Corrections"). Refinement is delegated planning work — see that entry for the assignment.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

## Summary

Consumes `@purrception/lang-ts`/`lang-ts-extract` corrections: interfaces must flow through `getEntityTypes` into rendered type lists with descriptions intact; constants must be extracted by the module extractor (their files already route through the functions bucket) and surfaced in meta; package-root constants (registries) need a meta slot so the website can render decided D3 package-index sections.

## Context

### Upstream Work

| Kind        | Path                                                                                                           | Role                                                    |
| ----------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- |
| Parking Lot | `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, Extraction Corrections programme)                        | Cross-repo tracker + dependency order                   |
| Audit       | `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/non-module-entities__audit-art-md-docs.md` | Corrections 1–6 with evidence                           |
| Plan        | `checkouts/purrception/_backlog/4-next/plan-extraction-corrections/plan.md`                                    | Predecessor: guard split, JSDoc plumbing, constant kind |
| Milestone   | `$ART_MD_PLANNING/_roadmap/6-plan/milestone-art-constructs/milestone.md`                                       | Tracks this plan (item added on authoring)              |

## Scope

### (Scope) Package: purrfiles-entities

- `getEntityTypes` interface inclusion: behaviour test proving interface declarations (with descriptions) are returned for rendering once the widened guard lands.
- Meta model: module-level constant declarations in entity data; package-level constants slot (shape to settle in refinement — sub-decision recorded in the programme entry).

### (Scope) Package: purrfiles-extract

- Wire `program.extractConstants` (or successor API) into the module extractor composition for `constants.ts` files; expose package-root constants extraction for consumer `extract.ts` scripts if the slot lands.
- Tests/fixtures in existing vendored-fixture style.

### Out of Scope

- Rendering components (noodlestan-web/purrtrait plans), art-md source/meta regeneration (md extraction-corrections plan).

## Work

### Next

Draft only. Next: contextualise and draft iterations/instructions with `write-plan` (delegated planning; assignment in the md parking lot programme entry) — after the purrception plan's model/API contract is drafted. Publish pause after executions, before art-md/website consumption.

### Blockers

- Package-level constants meta slot shape (D3 sub-decision) to settle during refinement.
