# gm.caravan.disband_notable_caravans

**Endpoint:** `gm.caravan.disband_notable_caravans`

## Syntax

```
gm.caravan.disband_notable_caravans <count>
gm.caravan.disband_notable_caravans count=<count>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `count` | integer or "all" | Yes | Number of notable caravans to disband, or "all" to disband all notable caravans |

## Description

Disbands random caravans from notable-owned caravans only. The command randomly selects caravans from the pool of caravans owned by notables (wealthy merchants and artisans in settlements) and initiates their disbanding process. This command is useful for managing the NPC merchant caravan population without affecting player or lord-owned caravans.

Notable caravans represent the economic activity of settlement merchants and artisans. Disbanding these caravans can impact local trade networks and settlement prosperity.

The command returns a count of how many caravans had disband initiated and displays the current caravan state using the same formatted output as [`gm.caravan.count`](API-Caravan-count).

**Important Notes:**
- Only affects notable-owned caravans (caravans owned by settlement merchants/artisans)
- Selection is random from notable caravans only
- Does not affect Player or NPC Lord caravans
- Notable caravans typically represent the majority of trade activity
- Useful for managing NPC merchant trade capacity

## Examples

### Disband a specific number of notable caravans

```bash
gm.caravan.disband_notable_caravans 10
```

**Output:**
```
Disband initiated for 10 caravans.

Total Caravans: 40 active, 10 disbanding (50 total)

By Owner Type:
  Player: 10 active, 0 disbanding (10 total)
  Notable: 14 active, 10 disbanding (24 total)
  NPC Lord: 16 active, 0 disbanding (16 total)
```

### Disband all notable caravans

```bash
gm.caravan.disband_notable_caravans all
```

**Output:**
```
Disband initiated for 24 caravans.

Total Caravans: 26 active, 24 disbanding (50 total)

By Owner Type:
  Player: 10 active, 0 disbanding (10 total)
  Notable: 0 active, 24 disbanding (24 total)
  NPC Lord: 16 active, 0 disbanding (16 total)
```

### Named argument syntax

```bash
gm.caravan.disband_notable_caravans count=15
```

### Error case - invalid count

```bash
gm.caravan.disband_notable_caravans -10
```

**Output:**
```
Error: Count must be a positive integer or 'all'.
```

### Error case - no notable caravans

```bash
gm.caravan.disband_notable_caravans 5
```

**Output:**
```
Error: No active notable caravans available to disband.
```

## Usage Tips

**Economic Simulation:**
```bash
# Check current distribution
gm.caravan.count

# Reduce notable merchant activity
gm.caravan.disband_notable_caravans 15

# Observe impact on settlement economies
```

**Trade Network Testing:**
```bash
# Remove all notable caravans to test trade impact
gm.caravan.disband_notable_caravans all

# Create controlled number of notable caravans
gm.caravan.create_notable_caravans 20
```

**Wartime Scenario:**
```bash
# Simulate wartime trade disruption
gm.caravan.disband_notable_caravans 20

# Later, simulate peace recovery
gm.caravan.create_notable_caravans 30
```

**Balanced Economy:**
```bash
# Clear all notable caravans
gm.caravan.disband_notable_caravans all

# Rebuild with specific distribution
gm.caravan.create_player_caravans 10
gm.caravan.create_notable_caravans 25
gm.caravan.create_npc_lord_caravans 15
```

**Performance Testing:**
```bash
# Test game performance with fewer notable caravans
gm.caravan.disband_notable_caravans 20

# Monitor framerate and AI behavior
```

## Related Commands

- [`API-Caravan-disband_caravans`](API-Caravan-disband_caravans) - Disband from all caravans (any owner)
- [`API-Caravan-disband_player_caravans`](API-Caravan-disband_player_caravans) - Disband only player-owned caravans
- [`API-Caravan-disband_npc_lord_caravans`](API-Caravan-disband_npc_lord_caravans) - Disband only NPC lord-owned caravans
- [`API-Caravan-create_notable_caravans`](API-Caravan-create_notable_caravans) - Create new notable caravans
- [`API-Caravan-count`](API-Caravan-count) - Display current caravan counts
- [`API-Caravan-Overview`](API-Caravan-Overview) - All caravan commands

**Last Updated:** 2025-01-07
