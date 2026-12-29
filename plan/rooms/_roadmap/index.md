# Roadmap: Art Rooms

**Scope:** Free-form roadmap for the Art Rooms project: scope and ideas identified but not required for the MVP. Not absolute decisions; too early to structure as milestones.

## Current Horizon

- **Rooms PoC MVP** — `send envelope` and `list identities` over one opencode server. Tracked by Milestone: Rooms PoC at `_roadmap/3-now/milestone-rooms-poc/milestone.md`.

## Ideas

- **Multi-manager adapters** — support other agent managers behind the same tool contract; only opencode is required now.
- **Persistent daemon CLI** — only if caching, envelope history, activity tracking, or non-opencode backends justify it.
- **Identity registry file** — `list`/`reset`/`purge` commands if the server cannot carry identity; includes activity status filtering and purge of stale identities.
- **Envelope history** — persist envelopes beyond stdout logging.
- **Distinct exit codes** per error code.
- **Automatic propagation** — append the propagating instructions when missing; currently the sender carries them in the content.
- **Model negotiation** — choose variant/effort defaults per agent mode.
- **Report-to routing** — helper to compose a reply envelope addressed to `report-to`.
