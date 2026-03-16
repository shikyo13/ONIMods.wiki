# Debugging and Testing ONI Mods

> **Tip:** The [[Game Data Index|Game-Data-Index]] has pre-extracted tables for elements, buildings, skills, and more. Check there before decompiling.

## Log File Locations

| Platform | Path |
|-|-|
| Windows | `%APPDATA%\..\LocalLow\Klei\Oxygen Not Included\Player.log` |
| macOS | `~/Library/Application Support/unity.Klei.Oxygen Not Included/Player.log` |
| Linux | `~/.config/unity3d/Klei/Oxygen Not Included/Player.log` |

The log is **overwritten on each launch** - capture it before restarting. Crash dumps go to `%APPDATA%\..\Local\Temp\Klei\Oxygen Not Included\Crashes`.

## Logging From Your Mod

```csharp
// Standard Unity logging (always works)
Debug.Log("MyMod: Info message");
Debug.LogWarning("MyMod: Warning");
Debug.LogError("MyMod: Error");
Debug.LogException(ex);

// PLib logging (adds mod name prefix automatically)
PUtil.LogDebug("Debug message");
PUtil.LogWarning("Warning");
PUtil.LogError("Error");
```

## Enabling Debug Mode

Create an empty file named **`debug_enable.txt`** in `OxygenNotIncluded_Data/` and restart the game. Key debug hotkeys:

- **Backspace** - open debug tools
- **Ctrl+F4** - Instant Build Mode (free, instant construction)
- **Ctrl+F2** - spawn duplicant
- **Alt+M** - reload mods (limited hot-reload)
- **Alt+Z** - super speed
- **Alt+F1** - toggle UI

## Unity Explorer

**UnityExplorer** (github.com/sinai-dev/UnityExplorer) is invaluable for runtime inspection: browse all GameObjects, inspect/modify component properties live, execute C# in an in-game console, and click UI elements to inspect them. Install as a BepInEx plugin.

## Common Error Patterns and Solutions

| Error | Cause | Solution |
|-|-|-|
| `NullReferenceException` in patches | Method signature changed after game update | Re-decompile latest `Assembly-CSharp.dll`, update parameter names |
| `Parameter 'X' not found in method` | Harmony can't match parameter name | Update patch parameter names to match current decompiled code |
| `MissingMethodException` | Referenced method removed or signature changed | Recompile against current game DLLs |
| `TypeLoadException` | Wrong version of referenced assemblies | Ensure all references point to current game's Managed folder |
| `First anim file needs to be non-null` | Building animation not set correctly | Verify `anim` parameter in `CreateBuildingDef()` matches actual kanim files |

## Debugging Harmony Patches

Use `[HarmonyDebug]` on a patch class to log only that patch's IL manipulation, or set `Harmony.DEBUG = true;` globally (creates `harmony.log.txt` on Desktop). Use **Finalizer** patches to catch and log exceptions:

```csharp
static Exception Finalizer(Exception __exception)
{
    if (__exception != null)
        Debug.LogError($"[MyMod] Exception: {__exception}");
    return __exception;
}
```

## Testing Workflow

1. Use **`mods/dev/`** folder for active development - mods here always load
2. Use **Ctrl+F4** (Instant Build) to quickly test building mods
3. Keep a test save that exercises your mod's features
4. Use **`PUtil.InitLibrary(true)`** to log your mod's version for confirming the correct DLL loaded
5. Start with `Debug.Log` everywhere, then remove when stable

---
← [[Mod Configuration]] | [[Home]] | [[Publishing]] →
