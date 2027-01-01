# Instructions: `verify-and-deploy`

**Plan:** `extraction-corrections`

**Iteration Id:** `verify-and-deploy`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: Production deployment is a user stop point. Do NOT run `aws s3 sync` or `aws cloudfront create-invalidation` until you have explicit user confirmation in the same session (the exact confirmation wording and commands are in Step `3 / 4`).

## How to Report Back to the Delegator

This section describes how to report back to the delegator after completing the instruction.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `$PLAN/instructions/verify-and-deploy__report.md`. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `verify-and-deploy`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

This section lists the path variables used in this instructions file. All file references in this instructions file MUST use these variables — never bare filesystem paths.

| Variable                    | Resolved Path                                                           | Purpose                                         |
| --------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------- |
| `$WORKSPACE`                | Current working directory                                               | Workspace root directory.                       |
| `$ARTIFICIALS`              | `$WORKSPACE/checkouts/artificials`                                      | Artificials planning repository.                |
| `$ARTIFICIALS_WEB_PLANNING` | `$ARTIFICIALS/plan/artificials-web`                                     | Planning package holding this plan.             |
| `$ARTIFICIALS_WEB`          | `$WORKSPACE/checkouts/artificials-web`                                  | Artificials Web implementation repository.      |
| `$ART_MD_WEB`               | `$ARTIFICIALS_WEB/apps/art-md-web`                                      | Art MD Website application to build and deploy. |
| `$PLAN`                     | `$ARTIFICIALS_WEB_PLANNING/_backlog/4-next/plan-extraction-corrections` | This plan and its instructions.                 |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `verify-and-deploy`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

The built site proves every Art MD docs audit correction (interface headings and descriptions, 4 parser-factory descriptions, `BLOCK_TYPES` constant and anchor, resolved `ParseContext` links, module constants, D3 package registries), the page count (expected 40) is explained, and production (`art-md-noodlestan-org-prod`, CloudFront `EFJBS2RPW52D0`) is deployed only after explicit user confirmation, then verified live.

## Mandatory Reading

This section lists the documentation and reference files the sub-agent needs to read before making changes.

- Guide: `$WORKSPACE/_guide.md` — Setting Up, Writing Commit Message, Verifying Completion.
- Guide: `$ARTIFICIALS_WEB/_guide.md` and `$ART_MD_WEB/_guide.md` — setup, build, verification, deployment.
- Plan: `$PLAN/plan.md` — Summary, Evidence, Decisions, and this iteration.
- Plan: `$ART_MD_PLANNING/_backlog/4-next/plan-extraction-corrections/plan.md` — the producer releases consumed.
- Record: `$ART_MD_WEB/_records/production-environment.art` — production URL, bucket, distribution.
- Deployment Command: `$WORKSPACE/.agents/domains/packages/_records/deployment-commands/static-web-aws-cli.art` — exact deploy commands and prerequisites.
- Audit: `$ARTIFICIALS_WEB_PLANNING/_backlog/1-done/plan-non-module-entities/non-module-entities__audit-art-md-docs.md` — corrections 1–6 and expected L3 results.
- Source: `$ART_MD_WEB/src/pages/docs/api/[ns]/[pkg].astro`, `$ART_MD_WEB/src/components/docs/EntityPage.astro`, `$ART_MD_WEB/src/lib/entityPages.ts`, `$ART_MD_WEB/src/lib/routes.ts` — the rendering paths being verified.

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

No repository changes: build, run the full audit verification checklist, stop for explicit user confirmation, deploy production, then verify live URLs.

- Step 1 / 4 — Build the site and run the full verification checklist
- Step 2 / 4 — Count pages and explain the delta
- Step 3 / 4 — STOP for explicit user confirmation before production deploy
- Step 4 / 4 — Deploy production and verify live site

## Steps

Run commands from `$ART_MD_WEB/` unless stated otherwise.

### Step `1 / 4` — Build the site and run the full verification checklist

Run:

```bash
npm run fetch-meta
npm run lint:fix
npm run build
npm run lint
```

Then run the full assertion script:

