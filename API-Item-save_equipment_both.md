# save_equipment_both

**Endpoint:** `gm.item.save_equipment_both`

## Syntax

```
gm.item.save_equipment_both <hero_query> <filename>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |
| `filename` | string | Yes | Base name for the equipment files (without extension) |

## Examples

```bash
gm.item.save_equipment_both player complete_setup
```

**Output:**
```
Saved Player's battle equipment to Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\complete_setup.json
Saved Player's civilian equipment to Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\civilian\complete_setup.json
```

```bash
gm.item.save_equipment_both lord_1_1 lord_template
```

## File Locations

**Battle Equipment:**
```
Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\{filename}.json
```

**Civilian Equipment:**
```
Documents\Mount and Blade II Bannerlord\Configs\GameMaster\HeroSets\civilian\{filename}.json
```

## Notes

NOTE: Saves both battle and civilian equipment to separate JSON files with a single command.

NOTE: This is the most convenient way to backup a hero's complete equipment set.

TIP: Use with [`gm.item.load_equipment_both`](API-Item-load_equipment_both) for complete equipment management.

## Related Commands

- [`gm.item.load_equipment_both`](API-Item-load_equipment_both) - Load both equipment sets
- [`gm.item.save_equipment`](API-Item-save_equipment) - Save battle equipment only

**Last Updated:** 2025-12-16