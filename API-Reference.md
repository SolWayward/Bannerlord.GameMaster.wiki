# API Reference

**Type:** API Documentation
**Last Updated:** 2025-12-16

---

## Overview

This page provides a complete reference to all Bannerlord GameMaster console commands. Commands are organized into six major categories, each addressing different aspects of game management and control.

All commands use the `gm.<category>.<command>` pattern and support flexible entity identification through partial names, StringIds, and the powerful query system.

---

## Command Categories

### [HERO] Hero Management

**Commands:** 12 | **Status:** STABLE

Manage individual heroes including their attributes, skills, relationships, health, and state. Control character creation, modification, teleportation, imprisonment, and death.

[View Hero Management Commands](API-Hero-Overview)

**Key Capabilities:**
- Create custom heroes (Planned)
- Modify attributes, skills, and traits (Planned)
- Manage relationships between characters
- Control hero health and state
- Teleport heroes to locations (Planned)
- Imprison and release heroes

---

### [CLAN] Clan Management

**Commands:** 10 | **Status:** STABLE

Create and manage clans, control membership, manage resources, and handle political affiliations. Build dynasties and manage clan hierarchies.

[View Clan Management Commands](API-Clan-Overview)

**Key Capabilities:**
- Create and destroy clans (Partial)
- Add and remove clan members
- Manage clan gold and resources
- Set clan tier and renown
- Change clan leadership
- Manage kingdom affiliations

---

### [KINGDOM] Kingdom Management

**Commands:** 8 | **Status:** STABLE

Build and manage kingdoms, control diplomacy, manage clan membership, and shape the political landscape of Calradia.

[View Kingdom Management Commands](API-Kingdom-Overview)

**Key Capabilities:**
- Create and destroy kingdoms (Partial)
- Add and remove clans
- Declare war and make peace
- Change kingdom rulers

---

### [TROOP] Troop Management

**Commands:** 1 | **Status:** Inprogress

Add troops to hero parties. Build balanced military forces and strengthen armies with specific troop types.

[View Troop Management Commands](API-Troop-Overview)

**Key Capabilities:**
- Add troops to hero parties
- Specify troop quantities
- Instant Add whole formations or balanced armies (Planned)
- Reinforce companions and lords

---

### [ITEM] Item Management

**Commands:** 20 | **Status:** STABLE

Complete inventory and equipment control including adding items with quality modifiers, managing equipment slots, and saving/loading equipment sets.

[View Item Management Commands](API-Item-Overview)

**Key Capabilities:**
- Add/remove items with quality modifiers
- Equip weapons, armor, mounts, and harnesses
- Save and load equipment sets
- Manage inventory quantities
- Refine, upgrade, and downgrade items
- Control both battle and civilian equipment
- Manage equipment slots

---

### [QUERY] Query Commands

**Commands:** 18 | **Status:** STABLE

Advanced search and filtering system for heroes, clans, kingdoms, troops, and items. Supports complex queries with multiple filters, sorting, and detailed information display.

[View Query Commands](API-Query-Overview)

**Key Capabilities:**
- Search heroes with multiple filters
- Query clans by various criteria
- Find kingdoms and view details
- Search troops by formation, tier, culture
- Query items by type and properties
- Advanced sorting options
- Detailed entity information

---

## Quick Reference Table

| Category | Commands | Primary Use | Overview Page |
|----------|----------|-------------|---------------|
| [HERO] Hero | 12 | Character management and modification | [API-Hero-Overview](API-Hero-Overview) |
| [CLAN] Clan | 10 | Clan operations and membership | [API-Clan-Overview](API-Clan-Overview) |
| [KINGDOM] Kingdom | 8 | Kingdom control and diplomacy | [API-Kingdom-Overview](API-Kingdom-Overview) |
| [TROOP] Troop | 1 | Military force management | [API-Troop-Overview](API-Troop-Overview) |
| [ITEM] Item | 20 | Inventory and equipment control | [API-Item-Overview](API-Item-Overview) |
| [QUERY] Query | 18 | Search and filter entities | [API-Query-Overview](API-Query-Overview) |

**Total Commands:** 69

---

## Command Structure

### Basic Pattern

All commands follow this structure:
```
gm.<category>.<command> <required_params> [optional_params]
```

### Examples

**Hero Command:**
```
gm.hero.set_gold hero_name 5000
```

**Clan Command:**
```
gm.clan.add_member hero_name clan_name
```

**Kingdom Command:**
```
gm.kingdom.declare_war kingdom1 kingdom2
```

**Item Command:**
```
gm.item.add hero_name item_name --modifier masterwork --quantity 5
```

**Query Command:**
```
gm.query.hero --name "John" --culture empire --age>25 --sort age
```

---

## Usage Conventions

### Parameter Notation

