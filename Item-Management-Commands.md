# Item Management Commands

[Home](Home) / Item Management Commands

## Item Management Commands

Commands for managing items and equipment for heroes in Bannerlord. These commands allow you to add/remove items from party inventories, manage equipment (both battle and civilian), and transfer items between parties.

**Note:** All item commands require you to be in campaign mode. Heroes must belong to a party to hold items in inventory.

## Inventory Management

### gm.item.add

**Tag:** INVENTORY

Adds item(s) to a hero's party inventory.

**Parameters:**

- `item_query` (string, Required) - Item identifier (StringId or partial name match)
- `count` (integer, Required) - Number of items to add (1-10000)
- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)

**Examples:**

Add 5 swords to player's inventory:
```
gm.item.add imperial_sword 5 player
```

Add single item using partial name:
```
gm.item.add axe 1 lord_1_1
```

**Returns:**

**Success:** "Added {count}x {item_name} to {hero_name}'s party inventory."

**Note:** The hero must belong to a party. Items are added to the party's inventory, not directly to the hero.

---

### gm.item.remove

**Tag:** INVENTORY

Removes specific item(s) from a hero's party inventory.

**Parameters:**

- `item_query` (string, Required) - Item identifier (StringId or partial name match)
- `count` (integer, Required) - Number of items to remove (1-10000)
- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)

**Examples:**

Remove 5 swords from player's inventory:
```
gm.item.remove imperial_sword 5 player
```

Remove all of a specific item:
```
gm.item.remove food 100 lord_1_1
```

**Returns:**

**Success:** "Removed {count}x {item_name} from {hero_name}'s party inventory."

**Note:** Returns an error if the party doesn't have enough of the specified item.

---

### gm.item.remove_all

**Tag:** INVENTORY

Removes all items from a hero's party inventory.

**Parameters:**

- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)

**Examples:**

Clear all items from player's inventory:
```
gm.item.remove_all player
```

Clear lord's inventory:
```
gm.item.remove_all lord_1_1
```

**Returns:**

**Success:** "Removed all items ({count} types) from {hero_name}'s party inventory."

**Warning:** This permanently removes ALL items from the party's inventory. Use with caution.

---

### gm.item.transfer

**Tag:** INVENTORY

Transfers item(s) from one hero's party to another.

**Parameters:**

- `item_query` (string, Required) - Item identifier (StringId or partial name match)
- `count` (integer, Required) - Number of items to transfer (1-10000)
- `from_hero` (string, Required) - Source hero identifier
- `to_hero` (string, Required) - Destination hero identifier

**Examples:**

Transfer 5 swords from one party to another:
```
gm.item.transfer imperial_sword 5 lord_1_1 player
```

Transfer single item:
```
gm.item.transfer bow 1 player lord_2_1
```

**Returns:**

**Success:** "Transferred {count}x {item_name} from {from_hero} to {to_hero}."

**Note:** Both heroes must belong to parties. Returns an error if the source party doesn't have enough items.

## Equipment Management

### gm.item.list_inventory

**Tag:** INVENTORY

Lists all items in a hero's party inventory, organized by category.

**Parameters:**

- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)

**Examples:**

View player's inventory:
```
gm.item.list_inventory player
```

View lord's inventory:
```
gm.item.list_inventory lord_1_1
```

**Returns:**

Displays a formatted list organized by category:
- **WEAPONS & SHIELDS** - All weapons, ammunition, and shields
- **ARMOR** - All armor pieces (head, body, leg, hand, cape)
- **HORSES & HARNESS** - Mounts and horse equipment
- **OTHER** - All other items
- Total count of item types

**Example Output:**
```
Inventory for Player's party:

=== WEAPONS & SHIELDS ===
    5x Imperial Sword
    3x Steel Shield
    2x War Bow

=== ARMOR ===
    2x Lamellar Armor
    1x Chain Mail Hauberk
    3x Mail Chausses

=== HORSES & HARNESS ===
    1x Destrier
    1x Chain Barding

Total: 8 item types
```

**Note:** The hero must belong to a party. Returns empty inventory message if no items are present.

