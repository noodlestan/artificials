# Plan: Rooms Skill

**ID:** `rooms-skill`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Give agent sessions a `rooms` skill that interfaces to the rooms CLI, which fronts the rooms server.

**Description:** Plan record with 2 iterations, executed within `$ART_ROOMS` (skill source location settled at refinement) after Plan: Consolidate PoC.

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

Today an agent can only use the rooms tool if a human tells it the CLI path and commands. This plan adds a `rooms` skill as the agent-facing layer: agent session → skill (when and how to message, identity etiquette, reading results) → PoC CLI (transport) → rooms server (registry, delivery, confirmation) → the recipient's opencode session. The skill documents the final command surface and error contract delivered by Plan: Command Surface, using Plan: Consolidate PoC's server terminology.

## Context

### Upstream Work

| Kind      | Path                                                                  | Role                                                                                             |
| --------- | --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Milestone | `$ART_ROOMS_PLANNING/_roadmap/3-now/milestone-rooms-poc/milestone.md` | Parent milestone; this plan is the milestone item immediately after Plan: Consolidate PoC.       |
| Plan      | `$ART_ROOMS_PLANNING/_backlog/3-now/plan-command-surface/plan.md`     | Blocking predecessor: final result/error contract and exit codes the skill documents.            |
| Plan      | `$ART_ROOMS_PLANNING/_backlog/4-next/plan-consolidate-poc/plan.md`    | Blocking predecessor: rooms server terminology and the CLI/server distribution evaluation.       |
| Skill     | `$WORKSPACE/.agents/skills/envelopes/SKILL.md`                        | Source of truth for the envelope wire format; the rooms skill references it, never redefines it. |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions.

### Knowledge

::READ `$ART_ROOMS_POC/knowledge/design/cli.md` (Design) — Command surface, parameters, and output contract the skill teaches.

::READ `$ART_ROOMS_POC/knowledge/design/errors.md` (Design) — Error taxonomy mapped to agent actions in the skill.

::READ `$WORKSPACE/.agents/skills/envelopes/SKILL.md` (Skill) — Envelope format and identity conventions the skill builds on.

## Scope

The skill artefact and a live two-session trial of it. No CLI or rooms server code changes: defects surfaced by the trial are recorded as follow-ups, not silently fixed here (skill text fixes found during the trial are in scope).

## Iterations

| Index | Name         | Status  |
| ----- | ------------ | ------- |
| 1     | author-skill | `DRAFT` |
| 2     | trial-skill  | `DRAFT` |

Iteration detail below is drafted at outline level; refine each iteration just-in-time before executing it.

### Iteration: 1 — author-skill

**Id:** `author-skill`

**Status:** `DRAFT`

**Purpose:** A `rooms` skill exists that teaches an agent session to discover identities and send envelopes through the CLI.

**Description:** Author the skill content (invocation, commands, etiquette, result/error handling) and settle where the skill's source of truth lives.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Settle the skill source-of-truth location at refinement: authored in the Art Rooms implementation repository and installed/linked into the workspace skills surface, or authored directly as a workspace skill (precedent: `$WORKSPACE/.agents/skills/envelopes/SKILL.md`). The commit blueprint repository follows from this decision.
- Invocation (settled): the skill instructs agents to execute the PoC CLI from the workspace via `npm run …` pointing directly at `checkouts/art-rooms/cli/rooms-poc/dist/index.mjs` (placeholder-resolved, `$WORKSPACE`-relative). The PoC package is not published to npm; a v1 CLI published to npm is a post-PoC step (see Plan: Consolidate PoC).
- Skill content:
  - When to use the skill (message another agent session; discover who is reachable) and when not to (local work, work the current session owns).
  - Identity: your own `--from` identity is stable per session purpose; identity names match `^[A-Za-z0-9][A-Za-z0-9_-]*$`.
  - `list identities --json` before sending to an unknown or unverified identity; read the result contract (`{ok: true, identities: [...]}`).
  - `send envelope`: `--content` is the plain message body — the CLI composes the `<envelope …>` element; agents MUST NOT hand-write envelope XML. `--report-to` defaults to `--from`; steer is the default, `--queue` opts into queueing behind the current turn; `--model`/`--variant` apply only when the receiver session is created.
  - Reading results: `{ok: true, identity}` with `created` telling whether this invocation created the receiver session; delivery confirmed by the server is not a reply — replies arrive as new envelopes addressed to the `--report-to` identity.
  - Error actions per `error.code`: `INVALID_PARAMS` → fix the arguments and retry deliberately; `INVALID_MODEL` → do not retry the same model; `DELIVERY_FAILED` / `SERVER_ERROR` → report to the user/requester. No blind retries: each invocation mints a new envelope, so retrying is a deliberate new send.
  - The rooms server is started lazily by the CLI on first use; agents never start, stop, or inspect it directly.
