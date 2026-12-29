# Guide: Artificials Web Planning

> Host and manage the Artificials Web planning artefacts.

Planning package for the Artificials Web project, mirroring the implementation structure: root planning at `plan/artificials-web/`, component planning at `plan/artificials-web/{path}` when a component needs its own roadmap or backlog (example: `plan/artificials-web/apps/art-md-web`).

## Recommended Reading

Agents SHOULD scan these files for relevant clarifications when faced with ambiguity or omissions that may result from missing definitions.

- `_guide.md` — this file.
- `_records/project.art` — the project record.

## Package Layout

```
_records/  — Project records.
_backlog/  — Artificials Web plans and work items.
_roadmap/  — Artificials Web milestones.
```

## Roadmapping

This project uses Workflow: Roadmapping and maintains one roadmap at `_roadmap/` with subdirectories such as `/3-now` and `/4-next`.

## Planning Work

This project uses Workflow: Planning Work and maintains one backlog at `_backlog/` with subdirectories such as `/4-next` and `/6-plan`.
