# Fluffy Modworks — general modding brain

Thomas's reusable, public brain for making mods for any game we play.
Private operations (requests, business) live outside this repo.

The system: for each game, the brain **fetches and files a game pack** —
how mods are made for that game, the toolchain, templates, example mods,
distribution rules, and a feasibility verdict — then every mod for that
game reuses the pack instead of starting from zero.

Start here:
- `BRAIN.md` — map, game packs, current state
- `AGENTS.md` — hard rules for any agent working in here
- `docs/FETCH-A-GAME-PACK.md` — how the system researches a new game
- `docs/PIPELINE.md` — the universal mod pipeline
- `games/yomi-hustle/` — game pack #1; first mod: Rimuru Tempest

Toolchain confirmed 2026-12-25: YOMI and Aseprite are both Steam installs
on Thomas's PC.
