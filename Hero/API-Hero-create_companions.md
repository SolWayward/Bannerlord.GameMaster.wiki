# Hero create_companions

**Endpoint:** `gm.hero.create_companions`

## Syntax

```
gm.hero.create_companions <count> <heroLeader> [cultures] [gender] [randomFactor]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `count` | integer | Yes | Number of companions to create (1-20) |
| `heroLeader` | string | Yes | Hero identifier (StringId or partial name match). Must be a party leader. Use 'player' for your party. |
| `cultures` | string | No | Comma-separated culture list or culture group. Defaults to main_cultures. |
| `gender` | string | No | Gender filter: both/b, female/f, or male/m. Defaults to both. |
| `randomFactor` | float | No | Random variation factor (0.0-1.0). Defaults to 0.5. |

## Description

Creates companions and adds them directly to the specified hero's party. Companions are generated with random names, portraits, and stats based on available templates. Will not exceed companion limit.

## Examples

Create 5 companions for the player:
```bash
gm.hero.create_companions 5 player
```

**Output:**
```
Created and added 5 companion(s) to {Hero Name}'s party:
[List of created companions with details]
```

Create 3 Vlandian companions:
```bash
gm.hero.create_companions 3 player vlandia both
```

Create female companions from multiple cultures:
```bash
gm.hero.create_companions 2 player vlandia,battania female
```

Using named arguments:
```bash
gm.hero.create_companions count:2 hero:player cultures:battania,sturgia gender:female
```

## Notes

- Companions are immediately added to the party
- Age range: 25-35 years
- Generated with level 1 and basic equipment
- Random appearance and names based on culture
- Party leader must have an active party

## Related Commands

- [API-Hero-create_lord](API-Hero-create_lord) - Create a single lord with custom name
- [API-Hero-generate_lords](API-Hero-generate_lords) - Generate multiple lords with equipment
- [API-Hero-add_hero_to_party](API-Hero-add_hero_to_party) - Add existing hero to party
- [API-Hero-Overview](API-Hero-Overview) - Hero command overview

**Last Updated:** 2025-12-23
