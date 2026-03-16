> ← [[Game Data Index|Game-Data-Index]] | [[Home]]

# Expressions & Faces - ONI Data Map
Game build: U58-717001 | Generated: 2026-03-16

## Expression Class Structure

| Field | Type | Notes |
|-|-|-|
| face | Face | The Face this expression uses |
| priority | int | Auto-assigned: `100 * (count - insertionIndex)` |

## Face Class Structure

| Field | Type | Notes |
|-|-|-|
| hash | HashedString | Anim hash - matches kanim animation name |
| headFXHash | HashedString | VFX overlay hash (null if no VFX) |
| SYMBOL_PREFIX | string (const) | `"headfx_"` - prepended to build headFX symbol name |

## Expressions

Ordered by constructor insertion (highest priority first = last inserted gets lowest number).

| # | Expression | Face Used | Priority | Notes |
|-|-|-|-|-|
| 1 | Neutral | Neutral | 3200 | Default fallback |
| 2 | Happy | Happy | 3100 | Calm stress tier |
| 3 | Uncomfortable | Uncomfortable | 3000 | |
| 4 | Cold | Cold | 2900 | Has headFX |
| 5 | Hot | Hot | 2800 | |
| 6 | FullBladder | Hungry | 2700 | Reuses Hungry face |
| 7 | Tired | Tired | 2600 | |
| 8 | Hungry | Hungry | 2500 | |
| 9 | Angry | Angry | 2400 | |
| 10 | Unhappy | Uncomfortable | 2300 | Reuses Uncomfortable face |
| 11 | RedAlert | Angry | 2200 | Reuses Angry face |
| 12 | Suffocate | Suffocate | 2100 | Has headFX |
| 13 | RecoverBreath | Suffocate | 2000 | Reuses Suffocate face |
| 14 | Sick | Sick | 1900 | Has headFX |
| 15 | SickSpores | SickSpores | 1800 | Has headFX |
| 16 | Zombie | Zombie | 1700 | Has headFX |
| 17 | SickFierySkin | SickFierySkin | 1600 | Has headFX |
| 18 | SickCold | SickCold | 1500 | Has headFX |
| 19 | Pollen | Pollen | 1400 | Has headFX |
| 20 | Relief | Uncomfortable | 1300 | Reuses Uncomfortable face |
| 21 | Productive | Productive | 1200 | |
| 22 | Determined | Determined | 1100 | |
| 23 | Sticker | Uncomfortable | 1000 | Reuses Uncomfortable face |
| 24 | Balloon | Neutral | 900 | Reuses Neutral face |
| 25 | Sparkle | Sparkle | 800 | |
| 26 | Music | Music | 700 | |
| 27 | Tickled | Tickled | 600 | |
| 28 | Radiation1 | Radiation1 | 500 | |
| 29 | Radiation2 | Radiation2 | 400 | |
| 30 | Radiation3 | Radiation3 | 300 | |
| 31 | Radiation4 | Radiation4 | 200 | |
| 32 | BionicJoy | Robodancer | 100 | Bionic-only face |

## Faces

| Face ID | HeadFX | Notes |
|-|-|-|
| Neutral | none | |
| Happy | none | |
| Uncomfortable | none | |
| Cold | has headFX | |
| Hot | none | |
| Tired | none | |
| Sleep | none | Used for blink frame discovery |
| Hungry | none | |
| Angry | none | |
| Suffocate | has headFX | |
| Dead | none | Blink fallback #2 |
| Sick | has headFX | |
| SickSpores | has headFX | |
| Zombie | has headFX | |
| SickFierySkin | has headFX | |
| SickCold | has headFX | |
| Pollen | has headFX | |
| Productive | none | |
| Determined | none | |
| Sticker | none | |
| Balloon | none | |
| Sparkle | none | |
| Tickled | none | |
| Music | none | |
| Radiation1 | none | |
| Radiation2 | none | |
| Radiation3 | none | |
| Radiation4 | none | |
| Robodancer | none | Bionic dance face |

