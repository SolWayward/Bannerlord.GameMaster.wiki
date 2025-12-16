# gm.kingdom.declare_war

**Endpoint:** `gm.kingdom.declare_war`

## Syntax

```
gm.kingdom.declare_war <kingdom1> <kingdom2>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `kingdom1` | string | Yes | First kingdom identifier (StringId or partial name match) |
| `kingdom2` | string | Yes | Second kingdom identifier (StringId or partial name match) |

## Description

Declares war between two kingdoms, setting them as hostile factions. This affects all clans and heroes within both kingdoms.

NOTE: A kingdom cannot declare war on itself. If the kingdoms are already at war, the command will return an error. War affects trade, diplomacy, and enables military actions.

## Examples

```bash
gm.kingdom.declare_war empire battania
```

**Output:**
```
War declared between Empire and Battania.
```

Using full identifiers:
```bash
gm.kingdom.declare_war vlandia aserai
```

## Related Commands

- [gm.kingdom.make_peace](API-Kingdom-make_peace) - Establish peace between kingdoms
- [gm.kingdom.destroy](API-Kingdom-destroy) - Destroy kingdom

**Last Updated:** 2025-12-16