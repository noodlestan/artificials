# Instructions: `render-construct-entities`

**Plan:** `non-module-entities`

**Iteration Id:** `render-construct-entities`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `./instructions/render-construct-entities__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `render-construct-entities`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable                    | Resolved Path                          | Purpose                               |
| --------------------------- | -------------------------------------- | ------------------------------------- |
| `$WORKSPACE`                | Current working directory              | Workspace root directory.             |
| `$ARTIFICIALS_WEB`          | `$WORKSPACE/checkouts/artificials-web` | Checkout where execution takes place. |
| `$ART_MD_WEB`               | `$ARTIFICIALS_WEB/apps/art-md-web`     | The website gaining construct pages.  |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web`    | This plan's home.                     |

## Working Agreements

The plan workflow runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `render-construct-entities`, created `{artefacts}`, thumbs up. If something goes wrong, report the blocker instead of a summary.

## Goals

Construct entities render on single canonical pages (`/{pkg}/{construct}/` with Factory/Parser/Serializer sections and symbol anchors), module pages keep their current shape with one page per module, the duplicate `[type]/[ent]` surface is retired, and the namespace index exists.

## Mandatory Reading

- Guide: `$ARTIFICIALS_WEB/_guide.md` — Setting Up, Verifying Completion.
- Guide: `$ART_MD_WEB/_guide.md` — rendering stack and package layout.
- Plan: `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-non-module-entities/plan.md` — Draft IA (decided D1–D5).
- Reference: `$ART_MD_WEB/src/content.config.ts` — collections, dedupe, and the packages loader.
- Reference: `$ART_MD_WEB/src/lib/routes.ts` and `src/lib/meta.ts` — href helpers and the `{@link}` resolver wiring.
- Reference: `$ART_MD_WEB/src/pages/docs/api/[ns]/[pkg]/[mod].astro` and `[mod]/[type]/[ent].astro` — the templates being branched/retired.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$ARTIFICIALS_WEB/_guide.md`)

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Verifying Step

**Instructions:** (From `$ART_MD_WEB/package.json`)

From `$ART_MD_WEB/`:

```bash
npm run ci # fetch meta, build, lint (prettier), and test
```

### Verifying Completion

**Instructions:** (From `$ARTIFICIALS_WEB/_guide.md`)

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci # lint, test and build
```

---

## Changes

Prerequisite: `@art-md/constructs@0.0.11` is published (previous iteration's stop point). Verify first (Step 1) — if `npm view @art-md/constructs@0.0.11 version` 404s after allowing a few minutes for publish lag, STOP and REPORT A BLOCKER.

Rewire hrefs to the single-page shape, branch the `[mod]` template by entity kind (construct parts as anchored sections), retire the `[type]/[ent]` template, add construct listings to package pages and a namespace index page, bump the `purrfiles-entities` pin to `0.0.2` and the constructs meta pin to `0.0.11`.

- Step 1 / 6 — Verify prerequisite publish; bump pins
- Step 2 / 6 — Content schema: `parts` on entities, `constructNames` on packages
- Step 3 / 6 — Route helpers and `{@link}` resolver hrefs
- Step 4 / 6 — Branch `[mod]` by kind; package sections; namespace index; retire `[type]/[ent]`
- Step 5 / 6 — Build and verify routes + page count
- Step 6 / 6 — Commit `render-construct-entities`

## Steps

Run commands from `$ART_MD_WEB/` unless stated otherwise.

### Step `1 / 6` — Verify prerequisite publish; bump pins

```bash
npm view @art-md/constructs@0.0.11 version
npm view @noodlestan/purrfiles-entities@0.0.2 version
```

Both must resolve (allow publish lag; retry once after a minute). Then:

- `$ART_MD_WEB/package.json`: set `@noodlestan/purrfiles-entities` to `"0.0.2"` (whatever the current pin is).
- `$ART_MD_WEB/meta-docs.config.mts`: set the `@art-md/constructs` pin to `'0.0.11'` (leave other pins unchanged).
- Run `npm install` at `$ARTIFICIALS_WEB/` root to sync the lockfile.

### Step `2 / 6` — Content schema

In `$ART_MD_WEB/src/content.config.ts`:

- Entities schema: add optional `parts` — a loose record of part kind → loose object with `functions: z.array(z.string())` and `symbols` in the same loose shape as the existing `symbols` field. Keep `readMeta`'s first-per-`package/type/name` dedupe as is (it is now harmless for constructs; the known residual is primitives' two `context` modules — do not attempt to fix that here).
- Packages loader: add `constructNames: meta.getPackageConstructNames(pkg)` per package; add `constructNames: z.array(z.string())` to the packages schema.

