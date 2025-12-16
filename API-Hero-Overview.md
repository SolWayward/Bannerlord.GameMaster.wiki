# [HERO] Hero Management Commands

**Category:** Hero Management
**Commands:** 10 commands
**API Version:** 1.0.0
**Status:** STABLE

---

## Overview

Hero management commands provide comprehensive control over individual characters in Mount & Blade II: Bannerlord. These commands allow you to modify hero properties, manage clan affiliations, control hero states (alive, dead, imprisoned), and configure relationships between heroes.

Heroes are the foundation of Bannerlord's character system, representing lords, companions, wanderers, merchants, and notables. The hero management command set enables you to create custom scenarios, test gameplay mechanics, balance relationships, and manipulate hero attributes for roleplaying purposes.

All hero management commands require campaign mode to be active. Many operations permanently modify game state, so it's recommended to backup your save file before performing irreversible actions like killing heroes or removing them from clans.

---

## Command Reference

### Quick Reference Table

| Command | Description | Category | Status |
|---------|-------------|----------|--------|
| [gm.hero.set_clan](API-Hero-set_clan) | Transfer hero to different clan | Clan Management | STABLE |
| [gm.hero.remove_clan](API-Hero-remove_clan) | Remove hero from their clan | Clan Management | STABLE |
| [gm.hero.kill](API-Hero-kill) | Kill a hero permanently | State Management | STABLE |
| [gm.hero.imprison](API-Hero-imprison) | Imprison a hero | State Management | STABLE |
| [gm.hero.release](API-Hero-release) | Release hero from captivity | State Management | STABLE |
| [gm.hero.set_age](API-Hero-set_age) | Set hero's age | Attributes | STABLE |
| [gm.hero.set_gold](API-Hero-set_gold) | Set hero's gold amount | Attributes | STABLE |
| [gm.hero.add_gold](API-Hero-add_gold) | Add or subtract gold | Attributes | STABLE |
| [gm.hero.heal](API-Hero-heal) | Heal hero to full health | Attributes | STABLE |
| [gm.hero.set_relation](API-Hero-set_relation) | Set relationship between heroes | Relationships | STABLE |

---

## Command Categories

### Clan Management Commands

Commands for managing hero clan affiliations and memberships.

**gm.hero.set_clan** - Transfer a hero from their current clan to another clan. Useful for rebalancing factions or creating custom clan compositions.

**gm.hero.remove_clan** - Remove a hero from their current clan, leaving them without clan affiliation. Creates independent wanderers or free agents.

### State Management Commands

Commands for controlling hero life states and imprisonment status.

**gm.hero.kill** - Permanently kills a hero. This action cannot be undone. Optionally displays the in-game death log notification.

**gm.hero.imprison** - Makes one hero a prisoner of another. The captor must have a valid party or settlement to hold prisoners.

**gm.hero.release** - Frees a hero from captivity, returning them to active status. Hero must currently be imprisoned.

### Attribute Management Commands

Commands for modifying hero attributes, resources, and health.

**gm.hero.set_age** - Sets a hero's age to a specific value (0-128 range). Affects eligibility for marriage and other age-dependent game mechanics.

**gm.hero.set_gold** - Sets a hero's gold to an exact amount. Useful for balancing hero wealth or testing economic scenarios.

**gm.hero.add_gold** - Adds or subtracts gold from a hero's current amount. Use negative values to reduce gold.

**gm.hero.heal** - Instantly heals a hero to maximum hit points. Cannot revive dead heroes.

### Relationship Management Commands

Commands for managing diplomatic and personal relationships between heroes.

**gm.hero.set_relation** - Sets the relationship value between two heroes. Relations range from -100 (enemies) to 100 (close friends). Affects diplomacy, marriage eligibility, and hero interactions.

---

## Common Parameters

### Hero Identifier
Most commands accept flexible hero identification:
- **StringId** - Exact game identifier (e.g., `lord_1_1`, `wanderer_empire_1`)
- **Partial Name** - Substring match in hero name (e.g., `raganvad`, `john`)
- **Special Keywords** - `player` for the player character

### Clan Identifier
Commands involving clans accept:
- **StringId** - Exact clan identifier (e.g., `clan_empire_south_1`)
- **Partial Name** - Substring match in clan name (e.g., `empire`, `battania`)

### Value Ranges
- **Age** - 0 to 128 (float values accepted)
- **Gold** - Any integer value (can be negative for subtraction)
- **Relation** - -100 to 100 (integer)

---

## Usage Examples

### Example 1: Creating a Custom Clan Composition

Transfer multiple heroes to form a custom clan:

```
gm.hero.set_clan wanderer_empire_1 clan_empire_south_1
gm.hero.set_clan wanderer_empire_2 clan_empire_south_1
gm.hero.set_clan lord_3_2 clan_empire_south_1
```

