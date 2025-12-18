# gm.hero.generate_lords

**Endpoint:** `gm.hero.generate_lords`

## Syntax

```
gm.hero.generate_lords <count> [clan] [random|template] [culture]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `count` | integer | Yes | Number of lords to generate (1-20) |
| `clan` | string | No | Clan identifier (StringId or partial name match). If not specified, each lord is assigned to a different random clan |
| `appearance` | string | No | Appearance mode: 'random' (full randomization) or 'template' (default, uses template appearance) |
| `culture` | string | No | Culture filter for template selection (e.g., empire, vlandia) |

## Description

Creates multiple lords from random templates with good equipment and decent stats. This command is ideal for quickly populating clans with capable lords ready for battle and governance. Each generated lord receives:

- **Random Template:** Selected from available lord templates with random gender
- **Age:** 30-40 (randomly selected)
- **Level:** 15-25 with developed skills
- **Equipment:** High-tier armor (Tier 4+) matching their culture
- **Weapons:** Quality weapons (Tier 3+) from their culture
- **Occupation:** Lord
- **Status:** Active and ready for duty

If no clan is specified, the command distributes lords across different clans to maintain balance. If a specific clan is provided, all generated lords join that clan.

## Example

### Generating Lords for Random Clans

```bash
gm.hero.generate_lords 3
```

**Output:**
```
Successfully created 3 lord(s):
  - {Lord Name 1} (ID: {lord_id_1}, Age: {Age}, Clan: {Clan Name 1})
  - {Lord Name 2} (ID: {lord_id_2}, Age: {Age}, Clan: {Clan Name 2})
  - {Lord Name 3} (ID: {lord_id_3}, Age: {Age}, Clan: {Clan Name 3})
```

### Generating Lords for a Specific Clan

```bash
gm.hero.generate_lords 5 empire_south
```

**Output:**
```
Successfully created 5 lord(s):
  - {Lord Name 1} (ID: {lord_id_1}, Age: {Age}, Clan: Southern Empire)
  - {Lord Name 2} (ID: {lord_id_2}, Age: {Age}, Clan: Southern Empire)
  - {Lord Name 3} (ID: {lord_id_3}, Age: {Age}, Clan: Southern Empire)
  - {Lord Name 4} (ID: {lord_id_4}, Age: {Age}, Clan: Southern Empire)
  - {Lord Name 5} (ID: {lord_id_5}, Age: {Age}, Clan: Southern Empire)
```

### Generating a Single Lord

```bash
gm.hero.generate_lords 1 battania
```

**Output:**
```
Successfully created 1 lord(s):
  - {Lord Name} (ID: {lord_id}, Age: {Age}, Clan: {Battania Clan})
```

## Usage Tips

**Basic Generation:** Generate lords with default settings:
```bash
gm.hero.generate_lords 3                    # 3 lords to random clans
gm.hero.generate_lords 5 empire_south       # 5 lords to specific clan
```

**Appearance Options:**
```bash
# Default template appearance
gm.hero.generate_lords 3 empire_south template

# Full random appearance
gm.hero.generate_lords 3 empire_south random

# Culture filter with template
gm.hero.generate_lords 5 empire culture empire
```

**Balanced Distribution:** Generate multiple lords without specifying clan for balanced distribution across factions:
```bash
gm.hero.generate_lords 10
```
This creates 10 lords distributed across different clans.

**Strengthening Weak Clans:** Reinforce clans that need more members:
```bash
gm.hero.generate_lords 3 weakened_clan
```

**Testing Scenarios:** Quickly populate armies for testing:
```bash
gm.hero.generate_lords 5 empire_south
gm.hero.generate_lords 5 battania
```

**Maximum Limit:** The command accepts up to 20 lords per execution:
```bash
gm.hero.generate_lords 20 empire_south
```

**Comparison with create_lord:** Use this command when you need:
- Lords ready for immediate action
- Good equipment and stats
- Quick army composition

Use [`gm.hero.create_lord`](API-Hero-create_lord) when you want:
- Custom names
- Blank-slate lords to customize
- Minimal starting equipment

## Equipment Details

Generated lords receive:
- **Body Armor:** Tier 4+ culturally appropriate armor
- **Head Armor:** Tier 4+ helmets from their culture
- **Leg Armor:** Tier 4+ leg protection
- **Hand Armor:** Tier 4+ gloves
- **Cape:** Cultural capes when available
- **Weapons:** Tier 3+ one-handed weapons from their culture

Equipment is automatically selected based on the lord's cultural template, ensuring appropriate and effective gear.

## Related Commands

- [API-Hero-Overview](API-Hero-Overview) - All hero commands
- [API-Hero-create_lord](API-Hero-create_lord) - Create minimal lord with custom name
- [gm.hero.set_age](API-Hero-set_age) - Adjust lord age
- [gm.hero.set_clan](API-Hero-set_clan) - Transfer lord to different clan
- [gm.hero.add_gold](API-Hero-add_gold) - Give gold to lord
- [gm.item.add](API-Item-add) - Add more equipment
- [gm.query.hero](API-Query-Hero-hero) - Find generated lords
- [gm.query.hero_any](API-Query-Hero-hero_any) - Advanced hero search

## Notes

**Random Generation:** Lords are created with random:
- Gender (50/50 split between male and female)
- Age (30-40 range)
- Level (15-25 range)
- Template selection from available lord templates
- Appearance (face, hair, body within template range)

**Clan Distribution:** When no clan is specified:
- Each lord goes to a different clan initially
- After all clans have one, distribution cycles through clans again
- Ensures balanced population across factions

**Auto-naming:** Lords receive procedurally generated names based on their templates. For custom names, use [`gm.hero.create_lord`](API-Hero-create_lord) instead.

**Last Updated:** 2025-12-17