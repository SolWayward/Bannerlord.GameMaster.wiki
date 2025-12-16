# set_equipped_modifier

**Endpoint:** `gm.item.set_equipped_modifier`

## Syntax

```
gm.item.set_equipped_modifier <hero_query> <modifier>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |
| `modifier` | string | Yes | Quality modifier to apply (e.g., "fine", "masterwork", "legendary") |

## Examples

```bash
gm.item.set_equipped_modifier player masterwork
```

**Output:**
```
Set all equipped items for Player to Masterwork quality.
```

```bash
gm.item.set_equipped_modifier lord_1_1 legendary
```

## Notes

NOTE: Applies the modifier to all currently equipped items in both battle and civilian equipment.

NOTE: Use [`gm.query.modifiers`](API-Query-modifiers) to see available quality modifiers and their effects.

TIP: This is useful for quickly upgrading or downgrading all of a hero's equipped gear at once.

## Related Commands

- [`gm.item.set_inventory_modifier`](API-Item-set_inventory_modifier) - Set modifiers for inventory items
- [`gm.item.remove_equipped_modifier`](API-Item-remove_equipped_modifier) - Remove modifiers from equipped items

**Last Updated:** 2025-12-16