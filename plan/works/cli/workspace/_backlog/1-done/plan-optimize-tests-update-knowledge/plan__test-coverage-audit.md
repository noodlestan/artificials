# Plan Attachment: Test Coverage Audit

**Plan:** `optimize-tests-update-knowledge`

**Iteration:** `audit-test-coverage`

**Status:** Living attachment - updated by Iterations 3 and 4.

**Scope:** `$PACKAGE/src/**/*.test.ts` and `$PACKAGE/test/**/*.test.ts` in the Art Works
implementation (`$PACKAGE = $ART_WORKS/cli/workspace`), verified against the tree at audit time.
This audit is descriptive, not prescriptive: recommendations are left to Iteration 4
(`remap-layers-redesign-tests`).

## 1. Per-test inventory

Counts: 91 test files, 7028 lines in total. `Git fixture calls` counts calls (excluding
import lines) to `makeGitBareRepo`, `makeGitRepo`, `makeGitRepoFromBare`, `makeGitCloneOfRepo`,
`advanceBareRepoByOneCommit`, and `advanceGitRepoByOneCommit` in the test body. `Cases` counts
`it(` / `test(` declarations. `Local helpers` lists locally declared `create*` / `make*` /
`setup*` functions, excluding `beforeEach` / `afterEach` hooks and console spies (the ubiquitous
`createContext` wrapper around `createWorkspaceContextMock` is listed where present).
`Non-helper production imports` lists relative or package imports other than test helpers
(`src/test/helpers/**`, `@art-lib/*/test-helpers/**`), `vitest`, `node:*`, and the unit under
test itself (the same-stem production file).

