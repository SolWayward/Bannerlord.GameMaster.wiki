# add_mercenary

**Endpoint:** `gm.troops.add_mercenary`

## Syntax

```
gm.troops.add_mercenary <partyLeader> <count>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `partyLeader` | string | Yes | Query to find the party leader hero (e.g., "player", "derthert"). Also accepts alias: "leader" |
| `count` | integer | Yes | Number of mercenary troops to add (range: 1-10000) |

## Description

Adds random mercenary troops from the party leader's culture to their party. Mercenary troops are typically higher-tier units that are randomly selected from the culture's available mercenary pool.

## Requirements

- Hero must have a party
- Hero must be the party leader (not just a member)
- Troops added are random mercenaries from the hero's culture

## Examples

```bash
gm.troops.add_mercenary derthert 20
```

**Output:**
```
Added 20x random mercenary troops from Vlandia culture to Derthert's party.
Party: Derthert's Army (Total size: 170)
```

```bash
gm.troops.add_mercenary player 40
```

**Output:**
```
Added 40x random mercenary troops from Empire culture to Player's party.
Party: Player's Army (Total size: 240)
```

### Using Named Arguments

```bash
gm.troops.add_mercenary partyLeader:derthert count:20
gm.troops.add_mercenary leader:player count:40
```

## Notes

NOTE: Only works for party leaders. If the hero is not a party leader, the command will fail with an error message.

NOTE: Mercenary troops are randomly selected from the culture's mercenary troop pool, so the exact units may vary.

TIP: Mercenaries provide a good balance between cost and effectiveness, often including specialized units.

TIP: Use this command to add variety to your army composition with unique mercenary units.

WARNING: Party size limits still apply - command may fail if party is at maximum capacity.

## Related Commands

- [`gm.troops.add_basic`](API-Troop-add_basic) - Add basic tier troops
- [`gm.troops.add_elite`](API-Troop-add_elite) - Add elite tier troops
- [`gm.troops.add_mixed`](API-Troop-add_mixed) - Add mixed tier troops
- [`gm.troops.give_hero_troops`](API-Troop-give_hero_troops) - Add specific troop types

**Last Updated:** 2025-12-22