### Step `3 / 6` — Route helpers and `{@link}` resolver hrefs

- `src/lib/routes.ts`: replace `entityHref(packageName, moduleName, type, entityName)` with `entityHref(packageName, name, symbol?)` returning `` `${moduleHref(packageName, name)}${symbol ? `#${segment(symbol)}` : ''}` ``. Keep `moduleHref` as the canonical `{pkg}/{name}` page href for both kinds.
- `src/lib/meta.ts`: `makeEntityHref: (entity, symbol) => entityHref(entity.package, entity.name, symbol)`.
- Update any remaining callers of the old `entityHref` signature (the `[mod]` template's sub-entity hrefs) to the new form.

### Step `4 / 6` — Branch `[mod]` by kind; package sections; namespace index; retire `[type]/[ent]`

- `[ns]/[pkg]/[mod].astro`: include `type === 'construct'` entries alongside modules in `getStaticPaths` (same params shape). Add a `kind` prop discriminant. For constructs, pass `parts`: for each part present on the entity (in `factory`, `parser`, `serializer` order), derive declarations by calling `getEntityFunctions`/`getEntityTypes` on a cast of `{ symbols: part.symbols, functions: part.functions }` (the helpers only read `symbols`/`functions`). Template: construct branch renders `EntitySummary`, then per part a heading `<h2 id={partKind}>Factory|Parser|Serializer</h2>` followed by that part's `FunctionsSection` and `TypesSection`; module branch renders exactly as today.
- `[ns]/[pkg].astro`: add a `Constructs` section (links via `moduleHref`) above `Modules`, driven by the new `constructNames` data. Keep the Modules section unchanged.
- Create `src/pages/docs/api/[ns].astro`: `getStaticPaths` groups the `packages` collection by `packageParts(package).namespace`; props carry the namespace and its package names; render an `<h1>{ns}</h1>` and a linked list via `packageHref`. (This replaces today's 404 at `/docs/api/art-md/`.)
- Delete `src/pages/docs/api/[ns]/[pkg]/[mod]/[type]/[ent].astro` with `git rm` (and its now-empty parent directories). Confirm nothing imports it (Astro file routing only).

### Step `5 / 6` — Build and verify routes + page count

From `$ART_MD_WEB/`: `npm run ci`. Then record:

```bash
find dist -name '*.html' | wc -l
ls dist/docs/api/art-md/
grep -o 'id="\(factory\|parser\|serializer\)"' dist/docs/api/art-md/constructs/FieldBlock/index.html | sort -u
test ! -d dist/docs/api/art-md/codec/codec/module/codec && echo "duplicate surface retired"
```

Expected: build green; page count reported against the 70-page baseline (expect a drop — fragment/duplicate pages retire by design; report the number, do not force 70); `FieldBlock` page carries all three part anchors; `Tag` construct page carries only `id="factory"`; no `codec/codec/module/codec` path. If the meta fetch fails on the constructs pin, allow for CDN lag and retry the build once before reporting a blocker.

### Step `6 / 6` — Commit `render-construct-entities`

---

#### Commit: `render-construct-entities`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(art-md-web): Render construct entities; key routes by package+type+name.

- Retire the duplicate `[type]/[ent]` surface; add namespace index.
```

Stage only changes under `$ART_MD_WEB/` plus the root `package-lock.json` in `$ARTIFICIALS_WEB/`. Format first:

```bash
cd $ART_MD_WEB && npm run lint:fix
```

The pre-commit hook runs `npm run ci` at the website repository root; it must pass for the commit to be created.

## Final Verification

- Verify that commits have been executed and not pushed according to the commit's policy (`NOPUSH`).
- Verify Step 5's route checks: namespace index exists, `FieldBlock` has three part anchors, `Tag` has only `factory`, no `codec/codec/module/codec` path, `/docs/api/art-md/parser/buildDocument/` still built.
- Verify the built page count and report it against the 70-page baseline in the delegation report.
- Verify `npm run ci` passes in `$ART_MD_WEB/` (hook output at repo root).
- Report according to the "How to Report Back to the Delegator" instructions.
