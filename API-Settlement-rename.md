# gm.settlement.rename

**Endpoint:** `gm.settlement.rename`

## Syntax

```
gm.settlement.rename <settlement> <new_name>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) |
| `new_name` | string | Yes | The new display name for the settlement |

## Description

Changes the display name of any settlement type including cities, castles, villages, and hideouts. This command allows you to customize settlement names for role-playing scenarios, localization, or personal preference. The name change is cosmetic and does not affect settlement functionality or game mechanics.

NOTE: This command uses reflection to modify the private `_name` field due to read-only property restrictions in the Bannerlord API.

## Example

```bash
gm.settlement.rename pen NewPenraic
```

**Output:**
```
Renamed settlement from '{Old Name}' to 'NewPenraic'.
```

## Usage Tips

**Multi-word Names:** Use quotes for names with spaces:
```bash
gm.settlement.rename pen "New Penraic City"
```

**Settlement Types:** Works for all types:
- Cities: `gm.settlement.rename vostrum "Imperial Capital"`
- Castles: `gm.settlement.rename castle_b1 "Northern Fortress"`
- Villages: `gm.settlement.rename car_pherpi "Green Valley"`
- Hideouts: `gm.settlement.rename hideout_1 "Bandit's Den"`

## Related Commands

- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands
- [gm.query.settlement](API-Query-Settlement) - Find settlements by name

**Last Updated:** 2025-12-17