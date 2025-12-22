# Hero set_age

**Endpoint:** `gm.hero.set_age`

## Syntax

```
gm.hero.set_age <hero> <age>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero` | string | Yes | Hero identifier (StringId or partial name match) |
| `age` | float | Yes | New age value (range: 0-128) |

## Example

```bash
gm.hero.set_age lord_1_1 30
```

**Output:**
```
{Hero Name}'s age changed from {old_age} to 30.
```

Set hero age with decimal precision:
```bash
gm.hero.set_age wanderer_1 25.5
```

## Related Commands

- [API-Hero-heal](API-Hero-heal) - Heal hero to full health
- [API-Hero-Overview](API-Hero-Overview) - Hero command overview

**Last Updated:** 2025-12-16