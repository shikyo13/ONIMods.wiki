# API Reference

Complete reference for `DuplicantStatusBar.API.Experimental`.

## DSBApi (static class)

The single entry point for all API interactions.

### Properties

| Property | Type | Description |
|-|-|-|
| `IsLoaded` | `bool` | `true` once the status bar UI has initialized |
| `ApiVersion` | `Version` | Current API version (`1.0.0`) |
| `RegisteredAlertCount` | `int` | Number of currently registered custom alerts |

### Methods

| Method | Returns | Description |
|-|-|-|
| `RegisterAlert(AlertRegistration)` | `IDisposable` | Register a custom alert detector |
| `RegisterTooltipHook(Action<TooltipContext>)` | `IDisposable` | Register a tooltip text hook |
| `OnAlertChanged(Action<AlertChangedEvent>)` | `IDisposable` | Listen for alert state transitions |
| `OnWidgetCreated(Action<WidgetEvent>)` | `IDisposable` | Listen for widget creation |
| `OnWidgetDestroyed(Action<WidgetEvent>)` | `IDisposable` | Listen for widget destruction |
| `OnSnapshotUpdated(Action<SnapshotEvent>)` | `IDisposable` | Listen for per-dupe data updates |
| `OnBarVisibilityChanged(Action<bool>)` | `IDisposable` | Listen for collapse/expand |

All methods throw `ArgumentNullException` if the callback/registration is null.

---

## AlertRegistration (class)

Describes a custom alert. All fields are snapshotted at registration time.

| Property | Type | Default | Description |
|-|-|-|-|
| `Id` | `string` | required | Unique key |
| `DisplayName` | `string` | required | Tooltip label |
| `Detector` | `Func<MinionIdentity, bool>` | required | Detection function (called every 0.25s per dupe) |
| `BaseColor` | `Color` | `Color.white` | Badge and tooltip text color |
| `Pattern` | `AlertPattern` | `Pulse` | Animation pattern |
| `CycleDuration` | `float` | `2.0` | Animation cycle in seconds |
| `GlowIntensity` | `float` | `0.5` | Glow power (0–1) |
| `Priority` | `int` | `100` | Badge ordering (lower = more urgent) |
| `BadgeSymbol` | `string` | `"!"` | Badge circle character |

---

## AlertPattern (enum)

| Value | Description |
|-|-|
| `Pulse` | Smooth sine wave oscillation |
| `Heartbeat` | Double-peak heartbeat pulse |
| `Flicker` | Randomized noise flicker |

---

## TooltipContext (class)

Passed to tooltip hooks. Read snapshot data, modify tooltip text.

| Property | Type | Mutable | Description |
|-|-|-|-|
| `Snapshot` | `DupeSnapshot` | No | Current dupe state |
| `Text` | `StringBuilder` | Yes | Full tooltip text — append, insert, or rewrite |
| `AlertSlotIndex` | `int` | No | Number of active alert slots |

---

## Event Structs

All event types are `readonly struct`.

### AlertChangedEvent

| Field | Type | Description |
|-|-|-|
| `Identity` | `MinionIdentity` | The affected dupe |
| `AlertId` | `string` | `"Builtin.<Type>"` for built-ins, registration ID for custom |
| `Active` | `bool` | `true` = triggered, `false` = cleared |

### WidgetEvent

| Field | Type | Description |
|-|-|-|
| `Widget` | `DupePortraitWidget` | The widget instance |
| `Snapshot` | `DupeSnapshot` | Dupe state at time of event |

### SnapshotEvent

| Field | Type | Description |
|-|-|-|
| `Snapshot` | `DupeSnapshot` | The updated snapshot |

---

## DupeSnapshot (struct)

The core data type representing a dupe's current state. Already public in the DSB codebase.

| Field | Type | Description |
|-|-|-|
| `Name` | `string` | Dupe's display name |
| `StressPercent` | `float` | Stress level (0–100) |
| `HealthPercent` | `float` | Health percentage |
| `BreathPercent` | `float` | Breath percentage |
| `BodyTemperature` | `float` | Body temp in Kelvin |
| `BladderPercent` | `float` | Bladder fill percentage |
| `CaloriesPercent` | `float` | Calorie percentage |
| `Tier` | `StressTier` | Computed stress tier |
| `HighestAlert` | `AlertType` | Highest-priority active built-in alert |
| `AlertMask` | `ushort` | Bitmask of active built-in alerts |
| `ChoreDescription` | `string` | Current task name |
| `Selectable` | `KSelectable` | For camera focus |
| `Identity` | `MinionIdentity` | The dupe's identity component |
| `CustomAlerts` | `Dictionary<string, bool>` | Custom alert states (null if none registered) |
| `HasAlert(AlertType)` | `bool` | Test if a built-in alert is active |
