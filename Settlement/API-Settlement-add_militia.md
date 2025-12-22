# gm.settlement.add_militia

**Endpoint:** `gm.settlement.add_militia`

## Syntax

```
gm.settlement.add_militia <settlement> <amount>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) |
| `amount` | integer | Yes | Militia count to add (range: 0-1000) |

## Description

Adds militia troops to a city or castle. Militia provide passive defense and automatically reinforce garrisons during sieges. Unlike regular garrison troops, militia are local defense forces that regenerate over time based on settlement properties. This command allows you to instantly boost militia strength for defensive scenarios or testing.

NOTE: This command uses reflection to modify the private `_militia` field due to read-only property restrictions in the Bannerlord API. Only works for cities and castles.

## Example

```bash
gm.settlement.add_militia pen 200
```

**Output:**
```
Added 200 militia to {Settlement Name}.
Previous militia: {old_value}, New militia: {new_value}
```

## Militia Strategy

**Typical Values:**
- **50-100** - Small militia boost, basic defense
- **100-200** - Moderate militia strength, decent defense
- **200-500** - Strong militia presence, significant defense
- **500-1000** - Maximum militia, fortress-level defense

**Militia Benefits:**
- Automatic garrison reinforcement during sieges
- No wage costs (unlike regular troops)
- Regenerates naturally over time
- Scales with settlement hearths/prosperity
- Provides passive defense against raids

## Usage Scenarios

**Defensive Preparation:**
```bash
gm.settlement.add_militia border_castle 300
gm.settlement.set_loyalty border_castle 100
gm.settlement.give_food border_castle 2000
```

**Balance Multiple Settlements:**
```bash
gm.settlement.add_militia pen 150
gm.settlement.add_militia pravend 200
gm.settlement.add_militia vostrum 175
```

**Maximum Defense:**
```bash
gm.settlement.add_militia fortress 500
gm.settlement.fill_garrison fortress
gm.settlement.set_security fortress 100
```

## Related Commands

- [API-Settlement-fill_garrison](API-Settlement-fill_garrison) - Fill garrison with regular troops
- [API-Settlement-set_loyalty](API-Settlement-set_loyalty) - Affects militia morale
- [API-Settlement-set_security](API-Settlement-set_security) - Affects militia effectiveness
- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands

**Last Updated:** 2025-12-17