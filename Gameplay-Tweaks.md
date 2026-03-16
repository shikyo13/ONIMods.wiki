# Gameplay Tweaks

## Gameplay tweaks with concrete examples

### Modifying building stats via postfix

The cleanest approach patches the building's `CreateBuildingDef()` and modifies the returned `BuildingDef`:

```csharp
// Double battery capacity
[HarmonyPatch(typeof(BatteryConfig), "CreateBuildingDef")]
public static class BatteryConfig_Patch
{
    public static void Postfix(BuildingDef __result)
    {
        __result.GeneratorBaseCapacity = 20000f;  // Was 10000f
    }
}

// Make Electrolyzer produce more oxygen
[HarmonyPatch(typeof(ElectrolyzerConfig), "CreateBuildingDef")]
public static class ElectrolyzerConfig_Patch
{
    public static void Postfix(BuildingDef __result)
    {
        __result.EnergyConsumptionWhenActive = 100f;  // Was 120f
        __result.SelfHeatKilowattsWhenActive = 1.0f;  // Was 1.75f
    }
}
```

### Modifying recipes

Add a new recipe to an existing fabricator by patching `ConfigureBuildingTemplate`:

```csharp
[HarmonyPatch(typeof(RockCrusherConfig), "ConfigureBuildingTemplate")]
public static class RockCrusher_AddRecipe_Patch
{
    public static void Postfix()
    {
        ComplexRecipe.RecipeElement[] inputs = new ComplexRecipe.RecipeElement[]
        {
            new ComplexRecipe.RecipeElement(SimHashes.Regolith.CreateTag(), 100f)
        };
        ComplexRecipe.RecipeElement[] outputs = new ComplexRecipe.RecipeElement[]
        {
            new ComplexRecipe.RecipeElement(SimHashes.Sand.CreateTag(), 100f)
        };

        string recipeId = ComplexRecipeManager.MakeRecipeID(
            RockCrusherConfig.ID, inputs, outputs);

        new ComplexRecipe(recipeId, inputs, outputs)
        {
            time = 40f,
            description = "Crushes Regolith into Sand.",
            nameDisplay = ComplexRecipe.RecipeNameDisplay.IngredientToResult,
            fabricators = new List<Tag> { TagManager.Create(RockCrusherConfig.ID) }
        };
    }
}
```

See [[Elements|Data-Elements]] for all SimHash IDs.

### Modifying the research tree

```csharp
[HarmonyPatch(typeof(Db), "Initialize")]
public static class Db_ResearchTree_Patch
{
    public static void Postfix()
    {
        // Move ThermalBlock from TemperatureModulation to BasicRefinement
        Tech oldTech = Db.Get().Techs.Get("TemperatureModulation");
        oldTech.unlockedItemIDs.Remove("ThermalBlock");

        Tech newTech = Db.Get().Techs.Get("BasicRefinement");
        newTech.unlockedItemIDs.Add("ThermalBlock");
    }
}
```

### Modifying element properties

```csharp
[HarmonyPatch(typeof(ElementLoader), "Load")]
public static class ElementLoader_Load_Patch
{
    public static void Postfix()
    {
        Element iron = ElementLoader.FindElementByHash(SimHashes.Iron);
        if (iron != null)
        {
            iron.thermalConductivity = 100f;
            iron.specificHeatCapacity = 0.5f;
        }
    }
}
```

### Modifying geyser outputs

```csharp
[HarmonyPatch(typeof(GeyserConfigurator), "CreateConfiguration")]
public static class GeyserPatch
{
    public static void Postfix(GeyserConfigurator __instance)
    {
        // Modify geyser emit rate, temperature, cycle timing, etc.
        // Properties: element, temperature, minRatePerCycle, maxRatePerCycle,
        // minIterationLength, maxIterationLength, minYearLength, maxYearLength
    }
}
```

### Modifying duplicant traits

```csharp
[HarmonyPatch(typeof(Db), "Initialize")]
public static class ModifyTraits_Patch
{
    public static void Postfix()
    {
        // Access the trait database
        var traits = Db.Get().traits;
        // Modify specific trait attribute modifiers
    }
}
```

---
← [[Harmony Patching]] | [[Home]] | [[Creating Buildings]] →
