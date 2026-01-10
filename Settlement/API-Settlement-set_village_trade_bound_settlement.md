# gm.settlement.set_village_trade_bound_settlement

**Endpoint:** `gm.settlement.set_village_trade_bound_settlement`

## Syntax

```
gm.settlement.set_village_trade_bound_settlement <village> <settlement>
```

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `village` | string | Yes | Village settlement identifier (StringId or partial name match). Must be a village (isVillage=true) |
| `settlement` | string | Yes | Town settlement identifier (StringId or partial name match). Must be a town, NOT a castle |

## Description

Changes which town a village is trade-bound to for economic transactions. Trade-bound settlements determine where villages send their goods for sale and where villagers go to purchase supplies. This command allows manual control over village trade relationships, which is primarily useful when villages are bound to castles (since castles lack markets).

**Important Distinction:**
- **Regular Bound Settlement** - Where the village is administratively bound (can be town or castle)
- **Trade Bound Settlement** - Where the village conducts trade (must be a town)

**When Trade Bound Matters:**
- **Village bound to CASTLE:** Trade-bound is essential because castles have no markets. The village must trade with a separate town.
- **Village bound to TOWN:** Trade-bound is ignored by the game. The village automatically trades with its regular bound settlement (the town).

**Save Persistence:** Trade-bound changes are tracked through the `VillageTradeBoundBehavior` campaign behavior system, ensuring changes persist through save/load cycles.

## Examples

### Setting Trade Bound for Castle-Bound Village

```bash
gm.settlement.set_village_trade_bound_settlement village_b1 town_b2
```

**Output:**
```
Village 'Highland Village' trade bound changed from 'Marunath' to 'Dunglanys'
```

This is the primary use case - the village is bound to a castle for administration but needs a town for trade.

### Setting Trade Bound for Town-Bound Village (Not Recommended)

```bash
gm.settlement.set_village_trade_bound_settlement village_e1 town_e2
```

**Output:**
```
Village 'Lageta Village' trade bound changed from 'Epicrotea' to 'Rhotae'

Warning: Game might ignore the new trade bound settlement since village is already regular bound to a town, usually villages are only trade bound if regular bound to a castle, since castles don't have markets.
```

The command will execute but the game will likely ignore the trade-bound setting.

### Using Named Arguments

```bash
gm.settlement.set_village_trade_bound_settlement village:village_b1 settlement:town_b3
```

**Output:**
```
Village 'Highland Village' trade bound changed from 'Dunglanys' to 'Marunath'
```

### Using Multi-Word Names

```bash
gm.settlement.set_village_trade_bound_settlement 'Highland Village' 'Market Town'
```

Remember to use **single quotes** for multi-word names, as the TaleWorlds console removes double quotes.

## Usage Tips

**Strategic Trade Routing:** Direct village trade to specific towns for economic benefits:
```bash
# Send high-production villages to wealthy trade centers
gm.settlement.set_village_trade_bound_settlement productive_village wealthy_town
```

**Castle Support:** Set up proper trade routes for castle-bound villages:
```bash
# First bind village to castle for administration
gm.settlement.set_village_bound_settlement village castle_stronghold

# Then ensure trade goes to nearby town
gm.settlement.set_village_trade_bound_settlement village nearby_town
```

**Economic Optimization:** Balance trade across multiple towns:
```bash
# Distribute village trade among several towns
gm.settlement.set_village_trade_bound_settlement village_1 town_a
gm.settlement.set_village_trade_bound_settlement village_2 town_b
gm.settlement.set_village_trade_bound_settlement village_3 town_a
```

**Testing Scenarios:** Experiment with different trade configurations:
```bash
# Test economic impact of redirecting village trade
gm.settlement.set_village_trade_bound_settlement test_village alternative_town
```

## Trade Bound vs Regular Bound

### Understanding the Relationship

**Scenario 1: Village Bound to Castle**
```
Village 'Highland Village'
├── Regular Bound: Castle Stronghold (administration, militia, taxes)
└── Trade Bound: Market Town (goods, trade, purchases)
```
**Result:** Village sends taxes/militia to castle, but trades with the town. Trade-bound is **active and essential**.

**Scenario 2: Village Bound to Town**
```
Village 'Coastal Village'
├── Regular Bound: Port Town (administration, militia, taxes, TRADE)
└── Trade Bound: [Ignored by game]
```
**Result:** Village uses its regular bound settlement for everything including trade. Trade-bound setting is **ignored**.

### When to Use This Command

**✓ Use when:**
- Village is bound to a castle and needs a different trade town
- You want to manually optimize trade routes for castle-bound villages
- Testing economic scenarios with castle-bound villages
- The automatic trade-bound assignment is suboptimal

**✗ Don't use when:**
- Village is bound to a town (game will ignore it)
- You're setting regular binding (use `set_village_bound_settlement` instead)

