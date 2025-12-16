# gm.kingdom.destroy

**Endpoint:** `gm.kingdom.destroy`

## Syntax

```
gm.kingdom.destroy <kingdom>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `kingdom` | string | Yes | Kingdom identifier to destroy (StringId or partial name match) |

## Description

Permanently destroys and eliminates a kingdom from the game. All settlements are transferred and member clans become independent.

WARNING: This action is permanent and cannot be undone. The kingdom will be marked as eliminated, all settlements will be transferred to other kingdoms, member clans become independent, and all diplomatic relations are ended. The player's kingdom cannot be destroyed.

## Example

```bash
gm.kingdom.destroy battania
```

**Output:**
```
Kingdom Name has been destroyed/eliminated.
```

## Related Commands

- [gm.kingdom.declare_war](API-Kingdom-declare_war) - Declare war between kingdoms
- [gm.kingdom.remove_clan](API-Kingdom-remove_clan) - Remove clan from kingdom
- [gm.clan.destroy](API-Clan-destroy) - Destroy clan

**Last Updated:** 2025-12-16