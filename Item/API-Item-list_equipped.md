# list_equipped

**Endpoint:** `gm.item.list_equipped`

## Syntax

```
gm.item.list_equipped <hero_query>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |

## Examples

```bash
gm.item.list_equipped player
```

**Output:**
```
Equipped items for Player:

=== BATTLE EQUIPMENT ===
  Weapon0        Imperial Sword
  Weapon1        Round Shield
  Head           Chain Coif
  Body           Chainmail Hauberk
  Leg            Leather Boots
  Gloves         Leather Gloves

=== CIVILIAN EQUIPMENT ===
  Body           Fine Robe
  (No other civilian equipment)
```

```bash
gm.item.list_equipped lord_1_1
```

## Notes

NOTE: Displays both battle equipment and civilian equipment sections.

NOTE: Shows item names and their quality modifiers if applicable.

TIP: Use this command to verify equipment before saving with [`gm.item.save_equipment`](API-Item-save_equipment).

## Related Commands

- [`gm.item.list_inventory`](API-Item-list_inventory) - View party inventory
- [`gm.item.unequip_all`](API-Item-unequip_all) - Unequip all items

**Last Updated:** 2025-12-16