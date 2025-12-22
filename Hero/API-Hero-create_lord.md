# gm.hero.create_lord

**Endpoint:** `gm.hero.create_lord`

## Syntax

```
gm.hero.create_lord <name> [cultures] [gender] [clan] [randomFactor]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | Yes | Display name for the new lord. Use SINGLE QUOTES for multi-word names |
| `cultures` | string | No | Culture filter(s). Use commas to separate multiple cultures (e.g., vlandia,battania). Can also use group keywords: main_cultures (default), bandit_cultures, all_cultures. Run [`gm.query.culture`](API-Query-Culture-culture) to see available cultures |
| `gender` | string | No | Gender filter: 'both'/'b' (default), 'male'/'m', or 'female'/'f' |
| `clan` | string | No | Clan identifier (StringId or partial name match). If not specified, lord goes to a random clan |
| `randomFactor` | float | No | Template randomization factor (0.0-1.0). Default is 0.5. Controls how much the template is randomized within its constraints (1 = more variety and still good looking, 0 = less variety, better looking) |

## Named Arguments

This command supports **named argument notation**, allowing you to specify optional parameters in any order using the format `argName:value` (with a colon and no spaces).

**Benefits:**
- Specify optional parameters without providing all preceding parameters
- Arguments can be in any order when using named notation
- Mix positional and named arguments

**Examples:**
```bash
# Using named arguments to skip positional parameters
gm.hero.create_lord name:'Sir Percival' gender:female cultures:vlandia

# Specify only the parameters you need
gm.hero.create_lord 'Lady Knight' gender:female clan:player_faction

# Mix positional and named arguments
gm.hero.create_lord 'Lord Marcus' vlandia gender:male randomFactor:0.8
```

## Description

Creates a single lord from random templates with good gear and decent stats. This command allows you to create a named lord with specific characteristics. The lord starts at age 20-30 with good equipment and is immediately ready for action.

Each created lord receives:
- **Custom Name:** The name you specify
- **Random Template:** Selected from available lord templates matching culture and gender filters
- **Age:** 20-30 (randomly selected)
- **Equipment:** High-tier armor and weapons matching their culture
- **Occupation:** Lord
- **Status:** Active and ready for duty
- **Randomized Appearance:** Face, hair, and body features randomized within template constraints

If no clan is specified, the lord is assigned to a random clan. If a specific clan is provided, the lord joins that clan.

**Party Creation:** The lord will only be made a party leader if the clan is not at their maximum allowed parties for their tier. Otherwise, the lord is created as a regular family member. You can create a party for them later using [`gm.hero.create_party`](API-Hero-create_party).

## Examples

### Basic Creation

```bash
gm.hero.create_lord 'Sir Percival'
```

**Output:**
```
Created lord 'Sir Percival' (ID: {lord_id})
[Detailed formatted output with hero information]
```

### Creating with Culture and Gender

```bash
# Male Vlandian lord
gm.hero.create_lord Ragnar vlandia male

# Female Empire lord for player faction
gm.hero.create_lord 'Lady Elara' empire female player_faction

# Aserai male lord with specific randomization
gm.hero.create_lord Khalid aserai male 'dey Meroc' 0.8
```

### Multi-word Names

```bash
# Always use SINGLE QUOTES for multi-word names
gm.hero.create_lord 'Sir John Smith'
gm.hero.create_lord 'Lady Catherine of Vlandia' vlandia female
gm.hero.create_lord 'Lord Marshal' empire male player_faction
```

### Culture-Specific Lords

```bash
# Vlandian lord
gm.hero.create_lord 'Count Roland' vlandia male

# Battanian female
gm.hero.create_lord 'Liath' battania female

# Aserai male
gm.hero.create_lord 'Emir Hassan' aserai male
```

### Random Factor Control

```bash
# Default randomization (0.5)
gm.hero.create_lord 'Lord Marcus' empire

# Less randomization for template-like appearance (better looking)
gm.hero.create_lord 'Lady Sophia' vlandia female player_faction 0.3

# More randomization for unique appearance (more variety)
gm.hero.create_lord 'Khan Temujin' khuzait male 1.0
```

## Usage Tips

**Smart Argument Parsing:** The command intelligently parses arguments:
```bash
# Gender keyword detected first, cultures defaults to main_cultures
gm.hero.create_lord 'Sir John' male

# Cultures specified, then gender
gm.hero.create_lord 'Lady Maria' vlandia female

# Cultures, gender, then clan
gm.hero.create_lord 'Lord Marcus' empire male player_faction

