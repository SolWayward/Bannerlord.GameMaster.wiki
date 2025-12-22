# gm.settlement.spawn_wanderer

**Endpoint:** `gm.settlement.spawn_wanderer`

## Syntax

```
gm.settlement.spawn_wanderer <settlement> [cultures] [gender]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) where the wanderer will spawn |
| `cultures` | string | No | Culture filter(s). Use semicolon to separate multiple cultures (e.g., vlandia;battania). Can also use group keywords: main_cultures (default), bandit_cultures, all_cultures. Run [`gm.query.culture`](API-Query-Culture-culture) to see available cultures |
| `gender` | string | No | Gender filter: 'both'/'b' (default), 'male'/'m', or 'female'/'f' |

## Description

Spawns a random wanderer hero with proper name, portrait, and stats in the specified settlement. The wanderer is created from available wanderer templates matching the culture and gender filters, receives a culture-appropriate name, and is automatically placed in the settlement as an active NPC. Wanderers can be recruited as companions by the player or other lords.

**Note**: Wanderer hire price might be really high, because the price is based on their gear and this command equips them with good gear.

The command:
- Selects a random wanderer template from the game's database matching filters
- Creates a unique hero instance with age between 20-30
- Assigns culture-appropriate name from the culture's name list
- Ensures proper initialization as an active wanderer in the settlement
- Places the wanderer in the settlement's notable/tavern area
- Equips wanderer with good gear

## Examples

### Basic Wanderer Spawn

```bash
gm.settlement.spawn_wanderer pen
```

**Output:**
```
Spawned wanderer '{Wanderer Name}' (ID: {wanderer_id}) in '{Settlement Name}'.
Culture: {Culture Name} | Age: {Age} | Gender: {Gender} | Occupation: Wanderer
```

### Culture-Specific Wanderers

```bash
# Vlandian wanderer
gm.settlement.spawn_wanderer pen vlandia

# Female Empire wanderer
gm.settlement.spawn_wanderer pen empire female

# Male Aserai wanderer
gm.settlement.spawn_wanderer zeonica aserai male
```

**Output:**
```
Spawned wanderer '{Culture-Appropriate Name}' (ID: {wanderer_id}) in 'Zeonica'.
Culture: Aserai | Age: 25 | Gender: Male | Occupation: Wanderer
```

### Multiple Culture Selection

```bash
# Wanderer from multiple cultures
gm.settlement.spawn_wanderer pen empire;aserai male
gm.settlement.spawn_wanderer pravend vlandia;battania;sturgia female
```

### Culture Groups

```bash
# Main cultures (default)
gm.settlement.spawn_wanderer pen main_cultures both

# All cultures
gm.settlement.spawn_wanderer vostrum all_cultures female

# Bandit cultures (unusual but possible)
gm.settlement.spawn_wanderer danustica bandit_cultures male
```

## Usage Tips

**Multiple Wanderers:** Run the command multiple times to spawn multiple wanderers:
```bash
gm.settlement.spawn_wanderer pen vlandia female
gm.settlement.spawn_wanderer pen empire male
gm.settlement.spawn_wanderer pravend battania female
```

**Settlement Type Requirements:**
- **Cities:** Fully supported - wanderers appear in taverns
- **Castles:** Supported - wanderers appear as notables
- **Villages:** Not supported - command will fail
- **Hideouts:** Not supported - command will fail

**Finding Wanderers:** After spawning, wanderers will:
- Appear in the settlement's notable list
- Be found in taverns (for cities)
- Be recruitable as companions
- Have appropriate skills and equipment for their occupation

**Smart Argument Parsing:** The command intelligently parses arguments:
```bash
# Gender keyword detected first, cultures defaults to main_cultures
gm.settlement.spawn_wanderer pen male

# Cultures specified, then gender
gm.settlement.spawn_wanderer pen vlandia female