| Test file                                                             | Lines | Cases | Git fixture calls | Local helpers                          | Non-helper production imports                                                                                                                                                                                                                                                                                                 |
| --------------------------------------------------------------------- | ----- | ----- | ----------------- | -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/commands/branch/runBranch.test.ts`                               | 222   | 9     | 11                | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/commands/checkouts/runCheckoutsRun.test.ts`                      | 164   | 6     | 14                | -                                      | `../../private/present/private/readCheckout.js`                                                                                                                                                                                                                                                                               |
| `src/commands/clone/private/cloneAll.test.ts`                         | 57    | 2     | 0                 | -                                      | `../../../private/resources/repository/loadRepositoryRecords.js`                                                                                                                                                                                                                                                              |
| `src/commands/clone/private/cloneIfMissing.test.ts`                   | 48    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/commands/clone/private/cloneSpecific.test.ts`                    | 106   | 4     | 0                 | -                                      | `../../../private/resources/checkout/loadCheckoutRecords.js`, `../../../private/resources/repository/loadRepositoryRecords.js`, `../../../private/store/hydrateStoreFromRecords.js`                                                                                                                                           |
| `src/commands/clone/private/cloneStatus.test.ts`                      | 49    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/commands/clone/runClone.test.ts`                                 | 86    | 4     | 0                 | `createContext`                        | -                                                                                                                                                                                                                                                                                                                             |
| `src/commands/init/runInit.test.ts`                                   | 57    | 2     | 0                 | `created`                              | -                                                                                                                                                                                                                                                                                                                             |
| `src/commands/link/runLink.test.ts`                                   | 26    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/commands/publish/runPublish.test.ts`                             | 26    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/commands/pull/runPull.test.ts`                                   | 91    | 3     | 6                 | `createContext`, `setupBehindCheckout` | -                                                                                                                                                                                                                                                                                                                             |
| `src/commands/push/runPush.test.ts`                                   | 98    | 3     | 6                 | `createContext`, `setupAheadCheckout`  | `simple-git`                                                                                                                                                                                                                                                                                                                  |
| `src/commands/repo/runRepo.test.ts`                                   | 380   | 9     | 9                 | `setupCheckoutWithPackages`            | -                                                                                                                                                                                                                                                                                                                             |
| `src/commands/sanity/private/scanExtraneousCheckouts.test.ts`         | 55    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/commands/sanity/private/syncCheckouts.test.ts`                   | 24    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/commands/sanity/runSanity.test.ts`                               | 448   | 17    | 51                | `createContext`                        | `simple-git`                                                                                                                                                                                                                                                                                                                  |
| `src/commands/sync/runSync.test.ts`                                   | 222   | 8     | 24                | `createContext`                        | `simple-git`                                                                                                                                                                                                                                                                                                                  |
| `src/commands/unlink/runUnlink.test.ts`                               | 26    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/config/defineConfig.test.ts`                                     | 50    | 4     | 0                 | -                                      | `./index.js`                                                                                                                                                                                                                                                                                                                  |
| `src/config/loadWorkspaceConfig.test.ts`                              | 376   | 19    | 0                 | -                                      | `./index.js`, `./settings.mts`, `./types.js`, `@art-lib/config`                                                                                                                                                                                                                                                               |
| `src/private/async/runWithConcurrency.test.ts`                        | 23    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/cli/createConfig.test.ts`                                | 77    | 3     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/commands/checkouts/doBranchCheckout.test.ts`             | 59    | 2     | 2                 | -                                      | `simple-git`                                                                                                                                                                                                                                                                                                                  |
| `src/private/commands/checkouts/doCheckoutRun.test.ts`                | 146   | 7     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/commands/checkouts/doClone.test.ts`                      | 67    | 3     | 1                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/commands/checkouts/doPullCheckout.test.ts`               | 75    | 2     | 5                 | -                                      | `../../scan/scanCheckoutState.js`, `simple-git`                                                                                                                                                                                                                                                                               |
| `src/private/commands/checkouts/doPushCheckout.test.ts`               | 41    | 1     | 1                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/commands/workspaces/doPullWorkspaceCheckout.test.ts`     | 113   | 5     | 8                 | -                                      | `simple-git`                                                                                                                                                                                                                                                                                                                  |
| `src/private/commands/workspaces/doPushWorkspaceCheckout.test.ts`     | 116   | 5     | 8                 | -                                      | `simple-git`                                                                                                                                                                                                                                                                                                                  |
| `src/private/commands/workspaces/scanWorkspaceCheckout.test.ts`       | 56    | 3     | 2                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/commands/workspaces/syncWorkspaceCheckout.test.ts`       | 95    | 3     | 7                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/context/createCommandContext.test.ts`                    | 63    | 3     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/context/createWorkspaceContext.test.ts`                  | 30    | 1     | 0                 | -                                      | `../store/createCheckoutStore.js`, `@art-lib/fs-records`, `@art-md/codec`                                                                                                                                                                                                                                                     |
| `src/private/exec/runCommandInDirectory.test.ts`                      | 47    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/cloneCheckout.test.ts`                               | 52    | 3     | 4                 | -                                      | `simple-git`                                                                                                                                                                                                                                                                                                                  |
| `src/private/git/createOrSwitchBranch.test.ts`                        | 39    | 2     | 4                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/getBehindAheadCount.test.ts`                         | 112   | 6     | 20                | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/getCurrentBranch.test.ts`                            | 50    | 3     | 2                 | -                                      | `simple-git`                                                                                                                                                                                                                                                                                                                  |
| `src/private/git/getRemoteBranch.test.ts`                             | 40    | 2     | 5                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/getRemoteUrl.test.ts`                                | 44    | 3     | 3                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/hasLocalBranch.test.ts`                              | 36    | 2     | 3                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/hasMergeConflicts.test.ts`                           | 24    | 1     | 1                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/hasRemote.test.ts`                                   | 24    | 1     | 1                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/isDetachedHead.test.ts`                              | 32    | 2     | 1                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/isDirty.test.ts`                                     | 37    | 2     | 2                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/pullCheckout.test.ts`                                | 41    | 2     | 4                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/pushCheckout.test.ts`                                | 34    | 2     | 4                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/git/remoteFetch.test.ts`                                 | 32    | 2     | 3                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/logger/createLogger.test.ts`                             | 35    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/operations/createBranchOperation.test.ts`                | 16    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/operations/createCheckoutRunOperation.test.ts`           | 16    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/operations/createCloneOperation.test.ts`                 | 23    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/operations/createLinkedOperation.test.ts`                | 17    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/operations/createPublishOperation.test.ts`               | 17    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/operations/createPullOperation.test.ts`                  | 16    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/operations/createPushOperation.test.ts`                  | 16    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/operations/createUnlinkOperation.test.ts`                | 17    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/present/formatTable.test.ts`                             | 20    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/present/presentCheckoutReport.test.ts`                   | 32    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/present/presentExtraneousReport.test.ts`                 | 45    | 2     | 0                 | `makeCheckout`                         | `../store/createCheckout.js`                                                                                                                                                                                                                                                                                                  |
| `src/private/present/presentOperationsReport.test.ts`                 | 97    | 5     | 0                 | `makeClonePendingOperationMock`        | `../store/createCheckout.js`, `./makeOperationLogLine.js`, `@art-lib/operations`                                                                                                                                                                                                                                              |
| `src/private/present/presentPackageStateReport.test.ts`               | 85    | 4     | 0                 | -                                      | `../../private/store/createCheckout.js`                                                                                                                                                                                                                                                                                       |
| `src/private/present/presentWorkspaceReport.test.ts`                  | 77    | 5     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/present/private/readCheckout.test.ts`                    | 16    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/present/private/truncateMiddle.test.ts`                  | 18    | 3     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/resources/checkout/loadCheckoutRecords.test.ts`          | 107   | 5     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/resources/checkout/private/makeCheckoutFilename.test.ts` | 52    | 4     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/resources/projectGraph/loadProjectGraph.test.ts`         | 381   | 24    | 0                 | -                                      | `../namespace/loadNamespaceRecords.js`, `../package/loadPackageRecords.js`, `../project/loadProjectRecords.js`, `./consolidateProjectGraph.js`                                                                                                                                                                                |
| `src/private/resources/repository/loadRepositoryRecords.test.ts`      | 81    | 4     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/scan/private/createCheckoutNoClonedScan.test.ts`         | 18    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/scan/private/createCheckoutScan.test.ts`                 | 288   | 18    | 0                 | -                                      | `../states/createCommittedState.js`, `../states/createExistsState.js`, `../states/createGitDirState.js`, `../states/createNoConflictsState.js`, `../states/createNoDetachedState.js`, `../states/createRemoteState.js`, `../states/createRepoState.js`, `../states/createSyncState.js`, `../states/createWrongRemoteState.js` |
| `src/private/scan/private/createExtraneousCheckout.test.ts`           | 17    | 1     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/scan/private/createStateAccessor.test.ts`                | 19    | 2     | 0                 | -                                      | `../states/createExistsState.js`, `../states/createRepoState.js`                                                                                                                                                                                                                                                              |
| `src/private/scan/scanCheckoutState.test.ts`                          | 158   | 9     | 11                | -                                      | `../resources/types.js`, `../store/createCheckout.js`                                                                                                                                                                                                                                                                         |
| `src/private/scan/states/createCommittedState.test.ts`                | 17    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/scan/states/createExistsState.test.ts`                   | 17    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/scan/states/createGitDirState.test.ts`                   | 17    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/scan/states/createNoConflictsState.test.ts`              | 17    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/scan/states/createNoDetachedState.test.ts`               | 17    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/scan/states/createRemoteState.test.ts`                   | 20    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/scan/states/createRepoState.test.ts`                     | 17    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/scan/states/createSyncState.test.ts`                     | 34    | 4     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/scan/states/createWrongRemoteState.test.ts`              | 17    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/store/createCheckout.test.ts`                            | 55    | 4     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/store/createCheckoutLocation.test.ts`                    | 15    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/store/createCheckoutStore.test.ts`                       | 206   | 15    | 0                 | -                                      | `./createCheckout.js`                                                                                                                                                                                                                                                                                                         |
| `src/private/store/hydrateStoreFromRecords.test.ts`                   | 85    | 3     | 0                 | -                                      | `./createCheckoutStore.js`                                                                                                                                                                                                                                                                                                    |
| `src/private/store/safePath.test.ts`                                  | 13    | 2     | 0                 | -                                      | -                                                                                                                                                                                                                                                                                                                             |
| `src/private/store/scanAllCheckoutsStates.test.ts`                    | 109   | 4     | 4                 | -                                      | `../resources/checkout/loadCheckoutRecords.js`, `../resources/repository/loadRepositoryRecords.js`, `./createCheckout.js`, `./hydrateStoreFromRecords.js`                                                                                                                                                                     |
| `test/config.test.ts`                                                 | 132   | 5     | 0                 | -                                      | `../src/config/types.js`, `./helpers/setupWorkspace.js`, `./helpers/spawnCli.js`, `./helpers/types.js`                                                                                                                                                                                                                        |
| `test/integration.test.ts`                                            | 340   | 27    | 0                 | -                                      | `./helpers/constants.js`, `./helpers/setupCloneWorkspace.js`, `./helpers/setupWorkspace.js`, `./helpers/spawnCli.js`, `./helpers/types.js`                                                                                                                                                                                    |

