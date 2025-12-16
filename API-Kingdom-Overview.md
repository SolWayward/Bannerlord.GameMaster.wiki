# [KINGDOM] Kingdom Management Commands

**Category:** Kingdom Management
**Commands:** 8 commands
**API Version:** 1.0.0
**Status:** STABLE

---

## Overview

Kingdom management commands provide comprehensive control over the political entities and diplomatic landscape in Mount & Blade II: Bannerlord. These commands enable you to manipulate kingdom-clan relationships, manage diplomatic relations (war and peace), transfer territorial holdings (fiefs), change political leadership, and eliminate kingdoms from the game world.

Kingdoms are the highest-level political organizations in Bannerlord, encompassing multiple clans, controlling settlements (towns, castles, villages), and engaging in diplomacy and warfare. Each kingdom has a ruling clan, cultural identity, and complex diplomatic relationships with other kingdoms. The kingdom management system allows you to reshape the political map, create custom geopolitical scenarios, and test diplomatic mechanics.

All kingdom commands require campaign mode to be active. Many operations have far-reaching consequences affecting multiple clans, settlements, and diplomatic relationships simultaneously. Save file backups are strongly recommended before executing major political restructuring operations.

---

## Command Reference

### Quick Reference Table

| Command | Description | Category | Status |
|---------|-------------|----------|--------|
| [[API-Kingdom-add_clan\|gm.kingdom.add_clan]] | Add clan to kingdom | Clan Management | STABLE |
| [[API-Kingdom-remove_clan\|gm.kingdom.remove_clan]] | Remove clan from kingdom | Clan Management | STABLE |
| [[API-Kingdom-declare_war\|gm.kingdom.declare_war]] | Declare war between kingdoms | Diplomacy | STABLE |
| [[API-Kingdom-make_peace\|gm.kingdom.make_peace]] | Make peace between kingdoms | Diplomacy | STABLE |
| [[API-Kingdom-give_fief\|gm.kingdom.give_fief]] | Transfer settlement to kingdom | Territories | STABLE |
| [[API-Kingdom-give_fief_to_clan\|gm.kingdom.give_fief_to_clan]] | Transfer settlement to clan | Territories | STABLE |
| [[API-Kingdom-set_ruler\|gm.kingdom.set_ruler]] | Change kingdom ruler | Structure | STABLE |
| [[API-Kingdom-destroy\|gm.kingdom.destroy]] | Destroy/eliminate kingdom | Structure | STABLE |

---

## Command Categories

### Clan Management Commands

Commands for managing kingdom membership and clan affiliations.

**gm.kingdom.add_clan** - Adds a clan to a kingdom, making them a vassal. If the clan is already part of another kingdom, they automatically leave that kingdom first. This is the primary method for building custom kingdom compositions and reshaping political alliances.

**gm.kingdom.remove_clan** - Removes a clan from their current kingdom, making them an independent faction. The clan becomes politically autonomous but loses kingdom protection and benefits. Cannot remove the ruling clan (change ruler first).

### Diplomatic Relations Commands

Commands for managing war and peace between kingdoms.

**gm.kingdom.declare_war** - Declares war between two kingdoms, setting them as hostile factions. This affects all clans and heroes within both kingdoms, enabling military actions, raids, and sieges. War has far-reaching effects on trade, party behavior, and AI decision-making.

**gm.kingdom.make_peace** - Establishes peace between two kingdoms that are currently at war, ending hostilities. Peace enables trade, diplomatic interactions, and removes combat restrictions. Kingdoms must be at war for this command to work.

### Territorial Management Commands

Commands for transferring settlements and managing territorial holdings.

**gm.kingdom.give_fief** - Transfers a settlement (town or castle) to another kingdom. The settlement is automatically assigned to a random eligible clan within the target kingdom. Only towns and castles can be transferred (villages follow their parent settlement).

**gm.kingdom.give_fief_to_clan** - Transfers a settlement directly to a specific clan, giving them ownership of the fief. The settlement's kingdom alignment matches the clan's kingdom. More precise control than give_fief.

### Structure Management Commands

Commands for modifying kingdom political structure.

**gm.kingdom.set_ruler** - Changes the ruler of a kingdom by setting a new ruling clan. The specified hero becomes both the clan leader (if not already) and the kingdom ruler. This affects kingdom decision-making, diplomacy, and political influence.

**gm.kingdom.destroy** - Permanently destroys and eliminates a kingdom from the game. All settlements are transferred to other kingdoms, member clans become independent, and all diplomatic relations are ended. This action is irreversible.

---

## Common Parameters

### Kingdom Identifier
Most commands accept flexible kingdom identification:
- **StringId** - Exact game identifier (e.g., `empire`, `vlandia`, `battania`)
- **Partial Name** - Substring match in kingdom name (e.g., `emp`, `vland`)

### Clan Identifier
Commands involving clans accept:
- **StringId** - Exact clan identifier (e.g., `clan_empire_south_1`)
- **Partial Name** - Substring match in clan name

### Settlement Identifier
Settlement commands require:
- **StringId** - Exact settlement identifier (e.g., `town_empire_1`, `castle_battania_2`)
- Settlement names are case-sensitive
- Only towns and castles can be transferred