---

### gm.item.unequip_all

**Tag:** EQUIPMENT

Unequips all items from a hero and adds them to the party inventory (both battle and civilian equipment sets).

**Parameters:**

- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)

**Examples:**

Unequip all items from player:
```
gm.item.unequip_all player
```

Clear hero's equipment and move to inventory:
```
gm.item.unequip_all lord_1_1
```

**Returns:**

**Success:** Displays detailed list of unequipped items showing which slot each item was removed from.

**Example Output:**
```
Unequipped 5 items from Player and added them to party inventory:
  - Imperial Sword (battle:Weapon0)
  - Steel Shield (battle:Weapon1)
  - Lamellar Armor (battle:Body)
  - Mail Chausses (battle:Leg)
  - Fine Robe (civilian:Body)
```

**Note:** Items are moved to the hero's party inventory, not deleted. Use `gm.item.list_inventory` to view the transferred items. The hero must belong to a party.

---

### gm.item.remove_equipped

**Tag:** EQUIPMENT

Removes all equipped items from a hero permanently (both battle and civilian equipment sets). Items are deleted, not moved to inventory.

**Parameters:**

- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)

**Examples:**

Remove all equipped items from player:
```
gm.item.remove_equipped player
```

Permanently clear hero's equipment:
```
gm.item.remove_equipped lord_1_1
```

**Returns:**

**Success:** "Removed {count} equipped items from {hero_name} (battle and civilian equipment cleared)."

**Warning:** This permanently DELETES all equipped items. They are NOT moved to inventory. Use `gm.item.unequip_all` if you want to keep the items in inventory.

---

### gm.item.equip

**Tag:** EQUIPMENT

Equips an item to a hero. The system automatically detects the appropriate equipment slot based on item type.

**Parameters:**

- `item_query` (string, Required) - Item identifier (StringId or partial name match)
- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)
- `civilian` (keyword, Optional) - Add this keyword to equip to civilian equipment instead of battle equipment

**Examples:**

Equip sword to player's battle equipment:
```
gm.item.equip imperial_sword player
```

Equip robe to civilian equipment:
```
gm.item.equip robe player civilian
```

Equip armor:
```
gm.item.equip chainmail lord_1_1
```

**Returns:**

**Success:** "Equipped {item_name} to {hero_name}'s {battle/civilian} equipment (slot: {slot})."

**Note:** The item is equipped to the first appropriate slot. Weapons go to Weapon0, armor to appropriate armor slots.

---

### gm.item.unequip

**Tag:** EQUIPMENT

Unequips a specific item if it's currently equipped (searches both battle and civilian equipment).

**Parameters:**

- `item_query` (string, Required) - Item identifier (StringId or partial name match)
- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)

**Examples:**

Unequip sword from player:
```
gm.item.unequip imperial_sword player
```

Unequip specific armor piece:
```
gm.item.unequip helmet lord_1_1
```

**Returns:**

**Success:** "Unequipped {item_name} from {hero_name} (removed from: {slots})."

**Note:** Searches and removes the item from all slots in both battle and civilian equipment where it's found.

---

### gm.item.equip_slot

**Tag:** EQUIPMENT

Equips an item to a specific equipment slot.

**Parameters:**

- `item_query` (string, Required) - Item identifier (StringId or partial name match)
- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)
- `slot` (string, Required) - Equipment slot name (Head, Body, Leg, Gloves, Cape, Horse, HorseHarness, Weapon0, Weapon1, Weapon2, Weapon3)
- `civilian` (keyword, Optional) - Add this keyword for civilian equipment

**Examples:**

Equip sword to first weapon slot:
```
gm.item.equip_slot imperial_sword player Weapon0
```

Equip shield to second weapon slot:
```
gm.item.equip_slot shield player Weapon1
```

Equip robe to body slot (civilian):
```
gm.item.equip_slot robe player Body civilian
```

Equip helmet:
```
gm.item.equip_slot helmet lord_1_1 Head
```

**Returns:**

**Success:** "Equipped {item_name} to {hero_name}'s {battle/civilian} equipment slot {slot}."

