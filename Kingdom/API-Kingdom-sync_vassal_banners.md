# gm.kingdom.sync_vassal_banners

**Endpoint:** `gm.kingdom.sync_vassal_banners`

## Syntax

```
gm.kingdom.sync_vassal_banners <kingdom>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `kingdom` | string | Yes | Kingdom identifier (StringId or partial name match) |

## Named Arguments

This command supports **named argument notation**, allowing you to specify the kingdom using the format `argName:value` (with a colon and no spaces).

**Examples:**
```bash
# Using named arguments
gm.kingdom.sync_vassal_banners kingdom:empire

# Using positional argument
gm.kingdom.sync_vassal_banners vlandia
```

## Description

Syncs all vassal clan banner colors to the kingdom's ruling clan banner colors. This command calls the banner propagation system to update kingdom color properties and then updates each vassal clan's banner to match.

> **WARNING:** This will overwrite any custom clan banner colors for all member clans of the specified kingdom, replacing them with the kingdom's ruling clan banner colors. Any custom clan colors will be lost.

The command performs the following:
1. Reads the ruling clan's banner primary (background) and icon colors
2. Updates the kingdom's color properties to match the ruling clan's banner
3. Updates every vassal clan's banner colors to match the kingdom colors
4. Invalidates cached banner visuals and marks party visuals as dirty for immediate visual update

This is useful when:
- Vassal clan banners were individually edited and you want to restore uniformity across the kingdom
- A new ruling clan was set and you want all vassals to adopt the new colors
- Banner colors appear out of sync after game state changes

## Examples

### Sync All Empire Vassal Banners

```bash
gm.kingdom.sync_vassal_banners empire
```

**Output:**
```
Synced vassal banner colors for kingdom 'Western Empire'.
Ruling clan: Comnos
Propagated banner colors to kingdom 'Western Empire' and 5 clan(s)
```

### Using Named Arguments

```bash
gm.kingdom.sync_vassal_banners kingdom:sturgia
```

## Usage Tips

**Find Kingdoms:** Use query commands to find the exact kingdom identifier:
```bash
gm.query.kingdom empire
gm.query.kingdom_info vlandia
```

**After Changing Rulers:** If you change a kingdom's ruler with `gm.kingdom.set_ruler`, use this command to propagate the new ruling clan's banner colors to all vassals.

**Selective Sync:** If you only want to sync a single clan's colors back to the kingdom colors without affecting other clans, use `gm.clan.sync_kingdom_colors` instead.

## Related Commands

- [gm.clan.sync_kingdom_colors](../Clan/API-Clan-sync_kingdom_colors) - Sync a single clan's banner colors to kingdom
- [gm.clan.edit_banner](../Clan/API-Clan-edit_banner) - Edit a clan's banner design
- [gm.kingdom.edit_banner](API-Kingdom-edit_banner) - Open banner editor for kingdom's ruling clan
- [gm.kingdom.set_ruler](API-Kingdom-set_ruler) - Change kingdom ruler

## Notes

**Ruling Clan Required:** The kingdom must have a ruling clan with a valid banner for this command to work. If the kingdom has no ruling clan, an error is returned.

**Visual Updates:** Banner color changes take effect immediately on the map, in battle, and on all UI elements. The changes persist through save/load cycles.

**Color Scope:** Only banner background (primary) and icon colors are synced. Banner sigil designs and icon shapes are not modified by this command.

**Last Updated:** 2026-02-10
