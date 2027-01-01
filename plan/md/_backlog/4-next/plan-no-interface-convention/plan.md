# Plan: No-Interface Convention (Art MD)

**ID:** `no-interface-convention`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Apply the No-Interface convention to the art-md codebase where possible, pinning the reworked `@noodlestan/conventions-typescript@0.3.0` produced by the conventions-local plan.

**Description:** Refined 2027-01-01 from the draft skeleton (2027-01-01) that came out of `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Sequenced — Apply the No-Interface convention to art-md, republish, regenerate docs"), now unblocked because the docs audit and Extraction Corrections programme are DONE. The validation found **14 `interface` declarations** in `$ART_MD`: **12 are plain shapes and convert to `type` aliases** (5 published `@art-md/primitives` contracts and 7 interfaces in `@art-md/codec-tests`), and **2 are exempt** (`@art-md/constructs`'s `BlockConstructMap` and `InlineConstructMap`, which rely on declaration merging and carry `@conventions-ignore`). This plan is Art MD-only: the conventions work (reworking Convention: No Interface, fixing the Boolean Naming examples, updating the index, and releasing `@noodlestan/conventions-typescript@0.3.0`) lives in the conventions-local plan at `$CONVENTIONS_PLAN/plan.md`. That upstream plan must be executed and `@noodlestan/conventions-typescript@0.3.0` published by the user before iteration `bump-art-md-conventions-pin`. Then `@art-md/primitives` is converted and released as `0.0.12`; the website pin bump is a recorded downstream artificials-web dependency, not an iteration here. The primitives release ends at a user publish pause.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

This section lists the path variables used throughout the Plan file and its downstream work items. All file references in the Plan and downstream work items MUST use these variables — never bare filesystem paths.

| Variable                    | Resolved Path                                                   | Purpose                                                                   |
| --------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `$WORKSPACE`                | Current working directory                                       | Workspace root directory.                                                 |
| `$ART_MD`                   | `$WORKSPACE/checkouts/art-md`                                   | Art MD monorepo checkout where conversions and releases happen.           |
| `$CONVENTIONS`              | `$WORKSPACE/checkouts/conventions`                              | Conventions monorepo checkout (upstream; not changed by this plan).       |
| `$CONVENTIONS_TS`           | `$CONVENTIONS/packages/typescript`                              | `@noodlestan/conventions-typescript` upstream package (not changed here). |
| `$CONVENTIONS_PLAN`         | `$CONVENTIONS/_backlog/4-next/plan-no-interface-convention`     | Upstream conventions-local plan.                                          |
| `$ART_MD_PLANNING`          | `$WORKSPACE/checkouts/artificials/plan/md`                      | Planning package holding this plan.                                       |
| `$PLAN`                     | `$ART_MD_PLANNING/_backlog/4-next/plan-no-interface-convention` | This plan and its instructions.                                           |
| `$ARTIFICIALS_WEB`          | `$WORKSPACE/checkouts/artificials-web`                          | Downstream website implementation checkout (not changed by this plan).    |
| `$ARTIFICIALS_WEB_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/artificials-web`         | Downstream website planning package (not changed by this plan).           |
| `$ART_MD_WEB`               | `$ARTIFICIALS_WEB/apps/art-md-web`                              | Downstream Art MD Website consuming the published meta.                   |
| `$DOMAINS`                  | `$WORKSPACE/.agents/domains`                                    | Agent domains (plans, work, commits, operations, ...).                    |
| `$META_BASELINE`            | `$WORKSPACE/temp/art-md-meta-baseline-no-interface`             | Scratch directory for pre-conversion `dist/meta.json` snapshots.          |

## Summary

After the conventions-local plan at `$CONVENTIONS_PLAN/plan.md` is executed and `@noodlestan/conventions-typescript@0.3.0` is published by the user, bump the Art MD root pin to `0.3.0`; convert the 5 `@art-md/primitives` contracts (`ArtCodec`, `ParseResult`, `SerializeResult`, `ArtContentSource`, `ArtDocumentSource`) and the 7 `@art-md/codec-tests` helper interfaces to `type` aliases; retain the two `@art-md/constructs` declaration-merging map interfaces with their `@conventions-ignore` annotations; regenerate meta and prove by diff that only `@art-md/primitives` materially changes; release `@art-md/primitives@0.0.12`; stop at the publish pause; record the Art MD Website pin bump (`meta-docs.config.mts` primitives `0.0.11` → `0.0.12`) as an artificials-web handoff.

## Context

### Upstream Work

| Kind        | Path                                                                                                                                     | Role                                                                                                                                                                                                                 |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Parking Lot | `$ART_MD_PLANNING/_backlog/_parking-lot.md` — item "Sequenced — Apply the No-Interface convention to art-md, republish, regenerate docs" | Source item, locked sequencing before Docs Sidebar, and "convert WHERE POSSIBLE" instruction.                                                                                                                        |
| Plan        | `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md`                                                                   | Predecessor: made pipeline handle interfaces and constants, republished `@art-md/primitives@0.0.11`, recorded interface→`type` as sequenced follow-up.                                                               |
| Plan        | `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections/plan.md`                                                         | Predecessor: purrfiles entity model for interface/constant extraction.                                                                                                                                               |
| Plan        | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md`                                                          | Predecessor: website consumer of the published meta; pins are updated in `$ART_MD_WEB`.                                                                                                                              |
| Plan        | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-docs-sidebar/plan.md`                                                                    | Sequenced after this plan; do not start before this plan's releases and handoff are complete.                                                                                                                        |
| Milestone   | `$ART_MD_PLANNING/_roadmap/6-plan/milestone-art-constructs/milestone.md`                                                                 | Tracks this plan as an item.                                                                                                                                                                                         |
| Plan        | `$CONVENTIONS_PLAN/plan.md` — Plan: No-Interface Convention (TypeScript)                                                                 | Upstream conventions-local plan: reworks No Interface, fixes Boolean Naming examples, releases `@noodlestan/conventions-typescript@0.3.0`. Requires execution and user publish before `bump-art-md-conventions-pin`. |
| Convention  | `$CONVENTIONS_TS/art/src/types.md` — Convention: No Interface                                                                            | Reworked by the upstream conventions-local plan; read-only here.                                                                                                                                                     |
| Convention  | `$CONVENTIONS_TS/art/src/explicit-code.md` — Convention: Boolean Naming                                                                  | Reworked by the upstream conventions-local plan; read-only here.                                                                                                                                                     |
| Convention  | `$CONVENTIONS_TS/art/index.md`                                                                                                           | Index summary updated by the upstream conventions-local plan; read-only here.                                                                                                                                        |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions. Required for Planning Work Item.
- `render-template` — Renders plan and instruction artefacts. Required for Drafting, Refining.

### Domains

| Domain / Path                                 | Description                                                                  |
| --------------------------------------------- | ---------------------------------------------------------------------------- |
| Domain: Plans `$DOMAINS/plans/index.md`       | Planning lifecycle for contextualising, drafting, planning, and integrating. |
| Domain: Commits `$DOMAINS/commits/index.md`   | Commit blueprints, policies, and statuses.                                   |
| Domain: Packages `$DOMAINS/packages/index.md` | Represents publishable libraries and CLIs, their grouping and publications.  |

### Knowledge

::READ `$WORKSPACE/_guide.md` (Guide) — Defines workspace operations, commit conventions, and verification. Relevant for Setting Up, Writing Commit Message, Verifying Completion.
::READ `$ART_MD/_guide.md` (Guide) — Defines Art MD setup, extraction, and verification. Relevant for Setting Up, Verifying Step, Verifying Completion.
::READ `$ART_MD/package.json` (Manifest) — Root `@noodlestan/conventions-typescript` devDependency pin `0.2.0` (bumped to `0.3.0` in iteration `bump-art-md-conventions-pin`).
::READ `$ART_MD/libs/primitives/src/codec/types.ts` (Source) — `ArtCodec` declaration, including `parse` and `serialize` overloads.
::READ `$ART_MD/libs/primitives/src/parser/types.ts` (Source) — `ParseResult` declaration.
::READ `$ART_MD/libs/primitives/src/serializer/types.ts` (Source) — `SerializeResult` declaration.
::READ `$ART_MD/libs/primitives/src/source/types.ts` (Source) — `ArtContentSource` and `ArtDocumentSource` declarations.
::READ `$ART_MD/libs/constructs/src/constructs/types.ts` (Source) — `BlockConstructMap` and `InlineConstructMap`, exempt declaration-merging interfaces.
::READ `$ART_MD/libs/primitives/CHANGELOG.md` (Changelog) — Current `0.0.11` entry and format.

## Scope

This section describes the working scope coordinated by the Plan.

Apply the No-Interface convention to Art MD where `type` works, pin the already-reworked `@noodlestan/conventions-typescript@0.3.0`, regenerate meta, and release only the materially changed Art MD package. This plan does not edit the conventions repository.

### (Upstream Dependency) Conventions: `@noodlestan/conventions-typescript`

- The upstream conventions-local plan at `$CONVENTIONS_PLAN/plan.md` owns the conventions work: reworking `$CONVENTIONS_TS/art/src/types.md` Convention: No Interface, fixing the `$CONVENTIONS_TS/art/src/explicit-code.md` Convention: Boolean Naming examples, updating `$CONVENTIONS_TS/art/index.md`, and releasing `@noodlestan/conventions-typescript@0.3.0` with its own publish pause.
- **Blocking requirement:** `$CONVENTIONS_PLAN/plan.md` MUST be executed and `@noodlestan/conventions-typescript@0.3.0` MUST be published by the user before iteration `bump-art-md-conventions-pin` is delegated. Do not edit any file under `$CONVENTIONS` from this plan.

### (Scope) Project: Art MD

- Bump root `$ART_MD/package.json` devDependency `@noodlestan/conventions-typescript` `0.2.0` → `0.3.0` after the upstream conventions publish.
- Convert 5 `interface` declarations in `$ART_MD/libs/primitives/src/**/types.ts` to `type` aliases; preserve `ArtCodec` overloads.
- Convert 7 `interface` declarations in `$ART_MD/tests/codec/scripts/**` to `type` aliases (test-harness hygiene; no release of `@art-md/codec-tests`).
- Keep `BlockConstructMap` and `InlineConstructMap` as `interface` in `$ART_MD/libs/constructs/src/constructs/types.ts`, retaining both `@conventions-ignore` annotations.
- Regenerate `dist/meta.json`, prove only `@art-md/primitives` materially changes, release `@art-md/primitives@0.0.12` (`release` commit with `package.json` + `CHANGELOG.md` only, then lockfile commit), and pause for user `npm publish`.

### Out of Scope

- **Art MD Website pin bump and deploy** — belongs to artificials-web: `$ART_MD_WEB/meta-docs.config.mts` currently pins `@art-md/primitives` `0.0.11`; bumping it to `0.0.12`, running `fetch-meta`/build/verification, and deploying are artificials-web work. Recorded as a downstream handoff in this plan's Follow Ups.
- **Docs Sidebar** — sequenced after this plan; owned by `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-docs-sidebar/plan.md`.
- **Conventions rework and `@noodlestan/conventions-typescript@0.3.0` release** — owned by the upstream conventions-local plan at `$CONVENTIONS_PLAN/plan.md`; this plan only consumes its published `0.3.0`.
- **Bumping other workspace consumers of `@noodlestan/conventions-typescript@0.2.0`** — workspace/checkout consumers outside this plan (including `$CONVENTIONS/package.json`, `$CONVENTIONS/packages/jsx/package.json`, `$CONVENTIONS/packages/typescript-testing/package.json`, and art-works, no-comply, purrception, noodlestan-web, commons, art-boards, art-rooms, workspace-tooling) remain at `0.2.0`; recorded as follow-up.
- **Releasing `@art-md/codec-tests`** — its 7 converted interfaces are internal test scripts with no meta/docs output and no library consumers; no version bump or publish is planned. A housekeeping release is a follow-up.
- **Publishing npm packages** — the user runs `npm publish` at each publish pause. Execution agents never publish.

## Execution Context

Execution occurs from `$WORKSPACE/`. Art MD work is performed in `$ART_MD` on branch `main`. The conventions work happens in `$CONVENTIONS` under the upstream plan at `$CONVENTIONS_PLAN/plan.md`, which must be executed and published by the user before iteration `bump-art-md-conventions-pin`. Current validated versions (2027-01-01): `@noodlestan/conventions-typescript@0.2.0` (upstream plan targets `0.3.0`); Art MD libraries `@art-md/primitives@0.0.11`, `@art-md/constructs@0.0.12`, `@art-md/parser@0.0.11`, `@art-md/serializer@0.0.9`, `@art-md/codec@0.0.8`; test package `@art-md/codec-tests@0.0.4`; Art MD root DevDependency pin `@noodlestan/conventions-typescript@0.2.0`. Art MD's pre-commit hook runs clean, peer check, and `npm run ci` (which depends on `extract`); `dist/` is gitignored.

---

## Items:

| Iteration / Instructions                                                                   | Status  |
| ------------------------------------------------------------------------------------------ | ------- |
| Iteration: Bump Art MD Conventions Pin `./instructions/bump-art-md-conventions-pin.md`     | `READY` |
| Iteration: Convert Primitives Interfaces `./instructions/convert-primitives-interfaces.md` | `READY` |
| Iteration: Convert Codec Test Interfaces `./instructions/convert-codec-test-interfaces.md` | `READY` |
| Iteration: Release Primitives Package `./instructions/release-primitives-package.md`       | `READY` |

### Iteration: Bump Art MD Conventions Pin

**Id:** `bump-art-md-conventions-pin`

**Status:** `READY`

**Purpose:** Make Art MD consume the reworked `@noodlestan/conventions-typescript@0.3.0` from the registry after the upstream conventions-local plan is executed and the user publishes `0.3.0`.

**Description:** Edit only the Art MD root `package.json` devDependency and sync its lockfile, following the existing `records(art-md): Bump conventions-typescript devDependency.` pattern. The five libraries do not pin conventions.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/bump-art-md-conventions-pin.md`

**Changes:**

- `$ART_MD/package.json`: `devDependencies["@noodlestan/conventions-typescript"]` `0.2.0` → `0.3.0`.
- `$ART_MD/package-lock.json`: synced by `npm install`.
- Commit both files together as `records(art-md): Bump conventions-typescript devDependency.`.

**Dependencies:**

- Upstream plan `$CONVENTIONS_PLAN/plan.md` (conventions-local) must be executed, and `@noodlestan/conventions-typescript@0.3.0` must be published by the user at its publish pause, before this iteration is delegated.

#### Commits:

| ID                            | Repository / Checkout / Branch | Policy   | Hash  | Status     |
| ----------------------------- | ------------------------------ | -------- | ----- | ---------- |
| `bump-art-md-conventions-pin` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `bump-art-md-conventions-pin`

**Repository:** Art MD

**Message:**

```text
records(art-md): Bump conventions-typescript devDependency.
```

### Iteration: Convert Primitives Interfaces

**Id:** `convert-primitives-interfaces`

**Status:** `READY`

**Purpose:** Bring the five published `@art-md/primitives` contracts into compliance with No Interface while preserving their exact members, overloads, and descriptions.

**Description:** Convert `ArtCodec`, `ParseResult`, `SerializeResult`, `ArtContentSource`, and `ArtDocumentSource` from `interface` to `type` aliases in the four files under `$ART_MD/libs/primitives/src/`. Preserve `ArtCodec`'s repeated `parse` and `serialize` method signatures. Do not touch the two exempt map interfaces in `@art-md/constructs`. Regenerate meta and prove only primitives changes.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/convert-primitives-interfaces.md`

**Changes:**

- `$ART_MD/libs/primitives/src/codec/types.ts`: `ArtCodec` → `type` alias with all members and overloads preserved.
- `$ART_MD/libs/primitives/src/parser/types.ts`: `ParseResult` → `type` alias.
- `$ART_MD/libs/primitives/src/serializer/types.ts`: `SerializeResult` → `type` alias.
- `$ART_MD/libs/primitives/src/source/types.ts`: `ArtContentSource` and `ArtDocumentSource` → `type` aliases.
- Regenerate `$ART_MD/libs/*/dist/meta.json`; confirm only primitives meta changes (5 declaration kinds `interface` → `type`) and constructs maps remain `interface`.
- Commit source conversion as `refactor(primitives): Use type aliases instead of interfaces.`.

**Dependencies:**

- Iteration `bump-art-md-conventions-pin` (the repository now follows `0.3.0`).

#### Commits:

| ID                              | Repository / Checkout / Branch | Policy   | Hash  | Status     |
| ------------------------------- | ------------------------------ | -------- | ----- | ---------- |
| `convert-primitives-interfaces` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `convert-primitives-interfaces`

**Repository:** Art MD

**Message:**

```text
refactor(primitives): Use type aliases instead of interfaces.

