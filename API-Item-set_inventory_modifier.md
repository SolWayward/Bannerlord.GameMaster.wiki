# set_inventory_modifier

**Endpoint:** `gm.item.set_inventory_modifier`

## Syntax

```
gm.item.set_inventory_modifier <hero_query> <modifier>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |
| `modifier` | string | Yes | Quality modifier to apply (e.g., "fine", "masterwork", "legendary") |

## Examples

```bash
gm.item.set_inventory_modifier player masterwork
```

**Output:**
```
Set all inventory items for Player to Masterwork quality.
```

```bash
gm.item.set_inventory_modifier lord_1_1 legendary
```

## Notes

NOTE: Applies the modifier to all items in the hero's party inventory.

NOTE: Use [`gm.query.modifiers`](API-Query-modifiers) to see available quality modifiers and their effects.

TIP: This is useful for upgrading loot or preparing items for distribution.

## Related Commands

- [`gm.item.set_equipped_modifier`](API-Item-set_equipped_modifier) - Set modifiers for equipped items
- [`gm.item.list_inventory`](API-Item-list_inventory) - View inventory items

**Last Updated:** 2025-12-16