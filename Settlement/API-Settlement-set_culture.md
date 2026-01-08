# gm.settlement.set_culture

**Endpoint:** `gm.settlement.set_culture`

## Syntax

```
gm.settlement.set_culture <settlement> <culture> [update_bound_villages]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) |
| `culture` | string | Yes | Culture identifier or partial name (empire, sturgia, aserai, vlandia, battania, khuzait) |
| `update_bound_villages` | boolean | No | When true AND settlement is a town, also updates all bound villages to the new culture (default: false) |

## Description

Changes the culture of a settlement, which affects available troops, architecture style, and settlement character. This command allows you to convert settlements to different cultural identities for role-playing scenarios, custom campaign design, or testing purposes.

Changing a settlement's culture affects:
- Available troop types for recruitment
- Architecture and visual appearance
- Settlement character and atmosphere
- Cultural bonuses and penalties
- All notables in the settlement are automatically updated to provide troops of the correct culture

**Save Persistence:** Culture changes persist through save/load cycles via the SettlementCultureBehavior system. This behavior tracks culture changes and ensures they are maintained across game sessions.

## Examples

### Changing Settlement to Empire Culture

```bash
gm.settlement.set_culture pen empire
```

**Output:**
```
Settlement 'Penraic' (ID: town_EN1) culture changed from 'Vlandia' to 'Empire'.
This change persists through save/load automatically.
```

### Changing Castle Culture

```bash
gm.settlement.set_culture zeonica vlandia
```

**Output:**
```
Settlement 'Zeonica' (ID: castle_EN2) culture changed from 'Battania' to 'Vlandia'.
This change persists through save/load automatically.
```

### Changing Town Culture with Bound Villages

```bash
gm.settlement.set_culture pen empire true
```

**Output:**
```
Settlement 'Penraic' (ID: town_EN1) culture changed from 'Vlandia' to 'Empire'.
All 3 bound villages updated to Empire culture.
This change persists through save/load automatically.
```

## Valid Cultures

The following cultures are available in Bannerlord:

| Culture | StringId | Description |
|---------|----------|-------------|
| Empire | `empire` | Southern, Northern, and Western Empire factions |
| Sturgia | `sturgia` | Northern kingdom inspired by Slavic cultures |
| Aserai | `aserai` | Desert kingdom inspired by Arab cultures |
| Vlandia | `vlandia` | Western kingdom inspired by Norman/Frankish cultures |
| Battania | `battania` | Forest kingdom inspired by Celtic cultures |
| Khuzait | `khuzait` | Steppe kingdom inspired by Mongol/Turkic cultures |

## Usage Tips

**Culture Identifiers:** You can use partial names:
```bash
gm.settlement.set_culture pen emp      # Empire
gm.settlement.set_culture pen vlad     # Vlandia
gm.settlement.set_culture pen batt     # Battania
```

**Convert Regions:** Change multiple settlements for regional conversion:
```bash
gm.settlement.set_culture vostrum empire
gm.settlement.set_culture pravend empire
gm.settlement.set_culture car_pherpi empire
```

**Visual Updates:** Architecture changes may not be immediately visible and typically require:
- Zone transitions (leaving and returning to the settlement)
- Save and load cycle
- Settlement events or upgrades

**Troop Recruitment:** After changing culture, the settlement will recruit troops from the new culture's troop tree.

## Related Commands

- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands
- [gm.settlement.rename](API-Settlement-rename) - Rename settlement
- [gm.query.settlement](API-Query-Settlement) - Find settlements by culture
- [gm.settlement.set_owner_clan](set_owner_clan) - Change ownership

## Notes

**Cultural Identity:** Culture is a fundamental property of settlements in Bannerlord. Changing culture affects gameplay mechanics but doesn't automatically transfer ownership or political affiliation.

**Architecture:** While culture determines the architectural style, existing buildings may not immediately change appearance. New construction and upgrades will use the new culture's style.

**Persistence:** This command modifies the settlement's Culture property, which is automatically saved by the game engine. No special save handling is required.

**Last Updated:** 2025-12-18