- Convert ArtCodec, ParseResult, SerializeResult, ArtContentSource, and ArtDocumentSource.
```

### Iteration: Convert Codec Test Interfaces

**Id:** `convert-codec-test-interfaces`

**Status:** `READY`

**Purpose:** Convert the remaining 7 plain-shape interfaces in the published test harness so the repository has no unnecessary `interface` declarations.

**Description:** Convert 7 exported interfaces across 5 files under `$ART_MD/tests/codec/scripts/`. These are internal test-script types with no declaration merging, no `implements`, and no meta/docs output. `@art-md/codec-tests` is not bumped or republished in this plan.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/convert-codec-test-interfaces.md`

**Changes:**

- `$ART_MD/tests/codec/scripts/test/serializer/types.ts`: `SerializerCliArgs`, `SerializeResult` → `type` aliases.
- `$ART_MD/tests/codec/scripts/test/shared/get-fixture-pairs.ts`: `FixturePair` → `type` alias.
- `$ART_MD/tests/codec/scripts/test/shared/printSummary.ts`: `SummaryOpts` → `type` alias.
- `$ART_MD/tests/codec/scripts/test/shared/diffLines.ts`: `DiffEntry` → `type` alias.
- `$ART_MD/tests/codec/scripts/test/parser/types.ts`: `ParserCliArgs`, `ParseResult` → `type` aliases.
- Verify `$ART_MD/tests/codec` `npm run ci` and `$ART_MD` `npm run ci`; commit `refactor(codec-tests): Use type aliases instead of interfaces.`.

