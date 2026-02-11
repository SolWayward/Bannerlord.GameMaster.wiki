# gm.kingdom.edit_banner

**Endpoint:** `gm.kingdom.edit_banner`

## Syntax

```
gm.kingdom.edit_banner <kingdom> [removeExtraIcons:false]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `kingdom` | string | Yes | Kingdom identifier (StringId or partial name match) |
| `removeExtraIcons` | bool | No | When `true`, removes all icons except the last one (main icon), centers it, and resets rotation. Defaults to `false`. If cancelled, the original multi-icon banner is fully restored. |

## Named Arguments

This command supports **named argument notation**, allowing you to specify the kingdom using the format `argName:value` (with a colon and no spaces).

**Examples:**
```bash
# Using named arguments
gm.kingdom.edit_banner kingdom:vlandia

# Using positional argument
gm.kingdom.edit_banner vlandia

# Strip to single icon before editing
gm.kingdom.edit_banner vlandia removeExtraIcons:true
gm.kingdom.edit_banner kingdom:sturgia removeExtraIcons:true
```

## Description

Opens the native Bannerlord banner editor for the kingdom's ruling clan. This is a shortcut so you don't need to look up the ruling clan ID first -- the command automatically resolves the kingdom's ruling clan and opens the editor for it.

Changes made to the ruling clan's banner will propagate to the kingdom and all vassal clans when the editor is closed. This means:
- The kingdom's banner colors are updated to match the ruling clan's new banner
- All vassal clan banner colors are updated to match the new kingdom colors
- Map visuals, troop banners, and UI elements reflect the changes immediately

This command is functionally equivalent to using `gm.clan.edit_banner` with the ruling clan's identifier, but saves you the step of looking up which clan rules the kingdom.

**Remove Extra Icons:** Many kingdom banners have multiple layered icons. Using `removeExtraIcons:true` strips all icons except the main icon, centers it, and resets its rotation to 0. This allows you to clearly see and edit the primary icon. If you cancel the editor, the original multi-icon banner is fully restored. This also works on single-icon banners to reset a rotated or off-center icon.

## Examples

### Edit Vlandia Kingdom Banner

```bash
gm.kingdom.edit_banner vlandia
```

**Output:**
```
Opened banner editor for kingdom 'Vlandia' (ruling clan: dey Folcun, ID: clan_vlandia_1).
Changes will propagate to the kingdom and all vassal clans.
```

### Using Named Arguments

```bash
gm.kingdom.edit_banner kingdom:sturgia
```

### Edit Banner with Icon Stripping

```bash
# Strip multi-icon banner to single icon before editing
gm.kingdom.edit_banner vlandia removeExtraIcons:true

# Using named arguments with icon stripping
gm.kingdom.edit_banner kingdom:sturgia removeExtraIcons:true
```

**Output:**
```
Opened banner editor for kingdom 'Vlandia' (ruling clan: dey Folcun, ID: clan_vlandia_1) (stripped to single icon).
Changes will propagate to the kingdom and all vassal clans.
```

## Usage Tips

**Find Kingdoms:** Use query commands to find the exact kingdom identifier:
```bash
gm.query.kingdom empire
gm.query.kingdom_info vlandia
```

**Banner Editor Must Be Enabled:** The banner editor must be enabled in the campaign for this command to work. If disabled, the command returns an error.

**Individual Clan Banners:** If you want to edit a specific vassal clan's banner independently (diverging from kingdom colors), use `gm.clan.edit_banner` instead. Note that vassal clan banner color changes may be overwritten if `gm.kingdom.sync_vassal_banners` is used later.

**Icon Stripping:** Use `removeExtraIcons:true` when:
- The kingdom banner has multiple layered icons and you want to edit just the main icon
- The main icon is rotated or off-center and you want to reset it
- You want a cleaner starting point for redesigning the kingdom banner
- If you cancel, the original banner is fully restored

## Related Commands

- [gm.clan.edit_banner](../Clan/API-Clan-edit_banner) - Edit a specific clan's banner design
- [gm.kingdom.sync_vassal_banners](API-Kingdom-sync_vassal_banners) - Sync all vassal banners to kingdom colors
- [gm.clan.sync_kingdom_colors](../Clan/API-Clan-sync_kingdom_colors) - Sync a single clan's banner colors to kingdom
- [gm.kingdom.set_ruler](API-Kingdom-set_ruler) - Change kingdom ruler

## Notes

**Ruling Clan Required:** The kingdom must have a ruling clan for this command to work. If the kingdom has no ruling clan, an error is returned.

**Propagation on Close:** Banner color propagation to the kingdom and vassal clans happens automatically when the banner editor is closed, not when the command is executed. The command only opens the editor.

**Save Persistence:** Banner changes persist through save/load cycles and are stored with the clan and kingdom data.

**Last Updated:** 2026-02-10

**BLGM Version:** 1.3.14.3
**Bannerlord Version:** e1.3.1
