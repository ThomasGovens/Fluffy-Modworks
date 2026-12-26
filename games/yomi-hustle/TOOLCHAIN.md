# Toolchain

Confirmed 2026-12-25: **YOMI and Aseprite are both Steam installs** on Thomas's PC.

- Game: Your Only Move Is HUSTLE, Steam (PC first; Android/mobile later).
  Current PC line at brain creation: 1.11.x.
- Editor: GodotSteam 3.5.1 (portable; YOMI specifically uses 3.5.1).
- Decompiler: GDSDecomp (GDRE Tools), used on Thomas's own install's
  `YourOnlyMoveIsHUSTLE.pck`. Copy `tbfg.dll` into the recovered project's
  `lib/`, and `steam_api64.dll` into the project root, or it will not run.
- Backup the decompiled folder (`-backup` suffix). Game updates can require
  re-decompiling; mods built on an old decompile can break.
- Plugins: YH Mod Assistant (character/blank/overwrite templates, metadata,
  export), Draggable CollisionBoxes, StateAnimSync, CharStateEditor Fix.
- Art: Aseprite (Steam). No Muse connector; connection is Lua
  scripts/extensions + batch CLI export. See `docs/ASEPRITE.md`.
- Release surfaces: Steam Workshop (PC), mod.io (mobile, later).
  Both players need the same mod version online.

## Setup log
- 2026-12-25: Part 1 setup completed on Thomas's PC. GodotSteam 3.5.1
  (g351-s155-gs3184) + GDSDecomp v2.6.0 in `Desktop/Programs/`
  (yomi-godot, gdsdecomp, yomi-decompiled + backup copy).
  Project imported and opened in editor (Boot.tscn) same day.
- Discrepancy vs docs: current install keeps `tbfg.dll` and
  `steam_api64.dll` in the install root (no `lib/` in install),
  plus a `mods/` folder. Decompiled project does have `lib/`.
- Editor exe needs `steam_api64.dll` beside it; a Desktop copy of the
  exe without the DLL errors "steam_api64.dll was not found".
  Use a real shortcut (arrow overlay), not a copy.
- Programs folder is inside OneDrive (sync pending during setup);
  move out if file locks/slowness appear.
