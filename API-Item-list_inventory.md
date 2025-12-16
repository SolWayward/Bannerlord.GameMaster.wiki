# list_inventory

**Endpoint:** `gm.item.list_inventory`

## Syntax

```
gm.item.list_inventory <hero_query>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |

## Examples

```bash
gm.item.list_inventory player
```

**Output:**
```
Inventory for Player's party:

=== WEAPONS & SHIELDS ===
    5x Imperial Sword
    3x Steel Shield
    2x War Bow

=== ARMOR ===
    2x Lamellar Armor
    1x Chain Mail Hauberk
    3x Mail Chausses

=== HORSES & HARNESS ===
    1x Destrier
    1x Chain Barding

Total: 8 item types
```

```bash
gm.item.list_inventory lord_1_1
```

## Notes

NOTE: The hero must belong to a party.

NOTE: Items are organized by category: Weapons & Shields, Armor, Horses & Harness, and Other.

TIP: Use this command before removing items to check what's available.

## Related Commands

- [`gm.item.add`](API-Item-add) - Add items to inventory
- [`gm.item.list_equipped`](API-Item-list_equipped) - View equipped items

**Last Updated:** 2025-12-16