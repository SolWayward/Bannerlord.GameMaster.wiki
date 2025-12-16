# gm.kingdom.give_fief

**Endpoint:** `gm.kingdom.give_fief`

## Syntax

```
gm.kingdom.give_fief <settlement> <kingdom>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId, e.g., "town_empire_1") |
| `kingdom` | string | Yes | Target kingdom identifier (StringId or partial name match) |

## Description

Transfers a settlement (town or castle) to another kingdom. The settlement will be assigned to a random eligible clan within the target kingdom.

NOTE: Only towns and castles can be transferred. Villages are tied to their parent settlement. The settlement will be assigned to a random eligible clan in the target kingdom.

## Examples

```bash
gm.kingdom.give_fief town_empire_1 battania
```

**Output:**
```
Settlement Name transferred from Previous Kingdom (Previous Owner Clan) to New Kingdom (New Owner Clan).
```

Transfer a castle:
```bash
gm.kingdom.give_fief castle_aserai_2 vlandia
```

## Related Commands

- [gm.kingdom.give_fief_to_clan](API-Kingdom-give_fief_to_clan) - Transfer settlement to specific clan
- [gm.kingdom.add_clan](API-Kingdom-add_clan) - Add clan to kingdom

**Last Updated:** 2025-12-16