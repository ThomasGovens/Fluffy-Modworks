# AGENTS.md — Fluffy Modworks brain rules

Read `BRAIN.md` first, then the game pack you are working in.
No pack for the game yet? Run `docs/FETCH-A-GAME-PACK.md` before building.

## Hard rules
- **Fetch before building.** A new game gets a researched game pack with a
  feasibility verdict before anyone promises a mod. "Mods exist for it"
  is not a verdict; toolchain, version, and distribution must check out.
- **Prototype before polish.** The smallest playable version first;
  art and cinematics never block a gameplay question.
- **Respect the game's rules.** Official mod support, ToS, and anti-cheat
  boundaries are part of the pack. No cheats, no bypassing protections,
  no mods that get Thomas's account banned. If a game forbids it, verdict is no.
- **Original assets ship; references don't.** No ripped sprites/audio,
  no shipped reference images, no decompiled game code in the repo.
- **Verify in the real game.** Done means tested in-game on the current
  version, not "looks right in the editor."
- **Label proposal vs agreed vs running.** Ideas are proposals until
  Thomas locks them in `decisions.md`.
- **Public repo hygiene.** This repo is public. Requests, pricing,
  client/business notes, and personal details never get committed here.
- **Coding split:** Aether owns research, design, organizing, and handoffs;
  Gemini/Antigravity handles coding unless Thomas explicitly says do both.
- **Reusable lessons graduate.** Anything learned that applies beyond one
  mod moves up to the pack or the brain, the same day it is learned.

## Working style
- Brief, concrete, bullets. Plain words first; define jargon in `glossary.md`.
- Every playtest gets a log entry, even a bad one.
- When a source disagrees with the current game version, trust the game
  and note the discrepancy in the pack's `SOURCES.md`.
