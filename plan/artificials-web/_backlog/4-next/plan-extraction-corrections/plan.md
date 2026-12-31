# Plan: Extraction Corrections (Art MD Website)

**ID:** `extraction-corrections`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Skill:** `write-plan`

**Purpose:** Consume the corrected extraction pipeline in the Art MD Website: pin bumps, decided-D3 package-index sections (registries/contract types), full verification, and a production deploy.

**Description:** Draft skeleton (2026-12-31) from the Art MD three-layer docs audit (corrections 1, 4, 6 + decided D3). Cross-repo programme registered in `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Programme — Extraction Corrections"). Refinement is delegated planning work — see that entry for the assignment.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

## Summary

The website is the last consumer in the chain: bump `@art-md/*` meta pins and `@noodlestan/astro-docs` (ConstantsSection) pin, render constants and package-level registries/contract types per decided D3, verify every audit correction against the built site (interface headings/descriptions, `BLOCK_TYPES` anchor, parser-factory descriptions, `ParseContext` link), then deploy production.

## Context

### Upstream Work

| Kind        | Path                                                                                                           | Role                                                                   |
| ----------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Parking Lot | `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, Extraction Corrections programme)                        | Cross-repo tracker + dependency order                                  |
| Audit       | `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/non-module-entities__audit-art-md-docs.md` | Corrections 1–6 + decided D3 (plan-non-module-entities, Decisions)     |
| Milestone   | `$ARTIFICIALS_WEB_PLANNING/_roadmap/3-now/milestone-art-md-hello-word/milestone.md` Phase 4                    | Tracks this plan; also tracks purrception/purrtrait plans in programme |
| Plan        | `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md`                                         | Predecessor: art-md meta regeneration + republish                      |

## Scope

### (Scope) Application: Art MD Website

- Pin bumps: `@art-md/*` meta versions in `meta-docs.config.mts`; `@noodlestan/astro-docs` for `ConstantsSection`.
- Wire `ConstantsSection` into module/construct pages; D3 package-index sections for registries/contract types from the package constants slot (if the purrfiles plan lands it — else record the gap/blocker explicitly).
- Verification build (page/symbol/anchor checks per audit corrections) and production deploy per `_records/production-environment.art`, with user confirmation at the deploy step.

### Out of Scope

- Sidebar/search/symbol-links plans (sequenced after this programme in Phase 4), interface→`type` convention application (md planning follow-up).

## Work

### Next

Draft only. Next: contextualise and draft iterations/instructions with `write-plan` (delegated planning; assignment in the md parking lot programme entry) — after art-md meta republishing and astro-docs publishing.

### Blockers

- Published `@art-md/*` meta with corrected extraction; published astro-docs with `ConstantsSection`.
