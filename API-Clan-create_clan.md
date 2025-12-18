# gm.clan.create_clan

**Endpoint:** `gm.clan.create_clan`

## Syntax

```
gm.clan.create_clan <clan_name> <leader_hero>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `clan_name` | string | Yes | Name for the new clan. Use single quotes for multi-word names |
| `leader_hero` | string | Yes | Hero identifier (StringId or partial name) to become the clan leader |

## Description

Creates a new clan with the specified name and assigns the specified hero as its leader. The hero will be transferred to the new clan (leaving their current clan if they belong to one). This command enables you to create custom clan structures and political organizations for role-playing or testing scenarios.

The newly created clan:
- Has the specified hero as its leader
- Starts at tier 0 with 0 renown
- Is not affiliated with any kingdom (independent)
- Can be managed with other clan commands
- Persists through save/load cycles

**IMPORTANT:** Use SINGLE QUOTES for multi-word clan names, as the TaleWorlds console removes double quotes from arguments.

## Example

### Creating a Clan with Simple Name

```bash
gm.clan.create_clan Highlanders derthert
```

**Output:**
```
Created clan named Highlanders lead by Derthert
```

### Creating a Clan with Multi-Word Name

```bash
gm.clan.create_clan 'The Highland Clan' derthert
```

**Output:**
```
Created clan named The Highland Clan lead by Derthert
```

### Creating a Clan for Player Companion

```bash
gm.clan.create_clan 'House Stark' companion_1
```

**Output:**
```
Created clan named House Stark lead by {Companion Name}
```

## Usage Tips

**Multi-word Names:** Always use SINGLE QUOTES for clan names with spaces:
```bash
gm.clan.create_clan 'The Iron Brotherhood' hero_id
gm.clan.create_clan 'Noble House of Vlandia' lord_v_1
```

**Hero Selection:** The leader can be any hero:
- Lords: `gm.clan.create_clan NewClan lord_1_1`
- Wanderers: `gm.clan.create_clan NewClan wanderer_empire_1`
- Companions: `gm.clan.create_clan NewClan companion_2`
- Player: `gm.clan.create_clan NewClan player`

**After Creation:** Customize the new clan with additional commands:
```bash
# Create the clan
gm.clan.create_clan 'House Redmont' lord_v_1

# Add gold to the clan
gm.clan.add_gold Redmont 50000

# Set renown and tier
gm.clan.set_renown Redmont 200
gm.clan.set_tier Redmont 3

# Add the clan to a kingdom
gm.kingdom.add_clan vlandia Redmont
```

**Finding Heroes:** Use query commands to find suitable heroes:
```bash
gm.query.hero --occupation wanderer
gm.query.hero --clan none
```

## Related Commands

- [API-Clan-Overview](API-Clan-Overview) - All clan commands
- [gm.clan.add_hero](API-Clan-add_hero) - Add heroes to clan
- [gm.clan.set_leader](API-Clan-set_leader) - Change clan leader
- [gm.clan.set_tier](API-Clan-set_tier) - Set clan tier
- [gm.clan.add_gold](API-Clan-add_gold) - Add gold to clan
- [gm.clan.set_renown](API-Clan-set_renown) - Set clan renown
- [gm.kingdom.add_clan](API-Kingdom-add_clan) - Add clan to kingdom
- [gm.query.hero](API-Query-Hero-hero) - Find heroes
- [gm.query.clan](API-Query-Clan-clan) - Find clans

## Notes

**Clan Creation:** The new clan is created with default properties and can be customized immediately after creation using other clan management commands.

**Hero Transfer:** If the specified hero already belongs to another clan, they will automatically leave that clan and join the new one as its leader.

**Kingdom Affiliation:** New clans start as independent (not part of any kingdom). Use [`gm.kingdom.add_clan`](API-Kingdom-add_clan) to add them to a kingdom.

**Last Updated:** 2025-12-18
