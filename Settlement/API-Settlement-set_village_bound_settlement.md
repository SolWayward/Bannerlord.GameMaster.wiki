# gm.settlement.set_village_bound_settlement

**Endpoint:** `gm.settlement.set_village_bound_settlement`

## Syntax

```
gm.settlement.set_village_bound_settlement <village> <settlement>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `village` | string | Yes | Village settlement identifier (StringId or partial name match). Must be a village (isVillage=true) |
| `settlement` | string | Yes | Town or castle settlement identifier (StringId or partial name match). Must be a fortification (town or castle) |

## Description

Changes which settlement (town or castle) a village is bound to. In Bannerlord, villages are administratively bound to nearby towns or castles, providing resources, militia recruits, and tax income to their bound settlement. This command allows you to reassign village bindings for strategic gameplay adjustments, territorial reorganization, or custom campaign scenarios.

When a village is bound to a settlement, it provides:
- **Tax Income** - Villages generate tax revenue for their bound settlement's owner
- **Militia Recruits** - Villagers can be recruited as militia from the bound settlement
- **Resources** - Villages produce goods that supply their bound settlement
- **Production** - Village hearths contribute to the economic output of the region

**Important Behavior:**
- **If binding to a town:** The village is also automatically trade-bound to the same town. Towns have markets, so the village will trade with the town directly.
- **If binding to a castle:** The village requires a separate trade-bound settlement (castles don't have markets). The command automatically attempts to find and set a suitable nearby town for trade binding using Bannerlord's native recommendation algorithm.

**Save Persistence:** Binding changes are automatically persisted through save/load cycles using reflection to modify the private Village.Bound property and native game synchronization.

## Examples

### Binding Village to Town

```bash
gm.settlement.set_village_bound_settlement village_e1 town_e1
```

**Output:**
```
Village 'Lageta Village' rebound from 'Lageta' to 'Epicrotea'

Villages bound to a town ignore their trade bound, only castle bound villages use trade bound settlement since castles have no trade market
Auto setting Tradebound to regular bound: Epicrotea
```

### Binding Village to Castle

```bash
gm.settlement.set_village_bound_settlement village_b1 castle_b2
```

**Output:**
```
Village 'Highland Village' rebound from 'Dunglanys' to 'Highland Castle'

Villages Bound to castles are required to be trade bound to a town
Auto setting tradebound town: Highland Village trade bound changed from 'Dunglanys' to 'Marunath'
```

### Using Named Arguments

```bash
gm.settlement.set_village_bound_settlement village:village_e1 settlement:town_e2
```

**Output:**
```
Village 'Lageta Village' rebound from 'Epicrotea' to 'Rhotae'

