# equip_slot

**Endpoint:** `gm.item.equip_slot`

## Syntax

```
gm.item.equip_slot <item_query> <hero_query> <slot> [civilian]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `item_query` | string | Yes | Item identifier (StringId or partial name match) |
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |
| `slot` | string | Yes | Equipment slot name (Head, Body, Leg, Gloves, Cape, Horse, HorseHarness, Weapon0, Weapon1, Weapon2, Weapon3) |
| `civilian` | keyword | No | Add this keyword for civilian equipment |

## Valid Slots

- **Armor:** Head, Body, Leg, Gloves, Cape
- **Mount:** Horse, HorseHarness
- **Weapons:** Weapon0, Weapon1, Weapon2, Weapon3

## Examples

```bash
gm.item.equip_slot imperial_sword player Weapon0
```

**Output:**
```
Equipped Imperial Sword to Player's battle equipment slot Weapon0.
```

```bash
gm.item.equip_slot shield player Weapon1
```

**Output:**
```
Equipped Round Shield to Player's battle equipment slot Weapon1.
```

```bash
gm.item.equip_slot robe player Body civilian
```

**Output:**
```
Equipped Fine Robe to Player's civilian equipment slot Body.
```

```bash
gm.item.equip_slot helmet lord_1_1 Head
```

## Notes

NOTE: This command gives precise control over which slot to use, unlike [`gm.item.equip`](API-Item-equip) which auto-detects the slot.

TIP: Weapon0 is typically the main weapon, Weapon1 for shields or off-hand weapons, and Weapon2-3 for backup weapons.

## Related Commands

- [`gm.item.equip`](API-Item-equip) - Auto-equip item
- [`gm.item.unequip_slot`](API-Item-unequip_slot) - Unequip specific slot

**Last Updated:** 2025-12-16