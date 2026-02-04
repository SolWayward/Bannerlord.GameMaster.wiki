# gm.clan.edit_banner

**Endpoint:** `gm.clan.edit_banner`

## Syntax

```
gm.clan.edit_banner [clan]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | No | Clan identifier (StringId or partial name match). If not specified, opens the editor for the player's clan |

## Named Arguments

This command supports **named argument notation**, allowing you to specify the clan using the format `argName:value` (with a colon and no spaces).

**Examples:**
```bash
# Using named arguments
gm.clan.edit_banner clan:empire_south

# Using positional argument
gm.clan.edit_banner empire_south
```

## Description

Opens the native Bannerlord banner editor for the specified clan, allowing you to customize the clan's banner design. If no clan is specified, the command opens the banner editor for the player's clan by default.

**Kingdom Banner Effects:** When you edit the banner for a clan that rules a kingdom, the changes will also update the kingdom's banner. This means all vassal clans that are members of that kingdom will reflect the new banner design, as kingdom banners are inherited from the ruling clan.

**Important:** The banner editor must be enabled in the campaign for this command to work. The editor provides access to all available banner icons, colors, and design elements.

## Examples

### Edit Player Clan Banner

```bash
# Open banner editor for player's clan
gm.clan.edit_banner
```

**Output:**
```
Opened banner editor for clan '{Player Clan Name}' (ID: {clan_id})
```

### Edit Specific Clan Banner

```bash
# Edit banner for the Southern Empire clan
gm.clan.edit_banner empire_south

# Edit banner for Battania
gm.clan.edit_banner battania
```

**Output:**
```
Opened banner editor for clan 'Southern Empire' (ID: clan_empire_south_1)
```

### Edit Ruling Clan Banner (Affects Kingdom)

```bash
# Edit the ruling clan's banner (this will also change the kingdom banner)
gm.clan.edit_banner vlandia
```

**Output:**
```
Opened banner editor for clan 'Vlandia' (ID: clan_vlandia_1)
```

**Result:** The banner changes will affect both the Vlandia clan and the Kingdom of Vlandia, including all vassal clans' kingdom banner display.

## Usage Tips

**Default to Player Clan:** If you omit the clan parameter, the command automatically opens the editor for your clan:
```bash
gm.clan.edit_banner
```

**Find Clans:** Use query commands to find the exact clan identifier:
```bash
gm.query.clan empire
gm.query.clan --kingdom vlandia
```

**Ruling Clan Effects:** Remember that changing a ruling clan's banner affects the entire kingdom:
- The kingdom banner is updated to match the ruling clan's banner
- All vassal clans display this banner as their kingdom affiliation
- The banner appears on kingdom troops, settlements, and diplomatic screens

**Named Arguments:** Use named notation for clarity:
```bash
gm.clan.edit_banner clan:sturgia
```

## Related Commands

- [API-Clan-Overview](API-Clan-Overview) - All clan commands
- [gm.clan.create_clan](API-Clan-create_clan) - Create new clan
- [gm.clan.rename](API-Clan-rename) - Rename a clan
- [gm.clan.set_culture](API-Clan-set_culture) - Change clan culture
- [gm.query.clan](../Query/API-Query-Clan-clan) - Find clans

## Notes

**Banner Editor Availability:** The banner editor must be enabled in the campaign. If it's disabled, the command will return an error message.

**Ruling Clan Impact:** When you edit the banner for a clan that rules a kingdom:
- The kingdom's banner is automatically updated
- All kingdom settlements display the new banner
- Kingdom troops carry the new banner into battle
- Vassal clans show the new banner as their kingdom affiliation
- The change is immediate and persists through save/load cycles

**Visual Changes:** Banner modifications made through the editor are saved immediately and affect:
- Clan's visual representation on the map
- Kingdom's visual representation (if ruling clan)
- Troop banners in battle
- Settlement flags and decorations
- Diplomatic screens and UI elements

**Save Persistence:** Banner changes persist through save/load cycles and are stored with the clan data.

**Last Updated:** 2026-02-04
