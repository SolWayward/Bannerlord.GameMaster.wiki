# gm.clan.equip_heroes

**Endpoint:** `gm.clan.equip_heroes`

## Syntax

```
gm.clan.equip_heroes <clan> [tier] [civilian] [includeNativeHeroes]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | Yes | Clan identifier (StringId or partial name match) |
| `tier` | integer | No | Equipment tier (0+). Native items are tier 0-6, mods may add higher. Defaults to auto-calculated from hero level |
| `civilian` | boolean | No | Also replace civilian equipment (true/false). Defaults to false |
| `includeNativeHeroes` | boolean | No | If true, equips all heroes; if false, only BLGM-created heroes (true/false). Defaults to false |

## Description

Equips all heroes in a clan with level-appropriate equipment based on their combat skills. The system analyzes each hero's skills to determine optimal weapon loadout and automatically selects culturally appropriate equipment.

The `includeNativeHeroes` parameter provides control over which heroes are equipped:
- **false (default)**: Only equips heroes created by BLGM (via hero generation commands)
- **true**: Equips all heroes in the clan, including original game characters

This allows you to equip custom-generated heroes without modifying the equipment of native Bannerlord characters.

**Supports named arguments:** `clan:empire_south tier:5 civilian:true includeNativeHeroes:false`

## Examples

### Example 1: Basic Usage
Equip BLGM heroes in a clan with auto-calculated tier:
```bash
gm.clan.equip_heroes clan_empire_south_1
```

**Output:**
```
Equipped {count} heroes in {Clan Name} with tier {tier} equipment.
```

### Example 2: Specific Tier
Equip clan heroes with tier 5 equipment:
```bash
gm.clan.equip_heroes clan:clan_empire_south_1 tier:5
```

### Example 3: Multi-Word Clan Name
```bash
gm.clan.equip_heroes 'Clan of the Southern Empire' tier:4 civilian:true
```

### Example 4: Include All Heroes
Equip all heroes in clan, including native game characters:
```bash
gm.clan.equip_heroes clan:clan_empire_south_1 includeNativeHeroes:true
```

### Example 5: Full Options
```bash
gm.clan.equip_heroes clan:battania tier:5 civilian:true includeNativeHeroes:false
```

## Notes

- Only living heroes are equipped
- Dead heroes are automatically skipped
- Equipment is culturally appropriate to each hero's culture
- Weapon loadout is automatically derived from each hero's skills
- If tier is not specified, it's calculated per hero based on their level
- By default, only BLGM-created heroes are equipped to preserve native character appearances

## Related Commands

- [API-Hero-equip_hero](../Hero/API-Hero-equip_hero) - Equip a single hero
- [API-Kingdom-equip_heroes](../Kingdom/API-Kingdom-equip_heroes) - Equip all heroes in a kingdom
- [API-Clan-Overview](API-Clan-Overview) - Clan command overview

**Last Updated:** 2026-02-10

**BLGM Version:** 1.3.14.3
**Bannerlord Version:** e1.3.1
