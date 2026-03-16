# ONI Game Data Maps - Index
Game build: U58-717001 | Generated: 2026-03-16

Indexed reference tables extracted from Assembly-CSharp.dll. Use instead of ad-hoc decompilation lookups.

## File Index

| Page | Category | Entries | Lines |
|-|-|-|-|
| [[Amounts|Data-Amounts]] | Dupe/Critter/Plant amounts (Stress, Calories, etc.) | 38 | 65 |
| [[Skills|Data-Skills]] | Duplicant skills by group | 52 | 134 |
| [[Chore Types|Data-Chore-Types]] | Chore types with priority tiers | 142 | 195 |
| [[Rooms|Data-Rooms]] | Room types with requirements + bonuses | 20 | 101 |
| [[Elements|Data-Elements]] | SimHashes - all elements by state | 191 | 213 |
| [[Effects|Data-Effects]] | Common effects with modifiers + durations | ~120 | 188 |

## Usage

1. Check this index for the right page
2. Open the page and search for the ID or display name
3. Cross-ref string paths: `STRINGS.DUPLICANTS.STATS.<UPPER_ID>.NAME`

## Runtime-Generated Files

`frame-map.md` is written by `ExpressionResolver.DumpFrameMap()` on first portrait render in-game.
It contains the authoritative eye/mouth frame indices from `head_master_swap_kanim` parsing.
After capture, remove the `DumpFrameMap(data)` call in `ExpressionResolver.EnsureDiscovered()`.

## Refresh Checklist

When game updates break mods:
- [ ] Re-extract affected category
- [ ] Update game build version in file header
- [ ] Update entry counts in this index
