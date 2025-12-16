# gm.query.modifiers

**Endpoint:** `gm.query.modifiers`

## Syntax

```
gm.query.modifiers [search_terms...]
```

## Description

List all available item quality modifiers with their effects. Modifiers can be applied to weapons and armor to enhance their stats and value. Use this command to discover available quality levels and their price multipliers.

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search_terms` | string | No | Search text to filter modifiers by name or ID |

## Examples

List all modifiers:
```bash
gm.query.modifiers
```

Search for specific modifier:
```bash
gm.query.modifiers fine
gm.query.modifiers masterwork
gm.query.modifiers legendary
```

Search for negative modifiers:
```bash
gm.query.modifiers bent
gm.query.modifiers chipped
```

## Output

**Success:**
Displays a formatted table showing:
- StringId
- Name
- Price Factor (multiplier applied to item value)

Example output:
```
Found 10 modifier(s):

StringId              Name                  Price Factor
--------              ----                  ------------
bent                  Bent                  x0.50
chipped               Chipped               x0.75
crude                 Crude                 x0.90
fine                  Fine                  x1.50
flawless              Flawless              x2.00
masterwork            Masterwork            x2.50
legendary             Legendary             x5.00
rusty                 Rusty                 x0.60
sturdy                Sturdy                x1.25
tempered              Tempered              x1.75
```

## Modifier Categories

**Negative Modifiers:** (Reduce value and stats)
- Bent, Chipped, Crude, Rusty

**Positive Modifiers:** (Increase value and stats)
- Sturdy, Fine, Tempered, Flawless, Masterwork, Legendary

## Notes

NOTE: Modifiers can only be applied to weapons and armor using item management commands.

TIP: Use [`gm.query.modifier_info`](API-Query-Item-modifier_info) to see detailed stat bonuses for each modifier.

TIP: Higher price factors generally indicate better stat bonuses.

## Related Commands

- [`gm.query.modifier_info`](API-Query-Item-modifier_info) - Get detailed modifier information
- [`gm.query.item`](API-Query-Item-item) - Search for items
- [`gm.query.item_info`](API-Query-Item-item_info) - Get item details
- [`API-Query-Overview`](API-Query-Overview) - All query commands

**Last Updated:** 2025-12-16