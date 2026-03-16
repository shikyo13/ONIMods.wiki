# Animations (Kanim System)

ONI uses a proprietary cut-out animation format called **kanim** (Klei Animation). Every visual entity in the game - buildings, creatures, items, duplicants - is rendered through this system. Understanding kanim is essential for any mod that adds new visuals.

## The Three-File Format

Each kanim asset consists of three files that work together:

| File | Suffix | Purpose |
|-|-|-|
| Texture atlas | `_0.png` | Packed spritesheet containing every sprite piece |
| Build data | `_build.bytes` | Maps symbol names to rectangular regions in the atlas |
| Animation data | `_anim.bytes` | Defines animation banks with per-frame transforms |

The **texture atlas** is a standard PNG where all the individual body parts, overlays, and decorative elements are packed into a single image. Each rectangular region in this atlas corresponds to one frame of one symbol.

The **build file** establishes the symbol hierarchy. It tells the engine which rectangle in the atlas belongs to which named symbol, at which frame index, and where its pivot point sits. Think of it as the parts catalog for a paper doll.

The **anim file** contains one or more **banks** (animation clips). Each bank has a sequence of keyframes spaced at 33ms intervals. Keyframes reference symbols from the build file and apply position, rotation, and scale transforms. There is no automatic tweening between frames - every frame is explicit.

All three files must share the same base name (e.g., `mybuilding_0.png`, `mybuilding_build.bytes`, `mybuilding_anim.bytes`). Many vanilla assets like UI icons are static and ship without meaningful animation data, but mods must always provide all three files for the game to load them.

## Build File Concepts

### Symbols

A **symbol** is a named group of sprites within a build file. For a duplicant, symbols include things like `head`, `body`, `arm_lower`. For a building, you might see `meter_target`, `ui`, or the building's own display layer. Symbol names are how game code addresses individual visual pieces.

### Frames

Each symbol can have multiple **frames** - indexed sprite variants. A symbol called `body` with two frames effectively has `body_0` and `body_1` as distinct sprites in the atlas. Animation keyframes select which frame index to display at any given moment.

### Symbol Flags

Symbols can carry flags that change how the renderer treats them:

| Flag | Effect |
|-|-|
| **Bloom** | Applies the glow post-process shader (used for lights, status indicators) |
| **OnLight** | Symbol only renders when the building is active/powered |
| **SnapTo** | Marks the symbol as an attachment point for child animations. See [[Expressions|Data-Expressions]] for the full face/eye/mouth frame mapping that uses SnapTo. |
| **Foreground** | Forces the symbol to render in front of adjacent tiles |

These flags are set in the build data and are not easily changed at runtime. Most modders encounter them when replicating vanilla building behavior.

## Working with Kanims in Code

### Loading an Animation

```csharp
KAnimFile anim = Assets.GetAnim("mybuilding_kanim");
```

Note the `_kanim` suffix - the game appends this to the folder name when registering assets. If your folder is called `mybuilding`, the asset ID becomes `mybuilding_kanim`.

### Playback with KBatchedAnimController

`KBatchedAnimController` is the primary component for animation playback on GameObjects. Most entities already have one attached.

```csharp
var controller = gameObject.GetComponent<KBatchedAnimController>();

// Play an animation once
controller.Play("working_pre", KAnim.PlayMode.Once);

// Queue a looping follow-up
controller.Queue("working_loop", KAnim.PlayMode.Loop);

// Stop and reset to a static frame
controller.Play("off", KAnim.PlayMode.Once);
```

**Play modes:** `KAnim.PlayMode.Once` (play and stop on last frame), `KAnim.PlayMode.Loop` (repeat indefinitely), `KAnim.PlayMode.Paused` (show first frame only).

### Bank Names

Bank names in the anim file correspond to animation clips. Common bank names used by the building system:

- `off` - building is idle or unpowered
- `on` - building is powered but not actively working
- `working_pre` - transition into active work
- `working_loop` - sustained work animation
- `working_pst` - transition out of active work

Creatures use different conventions: `idle_loop`, `walk_pre`, `walk_loop`, `eat_pre`, `eat_loop`. Items typically use a single `object` bank.

