# Hero start_conversation

**Endpoint:** `gm.hero.start_conversation`

## Syntax

```
gm.hero.start_conversation <otherHero>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `otherHero` | string | Yes | Hero identifier (StringId or partial name match). The hero the player will start a conversation with. Alias: `hero` |
| `leftSideHero` | string | No | Hero identifier (StringId or partial name match). Their party appears on the **left side** for troop transfer. Alias: `other`. If omitted, the left side is populated with all game troops (100 each) as a discard roster. |

## Description

Instantly starts a conversation between the player and the specified hero from anywhere.


## Examples

**Using Hero name**
```bash
gm.hero.start_conversation derthert
```

**Using Hero StringId:**
```bash
gm.hero.start_conversation lord_1_1
```

**Using hero name that has spaces with single quotes:**
```bash
gm.hero.start_conversation 'Ira of the Vaegir'
```

**Output:**
```
Conversation started between player and derthert
```

## Notes

- The `otherHero` must not be the player

## Related Commands

- [API-Hero-edit_party](API-Hero-edit_party) - Open custom party editor
- [API-Hero-create_party](API-Hero-create_party) - Create a party for a hero
- [API-Hero-add_hero_to_party](API-Hero-add_hero_to_party) - Add a hero to another's party
- [API-Hero-open_inventory](API-Hero-open_inventory) - Open native inventory screen for a hero
- [API-Hero-edit_appearance](API-Hero-edit_appearance) - Modify any hero's appearance
- [API-Hero-Overview](API-Hero-Overview) - Hero command overview

**Last Updated:** 2026-02-18
