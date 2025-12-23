# gm.kingdom.call_ally_to_war

**Endpoint:** `gm.kingdom.call_ally_to_war`

## Syntax

```
gm.kingdom.call_ally_to_war <calling_kingdom> <ally_kingdom> <target_kingdom>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `calling_kingdom` | string | Yes | Kingdom calling for assistance (StringId or partial name match) |
| `ally_kingdom` | string | Yes | Allied kingdom being called to war (StringId or partial name match) |
| `target_kingdom` | string | Yes | Enemy kingdom to declare war against (StringId or partial name match) |

## Description

Calls an allied kingdom to join a war against a target kingdom. The calling kingdom must already be at war with the target kingdom, and must have an active alliance with the ally kingdom. This causes the ally kingdom to declare war on the target kingdom.

NOTE: The calling kingdom must be at war with the target kingdom. An active alliance must exist between the calling kingdom and the ally kingdom. The ally kingdom cannot already be at war with the target kingdom.

## Examples

```bash
gm.kingdom.call_ally_to_war empire vlandia battania
```

**Output:**
```
Vlandia has joined Empire's war against Battania.
```

Using partial names:
```bash
gm.kingdom.call_ally_to_war emp vland batt
```

## Related Commands

- [gm.kingdom.declare_alliance](API-Kingdom-declare_alliance) - Form alliance between kingdoms
- [gm.kingdom.declare_war](API-Kingdom-declare_war) - Declare war between kingdoms
- [gm.kingdom.make_peace](API-Kingdom-make_peace) - Establish peace between kingdoms

**Last Updated:** 2025-12-23
