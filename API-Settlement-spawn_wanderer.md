# gm.settlement.spawn_wanderer

**Endpoint:** `gm.settlement.spawn_wanderer`

## Syntax

```
gm.settlement.spawn_wanderer <settlement>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) |

## Description

Spawns a random wanderer hero with proper name, portrait, and stats in the specified settlement. The wanderer is created from available wanderer templates in the game and is automatically placed in the settlement as an active NPC. Wanderers can be recruited as companions by the player or other lords.

The command selects a random wanderer template from the game's database, creates a unique hero instance with age between 25-35, and ensures proper initialization as an active wanderer in the settlement.

NOTE: Settlement must be a city or castle. Wanderers cannot be spawned in villages or hideouts.

## Example

```bash
gm.settlement.spawn_wanderer pen
```

**Output:**
```
Spawned wanderer '{Wanderer Name}' (ID: {wanderer_id}) in '{Settlement Name}'.
Template: {Template Name} | Age: {Age} | Occupation: Wanderer
```

## Usage Tips

**Multiple Wanderers:** Run the command multiple times to spawn multiple wanderers in the same or different settlements:
```bash
gm.settlement.spawn_wanderer pen
gm.settlement.spawn_wanderer pravend
gm.settlement.spawn_wanderer vostrum
```

**Settlement Type Requirements:**
- Cities: Supported
- Castles: Supported
- Villages: Not supported
- Hideouts: Not supported

**Finding Wanderers:** After spawning, wanderers will appear in the settlement's notable list and can be found in taverns.

## Related Commands

- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands
- [API-Settlement-create_notable_caravan](API-Settlement-create_notable_caravan) - Create notable-owned caravans
- [API-Settlement-create_player_caravan](API-Settlement-create_player_caravan) - Create player caravans
- [gm.query.settlement](API-Query-Settlement) - Find settlements by name

**Last Updated:** 2025-12-17