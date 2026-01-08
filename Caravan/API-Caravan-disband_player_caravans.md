# gm.caravan.disband_player_caravans

**Endpoint:** `gm.caravan.disband_player_caravans`

## Syntax

```
gm.caravan.disband_player_caravans <count>
gm.caravan.disband_player_caravans count=<count>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `count` | integer or "all" | Yes | Number of player caravans to disband, or "all" to disband all player caravans |

## Description

Disbands random caravans from player-owned caravans only. The command randomly selects caravans from the pool of caravans owned by the player and initiates their disbanding process. This command is useful for managing your own caravan fleet without affecting NPC-owned caravans.

When a caravan is disbanded, it begins the process of returning to its home settlement and disbanding its party. The player will receive back any troops and equipment from the disbanded caravans.

The command returns a count of how many caravans had disband initiated and displays the current caravan state using the same formatted output as [`gm.caravan.count`](API-Caravan-count).

**Important Notes:**
- Only affects player-owned caravans (caravans created by the player's clan)
- Selection is random from player caravans only
- Does not affect Notable or NPC Lord caravans
- Useful for managing your own caravan fleet size

## Examples

### Disband a specific number of player caravans

```bash
gm.caravan.disband_player_caravans 3
```

**Output:**
```
Disband initiated for 3 caravans.

Total Caravans: 47 active, 3 disbanding (50 total)

By Owner Type:
  Player: 7 active, 3 disbanding (10 total)
  Notable: 24 active, 0 disbanding (24 total)
  NPC Lord: 16 active, 0 disbanding (16 total)
```

### Disband all player caravans

```bash
gm.caravan.disband_player_caravans all
```

**Output:**
```
Disband initiated for 10 caravans.

Total Caravans: 40 active, 10 disbanding (50 total)

By Owner Type:
  Player: 0 active, 10 disbanding (10 total)
  Notable: 24 active, 0 disbanding (24 total)
  NPC Lord: 16 active, 0 disbanding (16 total)
```

### Named argument syntax

```bash
gm.caravan.disband_player_caravans count=5
```

### Error case - invalid count

```bash
gm.caravan.disband_player_caravans 0
```

**Output:**
```
Error: Count must be a positive integer or 'all'.
```

### Error case - no player caravans

```bash
gm.caravan.disband_player_caravans 5
```

**Output:**
```
Error: No active player caravans available to disband.
```

## Usage Tips

**Fleet Size Management:**
```bash
# Check how many player caravans you have
gm.caravan.count

# Reduce your fleet by a few caravans
gm.caravan.disband_player_caravans 3

# Create a more optimal fleet size
gm.caravan.create_player_caravans 5
```

**Economic Reset:**
```bash
# Clear all your caravans
gm.caravan.disband_player_caravans all

# Start fresh with new caravan strategy
gm.caravan.create_player_caravans 8
```

**Seasonal Adjustment:**
```bash
# Reduce caravans during wartime
gm.caravan.disband_player_caravans 4

# Rebuild during peacetime
gm.caravan.create_player_caravans 6
```

**Testing Scenarios:**
```bash
# Test with no player caravans
gm.caravan.disband_player_caravans all

# Observe game behavior and economy
# Gradually rebuild
gm.caravan.create_player_caravans 1
```

## Related Commands

- [`API-Caravan-disband_caravans`](API-Caravan-disband_caravans) - Disband from all caravans (any owner)
- [`API-Caravan-disband_notable_caravans`](API-Caravan-disband_notable_caravans) - Disband only notable-owned caravans
- [`API-Caravan-disband_npc_lord_caravans`](API-Caravan-disband_npc_lord_caravans) - Disband only NPC lord-owned caravans
- [`API-Caravan-create_player_caravans`](API-Caravan-create_player_caravans) - Create new player caravans
- [`API-Caravan-count`](API-Caravan-count) - Display current caravan counts
- [`API-Caravan-Overview`](API-Caravan-Overview) - All caravan commands

**Last Updated:** 2025-01-07
