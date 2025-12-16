# unequip_slot

**Endpoint:** `gm.item.unequip_slot`

## Syntax

```
gm.item.unequip_slot <hero_query> <slot> [civilian]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |
| `slot` | string | Yes | Equipment slot name (Head, Body, Leg, Gloves, Cape, Horse, HorseHarness, Weapon0, Weapon1, Weapon2, Weapon3) |
| `civilian` | keyword | No | Add this keyword for civilian equipment |

## Valid Slots

- **Armor:** Head, Body, Leg, Gloves, Cape
- **Mount:** Horse, HorseHarness
- **Weapons:** Weapon0, Weapon1, Weapon2, Weapon3

## Examples

```bash
gm.item.unequip_slot player Weapon0
```

**Output:**
```
Unequipped Imperial Sword from Player's battle equipment slot Weapon0.
```

```bash
gm.item.unequip_slot lord_1_1 Head
```

**Output:**
```
Unequipped Chain Coif from Lord Aeril's battle equipment slot Head.
```

```bash
gm.item.unequip_slot player Body civilian
```

**Output:**
```
Unequipped Fine Robe from Player's civilian equipment slot Body.
```

## Notes

NOTE: Returns an error if no item is equipped in the specified slot.

NOTE: The unequipped item is moved to the hero's party inventory.

TIP: Use [`gm.item.list_equipped`](API-Item-list_equipped) to see which slots have items equipped.

## Related Commands

- [`gm.item.equip_slot`](API-Item-equip_slot) - Equip to specific slot
- [`gm.item.unequip`](API-Item-unequip) - Unequip by item name

**Last Updated:** 2025-12-16