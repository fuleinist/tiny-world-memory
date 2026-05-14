# tiny-world-memory

> Agent memory as a navigable 3D world.

## Concept

Each session, concept, or task becomes a tile on a shared world map. Long-running tasks grow terrain features. This gives both agents and humans a spatial way to navigate context over long conversations.

## How it works

- **Tiles = memory entries** â€” each cell holds a concept, fact, or session summary
- **Terrain encodes state** â€” flat grass = stable, raised = active, water = blocked/forgotten, lava = bug/conflict
- **Agents write to the world** â€” OpenClaw, Claude Code, Cursor, HermÃ¨s maintain their own territory or share one
- **Human navigates** â€” explore the world to recall context, understand relationships, spot gaps

## Tech stack

- [tiny-world-builder](https://github.com/jasonkneen/tiny-world-builder) as the renderer
- Agent tool SDK: [tiny-world-builder-agentkit](https://github.com/fuleinist/tiny-world-builder-agentkit)
- Storage: browser localStorage + optional JSON export/import

## Status

Early ideation â€” see [tiny-world-builder-agentkit](https://github.com/fuleinist/tiny-world-builder-agentkit) for the underlying SDK.