**Dependencies:**

- Iteration `convert-primitives-interfaces`.

#### Commits:

| ID                              | Repository / Checkout / Branch | Policy   | Hash  | Status     |
| ------------------------------- | ------------------------------ | -------- | ----- | ---------- |
| `convert-codec-test-interfaces` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `convert-codec-test-interfaces`

**Repository:** Art MD

**Message:**

```text
refactor(codec-tests): Use type aliases instead of interfaces.
```

### Iteration: Release Primitives Package

**Id:** `release-primitives-package`

**Status:** `READY`

**Purpose:** Publish the converted `@art-md/primitives@0.0.12` so the Art MD Website can fetch meta whose five contracts are `type` declarations.

**Description:** Bump `$ART_MD/libs/primitives/package.json` `0.0.11` → `0.0.12`, add the `0.0.12` CHANGELOG entry, regenerate meta, create `release(primitives): 0.0.12.` containing only `package.json` + `CHANGELOG.md`, then commit `package-lock.json` separately, and stop for the user's `npm publish`. No other Art MD package is bumped or republished.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/release-primitives-package.md`

**Changes:**

- `$ART_MD/libs/primitives/package.json`: version `0.0.11` → `0.0.12`.
- `$ART_MD/libs/primitives/CHANGELOG.md`: prepend `## 0.0.12`.
- `$ART_MD/package-lock.json`: synced by `npm install`.
- Commits: `release(primitives): 0.0.12.` (only `package.json` + `CHANGELOG.md`), then `chore(art-md): Update package-lock.json for primitives 0.0.12.` (only `package-lock.json`).
- Publish pause for user: `cd $ART_MD/libs/primitives && npm publish`.

