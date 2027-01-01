# Instructions: `render-package-registries`

**Plan:** `extraction-corrections`

**Iteration Id:** `render-package-registries`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/render-package-registries__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `render-package-registries`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable                    | Resolved Path                                                           | Purpose                                             |
| --------------------------- | ----------------------------------------------------------------------- | --------------------------------------------------- |
| `$WORKSPACE`                | Current working directory                                               | Workspace root directory.                           |
| `$ARTIFICIALS`              | `$WORKSPACE/checkouts/artificials`                                      | Artificials planning repository.                    |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web`                                     | Planning package holding this plan.                 |
| `$ARTIFICIALS_WEB`          | `$WORKSPACE/checkouts/artificials-web`                                  | Artificials Web implementation repository.          |
| `$ART_MD_WEB`               | `$ARTIFICIALS_WEB/apps/art-md-web`                                      | Art MD Website application where changes are made.  |
| `$ART_MD_PLANNING`          | `$ARTIFICIALS/plan/md`                                                  | Art MD planning package holding the producer plans. |
| `$PLAN`                     | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-extraction-corrections` | This plan and its instructions.                     |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `render-package-registries`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

The `@art-md/constructs` package page renders its package-level registries (`FACTORIES`, `CONSTRUCT_PARSERS`, `DEFAULT_CONSTRUCT_PARSER`, `CONSTRUCT_SERIALIZERS`) through `ConstantsSection`, read from the `package`/`constants` entity via `packageHasConstants` and `getPackageConstantsMaybe`, with no contract-types section (contract types stay unextracted upstream).

## Mandatory Reading

This section lists the documentation and reference files the sub-agent needs to read before making changes.

- Guide: `$WORKSPACE/_guide.md` — Setting Up, Writing Commit Message, Verifying Completion.
- Guide: `$ARTIFICIALS_WEB/_guide.md` and `$ART_MD_WEB/_guide.md` — setup, verification, rendering stack.
- Conventions: Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Plan: `$PLAN/plan.md` — Summary, Evidence, Findings, Decisions (D3 registries vs contract types), and this iteration.
- Plan: `$ART_MD_PLANNING/_backlog/4-next/plan-purrfiles-extraction-corrections/plan.md` — the `Package` entity shape and meta service queries.
- Source: `$ART_MD_WEB/src/pages/docs/api/[ns]/[pkg].astro` — package page to modify.
- Source: `$ART_MD_WEB/src/lib/meta.ts` — `createDocsResolveLink`.
- Source: `$ART_MD_WEB/src/components/docs/EntityPage.astro` — the meta-service / `resolveLink` pattern to mirror.
- Reference: `$WORKSPACE/checkouts/noodlestan-web/packages/astro-docs/src/components/ConstantsSection.astro` — props `{ constants: ConstantDeclaration[]; resolveLink?: DocsResolveLink }`.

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

Query the package constants entity on the package page and render it with `ConstantsSection`; verify only the constructs package shows it and no contract types are rendered.

- Step 1 / 4 — Query the package constants entity in `[pkg].astro`
- Step 2 / 4 — Render `ConstantsSection`
- Step 3 / 4 — Verify package page assertions
- Step 4 / 4 — Commit `render-package-registries`

## Steps

Run commands from `$ART_MD_WEB/` unless stated otherwise.

### Step `1 / 4` — Query the package constants entity in `[pkg].astro`

In `$ART_MD_WEB/src/pages/docs/api/[ns]/[pkg].astro`:

- Add imports:

  ```ts
  import type { ConstantDeclaration } from '@purrception/lang-ts';
  import { ConstantsSection } from '@noodlestan/astro-docs';
  import {
    createMetaService,
    getEntityConstants,
    type PurrfilesEntityData,
  } from '@noodlestan/purrfiles-entities';
  import { createDocsResolveLink } from '../../../../lib/meta';
  ```

  Keep the existing `DocsBreadcrumbs` import from `@noodlestan/astro-docs` merged with `ConstantsSection`.

