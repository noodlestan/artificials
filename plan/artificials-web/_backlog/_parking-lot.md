# Parking Lot: Art MD Website

WIP tracker, structured like the session parking lot: **ACTIONABLE** (in progress now), **pending** (waiting), **BLOCKER** (blocking work), **FOLLOW-UPS** (not in scope).

## ACTIONABLE

- None.

## PENDING

- ON HOLD: Resume the three-layer Art MD docs audit after the user's next refactor; the meta cache move (`apps/art-md-web/src/data/` → `apps/art-md-web/data/`) is now verified.

## BLOCKERS

- None current.

## FOLLOW-UPS

- Fix `@purrception/lang-ts-extract`: interface JSDoc not extracted — evidence: art-md primitives has 5 `interface` symbols with source JSDoc but no `description` in `dist/meta.json` (type/function declarations extract fine). Code path: `purrfiles-extract/src/entities/Module/private/entityExtractor.ts` → `program.extractTypes()` → `checkouts/purrception/cli/lang-ts-extract/src/program-node/extractTypeFromDeclaration.ts` / `helpers/extractInterfaceDeclaration.ts`. → destined for the purrception backlog.
- @art-md lock residue: 2 nested `node_modules/@art-md/*` copies remain (`cli/bin`, `tests/codec`) — out of Plan: Author Art MD Docs scope, see its Feedback; re-pin when those packages release.
