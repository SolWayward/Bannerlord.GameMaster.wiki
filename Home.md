# Bannerlord GameMaster

Console Commands Documentation

## Navigation

- [Home](Home)
- [Hero Commands](Hero-Commands)
- [Clan Commands](Clan-Commands)
- [Kingdom Commands](Kingdom-Commands)
- [Query Commands](Query-Commands)
- [Logger Commands](Logger-Commands)
- [Testing Commands](Testing-Commands)

---

## Welcome to GameMaster Documentation

GameMaster is a comprehensive mod for Mount & Blade II: Bannerlord that provides powerful console commands for managing heroes, clans, kingdoms, and game state. This documentation covers all available commands, their parameters, usage examples, and expected outputs.

## Command Categories

### Hero Management

Commands for managing individual heroes including transferring clans, changing attributes, managing state (alive/dead/prisoner), healing, and setting relationships between heroes.

- Transfer heroes between clans
- Kill, imprison, and release heroes
- Modify age, gold, and health
- Set relationships between heroes

[View Hero Commands](Hero-Commands)

### Clan Management

Commands for managing clans including adding heroes, managing gold distribution, setting renown and tier, changing leadership, and destroying clans.

- Add heroes to clans
- Manage clan gold and distribute to members
- Set renown and tier
- Change clan leaders
- Destroy clans

[View Clan Commands](Clan-Commands)

### Kingdom Management

Commands for managing kingdoms including adding/removing clans, declaring war and peace, transferring settlements, changing rulers, and destroying kingdoms.

- Add/remove clans from kingdoms
- Declare war and make peace
- Transfer settlements and fiefs
- Change kingdom rulers
- Destroy kingdoms

[View Kingdom Commands](Kingdom-Commands)

### Query Commands

Advanced query commands for searching and filtering heroes, clans, and kingdoms with flexible search criteria and type filters.

- Search heroes by name, type, and status
- Query clans with type filters
- Find kingdoms and view detailed info
- Support for AND/OR logic in searches

[View Query Commands](Query-Commands)

### Logger Commands

Commands for managing command logging, enabling detailed tracking of all console commands executed for debugging and analysis purposes.

- Enable/disable command logging
- View logging status and statistics
- Clear log files
- Configure custom log paths

[View Logger Commands](Logger-Commands)

### Testing Commands

Automated testing framework for validating console commands, running test suites, and ensuring command reliability across game updates.

- Run all tests or specific categories
- Execute individual test cases
- View test results and reports
- Register standard and integration tests

[View Testing Commands](Testing-Commands)

## Getting Started

**Note:** All commands must be entered in the Bannerlord console. Press `~` or `` ` `` to open the console in-game. All GameMaster commands begin with the `gm.` prefix.

### Quick Start Guide

**Basic Command Structure:**
```
gm.<category>.<command> [parameters]
```

Replace `<category>` with hero, clan, kingdom, query, log, or test, and `<command>` with the specific command name.

### Common Usage Examples

**Setting Hero Gold:**
```
gm.hero.set_gold lord_1_1 10000
```
Sets the gold of hero with ID "lord_1_1" to 10,000.

**Searching for Heroes:**
```
gm.query.hero empire lord female
```
Finds all female lords in the Empire faction.

**Declaring War:**
```
gm.kingdom.declare_war empire battania
```
Declares war between the Empire and Battania kingdoms.

## Command Conventions

- **`<parameter>`** - **Required** - Parameters enclosed in angle brackets are required for the command to execute.
- **`[parameter]`** - **Optional** - Parameters enclosed in square brackets are optional and can be omitted.
- **`hero_id`** - **String** - Hero identifiers can be partial names or StringIds. The system will search for matches.
- **`clan_id`** - **String** - Clan identifiers can be partial names or StringIds. The system will search for matches.
- **`kingdom_id`** - **String** - Kingdom identifiers can be partial names or StringIds. The system will search for matches.

## Important Notes

**Warning:** Many commands make permanent changes to your game state. It is recommended to:

- Create save backups before using commands
- Test commands in a separate save file first
- Enable logging with `gm.log.enable` to track all command usage
- Some commands cannot be undone (e.g., killing heroes, destroying clans)

## Support & Resources

For more information about the GameMaster mod, bug reports, or feature requests, please visit the project repository or community forums. Each command page includes detailed documentation with parameters, examples, and expected outputs.

**Tip:** Use the Query commands to find the exact IDs of heroes, clans, and kingdoms before using management commands. This ensures you're targeting the correct entities.

---

© 2024 Bannerlord GameMaster Mod - Console Commands Documentation

All commands must be executed within the game console. Press ~ or ` to access.