**Result:** Three heroes are now members of the same clan, creating a custom faction composition.

### Example 2: Diplomatic Relationship Management

Improve relations between allied heroes:

```
gm.hero.set_relation lord_1_1 lord_2_1 75
gm.hero.set_relation lord_1_1 lord_3_1 50
```

**Result:** Lord 1_1 now has strong positive relationships with two other lords, improving diplomacy.

### Example 3: Prisoner Management Workflow

Capture and later release a hero:

```
gm.hero.imprison lord_battania_1 player
```

Later, after desired story/gameplay:

```
gm.hero.release lord_battania_1
```

**Result:** Hero is first captured, then released when appropriate.

### Example 4: Economic Balance

Distribute wealth among heroes:

```
gm.hero.set_gold lord_1_1 50000
gm.hero.add_gold wanderer_1 10000
gm.hero.add_gold merchant_1 25000
```

**Result:** Heroes have balanced starting wealth for custom scenarios.

### Example 5: Age Adjustment for Marriage Eligibility

Set appropriate ages for marriage scenarios:

```
gm.hero.set_age lord_1_1 25
gm.hero.set_age lady_2_1 22
gm.hero.set_relation lord_1_1 lady_2_1 30
```

**Result:** Heroes are set to appropriate ages with positive relationship for marriage potential.

---

## Best Practices

### TIP: Use Query Commands First

Always use [query commands](API-Query-Overview) to find exact hero StringIds before executing management commands:

```
gm.query.hero raganvad
```

This ensures you're targeting the correct hero and reduces errors from ambiguous partial name matches.

### TIP: Backup Save Files

Before executing permanent actions (kill, remove_clan), create a save game backup. These operations cannot be undone through commands.

### TIP: Verify Hero State

Check hero status with query commands before imprisonment or release operations:

```
gm.query.hero_info lord_1_1
```

This confirms the hero's current state (alive, dead, prisoner) before attempting state changes.

### TIP: Incremental Gold Changes

Use `add_gold` instead of `set_gold` when adjusting hero wealth incrementally. This preserves existing wealth and avoids accidentally zeroing hero gold.

### TIP: Relationship Balance

When setting relationships, consider the broader diplomatic network. A hero with exclusively high or low relationships may behave unexpectedly in AI decision-making.

---

## Notes & Warnings

### WARNING: Permanent Actions

The following commands permanently modify game state and cannot be undone:
- `gm.hero.kill` - Permanently removes hero from active gameplay
- `gm.hero.remove_clan` - Cannot be undone without re-executing set_clan

Always backup save files before these operations.

### WARNING: Clan Transfer Limitations

When transferring heroes between clans:
- Clan leaders cannot be transferred (remove leadership first)
- Heroes with active parties may experience gameplay disruptions
- Kingdom rulers require special handling (change ruler before transfer)

### NOTE: Party Requirements

Some hero operations require the hero to belong to a party:
- Imprisonment requires captor to have a valid party or settlement
- Healing affects hero hit points (party member status doesn't matter)
- Gold operations work on all heroes regardless of party status

### NOTE: Relationship Thresholds

Relationship values have specific gameplay thresholds:
- **Below -10** - Heroes dislike each other, affecting diplomacy
- **-10 to 10** - Neutral relationship
- **Above 10** - Positive relationship, improves cooperation
- **Above 50** - Strong friendship, enables marriage consideration

### NOTE: Age Mechanics

Hero age affects:
- Marriage eligibility (typically 18+)
- Death probability (increases with age)
- Physical attribute decay (very high ages)
- Coming of age events (around 18)

---

## Related Documentation

### Command Groups
- [Clan Management Commands](API-Clan-Overview) - Manage clans that heroes belong to
- [Kingdom Management Commands](API-Kingdom-Overview) - Manage kingdoms and diplomacy
- [Item Management Commands](API-Item-Overview) - Manage hero equipment and inventory
- [Query Commands](API-Query-Overview) - Search and find heroes

### Reference Materials
- [Cultures Reference](Reference-Cultures) - Cultural backgrounds for heroes
- [Traits Reference](Reference-Traits) - Personality traits affecting hero behavior
- [Skills Reference](Reference-Skills) - Hero skills and progression
- [Attributes Reference](Reference-Attributes) - Physical and mental attributes
- [Factions Reference](Reference-Factions) - Political affiliations and kingdoms

### User Guides
- [Quick Start Guide](Guide-Quick-Start) - Getting started with GameMaster commands
- [Best Practices](Guide-Best-Practices) - Recommended usage patterns
- [Troubleshooting](Guide-Troubleshooting) - Common issues and solutions

---

**Last Updated:** 2025-12-16
**API Version:** 1.0.0

[Return to API Reference](API-Reference) | [Home](Home)