# Clan set_culture

**Endpoint:** `gm.clan.set_culture`

## Syntax

```
gm.clan.set_culture <clan> <culture>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | Yes | Clan identifier (StringId or partial name match) |
| `culture` | string | Yes | Culture identifier (e.g., vlandia, empire, battania, aserai, khuzait, sturgia) |

## Description

Changes the clan's culture. Also updates the clan's basic troop to match the new culture.

## Valid Cultures

- `aserai` - Aserai culture
- `battania` - Battanian culture
- `empire` - Imperial culture
- `khuzait` - Khuzait culture
- `nord` - Nord culture
- `sturgia` - Sturgian culture
- `vlandia` - Vlandian culture

## Examples

Change a clan's culture to Vlandian:
```bash
gm.clan.set_culture clan_empire_south_1 vlandia
```

**Output:**
```
{Clan Name}'s culture changed from '{Previous Culture}' to 'Vlandia'.
Basic troop updated to: {Troop Name}
```

Change to Battanian:
```bash
gm.clan.set_culture my_clan battania
```

Using named arguments:
```bash
gm.clan.set_culture clan:clan_empire_south_1 culture:vlandia
```

## Notes

- Changes both the culture property and the basic troop
- Basic troop determines which unit types the clan recruits
- Culture affects available troop types and recruitment options

## Related Commands

- [API-Clan-rename](API-Clan-rename) - Rename a clan
- [API-Clan-Overview](API-Clan-Overview) - Clan command overview
- [API-Hero-set_culture](../Hero/API-Hero-set_culture) - Change hero culture
- [API-Settlement-set_culture](../Settlement/API-Settlement-set_culture) - Change settlement culture

**Last Updated:** 2026-02-10

**BLGM Version:** 1.3.14.3
**Bannerlord Version:** e1.3.1
