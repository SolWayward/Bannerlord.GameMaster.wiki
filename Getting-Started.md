# Getting Started

**Type:** User Guide
**Last Updated:** 2025-12-16

---

## Overview

This guide will help you install and start using Bannerlord GameMaster. You'll learn how to access the console, execute your first commands, and understand the basic command patterns used throughout the mod.

---

## Installation

### Requirements

- **Game:** Mount & Blade II: Bannerlord (v1.0.0 or later)
- **Platform:** Steam or GOG
- **Mod Loader:** Game's built-in mod system

### Installation Steps

1. **Download the Mod**
   - Download the latest release from NexusMods or Steam Workshop
   - Extract the files if downloaded manually

2. **Install the Mod**
   - **Steam Workshop:** Subscribe to the mod (automatic installation)
   - **Manual Installation:**
     - Copy the mod folder to: `Mount & Blade II Bannerlord/Modules/`
     - The path should be: `Modules/Bannerlord.GameMaster/`

3. **Enable the Mod**
   - Launch Bannerlord
   - Go to Singleplayer > Mods
   - Check the box next to "Bannerlord GameMaster"
   - Ensure it's loaded after required dependencies
   - Click "Play"

4. **Verify Installation**
   - Start a campaign or load a save
   - Press `~` or `` ` `` to open the console
   - Type `gm.query.hero player` and press Enter
   - If you see player hero information, installation is successful

> **NOTE:** The mod must be enabled before starting or loading a campaign

---

## Console Basics

### Opening the Console

**Keyboard Shortcut:**
- Press `~` (tilde) or `` ` `` (backtick) key
- The console window appears at the top of the screen
- Console can be used anytime during gameplay

### Console Controls

| Action | Key |
|--------|-----|
| Open/Close Console | `~` or `` ` `` |
| Execute Command | `Enter` |
| Clear Command Line | `Esc` |
| Scroll History | `Up` / `Down` Arrow |
| Previous Command | `Up` Arrow |
| Next Command | `Down` Arrow |

### Command Entry

**Basic Format:**
```
gm.<category>.<command> <parameters>
```

**Examples:**
```
gm.hero.set_gold player 5000
gm.query.hero empire lord
gm.item.add player "Imperial Sword"
```

> **TIP:** Commands are case-insensitive, but parameter values may be case-sensitive

---

## Your First Commands

### 1. Finding Your Hero

First, let's find information about your character:

```
gm.query.hero player
```

**Result:** Displays your hero's ID, name, age, culture, and basic information.

**What you learned:**
- How to use query commands
- Your hero's StringId for other commands

---

### 2. Adding Gold

Now let's add some gold to your character:

```
gm.hero.set_gold player 10000
```

**Result:** Sets your hero's gold to 10,000.

**What you learned:**
- How to use hero management commands
- Using "player" as a shortcut for your hero

---

### 3. Finding Items

Let's search for a sword:

```
gm.query.item sword
```

**Result:** Lists all items with "sword" in their name or ID.

**What you learned:**
- How to search for items
- Item IDs you can use in other commands

---

### 4. Adding an Item

Add a sword to your inventory:

```
gm.item.add player "Imperial Sword" --quantity 1
```

**Result:** Adds 1 Imperial Sword to your inventory.

**What you learned:**
- How to add items to inventory
- Using optional parameters like `--quantity`

---

### 5. Finding Other Heroes

Search for lords in the Empire faction:

```
gm.query.hero empire lord
```

**Result:** Lists all Empire lords with their IDs and information.

**What you learned:**
- How to use multiple search terms
- Finding specific heroes by faction and type

---

## Common Workflows

### Workflow 1: Creating a Wealthy Hero

```
# 1. Find your hero
gm.query.hero player --details

# 2. Add gold
gm.hero.set_gold player 50000

# 3. Add some high-quality equipment
gm.item.add player "Imperial Scale Armor" --modifier masterwork
gm.item.add player "Long Bow" --modifier fine
gm.item.add player "Noble Horse" --quantity 1

# 4. Verify inventory
gm.query.hero player --details
```

---

### Workflow 2: Building a Clan

```
# 1. Find heroes to add to your clan
gm.query.hero wanderer

# 2. Add a wanderer to your clan
gm.clan.add_member wanderer_name player_clan

# 3. Give your clan some renown
gm.clan.set_renown player_clan 500

# 4. Set your clan tier
gm.clan.set_tier player_clan 3

# 5. Verify changes
gm.query.clan player_clan --details
```

---

### Workflow 3: Equipping a Hero

```
# 1. Find items you want
gm.query.item armor imperial

# 2. Add items to inventory
gm.item.add player "Imperial Scale Armor"
gm.item.add player "Steel Sword"
gm.item.add player "Round Shield"

# 3. Equip items
gm.item.equip.armor player "Imperial Scale Armor"
gm.item.equip.weapon player "Steel Sword" --slot 0
gm.item.equip.weapon player "Round Shield" --slot 1

# 4. Save the equipment set
gm.item.save_equipment player "Battle Loadout"

# 5. View equipped items
gm.item.list_equipment player
```

---

### Workflow 4: Diplomatic Changes

```
# 1. Find kingdoms
gm.query.kingdom

