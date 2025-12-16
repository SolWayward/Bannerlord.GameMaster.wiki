# transfer

**Endpoint:** `gm.item.transfer`

## Syntax

```
gm.item.transfer <item_query> <count> <from_hero> <to_hero>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `item_query` | string | Yes | Item identifier (StringId or partial name match) |
| `count` | integer | Yes | Number of items to transfer (range: 1-10000) |
| `from_hero` | string | Yes | Source hero identifier |
| `to_hero` | string | Yes | Destination hero identifier |

## Examples

```bash
gm.item.transfer imperial_sword 5 lord_1_1 player
```

**Output:**
```
Transferred 5x Imperial Sword from Lord Aeril to Player.
```

```bash
gm.item.transfer bow 1 player lord_2_1
```

## Notes

NOTE: Both heroes must belong to parties.

NOTE: Returns an error if the source party doesn't have enough items.

TIP: Use for redistributing equipment between party members or allied forces.

## Related Commands

- [`gm.item.add`](API-Item-add) - Add items to inventory
- [`gm.item.remove`](API-Item-remove) - Remove items from inventory

**Last Updated:** 2025-12-16