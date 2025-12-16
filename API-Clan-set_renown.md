# gm.clan.set_renown

**Endpoint:** `gm.clan.set_renown`

## Syntax

```
gm.clan.set_renown <clan> <amount>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | Yes | Clan identifier (StringId or partial name match) |
| `amount` | float | Yes | New renown value (minimum: 0) |

## Description

Sets the clan's renown to a specific value. Renown affects clan tier and reputation, determining party size limits, companion capacity, and overall influence in the game world.

## Example

```bash
gm.clan.set_renown empire_south 500
```

**Output:**
```
{Clan Name}'s renown changed from {old_renown} to 500.
```

## Related Commands

- [API-Clan-add_renown](API-Clan-add_renown) - Add or subtract renown
- [API-Clan-set_tier](API-Clan-set_tier) - Set clan tier (affects renown)
- [API-Clan-Overview](API-Clan-Overview) - Clan management overview

**Last Updated:** 2025-12-16