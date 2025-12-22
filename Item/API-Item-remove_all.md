# remove_all

**Endpoint:** `gm.item.remove_all`

## Syntax

```
gm.item.remove_all <hero_query>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |

## Examples

```bash
gm.item.remove_all player
```

**Output:**
```
Removed all items (12 types) from Player's party inventory.
```

```bash
gm.item.remove_all lord_1_1
```

## Notes

WARNING: This permanently removes ALL items from the party's inventory. Use with caution.

TIP: Use [`gm.item.list_inventory`](API-Item-list_inventory) to check contents before clearing.

## Related Commands

- [`gm.item.remove`](API-Item-remove) - Remove specific items
- [`gm.item.list_inventory`](API-Item-list_inventory) - View inventory

**Last Updated:** 2025-12-16