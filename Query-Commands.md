# Query Commands

[Home](Home) / Query Commands

## Query Commands

Advanced search and query commands for finding heroes, clans, and kingdoms with flexible filtering options. These commands support both text search and type-based filtering with AND/OR logic capabilities.

**Tip:** Use query commands before management commands to find exact IDs and ensure you're targeting the correct entities. Query results display StringIds which can be used in other commands.

## Hero Query Commands

### gm.query.hero

**Tag:** SEARCH

Search for heroes using text search and type filters with AND logic (all criteria must match). Supports flexible combinations of search terms and type keywords.

**Parameters:**

- `[search terms]` (string, Optional) - Text to search in hero names, IDs, clan names, and kingdom names
- `[type keywords]` (keywords, Optional) - Type filters: `lord`, `wanderer`, `notable`, `merchant`, `child`, `female`, `male`, `clanleader`, `kingdomruler`, `partyleader`, `fugitive`, `alive`, `dead`, `prisoner`, `withoutclan`, `withoutkingdom`, `married`
- `[sort parameters]` (string, Optional) - Sorting: `sort:field` or `sort:field:desc`. Fields: `id`, `name`, `age`, `clan`, `kingdom`, or any type flag

**Examples:**

Find female lords in Empire:
```
gm.query.hero empire lord female
```

Find all wanderers:
```
gm.query.hero wanderer
```

Find dead kingdom rulers:
```
gm.query.hero dead kingdomruler
```

Search by name:
```
gm.query.hero john
```

Sort heroes by name:
```
gm.query.hero sort:name
```

Sort by age (oldest first):
```
gm.query.hero sort:age:desc
```

Sort lords by clan name:
```
gm.query.hero lord sort:clan
```

Sort by wanderer type (wanderers first):
```
gm.query.hero sort:wanderer
```

**Returns:**

**Success:** "Found {count} hero(es) matching {criteria}:"

Lists heroes with: Name, StringId, Clan, Kingdom, Age, Status (Alive/Dead/Prisoner)

**Note:** Without type keywords specifying life status, the command defaults to showing only living heroes. Use `dead` keyword to search deceased heroes.

---

### gm.query.hero_any

**Tag:** SEARCH

Search for heroes using OR logic (matches ANY of the specified criteria instead of ALL). Useful for broader searches across multiple types.

**Parameters:**

- `[search terms]` (string, Optional) - Text to search in hero names and identifiers
- `[type keywords]` (keywords, Optional) - Same type keywords as gm.query.hero, but uses OR logic
- `[sort parameters]` (string, Optional) - Same sorting options as gm.query.hero

**Examples:**

Find anyone who is a lord OR wanderer:
```
gm.query.hero_any lord wanderer
```

Find clan leaders OR kingdom rulers:
```
gm.query.hero_any clanleader kingdomruler
```

**Returns:**

**Success:** "Found {count} hero(es) matching ANY of {criteria}:"

Lists matching heroes with full details

---

### gm.query.hero_info

**Tag:** INFO

Get detailed information about a specific hero by their StringId.

**Parameters:**

- `heroId` (string, Required) - Hero's StringId (exact match required)

**Examples:**

Get detailed hero information:
```
gm.query.hero_info lord_1_1
```

**Returns:**

**Success:** Displays comprehensive hero information including:
- ID and Name
- Clan and Kingdom
- Age
- All applicable types (Lord, ClanLeader, etc.)
- Status (Alive/Dead, Prisoner status)

## Clan Query Commands

### gm.query.clan

**Tag:** SEARCH

Search for clans using text search and type filters with AND logic (all criteria must match).

**Parameters:**

- `[search terms]` (string, Optional) - Text to search in clan names, IDs, and kingdom names
- `[type keywords]` (keywords, Optional) - Type filters: `active`, `eliminated`, `bandit`, `nonbandit`, `noble`, `minor`, `rebel`, `mercenary`, `mafia`, `outlaw`, `nomad`, `sect`, `withoutkingdom`, `empty`, `player`
- `[sort parameters]` (string, Optional) - Sorting: `sort:field` or `sort:field:desc`. Fields: `id`, `name`, `tier`, `gold`, `renown`, `kingdom`, `heroes`, or any type flag

**Examples:**

Find noble clans in Empire:
```
gm.query.clan empire noble
```

Find all bandit clans:
```
gm.query.clan bandit
```

Find eliminated clans:
```
gm.query.clan eliminated
```

Find mercenary clans:
```
gm.query.clan mercenary
```

Sort clans by gold (richest first):
```
gm.query.clan sort:gold:desc
```

Sort noble clans by renown:
```
gm.query.clan noble sort:renown:desc
```

Sort by mercenary type (mercenaries first):
```
gm.query.clan sort:mercenary
```

**Returns:**

**Success:** "Found {count} clan(s) matching {criteria}:"

Lists clans with: Name, StringId, Leader, Kingdom, Tier, Renown, Gold, Hero Count

**Note:** Without specifying status keywords, the command defaults to showing only active clans. Use `eliminated` to search destroyed clans.

---

### gm.query.clan_any

**Tag:** SEARCH

Search for clans using OR logic (matches ANY of the specified criteria).

**Parameters:**

- `[search terms]` (string, Optional) - Text to search in clan names and identifiers
- `[type keywords]` (keywords, Optional) - Same type keywords as gm.query.clan, but uses OR logic
- `[sort parameters]` (string, Optional) - Same sorting options as gm.query.clan

