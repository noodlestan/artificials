# Instructions: `add-construct-entity-kind`

**Plan:** `non-module-entities`

**Iteration Id:** `add-construct-entity-kind`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `./instructions/add-construct-entity-kind__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `add-construct-entity-kind`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable                    | Resolved Path                        | Purpose                                 |
| --------------------------- | ------------------------------------ | --------------------------------------- |
| `$WORKSPACE`                | Current working directory            | Workspace root directory.               |
| `$PURRFILES`                | `$WORKSPACE/checkouts/purrfiles`     | Checkout where execution takes place.   |
| `$ENTITIES`                 | `$PURRFILES/libs/purrfiles-entities` | The package gaining the construct kind. |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web`  | This plan's home.                       |

## Working Agreements

The plan workflow runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `add-construct-entity-kind`, created `{artefacts}`, thumbs up. If something goes wrong, report the blocker instead of a summary.

## Goals

`@noodlestan/purrfiles-entities` can represent a construct entity with named parts, the meta service can query constructs, and `ENTITY_TYPES` admits `'construct'` — mirroring the existing `Module` kind exactly.

## Mandatory Reading

- Guide: `$PURRFILES/_guide.md` — Setting Up, Verifying Completion.
- Conventions: TypeScript — `$PURRFILES/node_modules/@noodlestan/conventions-typescript/art/index.md`.
- Plan: `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-non-module-entities/plan.md` — Draft IA (decided) and Decisions D1–D5.
- Reference: `$ENTITIES/src/entities/Module/types.ts` and `createModuleEntityPartial.ts` — the pattern to mirror.
- Reference: `$ENTITIES/src/{constants.ts, createMetaService.ts, types.ts}` — registry, service, and API types being extended.
- Reference: `$ENTITIES/src/createMetaService.test.ts` — test patterns to extend.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$PURRFILES/_guide.md`)

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Verifying Step

**Instructions:** (From `$ENTITIES/package.json`)

From `$ENTITIES/`:

```bash
npm run ci # build, lint, and test with coverage
```

### Verifying Completion

**Instructions:** (From `$PURRFILES/_guide.md`)

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci # lint, then every package's ci
```

---

## Changes

Create the `Construct/` entity kind mirroring `Module/` (types, partial factory, barrel), widen `ENTITY_TYPES`, add construct queries to the meta service, and cover them with tests. No extractor changes in this iteration (next iteration consumes these types).

- Step 1 / 4 — Create the Construct entity kind
- Step 2 / 4 — Widen `ENTITY_TYPES`; add meta-service construct queries
- Step 3 / 4 — Tests
- Step 4 / 4 — Commit `add-construct-entity-kind`

## Steps

Run commands from `$ENTITIES/` unless stated otherwise.

### Step `1 / 4` — Create the Construct entity kind

Create `src/entities/Construct/types.ts` (mirroring `Module/types.ts`; flat per-part file keys because the extraction harness constrains files to `Record<string, string | string[]>`, as landed):

```ts
import type { PurrfilesEntityData, PurrfilesEntityPartial } from '../types.js';

/** The parts a construct may implement. A construct carries only the parts it implements. */
export type ConstructPartKind = 'factory' | 'parser' | 'serializer';

/** The files of one construct part. */
export type ConstructPartFiles = {
  index?: string;
  types?: string;
  functions: string[];
};

/** The files of a construct entity: its aggregate index plus per-part files. */
export type ConstructEntityFiles = {
  index?: string;
  parts: Partial<Record<ConstructPartKind, ConstructPartFiles>>;
};

/** One construct part's extracted content: its function names and symbol tables. */
export type ConstructPartData = {
  functions: string[];
  symbols: PurrfilesEntityData['symbols'];
};

export type ConstructEntityPartial = PurrfilesEntityPartial & {
  type: 'construct';
};

export type ConstructEntityData = ConstructEntityPartial &
  PurrfilesEntityData & {
    parts: Partial<Record<ConstructPartKind, ConstructPartData>>;
    /** Aggregated function names across parts, in part order. */
    functions: string[];
  };
```

(If `PurrfilesEntityData['symbols']` does not resolve as expected, mirror how `ModuleEntityData`'s consumers type `symbols` and adjust — do not invent a parallel symbols shape.)

Create `src/entities/Construct/createConstructEntityPartial.ts` mirroring `createModuleEntityPartial.ts` (`EntityDataBasePartial<'construct'>`, `path`, optional `module`).

Create `src/entities/Construct/index.ts` with the same `// @index(…)` header comment as `Module/index.ts`, exporting `./createConstructEntityPartial.js` and `./types.js`.

In `src/entities/index.ts`, add `export * from './Construct/index.js';` (keep the generated-index comment and existing exports).

### Step `2 / 4` — Widen `ENTITY_TYPES`; add meta-service construct queries

- `src/constants.ts`: `export const ENTITY_TYPES: string[] = ['module', 'construct'];`
- `src/types.ts` (`PurrfilesMetaAPI`): add, mirroring the module queries:
  - `getPackageConstructNames(pkg: string): string[];`
  - `packageHasConstruct(pkg: string, name: string): boolean;`
  - `getConstructMaybe(pkg: string, name: string): ConstructEntityData | undefined;`
    (import `ConstructEntityData` alongside `ModuleEntityData`.)
- `src/createMetaService.ts`: implement the three queries mirroring `getPackageModuleNames` / `packageHasModule` / `getModuleMaybe` with type `'construct'`; return them in the API object.

### Step `3 / 4` — Tests

Extend `src/createMetaService.test.ts` (mirror its existing module cases):

- Construct entities are indexed and returned by `getPackageConstructNames` / `getConstructMaybe`.
- `packageHasConstruct` true/false cases.
- Duplicate construct entity (same package+type+name) throws, mirroring the existing duplicate-module assertion if present.

### Step `4 / 4` — Commit `add-construct-entity-kind`

---

#### Commit: `add-construct-entity-kind`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(purrfiles-entities): Add construct entity kind with parts.

- Widen `ENTITY_TYPES` with `construct`; add meta-service construct queries.
```

Stage only changes under `$ENTITIES/src/`. Format first with the package's own command:

```bash
cd $ENTITIES && npm run lint:fix
```

The pre-commit hook runs `npm run ci` at the repository root; it must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify that `npm run ci` passes in `$ENTITIES/` and that the repository-root ci passes (via the pre-commit hook).
- Verify `ENTITY_TYPES` includes `'construct'` and the new service queries are exported on `PurrfilesMetaAPI`.
- Verify no existing `Module` behaviour changed (existing tests unmodified and green).
- Report according to the "How to Report Back to the Delegator" instructions.