**Dependencies:**

- Iteration `convert-primitives-interfaces`.
- Iteration `convert-codec-test-interfaces`.

#### Commits:

| ID                           | Repository / Checkout / Branch | Policy   | Hash  | Status     |
| ---------------------------- | ------------------------------ | -------- | ----- | ---------- |
| `release-primitives`         | Art MD / `$ART_MD` / `main`    | `NOPUSH` | (TBD) | `AUTHORED` |
| `update-lockfile-primitives` | Art MD / `$ART_MD` / `main`    | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `release-primitives`

**Repository:** Art MD

**Message:**

```text
release(primitives): 0.0.12.

- Convert public contracts from interface to type aliases.
```

##### Commit: `update-lockfile-primitives`

**Repository:** Art MD

**Message:**

```text
chore(art-md): Update package-lock.json for primitives 0.0.12.
```

## Work

### Next

First confirm the upstream conventions-local plan at `$CONVENTIONS_PLAN/plan.md` has been executed and `@noodlestan/conventions-typescript@0.3.0` has been published by the user. Then delegate `bump-art-md-conventions-pin`, `convert-primitives-interfaces`, `convert-codec-test-interfaces`, and `release-primitives-package` in order; stop at the Art MD publish pause until the user publishes `@art-md/primitives@0.0.12`. Do not start the Docs Sidebar plan until the handoff is complete.

