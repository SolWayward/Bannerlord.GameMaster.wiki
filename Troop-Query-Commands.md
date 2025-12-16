# Troop Query Commands

[Home](Home) / Troop Query Commands

## Troop Query System

Commands for searching, filtering, and sorting troops (units) in Bannerlord. The troop query system provides comprehensive filtering by formation types, equipment, tier levels, cultures, and sorting capabilities to help you find exactly the troops you're looking for.

**Important:** Troops are CharacterObjects representing nameless units (soldiers, archers, cavalry, etc.). Heroes and lords are NOT troops and are automatically excluded from troop queries. Use the [Hero Query Commands](Query-Commands) for heroes and lords.

**Note:** All query commands are read-only and do not modify game state. They require you to be in campaign mode.

The system supports 33 type flags including formation types (infantry, ranged, cavalry, horse archer), troop line categories (regular, noble, militia, mercenary, caravan, peasant, minor faction), equipment detection (shields, bows, crossbows, polearms, etc.), tier filtering (tier 0 through tier 6+), and culture filtering (Empire, Vlandia, Sturgia, Aserai, Khuzait, Battania, Nord, Bandit).

### Automatic Filtering

The troop query system automatically filters out non-combat characters to ensure you only see actual military units:

**Automatically Excluded:**
- Heroes and lords (use hero query commands for these)
- Town NPCs (merchants, blacksmiths, tavernkeepers, etc.)
- Wanderers and companions
- Children and teenagers
- Templates and test characters
- Training dummies and practice targets
- Non-combat villagers and townsfolk
- Caravan leaders (but caravan guards are included)
- Notables and special characters

**What You'll See:**
- Regular military troops (all tiers)
- Noble/elite troop lines
- Militia and garrison troops
- Mercenaries
- Caravan guards and armed traders
- Bandits
- Minor faction troops (Eleftheroi, Brotherhood of Woods, etc.)

## Basic Search

### gm.query.troop

**Tag:** QUERY

Search and list troops based on search terms, type filters, tier levels, and sorting options. Supports AND logic (all specified filters must match).

**Parameters:**

- `search` (string, Optional) - Search text to match against troop name or ID
- `type keywords` (multiple, Optional) - Troop type filters (see Type Keywords below)
- `sort parameters` (string, Optional) - Sorting options (see Sorting section below)

**Type Keywords:**

**Formation Types:**
- `infantry` - Infantry formation troops
- `ranged` - Ranged formation troops (archers)
- `cavalry` - Cavalry formation troops (mounted melee)
- `horsearcher` - Horse archer formation troops (mounted ranged)
- `mounted` - All mounted troops (cavalry + horse archers)

**Troop Line Types:**
- `regular` - Regular/main culture troop line
- `noble` - Noble/elite troop line (knights, nobles)
- `militia` - Militia/garrison troops
- `mercenary` - Mercenary troops
- `caravan` - Caravan guards, caravan masters, armed traders
- `peasant` - Combat-capable villagers and townsfolk
- `minorfaction` - Minor faction troops (Eleftheroi, Brotherhood, etc.)

**Equipment Types:**
- `shield` - Troops with shields
- `2h` / `twohanded` - Troops with two-handed weapons
- `polearm` - Troops with polearms
- `bow` - Troops with bows
- `crossbow` - Troops with crossbows
- `throwing` - Troops with throwing weapons

**Tier Keywords:**
- `tier0` - Tier 0 troops (recruits)
- `tier1` - Tier 1 troops
- `tier2` - Tier 2 troops
- `tier3` - Tier 3 troops
- `tier4` - Tier 4 troops
- `tier5` - Tier 5 troops
- `tier6` - Tier 6 troops
- `tier6plus` - Tier 6+ troops (includes tier 7+ if modded)

**Culture Keywords:**
- `empire` - Empire culture troops
- `vlandia` - Vlandian culture troops
- `sturgia` - Sturgian culture troops
- `aserai` - Aserai culture troops
- `khuzait` - Khuzait culture troops
- `battania` - Battanian culture troops
- `nord` - Nord culture troops (Warsails DLC)
- `bandit` - Bandit culture troops

