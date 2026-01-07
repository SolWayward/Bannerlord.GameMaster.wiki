# Bandit destroy_bandit_parties

**Endpoint:** `gm.bandit.destroy_bandit_parties`

## Syntax

```
gm.bandit.destroy_bandit_parties <banditType> [count]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `banditType` | string | Yes | Bandit type(s) to destroy. Use 'all', single type, or comma-separated list |
| `count` | int | No | Number of parties to destroy. Omit to destroy ALL matching parties |

### Valid Bandit Types

- `all` - All bandit types
- `looters` - Basic bandits
- `deserters`, `desert`, `desert_bandits` - Deserter bandits
- `forest`, `forest_bandits` - Forest bandits
- `mountain`, `mountain_bandits` - Mountain bandits
- `sea_raiders`, `sea` - Sea raiders
- `steppe`, `steppe_bandits` - Steppe bandits
- `corsairs`, `southern_pirates`, `pirates` - Corsairs (Warsails DLC only)

## Named Arguments

Supports named argument notation:
- `banditType:<value>` or `type:<value>` - Specify bandit type
- `count:<value>` - Specify count limit

## Examples

### Example 1: Destroy All Looter Parties

```bash
gm.bandit.destroy_bandit_parties looters
```

**Output:**
```
Destroyed 15 bandit parties (all).
Types: Looters

Remaining Counts:
Total Parties: 30
Total Hideouts: 12
...
```

### Example 2: Destroy Limited Number of Parties

```bash
gm.bandit.destroy_bandit_parties forest 10
```

**Output:**
```
Destroyed 10 bandit parties (requested: 10).
Types: Forest Bandits

Remaining Counts:
...
```

### Example 3: Destroy Multiple Bandit Types

```bash
gm.bandit.destroy_bandit_parties looters,deserters,steppe
```

**Output:**
```
Destroyed 25 bandit parties (all).
Types: Looters, Deserters, Steppe Bandits

Remaining Counts:
...
```

### Example 4: Using Named Arguments

```bash
gm.bandit.destroy_bandit_parties type:sea_raiders count:5
```

**Output:**
```
Destroyed 5 bandit parties (requested: 5).
Types: Sea Raiders

Remaining Counts:
...
```

### Example 5: Destroy All Bandits

```bash
gm.bandit.destroy_bandit_parties all
```

**Output:**
```
Destroyed 45 bandit parties (all).
Types: Looters, Deserters, Forest Bandits, Mountain Bandits, Sea Raiders, Steppe Bandits

Remaining Counts:
Total Parties: 0
...
```

## Use Cases

- Reduce early-game harassment by removing looters
- Clear trade routes by removing specific bandit types
- Reduce overall bandit pressure for specific regions
- Create custom difficulty by selectively removing bandit types
- Test scenarios with reduced bandit presence

## Notes

- If all bandit parties linked to a hideout are destroyed the hideout is also considered cleared by the game
- Remaining hideouts will spawn new parties over time
- Count parameter limits removal but may destroy fewer if insufficient parties exist
- Comma-separated types must have NO SPACES between them

## Related Commands

- [API-Bandit-count](API-Bandit-count) - Check bandit counts
- [API-Bandit-clear_hideouts](API-Bandit-clear_hideouts) - Clear bandit hideouts
- [API-Bandit-remove_all](API-Bandit-remove_all) - Remove all bandits
- [API-Bandit-Overview](API-Bandit-Overview) - Bandit command overview

**Last Updated:** 2026-01-06
