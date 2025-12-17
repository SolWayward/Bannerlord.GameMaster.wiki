# gm.settlement.add_construction

**Endpoint:** `gm.settlement.add_construction`

## Syntax

```
gm.settlement.add_construction <settlement> <amount>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) |
| `amount` | integer | Yes | Construction points to add (range: 0-100000) |

## Description

Adds construction points to a city or castle for building projects. Construction points determine how quickly building upgrades complete. Each building project requires a specific amount of construction progress, and this command allows you to instantly add progress or accelerate development for testing purposes.

NOTE: This command uses reflection to modify the private `_construction` field due to read-only property restrictions in the Bannerlord API.

## Example

```bash
gm.settlement.add_construction pen 5000
```

**Output:**
```
Added 5000 construction points to {Settlement Name}.
Previous construction: {old_value}, New construction: {new_value}
```

## Usage Tips

**Accelerate Development:** Add large amounts to instantly complete buildings:
```bash
gm.settlement.add_construction zeonica 10000
```

**Testing Buildings:** Use with sufficient treasury gold:
```bash
gm.settlement.give_gold test_city 100000
gm.settlement.add_construction test_city 5000
```

**Typical Values:**
- **500-1000** - Small progress boost
- **1000-5000** - Moderate acceleration
- **5000-10000** - Rapid development
- **10000+** - Instant completion of most projects

## Related Commands

- [API-Settlement-give_gold](API-Settlement-give_gold) - Add gold for construction costs
- [API-Settlement-set_prosperity](API-Settlement-set_prosperity) - Set prosperity
- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands

**Last Updated:** 2025-12-17