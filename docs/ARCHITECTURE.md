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
      42/                      Build 42-specific mod content (see note below)
        mod.info                 PZ mod metadata (name, id, description)
        media/
          lua/
            client/                Mod's Lua code (client-side UI + queue logic)
      common/                  Empty. Required by Build 42's mod loader (see below).
```

`mods/PZActionQueue/` is the actual mod folder as Project Zomboid expects to
load it — this is what eventually gets pointed at from the game's `mods/`
folder (or packaged for Workshop).

No `poster.png` yet — `mod.info` intentionally omits the `poster=` line
until we have real thumbnail artwork, rather than pointing at a file that
doesn't exist yet.

### Build 42's `42/` + `common/` requirement

Discovered 2026-07-26 while testing a throwaway debug mod: Build 42 changed
how it looks for **local** (non-Workshop) mods. A mod folder can no longer
just contain `mod.info`/`media/` directly — the game silently ignores it
(no error, no log line, it just never appears in the Mods menu). Instead,
build-42-specific content has to live one level deeper, inside a `42/`
subfolder, alongside an empty `common/` subfolder (presumably reserved for
content shared across future PZ builds). This is not yet documented clearly
on the PZ wiki as of this writing; confirmed via community reports (Steam
Community guide "How To Update Your Mod for Build 42", and The Indie Stone
forums thread "(local) Mods not visible in Build 42") and verified
empirically against our own test mod. Bundled/official mods like
`examplemod` are seemingly loaded through a separate, hardcoded path and
don't follow this rule — so they aren't a reliable structure reference for
our own mod.

## Design decisions

| Date | Decision | Why |
|---|---|---|
| 2026-07-26 | Target Build 42 | Actively developed branch; see scope doc. |
| 2026-07-26 | Standalone UI panel, not an extension of an existing PZ panel | Full control over per-item cancel buttons and drag-to-reorder. |
| 2026-07-26 | Mod content lives under `mods/PZActionQueue/42/`, with an empty `mods/PZActionQueue/common/` alongside it | Required for Build 42 to discover a local (non-Workshop) mod at all; see note above. |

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