**Valid Slots:**
- **Armor:** Head, Body, Leg, Gloves, Cape
- **Mount:** Horse, HorseHarness  
- **Weapons:** Weapon0, Weapon1, Weapon2, Weapon3

---

### gm.item.unequip_slot

**Tag:** EQUIPMENT

Unequips the item from a specific equipment slot.

**Parameters:**

- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)
- `slot` (string, Required) - Equipment slot name
- `civilian` (keyword, Optional) - Add this keyword for civilian equipment

**Examples:**

Unequip from first weapon slot:
```
gm.item.unequip_slot player Weapon0
```

Unequip helmet:
```
gm.item.unequip_slot lord_1_1 Head
```

Unequip civilian body armor:
```
gm.item.unequip_slot player Body civilian
```

**Returns:**

**Success:** "Unequipped {item_name} from {hero_name}'s {battle/civilian} equipment slot {slot}."

**Note:** Returns an error if no item is equipped in the specified slot.

---

### gm.item.list_equipped

**Tag:** EQUIPMENT

Lists all currently equipped items on a hero (both battle and civilian equipment sets).

**Parameters:**

- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)

**Examples:**

View player's equipped items:
```
gm.item.list_equipped player
```

View lord's equipment:
```
gm.item.list_equipped lord_1_1
```

**Returns:**

Displays a formatted list showing:
- **BATTLE EQUIPMENT** section with all equipped battle items by slot
- **CIVILIAN EQUIPMENT** section with all equipped civilian items by slot
- Item names and modifiers (if applicable)

**Example Output:**
```
Equipped items for Player:

=== BATTLE EQUIPMENT ===
  Weapon0        Imperial Sword
  Weapon1        Round Shield
  Head           Chain Coif
  Body           Chainmail Hauberk
  Leg            Leather Boots
  Gloves         Leather Gloves

=== CIVILIAN EQUIPMENT ===
  Body           Fine Robe
  (No other civilian equipment)
```

## Equipment Save/Load

