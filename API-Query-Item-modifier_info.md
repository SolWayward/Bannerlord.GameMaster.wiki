# gm.query.modifier_info

**Endpoint:** `gm.query.modifier_info`

## Syntax

```
gm.query.modifier_info <modifier_name>
```

## Description

Display detailed information about a specific modifier including all stat bonuses and penalties. Shows the exact effects the modifier has on weapons and armor, including damage, speed, armor, and other attributes.

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `modifier_name` | string | Yes | Modifier name or StringId |

## Examples

Get detailed modifier info:
```bash
gm.query.modifier_info masterwork
gm.query.modifier_info legendary
gm.query.modifier_info fine
```

Check negative modifiers:
```bash
gm.query.modifier_info bent
gm.query.modifier_info rusty
gm.query.modifier_info chipped
```

## Output

**Success:**
Displays detailed information including:
- StringId
- Name
- Price Multiplier
- Damage Modifier
- Speed Modifier
- Missile Speed Modifier
- Armor Modifier
- Hit Points Modifier
- Stack Count Modifier

Example output:
```
Modifier Information:
StringId: masterwork
Name: Masterwork
Price Multiplier: x2.50
Damage Modifier: +3
Speed Modifier: +2
Missile Speed Modifier: +0
Armor Modifier: +5
Hit Points Modifier: +10
Stack Count Modifier: +0
```

Example for negative modifier:
```
Modifier Information:
StringId: rusty
Name: Rusty
Price Multiplier: x0.60
Damage Modifier: -2
Speed Modifier: -1
Missile Speed Modifier: +0
Armor Modifier: -3
Hit Points Modifier: -5
Stack Count Modifier: +0
```

## Modifier Effects Explained

**Damage Modifier:** Adds or subtracts from weapon damage values (swing and thrust)

**Speed Modifier:** Affects weapon swing and thrust speed

**Missile Speed Modifier:** Changes projectile velocity for ranged weapons

**Armor Modifier:** Adds or subtracts from armor values (head, body, leg, arm)

**Hit Points Modifier:** Changes item durability

**Stack Count Modifier:** Affects ammunition stack sizes

## Notes

NOTE: Modifiers can only be applied to weapons and armor. Different modifiers provide different bonuses.

TIP: Use [`gm.query.modifiers`](API-Query-Item-modifiers) to see all available modifiers before checking specific ones.

TIP: Check modifier effects before applying them to ensure they provide the desired bonuses.

## Related Commands

- [`gm.query.modifiers`](API-Query-Item-modifiers) - List all quality modifiers
- [`gm.query.item_info`](API-Query-Item-item_info) - Get item details
- [`API-Query-Overview`](API-Query-Overview) - All query commands

**Last Updated:** 2025-12-16