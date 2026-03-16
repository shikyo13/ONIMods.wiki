# Harmony Patching

## Harmony patching - the core modding technique

### Fundamentals

ONI ships **Harmony 2.0.4.0**. Import with `using HarmonyLib;` (never the old `using Harmony;`). Mods do not bundle their own `0Harmony.dll` - the game provides it.

**Attribute-based patching** (most common):
```csharp
[HarmonyPatch(typeof(TargetClass), "MethodName")]
// or with parameter types for overloaded methods:
[HarmonyPatch(typeof(TargetClass), "MethodName", new Type[] { typeof(int), typeof(string) })]
// or using nameof for compile-time safety:
[HarmonyPatch(typeof(TargetClass), nameof(TargetClass.MethodName))]
```

**Manual patching** (for dynamic targets):
```csharp
var original = typeof(ManualGeneratorConfig).GetMethod("CreateBuildingDef");
var postfix = typeof(MyPatch).GetMethod("Postfix");
harmony.Patch(original, postfix: new HarmonyMethod(postfix));
```

### Prefix patches - run before the original method

Prefixes can inspect/modify arguments, skip the original entirely (return `false`), or set the return value early. All patch methods must be `static`.

**Injected parameters:**
- `__instance` - the object instance (`this`) for instance methods
- `__result` - the return value (use `ref` to set it)
- `__state` - data passed from prefix to postfix
- Named parameters matching original method parameters (use `ref` to modify)
- `___privateFieldName` - access private fields (three underscores + field name)

**Example - modifying a return value and skipping the original:**
```csharp
[HarmonyPatch(typeof(SomeClass), "GetValue")]
public static class SomeClass_GetValue_Patch
{
    public static bool Prefix(ref float __result)
    {
        __result = 42f;   // Set the return value
        return false;      // Skip the original method
    }
}
```

**Real ONI example - suppressing camera setup:**
```csharp
[HarmonyPatch(typeof(CameraController), "OnPrefabInit")]
public static class CameraController_OnPrefabInit_Patch
{
    public static bool Prefix()
    {
        return false; // Skip the entire original method
    }
}
```

### Postfix patches - run after the original method

Postfixes always run (even if a prefix skipped the original) and are the **preferred patch type** for mod compatibility.

**Real ONI example - changing Manual Generator wattage from 400W to 600W:**
```csharp
[HarmonyPatch(typeof(ManualGeneratorConfig), "CreateBuildingDef")]
public static class ManualGeneratorConfig_CreateBuildingDef_Patch
{
    public static void Postfix(BuildingDef __result)
    {
        __result.GeneratorWattageRating = 600f;
    }
}
```

**Real ONI example - enriching geyser tooltips with average output:**
```csharp
[HarmonyPatch(typeof(Geyser), nameof(Geyser.GetDescriptors))]
public static class Geyser_GetDescriptors_Patch
{
    public static void Postfix(Geyser __instance, ref List<Descriptor> __result)
    {
        var studyable = __instance.GetComponent<Studyable>();
        if (studyable != null && studyable.Studied)
        {
            float emitRate = __instance.configuration.GetEmitRate() * 1000f;
            float onDuration = __instance.configuration.GetOnDuration();
            float iterLen = __instance.configuration.GetIterationLength();
            float avgOutput = emitRate * (onDuration / iterLen);
            __result.Add(new Descriptor(
                $"Average Output: {avgOutput:F1} g/s",
                $"Calculated average continuous output"));
        }
    }
}
```

### Transpiler patches - IL code manipulation

Transpilers rewrite the method's CIL bytecode at patch time. They run **once**, add no runtime overhead, and compose with other transpilers. Use them when you need to change logic **in the middle** of a method.

