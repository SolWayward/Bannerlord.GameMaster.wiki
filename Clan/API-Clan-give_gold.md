# gm.clan.give_gold

**Endpoint:** `gm.clan.give_gold`

## Syntax

```
gm.clan.give_gold <clan> <hero> <amount>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | Yes | Clan identifier (StringId or partial name match) |
| `hero` | string | Yes | Clan member identifier (StringId or partial name match) |
| `amount` | integer | Yes | Gold amount to give to the hero |

## Description

Gives gold to a specific clan member rather than distributing to all members. This allows targeted gold distribution to individual clan members.

NOTE: Hero must be a member of the specified clan. Returns an error if the hero is not in the clan.

## Example

```bash
gm.clan.give_gold clan_empire_south_1 lord_1_1 10000
```

**Output:**
```
Added 10000 gold to {Hero Name} (member of {Clan Name}).
Hero gold: {previous_hero_gold} → {new_hero_gold}
Clan total gold: {previous_clan_gold} → {new_clan_gold}
```

## Related Commands

- [API-Clan-add_gold](API-Clan-add_gold) - Add gold distributed to all members
- [API-Clan-add_gold_leader](API-Clan-add_gold_leader) - Add gold to clan leader only
- [API-Clan-set_gold](API-Clan-set_gold) - Set total clan gold
- [API-Hero-add_gold](API-Hero-add_gold) - Add gold to individual hero

**Last Updated:** 2026-02-10

**BLGM Version:** 1.3.14.3
**Bannerlord Version:** e1.3.1