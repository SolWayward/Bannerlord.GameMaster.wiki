# Hero heal

**Endpoint:** `gm.hero.heal`

## Syntax

```
gm.hero.heal <hero>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero` | string | Yes | Hero identifier (StringId or partial name match) |

## Example

```bash
gm.hero.heal lord_1_1
```

**Output:**
```
{Hero Name} has been healed to full health ({current_hp}/{max_hp}).
```

NOTE: Cannot heal dead heroes. Hero must be alive to use this command.

## Related Commands

- [API-Hero-set_age](API-Hero-set_age) - Set hero age
- [API-Hero-kill](API-Hero-kill) - Kill a hero
- [API-Hero-Overview](API-Hero-Overview) - Hero command overview

**Last Updated:** 2025-12-16