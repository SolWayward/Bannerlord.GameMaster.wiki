# remove_equipped_modifier

**Endpoint:** `gm.item.remove_equipped_modifier`

## Syntax

```
gm.item.remove_equipped_modifier <hero_query>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero_query` | string | Yes | Hero identifier (StringId or partial name match) |

## Examples

```bash
gm.item.remove_equipped_modifier player
```

**Output:**
```
Removed all quality modifiers from Player's equipped items.
```

```bash
gm.item.remove_equipped_modifier lord_1_1
```

## Notes

NOTE: Removes all quality modifiers from equipped items in both battle and civilian equipment, reverting them to base quality.

TIP: Use this before applying a new modifier with [`gm.item.set_equipped_modifier`](API-Item-set_equipped_modifier).

## Related Commands

- [`gm.item.set_equipped_modifier`](API-Item-set_equipped_modifier) - Apply modifiers to equipped items
- [`gm.item.list_equipped`](API-Item-list_equipped) - View equipped items

**Last Updated:** 2025-12-16