# Getting Started

**ONI mods are C# class libraries that use Harmony 2.0 to patch the game's methods at runtime.** There is no official modding API — you decompile `Assembly-CSharp.dll`, find methods to intercept, and write Harmony patches that alter game behavior. The game ships Harmony built-in and provides a mod loading pipeline that scans your mod folder, reads `mod_info.yaml`, loads your DLL, and applies patches. This guide covers everything from environment setup through publishing, with production-ready code templates throughout.

ONI targets **.NET Framework 4.7.1** and **Harmony 2.0** since the 2021 "Mergedown" update that unified the base game and Spaced Out DLC codebases. Any tutorial referencing .NET 3.5 or `using Harmony;` (v1 namespace) is outdated. Current mods must use `using HarmonyLib;` and set `APIVersion: 2` in `mod_info.yaml`.

---

## Development environment setup

### Required tools

**IDE**: Visual Studio Community 2022+ (Windows, recommended), JetBrains Rider, or VS Code with C# extensions. For Visual Studio, install the `.NET desktop development` workload and the `.NET Framework 4.7.1 SDK` + targeting pack as individual components. For VS Code on Linux/Mac, install `dotnetcore` and grab the reference assemblies via NuGet: `Microsoft.NETFramework.ReferenceAssemblies.net471`.

**Decompiler** (essential — this is how you read the game's source): Use **ILSpy** (github.com/icsharpcode/ILSpy), **dnSpy** (best for viewing IL alongside C#), or **dotPeek** (JetBrains, free). Open `Assembly-CSharp.dll` to browse every game class and method.

### Required DLL references

All DLLs live in your game installation at:
```
<Steam Library>/steamapps/common/OxygenNotIncluded/OxygenNotIncluded_Data/Managed/
```

Copy these to a `lib/` folder next to your solution:

| DLL | Purpose |
|-|-|
| `Assembly-CSharp.dll` | All game logic — buildings, creatures, UI, simulation |
| `Assembly-CSharp-firstpass.dll` | First-pass compiled game code |
| `0Harmony.dll` | Harmony 2.0 patching library (bundled with game) |
| `UnityEngine.dll` | Unity engine core |
| `UnityEngine.CoreModule.dll` | `Debug.Log`, `MonoBehaviour`, core types |
| `UnityEngine.UI.dll` | Unity UI components (needed for UI mods) |
| `Newtonsoft.Json.dll` | JSON serialization (bundled with game) |

### Project configuration (.csproj)

Create a **Class Library** project targeting **.NET Framework 4.7.1**:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net471</TargetFramework>
    <OutputType>Library</OutputType>
    <LangVersion>latest</LangVersion>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="Assembly-CSharp">
      <HintPath>..\lib\Assembly-CSharp.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="Assembly-CSharp-firstpass">
      <HintPath>..\lib\Assembly-CSharp-firstpass.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="0Harmony">
      <HintPath>..\lib\0Harmony.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="UnityEngine">
      <HintPath>..\lib\UnityEngine.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="UnityEngine.CoreModule">
      <HintPath>..\lib\UnityEngine.CoreModule.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>
</Project>
```

Set **`<Private>false</Private>`** (Copy Local = false) on every game DLL — they already exist in the game directory and must not be bundled with your mod.

### Build output and deployment

Add a post-build event to auto-deploy your compiled DLL:

```batch
mkdir "%HOMEPATH%\Documents\Klei\OxygenNotIncluded\mods\local\$(ProjectName)"
copy "$(TargetPath)" "%HOMEPATH%\Documents\Klei\OxygenNotIncluded\mods\local\$(ProjectName)"
copy "$(ProjectDir)mod_info.yaml" "%HOMEPATH%\Documents\Klei\OxygenNotIncluded\mods\local\$(ProjectName)"
```

### Community templates

- **Cairath's ONI Mod template**: Download from github.com/Cairath/Oxygen-Not-Included-Modding — place the ZIP in `%USERPROFILE%\Documents\Visual Studio 2022\Templates\ProjectTemplates\`
- **O-n-y's template**: github.com/O-n-y/OxygenNotIncludedModTemplate — includes step-by-step guide
- **PLib** (Peter Han): NuGet package `PLib` — modular library for mod options, UI helpers, building registration. Must be ILMerged into your output DLL

---
← [[Home]] | [[Home]] | [[Mod Structure]] →