### Blockers

- **Upstream conventions-local plan** at `$CONVENTIONS_PLAN/plan.md` must be executed and **`@noodlestan/conventions-typescript@0.3.0`** published by the user at its publish pause, before `bump-art-md-conventions-pin` can resolve the new pin.
- **`@art-md/primitives@0.0.12`** must be published by the user after `release-primitives-package` before the downstream Art MD Website pin bump can consume it.

---

## Operating Instructions

### Writing Commit Message

**Purpose:** Write standardized commit messages according to context conventions.

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the commit message following the rules defined there.
3. Bullet points in commit messages must be one consecutive block; blank lines between bullets are FORBIDDEN.

### Setting Up

**Purpose:** Prepare the execution environment.

**Instructions:** (From `$WORKSPACE/_guide.md`)

Run from `$WORKSPACE`:

```bash
npm ci # to install workspace dependencies.
```

**Instructions:** (From `$ART_MD/_guide.md`)

Run from `$ART_MD/`:

```bash
npm ci # to install Art MD dependencies.
```

### Verifying Step

**Purpose:** Confirm a step is correct before continuing.

**Instructions:** (From `$ART_MD/_guide.md`)

From `$ART_MD/`:

```bash
npm run extract # regenerates libs/*/dist/meta.json
npm run ci # lint, test, and build (turbo ci depends on extract)
npm run peer:check # enforces Noodlestan commons conventions
```

