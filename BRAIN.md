# BRAIN — Fluffy Modworks

## What this is
A general modding brain. Each game gets a **game pack** under `games/`:
sources, toolchain, templates, example mods, distribution rules, and a
feasibility verdict, fetched by the system before building starts
(see `docs/FETCH-A-GAME-PACK.md`). Mods live inside their game pack.
This repo is public: game packs, mods, and the system only.
Private operations live outside it and are never committed here.

## Game packs
| Game | Pack | Status | First mod |
|---|---|---|---|
| Your Only Move Is HUSTLE | `games/yomi-hustle/` | Pack v0 fetched 2026-12-25; Part 1 setup done same day | Rimuru Tempest (design) |

## Current state (2026-12-25)
- Brain generalized from a YOMI-only folder the same day it was created,
  at Thomas's direction: modding in general, games we play first.
- Rimuru v0 proposal (not locked): human-main with slime states,
  Predator/Absorb → Analysis → Great Sage loop.
- YOMI Part 1 setup DONE 2026-12-25: decompiled, DLLs placed, backup made,
  project opens in GodotSteam 3.5.1. Next: Part 2 base character/template
  selectable in-game, then Rimuru core states.
- Repo: ThomasGovens/Fluffy-Modworks (public), seeded 2026-12-25.
  Private intake/business side stays local for now.

## Map
- `_config/` — universal guardrails
- `docs/` — fetch protocol, universal pipeline, Aseprite
- `games/<game>/` — one pack per game: README, SOURCES, TOOLCHAIN,
  templates, and one folder per mod/character
- `templates/` — game-pack and playtest starters
- `decisions.md`, `glossary.md`
