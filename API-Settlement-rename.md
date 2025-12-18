# gm.settlement.rename

**Endpoint:** `gm.settlement.rename`

## Syntax

```
gm.settlement.rename <settlement> <new_name>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `settlement` | string | Yes | Settlement identifier (StringId or partial name match) |
| `new_name` | string | Yes | The new display name for the settlement. Use single quotes for multi-word names |

## Description

Changes the display name of any settlement type including cities, castles, villages, and hideouts. This command allows you to customize settlement names for role-playing scenarios, localization, or personal preference. The name change is cosmetic and does not affect settlement functionality or game mechanics.

**Save Persistence:** Settlement names are saved with your game and persist through save/load cycles. The new name will remain even after loading a saved game.

**Display Updates:** The map label may take a moment to update after renaming. If the name doesn't update immediately, you can force an update by visiting the settlement and entering the trade menu, or by saving and loading the game.

## Example

```bash
gm.settlement.rename pen NewPenraic
```

**Output:**
```
Renamed settlement from '{Old Name}' to 'NewPenraic'.
```

## Usage Tips

**Multi-word Names:** Use SINGLE QUOTES for names with spaces (double quotes don't work in TaleWorlds console):
```bash
gm.settlement.rename pen 'New Penraic City'
gm.settlement.rename vostrum 'Imperial Capital'
```

**Settlement Types:** Works for all types:
- Cities: `gm.settlement.rename vostrum 'Imperial Capital'`
- Castles: `gm.settlement.rename castle_b1 'Northern Fortress'`
- Villages: `gm.settlement.rename car_pherpi 'Green Valley'`
- Hideouts: `gm.settlement.rename hideout_1 "Bandit's Den"`

**Delayed Name Display:**
The settlement name on the map label may not update immediately. To force the name to display correctly:
1. Visit the settlement
2. Enter the trade menu
3. Alternatively, save and reload your game

**Name Persistence:**
All renamed settlements are tracked and saved with your game. The names will persist through:
- Save/load cycles
- Game restarts
- Campaign progression

To reset a settlement to its original name, use [`gm.settlement.reset_name`](API-Settlement-reset_name).

## Related Commands

- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands
- [gm.settlement.reset_name](API-Settlement-reset_name) - Reset to original name
- [gm.settlement.reset_all_names](API-Settlement-reset_names) - Reset all settlements
- [gm.query.settlement](API-Query-Settlement) - Find settlements by name

**Last Updated:** 2025-12-18