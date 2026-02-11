# gm.kingdom.add_clan

**Endpoint:** `gm.kingdom.add_clan`

## Syntax

```
gm.kingdom.add_clan <clan> <kingdom> [asMercenary]
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | Yes | Clan identifier (StringId or partial name match) |
| `kingdom` | string | Yes | Target kingdom identifier (StringId or partial name match) |
| `asMercenary` | boolean | No | If true, clan joins as mercenary instead of vassal (default: false). Can use `asMercenary:true` or `mercenary:true` |

## Description

Adds a clan to a kingdom, making them either a vassal or mercenary. If the clan is already part of another kingdom, they will automatically leave that kingdom first.

When `asMercenary` is set to `true`, the clan joins as a mercenary faction with temporary allegiance. Otherwise, they join as a permanent vassal (default behavior).

NOTE: If the clan is already part of the target kingdom, the command will return an error. A clan automatically leaves their previous kingdom when joining a new one.

## Examples

Add a clan as a vassal (default):
```bash
gm.kingdom.add_clan clan_battania_1 empire_s
```

**Output:**
```
Clan Battania joined Empire as vassal from Previous Kingdom.
```

Add a clan as a mercenary:
```bash
gm.kingdom.add_clan clan_battania_1 empire_s asMercenary:true
```

**Output:**
```
Clan Battania joined Empire as mercenary from No Kingdom.
```

Using the shorter alias for mercenary:
```bash
gm.kingdom.add_clan aserai_clan vlandia mercenary:true
```

Transfer clan between kingdoms as vassal:
```bash
gm.kingdom.add_clan aserai_clan vlandia
```

## Related Commands

- [gm.kingdom.remove_clan](remove_clan) - Remove clan from kingdom
- [gm.kingdom.set_ruler](set_ruler) - Change kingdom ruler
- [gm.clan.create](API-Clan-create) - Create new clan

**Last Updated:** 2026-02-10

**BLGM Version:** 1.3.14.3
**Bannerlord Version:** e1.3.1