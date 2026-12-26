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