```csharp
using System.Collections.Generic;
using System.Reflection.Emit;

[HarmonyPatch(typeof(ClusterMapScreen), nameof(ClusterMapScreen.OnKeyDown))]
public static class ClusterMapScreen_OnKeyDown_Patch
{
    static IEnumerable<CodeInstruction> Transpiler(IEnumerable<CodeInstruction> instructions)
    {
        var codes = new List<CodeInstruction>(instructions);
        bool patched = false;

        for (int i = 0; i < codes.Count; i++)
        {
            // Find the float constant 50f (default max zoom) and replace it
            if (codes[i].opcode == OpCodes.Ldc_R4 && (float)codes[i].operand == 50f)
            {
                codes[i].operand = 150f;  // New max zoom
                patched = true;
            }
        }

        if (!patched)
            Debug.LogWarning("[MyMod] Transpiler failed - game version may have changed.");

        return codes;
    }
}
```

**When to use transpilers vs prefix/postfix:**

- Change return value - **Postfix** with `ref __result`
- Change arguments - **Prefix** with `ref` parameters
- Skip method entirely - **Prefix** returning `false`
- Modify logic **mid-method** - **Transpiler**
- Change a specific constant deep inside a method - **Transpiler**

### Finding methods to patch with decompilers

Open `Assembly-CSharp.dll` in ILSpy or dnSpy and use these strategies:

1. **Search by keyword** - search for "calories", "stress", "wattage" to find relevant code
2. **Follow UI strings** - search for in-game text like "Wheezewort" to find the code name ("Coldbreather")
3. **Look at `*Config` classes** - every building has a `[BuildingName]Config.cs` with `CreateBuildingDef()`
4. **Browse TUNING namespace** - all balance constants are organized here
5. **Check existing mods on GitHub** - search for similar functionality

**Commonly patched methods:**

| Class.Method | Purpose |
|-|-|
| `Db.Initialize()` | Register buildings, techs, traits, strings |
| `GeneratedBuildings.LoadGeneratedBuildings()` | Add buildings to build menus |
| `*Config.CreateBuildingDef()` | Modify building stats |
| `*Config.ConfigureBuildingTemplate()` | Modify building components |
| `ElementLoader.Load()` | Modify element properties |
| `Immigration.*` | Printing pod / duplicant selection |
| `MinionConfig.CreatePrefab()` | Duplicant stats and traits |

The [[Game Data Index|Game-Data-Index]] lists IDs for all major game databases.

### Harmony best practices

**Prefer Postfix over destructive Prefix** - postfixes compose naturally across mods. Returning `false` from a prefix blocks all subsequent prefixes and the original method.

**Use unique Harmony IDs** following reverse domain notation: `"com.myname.mymod"`. In ONI's built-in system, the ID defaults from `staticID` in `mod.yaml`.

**Always wrap patch logic in try/catch** - uncaught exceptions in patches crash the game:
```csharp
[HarmonyPatch(typeof(SomeClass), "SomeMethod")]
public static class SafePatch
{
    public static void Postfix(SomeClass __instance)
    {
        try
        {
            var component = __instance.GetComponent<SomeComponent>();
            if (component == null) return;
            // ... patch logic ...
        }
        catch (System.Exception e)
        {
            Debug.LogError($"[MyMod] Error in patch: {e}");
        }
    }
}
```

**Use `Prepare()` to conditionally skip patches:**
```csharp
[HarmonyPatch(typeof(SomeClass), "SomeMethod")]
public static class ConditionalPatch
{
    static bool Prepare() => MyModConfig.FeatureEnabled;
    static void Postfix() { /* ... */ }
}
```

**Priority system** for ordering patches: `Priority.First` (0) through `Priority.Last` (900), with `Priority.Normal` (400) as default. Apply with `[HarmonyPriority(Priority.High)]`.

**Debug Harmony patches** by setting `Harmony.DEBUG = true;` (creates `harmony.log.txt` on Desktop) or use the `[HarmonyDebug]` attribute on a specific patch class.

---
← [[Mod Structure]] | [[Home]] | [[Gameplay Tweaks]] →
