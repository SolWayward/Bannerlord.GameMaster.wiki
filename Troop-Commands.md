# Troop Commands

[Home](Home) / Troop Commands

## Troop Management Commands

Commands for managing troops (units) in Bannerlord. These commands allow you to add troops to hero parties and manage military forces.

**Note:** All troop commands require you to be in campaign mode. Troops are CharacterObjects representing nameless units (soldiers, archers, cavalry, etc.). Heroes and lords cannot be added as troops - use [Hero Commands](Hero-Commands) for managing heroes.

## Troop Distribution

### gm.troops.give_hero_troops

**Tag:** TROOP

Adds a specified number of troops to a hero's party.

**Parameters:**

- `hero_query` (string, Required) - Query to find the target hero (e.g., "player", "raganvad")
- `troop_query` (string, Required) - Query to find the troop character (e.g., "imperial_recruit", "battanian")
- `count` (integer, Required) - Number of troops to add (range: 1-10000)

**Requirements:**

- Hero must have a party
- Troop cannot be a hero character
- Hero should be a party leader (command will work even if not, but adds informational message)

**Examples:**

Add 10 Imperial Recruits to player's party:
```
gm.troops.give_hero_troops player imperial_recruit 10
```

Add 5 Battanian Highborn Warriors to Raganvad's party:
```
gm.troops.give_hero_troops raganvad battanian_highborn_warrior 5
```

Add tier 3 cavalry to a lord:
```
gm.troops.give_hero_troops lord_1_1 imperial_cavalry 20
```

Add elite troops to a companion:
```
gm.troops.give_hero_troops wanderer_1 battanian_fian 15
```

**Returns:**

**Success:** "Added {count}x {Troop Name} to {Hero Name}'s party.\nParty: {Party Name}"

If the hero is not the party leader, includes:
"Party: {Party Name} (Leader: {Leader Name})"

Example output:
```
Added 10x Imperial Recruit to Garios's party.
Party: Garios's Army
```

Example output when hero is not the leader:
```
Added 5x Battanian Highborn Warrior to Companion's party.
Party: Player's Army (Leader: Player)
```

**Notes:**

- Accepts any CharacterObject (not just combat troops), but heroes will be rejected
- Troops are added to the party roster immediately
- If the hero is a member of someone else's party (not the leader), troops are still added to that party
- Use [Troop Query Commands](Troop-Query-Commands) to find exact troop IDs before adding them
- Party size limits still apply - command may fail if party is at maximum capacity

**Error Messages:**

- **Hero not found:** "No hero found matching '{hero_query}'."
- **Hero has no party:** "{Hero Name} does not belong to a party."
- **Troop is a hero:** "{Troop Name} is a hero and cannot be added as a troop."
- **Invalid count:** "Count must be between 1 and 10000."
- **Troop not found:** "No troop found matching '{troop_query}'."

## Usage Tips

### Finding Troops to Add

Before adding troops, use the query commands to find the exact troop you want:

Find Imperial troops:
```
gm.query.troop imperial tier3
```

Find Battanian archers:
```
gm.query.troop battanian ranged tier4
```

Find cavalry units:
```
gm.query.troop cavalry tier5 sort:level:desc
```

### Building Armies

Add recruits to start a new army:
```
gm.troops.give_hero_troops player imperial_recruit 50
gm.troops.give_hero_troops player battanian_tribesman 50
```

Add elite troops for battles:
```
gm.troops.give_hero_troops player imperial_legionary 30
gm.troops.give_hero_troops player battanian_fian_champion 20
gm.troops.give_hero_troops player vlandian_knight 15
```

### Reinforcing Companions

Give troops to companions in your party:
```
gm.troops.give_hero_troops companion_name imperial_infantry 25
gm.troops.give_hero_troops companion_name empire_horseman 10
```

### Strengthening Lords

Add troops to allied lords:
```
gm.troops.give_hero_troops lord_1_1 imperial_elite_cataphract 20
gm.troops.give_hero_troops lord_1_1 imperial_palatine_guard 15
```

### Mixed Force Composition

Build a balanced army:
```
gm.troops.give_hero_troops player imperial_legionary 30
gm.troops.give_hero_troops player imperial_archer 20
gm.troops.give_hero_troops player imperial_cavalry 15
gm.troops.give_hero_troops player imperial_cataphract 10
```

## Quick Reference

**Troop Distribution:**
- `gm.troops.give_hero_troops` - Add troops to hero party

**Common Examples:**
- `gm.troops.give_hero_troops player imperial_recruit 10` - Add 10 Imperial Recruits to player
- `gm.troops.give_hero_troops raganvad battanian_fian 20` - Add 20 Battanian Fians to Raganvad
- `gm.troops.give_hero_troops lord_2_1 vlandian_knight 15` - Add 15 Vlandian Knights to a lord

**Tips:**
1. Use [Troop Query Commands](Troop-Query-Commands) to find exact troop IDs first
2. Hero must have a party to receive troops
3. Cannot add hero characters as troops - only regular units
4. Party size limits still apply
5. Troops are added immediately to the party roster
6. If hero is not party leader, troops go to their current party
7. Use troop queries to find specific tiers, cultures, or equipment types
8. Build balanced armies with infantry, archers, and cavalry
9. Consider upgrade paths when adding lower-tier troops

---

© 2024 Bannerlord GameMaster Mod - Console Commands Documentation

[Return to Home](Home)