Save and load hero equipment sets to/from files for easy equipment management, backup, and sharing. The system supports both **battle equipment** and **civilian equipment**, storing them in JSON format for easy editing and version control. Equipment files are automatically saved to `Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\`.

### Commands

| Command | Description | Example |
|---------|-------------|---------|
| `gm.item.save_equipment` | Save hero's battle equipment to file | `gm.item.save_equipment player my_loadout` |
| `gm.item.save_equipment_civilian` | Save hero's civilian equipment to file | `gm.item.save_equipment_civilian player fancy_clothes` |
| `gm.item.save_equipment_both` | Save both equipment sets to files | `gm.item.save_equipment_both player complete_set` |
| `gm.item.load_equipment` | Load hero's battle equipment from file | `gm.item.load_equipment player my_loadout` |
| `gm.item.load_equipment_civilian` | Load hero's civilian equipment from file | `gm.item.load_equipment_civilian player fancy_clothes` |
| `gm.item.load_equipment_both` | Load both equipment sets from files | `gm.item.load_equipment_both player complete_set` |

---

### gm.item.save_equipment

**Tag:** EQUIPMENT_IO

Saves a hero's **battle equipment** to a JSON file, including all item modifiers (quality levels).

**Parameters:**
- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)
- `filename` (string, Required) - Name for the equipment file (without extension)

**Example:**
```
gm.item.save_equipment player warrior_build
```

**File Location:** `Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\warrior_build.json`

**Returns:**
**Success:** "Saved {hero_name}'s battle equipment to {filepath}"

---

### gm.item.save_equipment_civilian

**Tag:** EQUIPMENT_IO

Saves a hero's **civilian equipment** to a JSON file, including all item modifiers.

**Parameters:**
- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)
- `filename` (string, Required) - Name for the equipment file (without extension)

**Example:**
```
gm.item.save_equipment_civilian player town_clothes
```

**File Location:** `Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\civilian\town_clothes.json`

**Returns:**
**Success:** "Saved {hero_name}'s civilian equipment to {filepath}"

---

### gm.item.save_equipment_both

**Tag:** EQUIPMENT_IO

Saves **both battle and civilian equipment** to separate JSON files with a single command.

**Parameters:**
- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)
- `filename` (string, Required) - Base name for the equipment files (without extension)

**Example:**
```
gm.item.save_equipment_both player complete_setup
```

**File Locations:**
- Battle: `Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\complete_setup.json`
- Civilian: `Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\civilian\complete_setup.json`

**Returns:**
**Success:** "Saved {hero_name}'s battle equipment to {battle_filepath}" and "Saved {hero_name}'s civilian equipment to {civilian_filepath}"

---

### gm.item.load_equipment

**Tag:** EQUIPMENT_IO

Loads a hero's **battle equipment** from a previously saved JSON file.

**Parameters:**
- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)
- `filename` (string, Required) - Name of the equipment file (without extension)

**Example:**
```
gm.item.load_equipment companion warrior_build
```

**File Location:** `Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\warrior_build.json`

**Returns:**
**Success:** "Loaded battle equipment for {hero_name} from {filepath}. Equipped {count} items."

**Note:** If an item from the saved equipment doesn't exist in the current game, it will be skipped with a notification.

---

### gm.item.load_equipment_civilian

**Tag:** EQUIPMENT_IO

Loads a hero's **civilian equipment** from a previously saved JSON file.

**Parameters:**
- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)
- `filename` (string, Required) - Name of the equipment file (without extension)

**Example:**
```
gm.item.load_equipment_civilian player town_clothes
```

**File Location:** `Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\civilian\town_clothes.json`

**Returns:**
**Success:** "Loaded civilian equipment for {hero_name} from {filepath}. Equipped {count} items."

**Note:** Missing items are skipped during load with notification.

---

### gm.item.load_equipment_both

**Tag:** EQUIPMENT_IO

Loads **both battle and civilian equipment** from previously saved JSON files with a single command.

**Parameters:**
- `hero_query` (string, Required) - Hero identifier (StringId or partial name match)
- `filename` (string, Required) - Base name of the equipment files (without extension)

**Example:**
```
gm.item.load_equipment_both player complete_setup
```

**File Locations:**
- Battle: `Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\complete_setup.json`
- Civilian: `Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\civilian\complete_setup.json`

**Returns:**
**Success:** "Loaded battle equipment for {hero_name} from {battle_filepath}. Equipped {count} items." and "Loaded civilian equipment for {hero_name} from {civilian_filepath}. Equipped {count} items."

**Note:** Handles cases where only one file exists gracefully - loads available equipment and reports any missing files.

---

### Usage Examples

**Save Current Equipment:**
```
# Save player's battle equipment before experimenting
gm.item.save_equipment player backup_before_test

# Save player's civilian equipment
gm.item.save_equipment_civilian player my_town_outfit

# Save both sets at once
gm.item.save_equipment_both player full_backup
```

**Load Saved Equipment:**
```
# Restore previously saved battle equipment
gm.item.load_equipment player backup_before_test

# Load civilian equipment
gm.item.load_equipment_civilian player my_town_outfit

# Load both sets at once
gm.item.load_equipment_both player full_backup
```

**Create Equipment Templates:**
```
# Save a well-equipped hero as a template
gm.item.save_equipment_both elite_guard cavalry_template

# Apply the template to new companions
gm.item.load_equipment_both new_companion cavalry_template
```

**Transfer Equipment Between Heroes:**
```
# Save equipment from one hero
gm.item.save_equipment lord_1_1 lord_equipment

