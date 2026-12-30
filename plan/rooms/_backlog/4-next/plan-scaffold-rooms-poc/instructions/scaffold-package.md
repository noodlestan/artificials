# Instructions: scaffold-package

**Plan:** `scaffold-rooms-poc`  
**Iteration:** 1 — `scaffold-package`  
**Status:** `DRAFT`

## Context

Scaffold the throwaway Art Rooms PoC package skeleton at `$ART_ROOMS_POC`
(`cli/rooms-poc` in the Art Rooms implementation repository) by cloning the
package foundation of `$ART_RELAYBOARD`
(`$WORKSPACE/checkouts/art-boards/cli/relayboard` in the Art Boards
repository) and stripping everything relayboard-specific.

Decisions already made — do not revisit:

- Package name is `@art-rooms/poc` (not `@art-rooms/envelopes-cli`); bin is
  `art-rooms-poc`.
- Clone source is `$ART_RELAYBOARD` in Art Boards, not a path inside Art Rooms.
- Scope is the skeleton only: manifest, build/test/lint configuration,
  `src/` and `test/` placeholders, release files, package guide, and package
  record. No command surface and no `@opencode-ai/sdk` wiring in this
  iteration; that lands in a later, separately planned step.
- The PoC is throwaway and never published: `private` `true` in the manifest
  and `published` `false` in the package record.
- Do not touch any `knowledge/` files in Art Rooms or in `$ART_ROOMS_POC`.

### Path Variables

| Variable              | Resolved Path                                    | Purpose                             |
| --------------------- | ------------------------------------------------ | ----------------------------------- |
| `$WORKSPACE`          | Current working directory                        | Workspace root directory            |
| `$ARTIFICIALS`        | `$WORKSPACE/checkouts/artificials`               | Planning repository                 |
| `$ART_ROOMS_PLANNING` | `$ARTIFICIALS/plan/rooms`                        | The Art Rooms planning package      |
| `$ART_ROOMS`          | `$WORKSPACE/checkouts/art-rooms`                 | Art Rooms implementation repository |
| `$ART_ROOMS_POC`      | `$ART_ROOMS/cli/rooms-poc`                       | Art Rooms PoC package (throwaway)   |
| `$ART_RELAYBOARD`     | `$WORKSPACE/checkouts/art-boards/cli/relayboard` | Scaffold clone source               |

### Mandatory Reading

- `$WORKSPACE/knowledge/conventions/writing-commit-message.art` — commit
  message format, types, and scopes.
- `$ART_ROOMS/_guide.md` — repository layout, conventions, setup, and
  verification.
- `$ART_ROOMS_POC/knowledge/overview.md` — tool purpose and opencode-first
  stance (read only; do not edit knowledge files).
- `$ART_RELAYBOARD/package.json`, `$ART_RELAYBOARD/_guide.md`, and
  `$ART_RELAYBOARD/_records/package.art` — clone sources to copy/adapt.

## Changes

All paths below are relative to `$ART_ROOMS_POC` unless stated otherwise.

### 1. Package foundation

- Create `package.json`:
  - `name`: `@art-rooms/poc`
  - `version`: `0.0.1`
  - `bin`: `art-rooms-poc` → `./dist/index.mjs`
  - `type`: `module`
  - `engines.node`: `>=22`
  - `private`: `true` (never published); no `publishConfig`
  - `repository.url` of Art Rooms with `directory` `cli/rooms-poc`
  - `files`: `dist`, `README.md`, `LICENSE-MIT`, `CHANGELOG.md`
  - `scripts` mirroring `$ART_RELAYBOARD/package.json`: `dev`, `lint`,
    `lint:fix`, `build`, `build:clean`, `test`, `test:unit`,
    `test:integration`, `ci`
  - No runtime or dev dependencies: the skeleton uses the Art Rooms root
    workspace toolchain (`@noodlestan/esbuild`, eslint, prettier, tsc,
    vitest are hoisted from `$ART_ROOMS`).
- Copy and adapt from `$ART_RELAYBOARD`, unchanged except where formatting
  by the root prettier config requires it:
  - `tsconfig.json`
  - `tsconfig.build.json`
  - `build.config.mjs` (entry point `src/index.ts`)
  - `vitest.config.ts`
  - `.eslintignore`
  - `.prettierignore`
  - `.npmignore`
  - `.vscode/launch.json`
- Run `npm install` at `$ART_ROOMS` so the new `cli/**` workspace is linked
  and `package-lock.json` gains the `cli/rooms-poc` workspace entry. Include
  the lockfile update in this commit. Add no new root devDependencies.

### 2. Source and test skeleton

- Create `src/constants.ts` exporting
  `CLI_NAME = '@art-rooms/poc'` (mirroring
  `$ART_RELAYBOARD/src/constants.ts`).
- Create `src/index.ts` re-exporting `CLI_NAME` from `./constants.ts`
  (mirroring `$ART_RELAYBOARD/src/index.ts`). No command surface.
- Create `src/index.test.ts` mirroring `$ART_RELAYBOARD/src/index.test.ts`,
  asserting `CLI_NAME` is `@art-rooms/poc`. This keeps `test:unit` coverage
  above the `vitest.config.ts` thresholds (`src/index.ts` is excluded).
- Create `test/` with a `.gitkeep` placeholder so the directory is tracked;
  integration tests land with the command surface in a later plan.
- Strip all relayboard-specific content: no SolidJS application, no
  relayboard record logic, no WebSocket transport, no relayboard
  dependencies.

