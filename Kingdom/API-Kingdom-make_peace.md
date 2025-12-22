# gm.kingdom.make_peace

**Endpoint:** `gm.kingdom.make_peace`

## Syntax

```
gm.kingdom.make_peace <kingdom1> <kingdom2>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `kingdom1` | string | Yes | First kingdom identifier (StringId or partial name match) |
| `kingdom2` | string | Yes | Second kingdom identifier (StringId or partial name match) |

## Description

Establishes peace between two kingdoms that are currently at war, ending hostilities.

NOTE: Kingdoms must currently be at war for this command to work. If they are not at war, the command will return an error. Peace enables trade and diplomatic interactions.

## Examples

```bash
gm.kingdom.make_peace empire battania
```

**Output:**
```
Peace established between Empire and Battania.
```

Using partial names:
```bash
gm.kingdom.make_peace vland aser
```

## Related Commands

- [gm.kingdom.declare_war](API-Kingdom-declare_war) - Declare war between kingdoms
- [gm.kingdom.add_clan](API-Kingdom-add_clan) - Add clan to kingdom

**Last Updated:** 2025-12-16