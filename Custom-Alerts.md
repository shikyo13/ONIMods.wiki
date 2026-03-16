# Custom Alerts

Register custom alerts to have DSB evaluate them every 0.25s per dupe. Active alerts get badge icons on the portrait widget and entries in the hover tooltip - the same visual treatment as built-in alerts.

## Basic Example

```csharp
using DuplicantStatusBar.API.Experimental;
using UnityEngine;

public class SuitAlertMod : KMod.UserMod2
{
    private IDisposable alertHandle;

    public override void OnLoad(Harmony harmony)
    {
        base.OnLoad(harmony);

        alertHandle = DSBApi.RegisterAlert(new AlertRegistration
        {
            Id = "SuitAlert.LowO2",
            DisplayName = "Low Suit O2",
            BaseColor = new Color(0.4f, 0.7f, 1f),  // light blue
            Pattern = AlertPattern.Pulse,
            CycleDuration = 2f,
            GlowIntensity = 0.5f,
            Priority = 110,
            BadgeSymbol = "!",
            Detector = identity =>
            {
                var equippable = identity.GetComponent<MinionResume>();
                // Your detection logic here
                return false;
            }
        });
    }
}
```

## AlertRegistration Fields

| Field | Type | Default | Required | Description |
|-|-|-|-|-|
| `Id` | string | - | Yes | Unique key (e.g. `"MyMod.LowSuitO2"`). Must not collide with other registrations |
| `DisplayName` | string | - | Yes | Label shown in tooltip when alert is active |
| `Detector` | `Func<MinionIdentity, bool>` | - | Yes | Called every 0.25s per dupe. Return `true` when alert should show |
| `BaseColor` | Color | white | No | Badge circle color and tooltip text color |
| `Pattern` | AlertPattern | Pulse | No | Animation pattern: `Pulse`, `Heartbeat`, or `Flicker` |
| `CycleDuration` | float | 2.0 | No | Animation cycle length in seconds (must be > 0) |
| `GlowIntensity` | float | 0.5 | No | Glow power, 0 to 1 |
| `Priority` | int | 100 | No | Badge ordering. Lower = more urgent (shown first) |
| `BadgeSymbol` | string | `"!"` | No | Character shown inside the badge circle |

### Snapshot Semantics

All fields are **snapshotted** at registration time. Mutating the `AlertRegistration` object after calling `RegisterAlert()` has no effect.

## Priority

Built-in alerts use priorities 0–12:

| Priority | Alert |
|-|-|
| 0 | Incapacitated |
| 1 | Suffocating |
| 2 | Low HP |
| 3 | Scalding |
| 4 | Hypothermia |
| 5 | Stuck |
| 6 | Irradiated |
| 7 | Starving |
| 8 | Overstressed |
| 9 | Bladder Urgent |
| 10 | Diseased |
| 11 | Overjoyed |
| 12 | Idle |

Use **100+** for custom alerts that should appear after built-in alerts. Use lower values only if your alert is more urgent than a built-in (e.g., an imminent death condition).

Up to 3 badges are shown per widget. If built-in + custom alerts exceed 3, lower-priority alerts are hidden.

## Performance

Detectors run every 0.25s per dupe on the main thread. Keep them fast:

- **No LINQ** - use loops
- **No allocations** - avoid `new`, string concatenation, lambda captures
- **Cache component lookups** - `GetComponent<T>()` every 0.25s is fine, but cache if you can
- **Early return** - check nulls first, bail early

## Validation

`RegisterAlert` throws `ArgumentException` when:
- `Id` is null, empty, or already registered
- `DisplayName` is null or empty
- `Detector` is null
- `CycleDuration` <= 0
- `GlowIntensity` outside 0–1

## Unregistration

```csharp
alertHandle.Dispose();  // Stops detection, removes badge and tooltip entry
```
