# Parking Lot: Art MD Website

WIP tracker, structured like the session parking lot: **ACTIONABLE** (in progress now), **pending** (waiting), **BLOCKER** (blocking work), **FOLLOW-UPS** (not in scope).

## ACTIONABLE

- **Publish both `primitives` `context` modules (correctness before Docs Sidebar)** — fix extractor `module` naming in `@noodlestan/purrfiles-extract` with qualified names (e.g. `parser/context` vs `serializer/context`) so the first-per-`package/type/name` dedupe in `apps/art-md-web/src/content.config.ts` (`readMeta`) no longer drops an entity. Today `/docs/api/art-md/primitives/context/` renders only `ParseContext`; `SerializeContext` is silently dropped. Hoisted 2026-12-31 from Plan: Non-Module Entities (the dedupe is a documented stopgap, not accepted). Route-shape consequences to settle when actioned: qualified names contain `/`, which the single-segment `[mod]` route and `moduleHref` must encode or join differently.

## PENDING

- ON HOLD: Resume the three-layer Art MD docs audit after the user's next refactor; the meta cache move (`apps/art-md-web/src/data/` → `apps/art-md-web/data/`) is now verified.
- Sequenced after the audit **and** the interface-JSDoc capture fix, before Docs Sidebar: apply the No-Interface convention (`$CONVENTIONS/packages/typescript/art/src/types.md`) in art-md where possible, republish, and regenerate docs — full item in `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, top).

## BLOCKERS

- None current.

## FOLLOW-UPS

- Fix `@purrception/lang-ts-extract`: interface JSDoc not extracted — evidence: art-md primitives has 5 `interface` symbols with source JSDoc but no `description` in `dist/meta.json` (type/function declarations extract fine). Code path: `purrfiles-extract/src/entities/Module/private/entityExtractor.ts` → `program.extractTypes()` → `checkouts/purrception/cli/lang-ts-extract/src/program-node/extractTypeFromDeclaration.ts` / `helpers/extractInterfaceDeclaration.ts`. → destined for the purrception backlog. **Diagnosed 2026-12-31:** single drop point — `extractTypeFromDeclaration.ts` extracts JSDoc (`description`/`templateTags`/`tags`) for both kinds but the interface branch early-returns `extractInterfaceDeclaration(...)` without it, and that helper builds `node:{generic,heritage,members}` only. The model already allows it (`InterfaceTypeNode = JsDocData & {...}` in `@purrception/lang-ts`), and `purrfiles-extract` passes declarations through generically (`indexDeclaredSymbols`), so the fix is plumbing-only. No test coverage exists in `lang-ts-extract` today.
- @art-md lock residue: 2 nested `node_modules/@art-md/*` copies remain (`cli/bin`, `tests/codec`) — out of Plan: Author Art MD Docs scope, see its Feedback; re-pin when those packages release.
- Deploy the Art MD Website — deferred follow-up (also tracked in `milestone-art-md-hello-world` Follow Ups).
