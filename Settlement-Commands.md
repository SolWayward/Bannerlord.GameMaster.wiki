# Settlement Commands

[Home](Home) / Settlement Commands

## Settlement Management Commands

Commands for managing settlements in Bannerlord. These commands allow you to modify settlement properties, manage resources, control military strength, and customize settlement characteristics across cities, castles, villages, and hideouts.

**Note:** All settlement commands require you to be in campaign mode. Many operations directly modify settlement state and affect gameplay mechanics, so use with consideration for game balance.

## Settlement Ownership

### gm.settlement.set_owner

**Tag:** OWNERSHIP

Changes the settlement owner to a specific hero. This also updates the owner clan to the hero's clan and the map faction to the hero's faction.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)
- `hero` (string, Required) - Hero identifier who will become the new owner (StringId or partial name match)

**Examples:**

Transfer settlement to a lord:
```
gm.settlement.set_owner pen lord_1_1
```

Change ownership using partial names:
```
gm.settlement.set_owner fortress aserai
```

**Returns:**

**Success:** "Settlement '{Settlement Name}' (ID: {settlement_id}) ownership changed:
Owner: {Previous Owner} -> {New Owner}
Owner Clan: {Previous Clan} -> {New Clan}
Map Faction: {Previous Faction} -> {New Faction}"

**Note:** Only works for cities and castles that have a town component.

---

### gm.settlement.set_owner_clan

**Tag:** OWNERSHIP

Changes the settlement owner clan to a specific clan. This also updates the owner to the clan leader and map faction to the clan's kingdom.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)
- `clan` (string, Required) - Clan identifier (StringId or partial name match)

**Examples:**

Transfer settlement to a clan:
```
gm.settlement.set_owner_clan pen empire_south
```

**Returns:**

**Success:** "Settlement '{Settlement Name}' (ID: {settlement_id}) ownership changed:
Owner: {Previous Owner} -> {New Owner}
Owner Clan: {Previous Clan} -> {New Clan}
Map Faction: {Previous Faction} -> {New Faction}"

**Note:** Only works for cities and castles. The clan must have a leader.

---

### gm.settlement.set_owner_kingdom

**Tag:** OWNERSHIP

Changes the settlement owner kingdom. This updates the owner to the kingdom ruler, owner clan to the ruler's clan, and map faction to the kingdom.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)
- `kingdom` (string, Required) - Kingdom identifier (StringId or partial name match)

**Examples:**

Transfer settlement to a kingdom:
```
gm.settlement.set_owner_kingdom pen empire
```

**Returns:**

**Success:** "Settlement '{Settlement Name}' (ID: {settlement_id}) ownership changed:
Owner: {Previous Owner} -> {New Owner}
Owner Clan: {Previous Clan} -> {New Clan}
Map Faction: {Previous Faction} -> {New Faction}"

**Note:** Only works for cities and castles. The kingdom must have a ruler and ruling clan.

---

## Settlement Properties

### gm.settlement.set_prosperity

**Tag:** PROPERTY

Sets the prosperity level for a city or castle. Prosperity represents economic development and affects tax income, available goods, and settlement growth.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)
- `value` (integer, Required) - Prosperity value (range: 0-20000)

**Examples:**

Set high prosperity:
```
gm.settlement.set_prosperity pen 15000
```

Moderate prosperity:
```
gm.settlement.set_prosperity vostrum 8000
```

**Returns:**

**Success:** "Set prosperity for {Settlement Name} to {value}. Previous prosperity: {old_value}"

**Note:** Only works for cities and castles. Villages use hearths instead (see `set_hearths`).

---

### gm.settlement.set_hearths

**Tag:** PROPERTY

Sets the hearth value for a village. Hearths represent village population and productivity, functioning as the village equivalent of prosperity.

**Parameters:**

- `settlement` (string, Required) - Village identifier (StringId or partial name match)
- `value` (integer, Required) - Hearth value (range: 0-2000)

**Examples:**

Set high hearth value:
```
gm.settlement.set_hearths car_pherpi 1500
```

Moderate development:
```
gm.settlement.set_hearths village_en1 800
```

**Returns:**