### Internal Data Hierarchy

For advanced work, the runtime data flows through several classes:

- **`KAnimFile`** - asset reference, loaded from disk
- **`KAnimFileData`** - parsed build + anim data (symbols, frames, banks)
- **`KBatchGroupData`** - shared rendering data for a batch of similar animations
- **`KAnimBatch`** - GPU-side batch that draws multiple entities using the same atlas

Most modders only interact with `KAnimFile` (via `Assets.GetAnim`) and `KBatchedAnimController` (via the component on GameObjects).

## Adding Custom Animations to a Mod

Place your three kanim files inside a subfolder under `anim/assets/`:

```
MyMod/
  anim/
    assets/
      mybuilding/
        mybuilding_0.png
        mybuilding_build.bytes
        mybuilding_anim.bytes
```

The game scans `anim/assets/` subfolders on mod load and registers each set automatically. The **folder name** becomes the asset identifier - reference it in code as `Assets.GetAnim("mybuilding_kanim")`.

Files must be directly inside the named subfolder, not nested deeper. The folder name, file prefix, and the `_kanim` lookup suffix must all be consistent.

## Tools

| Tool | Type | Use case |
|-|-|-|
| [kanimal-SE](https://github.com/skairunner/kanimal-SE) | CLI | Convert between Spriter SCML format and kanim files |
| [Kanim Explorer](https://github.com/romen-h/kanim-explorer) | GUI | Inspect, edit, and preview kanim files visually |
| [AssetStudio](https://github.com/Perfare/AssetStudio) | GUI | Extract vanilla kanims from Unity asset bundles |
| Any image editor | - | Edit the texture atlas PNG directly |

### Typical Workflow

1. **Extract** a vanilla kanim using AssetStudio or kanimal-SE for reference
2. **Edit** in Spriter (free 2D animation tool) or modify the atlas in an image editor
3. **Convert** back to kanim format with kanimal-SE:

```bash
# Kanim to Spriter (for editing)
kanimal-cli.exe scml --output ./edit_folder texture_0.png build.bytes anim.bytes

# Spriter back to kanim (for packaging)
kanimal-cli.exe kanim myanim.scml --output ./anim_output
```

4. **Place** the output files in your mod's `anim/assets/<name>/` folder

### Constraints to Remember

- **No skeletal animation** - kanim is sprite-based only, no bone rigs
- **33ms frame timing** - set Spriter frame duration to 33ms with snapping enabled
- **No non-linear interpolation** - only linear tweens between keyframes
- **Never resize sprites** within their bounding box after initial setup
- **Always include all three files** - even purely static art needs an anim.bytes

## Common Patterns

### Reusing Vanilla Kanims with Modified Textures

The simplest visual mod: extract a vanilla kanim, edit only the `_0.png` texture atlas (recolor, redraw sprite regions), keep the original build and anim files unchanged, and package as a new kanim. This preserves all animation behavior while changing appearance.

### Meter Animations

Buildings with progress indicators (like the Battery charge level) use a secondary kanim for the meter overlay. The meter controller targets specific symbols:

```csharp
var meter = new MeterController(
    building,
    "meter_target",                    // Symbol to animate
    "meter",                           // Animation bank
    Meter.Offset.Infront,             // Render in front of building
    Grid.SceneLayer.NoLayer,
    "meter_target", "meter_fill", "meter_frame"  // Symbols to track
);

// Update based on a 0-1 ratio
meter.SetPositionPercent(currentCharge / maxCharge);
```

### Multi-Bank Animation Sequences

Buildings commonly chain multiple banks for smooth state transitions:

```csharp
// Triggered when the building starts working
controller.Play("working_pre", KAnim.PlayMode.Once);
controller.Queue("working_loop", KAnim.PlayMode.Loop);

// Later, when work finishes
controller.Play("working_pst", KAnim.PlayMode.Once);
controller.Queue("off", KAnim.PlayMode.Once);
```

The `Play` call interrupts whatever is currently playing. `Queue` appends to the playlist and runs after the current clip finishes.

---
← [[New Content]] | [[Home]] | [[Game Data Index|Game-Data-Index]] →
