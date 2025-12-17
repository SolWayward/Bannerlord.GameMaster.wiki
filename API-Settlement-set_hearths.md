# gm.settlement.set_hearths

**Endpoint:** `gm.settlement.set_hearths`

## Syntax

```
gm.settlement.set_hearths <settlement> <value>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Village identifier (StringId or partial name match) |
| `value` | integer | Yes | Hearth value (range: 0-2000) |

## Description

Sets the hearth value for a village. Hearths represent village population and economic productivity, functioning as the village equivalent of prosperity. Higher hearth values increase tax income, militia production, and resource output from village production.

NOTE: This command only works for villages. Cities and castles use prosperity instead (see `gm.settlement.set_prosperity`).

## Example

```bash
gm.settlement.set_hearths car_pherpi 1500
```

**Output:**
```
Set hearths for {Village Name} to 1500.
Previous hearths: {old_value}
```

## Value Guidelines

- **0-500** - Small village, minimal production
- **500-1000** - Growing village, moderate output
- **1000-1500** - Established village, strong production
- **1500-2000** - Maximum population, peak productivity

## Related Commands

- [API-Settlement-set_prosperity](API-Settlement-set_prosperity) - Set city/castle prosperity
- [API-Settlement-give_food](API-Settlement-give_food) - Add food to village
- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands

**Last Updated:** 2025-12-17