**Success:** "Set hearths for {Village Name} to {value}. Previous hearths: {old_value}"

**Note:** Only works for villages. Cities and castles use prosperity instead (see `set_prosperity`).

---

### gm.settlement.rename

**Tag:** PROPERTY

Changes the display name of any settlement type including cities, castles, villages, and hideouts.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)
- `new_name` (string, Required) - The new display name for the settlement

**Examples:**

Rename a city:
```
gm.settlement.rename pen NewPenraic
```

Rename with spaces (use quotes):
```
gm.settlement.rename pravend "New Pravend City"
```

**Returns:**

**Success:** "Renamed settlement from '{Old Name}' to '{New Name}'."

**Note:** This is a cosmetic change and does not affect settlement functionality.

---

### gm.settlement.set_loyalty

**Tag:** PROPERTY

Sets the loyalty level for a city or castle. Loyalty affects rebellion risk, tax efficiency, and settlement stability.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)
- `value` (integer, Required) - Loyalty value (range: 0-100)

**Examples:**

Maximum loyalty:
```
gm.settlement.set_loyalty pen 100
```

Low loyalty for testing:
```
gm.settlement.set_loyalty rebel_town 25
```

**Returns:**

**Success:** "Set loyalty for {Settlement Name} to {value}. Previous loyalty: {old_value}"

**Warning:** Loyalty below 25 significantly increases rebellion risk. Rebellions can cause settlement ownership changes.

---

### gm.settlement.set_security

**Tag:** PROPERTY

Sets the security level for a city or castle. Security affects crime rate, bandit spawns, and prosperity growth.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)
- `value` (integer, Required) - Security value (range: 0-100)

**Examples:**

Maximum security:
```
gm.settlement.set_security pen 100
```

Low security scenario:
```
gm.settlement.set_security dangerous_city 30
```

**Returns:**

**Success:** "Set security for {Settlement Name} to {value}. Previous security: {old_value}"

**Note:** Higher security reduces crime and improves prosperity growth.

## Settlement Resources

### gm.settlement.upgrade_buildings

**Tag:** RESOURCE

Upgrades all buildings in a city or castle to a specified level. Use this to quickly develop a settlement's infrastructure.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)
- `level` (integer, Required) - Target building level (range: 0-3)

**Examples:**

Upgrade all buildings to maximum level:
```
gm.settlement.upgrade_buildings pen 3
```

Set buildings to level 2:
```
gm.settlement.upgrade_buildings developing_city 2
```

**Returns:**

**Success:** "Settlement '{Settlement Name}' (ID: {settlement_id}): upgraded {upgraded_count} building(s) to level {level}, {skipped_count} already at or above target level."

**Warning:** Do not use level 4 or higher - it will crash the game. Maximum safe level is 3.

**Note:** Only upgrades buildings that are below the target level. Buildings already at or above the target level are skipped.

---

### gm.settlement.give_food

**Tag:** RESOURCE

Adds or removes food from a settlement's food stock. Food is essential for population growth and garrison upkeep.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)
- `amount` (integer, Required) - Food amount to add or subtract (-100000 to 100000)

**Examples:**

Add food:
```
gm.settlement.give_food pen 1000
```

Remove food (negative):
```
gm.settlement.give_food pen -500
```

Siege preparation:
```
gm.settlement.give_food fortress 5000
```

**Returns:**

**Success:** "Added {amount} food to {Settlement Name}. Previous food: {old_value}, New food: {new_value}"

**Note:** Negative values remove food. Use for siege simulations or testing starvation mechanics.

---

### gm.settlement.give_gold

**Tag:** RESOURCE

Adds or removes gold from a settlement's treasury. Treasury gold funds garrison wages and construction.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)
- `amount` (integer, Required) - Gold amount to add or subtract (any integer value)

**Examples:**

Add gold:
```
gm.settlement.give_gold pen 50000
```

Remove gold (negative):
```
gm.settlement.give_gold pen -10000
```

Fund development:
```
gm.settlement.give_gold developing_city 100000
```

**Returns:**

**Success:** "Added {amount} gold to {Settlement Name}'s treasury. Previous gold: {old_value}, New gold: {new_value}"

