# ONI Modding Gotchas

A categorized collection of common pitfalls and their solutions.

## Harmony

- `using HarmonyLib;` - never `using Harmony;` (v1 is dead)
- All patch methods must be `static`
- `__result` needs the `ref` keyword in a postfix to modify the return value
- Prefix returning `false` skips the original + all other prefixes - use sparingly
- `base.OnLoad(harmony)` calls `PatchAll()` - don't double-patch
- `___privateField` (3 underscores) to access private fields - easy to miscount
- Patching overloaded methods requires `new Type[] { ... }` in the `[HarmonyPatch]` attribute
- Protected methods (e.g., `OnCompleteWork`) - use string `"OnCompleteWork"` in HarmonyPatch, not `nameof()`

## KSerialization

- Forgetting `[Serialize]` = field silently lost on save/load
- Use `[SerializationConfig(MemberSerialization.OptIn)]` on the class
- `LocString` fields must be `public static` (not `readonly`) for ONI's string registration to find them

## UI / Unity

- `new GameObject()` only has `Transform` - must `AddComponent<Image>()` (or any UI component) before `GetComponent<RectTransform>()` will return non-null
- TMP and Image can't share a GameObject - TMP requires its own child GO under the Image GO
- `KCanvasScaler.UIScalePrefKey` = `"UIScalePref"` - game stores UI scale as percentage float (100 = 1x). Read via `KPlayerPrefs.GetFloat()`, divide by 100
- `KPlayerPrefs` lives in `Assembly-CSharp-firstpass.dll`, not `Assembly-CSharp.dll` - decompile from the right assembly

## Game Lifecycle

- `OnPrefabInit` runs during prefab setup (no world yet); `OnSpawn` runs when placed - don't access `Grid` in `OnPrefabInit`
- `Db.Initialize()` postfix is the correct hook for adding buildings to tech tree - too early and `Techs` doesn't exist. See [[Buildings|Data-Buildings]] for building-to-tech mappings.
- Game DLLs change every update - always decompile the latest `Assembly-CSharp.dll`

## Common Mistakes

- `<Private>false</Private>` on ALL game refs or your mod ships 50 MB of duplicates
- `AddOrGet<T>()` is idempotent; raw `AddComponent<T>()` can create duplicates silently
- `System.Action` shadowed by `UnityEngine.PlayerLoop.Action` struct - fully qualify `System.Action` in files that use PlayerLoop types or lambda delegates in certain contexts

## Unity 6 Testing Branch Gotchas

These apply only to the Unity 6 testing branch of ONI:

- `ImageConversionModule.dll` references `netstandard 2.1` → CS1705 against `net471`. Use reflection for `LoadImage`/`EncodeToPNG` instead of direct reference.
- `TMP_Text.ForceMeshUpdate()` parameterless overload removed - use reflection to probe for the available signature
- `TMP_InputField.DeactivateInputField()` removed - vanilla `KScreenManager.OnKeyDown` crashes on every input event if a screen references it. Call `KScreenManager.Instance.DisableInput(true)` to gate input dispatch.
- Game font missing `\u2713`/`\u2717` (checkmark/cross) - use ASCII alternatives
- PLib 4.19.0 `PComboBox` crashes on `TMPro.FaceInfo` (type moved in Unity 6 TMP) - upstream PLib bug, no mod-side fix

---

← [[Publishing]] | [[Home]] | [[Key API Reference|Key-API-Reference]] →
