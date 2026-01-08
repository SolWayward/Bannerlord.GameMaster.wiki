[Back to Caravan Overview](API-Caravan-Overview.md) | [Home](Home.md)

# gm.caravan.force_destroy_disbanding_caravans

Destroys all caravans that are currently disbanding.

## Syntax
```
gm.caravan.force_destroy_disbanding_caravans confirm
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| confirm | string | Yes | Must be exactly "confirm" to execute the command (prevents accidental use) |

## Description

This command immediately destroys all caravans that are in the "disbanding" state. This is useful for cleaning up caravans that are stuck in the disbanding process.

The command requires explicit confirmation to prevent accidental execution. When run without the `confirm` parameter, it will display usage information.

After execution, the command displays:
- The number of caravans destroyed
- A summary of remaining caravan counts by owner type (player, notable, NPC lord)

## Examples

### Destroy All Disbanding Caravans
```
gm.caravan.force_destroy_disbanding_caravans confirm
```

## Notes

- This command only affects caravans currently in the "disbanding" state
- Caravans in normal operation are not affected
- A confirmation summary shows how many caravans were destroyed and what remains

## Version Information

**Added:** v1.3.13.3  
**Last Updated:** 2025-01-07  
**Status:** Stable

---

[Back to Caravan Overview](API-Caravan-Overview.md) | [Home](Home.md)
