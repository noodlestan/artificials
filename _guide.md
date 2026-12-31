# Guide: Artificials

> Host and manage the Artificials roadmap and planning artefacts.

Monorepo containing the Artificials coordination roadmap, planning packages under `plan/`, and shared tooling and content.

Umbrella project; Coordinates other projects with Workflow: Roadmapping from one project-wide roadmap. Planning for each project is maintained in its planning package under `plan/` (example: `plan/rooms/`), each with its own backlog.

## Recommended Reading

Agents SHOULD scan these files for relevant clarifications when faced with ambiguity or omissions that may result from missing definitions.

- `_guide.md` — this file: system overview, layout, setup, verification.

## Repository Layout

```
_guide.md           — this file
_records/           — project, repository, license, dependencies, scaffolders, and scripts records
plan/rooms/             — Art Rooms planning package (roadmap, backlog)
plan/artificials-web/   — Artificials Web planning package (roadmap, backlog)
plan/md/                — Art MD planning package (roadmap, backlog)
plan/js/                — Art JS planning package (roadmap, backlog)
plan/art-works/         — Art Works planning package (roadmap, backlog)
```

## Projects

| Project         | Guide                            |
| --------------- | -------------------------------- |
| Art Rooms       | `plan/rooms/_guide.md`           |
| Artificials Web | `plan/artificials-web/_guide.md` |
| Art MD          | `plan/md/_guide.md`              |
| Art JS          | `plan/js/_guide.md`              |
| Art Works       | `plan/art-works/_guide.md`       |

## Records Management

Records are co-located with the resources they describe in `_records/` directories:

- **Project:** `_records/project.art`
- **Repository:** `_records/repository.art`
- **License:** `_records/license.art`

## Conventions

This repository follows strict conventions.

Read the installed convention indexes listed below and follow them when planning and executing work.

The following conventions apply to all packages in this repository:

- `./node_modules/@noodlestan/conventions-project-package/art/index.md` — Project Package conventions.
- `./node_modules/@noodlestan/conventions-project-repository/art/index.md` — Project Repository conventions.
- `./node_modules/@noodlestan/conventions-repository/art/index.md` — Repository conventions.
- `./node_modules/@noodlestan/conventions-npm-manifest/art/index.md` — NPM Manifest conventions.
- `./node_modules/@noodlestan/conventions-package/art/index.md` — Package conventions.
- `./node_modules/@noodlestan/conventions-knowledge/art/index.md` — Knowledge conventions.

In case of ambiguity or conflict applying conventions, follow links from the convention indexes to extended convention files and read the examples there for what to follow and what to avoid.

## Workflows

### Roadmapping

This repository maintains one repository level roadmap:

- The roadmap lives at `_roadmap/` with subdirectories such as `/3-now` and `/4-next/`.
- The short-term roadmapping focus is captured in `_roadmap/_parking-lot.md`.

### Planning Work

This repository has no repository level backlog. Each planning package under `plan/<project>/` maintains its own backlog at `plan/<project>/_backlog/`. Projects not yet migrated keep their backlogs in their own repositories.

## Operating Instructions

### Operating Instructions: Setting Up

**Instructions:**

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Operating Instructions: Verifying Completion

**Instructions:**

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci # lint, test and build
npm run peer:check # enforces Noodlestan commons conventions
```
