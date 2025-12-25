# gm.kingdom.create_kingdom

**Endpoint:** `gm.kingdom.create_kingdom`

## Syntax

```
gm.kingdom.create_kingdom <settlement> [kingdomName] [clanName] [vassalCount] [cultures]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name) to become the kingdom capital. Must be a city or castle. |
| `kingdomName` / `name` | string | No | Name for the new kingdom. Defaults to random name from culture if not specified. |
| `clanName` / `clan` | string | No | Name of the ruling clan. Defaults to random name from culture if not specified. |
| `vassalCount` / `vassals` | integer | No | Number of vassal clans to create (0-10). Default: 4 |
| `cultures` / `culture` | string | No | Culture pool for kingdom and clans. Use comma-separated values. Default: main_cultures |

## Description

Creates a new kingdom with the specified settlement as the capital. A ruling clan is automatically generated if not specified, and vassal clans are created to populate the new kingdom. The settlement ownership is transferred to the new ruling clan, and the kingdom is properly initialized with all necessary diplomatic and political structures.

The command validates that:
- The settlement is a valid city or castle (not a village or hideout)
- The settlement is not owned by the player
- The settlement has a town component

All generated clans receive additional lords (4 for vassals, 10 for ruling clan) and the ruling clan is prepared with proper tier, gold, and influence.

## Examples

Basic kingdom creation with defaults:
```bash
gm.kingdom.create_kingdom pen
```

**Output:**
```
Created kingdom 'Northern Empire' (ID: kingdom_custom_1):
Capital: Pen Cannoc
Ruling Clan: clan_custom_1
Ruler: Aelric
Culture: Empire
Vassal Clans: 4
Total Clans: 5
```

Create kingdom with custom name:
```bash
gm.kingdom.create_kingdom pen 'Northern Kingdom'
```

Create kingdom with custom names and vassal count:
```bash
gm.kingdom.create_kingdom pen 'Empire of the North' 'House Stark' 6
```

Using named arguments for specific cultures:
```bash
gm.kingdom.create_kingdom settlement:zeonica name:'Desert Kingdom' clan:'Nomad Tribe' vassals:3 cultures:aserai
```

Create kingdom with multiple culture pool:
```bash
gm.kingdom.create_kingdom revyaldin name:'Coalition Kingdom' vassals:5 cultures:vlandia,battania,empire
```

## Notes

- The settlement will be transferred from its current owner to the new kingdom's ruling clan
- Cannot use player-owned settlements
- The ruling clan starts at tier 6 with 500,000 gold and 500 influence
- Each vassal clan starts with 2 companions and 4 additional lords
- The ruling clan receives 10 additional lords for military strength
- Kingdom name and ruling clan name are generated from the culture's name lists if not specified
- All clans will share the kingdom's culture regardless of the culture pool specified

## Related Commands

- [gm.kingdom.generate_kingdoms](API-Kingdom-generate_kingdoms) - Generate multiple kingdoms at once
- [gm.kingdom.add_clan](API-Kingdom-add_clan) - Add existing clan to kingdom
- [gm.kingdom.destroy](API-Kingdom-destroy) - Destroy kingdom
- [gm.settlement.set_owner_kingdom](API-Settlement-set_owner_kingdom) - Transfer settlement to kingdom

**Last Updated:** 2025-12-25