**Note:** Negative values remove gold. Insufficient gold can cause garrison desertion.

## Settlement Military

### gm.settlement.add_militia

**Tag:** MILITARY

Adds militia troops to a city or castle. Militia provide passive defense and reinforce garrisons during sieges.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)
- `amount` (integer, Required) - Militia count to add (range: 0-1000)

**Examples:**

Add moderate militia:
```
gm.settlement.add_militia pen 150
```

Maximum militia:
```
gm.settlement.add_militia fortress 500
```

**Returns:**

**Success:** "Added {amount} militia to {Settlement Name}. Previous militia: {old_value}, New militia: {new_value}"

**Note:** Militia don't cost wages and regenerate naturally over time. Only works for cities and castles.

---

### gm.settlement.fill_garrison

**Tag:** MILITARY

Fills the garrison to maximum capacity using a proportional mix of existing troop types.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match)

**Examples:**

Fill garrison:
```
gm.settlement.fill_garrison pen
```

Full defensive setup:
```
gm.settlement.fill_garrison fortress
gm.settlement.add_militia fortress 300
gm.settlement.give_food fortress 5000
```

**Returns:**

**Success:** "Filled garrison for {Settlement Name}. Added {added_count} troops based on existing composition. Previous garrison size: {old_size}, New size: {new_size}"

**Important:** Requires at least one troop type in garrison to use as template. If garrison is empty, manually add troops first before using this command.

---

## Settlement Caravans and NPCs

### gm.settlement.create_notable_caravan

**Tag:** CARAVAN

Creates a new caravan in a city owned by a notable who doesn't already own one.

**Parameters:**

- `settlement` (string, Required) - City identifier (StringId or partial name match)

**Examples:**

Create a caravan in a city:
```
gm.settlement.create_notable_caravan pen
```

**Returns:**

**Success:** "Created caravan in '{Settlement Name}' (ID: {settlement_id}) owned by notable {Notable Name}."

**Note:** Only works in cities. All notables in the city must not already own caravans. If all notables own caravans, use `create_player_caravan` instead.

---

### gm.settlement.create_player_caravan

**Tag:** CARAVAN

Creates a new caravan for the player's clan, optionally led by a specified companion.

**Parameters:**

- `settlement` (string, Required) - City identifier (StringId or partial name match)
- `leader_hero` (string, Optional) - Companion hero to lead the caravan (StringId or partial name match)

**Examples:**

Create player caravan with automatic leader:
```
gm.settlement.create_player_caravan pen
```

Create player caravan with specific leader:
```
gm.settlement.create_player_caravan pen companion_hero_1
```

**Returns:**

**Success:** "Created player caravan in '{Settlement Name}' (ID: {settlement_id}) led by {Leader Name}.
The caravan will generate trade profits for your clan."

**Note:** If no leader is specified, the system will try to find an available companion. The specified hero must be in the player's clan and not already in a party.

---

### gm.settlement.spawn_wanderer

**Tag:** NPC

Spawns a random wanderer hero with proper name, portrait, and stats in the specified settlement.

**Parameters:**

- `settlement` (string, Required) - Settlement identifier (StringId or partial name match, must be city or castle)

**Examples:**

Spawn a wanderer:
```
gm.settlement.spawn_wanderer pen
```

**Returns:**

**Success:** "Spawned wanderer '{Wanderer Name}' (ID: {wanderer_id}) in '{Settlement Name}'.
Template: {Template Name} | Age: {age} | Occupation: Wanderer"

**Note:** Only works in cities and castles. The wanderer will have a randomized template, proper portrait, and will stay in the settlement.

---

## Quick Reference

**Settlement Ownership:**
- `gm.settlement.set_owner` - Change settlement owner to a hero
- `gm.settlement.set_owner_clan` - Change settlement owner to a clan
- `gm.settlement.set_owner_kingdom` - Change settlement owner to a kingdom

**Settlement Properties:**
- `gm.settlement.set_prosperity` - Set city/castle prosperity (0-20000)
- `gm.settlement.set_hearths` - Set village hearth value (0-2000)
- `gm.settlement.rename` - Rename any settlement
- `gm.settlement.set_loyalty` - Set city/castle loyalty (0-100)
- `gm.settlement.set_security` - Set city/castle security (0-100)