```bash
node - <<'EOF'
const fs = require('node:fs');
const path = require('node:path');
const read = rel => fs.readFileSync(path.join('dist', rel), 'utf8');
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

// 1. Primitives interfaces: headings + descriptions (corrections 1–2).
const interfacePages = {
  'docs/api/art-md/primitives/codec/index.html': {
    ArtCodec: 'Parses markdown to an ArtDocument and serializes it back, over a named construct registry.',
  },
  'docs/api/art-md/primitives/parser/index.html': {
    ParseResult: 'The ArtDocument a parse produced, paired with the ParseContext it was built from.',
  },
  'docs/api/art-md/primitives/serializer/index.html': {
    SerializeResult: 'The serialized markdown content paired with the SerializeContext it was produced with.',
  },
  'docs/api/art-md/primitives/source/index.html': {
    ArtContentSource: 'Reads and writes raw markdown content at a uri.',
    ArtDocumentSource: 'Reads and writes an ArtDocument at a uri, parsing and serializing through a codec.',
  },
};
for (const [page, expectations] of Object.entries(interfacePages)) {
  const html = read(page);
  const pageText = text(html);
  for (const [name, description] of Object.entries(expectations)) {
    assert(html.includes(`<h3 id="${name}">${name}</h3>`), `${page}: missing heading ${name}`);
    assert(pageText.includes(description), `${page}: missing description for ${name}`);
  }
}
assert(read('docs/api/art-md/primitives/parser/context/index.html').includes('<h3 id="ParseContext">ParseContext</h3>'), 'primitives parser/context: missing ParseContext anchor');

// 2. Four parser factories: descriptions present (correction 3).
const parserFactories = {
  FieldBlock: 'Creates the FieldBlock parser: a processor that captures label paragraphs, paired with an integrator that nests them.',
  FieldInline: 'Creates the FieldInline parser: a processor that captures inline label paragraphs, with no integrator.',
  NaturalBlock: 'Creates the NaturalBlock parser: a processor that captures unclaimed block content.',
  SectionBlock: 'Creates the SectionBlock parser: a processor that captures headings, paired with an integrator that nests content under them.',
};
for (const [construct, description] of Object.entries(parserFactories)) {
  const pageText = text(read(`docs/api/art-md/constructs/${construct}/index.html`));
  assert(pageText.includes(description), `constructs ${construct}: missing parser factory description`);
}

// 3. Parser mdast BLOCK_TYPES declared + anchor resolves (correction 4).
const mdastHtml = read('docs/api/art-md/parser/mdast/index.html');
const mdastText = text(mdastHtml);
assert(mdastHtml.includes('<h2>Constants</h2>'), 'mdast: missing Constants section');
assert(mdastHtml.includes('<h3 id="BLOCK_TYPES">BLOCK_TYPES</h3>'), 'mdast: missing BLOCK_TYPES anchor');
assert(/const\s+BLOCK_TYPES:\s+Set<string>/.test(mdastText), 'mdast: missing const BLOCK_TYPES: Set<string>');
assert(mdastText.includes('The set of mdast node types that carry block-level content.'), 'mdast: missing BLOCK_TYPES description');
assert(mdastHtml.includes('href="/docs/api/art-md/parser/mdast#BLOCK_TYPES"'), 'mdast: isBlockType link missing BLOCK_TYPES fragment');

// 4. ParseContext links resolve (correction 5).
const parseHtml = read('docs/api/art-md/parser/parse/index.html');
assert(!parseHtml.includes('@art-md/primitives:context#ParseContext'), 'parse: stale token still rendered');
const parseLinks = [...parseHtml.matchAll(/href="\/docs\/api\/art-md\/primitives\/parser\/context#ParseContext"/g)];
assert(parseLinks.length >= 2, `parse: expected at least 2 ParseContext links, got ${parseLinks.length}`);

// 5. D3 registries render on the constructs package page (correction 6, registries).
const constructsHtml = read('docs/api/art-md/constructs/index.html');
assert(constructsHtml.includes('<h2>Constants</h2>'), 'constructs: missing Constants section');
for (const name of ['FACTORIES', 'CONSTRUCT_PARSERS', 'DEFAULT_CONSTRUCT_PARSER', 'CONSTRUCT_SERIALIZERS']) {
  assert(constructsHtml.includes(`<h3 id="${name}">${name}</h3>`), `constructs: missing registry anchor ${name}`);
}
for (const blocked of ['ConstructSerializerFactory', 'ConstructParserFactory', 'BlockConstructMap', 'InlineConstructMap']) {
  assert(!constructsHtml.includes(`<h3 id="${blocked}">`), `constructs: contract type ${blocked} must not render as a section`);
}
for (const pkg of ['primitives', 'parser', 'serializer', 'codec']) {
  assert(!read(`docs/api/art-md/${pkg}/index.html`).includes('<h2>Constants</h2>'), `${pkg}: unexpected Constants section`);
}

// 6. Page count (explain any delta in the report).
const htmlFiles = [];
(function walk(dir) {
  for (const entry of fs.readdirSync(dir, { withFileTypes: true })) {
    const full = path.join(dir, entry.name);
    if (entry.isDirectory()) walk(full);
    else if (entry.name.endsWith('.html')) htmlFiles.push(full);
  }
})('dist');
console.log(`page count: ${htmlFiles.length}`);
assert(htmlFiles.length === 40, `expected 40 html pages, got ${htmlFiles.length}`);

console.log('full verification checklist: OK');
EOF
```

