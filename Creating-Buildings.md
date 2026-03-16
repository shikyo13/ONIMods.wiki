# Creating Buildings

## Creating new buildings from scratch

Every custom building requires a class implementing **`IBuildingConfig`** with three methods: `CreateBuildingDef()`, `ConfigureBuildingTemplate()`, and `DoPostConfigureComplete()`. You also need Harmony patches to register strings, add the building to the build menu, and assign it to a research node.

### Complete building template

```csharp
using TUNING;
using UnityEngine;
using System.Collections.Generic;

namespace MyMod
{
    public class MyCustomBuildingConfig : IBuildingConfig
    {
        public const string ID = "MyCustomBuilding";

        public override BuildingDef CreateBuildingDef()
        {
            BuildingDef def = BuildingTemplates.CreateBuildingDef(
                id:                     ID,
                width:                  2,
                height:                 3,
                anim:                   "mybuilding_kanim",
                hitpoints:              BUILDINGS.HITPOINTS.TIER2,          // 50 HP
                construction_time:      BUILDINGS.CONSTRUCTION_TIME_SECONDS.TIER3, // 60s
                construction_mass:      BUILDINGS.CONSTRUCTION_MASS_KG.TIER3,      // 200kg
                construction_materials: MATERIALS.ALL_METALS,
                melting_point:          BUILDINGS.MELTING_POINT_KELVIN.TIER2,       // 2400K
                build_location_rule:    BuildLocationRule.OnFloor,
                decor:                  BUILDINGS.DECOR.PENALTY.TIER2,
                noise:                  NOISE_POLLUTION.NOISY.TIER2
            );

            // Power consumption
            def.RequiresPowerInput = true;
            def.EnergyConsumptionWhenActive = 240f;
            def.PowerInputOffset = new CellOffset(0, 0);

            // Liquid pipe input
            def.InputConduitType = ConduitType.Liquid;
            def.UtilityInputOffset = new CellOffset(0, 0);

            // Liquid pipe output
            def.OutputConduitType = ConduitType.Liquid;
            def.UtilityOutputOffset = new CellOffset(1, 0);

            // Automation port
            def.LogicInputPorts = LogicOperationalController.CreateSingleInputPortList(
                new CellOffset(0, 0));

            // Thermal properties
            def.ExhaustKilowattsWhenActive = 0.5f;
            def.SelfHeatKilowattsWhenActive = 2.0f;
            def.Overheatable = true;
            def.OverheatTemperature = 348.15f;  // 75°C

            // Misc
            def.Floodable = false;
            def.Entombable = true;
            def.ViewMode = OverlayModes.LiquidConduits.ID;
            def.AudioCategory = "HollowMetal";
            def.PermittedRotations = PermittedRotations.Unrotatable;

            return def;
        }

        public override void ConfigureBuildingTemplate(GameObject go, Tag prefab_tag)
        {
            // See [[Rooms|Data-Rooms]] for room type requirements.
            go.GetComponent<KPrefabID>().AddTag(
                RoomConstraints.ConstraintTags.IndustrialMachinery);

            // Storage
            Storage storage = go.AddOrGet<Storage>();
            storage.showInUI = true;
            storage.capacityKg = 200f;
            storage.SetDefaultStoredItemModifiers(Storage.StandardSealedStorage);

            // Pipe input consumer
            ConduitConsumer consumer = go.AddOrGet<ConduitConsumer>();
            consumer.conduitType = ConduitType.Liquid;
            consumer.consumptionRate = 10f;
            consumer.capacityKG = 200f;
            consumer.wrongElementResult = ConduitConsumer.WrongElementResult.Dump;
            consumer.forceAlwaysSatisfied = true;

            // Pipe output dispenser
            ConduitDispenser dispenser = go.AddOrGet<ConduitDispenser>();
            dispenser.conduitType = ConduitType.Liquid;
            dispenser.elementFilter = new SimHashes[] { SimHashes.DirtyWater };
            dispenser.invertElementFilter = false;

            // Element conversion (Water → Oxygen + Hydrogen)
            ElementConverter converter = go.AddOrGet<ElementConverter>();
            converter.consumedElements = new ElementConverter.ConsumedElement[]
            {
                new ElementConverter.ConsumedElement(new Tag("Water"), 1.0f)
            };
            converter.outputElements = new ElementConverter.OutputElement[]
            {
                new ElementConverter.OutputElement(0.888f, SimHashes.Oxygen, 0, false,
                    true, 0f, 0.5f, 1f, byte.MaxValue, 0),
                new ElementConverter.OutputElement(0.112f, SimHashes.Hydrogen, 0, false,
                    false, 0f, 0.5f, 1f, byte.MaxValue, 0)
            };
            // See [[Elements|Data-Elements]] for all element IDs.
        }

        public override void DoPostConfigureComplete(GameObject go)
        {
            go.AddOrGet<LogicOperationalController>();
            go.AddOrGetDef<PoweredActiveController.Def>();
        }
    }
}
```

