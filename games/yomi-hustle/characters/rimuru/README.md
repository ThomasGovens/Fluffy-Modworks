# Rimuru Tempest — Your Only Move Is HUSTLE mod

Status: design / prototype planning, started 2026-12-25. PC (Steam) first; mobile later.
Fan-made character concept. Original pixel art; reference images are for study only, not to ship.

## The one prototype question

Is Rimuru fun when he is still colored boxes — specifically, does the
**Predator → Analysis → Great Sage enhancement** loop create interesting
predictions in YOMI's forecast system before we spend anything on final art?

If the loop is not fun with boxes, art will not save it. If it is fun,
every later decision (sprites, effects, voice/text popups) has a job.

## Ten words we will use constantly

- **State** — one action the character is currently doing (Wait, Dash, Block, a move).
- **Startup** — frames before a move can hit.
- **Active** — frames where the hitbox can connect.
- **Recovery / IASA** — frames after active; IASA = "interruptible as soon as," when the next action may start.
- **Hitbox / hurtbox** — the area that hits / the area that can be hit. Art and boxes must agree.
- **DI** — directional influence: the defender steering knockback.
- **Burst** — the get-off-me escape resource.
- **Super** — meter spent on big moves and cancels.
- **Forecast / ghost** — YOMI's prediction preview; every move must simulate correctly inside it.
- **Deterministic** — same inputs, same result, every time. Required for forecast and online play; no true randomness in gameplay.

## What the research says (checked 2026-12-25)

- Current PC build is in the 1.11.x line (1.11.4 hotfix, 2026-12-18), with
  continued mod character-loading fixes. Mobile/Android launched alongside
  the PC update in December 2026, with mod support via mod.io and crossplay
  reported in the official FAQ promo. PC first is still the right call:
  that is where the modding toolchain lives.
- Community modding docs root (supplied by Thomas 2026-12-25):
  https://yomi-docs.readthedocs.io/en/stable/
  The docs warn they are beta and some pages are unfinished; notably
  "Creating your first Custom Character" is currently an empty placeholder.
  Use the docs for environment setup and the class reference
  (Fighter, CharacterState, Hitbox/HurtboxState, BaseProjectile, FixedMath),
  and use the Mod Assistant template, existing open character mods, the
  Beeg tutorial series, and the modding Discord for character-building specifics.
