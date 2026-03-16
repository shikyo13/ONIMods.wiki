# Tooltip Hooks

Tooltip hooks let you append, insert, or rewrite the text in DSB's hover tooltip. Your hook runs after built-in stats are rendered but before the tooltip is displayed.

## Basic Example

```csharp
var handle = DSBApi.RegisterTooltipHook(ctx =>
{
    // Append a custom stat line
    ctx.Text.AppendLine("Suit O2: 45%");
});
```

## TooltipContext

Your hook receives a `TooltipContext` with three properties:

| Property | Type | Description |
|-|-|-|
| `Snapshot` | `DupeSnapshot` | Current dupe state - stress, health, breath, temperature, alerts, identity, etc. Read-only |
| `Text` | `StringBuilder` | The full tooltip text. Mutable - you can append, insert at any position, or clear and rewrite |
| `AlertSlotIndex` | `int` | Number of active alert text slots (built-in + custom) |

## Examples

### Append a stat with color coding

```csharp
DSBApi.RegisterTooltipHook(ctx =>
{
    var suit = ctx.Snapshot.Identity?.GetComponent<SuitEquipper>();
    if (suit == null) return;

    float o2Pct = GetSuitO2Percent(suit);
    string color = o2Pct > 50f ? "4ade80" : o2Pct > 20f ? "fbbf24" : "ef4444";
    ctx.Text.AppendLine($"Suit O2: <color=#{color}>{o2Pct:F0}%</color>");
});
```

### Conditionally add info

```csharp
DSBApi.RegisterTooltipHook(ctx =>
{
    if (ctx.Snapshot.IsIdle)
        ctx.Text.AppendLine("<color=#9CA3AF>No errands available</color>");
});
```

## Execution Order

- Hooks execute in **registration order**
- Each hook sees the modifications of previous hooks
- All hooks run synchronously on the Unity main thread

## Error Handling

If your hook throws, the exception is caught and logged as a `[DSB API]` warning. The tooltip still displays with whatever text was built before the error.

## Rich Text

DSB tooltips use TextMeshPro. You can use TMP rich text tags:

- `<color=#hex>text</color>` - colored text
- `<b>text</b>` - bold
- `<i>text</i>` - italic
- `<size=14>text</size>` - font size
