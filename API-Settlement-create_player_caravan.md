# gm.settlement.create_player_caravan

**Endpoint:** `gm.settlement.create_player_caravan`

## Syntax

```
gm.settlement.create_player_caravan <settlement> [leader_hero]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) |
| `leader_hero` | string | No | Hero identifier for companion to lead the caravan (StringId or partial name match) |

## Description

Creates a new caravan for the player's clan. The caravan will travel between settlements conducting trade and generate trade profits for the player's clan. Optionally, you can specify a companion hero from your clan to lead the caravan, which can improve its effectiveness and survival.

If no leader is specified, the command will automatically try to find an available companion in the player's clan who is not currently in a party, not imprisoned, and active. If no suitable companion is found, the caravan will still be created but without a designated leader.

The caravan is owned by the player (Main Hero) and contributes to clan income through trade activities. Caravans can be attacked by bandits or hostile parties, so having a skilled companion as leader can improve survivability.

NOTE: Settlement must be a city. Caravans can only be created in cities, not in castles, villages, or hideouts.

## Example

### Creating a Caravan Without Specifying a Leader

```bash
gm.settlement.create_player_caravan pen
```

**Output:**
```
Created player caravan in '{Settlement Name}' (ID: {settlement_id}) (no leader assigned).
The caravan will generate trade profits for your clan.
```

### Creating a Caravan With a Specific Companion Leader

```bash
gm.settlement.create_player_caravan pen companion_hero
```

**Output:**
```
Created player caravan in '{Settlement Name}' (ID: {settlement_id}) led by {Companion Name}.
The caravan will generate trade profits for your clan.
```

## Usage Tips

**Finding Companions:** Use query commands to find available companions in your clan:
```bash
gm.query.hero_any clan:player occupation:wanderer
```

**Leader Benefits:** Assigning a companion as caravan leader provides:
- Better combat effectiveness against bandits
- Improved trade negotiations
- Experience gain for the companion
- Better decision-making in dangerous situations

**Managing Multiple Caravans:** You can create multiple player caravans for increased trade income:
```bash
gm.settlement.create_player_caravan pen companion_1
gm.settlement.create_player_caravan pravend companion_2
gm.settlement.create_player_caravan vostrum companion_3
```

**Companion Requirements:** The specified leader must:
- Be a member of the player's clan
- Not already be in a party
- Not be imprisoned
- Be active (not dead or disabled)

**City Requirement:** Only cities can create caravans:
- Cities: Supported
- Castles: Not supported
- Villages: Not supported
- Hideouts: Not supported

## Related Commands

- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands
- [API-Settlement-create_notable_caravan](API-Settlement-create_notable_caravan) - Create notable-owned caravans
- [API-Settlement-spawn_wanderer](API-Settlement-spawn_wanderer) - Spawn wanderer heroes
- [gm.query.hero](API-Query-Hero-hero) - Find heroes by name
- [gm.query.hero_any](API-Query-Hero-hero_any) - Advanced hero search
- [gm.query.settlement](API-Query-Settlement) - Find settlements by name

**Last Updated:** 2025-12-17