- HustleDocs (supplied by Thomas 2026-12-25): https://www.hustledocs.com/#/
  This fills part of the readthedocs gap. Its Getting Started page
  (https://www.hustledocs.com/#/getting_started) is the character-creation
  entry point, built around Nuion's 9-part No Code Tutorial Series:
  Setup, Base Character, Frame Cleanup, Spriting Software, Creating Sprites,
  Adding Animations, Normal Attack, Projectiles, Export.
  Its Class Reference is auto-generated property tables (many descriptions
  still missing), but the fields themselves are gold:
  - Fighter (BaseChar.gd): https://www.hustledocs.com/#/class_ref/Fighter
    movement, air options, portraits, damage/knockback/DI modifiers, feints, extra colors.
  - CharacterState: https://www.hustledocs.com/#/class_ref/CharacterState
    menu presentation, air data, interrupt/IASA rules, feint/cancel rules,
    stance fields (`allowed_stances_string`, `change_stance_to` — stance
    swapping is natively supported), and super data.
  - HitboxData: https://www.hustledocs.com/#/class_ref/HitboxData
  Character Codex section covers in-game moveset/stance/hitbox/stats pages,
  achievements, and character options for a finished mod:
  https://www.hustledocs.com/#/codex_mod/how_to_use and
  https://www.hustledocs.com/#/codex_mod/examples
  Sprite creation and exporting are taught in the videos (Parts 4–6, 9),
  not in on-site text.
- Community modding docs (yomi-docs) setup: Steam copy of the game +
  **GodotSteam 3.5.1** + **GDSDecomp**. You decompile your own install's
  `YourOnlyMoveIsHUSTLE.pck`, copy `tbfg.dll` and `steam_api64.dll` into the
  recovered project, and open it in GodotSteam. Game updates can require
  re-decompiling, so keep a backup of the decompiled folder.
  - https://yomi-docs.readthedocs.io/en/stable/tutorials/start.html
- **YH Mod Assistant** (Godot 3.5 plugin) adds blank / character / overwrite
  project templates plus metadata and export helpers.
  - https://godotassetlibrary.com/asset/BcRiZ6/yh-mod-assistant
- Sprite overwrites use individual PNG frames per state folder
  (`Overwrites/<Character>/<State>/1.png`, `2.png`, ...). Animate for a
  60 fps game but draw at a lower effective rate (15–30 fps poses).
  - https://github.com/lucastucious/yomihustle-spritedata
- Aseprite has an official Lua scripting API, installable extensions
  (`.aseprite-extension`), and a batch CLI that can export sprite sheets /
  frames with JSON metadata. There is no Muse connector for Aseprite;
  our connection is scripts + CLI that Thomas runs/installs on his PC,
  or files exchanged through the workspace.
  - https://aseprite.org/api/plugin
  - https://github.com/aseprite/api

## Character concept v0 (proposal, not locked)

Archetype: **adaptive mid-range setup character**. Weak raw damage,
strong conversions once he has analyzed you. Human form is the main body;
slime form is his movement, defense, grab, hurt, and burst language.
That gives both forms constant screen time without building two full
characters. Full stance-swap is a v2 question, not a v1 promise.

Core loop:
1. **Predator** (grab) and **Absorb** (projectile eat) gain **Analysis** stacks (cap 7 to start; supersedes earlier max-3 concept).
2. Spending Analysis lets **Great Sage** enhance the next special:
   faster startup, extra hit, trap version, or auto-aimed follow-up.
3. Opponent must predict: bait the absorb, grab the counter stance,
   or rush before Analysis comes online. Rimuru must predict which.

### Draft moveset

Movement / defense
- Dash forward: **Slime Slide** — melts low, slips under high projectiles, loses to lows and grabs.
- Dash back: **Shadow Step** — short hop back leaving a slime decoy blob (visual feint first; real clone is v2).
- Jump: slime bounce into human form; air dash = brief wing shapeshift.
- Dodge: **Melt** — splats flat with early invulnerability, punishable while reforming.
- Block: multilayer barrier hexagons; mask-on visual.
- Burst: slime explosion and reform.

Attacks
- Quick poke: **Water Blade** short crescent slash.
- Low: **Sticky Steel Thread** ankle lash / sweep.
- Launcher / heavy: **Black Flame** palm burst.
- Anti-air: **Black Lightning** upward arc.
- Air attack: slime **Body Slam** dive, bounce on hit.
- Grab: **Predator** — engulf, chew, spit out; gains Analysis and super. The signature move; animate this one properly.

Specials
- **Water Blade** projectile, aimable angle.
- **Sticky Steel Thread** tether: on hit, pulls opponent in or anchors them briefly. Analysis version leaves a thread trap.
- **Black Flame** slow orb / ground flame zone for space control.
- **Absorb** stance: eats projectiles for Analysis + super; loses hard to melee and grab.
- **Great Sage** counter stance: on trigger, "Notice: counterattack selected." and an auto Black Lightning punish. Long whiff recovery; grab beats it.

Supers
- Level 1: **Hell Flare** — magic circle AoE column.
- Level 2: **Megiddo** — water droplets focus into piercing beams, aimable, multi-hit.
- Level 3: **Beelzebuth / Gluttony** — devour vortex; on KO, mask crack / slime reform win pose.

Flavor
- Taunt: slime form bounce. Ranga cameo is a stretch goal, not v1.
- Great Sage text popups ("Notice: ...") as UI flavor, kept readable and rare.
- Mask on/off as a style toggle if the sprite pipeline makes it cheap.

Balance guardrails
- No passive healing that stalls; regeneration, if any, is tiny and tied to spending Analysis.
- Analysis must be earnable but losable: getting grabbed or burst-baited should hurt.
- Every enhanced move needs a readable visual tell so the opponent can forecast honestly.

## Art pipeline (Aseprite)

1. Reference board: human form (coat, hair over mask), slime form, mask,
   Water Blade / Black Flame / thread poses. Study only.
2. Style test first: YOMI-readable minimalist vs detailed anime pixel.
   Readability at game size wins; test silhouettes small before detail.
3. One Aseprite file per form, tags per state (Wait, Dash, Block, Hurt,
   each move), fixed canvas and ground pivot across all frames.
4. Lua/CLI export: tags → numbered PNG frames into the mod's state folders,
   plus palette swaps for alt colors. Automation handles export, outlines,
   recolors, squash-and-stretch variants, and placeholder generation.
   Final key poses still need human/AI-assisted drawing and cleanup;
   consistency across frames is the hard part, not file format.
5. Placeholder pass first: blue slime blob + simple human silhouette,
   so gameplay testing never waits on art.

## Build order

1. Confirm PC install location/version. (Confirmed 2026-12-25: both YOMI and Aseprite are Steam installs.)
2. Set up GodotSteam 3.5.1 + GDSDecomp, decompile, back up, open project.
3. Character template via YH Mod Assistant; get a box/blob Rimuru selectable in-game.
4. Core states: Wait, Dash, Jump, Block, Dodge, Hurt, Burst, grab.
5. Predator/Analysis loop + Water Blade + Absorb. Playtest the loop.
6. Remaining specials, supers, effects, sounds, Codex/move list text.
7. Sprite pass in Aseprite, export automation, alt colors.
8. Balance vs vanilla roster, forecast/online determinism checks,
   then decide private friends-only vs Steam Workshop release.

## Open decisions for Thomas

- Era/power level: early Great Sage + Predator, or Demon Lord Raphael + Beelzebuth naming?
- Human-main with slime states (recommended v1) vs full stance swap?
- Mask on, mask off, or toggle?
- Art style: minimalist YOMI-readable or detailed anime pixel?
- Private mod for friends first, or Workshop release as the goal?
- Ranga: cameo taunt/super, or skip entirely?

## Mobility identity (Thomas, 2026-12-25 — LOCKED: launcher only after successful dodge)

Drop dedicated anti-air/launcher normals; make him MORE MOBILE instead:
evade + spot dodge as core identity. Signature: opponent attacks close,
he shrinks to slime form to dodge under/through it, and during that
dodge animation he may choose a launching uppercut (slime reforming
upward) — a counter-launcher branch off the dodge, not a standalone
launcher. Fits forecast mindgames: opponent must predict dodge-only,
dodge-into-launcher, or bait-and-grab the dodge.
