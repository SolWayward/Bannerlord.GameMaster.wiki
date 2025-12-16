# Bannerlord GameMaster Wiki

**Version:** 1.0.0
**Last Updated:** 2025-12-16

Welcome to the official documentation for Bannerlord GameMaster, a comprehensive mod that provides powerful console commands for managing and customizing your Mount & Blade II: Bannerlord gameplay experience.

---

## What is Bannerlord GameMaster?

Bannerlord GameMaster is a modding tool that gives you complete control over your game through an extensive set of console commands. Whether you want to create custom scenarios, test game mechanics, or enhance your roleplaying experience, GameMaster provides the tools you need.

---

## Quick Links

| Section | Description | Commands |
|---------|-------------|----------|
| [Getting Started](Getting-Started) | Installation, setup, and first commands | - |
| [API Reference](API-Reference) | Complete command reference | 70+ commands |
| [Hero Management](API-Hero-Overview) | Manage characters and relationships | 12 commands |
| [Clan Management](API-Clan-Overview) | Control clans and memberships | 10 commands |
| [Kingdom Management](API-Kingdom-Overview) | Build kingdoms and manage diplomacy | 8 commands |
| [Troop Management](API-Troop-Overview) | Add and manage troops | 1 command |
| [Item Management](API-Item-Overview) | Inventory and equipment control | 20 commands |
| [Query Commands](API-Query-Overview) | Search and filter entities | 18 commands |

---

## Command Categories

### [HERO] Hero Management
Manage characters, their attributes, skills, relationships, and more. Control hero age, gold, health, traits, and relationships between characters.

[Get Started with Hero Management](API-Hero-Overview)

**Key Features:**
- Create and modify heroes
- Manage attributes and skills
- Control relationships and traits
- Teleport, heal, imprison heroes
- Set age, gold, and health

### [CLAN] Clan Management
Create and manage clans, control membership, resources, and political affiliations. Build powerful dynasties and manage clan hierarchies.

[Get Started with Clan Management](API-Clan-Overview)

**Key Features:**
- Create and destroy clans
- Manage clan membership
- Control gold and resources
- Set renown and tier
- Manage leadership transitions

### [KINGDOM] Kingdom Management
Build kingdoms, manage diplomacy, and control the political landscape. Create alliances, declare wars, and shape the world.

[Get Started with Kingdom Management](API-Kingdom-Overview)

**Key Features:**
- Create and destroy kingdoms
- Manage clan membership
- Declare war and make peace
- Control rulers and succession
- Manage diplomatic relations

### [TROOP] Troop Management
Add and manage troops in your party. Build balanced military forces and strengthen armies.

[Get Started with Troop Management](API-Troop-Overview)

**Key Features:**
- Add troops to hero parties
- Build balanced forces
- Reinforce companions and lords

### [ITEM] Item Management
Complete inventory and equipment control with quality modifiers and saved loadouts. Manage items, equipment slots, and create custom gear sets.

[Get Started with Item Management](API-Item-Overview)

**Key Features:**
- Add/remove items with modifiers
- Equip weapons, armor, mounts
- Save and load equipment sets
- Manage inventory quantities
- Refine, upgrade, downgrade items

### [QUERY] Query Commands
Search and find entities with powerful filtering and sorting capabilities. Advanced search with AND/OR logic and multiple filters.

[Get Started with Query Commands](API-Query-Overview)

**Key Features:**
- Search heroes, clans, kingdoms
- Find troops and items
- Advanced filtering options
- Sort by multiple criteria
- Detailed entity information

---

## Key Features

### Powerful Query System
Search and filter heroes, clans, kingdoms, troops, and items with advanced syntax:
```
query.hero --name "John" --culture empire --age>25 --sort age
```

### Equipment Management
Save and load complete equipment sets for your heroes:
```
item.save_equipment my_hero "Battle Loadout"
item.load_equipment my_hero "Battle Loadout"
```

### Item Quality Control
Add items with specific quality modifiers:
```
item.add my_hero "Long Bow" --modifier masterwork --quantity 1
```

### Comprehensive Coverage
- 12 Hero management commands
- 10 Clan management commands
- 8 Kingdom management commands
- 1 Troop management command
- 20 Item management commands
- 18 Query commands
- Advanced filtering and sorting

---

## Conventions

