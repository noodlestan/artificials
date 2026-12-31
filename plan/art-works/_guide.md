# Guide: Art Works Planning

> Host and manage the Art Works planning artefacts.

Planning package for the Art Works project, mirroring the implementation structure: root planning at `plan/art-works/`, package planning at `plan/art-works/cli/workspace/` when a package needs its own roadmap or backlog.

## Recommended Reading

Agents SHOULD scan these files for relevant clarifications when faced with ambiguity or omissions that may result from missing definitions.

- `_guide.md` — this file.
- `_records/project.art` — the project record.

## Package Layout

```
_records/          — Project records.
_backlog/          — Art Works plans and work items.
_roadmap/          — Art Works milestones.
cli/workspace/     — Art Workspace Cli planning trees (`_backlog/`, `_roadmap/`).
```

## Roadmapping

This project uses Workflow: Roadmapping and maintains one roadmap at `_roadmap/` with subdirectories such as `/3-now` and `/4-next`, plus one per package under `cli/workspace/_roadmap/`.

## Planning Work

This project uses Workflow: Planning Work with one backlog per package, maintaining one backlog at `_backlog/` with subdirectories such as `/4-next` and `/6-plan`, plus one per package under `cli/workspace/_backlog/`.
