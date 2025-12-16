# Hero kill

**Endpoint:** `gm.hero.kill`

## Syntax

```
gm.hero.kill <hero> [show_death_log]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero` | string | Yes | Hero identifier (StringId or partial name match) |
| `show_death_log` | boolean | No | If true, displays the death log in-game (default: false) |

## Example

```bash
gm.hero.kill lord_1_1
```

**Output:**
```
{Hero Name} (ID: lord_1_1) has been killed.
```

Kill a hero and show death log:
```bash
gm.hero.kill lord_1_1 true
```

WARNING: This action is permanent and cannot be undone. The hero will be marked as dead and removed from active gameplay. Consider backing up your save before using this command.

## Related Commands

- [API-Hero-imprison](API-Hero-imprison) - Imprison a hero
- [API-Hero-release](API-Hero-release) - Release from prison
- [API-Hero-Overview](API-Hero-Overview) - Hero command overview

**Last Updated:** 2025-12-16