Shared test helpers live under `src/test/helpers/` (`git/`, `checkout/`, `context/`, `records/`,
`tempDirs/`, `config/`) and are used consistently; almost every test file imports at least one.
The two integration files under `test/` use `test/helpers/` (`setupWorkspace`, `spawnCli`)
instead.

Notable non-helper imports, by file:

- `src/private/commands/checkouts/doPullCheckout.test.ts` calls the real `scanCheckoutState`
  (see section 5) and imports `simple-git` directly - the only `do*` test that does both.
- `src/commands/push/runPush.test.ts`, `src/commands/sanity/runSanity.test.ts`,
  `src/commands/sync/runSync.test.ts`, `src/private/commands/checkouts/doBranchCheckout.test.ts`,
  `src/private/commands/workspaces/doPullWorkspaceCheckout.test.ts`, and
  `src/private/commands/workspaces/doPushWorkspaceCheckout.test.ts` import `simple-git`
  directly (typically to assert post-operation branch/log state rather than operation outcomes).
- `src/commands/checkouts/runCheckoutsRun.test.ts` imports `readCheckout` from
  `private/present/private/` to decode a logged operation - a present-private helper used as a
  test utility.
- `src/private/present/presentOperationsReport.test.ts` imports `createOperationSuccess` and
  `createOperationFailure` from `@art-lib/operations` to build operation fixtures - the only
  test that imports operation factories directly.
