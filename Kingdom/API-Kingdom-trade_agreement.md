# gm.kingdom.trade_agreement

**Endpoint:** `gm.kingdom.trade_agreement`

## Syntax

```
gm.kingdom.trade_agreement <kingdom1> <kingdom2>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `kingdom1` | string | Yes | First kingdom identifier (StringId or partial name match) |
| `kingdom2` | string | Yes | Second kingdom identifier (StringId or partial name match) |

## Description

Establishes a trade agreement between two kingdoms, improving economic relations and enabling enhanced trade benefits. Trade agreements can improve relations and provide economic bonuses for both kingdoms.

NOTE: A kingdom cannot form a trade agreement with itself. If the kingdoms are at war, the command will return an error. Trade agreements function best between kingdoms at peace or with existing positive relations.

## Examples

```bash
gm.kingdom.trade_agreement empire vlandia
```

**Output:**
```
Trade agreement established between Empire and Vlandia.
```

Using partial names:
```bash
gm.kingdom.trade_agreement batt aser
```

## Related Commands

- [gm.kingdom.declare_alliance](API-Kingdom-declare_alliance) - Form alliance between kingdoms
- [gm.kingdom.make_peace](API-Kingdom-make_peace) - Establish peace between kingdoms
- [gm.kingdom.pay_tribute](API-Kingdom-pay_tribute) - Establish tribute payment between kingdoms

**Last Updated:** 2025-12-23
