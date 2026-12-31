# Plan: Extraction Corrections (Art MD)

**ID:** `extraction-corrections`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Skill:** `write-plan`

**Purpose:** Fix the stale `{@link}` token in parser source, consume the corrected extractors, regenerate all package meta, and republish so the website renders complete documentation.

**Description:** Draft skeleton (2026-12-31) from the Art MD three-layer docs audit (corrections 1–5 touchpoints in art-md). Cross-repo programme registered in `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Programme — Extraction Corrections"). Refinement is delegated planning work — see that entry for the assignment.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

## Summary

Art-md is the consumer/producer hinge: its `extract.ts` compositions (module extractor everywhere, construct extractor in constructs) must pick up the corrected `@noodlestan/purrfiles-extract`, meta must be regenerated for all five packages, and the one stale link token in parser source must point at the qualified `parser/context` entity. Republishing pauses for the user between meta regeneration and website consumption.

## Context

### Upstream Work

| Kind        | Path                                                                                                           | Role                                                       |
| ----------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Parking Lot | `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, Extraction Corrections programme)                        | Cross-repo tracker + dependency order                      |
| Audit       | `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/non-module-entities__audit-art-md-docs.md` | Corrections 1–6; re-run evidence defines "done" here       |
| Plan        | `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections/plan.md`                               | Predecessor: purrfiles wiring incl. package constants slot |
| Milestone   | `$ART_MD_PLANNING/_roadmap/6-plan/milestone-art-constructs/milestone.md`                                       | Tracks this plan                                           |

## Scope

### (Scope) Repositories: art-md

- Source fix: `{@link @art-md/primitives:context#ParseContext}` → `{@link @art-md/primitives:parser/context#ParseContext}` in parser (`parse.ts` public occurrences; `private/` occurrences are hygiene in the same pass).
- Bump `@noodlestan/purrfiles-extract` pins in the five libs; regenerate `dist/meta.json` per package (only packages whose meta materially changes get version bumps + republish pauses).
- Verification pass: re-run the audit's L1↔L2 comparison — interface descriptions present, 4 parser-factory descriptions present, `BLOCK_TYPES` declared, no stale tokens.

### Out of Scope

- Interface→`type` conversion / conventions rework (sequenced follow-up plan in md planning, after this programme), website rendering (artificials-web plan).

## Work

### Next

Draft only. Next: contextualise and draft iterations/instructions with `write-plan` (delegated planning; assignment in the md parking lot programme entry) — after purrception/purrfiles/noodlestan-web/purrtrait plans are drafted and their packages published.

### Blockers

- Corrected `@noodlestan/purrfiles-extract` must be published (purrfiles plan) before pin bumps.
