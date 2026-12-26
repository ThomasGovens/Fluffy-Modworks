# Antigravity handoff — Slime Demon Lord prototype slice

RUN THIS IN A LOCAL ANTIGRAVITY SESSION ON THOMAS'S PC, with the
workspace open on `Desktop\Programs\yomi-decompiled\`. A remote
session only has the GitHub repo and cannot reach the decompiled
project, editor, real game, or mod log — do not run it remotely.
Model: Claude Opus 5.5 (High) while Anthropic double-usage runs.
Paste everything below the line.
Brain of record: github.com/ThomasGovens/Fluffy-Modworks
(spec: games/yomi-hustle/characters/rimuru/PROTOTYPE-SPEC.md).

---

You are building a prototype slice for a Your Only Move Is HUSTLE
(YOMI Hustle) mod character, "Slime Demon Lord", on this PC.

## Where things are

- Decompiled game project (GodotSteam 3.5.1):
  `C:\Users\owner\OneDrive\Desktop\Programs\yomi-decompiled\`
  Backup exists (`yomi-decompiled - Copy`). Do not edit vanilla files
  outside the mod folder.
- Mod folder: `yomi-decompiled\slime_demon_lord\`
  - `modmain.gd`, `CharacterSelect.gd`, `_metadata`
  - `characters\Slime Demon Lord\` (scene instances
    `res://characters/BaseChar.tscn`, border portrait set,
    enable_extra_aesthetic_hitstop = true)
  - Empty `states\`, `sprites\`, `sounds\`, `projectiles\`,
    `ActionUiData\` folders ready for content.
- Editor: `C:\Users\owner\OneDrive\Desktop\Programs\yomi-godot\`
  (windows-351-editor-64bit.exe, steam_api64.dll beside it).
  YH Mod Assistant v2.1.3 plugin installed in addons\YHMA — use it
  to export. Do NOT use AssetLib v2.1.0 (native DLL broken).
- Export target (editor test): `yomi-godot\mods\slime_demon_lord.zip`
- Real game: `D:\SteamLibrary\steamapps\common\YourOnlyMoveIsHUSTLE\`
  mods folder there is the real test. Mod log:
  `C:\Users\owner\AppData\Roaming\YourOnlyMoveIsHUSTLE\logs\mod_load.log`
- Current state VERIFIED: character selectable, playable vs Ninja
  in real Steam game with full base-cast state set, orange stickman
  body. Button label in code is "Demon Slime"; roster button clips
  it to "Demon Slim" (truncation intentional, keep both as-is).

## Known traps (already paid for, don't re-pay)

1. Editor-run debugger pauses on gdzip native-library errors during
   mod load; gdunzip has a pure-GDScript fallback. Continue/F7 may
   be needed, focus matters. There is NO Break-on-Error setting in
   this Godot 3.5.1 build. Prefer verifying in the real Steam game.
2. Check every .gd file's line 1 before export — stray typed text
   once silently killed character registration.
3. `char_loader` in _metadata requires is fine as-is; game recognizes it.
4. Deterministic gameplay only: no randomness, integer state for
   resources, must simulate identically in forecast/ghost.
5. Programs folder is inside OneDrive — expect sync delays; if files
   lock, say so instead of forcing.

## Build this slice (spec summary; full spec in repo)

Goal: prove the loop is fun with boxes. Placeholder visuals only
(blue slime blob shapes / scale tricks on existing body). No final art.

1. **Melt** (spot dodge, ground): startup 3f shrink to slime,
   invulnerable 4–14 with LOW hurtbox profile, vulnerable reform
   15–24, IASA 25. Directional input = slide that way during invuln.
   Grabs must still connect. Beats strikes/projectiles.
2. **Reform Uppercut** (dodge-launcher branch): arms ONLY when an
   opponent hitbox whiffed over the blob during Melt invuln
   (successful-dodge flag). Gold/violet flash tell when armed.
   Attack input during Melt recovery (15–24) while armed: startup 6f,
   active 7–10 vertical launcher, recovery to 30, IASA on hit only.
   +1 Analysis on hit. No flag = no launcher.
3. **Predator** (command throw): startup 8f, active 9–11 throw box,
   whiff recovery to 34. On connect engulf/chew 30f/spit out,
   damage below vanilla throws, +2 Analysis, +super meter.
   Raw free; combo-cancel costs 1 meter (stub cancel if needed,
   raw first). No armor; loses to jump/dodge/strike startup.
4. **Analysis** resource: integer stacks 0–7, extra state variable.
   Sources: Predator +2, successful Melt +1, Uppercut hit +1.
   Losable: grabbed = −2. UI pips near health bar, gold/violet tint.
   Spend = bank-only stub this slice.

Implementation approach: study vanilla state scripts in the
decompiled project (Dodge, Grab/throw states, a launcher) and
HustleDocs class reference (hustledocs.com CharacterState/Fighter)
before writing. New states under
`slime_demon_lord\characters\Slime Demon Lord\states\`, wired into
the character scene StateMachine + action UI data so they appear
in the move menu. Keep every change inside `slime_demon_lord\`.

## Done checks (all in REAL Steam game, zip copied to its mods folder)

1. Melt dodges Ninja strike; grab still catches blob.
2. Launcher does nothing without successful dodge; arms with
   gold/violet tell after whiff over blob.
3. Launcher launches; whiffed launcher punishable.
4. Predator connects raw, spits out, Analysis +2 in UI.
5. Analysis stacks match in forecast scrub at every frame.
6. Full match vs Ninja completes; mod_load.log clean.
7. Report back: what you built, files changed, check results with
   evidence (screenshots/log lines), numbers you tuned and why,
   anything blocked. Do not claim done from editor run alone.

Out of scope: custom normals/specials/supers, Raphael counter,
Absorb, final sprites/sounds, Codex, online, Workshop upload.
