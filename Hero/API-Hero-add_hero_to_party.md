# Hero add_hero_to_party

**Endpoint:** `gm.hero.add_hero_to_party`

## Syntax

```
gm.hero.add_hero_to_party <hero> <partyLeader>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `hero` | string | Yes | Hero identifier (StringId or partial name match). The hero to add to the party. |
| `partyLeader` | string | Yes | Hero identifier (StringId or partial name match). Must be a party leader. Use 'player' for your party. |

## Description

Adds a hero as a companion to another hero's party. The hero will leave their current party if they are already in one. The hero's clan will be changed to match the party leader's clan.

## Restrictions

- The party leader must have an active party
- The party leader must be the actual leader of their party (not just a member)
- The hero cannot add themselves to their own party
- If the hero is currently leading their own party, the command will fail (party leaders cannot join other parties without disbanding first)

## Examples

Add a wanderer to the player's party:
```bash
gm.hero.add_hero_to_party wanderer_1 player
```

**Output:**
```
{Hero Name} has joined {Party Leader Name}'s party.
Previous party: {Previous Party Name}
New party: {New Party Name}
Clan updated to: {Clan Name}
```

Add a companion to another lord's party:
```bash
gm.hero.add_hero_to_party companion_1 derthert
```

## Related Commands

- [API-Hero-create_party](API-Hero-create_party) - Create a party for a hero
- [API-Hero-set_clan](API-Hero-set_clan) - Change hero's clan
- [API-Hero-Overview](API-Hero-Overview) - Hero command overview

**Last Updated:** 2025-12-23