## Known Frame Indices (from Assembly Data)

| Expression | Eye Frame | Mouth Frame | Notes |
|-|-|-|-|
| Neutral | 0 | 0 | Default/fallback |
| Happy | 0 | 22 | Smiling mouth; default portrait expression |
| Angry | 6 | 1 | |
| Suffocate | 3 | 7 | |
| Cold | 3 | 2 | |
| Hot | 2 | 3 | |
| Hungry | 5 | 6 | |
| Tired | 4 | 5 | Blink fallback #3 |
| Sick | 19 | 23 | |
| Sparkle | 27 (raw) | 28 | Raw eye value is overlay; mods may override to eye=22 mouth=28 |
| Uncomfortable | 1 | 1 | |
| Dead | 0 | 0 | Not in kanim - uses fallback; blink fallback #2 |
| Productive | 12 | 31 | |
| Sleep | 4 | - | Eye frame 4 = closed eyes; used for blink via `GetBlinkFrame()` |

## KAnim Symbol Layers

| Symbol | Purpose |
|-|-|
| snapto_eyes | Eye accessory frame reference (FaceGraph.ANIM_HASH_SNAPTO_EYES) |
| snapto_mouth | Mouth accessory frame reference (FaceGraph.ANIM_HASH_SNAPTO_MOUTH) |
| headfx_ prefix | VFX overlay layer (Face.SYMBOL_PREFIX const) |

## Key Runtime Classes

| Class | Role |
|-|-|
| FaceGraph | Drives face animation; owns snapto_eyes/snapto_mouth hashes |
| BlinkMonitor | Reads HASH_SNAPTO_EYES for blink animation |
| SpeechMonitor | Reads HASH_SNAPTO_MOUTH for speech bubble |

## Runtime Frame Map

Source: `head_master_swap_kanim` (43 animations). Frame indices are from runtime kanim parsing and may change with game updates.

### All Kanim Face Animations

