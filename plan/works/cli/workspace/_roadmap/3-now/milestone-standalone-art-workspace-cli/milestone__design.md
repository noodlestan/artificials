# Design: Standalone Art Workspace Cli

**Milestone:** `standalone-art-workspace-cli`

## Intent

`@art-works/workspace-cli` currently assumes a Noodlestan-shaped workspace: a config root with `checkouts/`, `_records/repositories/*.art`, and checkout records under `_records/checkouts/`. Its first audience is the Noodlestan ecosystem. The intent of this milestone is to make the CLI usable by anyone with several local git repositories — starting from a global install or `npx`, with no config file and no prescribed layout — and to let each user opt into the richer workspace features gradually.

## Consumer Adoption Process (not a planning phase)

1. **Ad-hoc start:** run `art-workspace-cli` against arbitrary local git directories; `repos discover <path>` finds `.git` repositories, reads an optional `repository.art` when present, and synthesizes minimal repository records in a global-install records directory.
2. **Daily use:** run `sanity`, `pull`, `push`, `sync`, `branch` against discovered repositories without maintaining a workspace manifest.
3. **Gradual opt-in:** as a user wants cloning across repos, checkout records, or package graphs, they add config (`init`) and opt into workspace features. No forced migration: standalone records and workspace records coexist.

## Design Principles

- **No required layout:** no `checkouts/`, no `_records/repositories/`, no `.art-workspace.mts` to start.
- **Records optional on input, minimal on output:** an existing `repository.art` enriches discovery; absent records do not block it. Synthesized records carry minimal fields.
- **One store boundary:** make the records store configurable (global-install directory for ad-hoc use, workspace `_records/` for workspace mode) without duplicating command logic.
- **Backwards-compatible workspace mode:** all existing Noodlestan workspace semantics (`checkouts.path`, `data.store`, `data.checkoutRecordsPath`, `artDependencies`) keep working unchanged.
- **Command coherence:** `repos` manages repositories, `checkouts` manages checkout records/clones, `checkout` groups checkout-scoped operations; flat aliases decided per command to ease adoption.

## Why There Is No "Gradual Opt-In" Phase

Gradual opt-in describes how consumers adopt features over time, not a body of implementation work. Phase 1 delivers the standalone foundation and Phase 2 delivers the coherent command surface; the ability to opt in progressively is a property of that design, not a separate deliverable.