# 2. Declare war between two kingdoms
gm.kingdom.declare_war empire battania

# 3. Verify diplomatic state
gm.query.kingdom empire --details

# 4. Make peace later
gm.kingdom.make_peace empire battania
```

---

## Understanding Command Output

### Success Messages

When a command succeeds, you'll see confirmation:
```
SUCCESS: Set hero gold to 10000
SUCCESS: Item added to inventory
SUCCESS: Hero added to clan
```

### Error Messages

If a command fails, you'll see an error with explanation:
```
ERROR: Hero not found: "invalid_name"
ERROR: Invalid parameter: quantity must be positive
ERROR: Insufficient permissions for this operation
```

> **TIP:** Read error messages carefully - they explain what went wrong and how to fix it

---

## Common Patterns

### Pattern 1: Query Before Modify

**Best Practice:** Always query entities before modifying them

```
# Query first to get exact ID
gm.query.hero "John"

# Then use the exact ID in management command
gm.hero.set_gold lord_1_1 5000
```

---

### Pattern 2: Using Partial Names

**Shortcut:** You can use partial names for quick commands

```
# Full name
gm.hero.set_gold "Lucon of the Empire" 5000

# Partial name (if unique)
gm.hero.set_gold "Lucon" 5000

# StringId
gm.hero.set_gold lord_1_1 5000
```

---

### Pattern 3: Handling Ambiguous Matches

**What happens:** If multiple entities match, you'll get a selection prompt

```
gm.hero.set_gold "John" 5000
```

**Output:**
```
Multiple matches found:
1. John of Battania (lord_2_3)
2. John the Swift (wanderer_5)
Please specify which one you mean
```

**Solution:** Use more specific names or exact StringIds

---

## Parameter Types

### Required vs Optional

**Required Parameters:**
- Must be provided for command to execute
- Shown in angle brackets: `<parameter>`
- Example: `gm.hero.set_gold <hero_id> <amount>`

**Optional Parameters:**
- Can be omitted (default value used)
- Shown in square brackets: `[parameter]`
- Example: `gm.item.add <hero_id> <item_id> [--quantity] [--modifier]`

---

### Parameter Values

| Type | Example | Description |
|------|---------|-------------|
| String | `"Long Bow"` or `sword` | Text (use quotes if spaces) |
| Integer | `100` | Whole numbers |
| Float | `25.5` | Decimal numbers |
| Boolean | `true` or `false` | True/false values |
| Flag | `--modifier masterwork` | Optional named parameters |

---

## Tips for Beginners

> **TIP:** Start with query commands to explore what's available

> **TIP:** Use the `player` keyword as shortcut for your character

> **TIP:** Press Up Arrow to recall previous commands

> **TIP:** Create a backup save before testing new commands

> **TIP:** Enable logging to track what commands you've used: `gm.log.enable`

> **NOTE:** Some commands make permanent changes - test on backup saves first

> **WARNING:** Commands like `kill` and `destroy` cannot be undone

---

## Next Steps

### Explore Command Categories

Now that you understand the basics, explore specific command categories:

1. **[Hero Management](API-Hero-Overview)** - Manage characters and attributes
2. **[Clan Management](API-Clan-Overview)** - Control clans and membership
3. **[Kingdom Management](API-Kingdom-Overview)** - Manage kingdoms and diplomacy
4. **[Item Management](API-Item-Overview)** - Inventory and equipment control
5. **[Query Commands](API-Query-Overview)** - Advanced search and filtering

### Learn Advanced Features

- **[Guide-Query-Syntax](Guide-Query-Syntax)** - Master the powerful query system
- **[Guide-Best-Practices](Guide-Best-Practices)** - Learn best practices and tips
- **[API-Reference](API-Reference)** - Browse all available commands

### Reference Materials

- **[Reference-Index](Reference-Index)** - All reference materials
- **[Reference-ItemModifiers](Reference-ItemModifiers)** - Item quality levels
- **[Reference-EquipmentSlots](Reference-EquipmentSlots)** - Equipment slot reference

---

## Troubleshooting

### Console Won't Open

**Problem:** Pressing `~` doesn't open console

**Solutions:**
1. Try the backtick key `` ` `` instead
2. Check if another mod is conflicting
3. Verify mod is enabled in launcher
4. Restart the game

---

### Commands Not Found

**Problem:** Commands show "command not found" error

**Solutions:**
1. Verify mod is enabled and loaded
2. Check you're using correct prefix: `gm.`
3. Ensure spelling is correct
4. Try reloading the save

---

### Heroes/Items Not Found

**Problem:** "Entity not found" errors

**Solutions:**
1. Use query commands to find exact IDs
2. Check spelling of names
3. Use quotes around names with spaces
4. Try StringIds instead of names

---

### Need More Help?

- **[Guide-Troubleshooting](Guide-Troubleshooting)** - Comprehensive troubleshooting guide
- **GitHub Issues** - Report bugs and get help
- **Community Forums** - Ask questions and share tips

---

**Ready to dive deeper?** Check out the [API Reference](API-Reference) for all available commands.