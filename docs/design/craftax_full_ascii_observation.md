# Future work: ASCII grid observation for Craftax Full

## Current state

Craftax Full uses `render_craftax_text()` from `craftax/craftax/renderer.py:908-1213`,
which produces a **coordinate-list** format: one line per tile in a 9x11 grid (99 lines
just for the map). Example:

```
Map:
-5, -4: Zombie on grass
-4, -4: grass
-3, -4: torch on grass
...
```

This is functional but token-expensive. Craftax Classic now uses a compact ASCII grid
(implemented in `llenvs/adapters/craftax.py:render_craftax_classic_text`) that conveys the
same spatial information in ~7 lines instead of 63-99.

## Proposal

Replace the coordinate-list format with a compact ASCII grid for Full, matching the
Classic approach. The 9x11 grid is larger and the entity set is richer, so the
character mapping needs more care.

## Block type character mapping

The 17 Classic block types carry over directly. The 20 additional Full types need new
characters. Proposed mapping (all terrain lowercase/symbols):

| BlockType (value) | Char | Notes |
|---|---|---|
| WALL (17) | `W` | dungeon wall |
| DARKNESS (18) | `X` | dark tile |
| WALL_MOSS (19) | `M` | mossy wall |
| STALAGMITE (20) | `^` | stalagmite |
| SAPPHIRE (21) | `S` | sapphire ore |
| RUBY (22) | `R` | ruby ore |
| CHEST (23) | `$` | chest |
| FOUNTAIN (24) | `O` | fountain |
| FIRE_GRASS (25) | `g` | fire biome grass |
| ICE_GRASS (26) | `j` | ice biome grass |
| GRAVEL (27) | `;` | gravel |
| FIRE_TREE (28) | `T` | fire tree (reuse tree char) |
| ICE_SHRUB (29) | `b` | ice shrub |
| ENCHANTMENT_TABLE_FIRE (30) | `E` | fire enchant table |
| ENCHANTMENT_TABLE_ICE (31) | `e` | ice enchant table |
| NECROMANCER (32) | `N` | necromancer boss |
| GRAVE (33) | `+` | grave |
| GRAVE2 (34) | `+` | grave variant |
| GRAVE3 (35) | `+` | grave variant |
| NECROMANCER_VULNERABLE (36) | `V` | vulnerable boss |

Note: some characters (W, S, R, M, N, V, E) are uppercase, breaking the
lowercase-terrain convention from Classic. This is a trade-off for mnemonics.
An alternative is to use less obvious but strictly lowercase characters.

## Item types

Full has 5 item types (`craftax/craftax/constants.py:64-69`) that can overlay tiles:
NONE, TORCH, LADDER_DOWN, LADDER_UP, LADDER_DOWN_BLOCKED.

Options:
- Use a second character layer (e.g., `t.` for torch on grass) — doubles grid width.
- List items separately: `Items: torch at (2N, 1E), ladder at (0, 3E)`.
- Use special combined characters for common overlays.

Recommend the separate listing approach to keep the grid compact.

## Mob types

Full has 40 mob slots across 5 classes with 8 subtypes each
(`craftax/craftax/renderer.py:1012-1082`). Commonly visible mobs:

| Class | Types | Proposed chars |
|---|---|---|
| Melee (0) | Zombie, Gnome Warrior, Orc Soldier, Lizard, Knight, Troll, Pigman, Frost Troll | Z, G, O, L, K, T, P, F |
| Passive (1) | Cow, Bat, Snail | C, B, S |
| Ranged (2) | Skeleton, Gnome Archer, Orc Mage, Kobold, Archer, Deep Thing, Fire/Ice Elemental | k, g, m, o, a, D, f, i |
| Mob Projectiles (3) | Arrow, Dagger, Fireball, Iceball, + variants | `*` for all |
| Player Projectiles (4) | Same as mob projectiles but player-owned | `*` for all |

The character space is tight. Projectiles can share `*` since they're transient.
Rare mobs (Deep Thing, Fire/Ice Elemental) could use generic chars.

## Light/darkness masking

Tiles in darkness should show as `?` (unknown) rather than revealing terrain.
The observation array includes a per-tile light map that can be used to mask.

## Additional HUD elements

Beyond Classic's inventory + 4 vitals, Full needs:

- **Potions**: 6 types (red, green, blue, pink, cyan, yellow)
- **Armour**: 4 slots (helmet, chestplate, leggings, boots) x material (iron/diamond) x enchantment (none/fire/ice)
- **Spells**: fireball, iceball (learned or not)
- **Attributes**: XP, dexterity, strength, intelligence
- **Mana**: additional vital beyond health/food/drink/energy
- **Floor level**: 0-8 (overworld + 7 dungeons + boss)
- **Ladder status**: open/closed (based on monsters_killed threshold)
- **Boss vulnerability**: whether the boss can be damaged

## Grid size

9x11 (vs Classic's 7x9). With 2-char-wide columns, each grid row is ~24 characters.
The full grid is 9 lines. Total map section: ~9 lines of grid + ~6 lines of legend.
Still much more compact than 99 coordinate lines.