Villages bound to a town ignore their trade bound, only castle bound villages use trade bound settlement since castles have no trade market
Auto setting Tradebound to regular bound: Rhotae
```

### Using Multi-Word Names

```bash
gm.settlement.set_village_bound_settlement 'Highland Village' 'Castle Stone'
```

Remember to use **single quotes** for multi-word names, as the TaleWorlds console removes double quotes.

## Usage Tips

**Strategic Reallocation:** Redistribute villages to balance economic power across settlements:
```bash
gm.settlement.set_village_bound_settlement weak_village wealthy_town
gm.settlement.set_village_bound_settlement productive_village player_castle
```

**Campaign Customization:** Create custom territorial arrangements:
```bash
# Bind all villages in a region to a central castle
gm.settlement.set_village_bound_settlement village_1 central_castle
gm.settlement.set_village_bound_settlement village_2 central_castle
gm.settlement.set_village_bound_settlement village_3 central_castle
```

**Economic Management:** Optimize village production distribution:
```bash
# Move high-hearth villages to settlements needing more income
gm.settlement.set_village_bound_settlement high_hearth_village low_income_town
```

**Testing Scenarios:** Test economic impacts of different village configurations:
```bash
# Test moving all villages away from a settlement
gm.settlement.set_village_bound_settlement village_1 alternate_settlement
```

## Trade Bound Behavior

### Towns vs Castles

**When binding to a TOWN:**
- Village trade-bound is automatically set to the same town
- Towns have markets, so villages trade directly with them
- The trade-bound property is updated but effectively ignored by the game
- Villagers travel to the town for both resources and trade

**When binding to a CASTLE:**
- Castle has no market (castles are purely military)
- Command automatically finds a suitable nearby town for trade
- Uses Bannerlord's native `VillageTradeModel.GetTradeBoundToAssignForVillage()` algorithm
- Prefers same-faction towns within reasonable travel distance
- If no suitable town found, displays a warning requiring manual trade-bound setting

### Manual Trade Bound Adjustment

If the automatic trade-bound assignment isn't optimal, use the companion command:
```bash
gm.settlement.set_village_trade_bound_settlement village_name preferred_town
```

## Related Commands

- [gm.settlement.set_village_trade_bound_settlement](API-Settlement-set_village_trade_bound_settlement) - Manually set trade-bound settlement
- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands
- [gm.settlement.set_hearths](API-Settlement-set_hearths) - Adjust village population/productivity
- [gm.settlement.set_owner_clan](set_owner_clan) - Change settlement ownership
- [gm.query.settlement](API-Query-Settlement) - Find villages and settlements

## Notes

**Village Validation:** The command validates that the first parameter is a proper village:
- Must have `Settlement.IsVillage == true`
- Must have `Settlement.Village != null`
- If not a village, command returns an error

**Settlement Validation:** The bound settlement must be a fortification:
- Must be a town (`Settlement.IsTown == true`) OR castle (`Settlement.IsCastle == true`)
- Cannot bind to another village or hideout
- If not a fortification, command returns an error

**Distance Considerations:** While the command allows binding any village to any town/castle, be aware:
- Villages bound to distant settlements will have villagers traveling very far
- Long travel distances reduce economic efficiency
- May cause performance or pathfinding issues
- Recommended to keep villages bound to nearby settlements

**Ownership Independence:** Binding does not automatically change ownership:
- Village can be bound to a settlement owned by a different faction
- This can create unusual political situations
- Use `gm.settlement.set_owner` commands to align ownership if needed

**Reflection Usage:** This command uses reflection to modify the private `Village.Bound` property setter. The property is read-only in the public API but has a private setter that handles all necessary game synchronization. This approach is stable but may be affected by major game updates.

**Visual Updates:** After rebinding, party visuals are marked as dirty to update map display. Changes should be immediately visible on the campaign map.

## Warnings

**WARNING: Distance Issues**
Binding a village to a settlement far away can cause:
- Villagers traveling excessive distances
- Reduced economic efficiency
- Potential pathfinding problems
- Unnatural gameplay behavior

**Recommended:** Keep villages bound to nearby settlements (same region or adjacent).

**WARNING: Political Complications**
If village and bound settlement have different owners:
- May create confusing ownership situations
- Income and resources go to bound settlement owner, not village owner
- Can affect diplomacy and war declarations
- Consider ownership alignment for clearer gameplay

**WARNING: Trade Bound Failures**
When binding to a castle, if no suitable trade-bound town is found:
- Village may not be able to trade properly
- Economic output could be reduced
- Manually set trade-bound using `set_village_trade_bound_settlement`
- Check for warning message in command output

## Technical Details

**Implementation:** The command uses the `VillageExtensions.SetBoundSettlement()` method which:
1. Validates village and settlement parameters
2. Uses reflection to access the private `Village.Bound` property setter
3. Updates the binding which triggers native synchronization
4. Updates party visuals for map display
5. For town binding: Confirms trade-bound is set to the same town
6. For castle binding: Calls native trade model to find suitable trade town
7. Returns a `BLGMResult` with success status and detailed message

**Persistence:** Changes persist automatically due to:
- Reflection modification of the core `Village.Bound` property
- Native property setter handles all game synchronization
- No additional save behavior required

**Last Updated:** 1/10/2025
