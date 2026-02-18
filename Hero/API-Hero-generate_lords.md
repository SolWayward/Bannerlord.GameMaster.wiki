# gm.hero.generate_lords

**Endpoint:** `gm.hero.generate_lords`

## Syntax

```
gm.hero.generate_lords <count> [cultures] [gender] [clan] [settlement] [randomFactor] [level] [age]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `count` | integer | Yes | Number of lords to generate (1-50) |
| `cultures` | string | No | Culture filter(s). Use commas to separate multiple cultures (e.g., vlandia,battania). Can also use group keywords: main_cultures (default), bandit_cultures, all_cultures. Run [`gm.query.culture`](API-Query-Culture-culture) to see available cultures |
| `gender` | string | No | Gender filter: 'both'/'b' (default), 'male'/'m', or 'female'/'f' |
| `clan` | string | No | Clan identifier (StringId or partial name match). If not specified, each lord is assigned to a different random clan |
| `settlement` | string | No | Settlement for spawning parties or home settlement. Settlement StringId or partial name match. Defaults to automatic selection |
| `randomFactor` | float | No | Template randomization factor (0.0-1.0). Default is 1.0. Controls how much the template is randomized within its constraints (1 = more variety and still good looking, 0 = less variety, better looking) |
| `level` | integer | No | Target level for each lord (1-62). If not specified, a random level between 10-25 is assigned per hero |
| `age` | integer | No | Age for each lord (minimum 18). If not specified, a random age between 18-30 is assigned per hero |

## Named Arguments

This command supports **named argument notation**, allowing you to specify optional parameters in any order using the format `argName:value` (with a colon and no spaces).

**Benefits:**
- Specify optional parameters without providing all preceding parameters
- Arguments can be in any order when using named notation
- Mix positional and named arguments

**Examples:**
```bash
# Using named arguments to skip positional parameters
gm.hero.generate_lords count:10 gender:female level:20 age:25

# Specify cultures using named notation
gm.hero.generate_lords 12 cultures:vlandia,battania gender:male level:18

# Mix positional and named arguments
gm.hero.generate_lords 15 vlandia clan:player_faction age:30
```

## Description

Creates multiple lords from random templates with good equipment and decent stats. This command is ideal for quickly populating clans with capable lords ready for battle and governance. Each generated lord receives:

- **Random Template:** Selected from available lord templates matching culture and gender filters
- **Level:** 10-25 (randomly selected per hero), or a specific level if provided
- **Age:** 18-30 (randomly selected per hero), or a specific age if provided
- **Names:** Culture-appropriate names selected from their culture's name list
- **Equipment:** High-tier armor and weapons matching their culture
- **Occupation:** Lord
- **Status:** Active and ready for duty
- **Randomized Appearance:** Face, hair, and body features randomized within template constraints

If no clan is specified, the command distributes lords across different clans to maintain balance. If a specific clan is provided, all generated lords join that clan.

**Party Creation:** Lords will only be made party leaders if their clan is not at the maximum allowed parties for their tier. Otherwise, lords are created as regular family members. You can create parties for them later using [`gm.hero.create_party`](API-Hero-create_party).

## Examples

### Basic Generation

```bash
gm.hero.generate_lords 15
```

**Output:**
```
Created 15 lord(s):
[Detailed formatted output with hero information]
```

### Generate Lords for Specific Clan

```bash
gm.hero.generate_lords 15 vlandia player_faction male
```

**Output:**
```
Created 15 lord(s):
[15 Vlandian male lords added to player faction]
```

### Generate Lords with Level and Age

```bash
# All lords at level 20
gm.hero.generate_lords 10 vlandia level:20

# All lords at age 40
gm.hero.generate_lords 10 empire age:40

# All lords at level 30 and age 35
gm.hero.generate_lords 10 sturgia male level:30 age:35

# Using positional arguments with level and age at the end
gm.hero.generate_lords 12 aserai,sturgia,khuzait,empire both 'dey Meroc' pen 0.7 20 25
```

### Culture and Gender Filtering

```bash
# Generate 5 female lords from main cultures
gm.hero.generate_lords 5 main_cultures female

# Generate 7 female lords from specific cultures
gm.hero.generate_lords 7 vlandia,battania female

# Generate 2 female lords from bandit cultures
gm.hero.generate_lords 2 bandit_cultures f 0.9

# Generate 30 male lords from all cultures
gm.hero.generate_lords 30 all_cultures m
```

### Multiple Culture Selection

```bash
# Generate 10 lords from Vlandia, Battania, and Sturgia
gm.hero.generate_lords 10 vlandia,battania,sturgia both

# Generate 12 lords from multiple cultures with specific clan
gm.hero.generate_lords 12 aserai,sturgia,khuzait,empire both 'dey Meroc' null 0.7
```

### Named Arguments - Full Control

```bash
# Specify everything using named arguments
gm.hero.generate_lords count:12 cultures:aserai,sturgia,khuzait clan:'dey Meroc' settlement:quyaz level:18 age:28

# Specify only what you need
gm.hero.generate_lords count:10 clan:player_faction level:25
```

### Advanced Randomization Control

```bash
# Generate lords with specific randomization factor
gm.hero.generate_lords 5 main_cultures both player_faction null 0.8
```

## Usage Tips

**Culture Selection:**
```bash
# Use predefined groups
gm.hero.generate_lords 10 main_cultures        # Empire, Vlandia, Sturgia, Aserai, Battania, Khuzait
gm.hero.generate_lords 5 bandit_cultures       # Various bandit cultures
gm.hero.generate_lords 20 all_cultures         # All available cultures

