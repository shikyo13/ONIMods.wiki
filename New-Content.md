# Creating New Items, Elements, and Creatures

## New Elements

ONI's element system is built on the **`SimHashes`** enum (every element has a unique hash), the **`ElementLoader`** static class, and YAML definition files in `StreamingAssets/elements/`. See [[Elements|Data-Elements]] for the full list of ~191 element IDs. Element properties include thermal conductivity, specific heat capacity, state transitions, hardness, viscosity, and sublimation behavior.

**Modifying existing elements** is straightforward via an `ElementLoader.Load` postfix (see [[Creating Buildings]]). **Adding entirely new elements** is substantially harder because you must extend the `SimHashes` enum, register with the native C++ simulation, and provide a `Substance` with rendering data. Most mods modify existing elements rather than adding new ones.

> **Critical pitfall:** `ElementLoader` is not available during early initialization. Never call `ElementLoader.FindElementByHash()` in static field initializers - use `SimHashes.Water.CreateTag()` instead.

## New Food Items

Food items implement **`IEntityConfig`** and use **`EdiblesManager.FoodInfo`** for nutritional properties:

```csharp
public class MyFoodConfig : IEntityConfig
{
    public const string ID = "MyCustomFood";

    public static readonly EdiblesManager.FoodInfo FOOD_INFO =
        new EdiblesManager.FoodInfo(
            ID, "",
            4000000f,       // 4000 kcal
            3,              // Quality: GREAT (-1=Awful, 0=Terrible, 1=Mediocre,
                            //          2=Good, 3=Great, 4=Amazing, 5=Wonderful)
            255.15f,        // Preserve temperature (K)
            277.15f,        // Rot temperature (K)
            2400f,          // Spoil time (seconds; 600 = 1 cycle)
            true);          // Can rot from age

    public string[] GetDlcIds() => DlcManager.AVAILABLE_ALL_VERSIONS;

    public GameObject CreatePrefab()
    {
        GameObject prefab = EntityTemplates.CreateLooseEntity(
            ID, "My Custom Food", "A delicious custom dish.",
            1f, false,
            Assets.GetAnim("mycustomfood_kanim"),
            "object", Grid.SceneLayer.Front,
            EntityTemplates.CollisionShape.RECTANGLE,
            0.8f, 0.4f, true);

        EntityTemplates.ExtendEntityToFood(prefab, FOOD_INFO);
        return prefab;
    }

    public void OnPrefabInit(GameObject inst) { }
    public void OnSpawn(GameObject inst) { }
}
```

Register a cooking recipe with:

```csharp
new ComplexRecipe(recipeId, inputs, outputs)
{
    time = 50f,
    description = "Cook a custom dish.",
    nameDisplay = ComplexRecipe.RecipeNameDisplay.Result,
    fabricators = new List<Tag> { CookingStationConfig.ID }
};
```

**Key recipe building IDs:** `CookingStation`, `GourmetCookingStation`, `MicrobeMusher`, `RockCrusher`, `MetalRefinery`, `GlassForge`, `Kiln`, `SupermaterialRefinery`, `Apothecary`. See [[Buildings|Data-Buildings]] for all building config IDs.

## New Creatures

Creatures use `IEntityConfig` combined with `EntityTemplates` helper methods for movement, health, diet, and reproduction:

```csharp
public class MyCreatureConfig : IEntityConfig
{
    public const string ID = "MyCreature";
    public const string EGG_ID = "MyCreatureEgg";
    public const string BASE_TRAIT_ID = "MyCreatureBaseTrait";

    public string[] GetDlcIds() => DlcManager.AVAILABLE_ALL_VERSIONS;

    public GameObject CreatePrefab()
    {
        GameObject prefab = EntityTemplates.CreatePlacedEntity(
            ID, "My Creature", "A custom creature.",
            50f, Assets.GetAnim("my_creature_kanim"),
            "idle_loop", Grid.SceneLayer.Creatures,
            width: 1, height: 1,
            new EffectorValues { amount = 0, radius = 0 },
            NOISE_POLLUTION.NONE);

        // Define diet: eats CO2, produces Petroleum
        Diet.Info[] dietInfos = new Diet.Info[]
        {
            new Diet.Info(
                new HashSet<Tag> { SimHashes.CarbonDioxide.CreateTag() },
                SimHashes.Petroleum.CreateTag(),
                TUNING.CREATURES.CALORIES_PER_KG_OF_ORE,
                TUNING.CREATURES.CONVERSION_EFFICIENCY.GOOD_1,
                null, 0, false, false)
        };

        EntityTemplates.ExtendEntityToBasicCreature(
            prefab,
            FactionManager.FactionID.Prey,
            BASE_TRAIT_ID,
            "FlyerNavGrid",    // or "WalkerNavGrid", "SwimmerNavGrid"
            NavType.Hover,     // or NavType.Floor, NavType.Swim
            32, 2f,            // Probing radius, move speed
            "Meat", 1,         // Death drop item, count
            true, false,       // Can drown, can crush
            253.15f, 373.15f); // Min/max lethal temperature

        EntityTemplates.ExtendEntityToWildCreature(prefab,
            TUNING.CREATURES.SPACE_REQUIREMENTS.TIER3,
            TUNING.CREATURES.LIFESPAN.TIER4);

        // Attach diet
        prefab.AddOrGetDef<CreatureCalorieMonitor.Def>().diet = new Diet(dietInfos);
        prefab.AddOrGetDef<SolidConsumerMonitor.Def>().diet = new Diet(dietInfos);

        return prefab;
    }

    public void OnPrefabInit(GameObject inst) { }
    public void OnSpawn(GameObject inst) { }
}
```

