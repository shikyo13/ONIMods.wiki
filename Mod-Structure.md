# Mod Structure

## How ONI loads mods and the mod folder structure

### Mod directory locations

```
Windows:  %USERPROFILE%\Documents\Klei\OxygenNotIncluded\mods\
macOS:    ~/Library/Application Support/unity.Klei.Oxygen Not Included/mods/
Linux:    ~/.config/unity3d/Klei/OxygenNotIncluded/mods/
```

Each location contains three subdirectories:

- **`Dev/`** - development mods. Survives crashes and is never auto-disabled, making it the best choice during development.
- **`Steam/`** - Workshop subscriptions, managed by Steam. Updated automatically when you push a Workshop update.
- **`Local/`** - manually installed mods. Useful for sharing builds outside the Workshop.

### Individual mod folder structure

```
MyMod/
├── mod_info.yaml           ← REQUIRED: compatibility metadata
├── mod.yaml                ← Recommended: display metadata
├── MyMod.dll               ← Your compiled assembly
├── anim/                   ← Custom kanim animations
│   └── assets/
│       └── mybuilding/
│           ├── mybuilding_0.png
│           ├── mybuilding_anim.bytes
│           └── mybuilding_build.bytes
├── worldgen/               ← Custom world generation templates
├── strings/                ← Localization .po files
└── archived_versions/      ← Backward-compatible builds
    └── vanilla_469369/
        ├── mod_info.yaml
        └── MyMod.dll
```

### mod_info.yaml - required for all mods

```yaml
supportedContent: ALL          # VANILLA_ID, EXPANSION1_ID, or ALL
minimumSupportedBuild: 526233  # Minimum game build number
version: 1.0.0                 # Your mod version (semantic versioning)
APIVersion: 2                  # REQUIRED for DLL mods (Harmony 2.0)
```

| Field | Required | Values |
|-|-|-|
| `supportedContent` | Yes | `VANILLA_ID` (base game only), `EXPANSION1_ID` (Spaced Out only), `ALL` (both) |
| `minimumSupportedBuild` | Yes | Earliest compatible game build number (visible on the main menu) |
| `version` | Recommended | Display string shown in the mod list - the game prepends "v" automatically |
| `APIVersion` | Yes (DLL mods) | Must be `2` for Harmony 2 / HarmonyLib mods - without this, DLL mods are silently disabled |

### mod.yaml - display metadata

```yaml
title: "My Cool Mod"
description: "A description of what this mod does"
staticID: "MyMod.AuthorName"
```

| Field | Purpose |
|-|-|
| `title` | Displayed in the Steam Workshop listing and the in-game mod manager |
| `description` | Reserved field - currently unused by the game, but parsed and stored |
| `staticID` | Globally unique identifier used as the Harmony instance ID and for cross-install-method mod detection |

**Warning:** never change `staticID` after publishing. Save files reference it internally, so renaming it will break existing saves that depend on your mod.

### YAML encoding gotcha

Both `mod.yaml` and `mod_info.yaml` must be saved as **UTF-8 without BOM**. Visual Studio defaults to UTF-8 with BOM, which causes silent parsing failures - the game reads the file but ignores all fields. Use a plain text editor, VS Code, or configure Visual Studio's encoding explicitly when saving these files.

### The mod loading pipeline

The game follows this sequence on startup:

1. Scans `Steam/`, `local/`, and `dev/` directories for mod folders
2. Reads `mod_info.yaml` from each folder and checks `supportedContent` against current game mode and `minimumSupportedBuild` against current build
3. If the root mod doesn't match, scans `archived_versions/` subfolders for a compatible version
4. Loads `.dll` files from the matched mod folder
5. Scans each DLL for classes extending **`KMod.UserMod2`**
6. If found, calls **`OnLoad(Harmony harmony)`** - you control patching
7. If no `UserMod2` subclass exists, automatically calls `harmony.PatchAll()` on the assembly

### Entry points

**Option A - UserMod2 (recommended for control):**

```csharp
using KMod;
using HarmonyLib;

namespace MyMod
{
    public class MyModEntry : UserMod2
    {
        public override void OnLoad(Harmony harmony)
        {
            Debug.Log("MyMod: Loading...");
            base.OnLoad(harmony);  // Calls harmony.PatchAll()
            Debug.Log("MyMod: All patches applied!");
        }
    }
}
```

Rules: at most **one** `UserMod2` per DLL, must not be abstract. Calling `base.OnLoad(harmony)` invokes `harmony.PatchAll()`.

**Option B - Auto-patching (simplest):**

Just annotate patch classes with `[HarmonyPatch]` - no entry point class needed. The game discovers and applies all patches automatically.

### Hello world mod - complete example

**Patches.cs:**
```csharp
using HarmonyLib;

namespace HelloWorldMod
{
    [HarmonyPatch(typeof(Db), "Initialize")]
    public class Db_Initialize_Patch
    {
        public static void Postfix()
        {
            Debug.Log("Hello World from ONI mod!");
        }
    }
}
```

**mod_info.yaml:**
```yaml
supportedContent: ALL
minimumSupportedBuild: 526233
version: 1.0.0
APIVersion: 2
```

Deploy the DLL + YAML to `mods/local/HelloWorldMod/` and check `Player.log` at `%APPDATA%\..\LocalLow\Klei\Oxygen Not Included\Player.log`.

### Base game vs Spaced Out DLC compatibility

Use `supportedContent: ALL` if your mod works with both. For runtime DLC detection, call **`DlcManager.IsExpansion1Active()`**. The `archived_versions/` system lets you ship separate builds for different game versions - the root folder holds the current version while archived subfolders serve older builds.

### UserMod2 full lifecycle

`UserMod2` provides two override points:

**`OnLoad(Harmony harmony)`** - called when your mod DLL loads. If you override this, call `base.OnLoad(harmony)` to trigger automatic `PatchAll()`. You can run code before or after the base call:

```csharp
public override void OnLoad(Harmony harmony)
{
    Debug.Log("Before patches");
    base.OnLoad(harmony);
    Debug.Log("After patches");
}
```

**`OnAllModsLoaded(Harmony harmony, IReadOnlyList<Mod> mods)`** - called after ALL mods finish loading. Use for mod compatibility checks:

```csharp
public override void OnAllModsLoaded(Harmony harmony, IReadOnlyList<Mod> mods)
{
    foreach (var mod in mods)
        Debug.Log("Found mod: " + mod.title);
}
```

**Available properties on `this` inside UserMod2:**
- `assembly` - this mod's `System.Reflection.Assembly` reference, useful for loading embedded resources
- `path` - the mod folder directory on disk (e.g. for reading config files at runtime)
- `mod` - the `KMod.Mod` instance for this mod
- `mod.title`, `mod.staticID`, `mod.description` - values parsed from mod.yaml
- `mod.packageModInfo` - the parsed `mod_info.yaml` data (version, supported content, etc.)

**Constraints:**
- Maximum one UserMod2 per DLL (but a Mod with multiple DLLs can have multiple UserMod2 classes)
- Cannot be abstract
- Access all instances via `Mod.loaded_mod_data.userMod2Instances`

---
← [[Getting Started]] | [[Home]] | [[Harmony Patching]] →
