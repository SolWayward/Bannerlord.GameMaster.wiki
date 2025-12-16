# Hero set_gold

**Endpoint:** `gm.hero.set_gold`

## Syntax

```
gm.hero.set_gold <hero> <amount>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero` | string | Yes | Hero identifier (StringId or partial name match) |
| `amount` | integer | Yes | New gold amount |

## Example

```bash
gm.hero.set_gold lord_1_1 10000
```

**Output:**
```
{Hero Name}'s gold changed from {old_gold} to 10000.
```

Set hero gold to zero:
```bash
gm.hero.set_gold merchant_1 0
```

## Related Commands

- [API-Hero-add_gold](API-Hero-add_gold) - Add or subtract gold
- [API-Hero-Overview](API-Hero-Overview) - Hero command overview

**Last Updated:** 2025-12-16