# [TROOP] Troop Management Commands

**Category:** Troop Management
**Commands:** 1 command
**API Version:** 1.0.0
**Status:** STABLE

---

## Overview

Troop management commands provide control over military units in Mount & Blade II: Bannerlord. These commands enable you to add troops (nameless soldiers) to hero parties, allowing you to quickly build armies, reinforce companions, or strengthen allied lords for military campaigns.

Troops are CharacterObjects representing nameless military units such as infantry, archers, cavalry, and specialized units. Unlike heroes, troops exist as quantities rather than individual characters. The troop management system allows you to rapidly assemble armies of specific unit types, create balanced force compositions, and test military scenarios without the time investment of traditional recruitment.

All troop commands require campaign mode to be active. Heroes must have valid parties to receive troops, and standard party size limits still apply. Troops are added immediately to party rosters, ready for deployment in battles and sieges.

---

## Command Reference

### Quick Reference Table

| Command | Description | Category | Status |
|---------|-------------|----------|--------|
| [[API-Troop-give_hero_troops\|gm.troops.give_hero_troops]] | Add troops to hero party | Distribution | STABLE |

---

## Command Categories

### Troop Distribution

Commands for distributing military units to hero parties.

**gm.troops.give_hero_troops** - Adds a specified number of troops to a hero's party. This is the primary method for military force creation and reinforcement. Supports any troop type (infantry, archers, cavalry, etc.) and can add up to 10,000 troops per command. The hero must have a party, and the troop cannot be a hero character (only regular units).

---

## Common Parameters

### Troop Query
The troop query parameter accepts:
- **StringId** - Exact troop identifier (e.g., `imperial_recruit`, `battanian_fian_champion`)
- **Partial Name** - Substring match in troop name (e.g., `imperial`, `fian`, `knight`)
- Searches all CharacterObjects representing troops

### Hero Query
The hero query parameter accepts:
- **StringId** - Exact hero identifier (e.g., `lord_1_1`, `wanderer_empire_1`)
- **Partial Name** - Substring match in hero name
- **Special Keywords** - `player` for the player character

### Count
- **Range:** 1 to 10,000 troops per command
- **Type:** Integer
- Troops are added immediately to party roster

---

## Usage Examples

### Example 1: Building a Starting Army

Create a basic balanced force for the player:

```
gm.troops.give_hero_troops imperial_recruit 50 player
gm.troops.give_hero_troops battanian_tribesman 50 player
gm.troops.give_hero_troops aserai_recruit 30 player
```

**Result:** Player receives 130 recruits from multiple cultures for diverse army composition.

### Example 2: Elite Force Assembly

Build a powerful army with high-tier troops:

```
gm.troops.give_hero_troops imperial_legionary 30 player
gm.troops.give_hero_troops battanian_fian_champion 20 player
gm.troops.give_hero_troops vlandian_knight 15 player
gm.troops.give_hero_troops imperial_elite_cataphract 10 player
```

**Result:** Player has an elite 75-troop force with specialized high-tier units.

### Example 3: Companion Reinforcement

Give troops to companions in your party:

```
gm.troops.give_hero_troops imperial_infantry 25 companion_name
gm.troops.give_hero_troops empire_horseman 10 companion_name
```

**Result:** Companion receives 35 troops for independent operations.

### Example 4: Ally Strengthening

Reinforce allied lords for campaign support:

```
gm.troops.give_hero_troops imperial_palatine_guard 20 lord_1_1
gm.troops.give_hero_troops imperial_elite_cataphract 15 lord_1_1
gm.troops.give_hero_troops imperial_bucellarii 10 lord_1_1
```

**Result:** Allied lord has a stronger army for coordinated military operations.

### Example 5: Balanced Army Composition

Create a tactically balanced force:

```
gm.troops.give_hero_troops imperial_legionary 40 player
gm.troops.give_hero_troops imperial_archer 30 player
gm.troops.give_hero_troops imperial_cavalry 20 player
gm.troops.give_hero_troops imperial_cataphract 10 player
```

