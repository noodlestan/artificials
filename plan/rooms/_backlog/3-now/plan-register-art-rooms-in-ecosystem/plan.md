# Plan: Register Art Rooms In Ecosystem

**ID:** `register-art-rooms-in-ecosystem`

**Status:** `PLANNING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Skill:** `write-plan`

**Purpose:** Register `Project: Art Rooms`, `Repository: Art Rooms`, and `Namespace: Art Rooms` across the ecosystem records, and make the repository public.

**Description:** Plan record with 2 iterations, executed within `$ART_ROOMS` and the workspace records.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Defines the plan structure and nested types.

---

## Path Variables

| Variable              | Resolved Path                      | Purpose                                                         |
| --------------------- | ---------------------------------- | --------------------------------------------------------------- |
| `$WORKSPACE`          | Current working directory          | Workspace root directory                                        |
| `$ARTIFICIALS`        | `$WORKSPACE/checkouts/artificials` | Planning repository                                             |
| `$ART_ROOMS_PLANNING` | `$ARTIFICIALS/plan/rooms`          | The Art Rooms planning package                                  |
| `$ART_ROOMS`          | Provided with prompt.              | Art Rooms repository. Example: `$WORKSPACE/checkouts/art-rooms` |

## Summary

Register the Art Rooms project, repository, and namespace with their owner chain so the ecosystem resolves them, and confirm the GitHub repository is public with the records pointing at it.

## Context

### Upstream Work

| Kind        | Path                                                                  | Role                                |
| ----------- | --------------------------------------------------------------------- | ----------------------------------- |
| Milestone   | `$ART_ROOMS_PLANNING/_roadmap/3-now/milestone-rooms-poc/milestone.md` | Parent milestone.                   |
| Parking Lot | `$ART_ROOMS_PLANNING/_backlog/_parking-lot.md`                        | Tracks the registration actionable. |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions.

### Knowledge

::READ `$ART_ROOMS_PLANNING/_guide.md` (Guide) — Records management layout. Relevant for Planning Work Item.

## Scope

Ecosystem record registration and repository visibility. No package or feature changes.

## Iterations

| Index | Name                      | Status  |
| ----- | ------------------------- | ------- |
| 1     | register-umbrella-records | `DRAFT` |
| 2     | make-repo-public          | `DRAFT` |

### Iteration: 1 — register-umbrella-records

**Purpose:** The Art Rooms project and repository are registered under their umbrella owner and verified in the workspace records.

**Status:** `DRAFT`

### Iteration: 2 — make-repo-public

**Purpose:** The GitHub repository is public and every record's remote and consumer references resolve to it.

**Status:** `DRAFT`

## Work

### Next

- Refine the iterations, then write implementation instructions.

### Blockers

- None.

---

## Coordination

### Not In Scope

- **Package publishing** — belongs to Plan: Publish Whiteboard CLI.

### Decisions

- None yet.

### Feedback

- None.