Expected output: `page count: 40` followed by `full verification checklist: OK`.

Every check MUST pass before proceeding. Record the exact output in the report. If any assertion fails, STOP and REPORT A BLOCKER with the failing page and evidence.

### Step `2 / 4` — Count pages and explain the delta

Run:

```bash
find dist -name '*.html' | sort
find dist -name '*.html' | wc -l
```

Expected: 40 `.html` files (39 `index.html` + `404.html`), identical to the pre-change baseline of 40 pages. The delta is **0**: the new `package`/`constants` entity has `type: 'package'` and is filtered out of both entity route files (`[mod].astro` and `[parent]/[mod].astro` only accept `module` and `construct`), and the new Constants sections live inside the existing module/package pages. Record the page list count and this explanation in the report.

If the count differs from 40, list the added/removed pages and explain the cause before continuing; if it indicates a defect (for example a page for a `package` entity), STOP and REPORT A BLOCKER.

### Step `3 / 4` — STOP for explicit user confirmation before production deploy

Prerequisites (verify before asking):

- `$ARTIFICIALS_WEB` checkout is on `main` and clean for tracked files.
- The build in `$ART_MD_WEB/dist/` passed Step `1 / 4` and is current (just built from the pinned meta).

**STOP HERE.** Do NOT run any AWS command yet. Present to the user:

- The exact commands to be run:

  ```bash
  cd $ART_MD_WEB
  aws s3 sync dist/ s3://art-md-noodlestan-org-prod --delete
  aws cloudfront create-invalidation --distribution-id EFJBS2RPW52D0 --paths "/*"
  ```

- The target environment from `$ART_MD_WEB/_records/production-environment.art`: Environment Production, URL `https://art-md.noodlestan.org`, BucketName `art-md-noodlestan-org-prod`, DistributionId `EFJBS2RPW52D0`.
- A request for explicit confirmation to deploy to production.

If the user has NOT explicitly confirmed production deployment in the same session, do NOT run the AWS commands; render the report stating the verification results and that deployment awaits user confirmation, and STOP.

Only when the user's explicit confirmation is present, proceed to Step `4 / 4`.

### Step `4 / 4` — Deploy production and verify live site

Run the Deployment Command (`$DOMAINS/packages/_records/deployment-commands/static-web-aws-cli.art`) from `$ART_MD_WEB/`:

```bash
aws s3 sync dist/ s3://art-md-noodlestan-org-prod --delete
aws cloudfront create-invalidation --distribution-id EFJBS2RPW52D0 --paths "/*"
```

Record the sync output and the invalidation id. Wait for the invalidation (CloudFront may take a few minutes); then verify the live site:

```bash
curl -fsSL https://art-md.noodlestan.org/docs/api/art-md/parser/mdast/ | grep -o 'id="BLOCK_TYPES"'
curl -fsSL https://art-md.noodlestan.org/docs/api/art-md/constructs/ | grep -o 'id="FACTORIES"'
curl -fsSL https://art-md.noodlestan.org/docs/api/art-md/parser/parse/ | grep -o 'href="/docs/api/art-md/primitives/parser/context#ParseContext"'
curl -fsSL https://art-md.noodlestan.org/docs/api/art-md/primitives/codec/ | grep -o 'id="ArtCodec"'
curl -fsSL https://art-md.noodlestan.org/docs/api/art-md/primitives/source/ | grep -o 'id="ArtDocumentSource"'
curl -fsSL https://art-md.noodlestan.org/docs/api/art-md/parser/mdast/ | grep -o 'href="/docs/api/art-md/parser/mdast#BLOCK_TYPES"'
```

Expected: each command prints the corresponding token (`id="BLOCK_TYPES"`, `id="FACTORIES"`, `href="/docs/api/art-md/primitives/parser/context#ParseContext"`, `id="ArtCodec"`, `id="ArtDocumentSource"`, `href="/docs/api/art-md/parser/mdast#BLOCK_TYPES"`). If the CDN still serves the old pages, wait and retry (invalidation may still be in progress); record the final output. If a check remains failing after invalidation, STOP and REPORT A BLOCKER with the command output.

## Final Verification

- Verify the full assertion script printed `page count: 40` and `full verification checklist: OK`.
- Verify the page count delta explanation is recorded (delta 0; package entity creates no route).
- Verify explicit user confirmation was obtained before the production AWS commands; if not, verify no AWS command ran and the report states the pause.
- Verify the production deploy ran `aws s3 sync dist/ s3://art-md-noodlestan-org-prod --delete` and `aws cloudfront create-invalidation --distribution-id EFJBS2RPW52D0 --paths "/*"` only after confirmation (or was not run without it).
- Verify the live-site curl checks print the expected tokens.
- Verify no repository file was modified in this iteration (no commit).
- Report according to the "How to Report Back to the Delegator" instructions.