**Sorting Parameters:**
- `sort:name` - Sort alphabetically by name
- `sort:tier` - Sort by tier level (0-6+)
- `sort:level` - Sort by troop level
- `sort:culture` - Sort by culture name
- `sort:occupation` - Sort by occupation type
- `sort:formation` - Sort by formation class
- `sort:id` - Sort by string ID (default)
- `sort:<type>` - Sort by any type flag (e.g., sort:noble, sort:cavalry)

Add `:desc` for descending order, or `:asc` for ascending (default):
- `sort:name:desc` - Sort by name Z to A
- `sort:tier:desc` - Sort by tier, highest first
- `sort:level:asc` - Sort by level, lowest first

**Examples:**

Basic search by name:
```
gm.query.troop legionary
gm.query.troop archer
gm.query.troop knight
```

Filter by formation type:
```
gm.query.troop infantry
gm.query.troop ranged
gm.query.troop cavalry
gm.query.troop horsearcher
```

Filter by equipment type:
```
gm.query.troop shield
gm.query.troop bow
gm.query.troop crossbow
gm.query.troop polearm
gm.query.troop 2h
```

Filter by tier:
```
gm.query.troop tier3
gm.query.troop tier5
gm.query.troop tier6plus
```

Filter by culture:
```
gm.query.troop empire
gm.query.troop vlandia
gm.query.troop battania
gm.query.troop khuzait
```

Combined filtering:
```
gm.query.troop imperial infantry tier3
gm.query.troop battania ranged bow tier4
gm.query.troop empire cavalry noble tier5
gm.query.troop vlandia infantry shield tier2
```

Sort results:
```
gm.query.troop sort:name
gm.query.troop sort:tier:desc
gm.query.troop cavalry sort:level:desc
gm.query.troop infantry sort:culture
```

Complex queries:
```
gm.query.troop empire cavalry noble tier5 sort:level:desc
gm.query.troop battania infantry shield tier3 sort:name
gm.query.troop aserai horsearcher tier4 sort:tier
gm.query.troop sturgia infantry 2h tier5 sort:level
```

Troop line filtering:
```
gm.query.troop noble sort:tier:desc
gm.query.troop militia tier2
gm.query.troop mercenary sort:name
gm.query.troop regular tier4
```

Equipment-based searches:
```
gm.query.troop shield infantry tier3
gm.query.troop bow ranged tier5 sort:level:desc
gm.query.troop polearm cavalry tier4
gm.query.troop crossbow tier3 sort:name
```

Culture-specific searches:
```
gm.query.troop khuzait horsearcher tier5
gm.query.troop vlandia cavalry noble tier6
gm.query.troop empire infantry shield tier4
gm.query.troop battania ranged bow tier5
```

**Returns:**

**Success:** "Found {count} troop(s) matching {criteria}:"

Followed by a formatted list of matching troops showing:
- Troop StringId
- Troop Name
- **Category** (e.g., [Regular], [Noble/Elite], [Bandit], [Caravan])
- Tier Level
- Troop Level
- Culture
- Formation Class

Example output:
```
Found 3 troop(s) matching search: 'imperial', types: cavalry:
imperial_cavalry	Imperial Cavalry	[Regular]	Tier: 3	Level: 18	Culture: Empire	Formation: Cavalry
imperial_elite_cavalry	Imperial Elite Cavalry	[Noble/Elite]	Tier: 5	Level: 30	Culture: Empire	Formation: Cavalry
imperial_cataphract	Imperial Cataphract	[Noble/Elite]	Tier: 6	Level: 32	Culture: Empire	Formation: Cavalry
```

**Note:** The category display (e.g., [Regular], [Noble/Elite]) helps quickly identify the troop's primary classification.

---

### gm.query.troop_any

**Tag:** QUERY

Search for troops matching ANY of the specified types (OR logic). All other parameters work the same as `gm.query.troop`.

**Parameters:**

Same as `gm.query.troop` but with OR logic for type matching.

**Examples:**

Find any ranged unit (archers OR crossbowmen):
```
gm.query.troop_any bow crossbow
```

Find cavalry OR horse archers:
```
gm.query.troop_any cavalry horsearcher
```

