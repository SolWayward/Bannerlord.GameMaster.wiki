# gm.settlement.give_gold

**Endpoint:** `gm.settlement.give_gold`

## Syntax

```
gm.settlement.give_gold <settlement> <amount>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) |
| `amount` | integer | Yes | Gold amount to add or subtract (any integer value) |

## Description

Adds or removes gold from a settlement's treasury. Treasury gold is used for garrison wages, construction projects, and settlement maintenance. Positive values add gold, negative values remove gold. Proper treasury management is essential for settlement economic health and military upkeep.

## Example

Add gold:
```bash
gm.settlement.give_gold pen 50000
```

Remove gold:
```bash
gm.settlement.give_gold pen -10000
```

**Output:**
```
Added {amount} gold to {Settlement Name}'s treasury.
Previous gold: {old_value}, New gold: {new_value}
```

## Gold Management

**Adding Gold (+):**
- Enables garrison wage payments
- Funds construction projects
- Improves settlement development
- Prevents economic collapse

**Removing Gold (-):**
- Simulates financial stress
- Tests economic mechanics
- Creates challenge scenarios
- Can cause garrison desertion if wages unpaid

## Usage Scenarios

**Economic Development:**
```bash
gm.settlement.give_gold developing_city 100000
gm.settlement.add_construction developing_city 5000
```

**Military Funding:**
```bash
gm.settlement.give_gold fortress 50000
gm.settlement.fill_garrison fortress
```

**Economic Crisis Simulation:**
```bash
gm.settlement.give_gold struggling_town -20000
```

**Multiple Settlements:**
```bash
gm.settlement.give_gold pen 30000
gm.settlement.give_gold pravend 40000
gm.settlement.give_gold vostrum 50000
```

## Related Commands

- [API-Settlement-give_food](API-Settlement-give_food) - Add/remove settlement food
- [API-Settlement-add_construction](API-Settlement-add_construction) - Add construction points (requires gold)
- [API-Settlement-fill_garrison](API-Settlement-fill_garrison) - Fill garrison (requires wage payments)
- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands

**Last Updated:** 2025-12-17