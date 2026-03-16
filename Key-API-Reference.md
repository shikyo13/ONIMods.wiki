# Key API Reference

## GameTags

`GameTags` contains `Tag` constants for categorizing entities:

```csharp
GameTags.Edible, GameTags.Medicine, GameTags.BuildableAny
GameTags.Solid, GameTags.Liquid, GameTags.Gas
GameTags.Metal, GameTags.RefinedMetal
GameTags.Creature, GameTags.LightSource, GameTags.Operational

// Usage
gameObject.GetComponent<KPrefabID>().HasTag(GameTags.Edible);
gameObject.GetComponent<KPrefabID>().AddTag(myTag);

// Custom tags
public static readonly Tag MyTag = TagManager.Create("MyModTag");
```

## Db Class - The Game Database Singleton

```csharp
Db db = Db.Get();

db.Techs               // Tech tree entries
db.TechItems           // Individual tech items
db.Skills              // Duplicant skills
db.Effects             // Buff/debuff effects
db.ChoreTypes          // Errand types
db.RoomTypes           // Room definitions
db.Amounts             // Trackable amounts (Stress, Calories, etc.)
db.BuildingStatusItems // Building status indicators
db.CreatureStatusItems // Creature status indicators
db.Accessories         // Duplicant accessories
db.Personalities       // Duplicant personalities
```

See [[Game Data Index|Game-Data-Index]] for full tables of all these databases.

## StatusItems

Status items are tracked in `Db.BuildingStatusItems` and `Db.CreatureStatusItems` (see [[Building Status Items|Data-Building-StatusItems]] and [[Creature Status Items|Data-Creature-StatusItems]] for full lists).

```csharp
var myStatus = new StatusItem(
    "MyStatusId", "BUILDING", "",
    StatusItem.IconType.Info,
    NotificationType.Neutral,
    false, OverlayModes.None.ID);

myStatus.resolveStringCallback = (str, data) =>
    str.Replace("{0}", "some value");

selectable.AddStatusItem(myStatus, null);
```

## Assets Class

```csharp
Assets.GetAnim("my_anim_kanim");     // Get animation file
Assets.GetPrefab(tag);               // Get prefab by tag
Assets.GetSprite("my_sprite_name");  // Get UI sprite
Assets.GetBuildingDef("BuildingId"); // Get building definition
```

## TUNING Namespace

All game balance constants organized in nested classes:

```csharp
TUNING.BUILDINGS.CONSTRUCTION_TIME_SECONDS.TIER3  // 60 seconds
TUNING.BUILDINGS.CONSTRUCTION_MASS_KG.TIER3       // float[] { 200f }
TUNING.BUILDINGS.HITPOINTS.TIER2                   // 50
TUNING.CREATURES.LIFESPAN.TIER4
TUNING.CREATURES.CALORIES_PER_KG_OF_ORE
TUNING.FOOD.FOOD_CALORIES_PER_CYCLE
TUNING.DUPLICANTSTATS.STANDARD
TUNING.EQUIPMENT.SUITS
```

## Strings and Localization

The `STRINGS` class hierarchy mirrors game entities. Search for in-game text to find code names - "Wheezewort" maps to `STRINGS.CREATURES.SPECIES.COLDBREATHER.NAME`, revealing the code name "Coldbreather".

```csharp
// Register strings for a custom building
Strings.Add("STRINGS.BUILDINGS.PREFABS.MYBUILDINGID.NAME", "My Building");
Strings.Add("STRINGS.BUILDINGS.PREFABS.MYBUILDINGID.DESC", "Description.");
Strings.Add("STRINGS.BUILDINGS.PREFABS.MYBUILDINGID.EFFECT", "Effect text.");

// PLib localization
new PLocalization().Register();
```

Translation files go in `strings/` as `.po` files named by language code (e.g., `zh-CN.po`).

## Event System - GameHashes

ONI uses a hash-based messaging system for game events:

```csharp
// Subscribe
gameObject.Subscribe((int)GameHashes.OperationalChanged, OnOperationalChanged);
gameObject.Subscribe((int)GameHashes.OnStorageChange, OnStorageChange);

// Common GameHashes
GameHashes.OperationalChanged    // Building operational state changed
GameHashes.OnStorageChange       // Storage contents changed
GameHashes.ActiveChanged         // Active state changed
GameHashes.LogicEvent            // Automation signal received
GameHashes.RefreshUserMenu       // User menu needs refresh
GameHashes.TagsChanged           // Entity tags changed
GameHashes.CopySettings          // Settings being copied
GameHashes.StatusChange          // Status indicator changed
GameHashes.BuildingActivated     // Building toggled on/off

// Trigger
gameObject.Trigger((int)GameHashes.OperationalChanged, data);

// Unsubscribe
gameObject.Unsubscribe(handleId);
```

## SimHashes - Element Identifiers

```csharp
SimHashes.Water, SimHashes.DirtyWater, SimHashes.SaltWater
SimHashes.Oxygen, SimHashes.CarbonDioxide, SimHashes.Hydrogen
SimHashes.Iron, SimHashes.Copper, SimHashes.Steel
SimHashes.Sand, SimHashes.Regolith, SimHashes.Obsidian

// Convert to Tag
SimHashes.Water.CreateTag()
```

See [[Elements|Data-Elements]] for all SimHash IDs.

## Entity Component System Essentials

ONI uses a component architecture on Unity's `GameObject` system:

```csharp
// Base class - use instead of MonoBehaviour
public class MyComponent : KMonoBehaviour
{
    [Serialize] public float myValue;  // Automatically saved/loaded

    protected override void OnPrefabInit() { }  // Called on instantiation
    protected override void OnSpawn() { }        // Called when entering world
    protected override void OnCleanUp() { }      // Called on destruction
}

// Key utility methods
gameObject.AddOrGet<T>()           // Add component or get existing
Grid.PosToCell(position)           // World position → cell index
Grid.CellToPos(cell)               // Cell index → world position
Grid.Element[cell]                 // Element at cell
Grid.Temperature[cell]             // Temperature at cell
Grid.Mass[cell]                    // Mass at cell
```

## Common Interfaces

- **`IBuildingConfig`**: `CreateBuildingDef()`, `ConfigureBuildingTemplate()`, `DoPostConfigureComplete()`
- **`IEntityConfig`**: `CreatePrefab()`, `OnPrefabInit()`, `OnSpawn()`, `GetDlcIds()`
- **`KMod.UserMod2`**: `OnLoad(Harmony)`, `OnAllModsLoaded(Harmony, IReadOnlyList<Mod>)`

## Key Serialization Pattern

```csharp
[SerializationConfig(MemberSerialization.OptIn)]
public class MyComponent : KMonoBehaviour
{
    [Serialize] public float savedValue;
    [Serialize] public string savedString;

    protected override void OnSpawn()
    {
        base.OnSpawn();
        // savedValue and savedString are already deserialized here
    }
}
```

---

← [[Gotchas]] | [[Home]] | [[Community Resources|Community-Resources]] →
