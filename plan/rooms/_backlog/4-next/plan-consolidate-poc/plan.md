# Plan: Consolidate PoC

**ID:** `consolidate-poc`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Close out the PoC coherently: align knowledge and code to rooms server semantics, and evaluate how the CLI and server are distributed beyond the PoC.

**Description:** Plan record with 2 iterations, executed within `$ART_ROOMS_POC` after Plan: Command Surface completes.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Defines the plan structure and nested types.

---

## Path Variables

| Variable              | Resolved Path                                  | Purpose                               |
| --------------------- | ---------------------------------------------- | ------------------------------------- |
| `$WORKSPACE`          | Current working directory                      | Workspace root directory              |
| `$ARTIFICIALS`        | `$WORKSPACE/checkouts/artificials`             | Planning repository                   |
| `$ART_ROOMS_PLANNING` | `$ARTIFICIALS/plan/rooms`                      | The Art Rooms planning package        |
| `$ART_ROOMS`          | `$WORKSPACE/checkouts/art-rooms`               | Art Rooms implementation repository   |
| `$ART_ROOMS_POC`      | `$ART_ROOMS/cli/rooms-poc`                     | The Art Rooms PoC package (throwaway) |
| `$ART_WORKSPACE_CLI`  | `$WORKSPACE/checkouts/art-works/cli/workspace` | Layout and dependency reference       |

## Summary

The PoC calls its long-running component a "process" in code, CLI help text, log lines, and knowledge. The settled term is **rooms server**. This plan renames that component to server semantics across knowledge and code with no behaviour change, then evaluates — before any productizing — whether the future ships one CLI containing the server code or two distributions (a thin client CLI and the rooms server), given that every CLI invocation currently loads the server entry graph even when it only sends a message.

## Context

### Upstream Work

| Kind      | Path                                                                  | Role                                                                                                                         |
| --------- | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Milestone | `$ART_ROOMS_PLANNING/_roadmap/3-now/milestone-rooms-poc/milestone.md` | Parent milestone; this plan runs after Plan: Command Surface within it.                                                      |
| Plan      | `$ART_ROOMS_PLANNING/_backlog/3-now/plan-command-surface/plan.md`     | Blocking predecessor: the completed command surface (incl. the final error contract) is the baseline this plan consolidates. |
| Skill     | `$WORKSPACE/.agents/skills/envelopes/SKILL.md`                        | Envelope contract; unaffected by terminology or distribution changes.                                                        |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions.

### Knowledge

::READ `$ART_ROOMS_POC/knowledge/overview.md` (Knowledge) — PoC overview wording.

::READ `$ART_ROOMS_POC/knowledge/design/cli.md` (Design) — Command surface and endpoint wording.

::READ `$ART_ROOMS_POC/knowledge/design/opencode.md` (Design) — Process/server component description and verified surface.

::READ `$ART_ROOMS_POC/knowledge/design/errors.md` (Design) — Error taxonomy wording (`SERVER_ERROR` already uses server semantics).

::READ `$ART_ROOMS_POC/knowledge/adr/opencode.md` (ADR) — Transport decisions; terminology references only.

## Scope

Terminology alignment (knowledge + code) and a distribution evaluation with a recorded recommendation. No behaviour change, no package split implementation, no npm publish: the PoC is executed from the workspace and never published (see Decisions).

## Iterations

| Index | Name                    | Status  |
| ----- | ----------------------- | ------- |
| 1     | server-terminology      | `DRAFT` |
| 2     | distribution-evaluation | `DRAFT` |

Iteration detail below is drafted at outline level; refine each iteration just-in-time before executing it.

### Iteration: 1 — server-terminology

**Id:** `server-terminology`

**Status:** `DRAFT`

**Purpose:** Knowledge and code consistently call the long-running component the rooms server.

**Description:** Rename every server-role use of "process" to "rooms server" semantics in knowledge and code, with no behaviour change.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Knowledge sweep in `$ART_ROOMS_POC/knowledge/` (`overview.md`, `design/cli.md`, `design/opencode.md`, `design/errors.md`, `adr/opencode.md`): "long-running process" / "rooms process" / "process endpoint" become rooms server wording; the component formerly described as a process is the rooms server (hidden `serve` mode), lazily started on first CLI invocation, loopback endpoint unchanged.
- Code sweep in `$ART_ROOMS_POC/src/`: `src/private/process/` becomes `src/private/server/`; `createRoomsProcess` → `createRoomsServer`, `ensureRoomsProcess` → `ensureRoomsServer`, `requestRoomsProcess` → `requestRoomsServer`, `RoomsProcess*` types → `RoomsServer*`; `PROCESS_*` constants (`PROCESS_ENVELOPES_PATH`, `PROCESS_HEALTH_PATH`, `PROCESS_IDENTITIES_PATH`, `PROCESS_READY_POLL_MS`, `PROCESS_READY_TIMEOUT_MS`) → `SERVER_*`.
- User-visible strings: CLI `--endpoint` help ("process loopback endpoint" → rooms server wording) and `serve` description in `src/index.ts`; log/error strings in `runServe.ts`, `createRoomsProcess.ts` ("Invalid process endpoint …", "Rooms process listening at …", "Failed to stop rooms process"), and `ensureRoomsProcess.ts` ("Cannot start rooms process …"); colocated tests updated to match.
- Audit: grep for `process` across `src/` and `knowledge/` and classify every remaining hit. Generic OS-process wording (child-process spawn mechanics, `process.exitCode`, signals) may legitimately remain; only server-role naming is renamed. Record the audit outcome in the iteration report.
- No behaviour change: endpoints, CLI surface, result contract, and exit codes are identical before and after.
- Verification: package `npm run lint`, `npm run build`, `npm run test:unit`; root lint and `commons-peer-cli check` on `$ART_ROOMS`. All steps MUST pass.