From `$ART_MD/tests/codec/`:

```bash
npm run ci # build, lint, and test-parser/test-serializer
```

### Verifying Completion

**Purpose:** Confirm the work item is complete and satisfies its intended outcome.

**Instructions:** (From `$ART_MD/_guide.md`)

From `$ART_MD/`:

```bash
npm run extract
npm run ci
npm run peer:check
```

---

## Coordination

### Not In Scope

- **Art MD Website pin bump and deploy** — owned by artificials-web (`$ART_MD_WEB/meta-docs.config.mts` pins primitives `0.0.11` today). The website must bump to `0.0.12`, fetch meta, verify, and deploy in its own plan after the user publishes `@art-md/primitives@0.0.12`.
- **Docs Sidebar** — sequenced after this plan (`$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-docs-sidebar/plan.md`).
- **Other consumers of `@noodlestan/conventions-typescript@0.2.0`** — remain on `0.2.0` and require separate bumps.
- **Publishing npm packages** — the user publishes at each pause; workers stop before `npm publish`.

### Evidence

- **Interface inventory (14 declarations, all exported, none in `private/` or `cli/`)**:

  | #   | File and line                                                    | Name                 | Classification | Reason / evidence                                                                                                                                                                                                                                                                                                                                           |
  | --- | ---------------------------------------------------------------- | -------------------- | -------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 1   | `$ART_MD/libs/primitives/src/codec/types.ts:18`                  | `ArtCodec`           | **CONVERT**    | Plain object contract; `export interface`; re-exported by `codec/index.ts` and `primitives/src/index.ts`. No `implements`, no `extends`, no declaration merging. Type literal with repeated `parse`/`serialize` overloads verified with `tsc --noEmit --strict` (TS 5.9.3): exit 0.                                                                         |
  | 2   | `$ART_MD/libs/primitives/src/parser/types.ts:46`                 | `ParseResult`        | **CONVERT**    | Plain 2-property shape (`document`, `context`); exported through `parser/index.ts` (`export type *`). No merging/implements/extends.                                                                                                                                                                                                                        |
  | 3   | `$ART_MD/libs/primitives/src/serializer/types.ts:4`              | `SerializeResult`    | **CONVERT**    | Plain 2-property shape (`content`, `context`); exported through `serializer/index.ts` (`export type *`). No merging/implements/extends.                                                                                                                                                                                                                     |
  | 4   | `$ART_MD/libs/primitives/src/source/types.ts:4`                  | `ArtContentSource`   | **CONVERT**    | Plain shape with readonly properties and methods; exported by `source/index.ts`. No merging/implements/extends.                                                                                                                                                                                                                                             |
  | 5   | `$ART_MD/libs/primitives/src/source/types.ts:13`                 | `ArtDocumentSource`  | **CONVERT**    | Plain shape with readonly properties and methods; exported by `source/index.ts`. No merging/implements/extends.                                                                                                                                                                                                                                             |
  | 6   | `$ART_MD/libs/constructs/src/constructs/types.ts:18`             | `BlockConstructMap`  | **EXEMPT**     | Open registry explicitly documented "Augment via declaration merging when new constructs land." JSDoc line 16 tags `@conventions-ignore Conventions: Typescript / Types / No Interface`. Consumed by intersection/indexed types at lines 36, 39, 42, 45. Declaration merging is impossible on a `type` alias; conversion would break the registry contract. |
  | 7   | `$ART_MD/libs/constructs/src/constructs/types.ts:30`             | `InlineConstructMap` | **EXEMPT**     | Same declaration-merging registry contract; JSDoc line 28 tags `@conventions-ignore Conventions: Typescript / Types / No Interface`; consumed at lines 36, 42, 45. Conversion would break the open registry contract.                                                                                                                                       |
  | 8   | `$ART_MD/tests/codec/scripts/test/serializer/types.ts:1`         | `SerializerCliArgs`  | **CONVERT**    | Test-harness plain shape (3 properties); no merging/implements/extends.                                                                                                                                                                                                                                                                                     |
  | 9   | `$ART_MD/tests/codec/scripts/test/serializer/types.ts:7`         | `SerializeResult`    | **CONVERT**    | Test-harness plain shape (3 properties); no merging/implements/extends. Local name, separate module from primitives' `SerializeResult`.                                                                                                                                                                                                                     |
  | 10  | `$ART_MD/tests/codec/scripts/test/shared/get-fixture-pairs.ts:4` | `FixturePair`        | **CONVERT**    | Test-harness plain shape (`input`, optional `snapshot`); no merging/implements/extends.                                                                                                                                                                                                                                                                     |
  | 11  | `$ART_MD/tests/codec/scripts/test/shared/printSummary.ts:1`      | `SummaryOpts`        | **CONVERT**    | Test-harness plain shape; no merging/implements/extends.                                                                                                                                                                                                                                                                                                    |
  | 12  | `$ART_MD/tests/codec/scripts/test/shared/diffLines.ts:1`         | `DiffEntry`          | **CONVERT**    | Test-harness plain shape; no merging/implements/extends.                                                                                                                                                                                                                                                                                                    |
  | 13  | `$ART_MD/tests/codec/scripts/test/parser/types.ts:1`             | `ParserCliArgs`      | **CONVERT**    | Test-harness plain shape; no merging/implements/extends.                                                                                                                                                                                                                                                                                                    |
  | 14  | `$ART_MD/tests/codec/scripts/test/parser/types.ts:8`             | `ParseResult`        | **CONVERT**    | Test-harness plain shape; local name, separate module from primitives' `ParseResult`; no merging/implements/extends.                                                                                                                                                                                                                                        |

  Counts: **14 total** = 5 published-primitives + 2 published-constructs + 7 `@art-md/codec-tests`; **12 CONVERT / 2 EXEMPT**. `libs/*/src/**/private/` and `cli/bin/` contain **0** interface declarations. All 14 are exported. Non-declaration `interface` snippets exist only in `$ART_MD/libs/parser/knowledge/api.md:8` and `$ART_MD/libs/constructs/knowledge/api.md:111,118,131` (documentation examples, not TypeScript declarations; the constructs examples correctly document the exempt merging contract). Generated `dist/**/*.d.ts` files mirror the source declarations and are ignored by git.

