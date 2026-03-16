# Community Resources and Ecosystem

## PLib (Peter Han's Modding Library)

The dominant community library. NuGet package `PLib 4.19.0+` (ILMerged into output automatically via build targets).

| Module | Purpose | Key Types |
|-|-|-|
| PLib.Core | Cross-mod event bus, shared data registry | `PUtil.InitLibrary()`, `PRegistry` |
| PLib.Options | In-game settings UI from attribute-decorated classes | `POptions`, `SingletonOptions<T>`, `[Option]` |
| PLib.Lighting | Custom light shapes for buildings | `PLightShape` |
| PLib.Actions | Custom key bindings registered with the game | `PAction`, `PActionManager` |
| PLib.UI | IMGUI-style UI panel builder | `PUIElements`, `PPanel`, `PButton` |
| PLib.Database | Localization string registration | `PLocalization` |
| PLib.Buildings | Building registration helpers | `PBuilding` |

**Usage pattern**: Call `PUtil.InitLibrary()` first in `OnLoad`, then register options with `new POptions().RegisterOptions(this, typeof(MyOptions))`. Options class uses `[JsonObject(MemberSerialization.OptIn)]` + `[JsonProperty]` on fields, `[Option("Label", "Tooltip")]` for UI, and inherits `SingletonOptions<T>` for static access.

## Reference Repositories

| Repository | What It Offers |
|-|-|
| **[Peter Han's ONIMods](https://github.com/peterhaneve/ONIMods)** | PLib source + 20+ production mods. Best reference for patterns |
| **[Truinto's SimpleMods](https://github.com/Truinto/ONI-Modloader-SimpleMods)** | JSON-configurable building/geyser/recipe customization |
| **[Sanchozz's Mods](https://github.com/SanchozzDepon662/ONIMods)** | Advanced Harmony patterns, complex game system patches |
| **[Cairath's Modding Wiki](https://github.com/Cairath/Oxygen-Not-Included-Modding/wiki)** | Most comprehensive community guide, post-Mergedown |
| **[Aki's Mods](https://github.com/AkisExtraTwitchEvents)** | Event-driven architecture, Twitch integration patterns |

## Development Tools

| Tool | Best For |
|-|-|
| **[ILSpy](https://github.com/icsharpcode/ILSpy)** (GUI) | Browsing game classes interactively |
| **ilspycmd** (CLI) | Scripted decompilation: `ilspycmd -t TypeName -r ManagedDir` |
| **dnSpy** (GUI, no longer maintained) | IL + C# side-by-side viewing. Still works fine |
| **dotPeek** (JetBrains, free) | Rider integration, search across assemblies |
| **[Kanim Explorer](https://github.com/romen-h/kanim-explorer)** (GUI) | Viewing/editing ONI animation files |

## Community Channels

- **ONI Modding Discord** (linked from Klei Forums) - most active source of current help, real-time troubleshooting
- **Klei Forums - Modding subforum** (forums.kleientertainment.com) - official venue, slower but archived and searchable
- **[Harmony 2.0 docs](https://harmony.pardeike.net)** - full patching library reference: prefixes, postfixes, transpilers, finalizers

## Modding Infrastructure (Post-Mergedown)

Since the 2021 Mergedown update, ONI has built-in mod loading. No external mod loader is needed:

- **`mod_info.yaml`**: Declares `supportedContent` (ALL, VANILLA_ID, EXPANSION1_ID) and `APIVersion: 2`
- **`mod.yaml`**: Title, description, `staticID` for Workshop identification
- **Mod load order**: Game scans `Documents/Klei/OxygenNotIncluded/mods/local/` and Steam Workshop folders, loads DLLs matching `mod_info.yaml`, calls `OnLoad(Harmony)` on `UserMod2` subclasses
- **No IL2CPP**: ONI ships standard Mono/.NET assemblies - direct Harmony patching works without extra tooling

## Acknowledgments

This wiki was inspired in part by **[Cairath's ONI Modding Wiki](https://github.com/Cairath/Oxygen-Not-Included-Modding/wiki)**, which was the go-to community resource for years and covered topics like kanim animations, mod structure, and the Mergedown API transition before most other sources existed. If you're getting into ONI modding, their wiki is worth a read too.

---

← [[Key API Reference|Key-API-Reference]] | [[Home]] | [[Home]] →
