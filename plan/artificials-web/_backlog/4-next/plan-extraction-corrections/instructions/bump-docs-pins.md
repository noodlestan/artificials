# Instructions: `bump-docs-pins`

**Plan:** `extraction-corrections`

**Iteration Id:** `bump-docs-pins`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/bump-docs-pins__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `bump-docs-pins`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable                    | Resolved Path                                                           | Purpose                                            |
| --------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------- |
| `$WORKSPACE`                | Current working directory                                               | Workspace root directory.                          |
| `$ARTIFICIALS`              | `$WORKSPACE/checkouts/artificials`                                      | Artificials planning repository.                   |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web`                                     | Planning package holding this plan.                |
| `$ART_MD_PLANNING`          | `$ARTIFICIALS/plan/md`                                                  | Art MD planning package holding the producer plan. |
| `$ARTIFICIALS_WEB`          | `$WORKSPACE/checkouts/artificials-web`                                  | Artificials Web implementation repository.         |
| `$ART_MD_WEB`               | `$ARTIFICIALS_WEB/apps/art-md-web`                                      | Art MD Website application where changes are made. |
| `$ART_MD`                   | `$WORKSPACE/checkouts/art-md`                                           | Art MD monorepo whose meta is consumed.            |
| `$PLAN`                     | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-extraction-corrections` | This plan and its instructions.                    |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `bump-docs-pins`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

The Art MD Website fetches the corrected `@art-md/*` meta (`primitives@0.0.11`, `constructs@0.0.12`, `parser@0.0.11`; `serializer@0.0.9` and `codec@0.0.8` unchanged) and installs the exact published `@noodlestan/astro-docs@0.0.2`, `@noodlestan/purrfiles-entities@0.0.3`, `@purrception/lang-ts@0.2.0`, `@purrtrait/astro-components@0.0.2`, and `@purrtrait/lang-ts@0.0.13` packages.

## Mandatory Reading

This section lists the documentation and reference files the sub-agent needs to read before making changes.

- Guide: `$WORKSPACE/_guide.md` — Setting Up, Writing Commit Message, Verifying Completion.
- Guide: `$ARTIFICIALS_WEB/_guide.md` — Artificials Web setup and verification.
- Guide: `$ART_MD_WEB/_guide.md` — App layout and Documentation Rendering dependency table to update.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Plan: `$PLAN/plan.md` — Summary, Evidence, Findings, Decisions, and this iteration.
- Source: `$ART_MD_WEB/meta-docs.config.mts` — the five `{ package, version }` entries.
- Source: `$ART_MD_WEB/package.json` — exact dependency pins.
- Source: `$ART_MD_WEB/scripts/fetch-meta.mjs` — fetches each pinned `dist/meta.json` and merges entities.
- Plan: `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md` — producer release versions and pin confirmation.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

### Setting Up

**Instructions:** (From `$ARTIFICIALS_WEB/_guide.md`)

Run from the repository root (`$ARTIFICIALS_WEB/`):

```bash
npm ci # to install dependencies.
```

### Writing Commit Message

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the message following the rules defined there.

### Verifying Step

**Instructions:** (From `$ART_MD_WEB/_guide.md`)

From the app directory (`$ART_MD_WEB/`):

```bash
npm run fetch-meta # downloads the pinned dist/meta.json files into data/meta.json
npm run lint:fix # to fix formatting issues automatically
npm run lint # to report other issues
npm run build # fetch-meta + astro build into dist/
```

From the repository root (`$ARTIFICIALS_WEB/`):

```bash
npm run ci # prettier check + turbo run ci across apps
npm run peer:check # enforces Noodlestan commons conventions
```

### Verifying Completion

**Instructions:** (From `$ARTIFICIALS_WEB/_guide.md`)

Runs automatically on pre-commit hook (from `$ARTIFICIALS_WEB/`):

```bash
npm run ci # lint, test and build
npm run peer:check # enforces Noodlestan commons conventions
```

---

## Changes

Update the meta version pins and the exact rendering/meta dependency pins, sync the lockfile, refresh the guide table, and prove the fetched meta contains the corrected extraction.

- Step 1 / 5 — Verify the required packages are published
- Step 2 / 5 — Bump `meta-docs.config.mts`
- Step 3 / 5 — Bump `package.json` dependency pins and sync the lockfile
- Step 4 / 5 — Update the app guide table
- Step 5 / 5 — Verify fetched meta and commit `bump-docs-pins`

