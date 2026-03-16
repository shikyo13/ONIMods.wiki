# Publishing Your Mod

## Packaging Your Mod

Your mod folder needs at minimum:

```
MyMod/
├── mod_info.yaml     ← Required
├── mod.yaml          ← Strongly recommended
├── MyMod.dll         ← Your compiled mod
└── preview.png       ← Workshop preview image (recommended)
```

**Do not include** game DLLs (Assembly-CSharp.dll, UnityEngine.dll, etc.) or .pdb debug files. Including game assemblies balloons your mod to 50MB+ and causes loading conflicts. This is why your .csproj references should use `<Private>false</Private>` - it prevents MSBuild from copying referenced DLLs to your output folder.

## Local Installation

Before publishing, you can test and share mods locally:

1. Copy your mod folder (DLL + yaml files) into the `Local/` subdirectory of the ONI mods folder
2. The game picks it up automatically - display name comes from `mod.yaml` title or the folder name
3. To share with others, zip the folder. Recipients extract it to their own `Local/` directory

## Upload to Steam Workshop

1. Enable **Tools** visibility in your Steam Library filters, then install **"Oxygen Not Included Uploader"** (App ID 636750)
2. **Close ONI** first - running game locks the DLLs
3. Launch the uploader, click "Add", browse to your mod folder
4. Fill in title, description (supports Steam BBCode formatting), preview image, and compatibility tags (`Base Game`, `Spaced Out!`, `Mods`)
5. Click "Publish!" - for updates, re-open the tool, select the existing mod, publish again
6. First upload defaults to **private visibility** - you must manually set it to Public on your Workshop page afterward

Your Steam account must have spent at least **$5 USD** to publish Workshop content.

## After Publishing

Steam's CDN sometimes serves stale mod versions to subscribers for hours or even days after you push an update. Consider announcing updates on the forum thread and providing a direct download link as backup. Players can force-update by unsubscribing and resubscribing.

## Versioning Best Practices

- Use **semantic versioning**: `major.minor.patch`
- Update `version` in `mod_info.yaml` with each release
- Update `minimumSupportedBuild` to the current game build when you test
- When a game update breaks your mod, archive the working version in `archived_versions/` and update the root for the new build - players on older builds automatically get the archived version
- Use consistent `staticID` across versions for reliable mod detection

---

← [[Debugging]] | [[Home]] | [[Gotchas]] →
