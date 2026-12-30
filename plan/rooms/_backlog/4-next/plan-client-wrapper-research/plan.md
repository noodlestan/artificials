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

Research, investigate, and document the opencode client transport before any command code is planned. The installed server (v2.2.5), the published SDK (`1.19.6`), and the docs do not agree: verified list/create/get/delete work over `/api` with basic auth, but prompt delivery returns 404 and the SDK spawn helper times out. This plan finds one stable, verified combination, designs the client wrapper interface around it, and records the decisions in knowledge. Switching the opencode server version is in scope.

## Context

### Upstream Work

| Kind      | Path                                                                       | Role                                                   |
| --------- | -------------------------------------------------------------------------- | ------------------------------------------------------ |
| Milestone | `$ART_ROOMS_PLANNING/_roadmap/3-now/milestone-rooms-poc/milestone.md`      | Parent milestone.                                      |
| Spike     | `$ART_ROOMS_POC/knowledge/design/opencode.md` (Spike Findings, 2026-12-30) | Starting evidence; superseded by this plan's research. |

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

- Inventory the moving parts: installed `opencode` binary versions available (local install, release channels), `@opencode-ai/sdk` dist-tags/builds, and the matching published docs. Record the version matrix considered.
- Evaluate candidate combinations, in this order of preference:
  1. A stable published pair: a server version and SDK build whose types/docs describe the same API (switching the server version to achieve this is explicitly allowed).
  2. Direct HTTP against the already-verified `/api` surface, if a working prompt route can be identified on the installed server (inspect the server's own route/OpenAPI surface).
  3. Snapshot/dev SDK builds matching the installed server, only if neither stable option verifies.
- For each candidate, run the same verification protocol against an isolated server instance (scratch data directory; never mutate the user's live session store): health, session list, create (title/metadata/agent/model), prompt delivery observed end-to-end, get/delete cleanup, and error shapes for unknown session and invalid model.
- Assess server-version switching risks (session store compatibility, config/auth differences) and record the mitigation (isolated data dir for spikes; what switching would mean for a developer machine).
- Decide and document in `knowledge/design/opencode.md`: chosen server version, SDK pin (or direct-HTTP decision), base path and auth, spawn-vs-external lifecycle (including password capture if spawning), and the resolved prompt transport. Replace the spike-findings section with the verified surface.
- Record the transport decision as a new decision in `knowledge/adr/opencode.md` (status, context, decision, consequences), superseding or qualifying the earlier SDK-adoption decision as needed.
- Specify the client wrapper interface in `knowledge/design/opencode.md`: operations (connect/spawn, health, list, create, get, delete, deliver), parameters including model/variant/agent mapping, result and error mapping onto the `design/errors.md` taxonomy, and config inputs. This specification is the contract the command-surface plan implements against; no wrapper code is written in this plan.

**Dependencies:**

- None. This plan blocks Plan: Command Surface.

#### Commits:

| ID                            | Repository / Checkout / Branch        | Policy   | Hash      | Status      |
| ----------------------------- | ------------------------------------- | -------- | --------- | ----------- |
| `document-transport-research` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `956d3bf` | `COMMITTED` |
| `document-wrapper-design`     | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `4bfd7ac` | `COMMITTED` |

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

- Version matrix and end-to-end verification recorded in `$ART_ROOMS_POC/knowledge/design/opencode.md` (Research Findings): the matched `opencode-ai@1.19.6` server + `@opencode-ai/sdk@1.19.6` pair verifies list/create/get/delete/prompt (explicit model, variant, agent, `noReply`) and `config.providers()` validation; opencode v2.2.5 prompt routes 404 against SDK 1.19.6.
- Transport decision recorded in `$ART_ROOMS_POC/knowledge/adr/opencode.md` (Pin The Matched 1.19.6 Server And SDK Pair); wrapper interface specified in `design/opencode.md` (Client Wrapper Specification).
- Commits `956d3bf`, `4bfd7ac` in `$ART_ROOMS` (local, policy `NOPUSH`).
- Follow-up evaluation same day: `@opencode/sdk@2.7.0` embedded and `@opencode/client@2.7.0` network candidates recorded in `design/opencode.md` (V2 Evaluation); neither verified for PoC CLI semantics — commits `328c56a`, `f10e479`.

### Findings

- SDK `1.19.6` (latest) does not describe the v2.2.5 server API; the server auto-generates a password printed at startup and binds a random port.
- On v1, model/agent/variant are per-prompt parameters (create accepts only `title`/`parentID`); prompting without an explicit model failed in the spike environment.
- Prompting with an unknown model surfaces server-side as `ProviderModelNotFoundError` but reaches the SDK as a generic `UnknownError` with a ref.

### Decisions

- **Research before planning** — the command surface is split into its own later plan, fully planned only from this plan's verified knowledge.
- **Version switching is allowed** — prefer a stable server/API/SDK combination over heroic workarounds on a mismatched pair.

### Knowledge to Update

- `$ART_ROOMS_POC/knowledge/design/opencode.md` — verified surface, chosen combination, wrapper specification.
- `$ART_ROOMS_POC/knowledge/adr/opencode.md` — transport decision.

### Follow Ups

- None.

### Feedback

- None.
