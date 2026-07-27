# PZActionQueue — Scope

## What this is

A Project Zomboid mod that gives the player visibility and control over their
character's **queued actions** — the list of things a character is lined up
to do (e.g. "walk here, then chop this tree, then read this book"). Right
now the base game queues these actions internally but gives the player very
little way to see or manage that queue directly.

- **Target build:** Project Zomboid Build 42 (unstable/current).
- **Distribution:** Public GitHub repo now, Steam Workshop later (not yet
  set up).
- **Audience for this doc:** Written in plain English on purpose — this is
  the author's first PZ mod, so this doc avoids assuming prior modding
  knowledge. Technical terms are explained inline or pushed to
  `docs/ARCHITECTURE.md` instead.

## Features (in scope)

1. **View the queue** — show the player's currently queued actions in an
   on-screen panel, in order, updated live as the queue changes.
2. **Cancel a queued action** — remove a single queued action without
   necessarily cancelling the whole queue.
3. **Add a new action to the queue** — let the player queue up a new action
   from the panel itself, not just through the normal in-world interaction.
4. **Reorder the queue** — let the player change the order of already-queued
   actions (e.g. drag an item up or down the list).

## UI approach

A **new standalone panel** (its own on-screen window), rather than hooking
into an existing PZ panel. This gives the most control over layout for
reordering (drag-and-drop) and per-item cancel buttons, at the cost of a bit
more UI code to write from scratch.

## Explicitly out of scope (for now)

These aren't ruled out forever, just not part of the first working version.
We'll revisit once the core 4 features work:

- Multiplayer/server sync of the queue panel (single-player first).
- Steam Workshop packaging/publishing.
- Compatibility shims for other mods that also touch the action queue.
- Keybind customization / controller support.

## Open technical questions

To be resolved during architecture design (tracked in
`docs/ARCHITECTURE.md`), not blocking this scope doc:

- How Build 42 exposes a character's timed-action queue for reading, and
  whether the base game's queue object supports safe reordering, or whether
  we need to manage our own shadow queue and re-drive the real one.
- Whether "add a new action" needs per-action-type logic (chopping vs.
  reading vs. crafting all queue differently) or whether there's a common
  path we can reuse.

## Decision log

| Date | Decision | Notes |
|---|---|---|
| 2026-07-26 | Target Build 42 | Chosen over B41 as the actively developed branch. |
| 2026-07-26 | Standalone panel UI | Chosen over extending an existing PZ panel, for reordering/cancel control. |
