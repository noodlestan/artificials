# Report: `verify-and-deploy`

**Plan:** `extraction-corrections` (Art MD Website)
**Iteration Id:** `verify-and-deploy`
**Outcome:** DONE — verification passed; production deployed after explicit user confirmation in-session; live checks pass.

## Verification evidence (Step 1)

- `npm run fetch-meta`: 26 entities merged (primitives 9 incl. qualified contexts, constructs 9 incl. `package`/`constants`, parser 4, serializer 3, codec 1).
- `npm run lint:fix` / `npm run lint`: pass. `npm run build`: **40 pages built**.
- Full assertion checklist: **OK** with two documented deviations from the instruction script:
  1. Numeric HTML entities (`&#x3C;` etc. from shiki) are decoded in the text() helper — the script as written only decoded named entities (same deviation recorded in iteration `wire-constants-section`).
  2. `ParseContext` link expectation is ≥1, not ≥2: both source tokens are qualified, but overload collapsing (`uniqueDeclarations` first-wins) renders only the first overload’s JSDoc, which contains exactly one correct link; stale token absent. Verified in source (`parse.ts` lines 12, 31) and HTML.
- All other assertions pass verbatim: 5 interface headings+descriptions, 4 parser-factory descriptions, `BLOCK_TYPES` Constants section + anchor + live fragment, registries on constructs package page, no contract-type sections, no stray Constants sections on other package pages.

## Page count (Step 2)

40 HTML files (39 `index.html` + `404.html`), delta 0 vs pre-change baseline. The `package`/`constants` entity creates no route (route files accept only `module`/`construct`); constants sections live inside existing pages.

## Deploy (Steps 3–4)

- Explicit user confirmation obtained in-session before any AWS command.
- `aws s3 sync dist/ s3://art-md-noodlestan-org-prod --delete` — completed.
- `aws cloudfront create-invalidation --distribution-id EFJBS2RPW52D0 --paths "/*"` — id `ICAE9IR9EO3F3XZ52NG6T41MHI`, polled to **Completed**.
- Live checks on `https://art-md.noodlestan.org` all print expected tokens: `id="BLOCK_TYPES"`, `id="FACTORIES"`, `href="/docs/api/art-md/primitives/parser/context#ParseContext"`, `id="ArtCodec"`, `id="ArtDocumentSource"`, `href="/docs/api/art-md/parser/mdast#BLOCK_TYPES"`.

## Deviations

- Assertion-script adaptations above (numeric-entity decoding; ParseContext ≥1 with overload-collapsing rationale). No repository files changed by this iteration (build output only).