**Dependencies:**

- Plan: Command Surface — status `DONE`; terminology churn lands only after the command surface (incl. iteration 4 error contract) is stable.

#### Commits:

| ID                         | Repository / Checkout / Branch        | Policy   | Hash  | Status        |
| -------------------------- | ------------------------------------- | -------- | ----- | ------------- |
| `align-server-terminology` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | (TBD) | `PLACEHOLDER` |

##### Commit: `align-server-terminology`

**Repository:** Art Rooms

**Message:**

refactor(rooms-poc): Align terminology to rooms server.

### Iteration: 2 — distribution-evaluation

**Id:** `distribution-evaluation`

**Status:** `DRAFT`

**Purpose:** Decide how the CLI and rooms server are distributed beyond the PoC: one CLI containing the server code, or two distributions.

**Description:** Measure the per-invocation overhead of the single-binary PoC shape, evaluate the one-CLI vs two-distribution options, and record a recommendation for the productizing step. Evaluation only — no package split is implemented in the PoC.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Baseline measurement: the PoC is one binary (`src/index.ts`) that statically imports the `serve` mode, so every `send envelope` / `list identities` invocation loads the server entry graph (`runServe` → `createRoomsProcess` and its dependency graph) even though it never serves. Measure and record cold-start time and bundle size for a thin-client-only invocation against the current build.
- Evaluate option A — **single CLI containing the server** (status quo): one install and one version; lazy spawn needs no second binary discovery; cost is server-code overhead (startup time, bundle size, dependency surface) paid on every message-sending invocation, which is expected to be the overwhelmingly common call.
- Evaluate option B — **two distributions**: a thin client CLI (commands, lazy-start/spawn logic, HTTP client) and the rooms server as its own binary/package (server factory, registry, pipeline, opencode client). Costs to assess: how the thin client locates the server binary for lazy start, client/server version coupling (protocol compatibility check), and install complexity. Benefit: message calls load only the thin client.
- Recorded leaning (not a decision): the overhead concern makes two distributions attractive, because a significant share of calls only send a message. Neither approach is settled; the repository owner is not married to either.
- Decide where the final call belongs: if a post-PoC productizing milestone exists by then, the final distribution decision is taken there; this iteration records the evaluation, measurements, and a recommendation (ADR draft in `$ART_ROOMS_POC/knowledge/adr/`) so productizing inherits a weighed choice rather than a default.
- Packaging baseline (settled, independent of the outcome): the PoC itself is never published to npm. It is executed from the workspace via `npm run …` pointing directly at `checkouts/art-rooms/cli/rooms-poc/dist/…`. After the PoC, the CLI iterates quickly into a v1 published to npm; the distribution decision determines what that v1 package(s) contain.

**Dependencies:**

- Iteration: `server-terminology` — measurements and the ADR are taken against the final server-semantics codebase.

#### Commits:

| ID                               | Repository / Checkout / Branch        | Policy   | Hash  | Status        |
| -------------------------------- | ------------------------------------- | -------- | ----- | ------------- |
| `record-distribution-evaluation` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | (TBD) | `PLACEHOLDER` |

##### Commit: `record-distribution-evaluation`

**Repository:** Art Rooms

**Message:**

docs(rooms-poc): Record CLI and server distribution evaluation.

## Work

### Next

- Refine iteration 1 (`server-terminology`) just-in-time after Plan: Command Surface reaches `DONE`.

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

**Purpose:** Verify the package and the repository.

**Instructions:** Run from `$ART_ROOMS_POC`:

```bash
npm run lint
npm run build
npm run test:unit
```

Then run from `$ART_ROOMS`:

```bash
npm run lint
node $WORKSPACE/checkouts/commons/cli/peer/dist/index.mjs check --root $ART_ROOMS
```

All steps MUST pass.

---

## Coordination

### Not In Scope

- **Package split implementation** — iteration 2 evaluates and recommends only; splitting client and server distributions happens (if at all) when productizing to v1.
- **npm publish** — the PoC is never published; the v1 CLI publish is a post-PoC step.
- **Behaviour changes** — terminology alignment and distribution evaluation only; endpoints, commands, and contracts do not change.
- **Rooms skill** — the downstream Plan: Rooms Skill (milestone item after this plan) layers the agent-facing skill over the CLI fronting the rooms server.

### Evidence

- None yet.

### Findings

- Terminology drift: code (`src/private/process/`, `createRoomsProcess`, `PROCESS_*` constants), CLI help/log strings, and knowledge (`overview.md`, `design/cli.md`, `design/opencode.md`) say "process"; the settled term is rooms server.
- Single-binary overhead: `src/index.ts` statically imports `runServe`, so server code loads on every CLI invocation, including pure message sends.

### Decisions

- **Rooms server terminology** — the long-running component is the rooms server; knowledge and code align to server semantics in iteration 1 (`server-terminology`), not by ad-hoc renames during earlier plans.
- **PoC execution from the workspace, no npm publish** — the PoC CLI is executed via `npm run …` pointing directly at `checkouts/art-rooms/cli/rooms-poc/dist/…`. After the PoC, v1 of the CLI is published to npm.
- **Distribution undecided** — one CLI containing the server vs two distributions (thin client + server) is evaluated in iteration 2 (`distribution-evaluation`) before productizing. Leaning noted: two distributions, because per-invocation server-code overhead on every send may be significant. Not married to either approach.

### Knowledge to Update

- `$ART_ROOMS_POC/knowledge/adr/` — distribution evaluation outcome / ADR draft in iteration 2.

### Follow Ups

- Plan: Rooms Skill — downstream milestone item immediately after this plan; depends on the final error contract and on this plan's terminology/distribution outcomes.

### Feedback

- None yet.