- **Downstream usage check**: `grep -RnE --include='*.ts' --exclude-dir=node_modules --exclude-dir=dist --exclude-dir=.git 'implements[[:space:]]' libs cli tests` in `$ART_MD` returns no matches. No `interface ... extends ArtCodec|ParseResult|SerializeResult|ArtContentSource|ArtDocumentSource|BlockConstructMap|InlineConstructMap` declarations exist. All consumers are structural type annotations, fixtures, or mocks (`cli/bin/src/test/helpers/codec/createCodecMock.ts`, `cli/bin/src/private/...`, `tests/codec/scripts/test/shared/makeCodec.ts`, `libs/codec/src/codec/createArtCodec.ts`, `libs/parser/src/parse/parse.ts`, etc.). Only declaration-merging sites are the two constructs map declarations. Therefore only `BlockConstructMap` and `InlineConstructMap` cannot be expressed as `type` aliases.

- **Art MD release mechanics**: `$ART_MD/package.json` line 74 pins `@noodlestan/conventions-typescript` `0.2.0`; no `libs/*/package.json` pins it. Current versions: primitives `0.0.11`, constructs `0.0.12`, parser `0.0.11`, serializer `0.0.9`, codec `0.0.8`, codec-tests `0.0.4`. `libs/primitives/dist/meta.json` currently declares the five symbols with `"kind": "interface"`; after conversion they become `"kind": "type"`, descriptions and members unchanged. `turbo.json` `ci` depends on `extract`; `dist/meta.json` is gitignored. `libs/primitives/package.json` has no `prepack`, so run `npm run extract` before user publish (pre-commit hook also runs it).

### Findings

