# Bandit count

**Endpoint:** `gm.bandit.count`

## Syntax

```
gm.bandit.count
```

## Parameters

This command takes no parameters.

## Description

Displays comprehensive statistics for all bandit parties and hideouts in the game world. Shows total counts and detailed breakdown by bandit type including Looters, Deserters, Forest Bandits, Mountain Bandits, Sea Raiders, Steppe Bandits, and Corsairs (if Warsails DLC is loaded).

## Example

```bash
gm.bandit.count
```

**Output:**
```
Bandit Statistics:
Total Parties: 45
Total Hideouts: 12

By Type:
  Looters: 15 parties, 3 hideouts
  Deserters: 8 parties, 2 hideouts
  Forest Bandits: 10 parties, 3 hideouts
  Mountain Bandits: 7 parties, 2 hideouts
  Sea Raiders: 3 parties, 1 hideouts
  Steppe Bandits: 2 parties, 1 hideouts
```

## Use Cases

- Monitor bandit populations before removal operations
- Verify results after executing bandit management commands
- Track bandit growth over time
- Identify which bandit types are most prevalent
- Plan targeted bandit reduction strategies

## Notes

- Corsairs only display if Warsails DLC is loaded
- This is a read-only command that does not modify game state
- Useful for checking bandit presence before using removal commands

## Related Commands

- [API-Bandit-destroy_bandit_parties](API-Bandit-destroy_bandit_parties) - Destroy bandit parties by type
- [API-Bandit-clear_hideouts](API-Bandit-clear_hideouts) - Clear bandit hideouts by type
- [API-Bandit-remove_all](API-Bandit-remove_all) - Remove all bandits
- [API-Bandit-Overview](API-Bandit-Overview) - Bandit command overview

**Last Updated:** 2026-01-06