### TUNING constant tiers reference

```
HITPOINTS:          TIER0=10  TIER1=30  TIER2=50  TIER3=100  TIER4=250
CONSTRUCTION_TIME:  TIER0=3   TIER1=10  TIER2=30  TIER3=60   TIER4=120  TIER5=180
CONSTRUCTION_MASS:  TIER0=25  TIER1=50  TIER2=100 TIER3=200  TIER4=400  TIER5=800
MELTING_POINT:      TIER0=800 TIER1=1600 TIER2=2400 TIER3=9999
```

**Material arrays:** `MATERIALS.RAW_MINERALS`, `MATERIALS.ALL_METALS`, `MATERIALS.REFINED_METALS`, `MATERIALS.PLASTICS`, `MATERIALS.TRANSPARENTS`

**BuildLocationRule values:** `OnFloor`, `OnCeiling`, `OnWall`, `Anywhere`, `Tile`, `Conduit`, `NotInTiles`, `Behind`, `BuildingAttachPoint`

### Registering the building - strings, build menu, and tech tree

```csharp
[HarmonyPatch(typeof(GeneratedBuildings), "LoadGeneratedBuildings")]
public static class RegisterBuilding_Patch
{
    public static void Prefix()
    {
        // Register display strings
        Strings.Add(
            $"STRINGS.BUILDINGS.PREFABS.{MyCustomBuildingConfig.ID.ToUpperInvariant()}.NAME",
            UI.FormatAsLink("My Custom Building", MyCustomBuildingConfig.ID));
        Strings.Add(
            $"STRINGS.BUILDINGS.PREFABS.{MyCustomBuildingConfig.ID.ToUpperInvariant()}.DESC",
            "A custom building that processes water.");
        Strings.Add(
            $"STRINGS.BUILDINGS.PREFABS.{MyCustomBuildingConfig.ID.ToUpperInvariant()}.EFFECT",
            "Converts Water into Oxygen and Hydrogen.");

        // Add to build menu - categories: "Base", "Oxygen", "Power", "Food",
        // "Plumbing", "HVAC", "Refining", "Medical", "Furniture", "Equipment",
        // "Utilities", "Automation", "Shipping", "Rocketry"
        // See [[Buildings|Data-Buildings]] for building IDs and tech tree placement.
        ModUtil.AddBuildingToPlanScreen("Oxygen", MyCustomBuildingConfig.ID);
    }
}

[HarmonyPatch(typeof(Db), "Initialize")]
public static class AddToTechTree_Patch
{
    public static void Postfix()
    {
        Db.Get().Techs.Get("ImprovedOxygen")
            .unlockedItemIDs.Add(MyCustomBuildingConfig.ID);
    }
}
```

### Power generator pattern

For buildings that generate power instead of consuming it:

```csharp
// In CreateBuildingDef:
def.GeneratorWattageRating = 600f;
def.GeneratorBaseCapacity = 2000f;
def.RequiresPowerOutput = true;
def.PowerOutputOffset = new CellOffset(0, 0);

// In ConfigureBuildingTemplate:
EnergyGenerator.Formula formula = default;
formula.inputs = new EnergyGenerator.InputItem[]
{
    new EnergyGenerator.InputItem(new Tag("Carbon"), 1f, 600f)
};
formula.outputs = new EnergyGenerator.OutputItem[]
{
    new EnergyGenerator.OutputItem(SimHashes.CarbonDioxide, 0.02f, false,
        new CellOffset(0, 1), 383.15f)
};
go.AddOrGet<EnergyGenerator>().formula = formula;
```

---
← [[Gameplay Tweaks]] | [[Home]] | [[New Content]] →
