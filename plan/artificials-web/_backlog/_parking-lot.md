# Parking Lot: Art MD Website

WIP tracker, structured like the session parking lot: **ACTIONABLE** (in progress now), **pending** (waiting), **BLOCKER** (blocking work), **FOLLOW-UPS** (not in scope).

## ACTIONABLE

- None.

## PENDING

- Sequenced next, before Docs Sidebar: apply the No-Interface convention (`$CONVENTIONS/packages/typescript/art/src/types.md`) in art-md where possible, republish, and regenerate docs — audit and the Extraction Corrections programme are DONE (2027-01-01, production live); full item in `$ART_MD_PLANNING/_backlog/_parking-lot.md` (PENDING, top).

## BLOCKERS

- None current.

## FOLLOW-UPS

- D3 contract types still unextracted: `constructs/src/constructs/types.ts` (`Construct`, `ConstructParserFactory`, `ConstructSerializerFactory`, block/inline maps) is captured by no entity — the `package` constants slot shipped registries only; contract-type package-index sections await a purrfiles package-types extraction follow-up `[purrfiles]`. (Audit correction 6 second half, 2027-01-01.)
- Constant types render `unknown` for two constructs registries (user-spotted 2027-01-01 on the constructs package page): `FACTORIES` (unannotated array-of-objects literal, renders `array<unknown>`) and `DEFAULT_CONSTRUCT_PARSER` (identifier initializer, renders `unknown`) in `$ART_MD/libs/constructs/src/constants.ts`; the two annotated registries resolve correctly. Improve inference in `@purrception/lang-ts-extract` (follow identifier references to their declared types; checker-based element inference for array literals) `[purrception]` — captured per user, deferred behind the docs roadmap.
- @art-md lock residue: 2 nested `node_modules/@art-md/*` copies remain (`cli/bin`, `tests/codec`) — out of Plan: Author Art MD Docs scope, see its Feedback; re-pin when those packages release.
