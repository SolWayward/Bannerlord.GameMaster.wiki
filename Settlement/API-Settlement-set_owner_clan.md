# gm.settlement.set_owner_clan

**Endpoint:** `gm.settlement.set_owner_clan`

## Syntax

```
gm.settlement.set_owner_clan <settlement> <clan>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) |
| `clan` | string | Yes | Clan identifier (StringId or partial name match) |

## Description

Changes the owner clan of a settlement to a specific clan. Ownership is transferred to the clan's leader, and the map faction is updated to the clan's kingdom (if any). The target clan must have a leader for this command to succeed.

NOTE: This command only works for cities and castles (settlements with a Town component). Villages and hideouts are not supported.

## Examples

Transfer by partial clan name:
```bash
gm.settlement.set_owner_clan Poros meroc
```

Transfer using single quotes for multi-word names:
```bash
gm.settlement.set_owner_clan 'Vladiv Castle' 'dey meroc'
```

Using named arguments:
```bash
gm.settlement.set_owner_clan settlement:pen clan:clan_vlandia_1
```

**Output:**
```
Settlement 'Pendraic' (ID: town_EN1) ownership changed:
Owner: Lucon -> Derthert
Owner Clan: senate -> dey Meroc
Map Faction: Northern Empire -> Kingdom of Vlandia
```

## Ownership Transfer Effects

When a settlement owner clan is changed via this command:
- **Owner** is set to the clan's leader
- **Owner Clan** is updated to the specified clan
- **Map Faction** is updated to the clan's kingdom (if any)
- Settlement garrison and militia remain unchanged
- Existing buildings and resources are preserved

## Error Conditions

- Settlement has no Town component (not a city or castle)
- Clan has no leader

## Usage Scenarios

**Transfer territory to a clan:**
```bash
gm.settlement.set_owner_clan Poros meroc
```

**Give a castle to a specific clan:**
```bash
gm.settlement.set_owner_clan 'Vladiv Castle' 'dey meroc'
```

**Consolidate territory under one clan:**
```bash
gm.settlement.set_owner_clan pen meroc
gm.settlement.set_owner_clan pravend meroc
```

## Related Commands

- [gm.settlement.set_owner](API-Settlement-set_owner) - Change settlement owner by hero
- [gm.settlement.set_loyalty](API-Settlement-set_loyalty) - Set settlement loyalty (may be affected by ownership change)
- [gm.settlement.set_culture](API-Settlement-set_culture) - Change settlement culture
- [Settlement Overview](API-Settlement-Overview) - All settlement commands

**Last Updated:** 2026-03-15
