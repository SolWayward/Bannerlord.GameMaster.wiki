# gm.settlement.upgrade_buildings

**Endpoint:** `gm.settlement.upgrade_buildings`

## Syntax

```
gm.settlement.upgrade_buildings <settlement> <level>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) |
| `level` | integer | Yes | Target building level (0-3) |

## Description

Upgrades all buildings in a city or castle to the specified level. This command instantly sets all buildings to the target level, bypassing the normal construction time and cost requirements. Buildings that are already at or above the target level are skipped.

This command is useful for quickly developing settlements for testing purposes, creating balanced scenarios, or accelerating gameplay. Each building level provides incremental benefits to settlement prosperity, production, and capabilities.

**IMPORTANT WARNING:** Setting building level to 4 or higher will crash the game. The maximum safe level is 3.

NOTE: Only cities and castles have buildings. Villages and hideouts do not support this command.

## Example

### Upgrading All Buildings to Level 3

```bash
gm.settlement.upgrade_buildings pen 3
```

**Output:**
```
Settlement '{Settlement Name}' (ID: {settlement_id}): upgraded {count} building(s) to level 3, {skipped} already at or above target level.
```

### Upgrading Buildings to Level 2

```bash
gm.settlement.upgrade_buildings vostrum 2
```

**Output:**
```
Settlement 'Vostrum' (ID: town_V3): upgraded 12 building(s) to level 2, 3 already at or above target level.
```

## Usage Tips

**Maximum Safe Level:** Always use level 0-3. Level 4+ will crash the game:
```bash
gm.settlement.upgrade_buildings pen 3  // SAFE
gm.settlement.upgrade_buildings pen 4  // DANGER: Will crash!
```

**Development Strategy:** Upgrade in stages for balanced development:
```bash
gm.settlement.upgrade_buildings pen 1
gm.settlement.upgrade_buildings pen 2
gm.settlement.upgrade_buildings pen 3
```

**Testing Scenarios:** Quickly prepare settlements for testing:
```bash
gm.settlement.upgrade_buildings test_city 3
gm.settlement.give_gold test_city 100000
gm.settlement.set_prosperity test_city 15000
```

**Selective Upgrades:** Buildings already at target level are automatically skipped, so you can safely run the command multiple times without issues.

**Settlement Type Requirements:**
- Cities: Supported
- Castles: Supported
- Villages: Not supported (no buildings)
- Hideouts: Not supported (no buildings)

## Building Level Benefits

Each building level provides cumulative benefits:

**Level 0:** Base functionality
**Level 1:** Initial improvements (10-20% bonus)
**Level 2:** Moderate improvements (20-40% bonus)
**Level 3:** Maximum improvements (40-60% bonus)

Buildings affect various settlement aspects:
- Prosperity generation
- Production efficiency
- Garrison training
- Recruitment options
- Tax income
- Cultural development

## Related Commands

- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands
- [gm.settlement.set_prosperity](API-Settlement-set_prosperity) - Set prosperity level
- [gm.settlement.give_gold](API-Settlement-give_gold) - Add gold for construction
- [gm.settlement.add_construction](API-Settlement-add_construction) - Add construction points
- [gm.query.settlement](API-Query-Settlement) - Find settlements by name

## Warning

**CRITICAL WARNING:** Do not set building level above 3. The game only supports building levels 0-3. Setting level to 4 or higher will cause an immediate crash. The command validates input and will reject levels outside the 0-3 range, but always double-check your command before executing.

**Last Updated:** 2025-12-17