**Result:** 100-troop army with 40% infantry, 30% archers, 30% cavalry.

---

## Best Practices

### TIP: Use Troop Query Commands First

Before adding troops, use [[API-Query-Overview|query commands]] to find exact troop identifiers:

```
gm.query.troop imperial tier3
gm.query.troop battanian ranged tier4
gm.query.troop cavalry tier5 sort:level:desc
```

This ensures you're adding the correct troop type and helps discover available units.

### TIP: Consider Upgrade Paths

When building armies, consider troop upgrade trees:
- Add lower-tier troops for natural progression
- Add high-tier troops for immediate power
- Mix tiers for balanced costs and effectiveness

### TIP: Party Size Limits

Remember that party size limits still apply:
- Check hero's party size capacity before adding troops
- Commands may fail if party is at maximum capacity
- Clan tier affects maximum party size

### TIP: Unit Type Balance

Create effective armies with balanced composition:
- 40-50% Infantry (frontline, shield wall)
- 30-40% Archers (ranged support)
- 20-30% Cavalry (flanking, pursuit)

Adjust ratios based on tactical preferences and terrain.

### TIP: Cultural Troop Considerations

Different cultures have specialized strengths:
- **Imperial** - Balanced units, strong heavy infantry
- **Vlandia** - Excellent heavy cavalry
- **Sturgia** - Superior infantry
- **Aserai** - Fast cavalry, mobile archers
- **Khuzait** - Mounted archers, horse archers
- **Battania** - Elite archers (Fian Champions)

---

## Notes & Warnings

### WARNING: Hero Must Have a Party

Heroes must belong to a party to receive troops:
- Wanderers without parties cannot receive troops
- Imprisoned heroes typically lack parties
- Dead heroes cannot receive troops

Use [[API-Hero-Overview|hero query commands]] to verify party status first.

### WARNING: Cannot Add Hero Characters

The command only accepts regular troop CharacterObjects:
- Heroes (lords, companions, wanderers) cannot be added as troops
- Named characters must be recruited through normal game mechanics
- Attempting to add heroes generates an error

### NOTE: Non-Leader Heroes

If a hero is not their party's leader (e.g., companion in player party):
- Troops are still added successfully
- Troops go to the party the hero belongs to
- Party leader retains command of all troops
- This is normal behavior for party members

### NOTE: Immediate Addition

Troops are added to the party roster immediately:
- No recruitment time required
- No morale impact from instant addition
- Troops are ready for immediate deployment
- Party wages increase based on troop count and tier

### NOTE: Troop Tier Impact

Higher-tier troops provide:
- Better combat performance
- Higher wages (increased costs)
- Better equipment
- Superior stats and abilities

Balance cost vs. effectiveness based on your needs.

---

## Related Documentation

### Command Groups
- [[API-Hero-Overview|Hero Management Commands]] - Manage heroes who command troops
- [[API-Clan-Overview|Clan Management Commands]] - Clan resources for troop wages
- [[API-Query-Overview|Query Commands]] - Search for troop types

### Query Commands
For finding specific troops before adding:
- `gm.query.troop` - Search troops by name, culture, tier
- `gm.query.troop <name> <filters>` - Filter by tier, equipment type
- `gm.query.troop <culture> <tier> sort:level:desc` - Sorted results

### Reference Materials
- [[Reference-Cultures|Cultures Reference]] - Cultural troop specializations
- [[Reference-Factions|Factions Reference]] - Faction-specific units

### User Guides
- [[Guide-Quick-Start|Quick Start Guide]] - Getting started with GameMaster commands
- [[Guide-Best-Practices|Best Practices]] - Recommended usage patterns
- [[Guide-Troubleshooting|Troubleshooting]] - Common issues and solutions

---

**Last Updated:** 2025-12-16
**API Version:** 1.0.0

[Return to API Reference](API-Reference) | [Home](Home)