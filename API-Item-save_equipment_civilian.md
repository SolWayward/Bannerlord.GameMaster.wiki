# save_equipment_civilian

**Endpoint:** `gm.item.save_equipment_civilian`

## Syntax

```
gm.item.save_equipment_civilian <hero_query> <filename>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |
| `filename` | string | Yes | Name for the equipment file (without extension) |

## Examples

```bash
gm.item.save_equipment_civilian player town_clothes
```

**Output:**
```
Saved Player's civilian equipment to Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\civilian\town_clothes.json
```

```bash
gm.item.save_equipment_civilian lord_1_1 fancy_outfit
```

## File Location

**Civilian Equipment:**
```
Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\civilian\{filename}.json
```

## Notes

NOTE: Saves only the hero's civilian equipment to a JSON file, including all item modifiers.

NOTE: The `.json` extension is automatically added if not provided.

NOTE: The civilian subdirectory is automatically created if it doesn't exist.

TIP: Civilian equipment is used for town/non-combat situations.

## Related Commands

- [`gm.item.load_equipment_civilian`](API-Item-load_equipment_civilian) - Load civilian equipment from file
- [`gm.item.save_equipment_both`](API-Item-save_equipment_both) - Save both equipment sets

**Last Updated:** 2025-12-16