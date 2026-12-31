# Sub-Agent REPORT

**Plan:** `optimize-tests-update-knowledge`

**Iteration Id:** `update-command-knowledge`

**Outcome:** `COMPLETED`

## Evidence

### Changes

| Goal                                                                            | Outcome                                                                                                                                                                          |
| ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Review every implemented command against `commands.md`                          | All 12 `run*` handlers + CLI entry (`src/index.ts`) reviewed; discrepancies listed below applied in Step 2                                                                       |
| Update Implementation Status                                                    | Rewritten: implemented list now includes `init`, `pull`, `push`, `sync`, `checkouts run`, `repo`; stubbed `link`/`unlink`/`publish`; designed-only `links` (no entry point)      |
| BDD: add missing scenarios (e.g. `checkouts run` inner flags)                   | Inner-command quoting corrected (see discrepancies); Init section added with both tested scenarios; sync workspace/up-to-date scenarios added; sanity `--refetch` scenario added |
| Edge cases match actual implementation (e.g. `push` tries pull first if behind) | Corrected against code: `push` does **not** pull first (see Feedback); pull/push/sync gates documented as scan `can(...)` only, incl. up-to-date still pulled/pushed             |
| All described behaviour tested or flagged untested (cross-check audit)          | New `## Test Coverage` table per command: tested scenarios vs explicitly flagged untested behaviour                                                                              |
| Remove stale stubbed/TODO content since implemented                             | Stale Implementation Status removed; no mentioned command was implemented beyond its stub (link/unlink/publish remain stubs, now explicitly flagged in their sections)           |

#### Files changed

- `cli/workspace/knowledge/design/commands.md` — actual path of the planned
  `cli/workspace/knowledge/commands.md` (the instruction's fallback location). Command surface
  table (`init` added; `link`/`links`/`unlink`/`publish` statuses corrected), `-a` (not `-A`)
  for `--all`, new `--workspace` and global-options argument sections, new Init section,
  sanity `--refetch`/`--auto` procedure corrected (no `pushCleanCheckouts`), pull/push/sync
  BDD and edge cases corrected to the `can(...)` gates, `checkouts run` quoted-command
  correction, clone different-location refusal removed (second checkout is created), branch
  BDD invocations fixed to `-c` and no-target usage scenario, stub-status lines on
  Link/Links/Unlink/Publish, new Test Coverage table, Implementation Status rewritten.
- No production or test code under `$PACKAGE/src` was changed.

### Verification

- Re-read edited sections against the implementations read in Step 1.
- From `$PACKAGE`: `npm run lint` passed, `npm run build` passed, `npm run test` passed
  (91 files, 359 tests). No `it.todo()` tests exist.
- Pre-commit hook on the commit ran the full art-works `ci` (turbo) and passed.

### Commits

| Repository               | Hash      | Message                                                            | Pushed                                    |
| ------------------------ | --------- | ------------------------------------------------------------------ | ----------------------------------------- |
| Art Works (`$ART_WORKS`) | `80cef0c` | `docs(architecture): sync commands.md with current implementation` | No (local only per delegator instruction) |

### Discrepancies found between old docs / plan examples and the implementation

- `push` does not try pull first if behind (old BDD and the plan's example): `runPush` /
  `doPushCheckout` push directly when `can('push')`; a diverged checkout fails its push.
  Pull-then-push lives in `sync` and `sanity --auto` (workspace).
- `--all` shorthand is `-a`, not `-A` (old docs). `-a` is `--auto` on sanity/publish.
- `checkouts run` inner flags after a bare `--` do not work: `<command>` is a single
  commander positional; unquoted extra words are dropped (verified empirically with the
  bundled commander 12: `checkouts run npm run ci -- --filter x --all` yields command `npm`,
  no options). Correct form quotes the whole inner command.
- `branch` takes no positional checkout names (old BDD used `branch feat/x artificial`);
  selection is `-c`/`--all`, and no selection prints usage + command failure (old BDD said
  defaults to all).
- `clone` to a second location is not refused (old BDD/edge case); it creates a second
  checkout. Same-location cloning is idempotent via `cloneIfMissing`.
- Pull/push/sync do not skip up-to-date checkouts: gates are `scan.can(...)` only
  (exists/remote/expected-branch/clean/no-conflicts/attached); ahead/behind is not checked
  (synced up-to-date behaviour is covered by `runSync.test.ts`).
- `sanity --auto` push helper is `syncCheckouts` (`commands/sanity/private/`), not
  `pushCleanCheckouts`; `links` has no CLI entry point at all.

## Blockers (if any)

None.

## Feedback

### For the planner

- The plan/instruction examples for this iteration (`push` tries pull first if behind;
  `checkouts run` inner flags after `--`) repeated the old knowledge file's claims rather
  than the implementation. Both were corrected against the code (see discrepancies); future
  instruction examples that assert current behaviour should be verified against the tree,
  since docs-only iterations otherwise risk re-encoding stale behaviour as correct.
- The planned path `cli/workspace/knowledge/commands.md` does not exist; the file lives at
  `knowledge/design/commands.md`. The instruction's fallback handled this correctly.

### For the technical writers

- `knowledge/design/commands.md` now carries a Test Coverage table that will go stale as
  tests change; Iteration 3/4 should keep the `checkouts run` row in sync when its tests are
  rewritten.

### For the crew

- None.
