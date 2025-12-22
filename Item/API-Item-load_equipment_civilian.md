# load_equipment_civilian

**Endpoint:** `gm.item.load_equipment_civilian`

## Syntax

```
gm.item.load_equipment_civilian <hero_query> <filename>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |
| `filename` | string | Yes | Name of the equipment file (without extension) |

## Examples

```bash
gm.item.load_equipment_civilian player town_clothes
```

**Output:**
```
Loaded civilian equipment for Player from Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\civilian\town_clothes.json. Equipped 3 items.
```

```bash
gm.item.load_equipment_civilian companion fancy_outfit
```

## File Location

**Civilian Equipment:**
```
Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\civilian\{filename}.json
```

## Notes

NOTE: Loads only the hero's civilian equipment from a previously saved JSON file.

NOTE: Missing items from the saved file are skipped during load with notification.

TIP: Civilian equipment is used for town/non-combat situations and typically consists of lighter clothing.

## Related Commands

- [`gm.item.save_equipment_civilian`](API-Item-save_equipment_civilian) - Save civilian equipment to file
- [`gm.item.load_equipment_both`](API-Item-load_equipment_both) - Load both equipment sets

**Last Updated:** 2025-12-16