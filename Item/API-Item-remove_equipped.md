# remove_equipped

**Endpoint:** `gm.item.remove_equipped`

## Syntax

```
gm.item.remove_equipped <hero_query>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |

## Examples

```bash
gm.item.remove_equipped player
```

**Output:**
```
Removed 5 equipped items from Player (battle and civilian equipment cleared).
```

```bash
gm.item.remove_equipped lord_1_1
```

## Notes

WARNING: This permanently DELETES all equipped items from both battle and civilian equipment sets. They are NOT moved to inventory.

WARNING: Use [`gm.item.unequip_all`](API-Item-unequip_all) if you want to keep the items in inventory instead.

TIP: This is useful for completely resetting a hero's equipment before applying a new loadout.

## Related Commands

- [`gm.item.unequip_all`](API-Item-unequip_all) - Unequip all (moves to inventory)
- [`gm.item.list_equipped`](API-Item-list_equipped) - View equipped items

**Last Updated:** 2025-12-16