# Load it onto another hero
gm.item.load_equipment companion lord_equipment
```

### File Locations

Equipment files are stored in your Bannerlord configuration directory:

**Battle Equipment Files:**
```
Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\{filename}.json
```

**Civilian Equipment Files:**
```
Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\civilian\{filename}.json
```

The files are saved in **JSON format**, making them easy to:
- Edit manually with a text editor
- Share with other players
- Version control with Git
- Backup and restore

### Notes

1. **Automatic File Extension:** The `.json` extension is automatically added if not provided in the filename.

2. **Item Modifiers Preserved:** Equipment quality modifiers (Fine, Masterwork, Legendary, etc.) are saved and restored with the equipment.

3. **Missing Items Handled Gracefully:** If an item from a saved equipment file doesn't exist in the current game (e.g., from a mod that's no longer installed), it will be skipped during load with a notification, and other items will still be equipped.

4. **Partial Loads:** The `load_both` command handles cases where only one equipment file exists (e.g., you only saved battle equipment). It will load available equipment and report which files were found/missing.

5. **Directory Auto-Creation:** The `HeroSets` directories are automatically created if they don't exist when saving equipment.

6. **Overwrite Warning:** Saving equipment with an existing filename will overwrite the previous file without warning.

## Quick Reference

**Inventory Management:**
- `gm.item.add` - Add items to party
- `gm.item.remove` - Remove specific items
- `gm.item.remove_all` - Clear all items
- `gm.item.transfer` - Transfer items between parties
- `gm.item.list_inventory` - View party inventory

**Equipment Management:**
- `gm.item.equip` - Auto-equip item
- `gm.item.unequip` - Remove specific item
- `gm.item.equip_slot` - Equip to specific slot
- `gm.item.unequip_slot` - Clear specific slot
- `gm.item.unequip_all` - Unequip all items (moves to inventory)
- `gm.item.remove_equipped` - Delete all equipped items
- `gm.item.list_equipped` - View all equipped items

**Equipment Save/Load:**
- `gm.item.save_equipment` - Save battle equipment to file
- `gm.item.save_equipment_civilian` - Save civilian equipment to file
- `gm.item.save_equipment_both` - Save both equipment sets
- `gm.item.load_equipment` - Load battle equipment from file
- `gm.item.load_equipment_civilian` - Load civilian equipment from file
- `gm.item.load_equipment_both` - Load both equipment sets

## Equipment Slots

**Battle Equipment:**
- 4 weapon slots (Weapon0-3) for weapons, shields, ammunition
- 5 armor slots (Head, Body, Leg, Gloves, Cape)
- 2 mount slots (Horse, HorseHarness)

**Civilian Equipment:**
- Same slot structure as battle equipment
- Used for town/non-combat situations
- Typically lighter armor and civilian clothing

## Tips

1. **Query Flexibility:** Item and hero queries support partial name matching. "sword" will match any item with "sword" in the name.

2. **Party Requirement:** Heroes must belong to a party to hold items. Wanderers and imprisoned heroes may not have parties.

3. **Equipment Sets:** Heroes have separate battle and civilian equipment. Use the `civilian` keyword to specify which set to modify.

4. **Weapon Slots:** Weapons are equipped to Weapon0-3 slots. Typically: Weapon0 (main weapon), Weapon1 (shield/off-hand), Weapon2-3 (backup weapons).

5. **Unequip vs Remove:** Use `gm.item.unequip_all` to move items to inventory (preserves items), or `gm.item.remove_equipped` to permanently delete equipped items.

6. **Inventory Management:** Use `gm.item.list_inventory` to view items in party inventory, and `gm.item.list_equipped` to view equipped items.

7. **Finding Items:** Use [`gm.query.item`](Item-Query-Commands) to search for items before adding them.

8. **Item Modifiers:** Quality modifiers (fine, masterwork, legendary, etc.) affect item stats and value. Use `gm.query.modifiers` to see all available modifiers and their effects.

9. **Batch Modifier Changes:** Use `gm.item.set_equipped_modifier` or `gm.item.set_inventory_modifier` to quickly upgrade/downgrade all items at once.

10. **Equipment Backup:** Use `gm.item.save_equipment_both` to save equipment before making experimental changes. You can quickly restore it with `gm.item.load_equipment_both` if needed.

11. **Equipment Templates:** Create reusable equipment templates by saving well-equipped heroes' gear, then load them onto new companions or heroes as needed.

## Related Commands

- [Item Query Commands](Item-Query-Commands) - Search and filter items
- [Query Commands](Query-Commands) - Query modifiers and item info
- [Hero Commands](Hero-Commands) - Manage heroes

---

© 2024 Bannerlord GameMaster Mod - Console Commands Documentation

[Return to Home](Home)