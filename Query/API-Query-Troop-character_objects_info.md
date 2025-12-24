# Query character_objects_info

**Endpoint:** `gm.query.character_objects_info`

## Syntax

```
gm.query.character_objects_info <characterId>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `characterId` | string | Yes | Character object identifier (StringId or partial name match) |

## Description

Get detailed information about a specific character object, whether it's a hero or a troop. Returns comprehensive details including stats, equipment, tier, culture, and upgrade paths (for troops).

## Examples

Get detailed info about a troop:
```bash
gm.query.character_objects_info imperial_legionary
```

**Output:**
```
Character Object Information:
ID: imperial_legionary
Name: Imperial Legionary
Type: Troop
Culture: Empire
Tier: 4
Level: 25
IsHero: false
[Additional troop details including stats and equipment]
```

Get info about a hero character object:
```bash
gm.query.character_objects_info lord_1_1
```

## Related Commands

- [API-Query-Troop-character_objects](API-Query-Troop-character_objects) - Search character objects
- [API-Query-Troop-character_objects_any](API-Query-Troop-character_objects_any) - Search with OR logic
- [API-Query-Troop-troop_info](API-Query-Troop-troop_info) - Get troop details
- [API-Query-Hero-hero_info](API-Query-Hero-hero_info) - Get hero details
- [API-Query-Overview](API-Query-Overview) - Query command overview

**Last Updated:** 2025-12-23
