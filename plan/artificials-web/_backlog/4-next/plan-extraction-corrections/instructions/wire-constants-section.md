# Instructions: `wire-constants-section`

**Plan:** `extraction-corrections`

**Iteration Id:** `wire-constants-section`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/wire-constants-section__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `wire-constants-section`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable                    | Resolved Path                                                           | Purpose                                            |
| --------------------------- | ----------------------------------------------------------------------- | -------------------------------------------------- |
| `$WORKSPACE`                | Current working directory                                               | Workspace root directory.                          |
| `$ARTIFICIALS`              | `$WORKSPACE/checkouts/artificials`                                      | Artificials planning repository.                   |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web`                                     | Planning package holding this plan.                |
| `$ARTIFICIALS_WEB`          | `$WORKSPACE/checkouts/artificials-web`                                  | Artificials Web implementation repository.         |
| `$ART_MD_WEB`               | `$ARTIFICIALS_WEB/apps/art-md-web`                                      | Art MD Website application where changes are made. |
| `$PLAN`                     | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-extraction-corrections` | This plan and its instructions.                    |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `wire-constants-section`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Module pages (and construct parts) render a `Constants` section for extracted `constant` declarations through `ConstantsSection`, and `{@link mdast#BLOCK_TYPES}` resolves to a real `#BLOCK_TYPES` anchor on the parser `mdast` page.

## Mandatory Reading

This section lists the documentation and reference files the sub-agent needs to read before making changes.

- Guide: `$WORKSPACE/_guide.md` — Setting Up, Writing Commit Message, Verifying Completion.
- Guide: `$ARTIFICIALS_WEB/_guide.md` and `$ART_MD_WEB/_guide.md` — setup, verification, rendering stack.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Plan: `$PLAN/plan.md` — Summary, Evidence, Findings, Decisions, and this iteration.
- Plan: `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md` — the `BLOCK_TYPES` and module constants contract.
- Source: `$ART_MD_WEB/src/lib/entityPages.ts` — `EntityPageProps`, `ConstructPart`, `getEntityPagePaths`.
- Source: `$ART_MD_WEB/src/components/docs/EntityPage.astro` — current section rendering.
- Source: `$ART_MD_WEB/src/content.config.ts` — `entities` collection schema.
- Source: `$ART_MD_WEB/src/lib/meta.ts` — `createDocsResolveLink`.
- Reference: `$WORKSPACE/checkouts/noodlestan-web/packages/astro-docs/src/components/TypesSection.astro` — the component pattern `ConstantsSection` mirrors (`<h3 id={name}>`, JsDocBlock, CodeBlock).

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

Compute constants in `entityPages.ts`, render `ConstantsSection` in `EntityPage.astro` for modules and construct parts, document `constants` in the entities schema, and update the app guide.

- Step 1 / 5 — Extend `entityPages.ts` with constants
- Step 2 / 5 — Render `ConstantsSection` in `EntityPage.astro`
- Step 3 / 5 — Extend the entities schema
- Step 4 / 5 — Update the app guide
- Step 5 / 5 — Verify build assertions and commit `wire-constants-section`

## Steps

Run commands from `$ART_MD_WEB/` unless stated otherwise.

### Step `1 / 5` — Extend `entityPages.ts` with constants

In `$ART_MD_WEB/src/lib/entityPages.ts`:

- Change the type import to include `ConstantDeclaration`:

  ```ts
  import type {
    ConstantDeclaration,
    FunctionDeclaration,
    TypeDeclaration,
  } from '@purrception/lang-ts';
  ```

- Import `getEntityConstants` from `@noodlestan/purrfiles-entities` alongside `getEntityFunctions` and `getEntityTypes`.
- Add `constants: ConstantDeclaration[];` to `ConstructPart` (alongside `functions` and `types`).
- Add `constants: ConstantDeclaration[];` to `EntityPageProps` (alongside `functions` and `types`).
- In `getEntityPagePaths`, compute:

  ```ts
  const constants = getEntityConstants(entity) as ConstantDeclaration[];
  ```

  and for each construct part (inside `PART_ORDER.flatMap`) compute:

  ```ts
  constants: getEntityConstants(partEntity) as ConstantDeclaration[],
  ```

- Return `constants` in `props`: `{ entry, kind, subEntities, functions, types, constants, parts }`.

Do not change the `depth`/`segments` routing logic.

### Step `2 / 5` — Render `ConstantsSection` in `EntityPage.astro`

In `$ART_MD_WEB/src/components/docs/EntityPage.astro`:

