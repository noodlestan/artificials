# Milestone: Rooms PoC

**ID:** `rooms-poc`

**Status:** `WORKING`

**Template:** `$DOMAINS/milestones/templates/milestone.tart`

**Has Context File:** `FALSE`

**Skill:** `write-milestone`

**Purpose:** Prove an agent-facing Rooms Tool that sends envelopes between sessions and lists identities, opencode-first.

**Description:** Milestone record with 1 phase and 6 downstream plans, coordinated within `$ART_ROOMS_PLANNING`.

## Mandatory Reading

::READ `$DOMAINS/milestones/structures/milestone.art` (Structure) — Defines the milestone structure and nested types.

---

## Path Variables

| Variable              | Resolved Path                                    | Purpose                                     |
| --------------------- | ------------------------------------------------ | ------------------------------------------- |
| `$WORKSPACE`          | Current working directory                        | Workspace root directory                    |
| `$DOMAINS`            | `$WORKSPACE/.agents/domains`                     | Domain resources directory                  |
| `$ARTIFICIALS`        | `$WORKSPACE/checkouts/artificials`               | Planning repository                         |
| `$ART_ROOMS_PLANNING` | `$ARTIFICIALS/plan/rooms`                        | The Art Rooms planning package              |
| `$ART_ROOMS`          | `$WORKSPACE/checkouts/art-rooms`                 | Art Rooms implementation repository         |
| `$ART_ROOMS_POC`      | `$ART_ROOMS/cli/rooms-poc`                       | The Rooms POC package and its knowledge     |
| `$ART_RELAYBOARD`     | `$WORKSPACE/checkouts/art-boards/cli/relayboard` | Scaffold clone source (art-boards checkout) |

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

PoC only: the tool's command surface against one running opencode service, with identities held in memory by the long-running process and envelopes logged to stderr. No multi-manager adapters, no web UI, no publish.

## Phases

| Index | Name           | Status    |
| ----- | -------------- | --------- |
| 1     | Rooms Tool MVP | `WORKING` |

### Phase: 1 — Rooms Tool MVP

**Goal:** `send envelope` and `list identities` work end-to-end against a running opencode server.

**Description:** Scaffold (DONE: `@art-rooms/poc` package skeleton at `cli/rooms-poc`), then implement the command surface over the opencode server API, and capture the use cases, connection design, and error contract in knowledge.

**Status:** `WORKING`

**Dependencies:**

- Opencode server API availability and version compatibility.

## Items:

| Phase | Resource / Record                                                                                                        | Status    |
| ----- | ------------------------------------------------------------------------------------------------------------------------ | --------- |
| 1     | Plan: Register Art Rooms In Ecosystem `$ART_ROOMS_PLANNING/_backlog/1-done/plan-register-art-rooms-in-ecosystem/plan.md` | `DONE`    |
| 1     | Plan: Scaffold Rooms PoC `$ART_ROOMS_PLANNING/_backlog/1-done/plan-scaffold-rooms-poc/plan.md`                           | `DONE`    |
| 1     | Plan: Client Wrapper Research `$ART_ROOMS_PLANNING/_backlog/1-done/plan-client-wrapper-research/plan.md`                 | `DONE`    |
| 1     | Plan: Command Surface `$ART_ROOMS_PLANNING/_backlog/3-now/plan-command-surface/plan.md`                                  | `WORKING` |
| 1     | Plan: Consolidate PoC `$ART_ROOMS_PLANNING/_backlog/4-next/plan-consolidate-poc/plan.md`                                 | `DRAFT`   |
| 1     | Plan: Rooms Skill `$ART_ROOMS_PLANNING/_backlog/4-next/plan-rooms-skill/plan.md`                                         | `DRAFT`   |

## Work

### Next

- Plan: Command Surface iterations 1–3 `DONE`; refine iteration 4 (`errors-and-verification`) into instructions, then implement it. Plan: Consolidate PoC and Plan: Rooms Skill are drafted downstream (`DRAFT`, in that order).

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

- Registration DONE — workspace records commit `8a6dbd6`; peer check passes with no findings.
- Scaffold DONE — `@art-rooms/poc` skeleton committed locally in art-rooms (`65401f6`, `22a7ba6`, `3851444`, `0509d05`, policy `NOPUSH`); package lint/build/unit tests pass.

### Findings

- None yet.

### Decisions

- **Opencode first, contract neutral** — opencode is the only backend for the PoC; envelope semantics are not re-implemented by the tool.
- **Rooms server terminology** — the long-running component is the rooms server; knowledge and code align to server semantics under Plan: Consolidate PoC (`server-terminology` iteration), not by ad-hoc renames.
- **Long-running process, in-memory state** — the PoC process attaches to the running opencode service, tracks identities in memory (derived at creation/attach, lost on restart), and uses a single constant internal room; no database, no web UI, no server launching.

### Knowledge to Update

- None — PoC knowledge rewritten and package guide linked (`docs(rooms-poc)`); product ADRs renamed to Art Rooms (`docs(art-rooms)`).

### Follow Ups

- None yet.

### Feedback

- None yet.