# Full specification with randomization factor
gm.hero.create_lord 'Khan Boris' khuzait male player_faction 0.8
```

**Culture Selection:**
```bash
# Use predefined groups
gm.hero.create_lord 'Hero Name' main_cultures
gm.hero.create_lord 'Bandit Lord' bandit_cultures
gm.hero.create_lord 'Any Lord' all_cultures

# Specify individual culture
gm.hero.create_lord 'Vlandian Lord' vlandia
gm.hero.create_lord 'Empire Lady' empire female
```

**Gender Filtering:**
```bash
# Both genders (default - random selection)
gm.hero.create_lord 'Hero Name' main_cultures both
gm.hero.create_lord 'Hero Name' main_cultures b

# Male only
gm.hero.create_lord 'Sir Name' main_cultures male
gm.hero.create_lord 'Sir Name' main_cultures m

# Female only
gm.hero.create_lord 'Lady Name' main_cultures female
gm.hero.create_lord 'Lady Name' main_cultures f
```

**Naming Conventions:** Best practices for naming:
```bash
# Single-word names (no quotes needed)
gm.hero.create_lord Marcus empire male
gm.hero.create_lord Ragnar vlandia male

# Multi-word names (SINGLE QUOTES required)
gm.hero.create_lord 'Sir Marcus the Bold' empire male
gm.hero.create_lord 'Lady Catherine of Battania' battania female
```

**Random Factor Guide:**
- `0.0-0.3`: Less variety, stays close to template (better looking, more uniform)
- `0.4-0.6`: Balanced variety (default 0.5)
- `0.7-1.0`: Maximum variety, unique appearances (still good looking, more diverse)

**Clan Assignment:**
```bash
# Player clan
gm.hero.create_lord 'My Companion' vlandia male player_faction

# Specific NPC clan
gm.hero.create_lord 'Empire Lord' empire male empire_south

# Multi-word clan name (use SINGLE QUOTES)
gm.hero.create_lord 'New Lord' aserai male 'dey Meroc'

# Random clan (omit clan parameter)
gm.hero.create_lord 'Random Lord' vlandia male
```

**Query Available Cultures:** Use culture query command to see all available options:
```bash
gm.query.culture              # List all cultures
gm.query.culture main         # List main cultures only
gm.query.culture bandit       # List bandit cultures only
```

**Renaming After Creation:** Use the rename command if you want to change the name later:
```bash
gm.hero.create_lord 'Initial Name' vlandia male
gm.hero.rename 'Initial Name' 'New Name'
```

## Comparison with generate_lords

**Use `gm.hero.create_lord` when you need:**
- A single lord with custom name
- More control over naming
- Similar culture/gender filtering options
- Specific randomization control

**Use [`gm.hero.generate_lords`](API-Hero-generate_lords) when you want:**
- Multiple lords quickly
- Lords with random appropriate names
- Bulk population of clans
- Same culture/gender filtering capabilities

## Related Commands

- [API-Hero-Overview](API-Hero-Overview) - All hero commands
- [API-Hero-generate_lords](API-Hero-generate_lords) - Generate multiple lords with random names
- [API-Hero-rename](API-Hero-rename) - Rename existing heroes
- [gm.hero.set_age](API-Hero-set_age) - Adjust lord age
- [gm.hero.set_clan](API-Hero-set_clan) - Change lord's clan
- [gm.hero.add_gold](API-Hero-add_gold) - Give gold to lord
- [gm.item.add](API-Item-add) - Add equipment to lord
- [gm.item.equip](API-Item-equip) - Equip items on lord
- [gm.query.hero](API-Query-Hero-hero) - Find heroes by name
- [gm.query.culture](API-Query-Culture-culture) - Query available cultures

## Notes

**Custom Naming:** Unlike [`gm.hero.generate_lords`](API-Hero-generate_lords), this command allows you to specify exact names for your lords, making it ideal for role-playing or creating specific characters.

**Random Appearance:** Each lord gets a randomized appearance (face features, hair style) based on their template's race and gender, controlled by the randomFactor parameter.

**Template Selection:** The command randomly selects from available lord templates matching the specified culture and gender filters. The template determines the lord's base culture and appearance characteristics.

**Culture Filtering:** The culture filter determines which templates can be selected, ensuring lords have appropriate appearance and equipment for their culture.

**Single Quotes Required:** The TaleWorlds console system requires SINGLE QUOTES (not double quotes) for multi-word arguments. Double quotes will not work.

**Party Assignment Logic:** Lords are only made party leaders if their clan is below the maximum party count for their tier. Otherwise, they're created as clan members without parties. Use [`gm.hero.create_party`](API-Hero-create_party) to give them a party later.

**Last Updated:** 2025-12-22