## Steps

Run commands from `$ARTIFICIALS_WEB/` unless stated otherwise.

### Step `1 / 5` — Verify the required packages are published

Check that the pinned meta versions and npm packages are live. Any 404 means the upstream publish pause has not cleared: STOP and REPORT A BLOCKER with the command output.

```bash
curl -fsSL https://cdn.jsdelivr.net/npm/@art-md/primitives@0.0.11/dist/meta.json > /dev/null && echo primitives-ok
curl -fsSL https://cdn.jsdelivr.net/npm/@art-md/constructs@0.0.12/dist/meta.json > /dev/null && echo constructs-ok
curl -fsSL https://cdn.jsdelivr.net/npm/@art-md/parser@0.0.11/dist/meta.json > /dev/null && echo parser-ok
npm view @noodlestan/astro-docs@0.0.2 version
npm view @noodlestan/purrfiles-entities@0.0.3 version
npm view @purrception/lang-ts@0.2.0 version
npm view @purrtrait/astro-components@0.0.2 version
npm view @purrtrait/lang-ts@0.0.13 version
```

All commands MUST succeed; expected echo lines are `primitives-ok`, `constructs-ok`, `parser-ok`, and each `npm view` prints its requested version.

### Step `2 / 5` — Bump `meta-docs.config.mts`

Replace `$ART_MD_WEB/meta-docs.config.mts` content with:

```ts
export const metaDocs = {
  endpoint: 'https://cdn.jsdelivr.net/npm/{package}@{version}/dist/meta.json',
  packages: [
    { package: '@art-md/primitives', version: '0.0.11' },
    { package: '@art-md/constructs', version: '0.0.12' },
    { package: '@art-md/parser', version: '0.0.11' },
    { package: '@art-md/serializer', version: '0.0.9' },
    { package: '@art-md/codec', version: '0.0.8' },
  ],
};
```

Only the first three versions change. `serializer` stays `0.0.9` and `codec` stays `0.0.8` (their regenerated meta was non-material).

### Step `3 / 5` — Bump `package.json` dependency pins and sync the lockfile

In `$ART_MD_WEB/package.json`, in `dependencies`, change exactly:

- `"@noodlestan/astro-docs": "0.0.1"` → `"0.0.2"`
- `"@noodlestan/purrfiles-entities": "0.0.2"` → `"0.0.3"`
- `"@purrception/lang-ts": "0.1.1"` → `"0.2.0"`
- `"@purrtrait/astro-components": "0.0.1"` → `"0.0.2"`
- `"@purrtrait/lang-ts": "0.0.12"` → `"0.0.13"`

Do NOT change `"@art-md/codec": "0.0.8"`, `"@noodlestan/astro-components": "0.1.2"`, `"@purrtrait/code-renderer": "0.0.11"`, or `"@purrtrait/jsdoc-renderer": "0.0.2"`.

Then run from `$ARTIFICIALS_WEB/`:

```bash
npm install
node -p "require('./node_modules/@noodlestan/astro-docs/package.json').version"
node -p "require('./node_modules/@noodlestan/purrfiles-entities/package.json').version"
node -p "require('./node_modules/@purrception/lang-ts/package.json').version"
node -p "require('./node_modules/@purrtrait/astro-components/package.json').version"
node -p "require('./node_modules/@purrtrait/lang-ts/package.json').version"
```

Expected versions: `0.0.2`, `0.0.3`, `0.2.0`, `0.0.2`, `0.0.13`, in that order. If any fails to resolve, STOP and REPORT A BLOCKER.

### Step `4 / 5` — Update the app guide table

In `$ART_MD_WEB/_guide.md`, in the `## Documentation Rendering` dependency table, update the version cells to the actual installed versions:

- `@purrtrait/astro-components` `0.0.1` → `0.0.2`
- `@purrtrait/code-renderer` stays `0.0.11`
- `@purrtrait/jsdoc-renderer` stays `0.0.2`
- `@purrtrait/lang-ts` `0.0.12` → `0.0.13`
- `@noodlestan/purrfiles-entities` `0.0.1` → `0.0.3`
- `@purrception/lang-ts` `0.1.1` → `0.2.0`
- Add a row for `@noodlestan/astro-docs` `0.0.2` — shared docs section components (`DocsBreadcrumbs`, `EntitiesSection`, `EntitySummary`, `FunctionsSection`, `TypesSection`, `ConstantsSection`).

