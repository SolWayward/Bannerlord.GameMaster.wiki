# Clan rename

**Endpoint:** `gm.clan.rename`

## Syntax

```
gm.clan.rename <clan> <newName>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | Yes | Clan identifier (StringId or partial name match) |
| `newName` | string | Yes | New name for the clan. Use SINGLE QUOTES for multi-word names. |

## Description

Renames the specified clan. Use single quotes for multi-word names (double quotes don't work in TaleWorlds console).

## Examples

Rename a clan to a single word:
```bash
gm.clan.rename clan_empire_south_1 NewClanName
```

**Output:**
```
Clan renamed from '{Previous Name}' to 'NewClanName' (ID: {clan_id})
```

Rename with multi-word name:
```bash
gm.clan.rename clan_empire_south_1 'Southern Empire Lords'
```

Using named arguments:
```bash
gm.clan.rename clan:clan_empire_south_1 newName:'Southern Empire Lords'
```

## Notes

- Single quotes must be used for multi-word names
- The rename persists through save/load cycles
- The clan's StringId remains unchanged

## Related Commands

- [API-Clan-set_culture](API-Clan-set_culture) - Change clan culture
- [API-Clan-set_leader](API-Clan-set_leader) - Change clan leader
- [API-Clan-Overview](API-Clan-Overview) - Clan command overview
- [API-Hero-rename](../Hero/API-Hero-rename) - Rename a hero

**Last Updated:** 2026-02-10

**BLGM Version:** 1.3.14.3
**Bannerlord Version:** e1.3.1