- Format per workspace skill conventions (frontmatter with trigger description, path variables, procedure sections), mirroring `$WORKSPACE/.agents/skills/envelopes/SKILL.md` structure.

**Dependencies:**

- Plan: Consolidate PoC — status `DONE`; depends on the final error contract (Plan: Command Surface iteration 4), rooms server terminology, and the distribution evaluation outcome.

#### Commits:

| ID                | Repository / Checkout / Branch                                                         | Policy   | Hash  | Status        |
| ----------------- | -------------------------------------------------------------------------------------- | -------- | ----- | ------------- |
| `add-rooms-skill` | Art Rooms / `$ART_ROOMS` / `main` (provisional — follows the source-location decision) | `NOPUSH` | (TBD) | `PLACEHOLDER` |

##### Commit: `add-rooms-skill`

**Repository:** Art Rooms

**Message:**

docs(rooms): Add rooms skill for agent-to-agent messaging.

### Iteration: 2 — trial-skill

**Id:** `trial-skill`

**Status:** `DRAFT`

**Purpose:** Prove an agent with only the skill (no human coaching) can exchange envelopes with another session.

**Description:** Run a live trial with two disposable sessions instructed solely through the skills, exchange an envelope and a reply, exercise one documented error, fix skill text defects found, and clean up fully.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Trial setup: two disposable sessions with stable identities (e.g. `probe-skill-sender` / `probe-skill-receiver`); each is given only the instruction to use the `rooms` skill — no CLI paths or commands in the operator prompt.
- Exchange: sender lists identities, sends an envelope to the receiver (creating its session), receiver replies to the sender's `--report-to` identity; both sides interpret `{ok: …}` results without operator help.
- Error exercise: one deliberate documented failure (e.g. invalid identity or bogus model) handled per the skill's error actions.
- Record findings; fix skill text defects in the same iteration; anything requiring CLI/server code changes is recorded as a follow-up, not implemented here.
- Cleanup: delete both probe sessions and verify absence (targeted `session.get` + full pagination sweep for `envelope:main:probe-*`); stop any trial rooms server instance and verify the loopback port is free; the shared opencode service is never stopped.

**Dependencies:**

- Iteration: `author-skill` — the trial validates the authored skill.

#### Commits:

| ID                         | Repository / Checkout / Branch        | Policy   | Hash  | Status        |
| -------------------------- | ------------------------------------- | -------- | ----- | ------------- |
| `record-rooms-skill-trial` | Artificials / `$ARTIFICIALS` / `main` | `NOPUSH` | (TBD) | `PLACEHOLDER` |

##### Commit: `record-rooms-skill-trial`

**Repository:** Artificials

**Message:**

records(rooms): Record rooms skill trial outcome.

## Work

### Next

- Refine iteration 1 (`author-skill`) just-in-time after Plan: Consolidate PoC reaches `DONE`.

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

**Purpose:** Verify the skill artefact and, for the trial, the live exchange.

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

- **CLI/server code changes** — the trial may surface defects; they become follow-ups.
- **npm publish** — PoC execution is from the workspace via `npm run …` against `checkouts/…/dist/…`; the v1 CLI publish to npm is post-PoC (see Plan: Consolidate PoC).
- **Native opencode tool exposure** — wrapping the CLI as an opencode custom tool is a separate follow-up decision.
- **Envelope wire format** — owned by the `envelopes` skill; the rooms skill consumes it and never redefines it.

### Evidence

- None yet.

### Findings

- Agent sessions currently have no packaged way to discover or use the rooms CLI; usage requires human coaching with paths and commands.

### Decisions

- **Layering** — agent session → `rooms` skill (judgement) → PoC CLI (transport) → rooms server (registry/delivery/confirmation) → recipient session. The skill is an interface to the CLI, not a second implementation of any part of it.
- **PoC CLI execution from the workspace** — invoke via `npm run …` pointing directly at `checkouts/art-rooms/cli/rooms-poc/dist/index.mjs`; no PoC package is published to npm. After the PoC, v1 of the CLI is published to npm.
- **Milestone-captured, not parking-lot** — this plan is scheduled directly as a draft milestone item immediately after Plan: Consolidate PoC.

### Knowledge to Update

- The skill itself is the knowledge artefact; `$ART_ROOMS_POC/knowledge/design/cli.md` gains a pointer to the skill once it exists (iteration 1).

### Follow Ups

- Post-PoC v1 CLI published to npm (distribution shape per Plan: Consolidate PoC iteration 2).
- Native opencode tool exposure — separate decision, not scheduled here.

### Feedback

- None yet.