### Command Structure
All commands follow a consistent pattern:
```
gm.<category>.<command> [parameters]
```

### Parameter Notation
- `<parameter>` - **Required** parameter
- `[parameter]` - **Optional** parameter
- `hero_id` - Can be partial name or StringId
- `clan_id` - Can be partial name or StringId
- `kingdom_id` - Can be partial name or StringId

### Entity Identifiers
- Support partial name matching
- Support StringId matching
- Case-insensitive search
- Handles ambiguous matches with selection prompts

---

## Best Practices

> **TIP:** Create save backups before using commands that make permanent changes

> **TIP:** Use Query commands to find exact IDs before using management commands

> **TIP:** Enable logging with `gm.log.enable` to track all command usage

> **TIP:** Test commands in a separate save file first

> **NOTE:** Some commands cannot be undone (e.g., killing heroes, destroying clans)

---

## Important Notes

> **WARNING:** Many commands make permanent changes to your game state

> **WARNING:** Always backup your saves before extensive command usage

> **WARNING:** Some operations (kill, destroy) are irreversible

> **NOTE:** Press `~` or `` ` `` to open the console in-game

> **NOTE:** All GameMaster commands begin with the `gm.` prefix

---

## Getting Started

New to Bannerlord GameMaster? Start here:

1. [Getting Started](Getting-Started) - Installation and basic usage
2. [API Reference](API-Reference) - Browse all available commands
3. [Guide-Query-Syntax](Guide-Query-Syntax) - Learn the powerful query system
4. [Guide-Best-Practices](Guide-Best-Practices) - Tips and best practices

---

## Browse by Category

### Management Commands
- [Hero Management](API-Hero-Overview) - 12 commands for character control
- [Clan Management](API-Clan-Overview) - 10 commands for clan operations
- [Kingdom Management](API-Kingdom-Overview) - 8 commands for kingdom control
- [Troop Management](API-Troop-Overview) - 1 command for troop management
- [Item Management](API-Item-Overview) - 20 commands for inventory control

### Query & Search
- [Query Commands](API-Query-Overview) - 18 commands for searching entities
- [Guide-Query-Syntax](Guide-Query-Syntax) - Query syntax guide

### Reference & Guides
- [Reference-Index](Reference-Index) - All reference materials
- [Guide-Best-Practices](Guide-Best-Practices) - Best practices guide
- [Guide-Troubleshooting](Guide-Troubleshooting) - Troubleshooting guide

---

## Documentation Structure

### Command Documentation
Each command is documented with:
- Complete syntax and parameters
- Multiple usage examples
- Return values and error conditions
- Related commands and workflows
- Best practices and tips

### Reference Materials
Comprehensive references for:
- [Cultures](Reference-Cultures)
- [Traits](Reference-Traits)
- [Skills](Reference-Skills)
- [Attributes](Reference-Attributes)
- [Item Types](Reference-ItemTypes)
- [Item Modifiers](Reference-ItemModifiers)
- [Equipment Slots](Reference-EquipmentSlots)
- [Factions](Reference-Factions)

### User Guides
Detailed guides covering:
- [Quick Start Guide](Guide-Quick-Start)
- [Query Syntax Guide](Guide-Query-Syntax)
- [Best Practices](Guide-Best-Practices)
- [Troubleshooting](Guide-Troubleshooting)

---

## Support & Community

### Getting Help
- [Troubleshooting Guide](Guide-Troubleshooting) - Common issues and solutions
- GitHub Issues - Report bugs and request features
- Community Forums - Discuss with other users

### Contributing
We welcome contributions! See our contribution guidelines for:
- Reporting bugs
- Suggesting features
- Improving documentation
- Submitting code

---

## Recent Updates

**Version 1.0.0** (2025-12-16)
- Complete wiki restructuring with hierarchical organization
- Added comprehensive command documentation
- Implemented advanced query system
- Added equipment save/load functionality
- Enhanced item management with quality modifiers
- Expanded troop management capabilities

---

## License & Credits

Bannerlord GameMaster is developed and maintained by the community.

Mount & Blade II: Bannerlord is developed by TaleWorlds Entertainment.

For source code documentation, visit: [Source Code Documentation](https://solwayward.github.io/Bannerlord.GameMaster/)

---

**Ready to get started?** Check out the [Getting Started Guide](Getting-Started)