# gm.kingdom.get_tribute_info

**Endpoint:** `gm.kingdom.get_tribute_info`

## Syntax

```
gm.kingdom.get_tribute_info <kingdom>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `kingdom` | string | Yes | Kingdom identifier (StringId or partial name match) |

## Description

Retrieves information about all active tribute arrangements for the specified kingdom, including both tributes being paid by the kingdom and tributes being received by the kingdom. This command provides details about tribute amounts and involved parties.

NOTE: This is a query command that displays information but makes no changes to the game state. If the kingdom has no active tribute arrangements, the command will indicate this.

## Examples

```bash
gm.kingdom.get_tribute_info empire
```

**Output:**
```
Tribute Information for Empire:

Tributes Paid by Empire:
  - Paying 150 gold daily to Vlandia

Tributes Received by Empire:
  - Receiving 100 gold daily from Battania
  - Receiving 75 gold daily from Aserai

Total Daily Tribute: -150 paid, +175 received (Net: +25 gold/day)
```

Using partial name when no tributes exist:
```bash
gm.kingdom.get_tribute_info sturg
```

**Output:**
```
Tribute Information for Sturgia:

No active tribute arrangements.
```

## Related Commands

- [gm.kingdom.pay_tribute](API-Kingdom-pay_tribute) - Establish tribute payment between kingdoms
- [gm.query.kingdom_info](../Query/API-Query-Kingdom-kingdom_info) - Query general kingdom information
- [gm.kingdom.make_peace](API-Kingdom-make_peace) - Establish peace between kingdoms

**Last Updated:** 2025-12-23
