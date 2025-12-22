# Bannerlord GameMaster Wiki

**Version:** 1.3.11.4
**Last Updated:** 2025-12-22

Welcome to the official documentation for Bannerlord GameMaster, a comprehensive mod that provides powerful console commands for managing and customizing your Mount & Blade II: Bannerlord gameplay experience.

---

## What is Bannerlord GameMaster?

Bannerlord GameMaster is a modding tool that gives you complete control over your game through an extensive set of console commands. Whether you want to create custom scenarios, test game mechanics, or enhance your roleplaying experience, GameMaster provides the tools you need.

---

## New Features (2025-12-22)

### Named Argument Notation

Commands now support **named argument notation**, allowing you to specify optional parameters in any order using the format `argName:value` (with a colon and no spaces).

**Benefits:**
- Specify optional parameters without providing all preceding parameters
- Arguments can be in any order when using named notation
- Mix positional and named arguments

**Examples:**
```bash
# Traditional positional arguments
gm.hero.generate_lords 10 vlandia male player_faction 0.8

# Using named arguments (same result)
gm.hero.generate_lords count:10 cultures:vlandia gender:male clan:player_faction

# Skip optional parameters
gm.hero.generate_lords 10 gender:female clan:player_faction

# Mix both styles
gm.hero.generate_lords 10 vlandia gender:male randomFactor:0.8
```

### Culture Argument Separator Change

**IMPORTANT:** Multiple cultures are now separated by **commas** (`,`) instead of semicolons (`;`):
- **Old:** `vlandia;battania;sturgia`
- **New:** `vlandia,battania,sturgia`

This change prevents the game from treating semicolons as command separators.

### Enhanced Clan Generation

- Generated clans now act like normal clans and can be recruited by kingdoms
- Clan leaders start with decent parties and companions
- New `generate_clans` command for bulk clan creation
- Custom names extended for better random name generation

### New Hero Commands

- `gm.hero.create_companions` - Create companions directly in a party
- `gm.hero.create_party` - Create a party for any hero
- `gm.hero.add_hero_to_party` - Move a hero to another hero's party
- `gm.hero.set_culture` - Change a hero's culture

### New Clan Commands

- `gm.clan.generate_clans` - Generate multiple clans at once
- `gm.clan.rename` - Rename clans
- `gm.clan.set_culture` - Change a clan's culture

### New Troop Commands

- `gm.troops.add_basic` - Add basic tier troops
- `gm.troops.add_elite` - Add elite tier troops
- `gm.troops.add_mercenary` - Add mercenary troops
- `gm.troops.add_mixed` - Add mixed tier troops (basic + elite + mercenary)

### Party Creation Logic

Lords are now only made party leaders if their clan is below the maximum party count for their tier. Otherwise, they're created as regular family members. Use `gm.hero.create_party` to give them parties later.

---

## Quick Links

| Section | Description | Commands |
|---------|-------------|----------|
| [API Reference](API-Reference) | Complete command reference | 100+ commands |
| [Hero Management](Hero/API-Hero-Overview) | Manage characters and relationships | 16+ commands |
| [Clan Management](Clan/API-Clan-Overview) | Control clans and memberships | 12+ commands |
| [Kingdom Management](Kingdom/API-Kingdom-Overview) | Build kingdoms and manage diplomacy | 8 commands |
| [Settlement Management](Settlement/API-Settlement-Overview) | Control settlements and properties | 20 commands |
| [Troop Management](Troop/API-Troop-Overview) | Add and manage troops | 5+ commands |
| [Item Management](Item/API-Item-Overview) | Inventory and equipment control | 20 commands |
| [Query Commands](Query/API-Query-Overview) | Search and filter entities | 18 commands |


## Getting Started
 - [API Reference](API-Reference) - Browse all available commands

---

## Browse by Category

### Management Commands
- [Hero Management](Hero/API-Hero-Overview) - 16+ commands for character control
- [Clan Management](Clan/API-Clan-Overview) - 12+ commands for clan operations
- [Kingdom Management](Kingdom/API-Kingdom-Overview) - 8 commands for kingdom control
- [Settlement Management](Settlement/API-Settlement-Overview) - 20 commands for settlement control
- [Troop Management](Troop/API-Troop-Overview) - 5+ commands for troop management
- [Item Management](Item/API-Item-Overview) - 20 commands for inventory control

### Query & Search
- [Query Commands](Query/API-Query-Overview) - 18 commands for searching entities

---

## Documentation Structure

All commands follow a consistent documentation format:
- **Syntax:** Command format with parameters
- **Named Arguments:** How to use named argument notation
- **Parameters:** Detailed parameter descriptions
- **Description:** What the command does
- **Examples:** Practical usage examples
- **Usage Tips:** Best practices and common patterns
- **Related Commands:** Links to similar commands
- **Notes:** Important information and caveats

---

## Command Syntax Guidelines

### Single Quotes for Multi-Word Arguments
The TaleWorlds console requires **SINGLE QUOTES** for multi-word arguments:
```bash
# Correct
gm.hero.create_lord 'Sir John Smith' vlandia

# Incorrect (will not work)
gm.hero.create_lord "Sir John Smith" vlandia
```

### Named Arguments
Use `argName:value` notation with no spaces:
```bash
# Correct
gm.hero.generate_lords count:10 gender:female

# Incorrect (spaces break parsing)
gm.hero.generate_lords count: 10 gender: female
```

### Culture Separators
Use commas without spaces for multiple cultures:
```bash
# Correct
gm.hero.generate_lords 10 vlandia,battania,sturgia

# Incorrect (semicolons treated as command separators)
gm.hero.generate_lords 10 vlandia;battania;sturgia

# Incorrect (spaces break parsing)
gm.hero.generate_lords 10 vlandia, battania, sturgia
```

---

## Recent Updates

**Version 1.3.10.5** (2025-12-22)
- Added named argument notation support
- Changed culture separator from semicolon to comma
- Revamped clan generation system
- Added new hero, clan, and troop commands
- Enhanced party creation logic
- Extended custom name pools
- Fixed issues with hero and clan creation

**Version 1.0.0** (2025-12-16)
- Complete wiki restructuring with hierarchical organization
- Added comprehensive command documentation
- Implemented advanced query system
- Added equipment save/load functionality
- Enhanced item management with quality modifiers
- Expanded troop management capabilities

---
