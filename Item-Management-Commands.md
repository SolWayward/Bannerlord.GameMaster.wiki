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

## Related Commands

- [Item Query Commands](Item-Query-Commands) - Search and filter items
- [Query Commands](Query-Commands) - Query modifiers and item info
- [Hero Commands](Hero-Commands) - Manage heroes

---

© 2024 Bannerlord GameMaster Mod - Console Commands Documentation

[Return to Home](Home)