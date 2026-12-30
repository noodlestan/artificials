# Guide: Art MD Planning

> Host and manage the Art MD planning artefacts.

Planning package for the Art MD project, mirroring the implementation structure: root planning at `plan/md/`, component planning at `plan/md/{path}` when a component needs its own roadmap or backlog.

## Recommended Reading

Agents SHOULD scan these files for relevant clarifications when faced with ambiguity or omissions that may result from missing definitions.

- `_guide.md` — this file.
- `_records/project.art` — the project record.

## Package Layout

```
_records/  — Project records.
_backlog/  — Art MD plans and work items.
_roadmap/  — Art MD milestones.
```

## Roadmapping

This project uses Workflow: Roadmapping and maintains one roadmap at `_roadmap/` with subdirectories such as `/3-now` and `/4-next`.

## Planning Work

This project uses Workflow: Planning Work with one backlog per package, maintaining one backlog at `_backlog/` with subdirectories such as `/4-next` and `/6-plan`.
