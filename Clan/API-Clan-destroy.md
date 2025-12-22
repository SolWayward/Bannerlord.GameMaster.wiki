# gm.clan.destroy

**Endpoint:** `gm.clan.destroy`

## Syntax

```
gm.clan.destroy <clan>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | Yes | Clan identifier to destroy (StringId or partial name match) |

## Description

Permanently destroys and eliminates a clan from the game. All clan properties and fiefs are lost. The clan will be marked as eliminated, all fiefs will be transferred, and clan members will lose their affiliation.

WARNING: This action is permanent and cannot be undone. The player's clan cannot be destroyed.

## Example

```bash
gm.clan.destroy rebel_clan_1
```

**Output:**
```
{Clan Name} has been destroyed/eliminated.
```

## Notes

WARNING: Use with extreme caution. This permanently removes the clan from the game world. Consider backing up your save before using this command.

NOTE: All clan commands require you to be in campaign mode. Many operations permanently modify clan state.

## Related Commands

- [API-Clan-Overview](API-Clan-Overview) - Clan management overview
- [API-Clan-add_hero](API-Clan-add_hero) - Add hero to clan
- [API-Clan-set_leader](API-Clan-set_leader) - Change clan leadership

**Last Updated:** 2025-12-16