- Add `ConstantsSection` to the `@noodlestan/astro-docs` import list (alphabetical after `EntitiesSection` or alongside the other section imports; match prettier's ordering).
- Destructure `constants` from `Astro.props`: `const { entry, kind, subEntities, functions, types, constants, parts } = Astro.props;`.
- On the construct branch, after `<TypesSection types={part.types} resolveLink={resolveLink} />`, add:

  ```astro
  <ConstantsSection constants={part.constants} resolveLink={resolveLink} />
  ```

- On the non-construct (module) branch, after `<TypesSection types={types} resolveLink={resolveLink} />`, add:

  ```astro
  <ConstantsSection constants={constants} resolveLink={resolveLink} />
  ```

`ConstantsSection` renders nothing when the array is empty, so construct parts without extracted constants stay unchanged.

### Step `3 / 5` — Extend the entities schema

In `$ART_MD_WEB/src/content.config.ts`, in the `entities` collection `schema` (`z.looseObject({ ... })`), add after `functions`:

```ts
constants: z.array(z.string()).optional(),
```

The collection already uses `z.looseObject`, so this is an explicit contract for module and package entities; no other collection schema change is needed.

### Step `4 / 5` — Update the app guide

In `$ART_MD_WEB/_guide.md`, in the package layout/components list and documentation rendering prose, mention `ConstantsSection` among the docs sections rendered from `@noodlestan/astro-docs` (the app no longer has local section components; keep the existing wording style).

### Step `5 / 5` — Verify build assertions and commit `wire-constants-section`

Run from `$ART_MD_WEB/`:

```bash
npm run fetch-meta
npm run lint:fix
npm run build
npm run lint
node - <<'EOF'
const fs = require('node:fs');
const read = rel => fs.readFileSync(`dist/${rel}`, 'utf8');
const text = html =>
  html
    .replace(/<script[\s\S]*?<\/script>/gi, ' ')
    .replace(/<style[\s\S]*?<\/style>/gi, ' ')
    .replace(/<[^>]+>/g, '')
    .replace(/&lt;/g, '<')
    .replace(/&gt;/g, '>')
    .replace(/&amp;/g, '&')
    .replace(/&#39;/g, "'")
    .replace(/&quot;/g, '"')
    .replace(/\s+/g, ' ')
    .trim();
const assert = (cond, msg) => { if (!cond) throw new Error(msg); };

const mdastHtml = read('docs/api/art-md/parser/mdast/index.html');
const mdastText = text(mdastHtml);
assert(mdastHtml.includes('<h2>Constants</h2>'), 'mdast: missing Constants section');
assert(mdastHtml.includes('<h3 id="BLOCK_TYPES">BLOCK_TYPES</h3>'), 'mdast: missing BLOCK_TYPES anchor');
assert(/const\s+BLOCK_TYPES:\s+Set<string>/.test(mdastText), 'mdast: missing const BLOCK_TYPES: Set<string>');
assert(mdastText.includes('The set of mdast node types that carry block-level content.'), 'mdast: missing BLOCK_TYPES description');
assert(mdastHtml.includes('id="isBlockType"'), 'mdast: missing isBlockType anchor');
assert(mdastHtml.includes('href="/docs/api/art-md/parser/mdast#BLOCK_TYPES"'), 'mdast: isBlockType link not pointing at BLOCK_TYPES');

const parseText = text(read('docs/api/art-md/parser/parse/index.html'));
assert(parseText.includes('@art-md/primitives:parser/context#ParseContext') === false, 'parse: still renders stale token');
assert(read('docs/api/art-md/parser/parse/index.html').includes('href="/docs/api/art-md/primitives/parser/context#ParseContext"'), 'parse: missing resolved ParseContext link');

const htmlFiles = [];
(function walk(dir) {
  for (const entry of fs.readdirSync(dir, { withFileTypes: true })) {
    const full = `${dir}/${entry.name}`;
    if (entry.isDirectory()) walk(full);
    else if (entry.name.endsWith('.html')) htmlFiles.push(full);
  }
})('dist');
assert(htmlFiles.length === 40, `expected 40 html pages, got ${htmlFiles.length}`);
console.log('constants section assertions: OK');
EOF
```

Expected: `constants section assertions: OK`.

Note: the `ParseContext` link check passes only if the upstream art-md meta for parser `0.0.11` is published and picked up by `fetch-meta`; if it fails, check `data/meta.json` `@art-md/parser` `parse` description and REPORT A BLOCKER if the meta is stale.

---

#### Commit: `wire-constants-section`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(art-md-web): Render module constants with ConstantsSection.
```

Stage only:

- `$ART_MD_WEB/src/lib/entityPages.ts`
- `$ART_MD_WEB/src/components/docs/EntityPage.astro`
- `$ART_MD_WEB/src/content.config.ts`
- `$ART_MD_WEB/_guide.md`

Do not stage `data/meta.json` or `dist/` (both gitignored). Do not push.

## Final Verification

- Verify that the commit was executed and NOT pushed according to the commit's policy (`NOPUSH`).
- Verify `entityPages.ts` computes `constants` for the entity and each construct part and exposes `constants` in `EntityPageProps`.
- Verify `EntityPage.astro` renders `ConstantsSection` on both the module and construct-part branches.
- Verify the build assertion script prints `constants section assertions: OK`.
- Verify the build still has 40 HTML pages and the `mdast` page has anchor `id="BLOCK_TYPES"` while the `isBlockType` link points to it.
- Verify `npm run lint` and `npm run build` pass in `$ART_MD_WEB/`.
- Report according to the "How to Report Back to the Delegator" instructions.
