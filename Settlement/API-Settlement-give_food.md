# gm.settlement.give_food

**Endpoint:** `gm.settlement.give_food`

## Syntax

```
gm.settlement.give_food <settlement> <amount>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) |
| `amount` | integer | Yes | Food amount to add or subtract (-100000 to 100000) |

## Description

Adds or removes food from a settlement's food stock. Food is essential for population growth, garrison upkeep, and siege resistance. Positive values add food, negative values remove food. All settlement types can store food, including cities, castles, and villages.

## Example

Add food:
```bash
gm.settlement.give_food pen 1000
```

Remove food:
```bash
gm.settlement.give_food pen -500
```

**Output:**
```
Added {amount} food to {Settlement Name}.
Previous food: {old_value}, New food: {new_value}
```

## Food Management

**Adding Food (+):**
- Increases siege resistance
- Supports larger garrisons
- Enables population growth
- Prevents starvation events

**Removing Food (-):**
- Simulates siege conditions
- Tests starvation mechanics
- Reduces garrison efficiency
- Can trigger population decline

## Usage Scenarios

**Siege Preparation:**
```bash
gm.settlement.give_food target_city 5000
gm.settlement.fill_garrison target_city
```

**Siege Simulation:**
```bash
gm.settlement.give_food besieged_city -2000
```

**Economic Balance:**
```bash
gm.settlement.give_food poor_village 500
gm.settlement.give_food rich_city 2000
```

## Related Commands

- [API-Settlement-give_gold](API-Settlement-give_gold) - Add/remove settlement gold
- [API-Settlement-fill_garrison](API-Settlement-fill_garrison) - Fill garrison (requires food)
- [API-Settlement-set_prosperity](API-Settlement-set_prosperity) - Affects food production
- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands

**Last Updated:** 2025-12-17