| Anim Name | DB Face | Eye Frame | Mouth Frame | Eye Tx | Eye Ty | Mouth Tx | Mouth Ty |
|-|-|-|-|-|-|-|-|
| neutral | Neutral | 0 | 0 | 11.35 | -82.65 | 19.35 | -40.40 |
| happy | Happy | 0 | 22 | 11.35 | -82.65 | 19.35 | -40.40 |
| veryhappy | - | 7 | 8 | 11.35 | -82.65 | 19.35 | -40.40 |
| uncomfortable | Uncomfortable | 1 | 1 | 11.35 | -82.65 | 19.35 | -40.40 |
| cold | Cold | 3 | 2 | 11.35 | -82.65 | 19.35 | -40.40 |
| hot | Hot | 2 | 3 | 11.35 | -82.65 | 19.35 | -40.40 |
| tired | Tired | 4 | 5 | 11.35 | -82.65 | 19.35 | -40.40 |
| hungry | Hungry | 5 | 6 | 11.35 | -82.65 | 19.35 | -40.40 |
| angry | Angry | 6 | 1 | 11.35 | -82.65 | 19.35 | -40.40 |
| suffocate | Suffocate | 3 | 7 | 11.35 | -82.65 | 19.35 | -40.40 |
| dead_on_back | - | 9 | 10 | 11.35 | -82.65 | 19.35 | -40.40 |
| fatigue_loop | - | 4 | 13 | 11.35 | -82.65 | 19.35 | -40.40 |
| raging | - | 10 | 2 | 11.35 | -82.65 | 19.35 | -40.40 |
| dead_skull | - | 16 | 18 | 11.35 | -82.65 | 19.35 | -40.40 |
| insanity | - | 15 | 21 | 11.35 | -82.65 | 19.35 | -40.40 |
| stressed | - | 18 | 20 | 11.35 | -82.65 | 19.35 | -40.40 |
| ui | - | 0 | 0 | 11.35 | -82.65 | 19.35 | -40.40 |
| zombie | Zombie | 17 | 23 | 11.35 | -82.65 | 19.35 | -40.40 |
| clenched | - | 18 | 24 | 11.35 | -82.65 | 19.35 | -40.40 |
| sick | Sick | 19 | 23 | 16.35 | -78.15 | 17.35 | -35.40 |
| spores | SickSpores | 17 | 23 | 11.35 | -82.65 | 19.25 | -40.75 |
| fiery | SickFierySkin | 19 | 23 | 16.35 | -78.15 | 17.35 | -35.40 |
| disgusted | - | 20 | 25 | 11.35 | -82.65 | 19.35 | -40.40 |
| oo | - | 8 | 9 | 11.35 | -82.65 | 19.35 | -40.40 |
| ah | - | 8 | 8 | 11.35 | -82.65 | 19.35 | -40.40 |
| grr | - | 0 | 24 | 11.35 | -82.65 | 19.35 | -40.40 |
| elated | - | 21 | 29 | 11.35 | -82.65 | 19.35 | -40.40 |
| cry | - | 22 | 20 | 11.35 | -82.65 | 20.35 | -35.40 |
| sickcold | SickCold | 21 | 2 | 11.35 | -82.65 | 19.35 | -40.40 |
| pollen | Pollen | 21 | 20 | 16.35 | -78.15 | 17.35 | -35.40 |
| productive | Productive | 12 | 31 | 11.35 | -82.65 | 19.35 | -40.40 |
| determined | Determined | 6 | 0 | 11.35 | -82.65 | 19.35 | -40.40 |
| sticker | Sticker | 21 | 29 | 11.35 | -82.65 | 19.05 | -34.40 |
| balloon | Balloon | 22 | 28 | 11.35 | -82.65 | 19.35 | -40.40 |
| sparkle | Sparkle | 27 | 28 | 11.35 | -82.65 | 19.35 | -40.40 |
| tickled | Tickled | 21 | 8 | 11.35 | -82.65 | 19.35 | -40.40 |
| radiation1 | Radiation1 | 0 | 0 | 16.35 | -78.15 | 20.45 | -37.95 |
| radiation2 | Radiation2 | 4 | 19 | 16.35 | -78.15 | 20.45 | -37.95 |
| radiation3 | Radiation3 | 19 | 13 | 16.35 | -78.15 | 20.45 | -37.95 |
| radiation4 | Radiation4 | 16 | 25 | 16.35 | -78.15 | 20.45 | -37.95 |
| music | Music | 7 | 34 | 11.35 | -82.65 | 19.35 | -40.40 |
| robotdance | Robodancer | 14 | 36 | 11.35 | -82.65 | 20.35 | -45.40 |
| rest_loop | - | 37 | 9 | 56.35 | -82.65 | 48.70 | -41.05 |

### ExpressionType to Frame (Resolved)

| ExpressionType | Face | Eye Frame | Mouth Frame | Notes |
|-|-|-|-|-|
| Neutral | Neutral | 0 | 0 |  |
| Happy | Happy | 0 | 22 |  |
| Angry | Angry | 6 | 1 |  |
| Suffocate | Suffocate | 3 | 7 |  |
| Cold | Cold | 3 | 2 |  |
| Hot | Hot | 2 | 3 |  |
| Hungry | Hungry | 5 | 6 |  |
| Tired | Tired | 4 | 5 |  |
| Sick | Sick | 19 | 23 |  |
| Sparkle | Sparkle | 27 | 28 | override: eye=22 mouth=28 (kanim values are overlay) |
| Uncomfortable | Uncomfortable | 1 | 1 |  |
| Dead | Death | 0 | 0 | fallback - not in kanim |
| Productive | Productive | 12 | 31 |  |

### Blink

Blink eye frame: 4 (from Sleep face)
