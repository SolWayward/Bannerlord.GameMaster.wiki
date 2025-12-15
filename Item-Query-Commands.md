# Item Query Commands

[Home](Home) / Item Query Commands

## Item Query System

Commands for searching, filtering, and sorting items in Bannerlord. The item query system provides comprehensive filtering by item types, tiers, and sorting capabilities to help you find exactly what you're looking for.

**Note:** All query commands are read-only and do not modify game state. They require you to be in campaign mode.

## Basic Search

### gm.query.item

**Tag:** QUERY

Search and list items based on search terms, type filters, tier levels, and sorting options. Supports AND logic (all specified filters must match).

**Parameters:**

- `search` (string, Optional) - Search text to match against item name, ID, or tier
- `type keywords` (multiple, Optional) - Item type filters (see Type Keywords below)
- `tier keywords` (string, Optional) - Tier level filter (tier0 through tier6)
- `sort parameters` (string, Optional) - Sorting options (see Sorting section below)

**Type Keywords:**

**Weapons:**
- `weapon` - All weapons
- `1h` / `onehanded` - One-handed weapons
- `2h` / `twohanded` - Two-handed weapons
- `ranged` - All ranged weapons (bows and crossbows)
- `bow` - Bows only
- `crossbow` - Crossbows only
- `polearm` - Polearm weapons
- `thrown` - Throwing weapons
- `shield` - Shields

**Ammunition:**
- `arrows` - Arrow ammunition
- `bolts` - Crossbow bolts

**Armor:**
- `armor` - All armor pieces
- `head` / `headarmor` - Head armor (helmets)
- `body` / `bodyarmor` - Body armor (chest pieces)
- `leg` / `legarmor` - Leg armor (boots)
- `hand` / `handarmor` - Hand armor (gloves)
- `cape` - Capes and cloaks

**Mounts:**
- `mount` - Horses
- `horsearmor` - Horse armor/barding

**Other:**
- `food` - Food items
- `trade` / `goods` - Trade goods
- `banner` - Banner items
- `civilian` - Civilian equipment (clothing, trade goods)
- `combat` - Combat equipment (weapons, protective armor)

**Tier Keywords:**
- `tier0` - Tier 0 items
- `tier1` - Tier 1 items
- `tier2` - Tier 2 items
- `tier3` - Tier 3 items
- `tier4` - Tier 4 items
- `tier5` - Tier 5 items
- `tier6` - Tier 6 items

**Sorting Parameters:**
- `sort:name` - Sort alphabetically by name
- `sort:tier` - Sort by tier level (0-6)
- `sort:value` - Sort by gold value
- `sort:type` - Sort by item type category
- `sort:id` - Sort by string ID (default)

Add `:desc` for descending order, or `:asc` for ascending (default):
- `sort:name:desc` - Sort by name Z to A
- `sort:value:desc` - Sort by value, highest first
- `sort:tier:asc` - Sort by tier, lowest first

**Examples:**

Basic search:
```
gm.query.item sword
```

Filter by type:
```
gm.query.item armor
gm.query.item weapon 1h
gm.query.item bow
```

Filter by tier:
```
gm.query.item tier3
gm.query.item sword tier4
gm.query.item armor tier5
```

Sort results:
```
gm.query.item sort:name
gm.query.item sort:value:desc
gm.query.item bow sort:tier
```

Combined filtering:
```
gm.query.item imperial bow tier5
gm.query.item armor combat tier4
gm.query.item weapon 1h tier3
```

Complex queries:
```
gm.query.item imperial bow tier5 sort:value:desc
gm.query.item battanian armor tier3 sort:name
gm.query.item sword combat tier4 sort:value
```

Civilian vs combat equipment:
```
gm.query.item civilian sort:name
gm.query.item combat tier5 sort:value:desc
gm.query.item armor civilian tier2
```

Bow and crossbow separation:
```
gm.query.item bow tier6 sort:value:desc
gm.query.item crossbow tier5 sort:name
```

Horse equipment:
```
gm.query.item mount tier5 sort:value:desc
gm.query.item horsearmor sort:name
```

**Returns:**

**Success:** "Found {count} item(s) matching {criteria}:"

Followed by a formatted list of matching items showing:
- Item StringId
- Item Name
- Item Type
- Gold Value
- Tier Level

Example output:
```
Found 3 item(s) matching search: 'imperial', types: bow, tier: 5:
imperial_bow_5    Imperial Bow    Type: Bow    Value: 15000    Tier: 5
imperial_longbow_5    Imperial Longbow    Type: Bow    Value: 18000    Tier: 5
imperial_shortbow_5    Imperial Shortbow    Type: Bow    Value: 12000    Tier: 5
```

---

### gm.query.item_any

**Tag:** QUERY

Search for items matching ANY of the specified types (OR logic). All other parameters work the same as `gm.query.item`.

**Parameters:**

Same as `gm.query.item` but with OR logic for type matching.

**Examples:**

Find any ranged weapon:
```
gm.query.item_any bow crossbow
```

Find tier 4 one-handed OR two-handed weapons:
```
gm.query.item_any 1h 2h tier4
```

Find weapons OR armor:
```
gm.query.item_any weapon armor tier5
```

With sorting:
```
gm.query.item_any bow crossbow tier5 sort:value:desc
gm.query.item_any weapon armor sort:name
```

**Returns:**

**Success:** "Found {count} item(s) matching ANY of {criteria}:"

Followed by the formatted item list.

---

### gm.query.item_info

**Tag:** QUERY

Display detailed information about a specific item by its ID.

**Parameters:**

