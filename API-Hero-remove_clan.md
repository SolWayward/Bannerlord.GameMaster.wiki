# Hero remove_clan

**Endpoint:** `gm.hero.remove_clan`

## Syntax

```
gm.hero.remove_clan <hero>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero` | string | Yes | Hero identifier (StringId or partial name match) |

## Example

```bash
gm.hero.remove_clan lord_1_1
```

**Output:**
```
{Hero Name} (ID: lord_1_1) removed from clan '{Clan Name}'.
```

NOTE: Hero must currently be a member of a clan. Returns an error if the hero has no clan.

## Related Commands

- [API-Hero-set_clan](API-Hero-set_clan) - Transfer hero to clan
- [API-Hero-Overview](API-Hero-Overview) - Hero command overview

**Last Updated:** 2025-12-16