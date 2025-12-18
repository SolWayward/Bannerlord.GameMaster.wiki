# gm.hero.create_lord

**Endpoint:** `gm.hero.create_lord`

## Syntax

```
gm.hero.create_lord <gender> <name> <clan> [random|template|template:ID] [culture]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `gender` | string | Yes | Gender of the lord: 'male', 'female', 'm', or 'f' |
| `name` | string | Yes | Display name for the new lord. Use single quotes for multi-word names |
| `clan` | string | Yes | Clan identifier (StringId or partial name match) |
| `appearance` | string | No | Appearance mode: 'random' (full randomization), 'template' (default), or 'template:ID' (specific template) |
| `culture` | string | No | Culture filter for template selection (e.g., empire, vlandia) |

## Description

Creates a fresh lord with minimal stats and equipment. The lord is created with a lord template matching the specified gender, assigned to the specified clan, and given the custom name. The lord starts at age 20-24 with level 1 and minimal equipment (only civilian clothes).

This command is ideal for creating blank-slate lords that you can then customize with additional commands for stats, equipment, and relationships. The lord is created with:
- Random culture-based lord template
- Age: 20-24 (randomly selected)
- Level: 1 with no experience
- Equipment: Basic civilian clothes only
- Occupation: Lord
- Status: Active
- Randomized appearance (face, hair, body)

The lord is immediately added to the specified clan and appears in the game world.

## Example

### Creating a Male Lord

```bash
gm.hero.create_lord male NewLordName empire_south
```

**Output:**
```
Created fresh lord 'NewLordName' (ID: {lord_id}):
Age: {Age} | Gender: Male | Clan: {Clan Name}
Level: 1 | Equipment: Minimal
```

### Creating a Female Lord

```bash
gm.hero.create_lord female LadyName battania
```

**Output:**
```
Created fresh lord 'LadyName' (ID: {lord_id}):
Age: {Age} | Gender: Female | Clan: {Clan Name}
Level: 1 | Equipment: Minimal
```

## Usage Tips

**Gender Variations:** You can use short forms for gender:
```bash
gm.hero.create_lord m NewLord empire_south
gm.hero.create_lord f NewLady empire_south
```

**Multi-word Names:** Use SINGLE QUOTES for names with spaces (double quotes don't work in TaleWorlds console):
```bash
gm.hero.create_lord male 'Lord Marshal' empire_south
gm.hero.create_lord female 'Lady Catherine' vlandia
```

**Basic Creation:**
```bash
# Simple name, default appearance
gm.hero.create_lord male CustomLord empire_south
```

**Appearance Options:**
```bash
# Default template appearance (no extra randomization)
gm.hero.create_lord male NewLord empire

# Full random appearance
gm.hero.create_lord male NewLord empire random

# Specific template
gm.hero.create_lord male NewLord empire template:lord_1_1

# Culture filter
gm.hero.create_lord male NewLord empire culture empire
```

**Customization Workflow:** After creating a fresh lord, customize them:
```bash
# Create the lord
gm.hero.create_lord male CustomLord empire_south

# Add equipment
gm.item.add CustomLord imperial_armor 1
gm.item.equip CustomLord imperial_armor

# Add gold and adjust stats
gm.hero.add_gold CustomLord 10000
gm.hero.set_age CustomLord 30
```

**Clan Selection:** The lord can be added to any active clan:
```bash
# Empire clans
gm.hero.create_lord male EmpireLord empire_south

# Battania clans
gm.hero.create_lord female BattanianLady battania

# Player clan
gm.hero.create_lord male PlayerLord player_clan
```

**Finding Created Lords:** Query to find your created lords:
```bash
gm.query.hero CustomLord
gm.query.hero_info gm_lord_*
```

## Related Commands

- [API-Hero-Overview](API-Hero-Overview) - All hero commands
- [API-Hero-generate_lords](API-Hero-generate_lords) - Generate lords with good equipment and stats
- [gm.hero.set_age](API-Hero-set_age) - Adjust lord age
- [gm.hero.set_clan](API-Hero-set_clan) - Change lord's clan
- [gm.hero.add_gold](API-Hero-add_gold) - Give gold to lord
- [gm.item.add](API-Item-add) - Add equipment to lord
- [gm.item.equip](API-Item-equip) - Equip items on lord
- [gm.query.hero](API-Query-Hero-hero) - Find heroes by name

## Notes

**Minimal Starting State:** This command creates lords with minimal equipment and stats by design. Use [`gm.hero.generate_lords`](API-Hero-generate_lords) if you want pre-equipped lords with decent stats.

**Random Appearance:** Each lord gets a randomized appearance (face features, hair style) based on their template's race and gender, making each creation unique.

**Template Selection:** The command randomly selects from available lord templates matching the specified gender. The template determines the lord's base culture and appearance characteristics.

**Last Updated:** 2025-12-17