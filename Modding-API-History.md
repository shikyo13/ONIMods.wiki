# Modding API History

ONI's modding support wasn't always official. The path from early DLL hacking to today's structured API took several years and one major breaking change.

## Early Days: No Official Support

Before Klei acknowledged modding, the community reverse-engineered their way in. Unity's plugin loading system allowed injecting arbitrary DLLs, and modders used Harmony v1 to patch game methods at runtime:

```csharp
using Harmony;

var harmony = HarmonyInstance.Create("com.example.mymod");
harmony.PatchAll(Assembly.GetExecutingAssembly());
```

There was no `mod_info.yaml`, no load ordering, no metadata. You compiled a DLL targeting .NET 3.5, dropped it in a folder, and hoped for the best. Mod conflicts were common and hard to diagnose.

## Spaced Out Launch: First Steps Toward Structure

When the Spaced Out DLC shipped, Klei introduced `mod_info.yaml` as a way to declare whether a mod targeted the base game or the expansion. This was the first hint of official mod infrastructure, but under the hood things were still fragile. Harmony v1 remained the standard, and mods still loaded through the same informal pipeline.

## The Mergedown: APIVersion 2

The real turning point came when Klei merged the base game and Spaced Out codebases into a single build. This broke nearly every existing mod and forced a clean break with the old system.

**What changed:**

- **Harmony v1 to v2** - the namespace moved from `Harmony` to `HarmonyLib`
- **`UserMod2` entry point** - replaced ad-hoc static methods with a proper base class
- **`mod_info.yaml` got `APIVersion: 2`** - mods declaring version 1 (or nothing) would no longer load
- **`mod.yaml` added** - a separate file for Steam Workshop metadata (title, staticID, description)
- **`OnAllModsLoaded` hook** - finally a reliable place for cross-mod initialization

The before and after tells the story:

```csharp
// APIVersion 1 - Harmony v1
using Harmony;

public class MyMod
{
    public static void OnLoad()
    {
        var harmony = HarmonyInstance.Create("com.example.mymod");
        harmony.PatchAll();
    }
}
```

```csharp
// APIVersion 2 - Harmony v2
using HarmonyLib;

public class MyMod : KMod.UserMod2
{
    public override void OnLoad(Harmony harmony)
    {
        harmony.PatchAll();
    }

    public override void OnAllModsLoaded(Harmony harmony, IReadOnlyList<KMod.Mod> mods)
    {
        // Safe place for cross-mod checks
    }
}
```

The `Harmony` instance is now passed in rather than created manually - Klei manages the lifecycle so patches can be cleanly unloaded if a mod is disabled.

## What This Means for Modders Today

If a tutorial references any of the following, it predates the Mergedown and should not be followed:

- `using Harmony;` (should be `using HarmonyLib;`)
- .NET 3.5 target (should be .NET Framework 4.7.1)
- `APIVersion: 1` or no APIVersion at all
- `HarmonyInstance.Create(...)` (the instance is now provided by the engine)

The current stack for any new mod:

| Component | Value |
|-|-|
| Runtime | .NET Framework 4.7.1 |
| Patching | Harmony 2.0 (`using HarmonyLib;`) |
| Entry point | `KMod.UserMod2` subclass |
| API version | `APIVersion: 2` in `mod_info.yaml` |
| DLC targeting | `supportedContent: ALL` unless you need DLC-specific logic |

When in doubt, target `supportedContent: ALL`. This tells the game your mod works with any combination of installed DLC. Only narrow this if your mod genuinely depends on or conflicts with specific expansion content.

---
← [[Community Resources|Community-Resources]] | [[Home]] | [[Home]] →
