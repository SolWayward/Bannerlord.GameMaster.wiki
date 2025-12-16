# unequip

**Endpoint:** `gm.item.unequip`

## Syntax

```
gm.item.unequip <item_query> <hero_query>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `item_query` | string | Yes | Item identifier (StringId or partial name match) |
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |

## Examples

```bash
gm.item.unequip imperial_sword player
```

**Output:**
```
Unequipped Imperial Sword from Player (removed from: battle:Weapon0).
```

```bash
gm.item.unequip helmet lord_1_1
```

**Output:**
```
Unequipped Chain Coif from Lord Aeril (removed from: battle:Head, civilian:Head).
```

## Notes

NOTE: Searches and removes the item from all slots in both battle and civilian equipment where it's found.

NOTE: The unequipped item is moved to the hero's party inventory.

TIP: Use [`gm.item.list_equipped`](API-Item-list_equipped) to see what items are currently equipped.

## Related Commands

- [`gm.item.equip`](API-Item-equip) - Equip item
- [`gm.item.unequip_slot`](API-Item-unequip_slot) - Unequip specific slot

**Last Updated:** 2025-12-16