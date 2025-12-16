# Hero add_gold

**Endpoint:** `gm.hero.add_gold`

## Syntax

```
gm.hero.add_gold <hero> <amount>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero` | string | Yes | Hero identifier (StringId or partial name match) |
| `amount` | integer | Yes | Amount to add (positive) or subtract (negative) |

## Example

```bash
gm.hero.add_gold lord_1_1 5000
```

**Output:**
```
{Hero Name}'s gold changed from {old_gold} to {new_gold} (+5000).
```

Subtract 1,000 gold from hero:
```bash
gm.hero.add_gold merchant_1 -1000
```

## Related Commands

- [API-Hero-set_gold](API-Hero-set_gold) - Set gold to specific amount
- [API-Hero-Overview](API-Hero-Overview) - Hero command overview

**Last Updated:** 2025-12-16