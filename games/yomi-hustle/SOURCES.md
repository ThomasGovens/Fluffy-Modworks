# Sources — what to trust for what

Checked 2026-12-25. Both doc sites are works in progress; field names and
setup steps are reliable, prose coverage is patchy. Trust the current game
over any doc when they disagree, and log the discrepancy here.

## HustleDocs — https://www.hustledocs.com/#/
Character-building entry point.
- Getting Started: https://www.hustledocs.com/#/getting_started
  Nuion's 9-part No Code Tutorial Series: Setup, Base Character,
  Frame Cleanup, Spriting Software, Creating Sprites, Adding Animations,
  Normal Attack, Projectiles, Export.
- CharacterState: https://www.hustledocs.com/#/class_ref/CharacterState
  IASA/interrupt rules, feints, air data, stance fields
  (`allowed_stances_string`, `change_stance_to`), super data.
- Fighter (BaseChar.gd): https://www.hustledocs.com/#/class_ref/Fighter
  Movement, air options, DI modifiers, feints, portraits, extra colors.
- HitboxData: https://www.hustledocs.com/#/class_ref/HitboxData
- Character Codex: https://www.hustledocs.com/#/codex_mod/how_to_use
  and https://www.hustledocs.com/#/codex_mod/examples
  In-game moveset/stance/hitbox/stats pages, achievements, options.

## YOMI docs (readthedocs) — https://yomi-docs.readthedocs.io/en/stable/
Beta/unfinished. Use for environment setup and class reference;
its custom-character tutorial is still a placeholder.
- Getting Started: https://yomi-docs.readthedocs.io/en/stable/tutorials/start.html
- Class Reference: https://yomi-docs.readthedocs.io/en/stable/class_ref/index.html

## Tools and examples
- YH Mod Assistant (Godot 3.5 plugin, character template + export):
  https://godotassetlibrary.com/asset/BcRiZ6/yh-mod-assistant
- Sprite data / overwrite folder layout (numbered PNG frames per state):
  https://github.com/lucastucious/yomihustle-spritedata
- Character Codex library mod: https://github.com/TriMay/YomiHustleCharCodex
- Mod build tool (dev/release zips, Workshop upload):
  https://github.com/dustinlacewell/bustle
- Community: modding Discord and r/yomimodding (links on readthedocs
  Community page). Ask there when docs and game disagree.

## Aseprite
- Lua API / extensions: https://aseprite.org/api/plugin
- API repo: https://github.com/aseprite/api