### Step `5 / 5` — Verify fetched meta and commit `bump-docs-pins`

Run from `$ART_MD_WEB/`:

```bash
npm run fetch-meta
```

Then verify the merged meta with Node:

```bash
node - <<'EOF'
const fs = require('node:fs');
const meta = JSON.parse(fs.readFileSync('data/meta.json', 'utf8'));
const fail = msg => { throw new Error(msg); };
const byPkg = {};
for (const e of meta.entities) byPkg[e.package] = (byPkg[e.package] ?? 0) + 1;
console.log(JSON.stringify({ total: meta.entities.length, byPkg }));
if (meta.entities.length !== 26) fail(`expected 26 entities, got ${meta.entities.length}`);
if (byPkg['@art-md/primitives'] !== 9) fail('primitives should have 9 entities');
if (byPkg['@art-md/constructs'] !== 9) fail('constructs should have 9 entities (incl. package constants)');
if (byPkg['@art-md/parser'] !== 4) fail('parser should have 4 entities');
if (byPkg['@art-md/serializer'] !== 3) fail('serializer should have 3 entities');
if (byPkg['@art-md/codec'] !== 1) fail('codec should have 1 entity');
const pkg = meta.entities.find(e => e.package === '@art-md/constructs' && e.type === 'package' && e.name === 'constants');
if (!pkg) fail('constructs package constants entity missing');
if (JSON.stringify(pkg.constants) !== JSON.stringify(['FACTORIES', 'CONSTRUCT_PARSERS', 'DEFAULT_CONSTRUCT_PARSER', 'CONSTRUCT_SERIALIZERS'])) fail('constructs constants mismatch');
const prim = meta.entities.filter(e => e.package === '@art-md/primitives').flatMap(e => Object.values(e.symbols.declared));
for (const name of ['ArtCodec', 'ParseResult', 'SerializeResult', 'ArtContentSource', 'ArtDocumentSource']) {
  const decl = prim.find(d => d.name === name);
  if (!decl?.node?.description) fail(`primitives ${name} has no description`);
}
const mdast = meta.entities.find(e => e.package === '@art-md/parser' && e.name === 'mdast');
if (!mdast) fail('parser mdast entity missing');
if (!mdast.symbols.declared.BLOCK_TYPES) fail('parser mdast BLOCK_TYPES missing');
const parse = meta.entities.find(e => e.package === '@art-md/parser' && e.name === 'parse').symbols.declared.parse;
if (!String(parse.node.description).includes('@art-md/primitives:parser/context#ParseContext')) fail('parse description not qualified');
console.log('fetched meta assertions: OK');
EOF
```

Expected output: `fetched meta assertions: OK` and a JSON line showing 26 entities (primitives 9, constructs 9, parser 4, serializer 3, codec 1).

Run from `$ART_MD_WEB/`:

```bash
npm run lint:fix
npm run lint
npm run build
```

All MUST pass.

---

#### Commit: `bump-docs-pins`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(art-md-web): Bump docs pins for extraction corrections.

- Pin corrected @art-md meta versions and astro-docs 0.0.2.
```

Stage only:

- `$ART_MD_WEB/meta-docs.config.mts`
- `$ART_MD_WEB/package.json`
- `$ART_MD_WEB/_guide.md`
- `$ARTIFICIALS_WEB/package-lock.json`

Do not stage `data/meta.json` or `dist/` (both gitignored). Do not push.

## Final Verification

- Verify that the commit was executed and NOT pushed according to the commit's policy (`NOPUSH`).
- Verify `meta-docs.config.mts` pins primitives `0.0.11`, constructs `0.0.12`, parser `0.0.11`, serializer `0.0.9`, codec `0.0.8`.
- Verify `$ART_MD_WEB/package.json` pins the five bumped packages and leaves `@art-md/codec@0.0.8`, `@purrtrait/code-renderer@0.0.11`, `@purrtrait/jsdoc-renderer@0.0.2`, and `@noodlestan/astro-components@0.1.2` unchanged.
- Verify `npm run fetch-meta` succeeds with 26 merged entities and the assertion script prints `fetched meta assertions: OK`.
- Verify `npm run lint` and `npm run build` pass in `$ART_MD_WEB/`.
- Report according to the "How to Report Back to the Delegator" instructions.
