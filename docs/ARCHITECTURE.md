# PZActionQueue — Architecture & Decision Log

Status: project inception — no mod code written yet. This file will grow as
we design and build each feature. See `PZActionQueue_SCOPE.md` for what
we're building and why.

## Repo layout

```
PZActionQueue/
  AGENTS.md                  Claude Code operating instructions for this repo
  PZActionQueue_SCOPE.md     Feature scope, written in plain English
  VERSION                    Current semver of the mod
  docs/
    ARCHITECTURE.md          This file
  mods/
    PZActionQueue/
      mod.info                PZ mod metadata (name, id, min game version)
      media/
        lua/
          client/              Mod's Lua code (client-side UI + queue logic)
```

`mods/PZActionQueue/` is the actual mod folder as Project Zomboid expects to
load it — this is what eventually gets pointed at from the game's `mods/`
folder (or packaged for Workshop).

## Design decisions

| Date | Decision | Why |
|---|---|---|
| 2026-07-26 | Target Build 42 | Actively developed branch; see scope doc. |
| 2026-07-26 | Standalone UI panel, not an extension of an existing PZ panel | Full control over per-item cancel buttons and drag-to-reorder. |

## Open questions / research needed

- How B42's timed-action queue (the game's internal list of what a
  character is about to do) can be read from Lua, and whether it can be
  safely reordered directly or needs to be rebuilt from a shadow list we
  manage ourselves.
- What "add a new action" needs to look like per action type.

(Tracked in more detail in `PZActionQueue_SCOPE.md` — Open technical
questions.)

## Standards deviations

None yet.