- `itemId` (string, Required) - Item StringId (exact match)

**Examples:**

Get detailed item info:
```
gm.query.item_info imperial_bow_5
gm.query.item_info battanian_noble_armor
gm.query.item_info warhorse
```

**Returns:**

**Success:** Detailed information including:
- Item ID
- Item Name
- Item Type
- Gold Value
- Weight
- Tier Level
- Type Flags (weapon, armor, civilian, combat, etc.)

For weapons, also shows:
- Weapon Class
- Damage (Swing and Thrust)
- Speed (Swing and Thrust)
- Handling

For armor, also shows:
- Head Armor Value
- Body Armor Value
- Leg Armor Value
- Arm Armor Value

For mounts, also shows:
- Charge Damage
- Speed
- Maneuver
- Hit Points

Example output:
```
Item Information:
ID: imperial_bow_5
Name: Imperial Bow
Type: Bow
Value: 15000
Weight: 1.2
Tier: 5
Types: weapon, ranged, bow, combat
Weapon Class: Bow
Damage: 85 (Swing), 0 (Thrust)
Speed: 95 (Swing), 0 (Thrust)
Handling: 80
```

## Usage Tips

**Finding Equipment:**

Find best weapons for your level:
```
gm.query.item weapon tier4 sort:value:desc
gm.query.item bow tier5 sort:value:desc
```

Find affordable armor:
```
gm.query.item armor tier3 sort:value
gm.query.item armor combat tier4 sort:value
```

Find civilian clothing:
```
gm.query.item civilian sort:name
gm.query.item armor civilian tier3
```

**Shopping:**

Most expensive items:
```
gm.query.item sort:value:desc
gm.query.item weapon tier6 sort:value:desc
```

Best value equipment:
```
gm.query.item armor tier4 sort:value
gm.query.item weapon tier5 sort:value
```

**Equipment Comparison:**

Compare weapon types:
```
gm.query.item 1h tier5 sort:value
gm.query.item 2h tier5 sort:value
gm.query.item polearm tier5 sort:value
```

Compare armor pieces:
```
gm.query.item head tier4 sort:value:desc
gm.query.item body tier4 sort:value:desc
gm.query.item leg tier4 sort:value:desc
```

**Mount Shopping:**

Find best horses:
```
gm.query.item mount tier5 sort:value:desc
gm.query.item mount tier6 sort:value:desc
```

Find horse armor:
```
gm.query.item horsearmor sort:value:desc
gm.query.item horsearmor tier5 sort:name
```

## Item Modifier Query Commands

### gm.query.modifiers

**Tag:** QUERY

List all available item quality modifiers with their effects.

**Parameters:**

- `search` (string, Optional) - Search text to filter modifiers by name or ID

**Examples:**

List all modifiers:
```
gm.query.modifiers
```

Search for specific modifier:
```
gm.query.modifiers fine
gm.query.modifiers masterwork
gm.query.modifiers legendary
```

**Returns:**

**Success:** "Found {count} modifier(s):"

Displays a formatted table showing:
- StringId
- Name
- Price Factor (multiplier applied to item value)

Example output:
```
Found 10 modifier(s):

StringId              Name                  Price Factor
--------              ----                  ------------
bent                  Bent                  x0.50
chipped               Chipped               x0.75
fine                  Fine                  x1.50
masterwork            Masterwork            x2.50
legendary             Legendary             x5.00
```

---

### gm.query.modifier_info

**Tag:** QUERY

Display detailed information about a specific modifier.

**Parameters:**

- `modifier_name` (string, Required) - Modifier name or StringId

**Examples:**

Get detailed modifier info:
```
gm.query.modifier_info masterwork
gm.query.modifier_info legendary
gm.query.modifier_info fine
```

**Returns:**

**Success:** Detailed information including:
- StringId
- Name
- Price Multiplier
- Damage Modifier
- Speed Modifier
- Missile Speed Modifier
- Armor Modifier
- Hit Points Modifier
- Stack Count Modifier

Example output:
```
Modifier Information:
StringId: masterwork
Name: Masterwork
Price Multiplier: x2.50
Damage Modifier: +3
Speed Modifier: +2
Missile Speed Modifier: +0
Armor Modifier: +5
Hit Points Modifier: +10
Stack Count Modifier: +0
```

**Note:** Modifiers can only be applied to weapons and armor. Different modifiers provide different bonuses to item stats.

## Quick Reference

**Basic Queries:**
- `gm.query.item` - Search with AND logic
- `gm.query.item_any` - Search with OR logic
- `gm.query.item_info` - Detailed item information

**Modifier Queries:**
- `gm.query.modifiers` - List all quality modifiers
- `gm.query.modifier_info` - Detailed modifier information

**Common Searches:**
- `gm.query.item bow tier5` - Tier 5 bows
- `gm.query.item armor civilian` - Civilian clothing
- `gm.query.item weapon combat tier4` - Tier 4 combat weapons
- `gm.query.item sort:value:desc` - Most expensive items
- `gm.query.modifiers legendary` - Search for legendary modifier
- `gm.query.modifier_info masterwork` - Get masterwork modifier stats

**Tips:**
1. Start broad, then narrow with additional filters
2. Use tier filtering to find level-appropriate equipment
3. Sort by value to find best deals or most expensive items
4. Use civilian/combat filters to find specific equipment types
5. Use item_any to compare different weapon or armor types
6. Check modifier effects with `gm.query.modifier_info` before applying them
7. Use `gm.query.modifiers` to discover all available quality levels

---

© 2024 Bannerlord GameMaster Mod - Console Commands Documentation

[Return to Home](Home)