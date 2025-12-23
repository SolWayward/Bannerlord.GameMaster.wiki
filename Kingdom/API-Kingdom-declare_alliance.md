# gm.kingdom.declare_alliance

**Endpoint:** `gm.kingdom.declare_alliance`

## Syntax

```
gm.kingdom.declare_alliance <kingdom1> <kingdom2>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `kingdom1` | string | Yes | First kingdom identifier (StringId or partial name match) |
| `kingdom2` | string | Yes | Second kingdom identifier (StringId or partial name match) |

## Description

Declares an alliance between two kingdoms, establishing them as allied factions. Allied kingdoms support each other in wars and cannot declare war on each other while the alliance is active.

NOTE: A kingdom cannot form an alliance with itself. If the kingdoms are already allied, the command will return an error. Alliances affect diplomatic relations, military cooperation, and enable allied kingdom features.

## Examples

```bash
gm.kingdom.declare_alliance empire battania
```

**Output:**
```
Alliance formed between Empire and Battania.
```

Using partial names:
```bash
gm.kingdom.declare_alliance vland aser
```

## Related Commands

- [gm.kingdom.call_ally_to_war](API-Kingdom-call_ally_to_war) - Call allied kingdom to join a war
- [gm.kingdom.make_peace](API-Kingdom-make_peace) - Establish peace between kingdoms
- [gm.kingdom.declare_war](API-Kingdom-declare_war) - Declare war between kingdoms

**Last Updated:** 2025-12-23