- **All five primitives interfaces are convertible, including `ArtCodec` with overloads.** A TypeScript object type literal supports repeated method signatures, and a strict compile of the exact overload shape succeeded with TypeScript 5.9.3. The prior archived note claiming overload collapse is superseded by this validation.
- **Only constructs maps require `interface`.** They are open registries explicitly designed for declaration merging; keeping them retains structural types `ConstructMap`, `BlockContent`, `InlineContent`, and `Construct` unchanged. No other declaration in the repository uses declaration merging, heritage from these names, or `implements`.
- **Art MD's published meta diff is primitives-only.** The source changes are confined to `libs/primitives/src/*/types.ts`; constructs' exempt interfaces are untouched. `@art-md/constructs`, `@art-md/parser`, `@art-md/serializer`, and `@art-md/codec` require no version bump or republish.
- **The test harness has 7 interfaces, all plain shapes.** They are converted for repository consistency, but `@art-md/codec-tests` has no extraction/meta and no library consumers, so it is not released here.
- **The website consumes primitives meta by version pin.** `$ART_MD_WEB/meta-docs.config.mts` pins `@art-md/primitives` `0.0.11`; the website pin bump, build, verification, and deploy are artificials-web work.

### Decisions

- **Conventions rework and release are out of this plan.** The per-repo split puts the convention rework, the Boolean Naming fix, index update, and `@noodlestan/conventions-typescript@0.3.0` release in `$CONVENTIONS_PLAN/plan.md`; this plan is Art MD-only and starts its first iteration only after `0.3.0` is published by the user.
- **Art MD root pin bump follows the existing precedent** `records(art-md): Bump conventions-typescript devDependency.` and includes `package.json` + `package-lock.json` in one commit; the five libraries do not pin conventions.
- **Convert all 5 primitives interfaces and all 7 codec-test interfaces; exempt only the 2 constructs map interfaces.** No private or CLI interfaces exist. `@conventions-ignore` annotations on the constructs maps are retained; no annotations need removing from converted declarations.
- **Release `@art-md/primitives@0.0.11` → `0.0.12` only**, with CHANGELOG entry:

  ```md
  ## 0.0.12

  ### Changed

  - **Type declarations:** `ArtCodec`, `ParseResult`, `SerializeResult`, `ArtContentSource`, and `ArtDocumentSource` are declared as `type` aliases instead of `interface` declarations.
  ```

- **Do not re-target internal `@art-md/*` dependency pins** (e.g. `codec`, `constructs`, `parser`, `serializer` still pin older `@art-md/primitives` versions). This is type-only and structurally compatible; matches the precedent from the Extraction Corrections plan.
- **Website handoff is a recorded downstream dependency, not an in-plan iteration.** The pins live in a different repository (`$ART_MD_WEB/meta-docs.config.mts`) with its own planning, verification, and production deploy; this plan ends at the primitives publish pause.

### Knowledge to Update

- `$ART_MD/package.json` — conventions devDependency pin `0.3.0`.
- `$ART_MD/libs/primitives/src/**/types.ts` — five contracts converted to `type`.
- `$ART_MD/tests/codec/scripts/**` — seven test interfaces converted to `type`.
- `$ART_MD/libs/primitives/CHANGELOG.md` and `$ART_MD/libs/primitives/package.json` — `0.0.12`.
- Conventions files (`$CONVENTIONS_TS/art/src/types.md`, `$CONVENTIONS_TS/art/src/explicit-code.md`, `$CONVENTIONS_TS/art/index.md`, `$CONVENTIONS_TS/CHANGELOG.md`, `$CONVENTIONS_TS/package.json`, `$CONVENTIONS/meta/conventions.json`, `$CONVENTIONS/packages/index.md`) are updated by the upstream conventions-local plan at `$CONVENTIONS_PLAN/plan.md`, not by this plan.

### Follow Ups

- **Art MD Website handoff** — after the user publishes `@art-md/primitives@0.0.12`, artificials-web must update `$ART_MD_WEB/meta-docs.config.mts` (`@art-md/primitives` `0.0.11` → `0.0.12`), run `npm run fetch-meta`, build, verify the five contracts still render with members/descriptions as `type` declarations, and deploy via its own plan before Docs Sidebar starts.
- **`@art-md/codec-tests` housekeeping release** — optional `0.0.5` release for the converted test-script interfaces; not needed for docs or runtime.
- **Add `prepack: npm run extract` to `@art-md/primitives`** (carried from Extraction Corrections) so meta cannot be stale at publish time; this plan explicitly runs `npm run extract` before the publish pause.
- **Other `@noodlestan/conventions-typescript` consumers** — tracked as a follow-up of the upstream conventions-local plan at `$CONVENTIONS_PLAN/plan.md`; other checkouts remain pinned to `0.2.0`.

### Feedback

- None.
