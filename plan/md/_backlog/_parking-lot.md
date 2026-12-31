# Parking Lot: Art MD Backlog

WIP tracker, structured like the session parking lot: **ACTIONABLE** (in progress now), **PENDING** (waiting), **BLOCKERS** (blocking work), **FOLLOW-UPS** (not in scope). Done items, answered questions, removed blockers, are deleted from the parking lot (tracked in plans if applicable).

## Ongoing

- **Participate in the Art Records Whiteboard (owned by `ART_JS`)** — board at `checkouts/artificials/plan/js/_backlog/whiteboard-art-records/whiteboard.md`; this project is the highest priority. Our blocking plan `plan-drop-kind-and-reword-claims` is `DONE` and `@art-md/constructs` is at `0.0.6`; the whiteboard still requires resolving the records API blockers before `ART_JS` delegates `implement-record-model`.

---

## ACTIONABLE

- **Reproduce the root vs `checkouts/art-md` prettier divergence** — same hand-written file passed `$WORKSPACE`'s `npx prettier --check` and failed art-md's `prettier . -c`, which rejected commit `47cc5f7` until art-md's own prettier rewrote 17 table-alignment lines. Confirm which root resolves which prettier/config before deciding whether to pin them.

Step by step (manual, nothing committed, delete the probe when done):

```bash
# 1. What each root resolves — versions are the suspected cause
cd $WORKSPACE && npm ls prettier @noodlestan/prettier-config
cd $WORKSPACE/checkouts/art-md && npm ls prettier @noodlestan/prettier-config

# 2. Untracked probe inside the repo, so BOTH binaries resolve art-md's config
git -C checkouts/artificials show HEAD:plan/md/_backlog/3-now/plan-expose-construct-creation-in-codec/plan.md \
  > checkouts/artificials/plan/md/_backlog/3-now/plan-expose-construct-creation-in-codec/plan.probe.md

# 3. Same file, workspace binary (the command I used)
cd $WORKSPACE && npx prettier --check checkouts/artificials/plan/md/_backlog/3-now/plan-expose-construct-creation-in-codec/plan.probe.md

# 4. Same file, art-md binary (what the pre-commit hook runs)
cd $WORKSPACE/checkouts/artificials && npx prettier --check plan/md/_backlog/3-now/plan-expose-construct-creation-in-codec/plan.probe.md
# -> any pass/fail mismatch between steps 3 and 4 reproduces it

# 5. Round trip: format with the binary that passed, then check with the other
npx prettier --write <probe-from-the-passing-root>
cd checkouts/art-md && npx prettier --check <probe>

# 6. Output diff of the two binaries on one file
npx prettier <probe> | diff <probe> -

# 7. Prescribed fixers per guide, then clean up
cd $WORKSPACE/checkouts/art-md && npm run lint:fix && npm run lint
rm checkouts/artificials/plan/md/_backlog/3-now/plan-expose-construct-creation-in-codec/plan.probe.md
```

## PENDING

- **Programme — Extraction Corrections: per-repo plans + milestone tracking (this lot = cross-repo tracker, survives session reboot)** — recorded 2026-12-31 per user. Fixes from the 2026-12-31 docs audit (`$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/non-module-entities__audit-art-md-docs.md`, corrections 1–6): interface JSDoc plumbing + `isTypeDeclaration`/`isTypeAliasDeclaration` split, arrow-const JSDoc drop, `constant` kind (type-only, `constants.ts` + `UPPER_SNAKE_CASE` gate), stale `{@link …:context#…}` token, D3 registries/contract types. Dependency order, one plan per repo:
  1. **purrception** — plan `checkouts/purrception/_backlog/4-next/plan-extraction-corrections/`. No local milestone created (repo has `_backlog` only, no `_roadmap`) — tracked by `milestone-art-md-hello-world` Phase 4 (item added on authoring, pointing at the local plan). Guard split (breaking, 0.x) + JSDoc plumbing + constant model/extraction core. Publish pause after.
  2. **purrfiles** — tracked **here in md planning, no backlog created in the purrfiles repo**: plan `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections/`, tracked by this lot + a `milestone-art-constructs` item on authoring. `getEntityTypes` interface test, constant wiring in module extractor, package-level constants meta slot (D3 sub-decision). Depends on (1) published.
  3. **noodlestan-web** — plan `checkouts/noodlestan-web/_backlog/4-next/plan-astro-docs-constants-section/`; tracked by existing `checkouts/noodlestan-web/_roadmap/3-now/milestone-noodlestan-web-next` (`PLANNING`). Scope: one `ConstantsSection` component in the shared astro-docs package (the website consumes `@noodlestan/astro-docs` components from this repo). **purrtrait** — plan `checkouts/purrtrait/_backlog/6-plan/plan-code-renderer-constant-declarations/`; no local milestone created — tracked by `milestone-art-md-hello-world` Phase 4 (item on authoring). Code-renderer `constant` serialization (verify interface serialization). Parallel after (1)’s model lands.
  4. **art-md** — plan `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/`; tracked by `milestone-art-constructs` (`6-plan`). Stale-link fix, pin bumps, meta regen, republish. Depends on (1)–(3) published.
  5. **artificials-web** — plan `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-extraction-corrections/`; tracked by `milestone-art-md-hello-world` Phase 4. Pin bumps, D3 package-index sections, verify, deploy.
