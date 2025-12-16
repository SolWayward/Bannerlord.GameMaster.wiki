# gm.kingdom.give_fief_to_clan

**Endpoint:** `gm.kingdom.give_fief_to_clan`

## Syntax

```
gm.kingdom.give_fief_to_clan <settlement> <clan>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId, e.g., "town_empire_1") |
| `clan` | string | Yes | Target clan identifier (StringId or partial name match) |

## Description

Transfers a settlement directly to a specific clan, giving them ownership of the fief.

NOTE: The target clan must have a living leader to receive the settlement. The settlement's kingdom alignment will match the clan's kingdom.

## Examples

```bash
gm.kingdom.give_fief_to_clan town_empire_1 clan_battania_1
```

**Output:**
```
Settlement Name transferred from Previous Kingdom (Previous Owner) to Clan Name.
```

Transfer castle to player clan:
```bash
gm.kingdom.give_fief_to_clan castle_aserai_2 player_clan
```

## Related Commands

- [gm.kingdom.give_fief](API-Kingdom-give_fief) - Transfer settlement to kingdom
- [gm.kingdom.add_clan](API-Kingdom-add_clan) - Add clan to kingdom

**Last Updated:** 2025-12-16