Find tier 4 OR tier 5 infantry:
```
gm.query.troop_any infantry tier4 tier5
```

Find Empire OR Vlandia troops:
```
gm.query.troop_any empire vlandia tier3
```

Find noble OR mercenary troops:
```
gm.query.troop_any noble mercenary tier4
```

With sorting:
```
gm.query.troop_any bow crossbow tier5 sort:level:desc
gm.query.troop_any cavalry horsearcher sort:name
gm.query.troop_any empire battania noble sort:tier:desc
```

**Returns:**

**Success:** "Found {count} troop(s) matching ANY of {criteria}:"

Followed by the formatted troop list.

---

### gm.query.troop_info

**Tag:** QUERY

Display detailed information about a specific troop by its ID.

**Parameters:**

- `troopId` (string, Required) - Troop StringId (exact match)

**Examples:**

Get detailed troop information:
```
gm.query.troop_info imperial_legionary
gm.query.troop_info battanian_fian_champion
gm.query.troop_info vlandian_knight
```

**Returns:**

**Success:** Detailed information including:
- Troop ID
- Troop Name
- **Category** (e.g., Regular, Noble/Elite, Bandit)
- Tier Level
- Troop Level
- Culture
- Occupation
- Formation Class
- Type Flags (all applicable types)
- Equipment List (weapons, armor, shields, etc.)
- Upgrade Paths (available upgrades)

Example output:
```
Troop Information:
ID: imperial_legionary
Name: Imperial Legionary
Category: Regular
Tier: 4
Level: 25
Culture: Empire
Occupation: Soldier
Formation: Infantry
Types: Infantry, Regular, Shield, Empire, Tier4
Equipment: Imperial Spatha, Imperial Oval Shield, Imperial Scale Armor, Imperial Helmet, Imperial Boots
Upgrades: Imperial Elite Melee Soldier, Imperial Veteran Infantryman
```

## Usage Tips

### Finding Troops by Role

Find all archers for recruitment:
```
gm.query.troop ranged tier3 sort:level:desc
gm.query.troop bow tier4 sort:name
```

Find cavalry units:
```
gm.query.troop cavalry tier5 sort:level:desc
gm.query.troop mounted sort:tier:desc
```

Find infantry units:
```
gm.query.troop infantry tier4 sort:name
gm.query.troop infantry shield tier3
```

Find horse archers:
```
gm.query.troop horsearcher tier4 sort:level:desc
gm.query.troop khuzait horsearcher tier5
```

### Finding Elite Units

Find highest tier troops:
```
gm.query.troop tier6plus sort:culture
gm.query.troop tier5 noble sort:level:desc
```

Find noble troop lines:
```
gm.query.troop noble sort:tier:desc
gm.query.troop noble cavalry tier5
gm.query.troop noble infantry tier4
```

Find elite units by culture:
```
gm.query.troop vlandia noble cavalry tier6
gm.query.troop battania noble ranged tier6
gm.query.troop empire noble tier5 sort:name
```

### Equipment-Based Searches

Find shielded infantry:
```
gm.query.troop infantry shield tier4
gm.query.troop shield tier3 sort:culture
```

Find polearm users:
```
gm.query.troop polearm tier4 sort:level:desc
gm.query.troop cavalry polearm tier5
```

Find two-handed weapon users:
```
gm.query.troop 2h infantry tier4
gm.query.troop twohanded tier5 sort:name
```

Find crossbow units:
```
gm.query.troop crossbow tier3 sort:level:desc
gm.query.troop crossbow vlandia tier4
```

### Culture-Specific Troops

Find Empire troops:
```
gm.query.troop empire tier4 sort:formation
gm.query.troop empire cavalry noble tier5
gm.query.troop empire infantry tier3
```

Find Battanian troops:
```
gm.query.troop battania ranged tier5 sort:level:desc
gm.query.troop battania bow tier4
```

Find Khuzait horse archers:
```
gm.query.troop khuzait horsearcher sort:tier:desc
gm.query.troop khuzait mounted tier5
```

Find Vlandian knights:
```
gm.query.troop vlandia cavalry noble sort:tier:desc
gm.query.troop vlandia cavalry tier5
```

### Tier Progression

