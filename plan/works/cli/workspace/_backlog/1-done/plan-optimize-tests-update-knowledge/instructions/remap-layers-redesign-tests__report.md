# Sub-Agent REPORT

**Plan:** `optimize-tests-update-knowledge`

**Iteration Id:** `remap-layers-redesign-tests`

**Outcome:** `COMPLETED`

## Evidence

### Changes

| Goal                                                                                                           | Outcome                                                                                                                                                                                                                                                                                                   |
| -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Create `knowledge/operations.md` (do* layer, guards, delegations, command mapping)                             | Created from the implementations; committed `2075389`                                                                                                                                                                                                                                                     |
| Create `knowledge/git.md` (all `private/git/` helpers, signatures, Checkout-vs-primitives) + missing git tests | Created; the four named test files already existed with happy/unhappy cases (audit seed correction) — verified, no new tests needed; committed `9382fc5`                                                                                                                                                  |
| Create `knowledge/scan.md` (scan functions, states, `remoteFetch`, performance)                                | Created; committed `3c4e037`                                                                                                                                                                                                                                                                              |
| Redesign test strategy + mock patterns, add remaining missing tests, update audit                              | Strategy documented in `knowledge/index.md` (Test Strategy section) and audit section 6; 8 new test suites (options parsers, `formatError`, `normalizeRecordPaths`, `removeLegacyBundle`, all three `private/repositories/` units); vitest `testTimeout`/`hookTimeout` raised to 10s; committed `2878a19` |

#### Files changed

- `knowledge/operations.md` — new. Per-operation guards/side effects/delegations and the
  command → operation mapping, including the finding that workspace pull/push call
  `simple-git` directly instead of the git-layer helpers.
- `knowledge/git.md` — new. All 14 helpers (primitives-only), the query-never-throws /
  mutation-throws contract, and the `remoteFetch` swallow exception.
- `knowledge/scan.md` — new. Four scan functions, git-probe composition, the nine states,
  `can`/`should`/`issues` semantics (incl. `can('pull'/'push')` ignoring ahead/behind),
  `remoteFetch`/refetch behaviour, and scan cost/perf notes.
- `knowledge/index.md` — links to the three layer docs; Test Strategy section (fixture
  rules, adopted patterns, timeout rationale).
- `vitest.config.ts` — `testTimeout: 10_000`, `hookTimeout: 10_000` (audit performance
  flag; the 5s-default flake reproduced once during this plan's own pre-commit runs).
- New tests: `src/options/parseOutputModeOption.test.ts`,
  `src/options/parseConfigDebugOption.test.ts`, `src/config/private/formatError.test.ts`,
  `src/config/private/normalizeRecordPaths.test.ts`,
  `src/config/private/removeLegacyBundle.test.ts`,
  `src/private/repositories/createPackageStateRecord.test.ts`,
  `src/private/repositories/scanPackageStateRecord.test.ts` (execSync mocked),
  `src/private/repositories/getRepositoryCheckoutPackages.test.ts`.
- Audit attachment updated with redesign decisions (committed by the delegator in the
  planning repo). No production code changed (`vitest.config.ts` is test configuration).

### Verification

- All three knowledge files exist at `cli/workspace/knowledge/{operations,git,scan}.md` and
  document the required items (mapping, Checkout-vs-primitives, `remoteFetch`, scan perf).
- Named missing tests exist (the four git suites pre-existed; the eight added suites pass);
  no `it.todo()` tests remain.
- From `$PACKAGE`: `npm run ci` passed (build, lint, unit tests with coverage — lines
  96.34% against the 90% threshold — and integration tests). Pre-commit hooks (full
  art-works `ci`) passed on all four commits; one hook run hit the known timeout flake and
  passed on retry.
- Test totals now: 99 test files (91 + 8 new), unit + integration green.

### Commits

| Repository               | Hash      | Message                                                        | Pushed          |
| ------------------------ | --------- | -------------------------------------------------------------- | --------------- |
| Art Works (`$ART_WORKS`) | `2075389` | `docs(architecture): document operations layer`                | No (local only) |
| Art Works (`$ART_WORKS`) | `9382fc5` | `docs(architecture): document git layer and add missing tests` | No (local only) |
| Art Works (`$ART_WORKS`) | `3c4e037` | `docs(architecture): document scan layer`                      | No (local only) |
| Art Works (`$ART_WORKS`) | `2878a19` | `test: add missing tests and adopt mock patterns`              | No (local only) |

Note on `9382fc5`: the blueprint message says "and add missing tests", but the four named
git test files already existed (audit seed-data correction); the commit is docs-only and
`git.md` records the verified test coverage.

## Blockers (if any)

None.

## Feedback

### For the planner

- The plan's mock-pattern names (`mockGitRepo`, `mockCheckout`, `mockWorkspaceContext`)
  map onto existing factories (`makeGit*` fixtures, `makeCheckoutFixture`,
  `createWorkspaceContextMock`); adopting the existing names in the strategy doc avoids
  churn. The genuinely new pattern from Iteration 3 is the command-boundary module-mock
  (loaders/hydrate/scan mocked, store pre-populated), now documented in `knowledge/index.md`.

### For the technical writers

- `operations.md` and `scan.md` record two asymmetries worth a future cleanup decision:
  workspace pull/push bypass `private/git/` helpers, and `can('pull'/'push')` ignoring
  ahead/behind while `should` checks it (only sanity's `syncCheckouts` uses `should`).

### For the crew

- None.