- Module mocks (`vi.mock(...)`) are rare: only `src/commands/repo/runRepo.test.ts`
  (`node:child_process`), `src/config/loadWorkspaceConfig.test.ts` (`@art-lib/config`), and
  `src/private/exec/runCommandInDirectory.test.ts` (`node:child_process`) mock a module. All
  other tests exercise real implementations end to end within their layer boundary.
- Locally declared helpers are otherwise rare. The exceptions are the `setup*Checkout` scenario
  builders in `runPull`, `runPush`, and `runRepo`; `makeCheckout` in
  `presentExtraneousReport.test.ts`; and `makeClonePendingOperationMock` in
  `presentOperationsReport.test.ts`.

## 2. Overlap analysis

### `run*` tests that also assert git state (integration overlap with the `do*` layer)

- `src/commands/sanity/runSanity.test.ts` (448 lines, 17 cases, 51 git fixture calls) is the
  largest overlap: it builds bare + working repos, advances them, and asserts on pulled/pushed
  file state and branch/log state via `simple-git`, in addition to workspace/report assertions.
  Much of that behaviour is already covered at the `do*` / workspace-operation layer
  (`doPullWorkspaceCheckout`, `doPushWorkspaceCheckout`, `syncWorkspaceCheckout`,
  `syncCheckouts`).
- `src/commands/sync/runSync.test.ts` (222 lines, 8 cases, 24 git fixture calls) asserts pulled
  and pushed file existence (`existsSync` on origin files) after `sync`, which re-verifies what
  `doPullCheckout` / `doPushCheckout` tests already prove at the operation layer.
- `src/commands/pull/runPull.test.ts` (91 lines, 3 cases, 6 git fixture calls) asserts that
  `alpha-origin.txt` exists in the matching checkout and not in the other - a git-state
  assertion for what is, at this layer, a routing decision (which checkouts get pulled).
- `src/commands/push/runPush.test.ts` (98 lines, 3 cases, 6 git fixture calls) similarly
  asserts pushed state through `simple-git` rather than through logged operations.
- `src/commands/checkouts/runCheckoutsRun.test.ts` (164 lines, 6 cases, 14 git fixture calls,
  ~2.3 per case) creates 2 bare repos + 2 clones per case and asserts `marker.txt` existence on
  disk - real command execution in real git checkouts - to prove matching, iteration, and
  reporting, which is orchestration. The command execution and `checkout not cloned` /
  non-zero-exit handling it also exercises are already covered without git fixtures by
  `doCheckoutRun.test.ts` (147 lines, 7 cases, 0 git calls, plain temp dirs).
- `src/commands/branch/runBranch.test.ts` (222 lines, 9 cases, 11 git fixture calls) asserts
  created/switched branches in real repos via `simple-git`; the create-or-switch decision is
  also covered by `createOrSwitchBranch.test.ts` at the git layer and
  `doBranchCheckout.test.ts` at the operation layer.

### `do*` tests that repeat `git` layer assertions

- `src/private/commands/checkouts/doPullCheckout.test.ts` (75 lines, 2 cases, 5 git fixture
  calls) builds a bare repo, advances it by one commit, pulls, and asserts the new file exists -
  repeating `pullCheckout.test.ts` behaviour - and additionally calls the real
  `scanCheckoutState` before/after, repeating scan-layer assertions (behind counts) that
  `scanCheckoutState.test.ts` already verifies.
