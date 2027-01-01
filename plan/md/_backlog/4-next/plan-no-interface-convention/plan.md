# Plan: No-Interface Convention (Art MD + Conventions)

**ID:** `no-interface-convention`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Apply the No-Interface convention to the art-md codebase where possible, and rework the convention itself so interfaces are allowed where a `type` cannot do the job.

**Description:** Refined 2027-01-01 from the draft skeleton (2027-01-01) that came out of `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, "Sequenced — Apply the No-Interface convention to art-md, republish, regenerate docs"), now unblocked because the docs audit and Extraction Corrections programme are DONE. The validation found **14 `interface` declarations** in `$ART_MD`: **12 are plain shapes and convert to `type` aliases** (5 published `@art-md/primitives` contracts and 7 interfaces in `@art-md/codec-tests`), and **2 are exempt** (`@art-md/constructs`'s `BlockConstructMap` and `InlineConstructMap`, which rely on declaration merging and carry `@conventions-ignore`). The conventions package is reworked first (`@noodlestan/conventions-typescript` `0.2.0` → `0.3.0`), published, and pinned; then `@art-md/primitives` is converted and released as `0.0.12`; the website pin bump is a recorded downstream artificials-web dependency, not an iteration here. Both release iterations end in a user publish pause.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

This section lists the path variables used throughout the Plan file and its downstream work items. All file references in the Plan and downstream work items MUST use these variables — never bare filesystem paths.

| Variable                    | Resolved Path                                                   | Purpose                                                                |
| --------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `$WORKSPACE`                | Current working directory                                       | Workspace root directory.                                              |
| `$ART_MD`                   | `$WORKSPACE/checkouts/art-md`                                   | Art MD monorepo checkout where conversions and releases happen.        |
| `$CONVENTIONS`              | `$WORKSPACE/checkouts/conventions`                              | Conventions monorepo checkout.                                         |
| `$CONVENTIONS_TS`           | `$CONVENTIONS/packages/typescript`                              | `@noodlestan/conventions-typescript` package.                          |
| `$ART_MD_PLANNING`          | `$WORKSPACE/checkouts/artificials/plan/md`                      | Planning package holding this plan.                                    |
| `$PLAN`                     | `$ART_MD_PLANNING/_backlog/4-next/plan-no-interface-convention` | This plan and its instructions.                                        |
| `$ARTIFICIALS_WEB`          | `$WORKSPACE/checkouts/artificials-web`                          | Downstream website implementation checkout (not changed by this plan). |
| `$ARTIFICIALS_WEB_PLANNING` | `$WORKSPACE/checkouts/artificials/plan/artificials-web`         | Downstream website planning package (not changed by this plan).        |
| `$ART_MD_WEB`               | `$ARTIFICIALS_WEB/apps/art-md-web`                              | Downstream Art MD Website consuming the published meta.                |
| `$DOMAINS`                  | `$WORKSPACE/.agents/domains`                                    | Agent domains (plans, work, commits, operations, ...).                 |
| `$META_BASELINE`            | `$WORKSPACE/temp/art-md-meta-baseline-no-interface`             | Scratch directory for pre-conversion `dist/meta.json` snapshots.       |

## Summary

Rework Convention: No Interface so `type` stays the default while `interface` is explicitly allowed where declaration merging is required; fix the `interface` examples under Convention: Boolean Naming so no convention contradicts the rule; release `@noodlestan/conventions-typescript@0.3.0`; bump the Art MD root pin to `0.3.0`; convert the 5 `@art-md/primitives` contracts (`ArtCodec`, `ParseResult`, `SerializeResult`, `ArtContentSource`, `ArtDocumentSource`) and the 7 `@art-md/codec-tests` helper interfaces to `type` aliases; retain the two `@art-md/constructs` declaration-merging map interfaces with their `@conventions-ignore` annotations; regenerate meta and prove by diff that only `@art-md/primitives` materially changes; release `@art-md/primitives@0.0.12`; stop at the publish pause; record the Art MD Website pin bump (`meta-docs.config.mts` primitives `0.0.11` → `0.0.12`) as an artificials-web handoff.

## Context

### Upstream Work

| Kind        | Path                                                                                                                                     | Role                                                                                                                                                   |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Parking Lot | `$ART_MD_PLANNING/_backlog/_parking-lot.md` — item "Sequenced — Apply the No-Interface convention to art-md, republish, regenerate docs" | Source item, locked sequencing before Docs Sidebar, and "convert WHERE POSSIBLE" instruction.                                                          |
| Plan        | `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md`                                                                   | Predecessor: made pipeline handle interfaces and constants, republished `@art-md/primitives@0.0.11`, recorded interface→`type` as sequenced follow-up. |
| Plan        | `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections/plan.md`                                                         | Predecessor: purrfiles entity model for interface/constant extraction.                                                                                 |
| Plan        | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md`                                                          | Predecessor: website consumer of the published meta; pins are updated in `$ART_MD_WEB`.                                                                |
| Plan        | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-docs-sidebar/plan.md`                                                                    | Sequenced after this plan; do not start before this plan's releases and handoff are complete.                                                          |
| Milestone   | `$ART_MD_PLANNING/_roadmap/6-plan/milestone-art-constructs/milestone.md`                                                                 | Tracks this plan as an item.                                                                                                                           |
| Convention  | `$CONVENTIONS_TS/art/src/types.md` — Convention: No Interface                                                                            | The rule to rework.                                                                                                                                    |
| Convention  | `$CONVENTIONS_TS/art/src/explicit-code.md` — Convention: Boolean Naming                                                                  | Contains `interface` examples in Avoid and Prefer positions.                                                                                           |
| Convention  | `$CONVENTIONS_TS/art/index.md`                                                                                                           | Index summary for No Interface.                                                                                                                        |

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
::READ `$CONVENTIONS/packages/typescript/_guide.md` (Guide) — Defines conventions package setup, layout, and verification. Relevant for Setting Up, Verifying Step, Verifying Completion.
::READ `$WORKSPACE/knowledge/conventions/writing-commit-message.art` (Conventions) — Allowed commit types, scopes, and message format. Relevant for Writing Commit Message.
::READ `$CONVENTIONS_TS/art/src/types.md` (Convention) — Convention: No Interface, to be reworked.
::READ `$CONVENTIONS_TS/art/src/explicit-code.md` (Convention) — Convention: Boolean Naming, whose examples use `interface`.
::READ `$CONVENTIONS_TS/art/index.md` (Convention Index) — No Interface summary to keep in sync.
::READ `$CONVENTIONS_TS/package.json` (Manifest) — Package version `0.2.0`, files, and lint-only `ci`.
::READ `$CONVENTIONS/package.json` (Manifest) — Root `ci` runs `check:package-index`; generated metadata depends on package versions.
::READ `$ART_MD/package.json` (Manifest) — Root `@noodlestan/conventions-typescript` devDependency pin `0.2.0`.
::READ `$ART_MD/libs/primitives/src/codec/types.ts` (Source) — `ArtCodec` declaration, including `parse` and `serialize` overloads.
::READ `$ART_MD/libs/primitives/src/parser/types.ts` (Source) — `ParseResult` declaration.
::READ `$ART_MD/libs/primitives/src/serializer/types.ts` (Source) — `SerializeResult` declaration.
::READ `$ART_MD/libs/primitives/src/source/types.ts` (Source) — `ArtContentSource` and `ArtDocumentSource` declarations.
::READ `$ART_MD/libs/constructs/src/constructs/types.ts` (Source) — `BlockConstructMap` and `InlineConstructMap`, exempt declaration-merging interfaces.
::READ `$ART_MD/libs/primitives/CHANGELOG.md` (Changelog) — Current `0.0.11` entry and format.
::READ `$CONVENTIONS_TS/CHANGELOG.md` (Changelog) — Current `0.2.0` entry and format.

## Scope

This section describes the working scope coordinated by the Plan.

Apply the No-Interface convention to Art MD where `type` works, rework the convention so declaration-merging interfaces are explicitly allowed, release the convention, pin it in Art MD, regenerate meta, and release only the materially changed Art MD package.

### (Scope) Conventions: `@noodlestan/conventions-typescript`

- Rework `$CONVENTIONS_TS/art/src/types.md` Convention: No Interface: prefer `type`; allow `interface` only where declaration-merging semantics are required.
- Fix `$CONVENTIONS_TS/art/src/explicit-code.md` Convention: Boolean Naming: replace both `interface {` examples with named `type` object literals.
- Update `$CONVENTIONS_TS/art/index.md` summary line for No Interface.
- Bump `$CONVENTIONS_TS/package.json` `0.2.0` → `0.3.0`, add CHANGELOG `0.3.0`, sync generated metadata (`$CONVENTIONS/meta/conventions.json`, `$CONVENTIONS/packages/index.md`) and `$CONVENTIONS/package-lock.json`, commit release/package-lock separately, and pause for user `npm publish`.

### (Scope) Project: Art MD

- Bump root `$ART_MD/package.json` devDependency `@noodlestan/conventions-typescript` `0.2.0` → `0.3.0` after conventions publish.
- Convert 5 `interface` declarations in `$ART_MD/libs/primitives/src/**/types.ts` to `type` aliases; preserve `ArtCodec` overloads.
- Convert 7 `interface` declarations in `$ART_MD/tests/codec/scripts/**` to `type` aliases (test-harness hygiene; no release of `@art-md/codec-tests`).
- Keep `BlockConstructMap` and `InlineConstructMap` as `interface` in `$ART_MD/libs/constructs/src/constructs/types.ts`, retaining both `@conventions-ignore` annotations.
- Regenerate `dist/meta.json`, prove only `@art-md/primitives` materially changes, release `@art-md/primitives@0.0.12` (`release` commit with `package.json` + `CHANGELOG.md` only, then lockfile commit), and pause for user `npm publish`.

### Out of Scope

- **Art MD Website pin bump and deploy** — belongs to artificials-web: `$ART_MD_WEB/meta-docs.config.mts` currently pins `@art-md/primitives` `0.0.11`; bumping it to `0.0.12`, running `fetch-meta`/build/verification, and deploying are artificials-web work. Recorded as a downstream handoff in this plan's Follow Ups.
- **Docs Sidebar** — sequenced after this plan; owned by `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-docs-sidebar/plan.md`.
- **Bumping other workspace consumers of `@noodlestan/conventions-typescript@0.2.0`** — `$CONVENTIONS/package.json`, `$CONVENTIONS/packages/jsx/package.json`, `$CONVENTIONS/packages/typescript-testing/package.json`, and other checkouts (art-works, no-comply, purrception, noodlestan-web, commons, art-boards, art-rooms, workspace-tooling) remain at `0.2.0`; recorded as follow-up.
- **Releasing `@art-md/codec-tests`** — its 7 converted interfaces are internal test scripts with no meta/docs output and no library consumers; no version bump or publish is planned. A housekeeping release is a follow-up.
- **Publishing npm packages** — the user runs `npm publish` at each publish pause. Execution agents never publish.
- **Fixing `_records/package.art` Version drift in conventions** — `$CONVENTIONS_TS/_records/package.art` says `0.1.1`; not touched by the locked release-commit scope; recorded as follow-up.

## Execution Context

Execution occurs from `$WORKSPACE/`. Conventions work is performed in `$CONVENTIONS` on branch `main`; Art MD work is performed in `$ART_MD` on branch `main`. Current validated versions (2027-01-01): `@noodlestan/conventions-typescript@0.2.0`; Art MD libraries `@art-md/primitives@0.0.11`, `@art-md/constructs@0.0.12`, `@art-md/parser@0.0.11`, `@art-md/serializer@0.0.9`, `@art-md/codec@0.0.8`; test package `@art-md/codec-tests@0.0.4`; Art MD root DevDependency pin `@noodlestan/conventions-typescript@0.2.0`. The conventions repository's pre-commit hook runs `npm run peer:check` and `npm run ci`; `ci:root` includes `npm run check:package-index`, which regenerates `meta/conventions.json` and `packages/index.md` from each package's `package.json` and version, so a version bump requires a generated-metadata commit. Art MD's pre-commit hook runs clean, peer check, and `npm run ci` (which depends on `extract`); `dist/` is gitignored.

---

## Items:

| Iteration / Instructions                                                                     | Status  |
| -------------------------------------------------------------------------------------------- | ------- |
| Iteration: Rework TypeScript Conventions `./instructions/rework-typescript-conventions.md`   | `READY` |
| Iteration: Release TypeScript Conventions `./instructions/release-typescript-conventions.md` | `READY` |
| Iteration: Bump Art MD Conventions Pin `./instructions/bump-art-md-conventions-pin.md`       | `READY` |
| Iteration: Convert Primitives Interfaces `./instructions/convert-primitives-interfaces.md`   | `READY` |
| Iteration: Convert Codec Test Interfaces `./instructions/convert-codec-test-interfaces.md`   | `READY` |
| Iteration: Release Primitives Package `./instructions/release-primitives-package.md`         | `READY` |

### Iteration: Rework TypeScript Conventions

**Id:** `rework-typescript-conventions`

**Status:** `READY`

**Purpose:** Eliminate the contradiction between No Interface and the Boolean Naming examples, and make No Interface explicitly allow declaration-merging interfaces so `@art-md/constructs`'s open maps are compliant.

**Description:** Edit `$CONVENTIONS_TS/art/src/types.md`, `$CONVENTIONS_TS/art/src/explicit-code.md`, and `$CONVENTIONS_TS/art/index.md` with the exact text in this plan and the instruction file. No version bump, CHANGELOG, or generated-metadata changes in this iteration.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/rework-typescript-conventions.md`

**Changes:**

- Replace the Convention: No Interface section in `$CONVENTIONS_TS/art/src/types.md` with the expanded prefer-`type`, allow-declaration-merging rule.
- Replace both anonymous `interface {` examples in `$CONVENTIONS_TS/art/src/explicit-code.md` Convention: Boolean Naming with named `type` object literals.
- Update the No Interface summary in `$CONVENTIONS_TS/art/index.md` to match the new summary.
- Validate with `$CONVENTIONS_TS` `npm run lint` and `$CONVENTIONS` `npm run ci`.

**Dependencies:**

- None.

#### Commits:

| ID                              | Repository / Checkout / Branch        | Policy   | Hash  | Status     |
| ------------------------------- | ------------------------------------- | -------- | ----- | ---------- |
| `rework-typescript-conventions` | Conventions / `$CONVENTIONS` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `rework-typescript-conventions`

**Repository:** Conventions

**Message:**

```text
build(typescript): Allow interfaces where declaration merging is required.

- Prefer type declarations; permit interface for declaration merging.
- Replace interface examples in Boolean Naming with type literals.
```

### Iteration: Release TypeScript Conventions

**Id:** `release-typescript-conventions`

**Status:** `READY`

**Purpose:** Publish the reworked convention as `@noodlestan/conventions-typescript@0.3.0`, preserving the release-commit/lockfile split and pausing for the user to publish before any consumer pin is changed.

**Description:** Bump `$CONVENTIONS_TS/package.json` `0.2.0` → `0.3.0`, add the `0.3.0` CHANGELOG entry, regenerate `$CONVENTIONS/meta/conventions.json` and `$CONVENTIONS/packages/index.md`, create the release commit with only `package.json` + `CHANGELOG.md`, then commit generated metadata and `package-lock.json` separately, and stop for the user's `npm publish`.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/release-typescript-conventions.md`

**Changes:**

- `$CONVENTIONS_TS/package.json`: version `0.2.0` → `0.3.0`.
- `$CONVENTIONS_TS/CHANGELOG.md`: prepend `## 0.3.0` entry.
- `$CONVENTIONS/meta/conventions.json` and `$CONVENTIONS/packages/index.md`: regenerated package metadata (Version `0.3.0`, Published remains `0.2.0` until publish).
- `$CONVENTIONS/package-lock.json`: synced by `npm install`.
- Commits: `release(typescript): 0.3.0.` (only `package.json` + `CHANGELOG.md`), generated-metadata commit, and `package-lock.json` commit.
- Publish pause for user: `cd $CONVENTIONS_TS && npm publish`.

**Dependencies:**

- Iteration `rework-typescript-conventions`.

#### Commits:

| ID                                 | Repository / Checkout / Branch        | Policy   | Hash  | Status     |
| ---------------------------------- | ------------------------------------- | -------- | ----- | ---------- |
| `release-typescript`               | Conventions / `$CONVENTIONS` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |
| `sync-conventions-meta-typescript` | Conventions / `$CONVENTIONS` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |
| `update-lockfile-typescript`       | Conventions / `$CONVENTIONS` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `release-typescript`

**Repository:** Conventions

**Message:**

```text
release(typescript): 0.3.0.

- Allow interface where declaration merging is required; align Boolean Naming examples.
```

##### Commit: `sync-conventions-meta-typescript`

**Repository:** Conventions

**Message:**

```text
configs(conventions): Sync generated package metadata for typescript 0.3.0.
```

##### Commit: `update-lockfile-typescript`

**Repository:** Conventions

**Message:**

```text
chore(conventions): Update package-lock.json for typescript 0.3.0.
```

### Iteration: Bump Art MD Conventions Pin

**Id:** `bump-art-md-conventions-pin`

**Status:** `READY`

**Purpose:** Make Art MD consume the reworked `@noodlestan/conventions-typescript@0.3.0` from the registry after the conventions publish pause clears.

**Description:** Edit only the Art MD root `package.json` devDependency and sync its lockfile, following the existing `records(art-md): Bump conventions-typescript devDependency.` pattern. The five libraries do not pin conventions.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/bump-art-md-conventions-pin.md`

**Changes:**

- `$ART_MD/package.json`: `devDependencies["@noodlestan/conventions-typescript"]` `0.2.0` → `0.3.0`.
- `$ART_MD/package-lock.json`: synced by `npm install`.
- Commit both files together as `records(art-md): Bump conventions-typescript devDependency.`.

**Dependencies:**

- Iteration `release-typescript-conventions` and the user's publish of `@noodlestan/conventions-typescript@0.3.0`.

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

Delegate Iteration 1 (`rework-typescript-conventions`) and Iteration 2 (`release-typescript-conventions`) in order; stop at the conventions publish pause until the user publishes `@noodlestan/conventions-typescript@0.3.0`. Then delegate Iteration 3 (`bump-art-md-conventions-pin`), Iterations 4–5 (`convert-primitives-interfaces`, `convert-codec-test-interfaces`), and Iteration 6 (`release-primitives-package`); stop at the Art MD publish pause until the user publishes `@art-md/primitives@0.0.12`. Do not start the Docs Sidebar plan until the handoff is complete.

### Blockers

- **`@noodlestan/conventions-typescript@0.3.0`** must be published by the user after Iteration 2 before Iteration 3 can resolve the new pin.
- **`@art-md/primitives@0.0.12`** must be published by the user after Iteration 6 before the downstream Art MD Website pin bump can consume it.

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

**Instructions:** (From `$CONVENTIONS/packages/typescript/_guide.md`)

Run from `$CONVENTIONS/`:

```bash
npm ci # to install conventions dependencies.
```

**Instructions:** (From `$ART_MD/_guide.md`)

Run from `$ART_MD/`:

```bash
npm ci # to install Art MD dependencies.
```

### Verifying Step

**Purpose:** Confirm a step is correct before continuing.

**Instructions:** (From `$CONVENTIONS/packages/typescript/_guide.md`)

From `$CONVENTIONS_TS/`:

```bash
npm run lint # prettier check on the conventions package
```

From `$CONVENTIONS/`:

```bash
npm run ci # lint, scripts tests, check:package-index, and turbo ci
npm run peer:check # enforces Noodlestan commons conventions
```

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

**Instructions:** (From `$CONVENTIONS_TS/_guide.md` and `$ART_MD/_guide.md`)

From `$CONVENTIONS_TS/`:

```bash
npm run lint
```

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

- **Conventions audit (all files in `$CONVENTIONS_TS/art/src/*.md`)**: `control-flow.md` — no `interface`; `filesystem.md` — no `interface`; `flat-code.md` — no `interface`; `literals.md` — no `interface`; `strict-code.md` — no `interface`; `types.md:14` — `interface User` under **Avoid** (intentional illustration; reworked convention keeps it under Avoid); `explicit-code.md:135` — anonymous `interface {` under **Avoid** of Convention: Boolean Naming; `explicit-code.md:145` — anonymous `interface {` under **Prefer** of Convention: Boolean Naming. The two `explicit-code.md` examples contradict No Interface (and are syntactically anonymous interfaces); both are replaced with named `type` literals. `art/index.md:38` repeats the old summary and is updated.

- **Proposed exact Convention: No Interface text** (to be written to `$CONVENTIONS_TS/art/src/types.md`):

  ````md
  ## Convention: No Interface

  **Summary:** Prefer `type` declarations; use `interface` only where its declaration-merging semantics are required.

  **Avoid:**

  ```ts
  interface User {
    name: string;
    email: string;
  }
  ```

  **Prefer:**

  ```ts
  type User = {
    name: string;
    email: string;
  };
  ```

  **Allowed:**

  ```ts
  // Open registry: other modules or packages may augment this interface.
  export interface BlockConstructMap {
    SectionBlock: SectionBlock;
  }
  ```

  Use `interface` only when the type must remain open to declaration merging, including module or global augmentation. Name the merge site in a comment and keep any repository convention-ignore annotation where the project requires one.
  ````

- **Proposed exact Boolean Naming replacements** (`$CONVENTIONS_TS/art/src/explicit-code.md`): **Avoid** block becomes `const isActive = true;` followed by `type Toggle = { readonly isVisible: boolean; active: () => boolean; };`; **Prefer** block becomes `const active = true;` followed by `type Toggle = { readonly visible: boolean; isActive: () => boolean; };`. **Proposed index summary** (`$CONVENTIONS_TS/art/index.md:38`): `- **No Interface** – Prefer \`type\` declarations; use \`interface\` only where its declaration-merging semantics are required.`

- **Conventions release mechanics**: `$CONVENTIONS_TS/package.json` is `@noodlestan/conventions-typescript` `0.2.0`, `private: false`, `files: ["art","README.md","LICENSE-MIT","CHANGELOG.md"]`, `scripts.ci = npm run lint` (lint only; no build/test). Root `$CONVENTIONS/package.json` has `ci:root = npm run lint && npm run test:scripts && npm run check:package-index`, and `lefthook.yml` runs `peer:check` then `ci` pre-commit. `check:package-index` runs `generate:package-index` and fails if `$CONVENTIONS/meta/conventions.json` or `$CONVENTIONS/packages/index.md` is dirty/unstaged. Both are generated from each package's `package.json` version (and `npm info` for published version), so the `0.2.0` → `0.3.0` bump requires committing these two generated files in addition to the locked `package.json` + `CHANGELOG.md` release commit and the separate lockfile commit. `$CONVENTIONS_TS/_records/package.art` currently records `Version: 0.1.1` (pre-existing drift; not edited here). Because `$CONVENTIONS/packages/jsx/package.json:37` and `$CONVENTIONS/packages/typescript-testing/package.json:36` stay pinned to `0.2.0`, `npm install` after the `0.3.0` bump also adds lockfile entries for nested registry copies of `@noodlestan/conventions-typescript@0.2.0` under those workspaces; this is expected and is not a pin change to those packages.

- **Art MD release mechanics**: `$ART_MD/package.json` line 74 pins `@noodlestan/conventions-typescript` `0.2.0`; no `libs/*/package.json` pins it. Current versions: primitives `0.0.11`, constructs `0.0.12`, parser `0.0.11`, serializer `0.0.9`, codec `0.0.8`, codec-tests `0.0.4`. `libs/primitives/dist/meta.json` currently declares the five symbols with `"kind": "interface"`; after conversion they become `"kind": "type"`, descriptions and members unchanged. `turbo.json` `ci` depends on `extract`; `dist/meta.json` is gitignored. `libs/primitives/package.json` has no `prepack`, so run `npm run extract` before user publish (pre-commit hook also runs it).

### Findings

- **All five primitives interfaces are convertible, including `ArtCodec` with overloads.** A TypeScript object type literal supports repeated method signatures, and a strict compile of the exact overload shape succeeded with TypeScript 5.9.3. The prior archived note claiming overload collapse is superseded by this validation.
- **Only constructs maps require `interface`.** They are open registries explicitly designed for declaration merging; keeping them retains structural types `ConstructMap`, `BlockContent`, `InlineContent`, and `Construct` unchanged. No other declaration in the repository uses declaration merging, heritage from these names, or `implements`.
- **Two convention examples are contradictory.** `explicit-code.md` line 145 uses `interface` inside a **Prefer** block; line 135 uses the same invalid anonymous `interface` inside **Avoid**. Replacing both with named `type` literals removes the contradiction without weakening the boolean-naming lesson.
- **A conventions release creates generated metadata churn beyond `package.json` + `CHANGELOG.md`.** Because `check:package-index` is part of `ci` and pre-commit, `$CONVENTIONS/meta/conventions.json` and `$CONVENTIONS/packages/index.md` must be regenerated and committed after the version bump. The lockfile is also separate.
- **Art MD's published meta diff is primitives-only.** The source changes are confined to `libs/primitives/src/*/types.ts`; constructs' exempt interfaces are untouched. `@art-md/constructs`, `@art-md/parser`, `@art-md/serializer`, and `@art-md/codec` require no version bump or republish.
- **The test harness has 7 interfaces, all plain shapes.** They are converted for repository consistency, but `@art-md/codec-tests` has no extraction/meta and no library consumers, so it is not released here.
- **The website consumes primitives meta by version pin.** `$ART_MD_WEB/meta-docs.config.mts` pins `@art-md/primitives` `0.0.11`; the website pin bump, build, verification, and deploy are artificials-web work.

### Decisions

- **Keep the convention title `No Interface`** while broadening it to "prefer `type`; allow `interface` for declaration merging". Keeping the title preserves the existing `@conventions-ignore Conventions: Typescript / Types / No Interface` reference and all documentation links; the summary carries the nuanced rule.
- **Allow `interface` only for declaration-merging semantics**, including module and global augmentation. This covers the constructs maps and any future open registry; plain object shapes must remain `type` aliases.
- **Version bump `0.2.0` → `0.3.0`** for `@noodlestan/conventions-typescript`: this changes a normative convention (new allowed case), a feature-level change rather than a typo/patch; the package's history uses minor bumps for rule amendments and patch bumps for fixes. CHANGELOG entry:

  ```md
  ## 0.3.0

  ### Changed

  - **Types / No Interface** – Prefer `type` declarations and allow `interface` only where declaration merging is required.
  - **Explicit Code / Boolean Naming** – Replace `interface` examples with `type` declarations to match No Interface.
  ```

- **Release commit contains only `$CONVENTIONS_TS/package.json` + `$CONVENTIONS_TS/CHANGELOG.md`**. Generated metadata (`$CONVENTIONS/meta/conventions.json`, `$CONVENTIONS/packages/index.md`) is committed separately next, then `$CONVENTIONS/package-lock.json`. This preserves the locked release-commit/lockfile split and satisfies `check:package-index`.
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

- `$CONVENTIONS_TS/art/src/types.md` — reworked Convention: No Interface.
- `$CONVENTIONS_TS/art/src/explicit-code.md` — Boolean Naming examples use `type`.
- `$CONVENTIONS_TS/art/index.md` — updated summary.
- `$CONVENTIONS_TS/CHANGELOG.md` — `0.3.0` entry.
- `$CONVENTIONS_TS/package.json` — version `0.3.0`.
- `$CONVENTIONS/meta/conventions.json` and `$CONVENTIONS/packages/index.md` — regenerated package metadata.
- `$ART_MD/package.json` — conventions devDependency pin `0.3.0`.
- `$ART_MD/libs/primitives/src/**/types.ts` — five contracts converted to `type`.
- `$ART_MD/tests/codec/scripts/**` — seven test interfaces converted to `type`.
- `$ART_MD/libs/primitives/CHANGELOG.md` and `$ART_MD/libs/primitives/package.json` — `0.0.12`.

### Follow Ups

- **Art MD Website handoff** — after the user publishes `@art-md/primitives@0.0.12`, artificials-web must update `$ART_MD_WEB/meta-docs.config.mts` (`@art-md/primitives` `0.0.11` → `0.0.12`), run `npm run fetch-meta`, build, verify the five contracts still render with members/descriptions as `type` declarations, and deploy via its own plan before Docs Sidebar starts.
- **Other `@noodlestan/conventions-typescript` consumers** — `$CONVENTIONS/package.json`, `$CONVENTIONS/packages/jsx/package.json`, `$CONVENTIONS/packages/typescript-testing/package.json`, and other checkouts remain pinned to `0.2.0`; audit and bump them separately.
- **`@noodlestan/conventions-typescript` package record** — `$CONVENTIONS_TS/_records/package.art` reports `Version: 0.1.1`; sync if repository policy requires.
- **`@art-md/codec-tests` housekeeping release** — optional `0.0.5` release for the converted test-script interfaces; not needed for docs or runtime.
- **Add `prepack: npm run extract` to `@art-md/primitives`** (carried from Extraction Corrections) so meta cannot be stale at publish time; this plan explicitly runs `npm run extract` before the publish pause.

### Feedback

- None.
