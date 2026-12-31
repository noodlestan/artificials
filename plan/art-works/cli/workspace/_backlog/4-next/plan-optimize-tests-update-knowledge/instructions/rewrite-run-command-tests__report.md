# Sub-Agent REPORT

**Plan:** `optimize-tests-update-knowledge`

**Iteration Id:** `rewrite-run-command-tests`

**Outcome:** `COMPLETED`

## Evidence

### Changes

| Goal                                                                       | Outcome                                                                                                                                                                                                                                                                     |
| -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Baseline current `run*` tests                                              | From the audit: `runCheckoutsRun` 164 lines / 6 cases / 14 git calls; `runPull` 91/3/6; `runPush` 98/3/6; `runSync` 222/8/24; `runSanity` 448/17/51                                                                                                                         |
| Rewrite `runCheckoutRun.test.ts` as mocked orchestration (no git fixtures) | `runCheckoutsRun.test.ts` rewritten (166 lines, 6 cases, 0 git calls): argument validation, `--all`, pattern matching, non-zero-exit failure, no-match warning, not-cloned failure — asserted via delegation to a mocked `doCheckoutRun` plus logged operations             |
| Verify / simplify `runPull`, `runPush`, `runSanity`, `runSync`             | All four rewritten to the same pattern (mocked loaders/hydrate/scan, pre-populated store, spied `do*`): pull 124 lines / 4 cases (+dirty/not-cloned gate), push 124/4 (+gate case), sync 169/8, sanity 186/8; 0 git fixture calls in all five files (101 setups eliminated) |
| Update audit attachment with before/after comparison                       | Section 6 of `plan__test-coverage-audit.md` records per-file before/after, eliminated setups, and coverage moves (committed by the delegator in the planning repo)                                                                                                          |
| Commit `rewrite-run-command-tests`                                         | `84f91b3` in `$ART_WORKS`, blueprint message verbatim, not pushed (delegator instruction: local only)                                                                                                                                                                       |

#### Files changed

- `src/commands/checkouts/runCheckoutsRun.test.ts` — mocked scan + `doCheckoutRun` (mock
  mirrors the real logging contract; real execution stays covered in `doCheckoutRun.test.ts`).
- `src/commands/pull/runPull.test.ts`, `src/commands/push/runPush.test.ts` — mocked
  scan/`do*`/workspace boundaries; file-existence git assertions replaced by delegation
  assertions; added can-gate skip cases.
- `src/commands/sync/runSync.test.ts` — mocked boundaries; stale-tracking-ref case dropped
  (git layer), workspace-pull-failure case replaced by checkout pull-failure-skips-push
  (previously untested `runSync` rule; workspace variant lives in `syncWorkspaceCheckout`).
- `src/commands/sanity/runSanity.test.ts` — 17 cases reduced to 8 run-level wiring/report
  cases; dropped cases duplicate scan-state derivation, `syncCheckouts` gating, and
  `syncWorkspaceCheckout` behaviour, which keep their own tests.
- `knowledge/design/commands.md` — Test Coverage table rows for the five commands updated to
  the rewritten suites.
- No production code was changed.

### Verification

- Zero `makeGit*` / `advance*ByOneCommit` calls remain in the five files (grep-verified).
- The five suites pass in ~0.2s combined (30 tests).
- From `$PACKAGE`: `npm run lint:fix`, `npm run lint`, `npm run build`, `npm run test` all
  pass — 91 test files, 352 tests (was 359; net -7 from the `runSanity` de-duplication,
  offset by new gate cases). Pre-commit hook (full art-works `ci`) passed on commit.

### Commits

| Repository               | Hash      | Message                                                            | Pushed                                    |
| ------------------------ | --------- | ------------------------------------------------------------------ | ----------------------------------------- |
| Art Works (`$ART_WORKS`) | `84f91b3` | `test(commands): rewrite run tests as focused orchestration tests` | No (local only per delegator instruction) |

The audit attachment update (Step 4) lives in the planning checkout and is committed by the
delegator during integration, per the instruction's Step 4 note.

### Deviations from the instruction's expected shape

- `runCheckoutsRun.test.ts` is 166 lines, not ~60: the handler takes a `WorkspaceContext`
  (mocked via the standard `createWorkspaceContextMock` helper + pre-populated store), not a
  `Checkout[]` argument, so 5 module mocks plus store-population helpers are inherent
  boilerplate. The load-bearing outcomes (0 git fixtures, orchestration-only assertions, all
  listed cases covered) are met.
- The `doCheckoutRun` mock implements the real operation's logging contract (pending +
  success / not-cloned failure / exit-code failure) so the non-zero and not-cloned cases
  assert logged outcomes at this layer; real execution is covered in `doCheckoutRun.test.ts`.

## Blockers (if any)

None.

## Feedback

### For the planner

- The ~60-line target and "provide a pre-built `Checkout[]`" strategy assume a handler API
  the current `run*` commands do not have (they load records and hydrate a store from `ctx`).
  The equivalent pattern used here (mock loaders/hydrate, pre-populate the store) is the
  reusable boundary for Iteration 4's mock-pattern documentation.

### For the technical writers

- `commands.md` Test Coverage rows were updated for the rewritten suites; keep them in sync
  when Iteration 4 changes scan/`do*` tests.

### For the crew

- None.
