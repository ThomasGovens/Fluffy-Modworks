# Aseprite pipeline

Aseprite is a Steam install on Thomas's PC. There is no Muse connector
for it; our connection is files plus automation Thomas runs:

- **Lua scripts / extensions** (`.aseprite-extension`) that Aether writes
  and Thomas installs: generate placeholder sprites, set up layers/tags/
  palette/guides, apply outlines, palette swaps, squash-and-stretch variants.
- **Batch CLI export**: tagged animations → numbered PNG frames in the
  mod's per-state folders (`<State>/1.png`, `2.png`, ...), plus JSON
  metadata when useful. One command re-exports everything after art edits.
- **What automation cannot do:** final-quality, consistent key poses.
  AI-generated poses are reference; a human cleans them into pixel art.
  Consistency across frames is the hard part, not the file format.

Conventions:
- One `.aseprite` file per form; tags named exactly after game states.
- Fixed canvas size and ground pivot across every frame of a character.
- Draw at 15–30 fps poses for the 60 fps game; hold frames deliberately.
- Palette is a file in the character folder; alt colors are palette swaps,
  never repainted sprites.