**Navigation types:** `NavType.Floor` (Hatch), `NavType.Hover` (Slickster, Puft), `NavType.Swim` (Pacu). **Nav grids:** `"WalkerNavGrid"`, `"FlyerNavGrid"`, `"SwimmerNavGrid"`, `"DreckoNavGrid"`.

**Key creature components:** `CreatureCalorieMonitor.Def` (hunger), `FertilityMonitor.Def` (egg laying), `IncubationMonitor.Def` (egg hatching), `OvercrowdingMonitor.Def` (crowding), `BabyMonitor.Def` (growing up). See [[Components|Data-Components]] for commonly used monitors.

## Kanim Animations

ONI uses **Klei Animation (kanim)** - a proprietary cut-out animation format consisting of three files per animation:

| File | Content |
|-|-|
| `name_0.png` | Texture atlas with all sprite pieces packed together |
| `name_build.bytes` | Build data mapping sprite names to atlas regions |
| `name_anim.bytes` | Animation banks with frame-by-frame transforms |

Place custom kanims in `YourMod/anim/assets/subfolder/` (files must be in a subfolder, not directly in `anim/`). Reference in code as `Assets.GetAnim("name_kanim")` - note the `_kanim` suffix.

**Common animation bank names for buildings:** `"idle"`, `"off"`, `"on"`, `"working_pre"`, `"working_loop"`, `"working_pst"`, `"broken"`. **For creatures:** `"idle_loop"`, `"walk_pre"`, `"walk_loop"`, `"eat_pre"`, `"eat_loop"`. **For items:** `"object"` (single static frame).

### Tools for Creating Kanims

- **Kanim Explorer** (github.com/romen-h/kanim-explorer) - best current GUI tool for viewing, editing, and creating kanim files. Supports SCML import/export
- **kanimal-SE** (github.com/skairunner/kanimal-SE) - CLI converter between kanim and Spriter SCML format
- **kparser** (github.com/daviscook477/kparser) - original Java converter, established the kanim-to-SCML workflow

**Workflow:** Extract existing kanim -> edit in Spriter (free 2D animation tool) -> convert back with kanimal-SE -> place output files in mod's `anim/assets/` folder.

### Conversion Commands

**Extract game animation (kanim to Spriter):**

```bash
kanimal-cli.exe scml --output <folder> <texture_0.png> <build.bytes> <anim.bytes>
```

**Build mod animation (Spriter to kanim):**

```bash
kanimal-cli.exe kanim <file.scml> --output <folder> --interpolate
```

### Critical Constraints

1. **No bones** - kanim format does not support skeletal animation; use sprite-based animation only
2. **No non-linear tweens** - only linear interpolation between keyframes
3. **Never resize sprites** - do not resize or move sprite contents within their bounding box
4. **33ms frame duration** - set frame duration to 33ms with snapping enabled in Spriter
5. **Always include anim.bytes** - even static graphics (like building artwork) need an anim.bytes file

### Mod Animation Folder Structure

Place animation files in your mod's anim folder:

```
<mod>/anim/assets/<animname>/<animname>_0.png
<mod>/anim/assets/<animname>/<animname>_build.bytes
<mod>/anim/assets/<animname>/<animname>_anim.bytes
```

### Animation Tips

- Use existing game kanims as reference - extract them with kanimal-SE first
- Symbol names in the build file must match what the game code expects
- Banks define animation sequences (e.g., "idle", "working", "off")
- Each bank can have multiple frames with different symbol visibility

---
← [[Creating Buildings]] | [[Home]] | [[UI Modding]] →