Track troop progression:
```
gm.query.troop imperial infantry sort:tier
gm.query.troop battanian archer sort:tier
gm.query.troop vlandian cavalry sort:tier
```

Find upgrade targets:
```
gm.query.troop tier3 sort:name
gm.query.troop tier4 cavalry sort:level:desc
```

### New Troop Types

**Caravan Troops:**
Find caravan guards and armed traders:
```
gm.query.troop caravan
gm.query.troop caravan tier2
gm.query.troop caravan sort:level:desc
```

**Peasant Troops:**
Find combat-capable villagers:
```
gm.query.troop peasant
gm.query.troop empire peasant
```

**Minor Faction Troops:**
Find troops from minor factions (Eleftheroi, Brotherhood of Woods, etc.):
```
gm.query.troop minorfaction
gm.query.troop minorfaction tier3
gm.query.troop minorfaction sort:tier:desc
```

## What's Filtered Out

The system automatically excludes many non-combat characters to give you clean results:

**Excluded Character Types:**
1. **Heroes and Lords** - All named characters (use hero query commands instead)
2. **Town NPCs** - Merchants, blacksmiths, barbers, tavernkeepers, weaponsmiths
3. **Wanderers** - Potential companions found in taverns
4. **Children and Teens** - All child and teenager characters
5. **Templates** - Test characters and equipment templates used by the game
6. **Training Dummies** - Practice targets in arenas
7. **Special Characters** - Cutscene characters, tutorial characters, disguises
8. **Non-Combat Civilians** - Base-level villagers and townsfolk (Tier 0, Level 1)
9. **Caravan Leaders** - Leaders without combat capabilities (but guards are included)
10. **Notables** - Settlement notables and administrators

**Why This Matters:**
- You get only recruitable/usable troops in query results
- No clutter from NPCs and special characters
- Focus on actual military units for army building
- Clearer results when analyzing troop compositions

**Examples of What IS Included:**
- All tier 1+ military troops
- Militia (tier 2-3)
- Mercenaries (excluding leaders)
- Caravan guards and armed traders
- All bandit troops
- Minor faction warriors (tier 2+)
- Combat-capable peasant fighters

## Quick Reference

**Basic Queries:**
- `gm.query.troop` - Search with AND logic
- `gm.query.troop_any` - Search with OR logic
- `gm.query.troop_info` - Detailed troop information

**Common Searches:**
- `gm.query.troop cavalry tier5` - Tier 5 cavalry
- `gm.query.troop ranged bow tier4` - Tier 4 archers
- `gm.query.troop infantry shield tier3` - Tier 3 shielded infantry
- `gm.query.troop noble tier5 sort:culture` - Tier 5 noble troops by culture
- `gm.query.troop empire cavalry tier6` - Empire tier 6 cavalry
- `gm.query.troop battania ranged tier5` - Battanian tier 5 archers
- `gm.query.troop khuzait horsearcher tier4` - Khuzait tier 4 horse archers
- `gm.query.troop_any bow crossbow tier5` - Any tier 5 ranged units
- `gm.query.troop mercenary tier3` - Tier 3 mercenary troops
- `gm.query.troop mounted sort:tier:desc` - All mounted troops by tier

**Tips:**
1. Start broad with formation type (infantry, ranged, cavalry), then narrow with additional filters
2. Use tier filtering to find appropriate troops for your party level
3. Sort by tier or level to find the most powerful units
4. Use culture filters to match your faction's troop style
5. Combine equipment filters (shield, bow, polearm) to find specialized roles
6. Use noble filter to find elite troop lines
7. Use troop_any to compare different troop types (e.g., bow vs crossbow)
8. Remember that heroes and lords are NOT troops - use hero query commands for them
9. Check upgrade paths with troop_info before recruiting lower-tier troops
10. Use sort by formation to organize troops by combat role
11. The category display (e.g., [Regular], [Noble/Elite]) helps quickly identify troop classification
12. New troop types (caravan, peasant, minorfaction) let you find specialized units
13. System automatically filters out NPCs and non-combat characters for clean results

---

© 2024 Bannerlord GameMaster Mod - Console Commands Documentation

[Return to Home](Home)