- **Sequenced — Apply the No-Interface convention to art-md, republish, regenerate docs** — goes **after** the `primitives` `context`-naming fix, the resumed three-layer docs audit, and the `@purrception/lang-ts-extract` interface-JSDoc capture fix (see the artificials-web parking lot; diagnosed 2026-12-31), but **before** Docs Sidebar and the other Phase 4 follow-ons. Scope: (1) convert `interface` declarations to `type` in `$ART_MD` **WHERE POSSIBLE** — some interfaces may be in use where `type` would not do the job; those stay, justified; (2) review and rework `$CONVENTIONS/packages/typescript/art/src/types.md` (Convention: No Interface) so an `interface` is allowed where required; (3) check the conventions package for self-contradiction — examples showing `interface` (in `types.md` itself the `interface User` example sits under **Avoid**, so audit the remaining files/examples for `Prefer`-position uses). Then publish new `@art-md/*` versions (stop for the user's republish) and regenerate the docs/meta. Recorded 2026-12-31 per user.
- **Adopt `@art-lib/logger` and retire the local copy** — `cli/bin/src/private/logger/createLogger.ts` duplicates the package (it carries its own `setVerbosity()` rather than `setOutputMode()`) and repeats its defect: `quiet` **discards** the buffer instead of flushing it, so a warning logged before the mode was set is never written — `createLogger.test.ts` asserts precisely that ("GIVEN a quiet output mode set after logging, drops the buffer"). `@art-lib/logger@0.0.1` is published, `0.0.2` adds the `normal` mode, and every mode there flushes then filters, so adopting it removes the bug and lets `cli/bin/knowledge/design/operations.md` (which documents "`quiet` discards the buffered operations") be corrected in the same pass. Same shape as the adoption Art Works already landed in `bf2fc78`; art-lib tracks the source package as `Plan: Add Logger Package` (`$ART_LIB/_backlog/3-now/plan-add-logger/plan.md`).
- **Ops: Package Records Dependencies** — add `dependencies` back to package records, generate a dependencies.md file in knowledge with graph of internal packages and list of external runtime deps.
- **Routine: Knowledge Files** — There is a draft for 3 different types os files in `knowledge/_routines/draft-knowledge-file.md` - abstract, deduplicate, compact and publish to `art-domains`. All useful routines (along with other architect tasks) to expose in a skill. Eventually, an abstract slice of reusable code, belongs in the knowledge domain.

## BLOCKER

None.

---

## Follow-ups

- **Vendor a fixture for `createModuleEntityExtractor.test.ts`** — a `purrfiles`-only clone fails the test because it reaches into `$ART_MD/libs/parser/src`; vendor the fixture tree in `purrfiles-extract` (as the construct extractor test now does under `src/entities/Construct/test/fixtures/`). Hoisted 2026-12-31 from Plan: Non-Module Entities.
- **Raw-markdown list values in the `NaturalExpression` serializer** — a `NaturalExpression` carrying unparsed markdown in `value` with `type: 'list'` is silently dropped (`**Files:**` with nothing under it, reproduced 2026-12-30); lists must currently be built from `listItem` children. Decide whether the serializer needs a parse-the-value path. Hoisted 2026-12-31 from Plan: Ergonomic Factories API.
- **Type-safe construct creation** — derive the name/generic/args triple of `ArtCodec.create` from the instance's configured factories with a mapped type, so mismatched calls cannot compile. Hoisted 2026-12-31 from Plan: Expose Construct Creation in Codec.
- **Configured text rendering** — let registry entries carry `toText` so `codec.toText` dispatches to configured per-construct serializers instead of the structural walk. Hoisted 2026-12-31 from Plan: Expose Construct Creation in Codec.
- **Config-derived filtering** — replace the hardcoded `Document` discard in the codec factory index with a filter derived from the configured factory list. Hoisted 2026-12-31 from Plan: Expose Construct Creation in Codec.
- **Reconcile `ConstructFactory<T>` in `primitives`** — the unused `{ fromData(data) }` type vs the registry entry type (`ConstructFactoryFunction`/`ConstructFactoryEntry`): align or remove. Hoisted 2026-12-31 from Plan: Expose Construct Creation in Codec.