# Specify individual cultures
gm.hero.generate_lords 10 vlandia
gm.hero.generate_lords 15 empire,aserai

# Mix multiple specific cultures (no spaces around commas)
gm.hero.generate_lords 8 vlandia,battania,sturgia
```

**Gender Filtering:**
```bash
# Both genders (default)
gm.hero.generate_lords 10 main_cultures both
gm.hero.generate_lords 10 main_cultures b

# Male only
gm.hero.generate_lords 10 main_cultures male
gm.hero.generate_lords 10 main_cultures m

# Female only
gm.hero.generate_lords 10 main_cultures female
gm.hero.generate_lords 10 main_cultures f
```

**Level and Age Control:**
```bash
# Set specific level for all lords (1-62)
gm.hero.generate_lords 10 vlandia level:40

# Set specific age for all lords (18+)
gm.hero.generate_lords 10 empire age:50

# Set both level and age for all lords
gm.hero.generate_lords 10 sturgia level:30 age:45

# Default values when not specified:
# Level: Random between 10-25 per hero
# Age: Random between 18-30 per hero
```

**Smart Argument Parsing:** The command intelligently parses arguments:
```bash
# Gender keyword detected first, cultures defaults to main_cultures
gm.hero.generate_lords 15 female

# Cultures specified, then gender
gm.hero.generate_lords 15 vlandia male

# Cultures, gender, then clan
gm.hero.generate_lords 15 vlandia male player_faction

# Can omit clan to distribute across random clans
gm.hero.generate_lords 15 vlandia both
```

**Random Factor Control:** Control appearance variety (0.0 = less variety, 1.0 = more variety):
```bash
# Default randomization (1.0)
gm.hero.generate_lords 10 vlandia

# Less randomization for more template-like appearance
gm.hero.generate_lords 10 vlandia both player_faction null 0.5

# Maximum randomization for unique appearances
gm.hero.generate_lords 10 vlandia both player_faction null 1.0
```

**Multi-word Clan Names:** Use SINGLE QUOTES for clan names with spaces:
```bash
gm.hero.generate_lords 10 vlandia male 'dey Meroc'
```

**Balanced Distribution:** Generate multiple lords without specifying clan for balanced distribution:
```bash
gm.hero.generate_lords 10
```
This creates 10 lords distributed across different clans.

**Strengthening Weak Clans:** Reinforce clans that need more members:
```bash
gm.hero.generate_lords 5 main_cultures both 'dey Meroc'
```

**Query Available Cultures:** Use culture query command to see all available options:
```bash
gm.query.culture              # List all cultures
gm.query.culture main         # List main cultures only
gm.query.culture bandit       # List bandit cultures only
```

## Comparison with create_lord

**Use `gm.hero.generate_lords` when you need:**
- Multiple lords quickly
- Lords ready for immediate action
- Culture and gender-specific lords
- Random but appropriate names
- Good equipment and stats

**Use [`gm.hero.create_lord`](API-Hero-create_lord) when you want:**
- A single lord with custom name
- More control over naming
- Party creation control (withParty / settlement)
- Similar culture/gender filtering options

## Related Commands

- [API-Hero-Overview](API-Hero-Overview) - All hero commands
- [API-Hero-create_lord](API-Hero-create_lord) - Create single lord with custom name
- [API-Hero-create_companions](API-Hero-create_companions) - Create companions for a party
- [API-Hero-rename](API-Hero-rename) - Rename existing heroes
- [gm.hero.set_age](API-Hero-set_age) - Adjust lord age
- [gm.hero.set_clan](API-Hero-set_clan) - Transfer lord to different clan
- [gm.hero.add_gold](API-Hero-add_gold) - Give gold to lord
- [gm.item.add](API-Item-add) - Add more equipment
- [gm.query.hero](API-Query-Hero-hero) - Find generated lords
- [gm.query.culture](API-Query-Culture-culture) - Query available cultures

## Notes

**Random Generation:** Lords are created with random:
- Gender based on filter (or 50/50 split if 'both')
- Level (10-25 range, or specific level if provided)
- Age (18-30 range, or specific age if provided)
- Template selection from available lord templates matching culture and gender
- Appearance (face, hair, body within template range controlled by randomFactor)
- Names from their culture's name list

**Clan Distribution:** When no clan is specified:
- Each lord goes to a different clan initially
- After all clans have one, distribution cycles through clans again
- Ensures balanced population across factions

**Culture Filtering:** The culture filter determines which templates can be selected, ensuring lords have appropriate appearance, names, and equipment for their culture.

**Auto-naming:** Lords receive procedurally generated names based on their culture's name lists. For custom names, use [`gm.hero.create_lord`](API-Hero-create_lord) instead, or use [`gm.hero.rename`](API-Hero-rename) after creation.

**Party Assignment Logic:** Lords are only made party leaders if their clan is below the maximum party count for their tier. Otherwise, they're created as clan members without parties. Use [`gm.hero.create_party`](API-Hero-create_party) to give them parties later.

**Level Range:** When specifying a level, valid values are 1-62. If not specified, a random level between 10-25 is assigned per hero. Higher levels result in better skills and attributes.

**Age Range:** When specifying an age, the minimum is 18. If not specified, a random age between 18-30 is assigned per hero. Age affects various game mechanics including death probability and attribute decay at very high ages.

**Last Updated:** 2026-02-16
