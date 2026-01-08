# gm.caravan.disband_npc_lord_caravans

**Endpoint:** `gm.caravan.disband_npc_lord_caravans`

## Syntax

```
gm.caravan.disband_npc_lord_caravans <count>
gm.caravan.disband_npc_lord_caravans count=<count>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `count` | integer or "all" | Yes | Number of NPC lord caravans to disband, or "all" to disband all NPC lord caravans |

## Description

Disbands random caravans from NPC lord-owned caravans only. The command randomly selects caravans from the pool of caravans owned by NPC lords (nobles and clan leaders) and initiates their disbanding process. This command is useful for managing the noble-owned caravan population without affecting player or notable-owned caravans.

NPC lord caravans represent the economic investments of noble houses and clans. Disbanding these caravans can impact kingdom economies and the wealth of individual noble families.

The command returns a count of how many caravans had disband initiated and displays the current caravan state using the same formatted output as [`gm.caravan.count`](API-Caravan-count).

**Important Notes:**
- Only affects NPC lord-owned caravans (caravans owned by noble lords and clan leaders)
- Selection is random from NPC lord caravans only
- Does not affect Player or Notable caravans
- NPC lord caravans represent noble house economic investments
- Useful for managing noble-owned trade capacity

## Examples

### Disband a specific number of NPC lord caravans

```bash
gm.caravan.disband_npc_lord_caravans 8
```

**Output:**
```
Disband initiated for 8 caravans.

Total Caravans: 42 active, 8 disbanding (50 total)

By Owner Type:
  Player: 10 active, 0 disbanding (10 total)
  Notable: 24 active, 0 disbanding (24 total)
  NPC Lord: 8 active, 8 disbanding (16 total)
```

### Disband all NPC lord caravans

```bash
gm.caravan.disband_npc_lord_caravans all
```

**Output:**
```
Disband initiated for 16 caravans.

Total Caravans: 34 active, 16 disbanding (50 total)

By Owner Type:
  Player: 10 active, 0 disbanding (10 total)
  Notable: 24 active, 0 disbanding (24 total)
  NPC Lord: 0 active, 16 disbanding (16 total)
```

### Named argument syntax

```bash
gm.caravan.disband_npc_lord_caravans count=5
```

### Error case - invalid count

```bash
gm.caravan.disband_npc_lord_caravans abc
```

**Output:**
```
Error: Count must be a positive integer or 'all'.
```

### Error case - no NPC lord caravans

```bash
gm.caravan.disband_npc_lord_caravans 10
```

**Output:**
```
Error: No active NPC lord caravans available to disband.
```

## Usage Tips

**Noble Economy Testing:**
```bash
# Check current distribution
gm.caravan.count

# Reduce noble lord economic activity
gm.caravan.disband_npc_lord_caravans 10

# Observe impact on lord wealth and clan finances
```

**Kingdom Economic Warfare:**
```bash
# Simulate economic damage to enemy nobles
gm.caravan.disband_npc_lord_caravans all

# Monitor kingdom economic recovery
```

**Balanced Distribution:**
```bash
# Clear all NPC lord caravans
gm.caravan.disband_npc_lord_caravans all

# Create new balanced distribution
gm.caravan.create_player_caravans 8
gm.caravan.create_notable_caravans 30
gm.caravan.create_npc_lord_caravans 12
```

**Civil War Scenario:**
```bash
# Simulate noble house economic collapse
gm.caravan.disband_npc_lord_caravans 15

# Test impact on clan power and relations
```

**AI Behavior Testing:**
```bash
# Remove NPC lord caravans to test AI responses
gm.caravan.disband_npc_lord_caravans all

# Observe how AI lords adjust to loss of trade income
```

**Progressive Decline:**
```bash
# Simulate gradual economic decline
gm.caravan.disband_npc_lord_caravans 5
# Wait and observe
gm.caravan.disband_npc_lord_caravans 5
# Monitor noble house responses
gm.caravan.disband_npc_lord_caravans 3
```

## Related Commands

- [`API-Caravan-disband_caravans`](API-Caravan-disband_caravans) - Disband from all caravans (any owner)
- [`API-Caravan-disband_player_caravans`](API-Caravan-disband_player_caravans) - Disband only player-owned caravans
- [`API-Caravan-disband_notable_caravans`](API-Caravan-disband_notable_caravans) - Disband only notable-owned caravans
- [`API-Caravan-create_npc_lord_caravans`](API-Caravan-create_npc_lord_caravans) - Create new NPC lord caravans
- [`API-Caravan-count`](API-Caravan-count) - Display current caravan counts
- [`API-Caravan-Overview`](API-Caravan-Overview) - All caravan commands

**Last Updated:** 2025-01-07
