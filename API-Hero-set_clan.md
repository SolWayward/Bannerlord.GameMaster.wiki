# Hero set_clan

**Endpoint:** `gm.hero.set_clan`

## Syntax

```
gm.hero.set_clan <hero> <clan>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero` | string | Yes | Hero identifier (StringId or partial name match) |
| `clan` | string | Yes | Target clan identifier (StringId or partial name match) |

## Example

```bash
gm.hero.set_clan lord_1_1 clan_empire_south_1
```

**Output:**
```
{Hero Name} (ID: lord_1_1) transferred from '{Previous Clan}' to '{New Clan}'.
```

Transfer using partial names:
```bash
gm.hero.set_clan aserai empire
```

## Related Commands

- [API-Hero-remove_clan](API-Hero-remove_clan) - Remove hero from clan
- [API-Hero-Overview](API-Hero-Overview) - Hero command overview

**Last Updated:** 2025-12-16