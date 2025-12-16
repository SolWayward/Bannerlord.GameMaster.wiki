# Hero release

**Endpoint:** `gm.hero.release`

## Syntax

```
gm.hero.release <hero>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero` | string | Yes | Imprisoned hero identifier (StringId or partial name match) |

## Example

```bash
gm.hero.release lord_1_1
```

**Output:**
```
{Hero Name} (ID: lord_1_1) has been released from captivity.
```

NOTE: Hero must currently be a prisoner. Returns an error if the hero is not imprisoned.

## Related Commands

- [API-Hero-imprison](API-Hero-imprison) - Imprison a hero
- [API-Hero-Overview](API-Hero-Overview) - Hero command overview

**Last Updated:** 2025-12-16