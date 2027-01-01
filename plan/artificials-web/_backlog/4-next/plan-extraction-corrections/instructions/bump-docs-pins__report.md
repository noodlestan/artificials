# Sub-Agent REPORT (#producer)

**Plan:** `extraction-corrections`

**Iteration Id:** `bump-docs-pins`

**Outcome:** `COMPLETED`

## Evidence

### Changes

- **Commit:** `7b38ac6` — `7b38ac6e03c3414d31ff30bc8dd87039e482fcd2`
- **Commit message:**

```text
build(art-md-web): Bump docs pins for extraction corrections.

- Pin corrected @art-md meta versions and astro-docs 0.0.2.
```

- **Policy:** `NOPUSH` — commit created locally and NOT pushed (`git log origin/main..HEAD` shows only `7b38ac6`).
- **Step 1 — Published packages verified:** `primitives-ok`, `constructs-ok`, `parser-ok`; `npm view` returned `0.0.2`, `0.0.3`, `0.2.0`, `0.0.2`, `0.0.13` for `@noodlestan/astro-docs`, `@noodlestan/purrfiles-entities`, `@purrception/lang-ts`, `@purrtrait/astro-components`, `@purrtrait/lang-ts`.
- **Step 3 — Installed versions verified:** `0.0.2`, `0.0.3`, `0.2.0`, `0.0.2`, `0.0.13` (same order).
- **Step 4 — App guide table updated:** `@noodlestan/astro-docs` row added; `@purrtrait/astro-components` `0.0.2`; `@purrtrait/lang-ts` `0.0.13`; `@noodlestan/purrfiles-entities` `0.0.3`; `@purrception/lang-ts` `0.2.0`; `@purrtrait/code-renderer` `0.0.11` and `@purrtrait/jsdoc-renderer` `0.0.2` unchanged.
- **Step 5 — Fetched meta entity counts (fetch-meta evidence):**

```text
Fetched @art-md/primitives@0.0.11: 9 entities from https://cdn.jsdelivr.net/npm/@art-md/primitives@0.0.11/dist/meta.json
Fetched @art-md/constructs@0.0.12: 9 entities from https://cdn.jsdelivr.net/npm/@art-md/constructs@0.0.12/dist/meta.json
Fetched @art-md/parser@0.0.11: 4 entities from https://cdn.jsdelivr.net/npm/@art-md/parser@0.0.11/dist/meta.json
Fetched @art-md/serializer@0.0.9: 3 entities from https://cdn.jsdelivr.net/npm/@art-md/serializer@0.0.9/dist/meta.json
Fetched @art-md/codec@0.0.8: 1 entities from https://cdn.jsdelivr.net/npm/@art-md/codec@0.0.8/dist/meta.json
Merged 26 entities into .../apps/art-md-web/data/meta.json (175275 bytes)
```

- **Step 5 — Node assertion script output:**

```text
{"total":26,"byPkg":{"@art-md/primitives":9,"@art-md/constructs":9,"@art-md/parser":4,"@art-md/serializer":3,"@art-md/codec":1}}
fetched meta assertions: OK
```

- **Verification results (all passed):**
  - `npm run lint:fix` — fixed `_guide.md` table formatting.
  - `npm run lint` — All matched files use Prettier code style.
  - `npm run build` — 40 page(s) built; completed.
  - `npm run ci` (repo root) — `ci:root` prettier check + turbo `apps-art-md-web:ci` (build/lint/test) passed, 1 task successful.
  - `npm run peer:check` — passed with no findings.
- **Known non-failing build log notice:** `Could not resolve link for "@art-md/constructs:serializer"` — pre-existing, documented as a follow-up in the plan; build completes successfully.

#### Files changed

- `apps/art-md-web/meta-docs.config.mts` — `@art-md/primitives` `0.0.10` → `0.0.11`; `@art-md/constructs` `0.0.11` → `0.0.12`; `@art-md/parser` `0.0.10` → `0.0.11`; `serializer` `0.0.9` and `codec` `0.0.8` unchanged.
- `apps/art-md-web/package.json` — exact pins bumped: `@noodlestan/astro-docs` `0.0.1` → `0.0.2`; `@noodlestan/purrfiles-entities` `0.0.2` → `0.0.3`; `@purrception/lang-ts` `0.1.1` → `0.2.0`; `@purrtrait/astro-components` `0.0.1` → `0.0.2`; `@purrtrait/lang-ts` `0.0.12` → `0.0.13`. Unchanged: `@art-md/codec` `0.0.8`, `@noodlestan/astro-components` `0.1.2`, `@purrtrait/code-renderer` `0.0.11`, `@purrtrait/jsdoc-renderer` `0.0.2`.
- `apps/art-md-web/_guide.md` — Documentation Rendering dependency table updated with the installed versions and a new `@noodlestan/astro-docs` `0.0.2` row listing `DocsBreadcrumbs`, `EntitiesSection`, `EntitySummary`, `FunctionsSection`, `TypesSection`, `ConstantsSection`.
- `package-lock.json` — lockfile synced by `npm install` (5 packages updated).

## Blockers (if any)

None.

## Feedback

Not requested.
