# UI Modding Techniques

## ONI's UI Framework

ONI wraps Unity's UGUI system in Klei-specific classes. The key base classes are:

- **`KScreen`** - base class for all screens, with lifecycle methods `OnPrefabInit`, `OnActivate`, `OnDeactivate`, `OnKeyDown`
- **`KModal`** - modal dialog that blocks input to screens beneath it
- **`KButton`**, **`KScrollRect`**, **`LocText`** - Klei wrappers for buttons, scrolling, and localized text
- **`DetailsScreen`** - the right-side panel showing selected entity details, hosts side screens
- **`OverlayScreen`** - manages overlay modes (temperature, power, plumbing)
- **`ScreenManager`** - manages the active screen stack

See [[Components|Data-Components]] for commonly used game component types.

## Modifying Existing UI

Patch the target screen's lifecycle methods and navigate the Transform hierarchy:

```csharp
[HarmonyPatch(typeof(SomeUIScreen), "OnPrefabInit")]
public static class SomeUIScreen_Patch
{
    static void Postfix(SomeUIScreen __instance)
    {
        var panel = __instance.gameObject.transform.Find("SomePanel");
        // Add new buttons, labels, etc. to the panel
    }
}
```

## Adding a Custom Side Screen for Buildings

```csharp
[HarmonyPatch(typeof(DetailsScreen), "OnPrefabInit")]
public static class DetailsScreen_Patch
{
    static void Postfix()
    {
        PUIUtils.AddSideScreenContent<MyCustomSideScreen>();
    }
}

public class MyCustomSideScreen : SideScreenContent
{
    protected override void OnPrefabInit()
    {
        base.OnPrefabInit();
        var panel = new PPanel("MainPanel")
        {
            Direction = PanelDirection.Vertical,
            Alignment = TextAnchor.MiddleCenter
        };
        panel.AddChild(new PLabel("MyLabel") { Text = "Hello" });
        ContentContainer = panel.AddTo(gameObject, 0);
    }

    public override bool IsValidForTarget(GameObject target)
    {
        return target.GetComponent<MyBuildingComponent>() != null;
    }

    public override void SetTarget(GameObject target)
    {
        base.SetTarget(target);
        // Update UI with target's data
    }
}
```

> **Note:** `SetTarget` is called on the very first selection *before* `OnPrefabInit` runs - handle null cases in your code.

## Adding Custom Overlays

```csharp
public class MyOverlay : OverlayModes.Mode
{
    public static readonly HashedString ID = "MyCustomOverlay";
    public override HashedString ViewMode() => ID;
    public override string GetSoundName() => "Temperature";
    public override void Enable() { /* Setup visualization */ }
    public override void Disable() { /* Cleanup */ }
    public override void Update() { /* Per-frame update */ }
}
```

Register by patching `OverlayScreen.OnPrefabInit` and adding your mode to its overlay modes list.

## PLib UI Components

PLib provides a builder-pattern UI system matching the game's visual style: **`PPanel`** (layout), **`PLabel`** (text), **`PButton`** (button), **`PTextField`** (input), **`PCheckBox`** (toggle), **`PSliderSingle`** (slider), **`PScrollPane`** (scrolling), **`PDialog`** (dialog window). All use `.AddTo(parent, index)` to attach to the hierarchy.

## Standalone Canvas (ScreenSpaceOverlay)

For HUD elements independent of the game's screen stack, create your own Canvas:

```csharp
var canvasGO = new GameObject("MyCanvas");
var canvas = canvasGO.AddComponent<Canvas>();
canvas.renderMode = RenderMode.ScreenSpaceOverlay;
canvas.sortingOrder = 100;  // above game UI

var scaler = canvasGO.AddComponent<CanvasScaler>();
scaler.uiScaleMode = CanvasScaler.ScaleMode.ScaleWithScreenSize;
scaler.referenceResolution = new Vector2(1920, 1080);
scaler.matchWidthOrHeight = 0.5f;

canvasGO.AddComponent<GraphicRaycaster>();
```

**Key gotchas:**
- `new GameObject()` only has `Transform`. You must `AddComponent<Image>()` (or any UI component) before `GetComponent<RectTransform>()` returns non-null - `Image` auto-adds a `RectTransform`.
- `TextMeshProUGUI` and `Image` cannot share the same GameObject - TMP needs its own child GO.
- To respect the game's UI Scale slider: read `KPlayerPrefs.GetFloat(KCanvasScaler.UIScalePrefKey)` (stored as percentage, 100 = 1x), divide by 100, then adjust your `CanvasScaler.referenceResolution` by dividing the base resolution by that scale factor.
- `KCanvasScaler` uses `ConstantPixelSize` mode with a stepped resolution scale. If you use `ScaleWithScreenSize`, you handle resolution adaptation automatically but need to incorporate `userScale` manually via the reference resolution trick.

## Localization with .po Files

ONI uses `LocString` fields for localizable text. Fields must be `public static` (not `readonly`):

```csharp
public static class STRINGS
{
    public static class MYMOD
    {
        public static LocString LABEL = "My Label";
    }
}
```

Load translations from `.po` files using `Localization.RegisterForTranslation(typeof(STRINGS))` in your mod's `OnLoad`, then place `<locale>.po` files in a `translations/` folder inside your mod directory.

---
← [[New Content]] | [[Home]] | [[Mod Configuration]] →
