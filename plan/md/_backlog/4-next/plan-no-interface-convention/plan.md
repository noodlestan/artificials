# Plan: No-Interface Convention (Art MD + Conventions)

**ID:** `no-interface-convention`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Skill:** `write-plan`

**Purpose:** Apply the No-Interface convention to the art-md codebase where possible, and rework the convention itself so interfaces are allowed where a `type` cannot do the job.

**Description:** Draft skeleton (2027-01-01) from the sequenced follow-up in `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Sequenced — Apply the No-Interface convention..."), now unblocked because the docs audit and Extraction Corrections programme are DONE (production live). Refinement is delegated planning work (agent-planner sub-agent); this draft records the recon already done so the refinement starts from evidence.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

## Summary

Recon (2027-01-01): only **7 interfaces** in published art-md sources (`libs/*/src`, excl. private/test) — 5 primitives (`ArtCodec`, `ParseResult`, `SerializeResult`, `ArtContentSource`, `ArtDocumentSource`: plain shapes, no `implements` usages found) and 2 constructs maps (`BlockConstructMap`, `InlineConstructMap`) which are **intentional declaration-merging interfaces**, already tagged `@conventions-ignore`, and must stay interfaces. 7 more interface declarations exist under private/test/cli (14 total in repo). The convention lives in `@noodlestan/conventions-typescript` (`checkouts/conventions/packages/typescript`, `art/src/types.md`); art-md consumes it only as a root devDependency (`0.2.0`).

## Context

### Upstream Work

| Kind        | Path                                                                                                              | Role                                                              |
| ----------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Parking Lot | `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, sequenced No-Interface item + Extraction Corrections entry) | Source item + locked sequencing (before Docs Sidebar)             |
| Audit       | `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/non-module-entities__audit-art-md-docs.md`    | Interface extraction/render history (now fixed upstream)          |
| Convention  | `$CONVENTIONS/packages/typescript/art/src/types.md` (Convention: No Interface)                                    | Text to rework; consumer pin `@noodlestan/conventions-typescript` |
| Milestone   | `$ART_MD_PLANNING/_roadmap/6-plan/milestone-art-constructs/milestone.md`                                          | Tracks this plan (item added on authoring)                        |

## Scope

### (Scope) Conventions: `@noodlestan/conventions-typescript`

- Rework Convention: No Interface → prefer `type`, explicitly allow interface where required (declaration merging as the canonical case); audit `art/src/*.md` for interface examples in Prefer position (`types.md` line 14 is under Avoid; `explicit-code.md` lines 135/145 to classify) and correct contradictions.
- Release mechanics to detail in refinement: version bump + CHANGELOG in `checkouts/conventions`, release commit (`package.json`+`CHANGELOG.md`) then lockfile commit, **publish pause for the user**, then art-md root pin bump.

### (Scope) Project: Art MD

- Convert each published-source interface to `type` **where possible** (preliminary: the 5 primitives interfaces); keep + justify exceptions (the 2 merging maps stay, `@conventions-ignore` retained).
- Decide scope for the 7 additional private/test/cli interfaces during refinement.
- Regenerate meta and republish only packages whose artefacts materially change (expected: primitives only), with the standard release-commit → lockfile-commit → publish-pause pattern.

### Out of Scope

- Website consumption/deploy after republish (downstream step via artificials-web planning; refinement decides whether it is a final iteration here or a recorded handoff).
- The `unknown` constant-types content fix (parked separately in the artificials-web lot).

## Work

### Next

Draft only. Next: refine with `write-plan` (delegated `agent-planner` sub-agent) into iterations/instructions covering: interface inventory + per-interface convert/exempt classification with reasons, conventions contradiction audit + exact replacement text, conventions release sequence, conversion iteration(s), meta regen + republish determination, and the website handoff. Present refined plan for user review before any execution.

### Blockers

- None for drafting. Execution pauses: conventions publish, then art-md publish.
