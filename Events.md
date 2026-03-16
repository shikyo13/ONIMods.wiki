# Events

The event system lets you react to state changes without polling. All events fire synchronously on the Unity main thread.

## Available Events

### OnAlertChanged

Fires when any alert (built-in or custom) changes state on a dupe.

```csharp
var handle = DSBApi.OnAlertChanged(e =>
{
    Debug.Log($"{e.Identity.name}: {e.AlertId} = {e.Active}");
});
```

| Field | Type | Description |
|-|-|-|
| `Identity` | `MinionIdentity` | The affected dupe |
| `AlertId` | `string` | `"Builtin.Suffocating"`, `"Builtin.LowHP"`, etc. for built-ins; your registration ID for custom alerts |
| `Active` | `bool` | `true` = just triggered, `false` = just cleared |

Built-in alert IDs follow the pattern `"Builtin.<AlertType>"`:
`Builtin.Suffocating`, `Builtin.LowHP`, `Builtin.Scalding`, `Builtin.Hypothermia`, `Builtin.Irradiated`, `Builtin.Starving`, `Builtin.Overstressed`, `Builtin.BladderUrgent`, `Builtin.Diseased`, `Builtin.Overjoyed`, `Builtin.Stuck`, `Builtin.Idle`, `Builtin.Incapacitated`

### OnWidgetCreated / OnWidgetDestroyed

Fires when a dupe widget is added to or removed from the bar.

```csharp
DSBApi.OnWidgetCreated(e =>
{
    // e.Widget - the DupePortraitWidget instance
    // e.Snapshot - the dupe's current snapshot
});

DSBApi.OnWidgetDestroyed(e =>
{
    // Clean up any state tied to this widget
});
```

### OnSnapshotUpdated

Fires after each dupe's data is refreshed (every 0.25s).

```csharp
DSBApi.OnSnapshotUpdated(e =>
{
    // e.Snapshot - the updated DupeSnapshot
    // Fires once per dupe per update cycle
});
```

### OnBarVisibilityChanged

Fires when the bar is collapsed or expanded.

```csharp
DSBApi.OnBarVisibilityChanged(visible =>
{
    // visible = true when expanded, false when collapsed
});
```

## Event Timing

| Event | Fires from | When |
|-|-|-|
| AlertChanged | `DupeStatusTracker.Update()` | After alert diff, before widget refresh |
| WidgetCreated | `StatusBarScreen.RefreshWidgets()` | After widget added and snapshot set |
| WidgetDestroyed | `StatusBarScreen.RefreshWidgets()` | Before widget `Destroy()` |
| SnapshotUpdated | `DupeStatusTracker.Update()` | After all data collected for a dupe |
| BarVisibilityChanged | `StatusBarScreen.ToggleCollapse()` | After collapse state changes |

## Error Isolation

Every callback is wrapped in try/catch. A broken callback:
- Logs a `[DSB API]` warning
- Does **not** prevent other callbacks from firing
- Does **not** crash the status bar

## Disposal During Callbacks

Safe. The dispatch system copies the listener list before iterating. Calling `.Dispose()` inside a callback removes the listener from future dispatches but does not corrupt the current iteration.