- After `const { entry } = Astro.props;` and `const { package: pkg } = entry.data;`, compute:

  ```ts
  const all = await getCollection('entities');
  const entities = all.map(candidate => candidate.data as unknown as PurrfilesEntityData);
  const meta = createMetaService(entities);
  const hasConstants = meta.packageHasConstants(pkg);
  const constantsEntity = hasConstants ? meta.getPackageConstantsMaybe(pkg) : undefined;
  const constants = (
    constantsEntity ? getEntityConstants(constantsEntity) : []
  ) as ConstantDeclaration[];
  const resolveLink = createDocsResolveLink(entities);
  ```

  `getPackageConstantsMaybe` is `undefined` for packages without package-root constants; `hasConstants` guards the render.

### Step `2 / 4` — Render `ConstantsSection`

In the same file, after the Modules `<section>` (the `<section><h2>Modules</h2><ul>…</ul></section>` block), add:

```astro
	{hasConstants && constants.length > 0 && (
		<ConstantsSection constants={constants} resolveLink={resolveLink} />
	)}
```

Do not add any contract-types section or placeholder: contract types at `constructs/src/constructs/types.ts` are unextracted upstream.

### Step `3 / 4` — Verify package page assertions

Run:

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

const constructsHtml = read('docs/api/art-md/constructs/index.html');
const constructsText = text(constructsHtml);
assert(constructsHtml.includes('<h2>Constants</h2>'), 'constructs: missing Constants heading');
for (const name of ['FACTORIES', 'CONSTRUCT_PARSERS', 'DEFAULT_CONSTRUCT_PARSER', 'CONSTRUCT_SERIALIZERS']) {
  assert(constructsHtml.includes(`<h3 id="${name}">${name}</h3>`), `constructs: missing anchor ${name}`);
}
assert(/const\s+FACTORIES/.test(constructsText), 'constructs: missing FACTORIES code');
assert(/const\s+CONSTRUCT_PARSERS:\s+ConstructParserFactory\[\]/.test(constructsText), 'constructs: missing CONSTRUCT_PARSERS code');
assert(/const\s+DEFAULT_CONSTRUCT_PARSER/.test(constructsText), 'constructs: missing DEFAULT_CONSTRUCT_PARSER code');
assert(/const\s+CONSTRUCT_SERIALIZERS:\s+ConstructSerializerFactory\[\]/.test(constructsText), 'constructs: missing CONSTRUCT_SERIALIZERS code');
for (const blocked of ['ConstructSerializerFactory', 'ConstructParserFactory', 'BlockConstructMap', 'InlineConstructMap']) {
  assert(!constructsHtml.includes(`<h3 id="${blocked}">`), `constructs: contract type ${blocked} should not be a section`);
}
for (const pkg of ['primitives', 'parser', 'serializer', 'codec']) {
  const html = read(`docs/api/art-md/${pkg}/index.html`);
  assert(!html.includes('<h2>Constants</h2>'), `${pkg}: unexpected Constants section`);
}
console.log('package registry assertions: OK');
EOF
```

Expected: `package registry assertions: OK`.

If the constructs page does not show the Constants section, check that `data/meta.json` contains the `package`/`constants` entity from `@art-md/constructs@0.0.12`; if not, STOP and REPORT A BLOCKER.

### Step `4 / 4` — Commit `render-package-registries`

---

#### Commit: `render-package-registries`

**Policy:** NOPUSH — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(art-md-web): Render package registries on package pages.

- Read the package constants entity and render ConstantsSection.
```

Stage only:

- `$ART_MD_WEB/src/pages/docs/api/[ns]/[pkg].astro`

Do not stage `data/meta.json` or `dist/` (both gitignored). Do not push.

## Final Verification

- Verify that the commit was executed and NOT pushed according to the commit's policy (`NOPUSH`).
- Verify `[pkg].astro` uses `packageHasConstants(pkg)`, `getPackageConstantsMaybe(pkg)`, `getEntityConstants`, `createDocsResolveLink`, and renders `ConstantsSection` after the Modules section.
- Verify the package registry assertion script prints `package registry assertions: OK`.
- Verify only `@art-md/constructs` has a Constants section on its package page; the other four package pages have none.
- Verify no contract types section is rendered (`ConstructParserFactory`, `ConstructSerializerFactory`, `BlockConstructMap`, `InlineConstructMap` have no heading).
- Verify `npm run lint` and `npm run build` pass in `$ART_MD_WEB/`.
- Report according to the "How to Report Back to the Delegator" instructions.
