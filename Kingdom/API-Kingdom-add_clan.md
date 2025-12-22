# gm.kingdom.add_clan

**Endpoint:** `gm.kingdom.add_clan`

## Syntax

```
gm.kingdom.add_clan <clan> <kingdom>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | Yes | Clan identifier (StringId or partial name match) |
| `kingdom` | string | Yes | Target kingdom identifier (StringId or partial name match) |

## Description

Adds a clan to a kingdom, making them a vassal. If the clan is already part of another kingdom, they will automatically leave that kingdom first.

NOTE: If the clan is already part of the target kingdom, the command will return an error. A clan automatically leaves their previous kingdom when joining a new one.

## Examples

```bash
gm.kingdom.add_clan clan_battania_1 empire
```

**Output:**
```
Clan Battania joined Empire from Previous Kingdom.
```

Transfer clan between kingdoms:
```bash
gm.kingdom.add_clan aserai_clan vlandia
```

## Related Commands

- [gm.kingdom.remove_clan](API-Kingdom-remove_clan) - Remove clan from kingdom
- [gm.kingdom.set_ruler](API-Kingdom-set_ruler) - Change kingdom ruler
- [gm.clan.create](API-Clan-create) - Create new clan

**Last Updated:** 2025-12-16