| Notation | Meaning | Example |
|----------|---------|---------|
| `<parameter>` | Required parameter | `<hero_id>` |
| `[parameter]` | Optional parameter | `[quantity]` |
| `--flag` | Optional flag | `--modifier` |
| `value1\|value2` | Choice between values | `male\|female` |

### Entity Identifiers

**Supported Formats:**
- Full name: `"Lucon of the Empire"`
- Partial name: `"Lucon"`
- StringId: `"lord_1_1"`
- Partial StringId: `"lord_1"`

**Matching Behavior:**
- Case-insensitive search
- Partial name matching supported
- Ambiguous matches prompt for selection
- Query commands for precise ID lookup

### Parameter Types

| Type | Description | Example |
|------|-------------|---------|
| `string` | Text value, quotes if spaces | `"Long Bow"` or `sword` |
| `int` | Whole number | `100` |
| `float` | Decimal number | `25.5` |
| `bool` | True or false | `true` or `false` |

---

## Common Patterns

### Finding Entities

**Before using management commands, use queries to find exact IDs:**

```
gm.query.hero lord empire
gm.query.clan battanian
gm.query.kingdom
gm.query.item sword tier>3
```

### Entity Modification Workflow

1. **Query** - Find the entity ID
2. **Verify** - Check entity details
3. **Modify** - Execute management command
4. **Confirm** - Query again to verify changes

### Example Workflow

```
# 1. Find hero
gm.query.hero --name "Lucon" --details

# 2. Modify hero gold
gm.hero.set_gold lord_1_1 10000

# 3. Verify change
gm.query.hero --id lord_1_1 --details
```

---

## Best Practices

> **TIP:** Always use Query commands to find exact entity IDs before executing management commands

> **TIP:** Enable command logging with `gm.log.enable` to track all command execution

> **TIP:** Create save backups before using commands that make permanent changes

> **TIP:** Test commands in a separate save file first to understand their effects

> **NOTE:** Some commands make permanent changes that cannot be undone

> **WARNING:** Commands like kill, destroy, and remove are irreversible - use with caution

---

## Command Categories Detail

### Management Commands

Commands that modify game state:
- [Hero Management](API-Hero-Overview) - Character control
- [Clan Management](API-Clan-Overview) - Clan operations
- [Kingdom Management](API-Kingdom-Overview) - Kingdom control
- [Troop Management](API-Troop-Overview) - Military forces
- [Item Management](API-Item-Overview) - Inventory control

### Query Commands

Commands that search and display information:
- [Query Commands](API-Query-Overview) - Entity search and filtering

### System Commands

Commands that control mod behavior:
- [System-Commands-Overview](System-Commands-Overview) - Logging and testing

---

## Advanced Features

### Query System

The query system provides powerful filtering and sorting:

**Multiple Filters:**
```
gm.query.hero --culture empire --age>25 --trait brave --sort age
```

**Boolean Logic:**
```
gm.query.clan --tier>3 OR --renown>500
```

**Sorting:**
```
gm.query.kingdom --sort name
gm.query.hero --sort age --desc
```

### Item Modifiers

Add items with specific quality levels:
```
gm.item.add hero_name "Long Bow" --modifier masterwork
gm.item.add hero_name "Steel Sword" --modifier legendary
```

**Available Modifiers:**
- rusty, chipped, bent, crude, sturdy, fine, masterwork, legendary

### Equipment Sets

Save and load complete equipment configurations:
```
gm.item.save_equipment hero_name "Knight Build"
gm.item.load_equipment hero_name "Knight Build"
gm.item.list_equipment hero_name
```

---

## Related Pages

### Getting Started
- [Getting Started](Getting-Started) - Installation and basic usage
- [Guide-Quick-Start](Guide-Quick-Start) - First commands guide

### Reference Materials
- [Reference-Index](Reference-Index) - All reference materials
- [Reference-ItemModifiers](Reference-ItemModifiers) - Item quality modifiers
- [Reference-EquipmentSlots](Reference-EquipmentSlots) - Equipment slot reference

### User Guides
- [Guide-Query-Syntax](Guide-Query-Syntax) - Query system guide
- [Guide-Best-Practices](Guide-Best-Practices) - Best practices
- [Guide-Troubleshooting](Guide-Troubleshooting) - Common issues

---

## Support

### Need Help?

- **[Guide-Troubleshooting](Guide-Troubleshooting)** - Solutions to common problems
- **[Guide-Query-Syntax](Guide-Query-Syntax)** - Learn the query system
- **GitHub Issues** - Report bugs and request features

### Contributing

We welcome documentation improvements and command suggestions. Visit our repository to contribute.

---

**Next Steps:** Choose a command category above to explore available commands, or visit the [Getting Started](Getting-Started) guide for basic usage.