**Settlement Resources:**
- `gm.settlement.upgrade_buildings` - Upgrade all buildings to level (0-3)
- `gm.settlement.give_food` - Add/remove food stock
- `gm.settlement.give_gold` - Add/remove treasury gold

**Settlement Military:**
- `gm.settlement.add_militia` - Add militia troops
- `gm.settlement.fill_garrison` - Fill garrison to capacity

**Settlement Caravans and NPCs:**
- `gm.settlement.create_notable_caravan` - Create caravan for notable
- `gm.settlement.create_player_caravan` - Create caravan for player
- `gm.settlement.spawn_wanderer` - Spawn wanderer hero

## Usage Examples

### Example 1: Transfer Settlement Ownership

Transfer a settlement to your clan:
```
gm.settlement.set_owner_clan pen player_clan
```

Transfer settlement to specific kingdom:
```
gm.settlement.set_owner_kingdom fortress empire
```

### Example 2: Develop a Thriving City

Transform a settlement into an economic powerhouse:
```
gm.settlement.set_prosperity pen 15000
gm.settlement.set_loyalty pen 100
gm.settlement.set_security pen 100
gm.settlement.upgrade_buildings pen 3
gm.settlement.give_gold pen 50000
gm.settlement.give_food pen 2000
```

### Example 3: Prepare for Siege Defense

Set up a fortress for defensive scenario:
```
gm.settlement.fill_garrison border_castle
gm.settlement.add_militia border_castle 300
gm.settlement.give_food border_castle 5000
gm.settlement.set_loyalty border_castle 100
gm.settlement.give_gold border_castle 30000
```

### Example 4: Village Development

Improve village productivity:
```
gm.settlement.set_hearths car_pherpi 1500
gm.settlement.give_food car_pherpi 500
```

### Example 5: Create Trading Network

Establish caravans for income:
```
gm.settlement.create_player_caravan pen companion_1
gm.settlement.create_player_caravan pravend companion_2
gm.settlement.create_notable_caravan vostrum
```

### Example 6: Populate with Wanderers

Add wanderers to settlements:
```
gm.settlement.spawn_wanderer pen
gm.settlement.spawn_wanderer pravend
gm.settlement.spawn_wanderer vostrum
```

### Example 7: Economic Rebalancing

Distribute resources across territories:
```
gm.settlement.give_gold pen 30000
gm.settlement.give_gold pravend 40000
gm.settlement.give_gold vostrum 50000
gm.settlement.set_prosperity pen 10000
gm.settlement.set_prosperity pravend 12000
gm.settlement.set_prosperity vostrum 15000
```

## Important Notes

**Settlement Types:** Different commands work with different settlement types:
- **Cities/Castles:** prosperity, loyalty, security, militia, garrisons, ownership, buildings, caravans, wanderers
- **Villages:** hearths (not prosperity)
- **All Types:** rename, food, gold

**Ownership Commands:** Changing settlement ownership affects the entire political landscape. Ownership commands update owner, owner clan, and map faction simultaneously.

**Prosperity vs Hearths:** Cities and castles use prosperity (0-20000), villages use hearths (0-2000). These are separate systems - do not confuse them.

**Loyalty and Rebellion:** Loyalty below 25 significantly increases rebellion risk. Monitor loyalty after reducing it, especially in strategic settlements.

**Building Upgrades:** Maximum safe building level is 3. Using level 4 or higher will crash the game. All buildings are upgraded simultaneously to the specified level.

**Resource Management:** The `give_food` and `give_gold` commands accept negative values to remove resources. Use cautiously to avoid depleting resources below functional levels.

**Garrison Requirements:** The `fill_garrison` command requires at least one troop in the garrison to use as a template. Add troops manually first if the garrison is empty.

**Caravan Creation:** Player caravans generate trade income for your clan. Notable caravans are owned by settlement notables. Both types require cities.

**Wanderer Spawning:** Wanderers are spawned with random templates, proper portraits, and will remain in the settlement as recruitable companions.

---

© 2024 Bannerlord GameMaster Mod - Console Commands Documentation

[Return to Home](Home)