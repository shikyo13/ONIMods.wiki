# API Overview

The DuplicantStatusBar mod exposes a public API that lets other mods extend the status bar without patching DSB internals.

## Namespace

```csharp
using DuplicantStatusBar.API.Experimental;
```

> **Experimental** - this API may change between versions. The `Experimental` namespace signals that the contract is not yet frozen.

## Setup

1. Add a reference to `DuplicantStatusBar.dll` in your mod's `.csproj`:

```xml
<Reference Include="DuplicantStatusBar">
  <HintPath>..\..\path\to\DuplicantStatusBar.dll</HintPath>
  <Private>false</Private>
</Reference>
```

2. All API calls go through the static `DSBApi` class
3. Check `DSBApi.IsLoaded` before interacting - it returns `false` until the status bar UI initializes

## What You Can Do

| Feature | Method | Description |
|-|-|-|
| Custom Alerts | `DSBApi.RegisterAlert()` | Add custom alert detectors with badges and tooltip entries |
| Tooltip Hooks | `DSBApi.RegisterTooltipHook()` | Append or modify dupe hover tooltip text |
| Alert Events | `DSBApi.OnAlertChanged()` | React when any alert activates or clears |
| Widget Events | `DSBApi.OnWidgetCreated/Destroyed()` | React to widget lifecycle |
| Snapshot Events | `DSBApi.OnSnapshotUpdated()` | React to per-dupe data updates |
| Visibility Events | `DSBApi.OnBarVisibilityChanged()` | React to collapse/expand |

## Cleanup

Every method returns `IDisposable`. Call `.Dispose()` to unregister:

```csharp
private IDisposable handle;

// In OnLoad:
handle = DSBApi.RegisterAlert(...);

// To clean up (e.g., Game.OnDestroy postfix):
handle.Dispose();
```

Since `UserMod2` has no `OnUnload`, dispose handles via a `Game.OnDestroy` Harmony postfix, or accept the minor leak - all callbacks are try/caught and tolerate stale state.

## Error Isolation

All external callbacks are wrapped in try/catch. A broken mod never crashes the status bar. Errors are logged as warnings with `[DSB API]` prefix.

## Next Steps

- [Custom Alerts](Custom-Alerts) - Full guide with examples
- [Tooltip Hooks](Tooltip-Hooks) - Appending custom tooltip lines
- [Events](Events) - Listening to state changes
- [API Reference](API-Reference) - Complete type and method reference
