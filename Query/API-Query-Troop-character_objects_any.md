# Query character_objects_any

**Endpoint:** `gm.query.character_objects_any`

## Syntax

```
gm.query.character_objects_any [search] [filters]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | No | Search term to match character names or IDs |
| `filters` | string | No | Filter criteria for character objects |

## Description

Searches for character objects (both heroes and troops) using OR logic. Returns matches if ANY specified criteria matches.

## Examples

Find character objects matching any keyword:
```bash
gm.query.character_objects_any imperial battanian
```

**Output:**
```
Found X character object(s) matching ANY of: search terms
[List of matching character objects]
```

## Logic

This command uses OR logic - matches if ANY criteria matches. Use [`gm.query.character_objects`](API-Query-Troop-character_objects) for AND logic.

## Related Commands

- [API-Query-Troop-character_objects](API-Query-Troop-character_objects) - Query with AND logic
- [API-Query-Troop-character_objects_info](API-Query-Troop-character_objects_info) - Get detailed character object info
- [API-Query-Troop-troop](API-Query-Troop-troop) - Query troops only
- [API-Query-Hero-hero](API-Query-Hero-hero) - Query heroes only
- [API-Query-Overview](API-Query-Overview) - Query command overview

**Last Updated:** 2025-12-23
