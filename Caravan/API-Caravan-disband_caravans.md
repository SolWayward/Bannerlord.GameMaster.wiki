# gm.caravan.disband_caravans

**Endpoint:** `gm.caravan.disband_caravans`

## Syntax

```
gm.caravan.disband_caravans <count>
gm.caravan.disband_caravans count=<count>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `count` | integer or "all" | Yes | Number of caravans to disband, or "all" to disband all caravans |

## Description

Disbands random caravans from ALL caravans currently active in the game, regardless of owner type. The command randomly selects caravans from the entire pool of active caravans and initiates their disbanding process. When a caravan is disbanded, it begins the process of returning to its home settlement and disbanding its party.

The command returns a count of how many caravans had disband initiated and displays the current caravan state using the same formatted output as [`gm.caravan.count`](API-Caravan-count).

**Important Notes:**
- Caravans are disbanded immediately (the disband process is initiated)
- Selection is random across all owner types (Player, Notable, NPC Lord)
- The command affects the game economy by removing trade capacity
- Use with caution as disbanding too many caravans can disrupt trade

## Examples

### Disband a specific number of caravans

```bash
gm.caravan.disband_caravans 5
```

**Output:**
```
Disband initiated for 5 caravans.

Total Caravans: 45 active, 5 disbanding (50 total)

By Owner Type:
  Player: 8 active, 2 disbanding (10 total)
  Notable: 22 active, 2 disbanding (24 total)
  NPC Lord: 15 active, 1 disbanding (16 total)
```

### Disband all caravans

```bash
gm.caravan.disband_caravans all
```

**Output:**
```
Disband initiated for 50 caravans.

Total Caravans: 0 active, 50 disbanding (50 total)

By Owner Type:
  Player: 0 active, 10 disbanding (10 total)
  Notable: 0 active, 24 disbanding (24 total)
  NPC Lord: 0 active, 16 disbanding (16 total)
```

### Named argument syntax

```bash
gm.caravan.disband_caravans count=10
```

### Error case - invalid count

```bash
gm.caravan.disband_caravans -5
```

**Output:**
```
Error: Count must be a positive integer or 'all'.
```

### Error case - no active caravans

```bash
gm.caravan.disband_caravans 10
```

**Output:**
```
Error: No active caravans available to disband.
```

## Usage Tips

**Economic Impact Testing:**
```bash
# Check current caravan count
gm.caravan.count

# Disband half the caravans to test trade impact
gm.caravan.disband_caravans 25

# Monitor the game's trade recovery
```

**Scenario Reset:**
```bash
# Clear all caravans for a fresh start
gm.caravan.disband_caravans all

# Create new caravan distribution
gm.caravan.create_player_caravans 5
gm.caravan.create_notable_caravans 15
```

**Gradual Reduction:**
```bash
# Reduce caravans gradually to test economy
gm.caravan.disband_caravans 10
# Wait and observe
gm.caravan.disband_caravans 10
# Continue monitoring
```

**Targeted Cleanup:**
```bash
# For more selective disbanding, use specific owner-type commands:
gm.caravan.disband_player_caravans 5
gm.caravan.disband_notable_caravans 10
gm.caravan.disband_npc_lord_caravans 3
```

## Related Commands

- [`API-Caravan-disband_player_caravans`](API-Caravan-disband_player_caravans) - Disband only player-owned caravans
- [`API-Caravan-disband_notable_caravans`](API-Caravan-disband_notable_caravans) - Disband only notable-owned caravans
- [`API-Caravan-disband_npc_lord_caravans`](API-Caravan-disband_npc_lord_caravans) - Disband only NPC lord-owned caravans
- [`API-Caravan-count`](API-Caravan-count) - Display current caravan counts
- [`API-Caravan-Overview`](API-Caravan-Overview) - All caravan commands

**Last Updated:** 2025-01-07