### 3. Release files and package guide

- Create `README.md` adapted from `$ART_RELAYBOARD/README.md`: title
  `@art-rooms/poc`, throwaway/never-published status note, usage via the
  `art-rooms-poc` bin, and the script list. Do not advertise `npm install`
  from a registry.
- Copy `LICENSE-MIT` from `$ART_RELAYBOARD/LICENSE-MIT`.
- Create `CHANGELOG.md` with a `0.0.1` `Added` entry for the package
  foundation of `@art-rooms/poc`.
- Create `_guide.md` adapted from `$ART_RELAYBOARD/_guide.md`: package
  overview (`@art-rooms/poc`, binary `art-rooms-poc`, throwaway skeleton),
  layout (`src/`, `test/`, `_records/`, `knowledge/`), records management,
  conventions (`::READ ../../_guide.md`), and operating instructions
  (setup from the repository root; lint/build/test verification from the
  package). Drop relayboard-specific workflows, roadmap/backlog sections,
  and the SolidJS/session description.

### 4. Package record

- Create `_records/package.art` mirroring
  `$ART_RELAYBOARD/_records/package.art` with relayboard identity removed:
  - Heading: `## Package: Art Rooms PoC`
  - `Canonical Name`: `@art-rooms/poc` (must equal the manifest `name`)
  - `Path`: `cli/rooms-poc` (must equal manifest `repository.directory`)
  - `Bin`: `art-rooms-poc`: `./dist/index.mjs`
  - `Published`: `false`; `Private`: `true` (must mirror manifest `private`)
  - `Description` and `Keywords` identical to `package.json` (the peer
    check compares them), `Author` `Noodlestan Collective`,
    `Owner` `Project: Art Rooms`, `Namespace: Art Rooms`,
    `License: Noodlestan 2026 MIT`, `Language: TypeScript`,
    `Engines` Node `>=22`, `PackageFile` `package.json`
  - No `Deployment` field and no npm deployment record: the PoC is never
    published.

### 5. Fold-in: conventions-typescript bump

- In `$ART_ROOMS/package.json`, bump devDependency
  `@noodlestan/conventions-typescript` from `0.1.0` to `0.2.0` and
  regenerate `package-lock.json` with `npm install` at `$ART_ROOMS`.

## Commits

Commit in Art Rooms (`$ART_ROOMS`, branch `main`) only, policy `NOPUSH`:
commit locally, never push, never publish. Messages follow
`$WORKSPACE/knowledge/conventions/writing-commit-message.art`
(`{type}({scope}): {Description}.`, end with a dot, under 120 characters).

| #   | Files                                                                                                                                                                                                                            | Message                                                                                  |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| 1   | `package.json`, `tsconfig.json`, `tsconfig.build.json`, `build.config.mjs`, `vitest.config.ts`, `.eslintignore`, `.prettierignore`, `.npmignore`, `.vscode/launch.json`, and the `$ART_ROOMS/package-lock.json` workspace update | `scaffold(rooms-poc): Add the package manifest and build, test, and lint configuration.` |
| 2   | `src/constants.ts`, `src/index.ts`, `src/index.test.ts`, `test/.gitkeep`                                                                                                                                                         | `scaffold(rooms-poc): Scaffold the source and test directories with placeholders.`       |
| 3   | `README.md`, `LICENSE-MIT`, `CHANGELOG.md`, `_guide.md`                                                                                                                                                                          | `scaffold(rooms-poc): Add the package README and license files.`                         |
| 4   | `_records/package.art`                                                                                                                                                                                                           | `records(rooms-poc): Record the Art Rooms PoC package and its bin.`                      |
| 5   | `$ART_ROOMS/package.json`, `$ART_ROOMS/package-lock.json` (conventions-typescript bump)                                                                                                                                          | `records(art-rooms): Bump @noodlestan/conventions-typescript to 0.2.0.`                  |

Commit ids from the plan: `scaffold-package-foundation`,
`scaffold-source-test-skeleton`, `add-package-release-files`,
`record-rooms-poc-package`, plus the fold-in bump commit (#5).

Do not commit the plan amendments or this instructions file in
`$ARTIFICIALS`; the architect integrates those. Do not use `--no-verify`
unless a hook failure is unrelated and reported.

## Verification

Run from `$ART_ROOMS` first if dependencies are not installed:

```bash
npm ci
```

Run from `$ART_ROOMS_POC` — all MUST pass:

```bash
npm run lint
npm run build
npm run test:unit
npm run test:integration
```

Then run from `$ART_ROOMS`:

```bash
npm run lint
node $WORKSPACE/checkouts/commons/cli/peer/dist/index.mjs check --root $WORKSPACE/checkouts/art-rooms
```

Expected outcomes:

- Package `lint` (prettier check, eslint, `tsc --noEmit`) passes; fix
  formatting with `npm run lint:fix` from `$ART_ROOMS_POC` if needed and
  include the fixes in the relevant commit above.
- `build` produces `dist/index.mjs` (git-ignored; do not commit `dist/`).
- `test:unit` passes with coverage thresholds met.
- Root `lint` (prettier check over the repository) passes.
- Peer check reports `passed with no findings` (description, keywords,
  private, canonical name, and directory in `_records/package.art` mirror
  `package.json`; `@noodlestan/conventions-typescript@0.2.0` satisfies the
  registry dependency sets).

Report back with: files created, the verification command outputs above,
commit hashes in order, and any deviations or blockers with evidence.
