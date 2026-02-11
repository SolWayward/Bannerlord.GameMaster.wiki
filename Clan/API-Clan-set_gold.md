# gm.clan.set_gold

**Endpoint:** `gm.clan.set_gold`

## Syntax

```
gm.clan.set_gold <clan> <amount>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan` | string | Yes | Clan identifier (StringId or partial name match) |
| `amount` | integer | Yes | Target total clan gold (minimum: 0) |

## Description

Sets the clan's total gold by first zeroing all member gold, then distributing the specified amount evenly among all living clan members.

## Example

```bash
gm.clan.set_gold clan_empire_south_1 100000
```

**Output:**
```
Set {Clan Name}'s gold to 100000 (distributed among {member_count} members).
Previous clan gold: {previous_gold}, New clan gold: {new_gold}.
```

Zero out clan gold:
```bash
gm.clan.set_gold rebel_clan 0
```

## Related Commands

- [API-Clan-add_gold](API-Clan-add_gold) - Add gold distributed to all members
- [API-Clan-add_gold_leader](API-Clan-add_gold_leader) - Add gold to clan leader only
- [API-Clan-give_gold](API-Clan-give_gold) - Give gold to specific clan member
- [API-Hero-set_gold](API-Hero-set_gold) - Set gold for individual hero

**Last Updated:** 2026-02-10

**BLGM Version:** 1.3.14.3
**Bannerlord Version:** e1.3.1