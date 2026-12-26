# Glossary — plain words first

## Modding brain terms
- **Game pack** — the fetched folder for one game: sources, toolchain,
  templates, example mods, distribution rules, feasibility verdict.
- **Fetch** — researching a new game into a pack before building anything.
- **Verdict** — green (build now), yellow (possible, named caveats),
  red (forbidden/dead/disproportionate — say no early).

## YOMI terms

- **State** — one action the character is currently doing (Wait, Dash, a move).
- **Startup / active / recovery** — frames before a move can hit, frames it
  can hit, frames after where you are vulnerable.
- **IASA** — "interruptible as soon as": the frame a move may be cancelled
  into the next action.
- **Hitbox / hurtbox / throw box** — area that hits / area that can be hit /
  area that grabs. Art and boxes must agree.
- **DI** — directional influence: defender steering knockback.
- **Burst** — escape resource to break out of pressure/combos.
- **Super** — meter for big moves and cancels.
- **Forecast / ghost** — prediction preview of chosen moves; everything
  must simulate correctly inside it.
- **Deterministic** — same inputs, same result, every time. Required for
  forecast and online play.
- **Stance** — a character mode with its own allowed moves; YOMI states can
  require or change stance natively.
- **Feint** — cancelling a move's startup into something else to bait a reaction.
- **Codex** — in-game character info pages (moveset, stances, hitboxes, stats).
- **Decompile** — recovering an editable Godot project from our own game copy.
- **Brain** — Thomas's reusable knowledge-base repo pattern: rules, pipeline,
  templates, decisions, so the next project starts ahead.
