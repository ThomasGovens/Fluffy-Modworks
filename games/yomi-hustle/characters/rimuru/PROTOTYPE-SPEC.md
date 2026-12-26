# Prototype slice spec — dodge-launcher + Predator + Analysis

Status: spec ready for build handoff, 2026-12-25. Design locked in
`decisions.md` (Rounds 1–2 + mobility identity). This slice answers ONE
question: **is the loop fun with boxes?** No final art, no other moves.
Placeholder visuals: blue slime blob + existing orange base body.

Build target: `res://slime_demon_lord/` in Thomas's decompiled project
(`Desktop/Programs/yomi-decompiled/`). Character scene instances
`characters/BaseChar.tscn`; new states go in
`characters/Slime Demon Lord/states/`, scripts extend CharacterState
patterns from vanilla states. Verify in the real Steam game
(zip → `D:\SteamLibrary\steamapps\common\YourOnlyMoveIsHUSTLE\mods\`),
not just editor run. Deterministic only — no randomness in gameplay.

## 1. Spot dodge — "Melt" (replaces/augments base Dodge)

- Category: movement / evade. Ground only in slice (air later).
- Startup 3f shrink (human → slime blob), invulnerable frames 4–14,
  recovery 15–24 reforming (vulnerable), IASA 25.
- Hurtbox shrinks to low slime profile during invuln (attacks whiff
  over him — this is what "successful dodge" detects).
- Directional variant: hold direction = slime slide that way during
  invuln (evade reposition); neutral = spot dodge in place.
- Beats: strikes, projectiles. Loses to: grabs (throw box still
  connects), bait-and-punish on reform recovery.
- Visual tell: instant shrink + blue blob; opponent forecast shows
  the low profile clearly.
- Sprite tag: `Melt`, 4 placeholder frames (shrink, blob, blob, reform).

## 2. Dodge-launcher — "Reform Uppercut" (branch, locked rule)

- Unlocks ONLY if an opponent hitbox was active and whiffed over the
  slime during Melt invuln (successful dodge flag on the character).
- Input: attack during Melt recovery window (frames 15–24) while flag set.
- Startup 6f rising reform, active 7–10 (vertical hitbox, launches),
  recovery 11–30, IASA on hit only (combo follow-up), full recovery
  on whiff/block — punishable.
- Damage: moderate (launcher, not finisher); launch height enough for
  one air follow-up. Gains +1 Analysis on hit.
- Flag expires when Melt ends; no flag = attack input does nothing
  (or falls through to quick normal after IASA — decide in playtest).
- Visual tell: gold/violet flash on the blob the frame the flag sets —
  opponent must SEE the launcher is armed in forecast. Pattern rule:
  gold/violet = enhanced/armed state.

## 3. Predator (command throw, signature)

- Category: grab. Ground, close range throw box.
- Startup 8f (slime lunge/engulf), active 9–11, whiff recovery to 34.
- On connect: engulf → chew (30f) → spit out (knockback, opponent
  actionable after). Damage LOWER than vanilla throws.
- Gains: +2 Analysis, +super meter. This is the Analysis engine.
- Raw: free. Combo-cancel: cancel into Predator from a connecting
  normal/special costs 1 meter (locked). Slice may stub the cancel
  if normals aren't custom yet — test raw first.
- Beats: block, Absorb-style stances. Loses to: jump, dodge, strike
  during startup (no armor).
- Visual tell: big slime mouth engulf; opponent visible inside blob
  during chew. Animate this one properly later; placeholder = blob
  scale-up over opponent.
- Sprite tag: `Predator`, placeholder 5 frames.

## 4. Analysis (resource)

- Stacks 0–7 (cap TBD 5 or 7 in playtest; start 7, tune down).
- Sources in slice: Predator +2, successful Melt +1, Reform Uppercut
  hit +1. (Absorb +1 joins when specials land.)
- Spend (slice stub): next special enhanced — since specials aren't
  in slice, stub = enhanced quick normal placeholder OR bank-only
  with UI counter. Prefer bank + counter first; spend rules tune
  after loop feel is proven.
- Losable: getting grabbed removes 2 stacks; getting burst-baited
  removes all (test both, keep what feels fair).
- UI: stack pips near health bar; gold/violet tint grows with level.
  Raphael "Notice: Analysis complete." text at cap (flavor, rare).
- Extra state variable on Fighter (template supports extra vars);
  must simulate identically in forecast — pure integer state.

## Slice checks (done = all true in real Steam game)

1. Melt dodges a Ninja strike; grab still catches the blob.
2. Launcher input does nothing without successful dodge; arms with
   visible gold/violet tell after whiffed attack over blob.
3. Launcher launches; whiffed launcher gets punished.
4. Predator connects raw, spits out, Analysis +2 shows in UI.
5. Analysis counter correct in forecast ghost (scrub timeline,
   stacks match at every frame).
6. Full match vs Ninja completes, no errors in mod_load.log.
7. Playtest log entry written (fun? loop readable? numbers to tune).

## Explicitly NOT in slice

Normals/specials/supers custom states, Raphael counter, Absorb,
final sprites, sounds, Codex, online test. Base-cast states cover
everything else until the loop proves fun.
