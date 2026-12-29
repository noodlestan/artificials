# Milestone: Rooms PoC

**ID:** `rooms-poc`

**Status:** `DRAFT`

**Template:** `$DOMAINS/milestones/templates/milestone.tart`

**Has Context File:** `FALSE`

**Skill:** `write-milestone`

**Purpose:** Prove an agent-facing Rooms Tool that sends envelopes between sessions and lists identities, opencode-first.

**Description:** Milestone record with 1 phase and 1 downstream plan, coordinated within `$ART_ROOMS`.

## Mandatory Reading

::READ `$DOMAINS/milestones/structures/milestone.art` (Structure) — Defines the milestone structure and nested types.

---

## Path Variables

| Variable              | Resolved Path                      | Purpose                                                |
| --------------------- | ---------------------------------- | ------------------------------------------------------ |
| `$WORKSPACE`          | Current working directory          | Workspace root directory                               |
| `$DOMAINS`            | `$WORKSPACE/.agents/domains`       | Domain resources directory                             |
| `$ARTIFICIALS`        | `$WORKSPACE/checkouts/artificials` | Planning repository                                    |
| `$ART_ROOMS_PLANNING` | `$ARTIFICIALS/plan/rooms`          | The Art Rooms planning package                         |
| `$ART_ROOMS`          | `$WORKSPACE/checkouts/art-rooms`   | Art Rooms implementation repository                    |
| `$ART_ROOMS_POC`      | `$ART_ROOMS/cli/rooms-poc`         | The Rooms POC package and its knowledge                |
| `$ART_RELAYBOARD`     | `$ART_ROOMS/cli/relayboard`        | Scaffold clone source and sibling CLI layout reference |

## Summary

Deliver a working Rooms PoC: `send envelope` resolves a session identity, creates an opencode session with the requested model params when the receiver is unknown, delivers the envelope, and returns an identity object for the receiver; `list identities` lists what the tool knows. Opencode is the only supported agent manager and agent server for the PoC, while the tool contract stays manager-neutral.

## Context

### Upstream Work

| Kind        | Path                                                 | Role                                                      |
| ----------- | ---------------------------------------------------- | --------------------------------------------------------- |
| Skill       | `$WORKSPACE/.agents/skills/envelopes/SKILL.md`       | Source of truth for the envelope contract and identities. |
| Skill       | `$WORKSPACE/.agents/skills/coordinate-work/SKILL.md` | Coordination briefings, identities, and model selection.  |
| Parking Lot | `$ART_ROOMS_PLANNING/_roadmap/_parking-lot.md`       | Project-level actionables and pending questions.          |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions.
- `render-template` — Renders milestone and downstream work-item artefacts.

### Domains

| Domain / Path                                 | Description                                                                  |
| --------------------------------------------- | ---------------------------------------------------------------------------- |
| Domain: Roadmaps `$DOMAINS/roadmaps/index.md` | Roadmapping lifecycle for discovering, strategising, and coordinating work.  |
| Domain: Plans `$DOMAINS/plans/index.md`       | Planning lifecycle for contextualising, drafting, planning, and integrating. |

### Knowledge

::READ `$ART_ROOMS_PLANNING/_guide.md` (Guide) — Repository layout, records, conventions, setup, and verification.

::READ `$ART_ROOMS_POC/knowledge/index.md` (Knowledge Index) — Tool overview, ADRs, and design documents.

## Scope

PoC only: the tool's command surface against one opencode server, with identities derived from the server and envelopes logged to stdout. No multi-manager adapters, no web UI, no publish.

## Phases

| Index | Name           | Status  |
| ----- | -------------- | ------- |
| 1     | Rooms Tool MVP | `DRAFT` |

### Phase: 1 — Rooms Tool MVP

**Goal:** `send envelope` and `list identities` work end-to-end against a running opencode server.

**Description:** Scaffold the package as a clone of `cli/relayboard`, implement the command surface over the opencode server API, and capture the use cases, connection design, and error contract in knowledge.

**Status:** `DRAFT`

**Dependencies:**

- Opencode server API availability and version compatibility.

## Items:

| Phase | Resource / Record                                                                              | Status  |
| ----- | ---------------------------------------------------------------------------------------------- | ------- |
| 1     | Plan: Scaffold Rooms PoC `$ART_ROOMS_PLANNING/_backlog/4-next/plan-scaffold-rooms-poc/plan.md` | `DRAFT` |

## Work

### Next

- Refine the scaffold plan, then draft the command-surface plan.

### Blockers

- None.

---

## Operating Instructions

### Setting Up

**Purpose:** Prepare the repository environment.

**Instructions:** Run from `$ART_ROOMS`:

```bash
npm ci
```

### Writing Commit Message

**Purpose:** Follow workspace commit conventions.

**Instructions:** Read `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and follow `$WORKSPACE/_guide.md`.

### Verifying Completion

**Purpose:** Verify repository formatting and package CI.

**Instructions:** Run from `$ART_ROOMS`:

```bash
npm run lint
```

Package-level `npm run ci` applies once the package exists.

---

## Coordination

### Not In Scope

- **Multi-manager adapters** — only opencode is supported for the PoC, on both the installation and the agent-server sides; other managers stay behind the same tool contract later.
- **Web UI / TUI** — the tool is agent-facing and CLI-only.
- **npm publish** — the PoC is never published.

### Evidence

- None yet.

### Findings

- None yet.

### Decisions

- **Opencode first, contract neutral** — opencode is the only backend for the PoC; envelope semantics are not re-implemented by the tool.
- **Stateless script over a daemon** for the MVP; a persistent CLI is only justified later by caching, history, or non-opencode backends.

### Knowledge to Update

- `$ART_ROOMS_POC/knowledge/index.md` — link the ADRs and design documents as they land.
- `$ART_ROOMS_PLANNING/_roadmap/index.md` — free-form roadmap scope and ideas beyond the MVP.

### Follow Ups

- None yet.

### Feedback

- None yet.
