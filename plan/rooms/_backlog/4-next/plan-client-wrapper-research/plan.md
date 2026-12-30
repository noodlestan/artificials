# Plan: Client Wrapper Research

**ID:** `client-wrapper-research`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Locate a stable opencode server/API/SDK combination and design the PoC client wrapper, producing the decisions the command-surface plan depends on.

**Description:** Plan record with 1 iteration, executed within `$ART_ROOMS_POC`.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Defines the plan structure and nested types.

---

## Path Variables

| Variable              | Resolved Path                      | Purpose                               |
| --------------------- | ---------------------------------- | ------------------------------------- |
| `$WORKSPACE`          | Current working directory          | Workspace root directory              |
| `$ARTIFICIALS`        | `$WORKSPACE/checkouts/artificials` | Planning repository                   |
| `$ART_ROOMS_PLANNING` | `$ARTIFICIALS/plan/rooms`          | The Art Rooms planning package        |
| `$ART_ROOMS`          | `$WORKSPACE/checkouts/art-rooms`   | Art Rooms implementation repository   |
| `$ART_ROOMS_POC`      | `$ART_ROOMS/cli/rooms-poc`         | The Art Rooms PoC package (throwaway) |

## Summary

Research, investigate, and document the opencode client transport before any command code is planned: how to attach to a running opencode service, identify its sessions, and deliver messages they process. This plan verifies the documented client against the installed server, designs the client wrapper interface around it, and records the decisions in knowledge.

## Context

### Upstream Work

| Kind      | Path                                                                     | Role                                      |
| --------- | ------------------------------------------------------------------------ | ----------------------------------------- |
| Milestone | `$ART_ROOMS_PLANNING/_roadmap/3-now/milestone-rooms-poc/milestone.md`    | Parent milestone.                         |
| Spike     | `$ART_ROOMS_POC/knowledge/design/opencode.md` (Verification, 2026-12-30) | Verified attach/identify/deliver surface. |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions.

### Knowledge

::READ `$ART_ROOMS_POC/knowledge/design/opencode.md` (Design) — Connection, operations, identity mapping, spike findings. Relevant for Executing Work Step.

::READ `$ART_ROOMS_POC/knowledge/adr/opencode.md` (ADR group) — Opencode-only backend and SDK adoption decisions. Relevant for Executing Work Step.

## Scope

Research and design only. No command implementation, no dependencies added to the package, no second plan drafted. Spike code lives outside the package (scratch) and is not committed unless retained as a test fixture with a recorded reason.

## Iterations

| Index | Name                | Status  |
| ----- | ------------------- | ------- |
| 1     | research-and-design | `DRAFT` |

### Iteration: 1 — research-and-design

**Id:** `research-and-design`

**Status:** `DONE`

**Purpose:** One verified server/API/SDK combination and a designed client wrapper, recorded as decisions the command-surface plan can be fully planned from.

**Description:** Evaluate candidate combinations, verify each end-to-end (including prompt delivery), select one stable combination, and specify the wrapper interface and lifecycle.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inventory the moving parts: the installed `opencode` service (version, registration), the documented client packages and their matching server generations, and the published docs. Record the version matrix considered.
- Evaluate candidate client surfaces, in this order of preference:
  1. The documented network client against the already-running service (discovery/registration attach).
  2. Direct HTTP against the service, if a documented client cannot verify prompt processing.
  3. Embedded hosting or snapshot/dev builds, only if neither network option verifies.
- For each candidate, run the same verification protocol with disposable probe sessions (recognisable titles, deleted afterwards; never mutate the user's live sessions): attach, version check, session list, create (title/metadata/agent/model), prompt delivery observed end-to-end (processing, not just acknowledgement), get/delete cleanup, and error shapes for unknown session and invalid model.
- Decide and document in `knowledge/design/opencode.md`: chosen client pin, attach mechanism and auth, server version expectation, and the resolved prompt transport with its acknowledgement-vs-processing semantics.
- Record the transport decision as a new decision in `knowledge/adr/opencode.md` (status, context, decision, consequences).
- Specify the client wrapper interface in `knowledge/design/opencode.md`: operations (attach, version check, list, create, get, delete, deliver, confirm), parameters including model/variant/agent mapping, result and error mapping onto the `design/errors.md` taxonomy, and config inputs. This specification is the contract the command-surface plan implements against; no wrapper code is written in this plan.

**Dependencies:**

- None. This plan blocks Plan: Command Surface.

#### Commits:

| ID                            | Repository / Checkout / Branch        | Policy   | Hash      | Status      |
| ----------------------------- | ------------------------------------- | -------- | --------- | ----------- |
| `document-transport-research` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `428d133` | `COMMITTED` |
| `document-wrapper-design`     | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `faca336` | `COMMITTED` |

##### Commit: `document-transport-research`

**Repository:** Art Rooms

**Message:**

docs(rooms-poc): Record opencode server and SDK version research.

##### Commit: `document-wrapper-design`

**Repository:** Art Rooms

**Message:**

docs(rooms-poc): Specify the opencode client wrapper and transport decision.

## Work

### Next

- Closed out. Plan: Command Surface can now be fully planned from the verified knowledge (see its refined iteration 1).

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

**Purpose:** Verify the knowledge updates are formatted and the evidence is reproducible.

**Instructions:** Run from `$ART_ROOMS`:

```bash
npm run lint
```

All steps MUST pass.

---

## Coordination

### Not In Scope

- **Command implementation** — no CLI code, no dependency pins in the package; the command-surface plan depends on this plan's decisions.
- **Changing the installed opencode for the user** — version switching is evaluated and recommended here, executed only as an isolated spike (scratch data directory), not as a machine-wide change.

### Evidence

- End-to-end verification recorded in `$ART_ROOMS_POC/knowledge/design/opencode.md` (Verification): `Service.discover()` attaches to the running 2.2.5 service; list/create/get/prompt verified including idempotent re-send, busy-session steer/queue semantics, and confirmed processing (ack ≠ delivery).
- Transport decision recorded in `$ART_ROOMS_POC/knowledge/adr/opencode.md` (Adopt `@opencode/client` With Service Discovery); wrapper interface specified in `design/opencode.md` (Client Wrapper Specification).
- Commits `428d133`, `faca336` in `$ART_ROOMS` (local, policy `NOPUSH`).

### Findings

- The v2 API is experimental — exact client pinning plus a startup version check contain the risk.
- Events are live-only with no replay; a long-running CLI resyncs via inbox/message/active polls after reconnects.
- Sessions in `--standalone`/`--server` processes are invisible to service discovery; titles are mutable, non-unique and wildcard-prone as search terms.

### Decisions

- **Research before planning** — the command surface is split into its own later plan, fully planned only from this plan's verified knowledge.
- **Attach, don't spawn** — the CLI discovers and attaches to the running background service, verifies its version, and never stops it; no server lifecycle management in the PoC.

### Knowledge to Update

- `$ART_ROOMS_POC/knowledge/design/opencode.md` — verified surface, chosen combination, wrapper specification.
- `$ART_ROOMS_POC/knowledge/adr/opencode.md` — transport decision.

### Follow Ups

- None.

### Feedback

- None.