# Both cultures and gender
gm.settlement.spawn_wanderer pen empire;battania both
```

**Culture Selection:**
```bash
# Use predefined groups
gm.settlement.spawn_wanderer pen main_cultures
gm.settlement.spawn_wanderer pen all_cultures
gm.settlement.spawn_wanderer pen bandit_cultures

# Specific culture
gm.settlement.spawn_wanderer pen vlandia
gm.settlement.spawn_wanderer pen empire

# Multiple specific cultures (no spaces around semicolons)
gm.settlement.spawn_wanderer pen vlandia;battania;sturgia
```

**Gender Filtering:**
```bash
# Both genders (default - random selection)
gm.settlement.spawn_wanderer pen both
gm.settlement.spawn_wanderer pen b

# Male only
gm.settlement.spawn_wanderer pen male
gm.settlement.spawn_wanderer pen m

# Female only
gm.settlement.spawn_wanderer pen female
gm.settlement.spawn_wanderer pen f
```

**Populating Multiple Settlements:**
```bash
# Spread wanderers across settlements
gm.settlement.spawn_wanderer pen vlandia female
gm.settlement.spawn_wanderer pravend vlandia male
gm.settlement.spawn_wanderer sargot vlandia female
gm.settlement.spawn_wanderer jaculan empire male
```

**Query Available Cultures:** Use culture query to see all options:
```bash
gm.query.culture              # List all cultures
gm.query.culture main         # List main cultures
gm.query.culture_info empire  # Get culture details
```

**Finding Settlements:** Use settlement query to find settlement IDs:
```bash
gm.query.settlement           # List all settlements
gm.query.settlement vlandia   # Find Vlandian settlements
```

## Error Handling

**Invalid Settlement Type:**
```
Error: Settlement '{name}' is not a city or castle. Wanderers can only spawn in cities and castles.
```
Solution: Use a city or castle settlement, not a village or hideout.

**Invalid Culture:**
```
Error: Invalid culture(s): '{culture}'. Use culture names (e.g., vlandia;battania) or groups (main_cultures, bandit_cultures, all_cultures)
```
Solution: Verify culture names using `gm.query.culture`.

**Invalid Gender:**
```
Error: Invalid gender: '{gender}'. Use 'both/b', 'female/f', or 'male/m'
```
Solution: Use valid gender keywords.

**No Templates Found:**
```
Error: Failed to spawn wanderer - no templates found matching criteria
```
Solution: Try different culture/gender combinations or use broader filters.

## Related Commands

- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands
- [gm.settlement.create_notable_caravan](create_notable_caravan) - Create notable-owned caravans
- [gm.settlement.create_player_caravan](create_player_caravan) - Create player caravans
- [gm.query.settlement](API-Query-Settlement) - Find settlements by name
- [gm.query.culture](API-Query-Culture-culture) - Query available cultures
- [gm.hero.create_lord](API-Hero-create_lord) - Create named lords
- [gm.hero.generate_lords](API-Hero-generate_lords) - Generate multiple lords

## Notes

**Wanderer Properties:** Spawned wanderers have:
- Age: 20-30 (randomly selected)
- Culture-appropriate name from their culture's name list
- Wanderer occupation type
- Basic equipment and skills appropriate for companions
- Active status, immediately available for recruitment

**Recruitment:** After spawning, wanderers can be:
- Recruited by the player as companions
- Found in settlement taverns or notable lists
- Identified by their "Wanderer" occupation

**Culture Effects:** The culture parameter determines:
- Available character names (from culture's name lists)
- Character appearance style
- Default equipment types
- Background and characteristics

**Template System:** Wanderers are created from game's built-in wanderer templates, ensuring they have appropriate skills and characteristics for companion roles.

**Save Persistence:** Spawned wanderers persist through save/load cycles as normal game entities.

**Comparison with Lord Commands:**
- Use `gm.settlement.spawn_wanderer` for recruitable companions
- Use [`gm.hero.create_lord`](API-Hero-create_lord) or [`gm.hero.generate_lords`](API-Hero-generate_lords) for faction lords

**Last Updated:** 2025-12-20
