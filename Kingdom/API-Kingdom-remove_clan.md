# gm.kingdom.remove_clan

**Endpoint:** `gm.kingdom.remove_clan`

## Syntax

```
gm.kingdom.remove_clan <clan>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | Yes | Clan identifier to remove (StringId or partial name match) |

## Description

Removes a clan from their current kingdom, making them an independent faction.

WARNING: Cannot remove the ruling clan from a kingdom. The ruling clan must remain part of the kingdom. To change the ruling clan, use `gm.kingdom.set_ruler` first.

## Example

```bash
gm.kingdom.remove_clan clan_empire_south_1
```

**Output:**
```
Clan Name removed from Kingdom Name.
```

## Related Commands

- [gm.kingdom.add_clan](add_clan) - Add clan to kingdom
- [gm.kingdom.set_ruler](set_ruler) - Change kingdom ruler
- [gm.clan.destroy](../Clan/API-Clan-destroy) - Destroy clan

**Last Updated:** 2025-12-16