**Examples:**

Find clans that are bandits OR outlaws:
```
gm.query.clan_any bandit outlaw
```

Find mercenaries OR rebels:
```
gm.query.clan_any mercenary rebel
```

**Returns:**

**Success:** "Found {count} clan(s) matching ANY of {criteria}:"

Lists matching clans with full details

---

### gm.query.clan_info

**Tag:** INFO

Get detailed information about a specific clan by their StringId.

**Parameters:**

- `clanId` (string, Required) - Clan's StringId (exact match required)

**Examples:**

Get detailed clan information:
```
gm.query.clan_info clan_empire_south_1
```

**Returns:**

**Success:** Displays comprehensive clan information including:
- ID and Name
- Leader and Kingdom
- Total Heroes, Lords, and Companions count
- Gold, Tier, and Renown
- All applicable types
- Elimination status

## Kingdom Query Commands

### gm.query.kingdom

**Tag:** SEARCH

Search for kingdoms using text search and type filters with AND logic (all criteria must match).

**Parameters:**

- `[search terms]` (string, Optional) - Text to search in kingdom names and IDs
- `[type keywords]` (keywords, Optional) - Type filters: `active`, `eliminated`, `empty`, `player`, `atwar`
- `[sort parameters]` (string, Optional) - Sorting: `sort:field` or `sort:field:desc`. Fields: `id`, `name`, `clans`, `heroes`, `fiefs`, `strength`, `ruler`, or any type flag

**Examples:**

Find kingdoms at war:
```
gm.query.kingdom atwar
```

Search for Empire kingdom:
```
gm.query.kingdom empire
```

Find eliminated kingdoms:
```
gm.query.kingdom eliminated
```

Sort kingdoms by military strength (strongest first):
```
gm.query.kingdom sort:strength:desc
```

Sort kingdoms at war by clan count:
```
gm.query.kingdom atwar sort:clans:desc
```

Sort by atwar type (kingdoms at war first):
```
gm.query.kingdom sort:atwar
```

**Returns:**

**Success:** "Found {count} kingdom(s) matching {criteria}:"

Lists kingdoms with: Name, StringId, Culture, Ruler, Ruling Clan, Clans Count, Fiefs Count

**Note:** Without specifying status keywords, the command defaults to showing only active kingdoms. Use `eliminated` to search destroyed kingdoms.

---

### gm.query.kingdom_any

**Tag:** SEARCH

Search for kingdoms using OR logic (matches ANY of the specified criteria).

**Parameters:**

- `[search terms]` (string, Optional) - Text to search in kingdom names and identifiers
- `[type keywords]` (keywords, Optional) - Same type keywords as gm.query.kingdom, but uses OR logic

**Examples:**

Find kingdoms that are eliminated OR empty:
```
gm.query.kingdom_any eliminated empty
```

**Returns:**

**Success:** "Found {count} kingdom(s) matching ANY of {criteria}:"

Lists matching kingdoms with full details

---

### gm.query.kingdom_info

**Tag:** INFO

Get detailed information about a specific kingdom by their StringId.

**Parameters:**

- `kingdomId` (string, Required) - Kingdom's StringId (exact match required)

**Examples:**

Get detailed kingdom information:
```
gm.query.kingdom_info empire
```

**Returns:**

**Success:** Displays comprehensive kingdom information including:
- ID, Name, and Culture
- Ruler and Ruling Clan
- Total Clans, Heroes, and Fiefs
- Total Military Strength
- All applicable types
- Elimination status
- List of kingdoms at war with

## Quick Reference

**Hero Queries:**
- `gm.query.hero` - Search heroes (AND logic)
- `gm.query.hero_any` - Search heroes (OR logic)
- `gm.query.hero_info` - Get detailed hero info

**Clan Queries:**
- `gm.query.clan` - Search clans (AND logic)
- `gm.query.clan_any` - Search clans (OR logic)
- `gm.query.clan_info` - Get detailed clan info

**Kingdom Queries:**
- `gm.query.kingdom` - Search kingdoms (AND logic)
- `gm.query.kingdom_any` - Search kingdoms (OR logic)
- `gm.query.kingdom_info` - Get detailed kingdom info

## Search Logic Explained

**AND Logic (Default):** When using standard query commands (`gm.query.hero`, `gm.query.clan`, `gm.query.kingdom`), ALL specified criteria must match. For example, `gm.query.hero empire lord female` finds heroes who are Empire AND lord AND female.

**OR Logic:** When using `_any` variants (`gm.query.hero_any`, etc.), results match ANY of the specified type criteria. For example, `gm.query.hero_any lord wanderer` finds heroes who are EITHER lords OR wanderers.

## Pro Tips

### Finding exact IDs for commands

Query commands are essential before using management commands. They show exact StringIds which eliminate ambiguity. For example, before killing a hero, query first:

```
gm.query.hero raganvad → get exact ID → gm.hero.kill lord_1_1
```

### Combining search terms

You can combine text search with type filters. The text search looks in names, IDs, clan names, and kingdom names. For example: `gm.query.hero battania female clanleader` finds female clan leaders associated with Battania.

---

© 2024 Bannerlord GameMaster Mod - Console Commands Documentation

[Return to Home](Home)