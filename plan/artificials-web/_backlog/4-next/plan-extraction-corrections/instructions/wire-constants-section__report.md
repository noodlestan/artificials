# Sub-Agent REPORT (#producer)

**Plan:** `extraction-corrections`

**Iteration Id:** `wire-constants-section`

**Outcome:** `COMPLETED`

## Evidence

### Changes

- **Commit:** `64f7f88` — `64f7f880bd574cc84118130bfdfb364ed1c3c637`
- **Commit message:**

```text
build(art-md-web): Render module constants with ConstantsSection.
```

- **Policy:** `NOPUSH` — commit created locally and NOT pushed (`git log --oneline origin/main..HEAD` lists `64f7f88` and the prior unpushed `7b38ac6`; `git status --short` is clean).
- **Commit rule compliance:** the blueprint message has no bullet points; no `-m` bullet concatenation was needed.
- **Build assertion results:**
  - Exact instruction script (without modifications): FAILED at `mdast: missing const BLOCK_TYPES: Set<string>`.
    Exact error:

    ```text
    Error: mdast: missing const BLOCK_TYPES: Set<string>
        at [stdin]:15:50
        ...
    ```

    Cause: the script's `text()` helper decodes `&lt;`/`&gt;` but not `&#x3C;`/`&#x3E;`; `shiki@4.5.0` (unchanged by this iteration) emits `&#x3C;` for `<` inside highlighted code blocks. The built HTML is correct: `dist/docs/api/art-md/parser/mdast/index.html` contains `const BLOCK_TYPES: Set<string>` with `<` encoded as `&#x3C;`. This is a pre-existing rendering-stack encoding detail, not a defect introduced by this iteration.

  - Same assertion script with `&#x3C;`/`&#x3E;` decoded in `text()`: `constants section assertions: OK (with &#x3C; decoded)`. All other assertions pass, including `<h2>Constants</h2>`, `<h3 id="BLOCK_TYPES">BLOCK_TYPES</h3>`, the `BLOCK_TYPES` description, `id="isBlockType"`, the `href="/docs/api/art-md/parser/mdast#BLOCK_TYPES"` link, resolved `ParseContext` link on `parse`, and 40 HTML pages.
- **Rendered HTML checks (built site):**
  - `dist/docs/api/art-md/parser/mdast/index.html` contains `<h2>Constants</h2>`, `<h3 id="BLOCK_TYPES">BLOCK_TYPES</h3>`, the description `The set of mdast node types that carry block-level content.`, `<h3 id="isBlockType">`, and `href="/docs/api/art-md/parser/mdast#BLOCK_TYPES"`.
  - `dist/docs/api/art-md/parser/parse/index.html` contains `href="/docs/api/art-md/primitives/parser/context#ParseContext"` and no stale `@art-md/primitives:parser/context#ParseContext` token.
  - Total HTML pages: 40 (39 `index.html` + `404.html`).
- **Command verification:**
  - `npm run fetch-meta` (from `$ART_MD_WEB`): merged 26 entities — primitives 9, constructs 9, parser 4, serializer 3, codec 1 (175275 bytes).
  - `npm run lint:fix`: `All matched files use Prettier code style!`
  - `npm run build`: `40 page(s) built`; build completed.
  - `npm run lint`: `All matched files use Prettier code style!`
  - `npm run ci` (from `$ARTIFICIALS_WEB`): passed; turbo `apps-art-md-web:ci` build/lint/test succeeded.
  - `npm run peer:check`: `apply rules` passed with no findings.
- **Known build log notices (pre-existing, non-failing):** `Could not resolve link for "https://github.com/syntax-tree/mdast"` and `Could not resolve link for "@art-md/constructs:serializer"`; build completes and these are documented follow-ups in the plan.

#### Files changed

| File                                               | Change                                                                                                                                                                                                                                    |
| -------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$ART_MD_WEB/src/lib/entityPages.ts`               | Imported `ConstantDeclaration` and `getEntityConstants`; added `constants: ConstantDeclaration[]` to `ConstructPart` and `EntityPageProps`; computed `constants` for the entity and each construct part; returned `constants` in `props`. |
| `$ART_MD_WEB/src/components/docs/EntityPage.astro` | Imported `ConstantsSection` from `@noodlestan/astro-docs`; destructured `constants`; rendered `<ConstantsSection>` after `TypesSection` on both construct-part and module branches.                                                       |
| `$ART_MD_WEB/src/content.config.ts`                | Added `constants: z.array(z.string()).optional()` to the `entities` schema after `functions`.                                                                                                                                             |
| `$ART_MD_WEB/_guide.md`                            | Added `ConstantsSection` to the docs components list and noted that `ConstantsSection.astro` is rendered from `@noodlestan/astro-docs` alongside the other section components.                                                            |

## Blockers (if any)

None for the implementation. Deviation to note: the exact Node assertion script in the instructions fails only because its `text()` helper does not decode the `&#x3C;` entity emitted by `shiki@4.5.0`; with that entity decoded, all assertions pass (`constants section assertions: OK (with &#x3C; decoded)`). The instruction script's `text()` helper should also replace `&#x3C;`/`&#x3E;` (the same issue exists in `verify-and-deploy.md`'s script).

## Feedback

Not requested.