**Better Alternative:** When binding a village to a castle, use:
```bash
gm.settlement.set_village_bound_settlement village castle
```
This automatically sets an appropriate trade-bound town using Bannerlord's native algorithm.

## Related Commands

- [gm.settlement.set_village_bound_settlement](API-Settlement-set_village_bound_settlement) - Change administrative binding (also handles trade-bound automatically)
- [API-Settlement-Overview](API-Settlement-Overview) - All settlement commands
- [gm.settlement.set_hearths](API-Settlement-set_hearths) - Adjust village population/productivity
- [gm.settlement.set_owner_clan](set_owner_clan) - Change settlement ownership
- [gm.query.settlement](API-Query-Settlement) - Find villages and settlements

## Notes

**Village Validation:** The command validates that the first parameter is a proper village:
- Must have `Settlement.IsVillage == true`
- Must have `Settlement.Village != null`
- If not a village, command returns an error

**Town Validation:** The trade-bound settlement must be a town:
- Must have `Settlement.IsTown == true`
- Cannot be a castle (castles have no markets)
- Cannot be another village or hideout
- If not a town, command returns an error

**Game Behavior:** The game's trade logic:
- For castle-bound villages: Uses the trade-bound settlement
- For town-bound villages: Ignores trade-bound, uses regular bound settlement
- Villagers travel to trade-bound for buying/selling goods
- Trade-bound affects economic output and village prosperity

**Distance Considerations:** While the command allows any town, be aware:
- Villages trade-bound to distant towns will have villagers traveling far
- Long travel distances reduce trade efficiency
- May cause performance or pathfinding issues
- Recommended to keep trade-bound to nearby towns

**Persistence Mechanism:** Unlike regular binding which uses reflection on the Bound property, trade-bound persistence is handled through:
- Direct assignment to `Village.TradeBound` property (has public setter)
- `VillageTradeBoundBehavior` tracks changes via `TrackTradeBoundChange()` method
- Behavior ensures changes persist through save/load cycles

**Faction Independence:** Trade-bound does not require same faction:
- Village can trade with a town owned by a different faction
- May create interesting diplomatic situations
- Trade can continue even during wars (though may be disrupted)

## Warnings

**WARNING: Town Binding Redundancy**
When a village is already bound to a town:
```
Village bound to: Town A
Setting trade-bound to: Town B
Result: Game ignores Town B, still trades with Town A
```
The command will execute but have no practical effect. The warning message will alert you to this situation.

**WARNING: Distance Issues**
Setting trade-bound to a distant town can cause:
- Villagers traveling excessive distances for trade
- Reduced economic efficiency
- Potential pathfinding problems
- Unnatural gameplay behavior

**Recommended:** Keep trade-bound to nearby towns (same region or adjacent).

**WARNING: Castle as Trade Bound**
Attempting to set a castle as trade-bound:
```
gm.settlement.set_village_trade_bound_settlement village_e1 castle_b2
```
**Result:** Command will fail with error. Castles cannot be trade-bound settlements as they have no markets.

**WARNING: Missing Trade Bound**
If a castle-bound village has no valid trade-bound:
- Village cannot sell its goods
- Economic output is severely reduced
- May cause gameplay issues
- Always ensure castle-bound villages have proper trade-bound towns

## Typical Workflow

### Proper Castle-Village Setup

**Method 1: Automatic (Recommended)**
```bash
# Automatically handles both regular and trade binding
gm.settlement.set_village_bound_settlement village castle
```

**Method 2: Manual Control**
```bash
# Step 1: Bind to castle
gm.settlement.set_village_bound_settlement village castle

# Step 2: Manually set preferred trade town
gm.settlement.set_village_trade_bound_settlement village preferred_town
```

### Checking Current Bindings

Use query commands to verify binding:
```bash
gm.query.settlement --name "village_name" --details
```

This shows both regular bound and trade-bound settlements for verification.

## Technical Details

**Implementation:** The command uses the `VillageExtensions.SetTradeBoundSettlement()` method which:
1. Validates village and settlement parameters
2. Verifies settlement is a town (not castle)
3. Directly assigns to `Village.TradeBound` property (public setter)
4. Calls `VillageTradeBoundBehavior.TrackTradeBoundChange()` for persistence
5. Checks if village is town-bound and issues warning if so
6. Returns a `BLGMResult` with success status and detailed message

**Persistence:** Changes persist through:
- `VillageTradeBoundBehavior` campaign behavior tracking
- Behavior stores changed village-town pairs
- On save/load, behavior re-applies trade-bound changes
- This ensures modifications survive game sessions

**Performance:** Direct property assignment is efficient:
- No reflection required (unlike regular binding)
- No complex synchronization needed
- Immediate effect on game logic
- Minimal performance impact

**Last Updated:** 1/10/2025
