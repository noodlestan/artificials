# Plan: Scaffold Rooms PoC

**ID:** `scaffold-rooms-poc`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Establish the minimum publishable package foundation for `@art-rooms/poc`.

**Description:** Plan record with 1 iteration, executed within `$ART_ROOMS_POC`.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Defines the plan structure and nested types.

---

## Path Variables

| Variable              | Resolved Path                                    | Purpose                             |
| --------------------- | ------------------------------------------------ | ----------------------------------- |
| `$WORKSPACE`          | Current working directory                        | Workspace root directory            |
| `$ARTIFICIALS`        | `$WORKSPACE/checkouts/artificials`               | Planning repository                 |
| `$ART_ROOMS_PLANNING` | `$ARTIFICIALS/plan/rooms`                        | The Art Rooms planning package      |
| `$ART_ROOMS`          | `$WORKSPACE/checkouts/art-rooms`                 | Art Rooms implementation repository |
| `$ART_ROOMS_POC`      | `$ART_ROOMS/cli/rooms-poc`                       | Art Rooms PoC package (throwaway)   |
| `$ART_RELAYBOARD`     | `$WORKSPACE/checkouts/art-boards/cli/relayboard` | Scaffold clone source               |

## Summary

Scaffold `@art-rooms/poc` at `cli/rooms-poc` as a clone of `cli/relayboard`: manifest, build/test/lint foundation, source and test skeleton, release files, and the package record. No command surface and no opencode client wiring yet.

## Context

### Upstream Work

| Kind      | Path                                                                  | Role                                          |
| --------- | --------------------------------------------------------------------- | --------------------------------------------- |
| Milestone | `$ART_ROOMS_PLANNING/_roadmap/3-now/milestone-rooms-poc/milestone.md` | Parent milestone; source of the plan outline. |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions.
- `scaffold` — Scaffolds project files from records and templates.

### Knowledge

::READ `$ART_ROOMS_PLANNING/_guide.md` (Guide) — Repository layout, records, conventions, setup, and verification. Relevant for Setting Up, Executing Work Step, Verifying Completion.

::READ `$ART_ROOMS_POC/knowledge/overview.md` (Overview) — Tool purpose, opencode-first stance, and use cases. Relevant for Executing Work Step.

## Scope

Package skeleton only — manifest, build/test/lint configuration, source and test directories, release files, and the package record. No command surface, no opencode client wiring, no feature work.

## Iterations

| Index | Name             | Status  |
| ----- | ---------------- | ------- |
| 1     | scaffold-package | `DRAFT` |

### Iteration: 1 — scaffold-package

**Id:** `scaffold-package`

**Status:** `DONE`

**Purpose:** The package installs, builds, tests, and lints locally through the repository workspace tooling on the `@noodlestan/*` toolchain.

**Description:** Clone the `cli/relayboard` package foundation into `cli/rooms-poc`, rename the package identity, strip relayboard-specific modules and dependencies, and record the package.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/scaffold-package.md`

**Changes:**

- Create `package.json` with the package identity `@art-rooms/poc`, bin `art-rooms-poc`, and scripts wired to the repository workspace tooling.
- Copy and adapt from `$ART_RELAYBOARD`: `tsconfig.json`, `tsconfig.build.json`, `build.config.mjs`, `vitest.config.ts`, `.eslintignore`, `.prettierignore`, `.npmignore`, and `.vscode`.
- Scaffold `src/` and `test/` with placeholder modules; strip relayboard-specific modules and dependencies (no SolidJS web application, no relayboard record logic, no WebSocket transport).
- Add runtime dependencies when the command surface lands in the next plan; this iteration keeps the skeleton dependency-free beyond the shared toolchain.
- Add the package release files: `README.md`, `LICENSE-MIT`, `CHANGELOG.md`.
- Add `_guide.md` for the package, adapted from `$ART_RELAYBOARD/_guide.md`.
- Create `_records/package.art` declaring Package: Art Rooms PoC with `canonicalName` `@art-rooms/poc`, `path` `cli/rooms-poc`, and bin `art-rooms-poc`; keep `published` `false`.
- Verify `npm run lint`, `npm run build`, and `npm run test:unit` pass from `$ART_ROOMS_POC`.

**Dependencies:**

- None.

#### Commits:

| ID                              | Repository / Checkout / Branch        | Policy   | Hash      | Status      |
| ------------------------------- | ------------------------------------- | -------- | --------- | ----------- |
| `scaffold-package-foundation`   | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `65401f6` | `COMMITTED` |
| `scaffold-source-test-skeleton` | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `22a7ba6` | `COMMITTED` |
| `add-package-release-files`     | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `3851444` | `COMMITTED` |
| `record-rooms-poc-package`      | Art Rooms / `$ART_ROOMS_POC` / `main` | `NOPUSH` | `0509d05` | `COMMITTED` |

##### Commit: `scaffold-package-foundation`

**Repository:** Art Rooms

**Message:**

scaffold(rooms-poc): Add the package manifest and build, test, and lint configuration.

##### Commit: `scaffold-source-test-skeleton`

**Repository:** Art Rooms

**Message:**

scaffold(rooms-poc): Scaffold the source and test directories with placeholders.

##### Commit: `add-package-release-files`

**Repository:** Art Rooms

**Message:**

scaffold(rooms-poc): Add the package README and license files.

##### Commit: `record-rooms-poc-package`

**Repository:** Art Rooms

**Message:**

records(rooms-poc): Record the Art Rooms PoC package and its bin.

## Work

### Next

- Iteration `scaffold-package` is DONE; reflect the outcome upstream into the milestone, then plan the command surface carefully (held).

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
```

All steps MUST pass.

---

## Coordination

### Not In Scope

- **Command surface** — `send envelope` and `list identities` land in the next plan.
- **Opencode client wiring** — server connection and operations land in the next plan; see `$ART_ROOMS_POC/knowledge/design/opencode.md`.
- **npm publish** — the PoC is never published.

### Evidence

- None yet.

### Findings

- None yet.

### Decisions

- **Clone the sibling, then strip** — `cli/relayboard` provides the current package foundation, so the scaffold copies it and removes relayboard-specific modules instead of composing from scratch.
- **Records included in the same iteration** — the package record mirrors `package.json`, so it is created while the identity is fresh rather than as a second iteration.

### Knowledge to Update

- `$ART_ROOMS_POC/knowledge/index.md` — link the package guide once `_guide.md` lands.

### Follow Ups

- None.

### Feedback

- None.