- `src/private/commands/workspaces/doPullWorkspaceCheckout.test.ts` (113 lines, 5 cases,
  8 git fixture calls) and `doPushWorkspaceCheckout.test.ts` (116 lines, 5 cases, 8 git fixture
  calls) assert pulled/pushed file existence and ahead/behind movement in bare+clone fixtures;
  the underlying `pullCheckout` / `pushCheckout` behaviour is covered at the git layer.
- `src/private/commands/workspaces/syncWorkspaceCheckout.test.ts` (95 lines, 3 cases, 7 git
  fixture calls) composes the two workspace operations above but keeps full git fixtures, so
  the same pull/push file assertions effectively run a third time.
- `src/private/commands/checkouts/doPushCheckout.test.ts` (41 lines, 1 case, 3 git fixture
  calls) is comparatively focused: a bare+clone fixture, one push, success asserted through
  the operation log.

### Same behaviour through different entry points

- Pull-then-rescan-and-log-success is verified at four levels: `pullCheckout.test.ts` (git),
  `doPullCheckout.test.ts` (operation, plus real scan), `runPull.test.ts` (command, via file
  existence), and `test/integration.test.ts` (spawned CLI). Any one of the middle two levels
  duplicated at the others is redundant coverage of the same assertion.
- `scanCheckoutState` state derivation is verified in `scanCheckoutState.test.ts`,
  re-derived implicitly in `doPullCheckout.test.ts` (which scans), and again through
  `scanAllCheckoutsStates.test.ts` (109 lines, 4 cases, 4 git calls), which scans every
  checkout in a hydrated store.

## 3. Untested units

Verified against the current tree (same-stem `<name>.test.ts` absent). Pure type modules,
`src/index.ts`, `src/globals.d.ts`, barrel `index.ts` files, and the test helpers under
`src/test/helpers/` are excluded.

| Untested file                                                   | Notes                                                                                                                            |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `src/config/constants.ts`                                       | Constants only; no behaviour to test.                                                                                            |
| `src/config/private/formatError.ts`                             | Error formatting; exercised indirectly only.                                                                                     |
| `src/config/private/normalizeRecordPaths.ts`                    | Named in the plan seed data; still has no test. Exercised indirectly via `loadWorkspaceConfig.test.ts`.                          |
| `src/config/private/removeLegacyBundle.ts`                      | Legacy bundle cleanup; indirect coverage only.                                                                                   |
| `src/options/parseConfigDebugOption.ts`                         | CLI option parsing; no direct test.                                                                                              |
| `src/options/parseOutputModeOption.ts`                          | CLI option parsing; no direct test.                                                                                              |
| `src/private/cli/createContext.ts`                              | Context wiring for the CLI entry point; `createCommandContext` / `createWorkspaceContext` have tests, this composition does not. |
| `src/private/present/makeOperationLogLine.ts`                   | Present-layer formatting; covered only indirectly via `presentOperationsReport.test.ts`.                                         |
| `src/private/present/presentCheckoutRepositoryState.ts`         | Present-layer report; covered only indirectly via `runRepo.test.ts`.                                                             |
| `src/private/repositories/createPackageStateRecord.ts`          | Package-state construction for `repo`; no direct test (see below).                                                               |
| `src/private/repositories/getRepositoryCheckoutPackages.ts`     | Package collection for `repo`; no direct test.                                                                                   |
| `src/private/repositories/scanPackageStateRecord.ts`            | Per-package npm/version scan for `repo`; no direct test.                                                                         |
| `src/private/resources/checkout/upsertCheckoutRecord.ts`        | Write path for checkout records; load side has tests, upsert does not.                                                           |
| `src/private/resources/namespace/loadNamespaceRecords.ts`       | Load side for namespaces; exercised indirectly via `loadProjectGraph.test.ts`.                                                   |
| `src/private/resources/package/loadPackageRecords.ts`           | Load side for packages; exercised indirectly via `loadProjectGraph.test.ts`.                                                     |
| `src/private/resources/project/loadProjectRecords.ts`           | Load side for projects; exercised indirectly via `loadProjectGraph.test.ts`.                                                     |
| `src/private/resources/projectGraph/consolidateProjectGraph.ts` | Graph consolidation; indirect coverage only.                                                                                     |
| `src/private/resources/projectGraph/findPackage.ts`             | Package lookup in the graph; indirect coverage only.                                                                             |
| `src/private/scan/private/createScanCheckoutStateOperation.ts`  | Operation factory for scans; indirect coverage via scan tests.                                                                   |

108 production files (excluding types, barrels, `globals.d.ts`, and test helpers) have a
same-stem test for 89 of them; the 19 rows above are the remainder.

### Seed-data corrections (verified against the current tree)

