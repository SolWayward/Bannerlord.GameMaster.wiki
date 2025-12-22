# gm.clan.add_gold_leader

**Endpoint:** `gm.clan.add_gold_leader`

## Syntax

```
gm.clan.add_gold_leader <clan> <amount>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | Yes | Clan identifier (StringId or partial name match) |
| `amount` | integer | Yes | Gold amount to add to clan leader |

## Description

Adds gold directly to the clan leader only, without distributing to other clan members. Use this when you want to give gold specifically to the clan's leader.

## Example

```bash
gm.clan.add_gold_leader empire_south 50000
```

**Output:**
```
Added 50000 gold to {Leader Name} (leader of {Clan Name}).
Leader gold: {previous_leader_gold} → {new_leader_gold}
Clan total gold: {previous_clan_gold} → {new_clan_gold}
```

## Related Commands

- [API-Clan-add_gold](API-Clan-add_gold) - Add gold distributed to all members
- [API-Clan-set_gold](API-Clan-set_gold) - Set total clan gold
- [API-Clan-give_gold](API-Clan-give_gold) - Give gold to specific clan member
- [API-Clan-set_leader](API-Clan-set_leader) - Change clan leadership

**Last Updated:** 2025-12-16