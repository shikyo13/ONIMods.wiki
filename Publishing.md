# Publishing to Steam Workshop

## Packaging Your Mod

Your mod folder needs at minimum:

```
MyMod/
├── mod_info.yaml     ← Required
├── mod.yaml          ← Strongly recommended
├── MyMod.dll         ← Your compiled mod
└── preview.png       ← Workshop preview image (recommended)
```

## Upload Process

1. Install **"Oxygen Not Included Uploader"** from Steam → Library → Tools (App ID 636750)
2. **Close ONI** (DLLs will be locked otherwise)
3. Launch the uploader, click "Add", browse to your mod folder
4. Fill in title, description, preview image, and tags (`Base Game`, `Spaced Out!`, `Mods`)
5. Click "Publish!" — for updates, re-open, select existing mod, publish again
6. Set visibility to "Public" on your Steam Workshop profile

Your Steam account must have spent at least **$5 USD** to publish Workshop content.

## Versioning Best Practices

- Use **semantic versioning**: `major.minor.patch`
- Update `version` in `mod_info.yaml` with each release
- Update `minimumSupportedBuild` to the current game build when you test
- When a game update breaks your mod, archive the working version in `archived_versions/` and update the root for the new build — players on older builds automatically get the archived version
- Use consistent `staticID` across versions for reliable mod detection

---

← [[Debugging]] | [[Home]] | [[Gotchas]] →