| Seed claim                                                                                                                     | Verified state                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pullCheckout.test.ts` is 68 lines for an 8-line function; sets up `Checkout` mocks and calls `scanCheckoutState` before/after | **Stale.** `src/private/git/pullCheckout.test.ts` is 41 lines, 2 cases, and a narrow git-layer test: bare repo + clone, `pullCheckout(dir, 'main')`, assert the pulled file exists; plus a rejects-to-throw case. No `Checkout` mocks, no `scanCheckoutState`. The integration-style description now matches `doPullCheckout.test.ts` (see sections 2 and 5).                                                                                                           |
| `runCheckoutRun.test.ts` is 148 lines; ~6 git fixtures per test                                                                | **Stale in name and size, current in kind.** The file is `src/commands/checkouts/runCheckoutsRun.test.ts`, 164 lines, 6 cases, 14 git fixture calls (~2.3 per case: 2 bare repos + 2 clones, plus workspace temp dir and record fixtures). It is still fixture-heavy orchestration testing.                                                                                                                                                                             |
| `private/git/` has 4 untested functions (`cloneCheckout`, `getRemoteUrl`, `pushCheckout`, `remoteFetch`)                       | **Stale.** All four now have same-stem tests (`cloneCheckout.test.ts` 52 lines, `getRemoteUrl.test.ts` 44 lines, `pushCheckout.test.ts` 34 lines, `remoteFetch.test.ts` 32 lines). Every file in `private/git/` has a same-stem test.                                                                                                                                                                                                                                   |
| `private/repositories/` and `private/resources/*/` have zero tests                                                             | **Stale for `resources/`, current for `repositories/`.** `private/resources/` now has tests for `loadCheckoutRecords`, `loadRepositoryRecords`, `loadProjectGraph`, and `makeCheckoutFilename`; the individual namespace/project/package loaders, `consolidateProjectGraph`, `findPackage`, and `upsertCheckoutRecord` have no direct test (table above). `private/repositories/` (3 files) still has no direct test; it is exercised indirectly via `runRepo.test.ts`. |
| `private/commands/workspaces/scanWorkspaceCheckout.ts` has no test despite siblings having tests                               | **Stale.** `scanWorkspaceCheckout.test.ts` exists (56 lines, 3 cases, 4 git fixture calls).                                                                                                                                                                                                                                                                                                                                                                             |
| `config/private/normalizeRecordPaths.ts` without tests                                                                         | **Current.** Still no same-stem test (table above).                                                                                                                                                                                                                                                                                                                                                                                                                     |
| `private/async/runWithConcurrency.ts` without tests                                                                            | **Stale.** `runWithConcurrency.test.ts` exists (23 lines, 1 case).                                                                                                                                                                                                                                                                                                                                                                                                      |

## 4. Performance flags

- **Tests with >2 git fixture setups per test case** (setup calls per case, counting bare-repo
  creation, clone-from-bare, and advance-by-one-commit helpers):
  - `src/commands/sanity/runSanity.test.ts`: 51 git fixture calls / 17 cases = ~3.0 per case.
  - `src/commands/sync/runSync.test.ts`: 24 / 8 = 3.0 per case.
  - `src/private/git/getBehindAheadCount.test.ts`: 20 / 6 = ~3.3 per case - appropriate here:
    this is a direct git-integration test, where fixtures are the point.
  - `src/commands/checkouts/runCheckoutsRun.test.ts`: 14 / 6 = ~2.3 per case, plus full
    workspace contexts and record fixtures per case - flagged because the unit under test is
    orchestration, not git behaviour.
  - `src/private/commands/checkouts/doPullCheckout.test.ts`: 5 / 2 = 2.5 per case.
  - `src/private/commands/workspaces/syncWorkspaceCheckout.test.ts`: 7 / 3 = ~2.3 per case.
- **Full workspace contexts where a narrow unit would suffice:** every `run*` command test
  builds a full `createWorkspaceContextMock` (real config fixture, real checkout store, real
  operations log mock) and, in the fixture-heavy cases, real repo/checkout records on disk, to
  test routing and reporting. `runSanity.test.ts` (448 lines) and `runSync.test.ts` (222 lines)
  create full workspace + bare/clone setups in nearly every case. By contrast,
  `doCheckoutRun.test.ts` proves the same pattern can be tested with a context mock plus plain
  temp dirs and a scan fixture - no git repos at all.
- **Vitest timeout configuration:** `$PACKAGE/vitest.config.ts` sets no `testTimeout` or
  `hookTimeout`; the Vitest default (5s per test) applies. Git-heavy tests that spawn many
  `git` processes (the `runSanity`, `runSync`, and `getBehindAheadCount` suites above, and
  `doCheckoutRun.test.ts` under full-suite load) are the nearest the limit and the most exposed
  to machine-load flakes in pre-commit CI (a random git-based test failing per run, green in
  isolation). No configuration change is made in this iteration; the flag is recorded for
  Iteration 4, which may apply `testTimeout` / hook timeout if the evidence supports it.
- No `it.todo()` / `test.todo()` / skipped tests exist anywhere in the suite (searched).

## 5. Pattern deviations

- **Real `scanCheckoutState` inside an operation test:**
  `src/private/commands/checkouts/doPullCheckout.test.ts` imports and calls the real
  `scanCheckoutState` (before and after the pull) instead of supplying a scan fixture. It is
  the only test outside `src/private/scan/` that uses the real scan this way; the sibling
  `do*` tests (`doPushCheckout`, `doCheckoutRun`, workspace operations) use
  `makeCheckoutScanFixture`. This is the current instance of the plan seed's
  "integration test disguised as unit" pattern - it has moved from the git layer
  (`pullCheckout.test.ts`, now narrow) up to the operation layer.
- **`Checkout` type imports:** only two test files import type `Checkout` directly -
  `src/private/present/presentExtraneousReport.test.ts` and
  `src/private/present/presentPackageStateReport.test.ts` (both to type a local `makeCheckout`
  helper / fixture argument). Both are present-layer tests whose unit under test consumes
  `Checkout[]`, so the import matches the production signature; no `run*` or `do*` test imports
  the `Checkout` type - they build checkouts through `makeCheckoutFixture` /
  `makeWorkspaceCheckoutFixture` / `createCheckout`.
- **`scanCheckoutState` level:** `src/private/store/scanAllCheckoutsStates.test.ts` imports the
  real record loaders and `hydrateStoreFromRecords` alongside the unit under test, so it
  verifies scan-all behaviour through the full load+hydrate+scan path rather than a
  pre-populated store. `src/private/scan/scanCheckoutState.test.ts` itself (158 lines, 9 cases,
  11 git fixture calls) is the scan layer's own git-integration test and is appropriately
  fixture-based.
- **Naming stragglers:** none found for the searched pairs. There is no `createCheckoutMock`,
  `makeCheckoutMock`, `createCommandContextMock`, or `makeCommandContextMock` anywhere in
  `src/` (production or test); the consistent names are `makeCheckoutFixture`,
  `makeCheckoutScanFixture`, `makeWorkspaceCheckoutFixture`, and
  `createWorkspaceContextMock` (the one `create*Mock` name, used uniformly). A search for
  `createCheckout` hits only the production factory and its own tests.
- **`simple-git` in upper-layer tests:** `runPush`, `runSanity`, `runSync`, `doBranchCheckout`,
  `doPullWorkspaceCheckout`, and `doPushWorkspaceCheckout` tests import `simple-git` directly
  to assert branch/log state. This couples those tests to git internals two layers below the
  unit under test (see section 2).

## 6. Iteration updates

### Iteration 3 (`rewrite-run-command-tests`) - before/after

Executed: all five `run*` suites rewritten to mocked-boundary orchestration tests with zero
git fixture setups (`makeGit*` / `advance*ByOneCommit` calls: 0 in every file). Shared pattern:
module-mock the record loaders, `hydrateStoreFromRecords`, and `scanCheckoutState` (identity,
with the scan carried by the checkout fixture), pre-populate `ctx.store` via
`makeCheckoutFixture`, and spy the `do*` operations. Real command execution remains covered
without git fixtures in `doCheckoutRun.test.ts`.

| File                                             | Before (lines / cases / git calls) | After (lines / cases / git calls) |
| ------------------------------------------------ | ---------------------------------- | --------------------------------- |
| `src/commands/checkouts/runCheckoutsRun.test.ts` | 164 / 6 / 14 (~2.3 per case)       | 166 / 6 / 0                       |
| `src/commands/pull/runPull.test.ts`              | 91 / 3 / 6                         | 124 / 4 / 0                       |
| `src/commands/push/runPush.test.ts`              | 98 / 3 / 6                         | 124 / 4 / 0                       |
| `src/commands/sync/runSync.test.ts`              | 222 / 8 / 24 (3.0 per case)        | 169 / 8 / 0                       |
| `src/commands/sanity/runSanity.test.ts`          | 448 / 17 / 51 (3.0 per case)       | 186 / 8 / 0                       |

Git fixture setups eliminated across the five files: 101 calls (plus the record-fixture and
bare-repo setups they entailed). The five suites together now run in ~0.2s. Line counts for
`runCheckoutsRun` / `runPull` / `runPush` did not shrink because the module-mock boilerplate
(5-7 `vi.mock` blocks plus store-population helpers) replaces the fixture-setup lines; the
~60-line target assumed passing a pre-built `Checkout[]` directly, which the current
`ctx.store`-based handler API does not support.

Coverage changes at the `run*` layer (all preserved behaviour remains covered at its owning
layer):

- `runPull` / `runPush`: added dirty / not-cloned gate cases (previously untested at command
  level); file-existence assertions replaced by `do*` delegation assertions.
- `runSync`: dropped the stale-tracking-ref case (git-layer behaviour); replaced the
  workspace-pull-failure case (logic inside `syncWorkspaceCheckout`, covered there) with
  checkout pull-failure-skips-push, which `runSync` itself owns and previously lacked.
- `runSanity`: 17 cases reduced to 8 run-level wiring/report cases (report order, `--auto`
  delegation, `--refetch` pass-through, dirty / not-cloned / behind-workspace report
  surfacing, workspace-issue filtering, extraneous report). Dropped cases duplicate
  scan-state derivation (`scanCheckoutState.test.ts`, `createCheckoutScan.test.ts`), push
  gating (`syncCheckouts.test.ts`), and workspace sync (`syncWorkspaceCheckout.test.ts`),
  which retain their own tests.
- `runCheckoutsRun`: the `doCheckoutRun` mock mirrors the real operation's logging contract
  (pending/success, not-cloned failure, exit-code failure); real execution remains covered in
  `doCheckoutRun.test.ts`.

Suite totals after Iteration 3: 91 test files, 352 tests, all passing (was 359; net -7 is the
`runSanity` de-duplication above, offset by the new `runPull` / `runPush` gate cases).

### Iteration 4 (`remap-layers-redesign-tests`) - redesign decisions

Executed. Layer documentation created in `$PACKAGE/knowledge/`: `operations.md` (the `do*`
layer, its guards/side effects, and the command → operation mapping), `git.md` (all 14
`private/git/` helpers — primitives-only signatures, the query-never-throws /
mutation-throws contract), and `scan.md` (the four scan functions, the nine states,
`can`/`should`/`issues` semantics, `remoteFetch` use, and scan cost). Notable findings
recorded there: the workspace pull/push operations call `simple-git` directly instead of
the git-layer helpers; `can('pull'/'push')` does not consult ahead/behind (`should` does,
and only sanity's `syncCheckouts` uses it); the no-cloned scan omits the `wrong-remote`
state (safe: `issues()` returns early, `can()` never asks).

The four `private/git/` tests named in the plan (`cloneCheckout`, `getRemoteUrl`,
`pushCheckout`, `remoteFetch`) already existed with happy- and unhappy-path cases
(audit seed correction, section 3) — verified and documented in `git.md`; no new git-layer
tests were needed. The strategy and adopted patterns (git fixtures only for direct git
integration or where mocking costs more; the existing fixture factories as
`mockCheckout` / `mockWorkspaceContext`; the command-boundary module-mock pattern from
Iteration 3) are now documented under "Test Strategy" in `knowledge/index.md`.

Performance-flag disposition (section 4): the vitest timeout flag is addressed —
`vitest.config.ts` sets `testTimeout` / `hookTimeout` to 10s (the flake reproduced once
during this plan's own pre-commit runs: a full-suite hook failure, green on retry).
Per-case fixture counts are left as measured; Iteration 3 already removed the run-layer
duplication.

Missing tests added (section 3 units, cheapest first): `src/options/parseOutputModeOption`
and `parseConfigDebugOption`, `src/config/private/formatError`, `normalizeRecordPaths`,
and `removeLegacyBundle`, plus all three `src/private/repositories/` units
(`createPackageStateRecord`, `scanPackageStateRecord` with `node:child_process` mocked,
`getRepositoryCheckoutPackages`). Remaining section-3 units without direct tests, assessed
low priority because they are covered indirectly through their callers: the individual
records loaders (`loadNamespaceRecords`, `loadProjectRecords`, `loadPackageRecords`,
`consolidateProjectGraph`, `findPackage` — via `loadProjectGraph.test.ts`),
`upsertCheckoutRecord` (via clone/branch flows), `createContext` (composition of already
tested parts), `makeOperationLogLine` / `presentCheckoutRepositoryState` (via present /
repo suites), and `createScanCheckoutStateOperation` (via scan suites).