### Hero Identifier
Ruler commands accept:
- **StringId** - Exact hero identifier (e.g., `lord_1_1`)
- **Partial Name** - Substring match in hero name
- **Special Keywords** - `player` for the player character

---

## Usage Examples

### Example 1: Reshaping Kingdom Alliances

Transfer clans between kingdoms to create custom alliances:

```
gm.kingdom.add_clan clan_battania_1 empire
gm.kingdom.add_clan clan_vlandia_2 empire
gm.kingdom.remove_clan clan_empire_south_4
```

**Result:** Two clans join Empire, one becomes independent, reshaping political landscape.

### Example 2: Managing Diplomatic Relations

Control wars and peace between kingdoms:

```
gm.kingdom.declare_war empire battania
gm.kingdom.declare_war vlandia aserai
gm.kingdom.make_peace empire vlandia
```

**Result:** New wars started, existing conflict resolved, creating complex diplomatic scenario.

### Example 3: Territorial Redistribution

Transfer settlements to rebalance kingdom power:

```
gm.kingdom.give_fief town_empire_1 battania
gm.kingdom.give_fief castle_vlandia_2 empire
gm.kingdom.give_fief_to_clan town_aserai_3 clan_empire_south_1
```

**Result:** Settlements transferred between kingdoms, power balance adjusted.

### Example 4: Leadership Transition

Change kingdom ruler to create succession scenarios:

```
gm.kingdom.set_ruler empire lord_1_2
gm.kingdom.set_ruler vlandia player
```

**Result:** New rulers take control of kingdoms, affecting policy and diplomacy.

### Example 5: Kingdom Elimination

Systematically eliminate a kingdom from the game:

```
gm.query.kingdom_info battania
gm.kingdom.destroy battania
```

**Result:** Kingdom permanently eliminated, territories distributed, clans become independent.

---

## Best Practices

### TIP: Query Before Major Changes

Always query kingdom information before major operations:

```
gm.query.kingdom empire
gm.query.kingdom_info empire
```

This confirms kingdom identity, shows member clans, and reveals diplomatic relationships.

### TIP: Manage Clan Transfers Carefully

When moving clans between kingdoms:
- Check if clan is the ruling clan (cannot be removed)
- Consider diplomatic implications (war status)
- Verify settlement ownership doesn't create conflicts

### TIP: Settlement Transfer Strategy

For territorial management:
- Use `give_fief` for automatic clan assignment
- Use `give_fief_to_clan` for precise control
- Only towns and castles transfer (villages follow automatically)
- Check settlement identifier with query commands first

### TIP: War and Peace Timing

Diplomatic changes have immediate effects:
- Declaring war enables immediate hostilities
- Making peace stops all combat
- Consider ongoing sieges and battles
- Review military positions before peace

### TIP: Ruler Change Requirements

When setting a new ruler:
- Hero must be a member of the target kingdom
- Hero's clan automatically becomes ruling clan
- Previous ruling clan becomes normal vassal
- Cannot remove new ruling clan after promotion

---

## Notes & Warnings

### WARNING: Kingdom Destruction is Permanent

The `gm.kingdom.destroy` command has irreversible consequences:
- Kingdom is permanently eliminated
- All settlements are transferred to other kingdoms
- Member clans become independent factions
- All diplomatic relations are ended
- Player kingdom cannot be destroyed (safety restriction)

Always backup save files before kingdom destruction.

### WARNING: Diplomatic Cascades

War and peace declarations can trigger unexpected consequences:
- AI may immediately react with new wars
- Trade routes are disrupted during war
- Allied kingdoms may join conflicts
- Peace may trigger AI diplomatic recalculations

### WARNING: Ruling Clan Protection

Ruling clans have special protections:
- Cannot be removed from their kingdom
- Must change ruler first before removal
- Attempting removal generates error

### NOTE: Settlement Transfer Effects

When settlements change ownership:
- Garrison troops remain with settlement
- Bound villages transfer with parent settlement
- Notables remain in settlement
- Previous owner clan loses income
- New owner gains full control and income

### NOTE: War Effects

Kingdoms at war experience:
- Active raiding of each other's territories
- Siege attempts on enemy settlements
- Interrupted trade caravans
- Modified AI behavior (aggressive stance)
- Relationship penalties between kingdom members

### NOTE: Clan Independence

When clans are removed from kingdoms:
- They become minor factions
- Can still control settlements
- May be recruited by other kingdoms
- Lose kingdom protection and benefits
- AI may treat them differently

---

## Related Documentation

### Command Groups
- [[API-Clan-Overview|Clan Management Commands]] - Manage clans within kingdoms
- [[API-Hero-Overview|Hero Management Commands]] - Manage kingdom rulers and members
- [[API-Query-Overview|Query Commands]] - Search and find kingdoms

### Reference Materials
- [[Reference-Factions|Factions Reference]] - Political factions and kingdoms
- [[Reference-Cultures|Cultures Reference]] - Cultural identities of kingdoms

### User Guides
- [[Guide-Quick-Start|Quick Start Guide]] - Getting started with GameMaster commands
- [[Guide-Best-Practices|Best Practices]] - Recommended usage patterns
- [[Guide-Troubleshooting|Troubleshooting]] - Common issues and solutions

---

**Last Updated:** 2025-12-16
**API Version:** 1.0.0

[Return to API Reference](API-Reference) | [Home](Home)