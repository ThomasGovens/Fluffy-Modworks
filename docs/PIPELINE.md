# Universal mod pipeline

Same path for every game; the game pack supplies the specifics.
Each stage has a check; do not skip ahead because a later stage is more fun.

1. **Fetch the game pack** (`docs/FETCH-A-GAME-PACK.md`)
   Check: green/yellow verdict with named caveats.
2. **Design brief** (one folder per mod inside the pack)
   What it is, why it is fun/useful, scope of v1, open decisions.
   Check: one sentence explains the point of the mod.
3. **Setup** (once per game version)
   Toolchain installed, template/example mod running unmodified.
   Check: an existing mod or template loads in the current game version.
4. **Smallest playable version**
   Placeholder art, core behavior only.
   Check: it loads and does the one thing in-game.
5. **Signature feature**
   The mechanic/content that makes this mod itself. Playtest log required.
   Check: fun/useful with placeholders, or we stop and rethink.
6. **Full content**
   Remaining moves/items/levels, effects, sounds, UI text.
   Check: every piece has a counter/limit and a readable tell where relevant.
7. **Art pass**
   Style test small first; automated export where possible
   (Aseprite Lua/CLI for pixel art, see `docs/ASEPRITE.md`).
   Check: readable at game size; art matches gameplay data.
8. **Balance and compatibility**
   Vs vanilla content, other popular mods, current-version retest,
   online/version rules from the pack.
9. **Polish and release decision**
   Description page, screenshots, credits. Private test first;
   public release only on Thomas's say-so.
