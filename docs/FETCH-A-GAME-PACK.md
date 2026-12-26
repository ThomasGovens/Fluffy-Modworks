# Fetch a game pack

How the system learns a new game before anyone builds for it.
Input: a game name.
Output: `games/<game>/` with the files below and a verdict Thomas can act on.

## Research checklist
1. **Mod support reality** — official tools/SDK/Workshop/mod.io, or
   community loader? Current game version and update cadence?
   Do updates break mods? Is there a maintained template/example mod?
2. **Toolchain** — engine and exact version, editor, decompiler or SDK,
   language, asset formats, where Thomas's copy lives (Steam etc.).
3. **How a mod is structured** — folders, manifest/metadata, entry points,
   state/content types the game exposes (characters, stages, items, UI...).
4. **Example mods to study** — open-source or inspectable, recently updated,
   closest to what we want to build. Note licenses before reusing anything.
5. **Distribution** — Workshop/mod.io/Nexus/manual zip; version-matching
   rules online; review/approval steps; monetization rules if any.
6. **Rules and risks** — ToS, anti-cheat, account-ban risk, IP limits on
   fan characters, paid-mod policy. A hard no here ends the fetch.
7. **Art/audio pipeline** — sprite/model formats, sizes, pivot/origin rules,
   sound formats; what Aseprite or other owned tools can automate.

## Pack files to write
- `games/<game>/README.md` — pack front door: verdict, status, mod list
- `games/<game>/SOURCES.md` — every source, what it is trusted for,
  date checked, known gaps/discrepancies
- `games/<game>/TOOLCHAIN.md` — exact versions and setup steps
- `games/<game>/templates/` — starters copied from example mods/templates
- One folder per mod, each with its own brief and playtest logs

## Feasibility verdict (required, plain words)
- **Green** — supported path, maintained examples, we can build now.
- **Yellow** — possible with caveats: name them (fragile toolchain,
  version churn, manual distribution, heavy art lift).
- **Red** — forbidden, anti-cheat risk, dead toolchain, or effort wildly
  out of proportion. Say no early and say why.

## Freshness rule
A pack older than the game's last major update is stale. Re-fetch the
version-sensitive parts (toolchain, template, distribution) before
starting a new mod.
