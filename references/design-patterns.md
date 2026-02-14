# Advanced Design Patterns

Detailed patterns and examples for narrative strategy board game design.

## Table of Contents

1. [Faction Design Patterns](#faction-design-patterns)
2. [Victory Condition Design](#victory-condition-design)
3. [Turn Structure Patterns](#turn-structure-patterns)
4. [Economy Design](#economy-design)
5. [Map and Area Control](#map-and-area-control)
6. [Card System Patterns](#card-system-patterns)
7. [Conflict Resolution](#conflict-resolution)
8. [Common Pitfalls](#common-pitfalls)

---

## Faction Design Patterns

### Pattern: Oppositional Pairs

Design factions as thesis/antithesis pairs. Their mechanics should naturally conflict.

**Example:** In a colonialism game:
- *Colonial Power*: Spread control outward, extract resources, build infrastructure
- *Indigenous Resistance*: Consolidate inward, deny resources, sabotage infrastructure

The colonizer wants the map open; resistance wants it closed. Tension is inherent.

### Pattern: Temporal Asymmetry

Factions peak at different game phases, creating natural drama.

**Example:**
- *Early-game faction*: Strong start, simple engine, diminishing returns
- *Mid-game faction*: Weak start, explosive mid-game, vulnerable late
- *Late-game faction*: Slow build, minimal early presence, overwhelming finale

This creates automatic pacing: early leader must close out quickly; late-game faction must survive.

### Pattern: Mechanical Paradox

Design factions around contradictions players must resolve.

**Example:** A faction that:
- Gains power through violence
- But loses legitimacy through violence
- And needs legitimacy to maintain power

Players must navigate the tension, not optimize a single axis.

### Pattern: Different Information Access

Factions see different parts of the game state.

**Example:**
- *Spy network*: Sees opponents' hands but not the map
- *Satellite state*: Sees the map but not opponents' plans
- *Underground movement*: Hidden presence but limited information

Trading information becomes valuable; lying becomes possible.

---

## Victory Condition Design

### Pattern: Asymmetric Victory

Each faction wins differently, reflecting their nature.

**Example:**
| Faction | Victory Condition | Thematic Rationale |
|---------|------------------|---------------------|
| Empire | Control 60% of map | Territorial expansion defines empire |
| Merchants | Accumulate 50 gold | Commerce defines success |
| Rebels | Eliminate all governors | Revolution succeeds through removal |
| Prophets | Convert 30 followers | Ideology spreads through belief |

### Pattern: Coalitional Victory

Victory requires cooperation that may later become competition.

**Example:** All players lose if global threat reaches threshold. Individual winner determined among survivors. Creates temporary alliances that fracture as endgame approaches.

### Pattern: Narrative Victory Conditions

Victory conditions that create story endings.

**Example:**
- *Chronicle victory*: Most memorable moments recorded in shared history
- *Legacy victory*: Dynasties that persist across campaigns
- *Reputation victory*: How other factions remember you

### Pattern: Graduated Endings

Multiple possible endings with different dramatic weight.

**Example:**
- *Pyrrhic victory*: Win but the world is ruined
- *Hegemonic victory*: Dominant but challenged
- *Transcendent victory*: Utterly supreme
- *Draw/mutual destruction*: Everyone loses

---

## Turn Structure Patterns

### Pattern: Action Points

Players have limited actions to allocate each turn. Creates meaningful choices about priorities.

**Design levers:**
- How many actions per turn?
- Can actions be saved?
- Do different actions cost different amounts?
- Can you interrupt others' turns?

### Pattern: Card-Driven Actions

Actions come from cards, not guaranteed availability. Creates variability and hand management.

**Design levers:**
- Draw rate vs. hand limit
- Multi-use cards (action OR event OR resource)
- Card cycling speed
- Discard/deck manipulation

### Pattern: Initiative Bidding

Turn order determined by auction. Players trade resources for timing advantage.

**Narrative effect:** Creates desperation moments. "I *need* to go first this round."

### Pattern: Simultaneous Selection

All players plan secretly, then reveal. Creates tension and bluffing.

**Example:** *Diplomacy* - all orders written simultaneously, then resolved. Betrayals only revealed at execution.

### Pattern: Asymmetric Turn Structure

Factions take turns differently.

**Example:**
- *Bureaucracy*: Many small actions across the round
- *Autocracy*: Few powerful actions concentrated
- *Anarchy*: React to others rather than taking turns

---

## Economy Design

### Pattern: Leaky Buckets

Resources drain naturally, preventing infinite accumulation.

**Mechanisms:**
- Upkeep costs each round
- Decay/spoilage
- Forced spending triggers
- Inflation (costs rise over time)

**Narrative effect:** Creates urgency. Hoarding isn't safe.

### Pattern: Converting Resources

Multiple resource types that transform into each other.

**Example:**
- Gold → Troops → Territory → Legitimacy → Gold
- Each conversion has a cost/rate
- Different factions have different rates

### Pattern: Zero-Sum vs. Expanding Economies

**Zero-sum:** Total resources fixed. Your gain is my loss. Creates direct conflict.

**Expanding:** Total resources grow. Everyone can improve. Creates indirect competition.

Most interesting games mix both: some resources fixed, some expandable.

### Pattern: Information as Resource

Knowledge has economic value.

**Example:**
- Scouting reveals opponent positions (information)
- Sharing intelligence creates alliances (diplomacy)
- Misinformation misleads opponents (deception)

---

## Map and Area Control

### Pattern: Contested Terrain

Spaces that multiple players inherently want, creating conflict points.

**Design:** Identify 3-5 spaces that provide significant advantages. These become natural battlegrounds.

### Pattern: Positional Advantage

Where you are matters as much as what you control.

**Example:** Controlling a strait lets you tax passing ships even without owning territories on either side.

### Pattern: Supply Lines

Distant positions require connection to core. Overextension creates vulnerability.

**Narrative effect:** Creates dramatic collapses when supply cut.

### Pattern: Hidden Movement

Some units' positions unknown until revealed.

**Example:** Submarine warfare, guerrilla movements, spy networks

---

## Card System Patterns

### Pattern: Multi-Use Cards

Each card has multiple possible uses. Player must choose.

**Example:** A card might be:
- Played as event (immediate effect)
- Spent as resource (pay costs)
- Held for set collection (end-game scoring)

**Design benefit:** Reduces luck; increases meaningful decisions.

### Pattern: Deck Building

Players construct their decks during play.

**Narrative integration:** Cards acquired reflect your empire's development. Your deck *is* your civilization.

### Pattern: Shared Deck

All players draw from common deck. Reduces luck variance; increases card knowledge.

### Pattern: Card Market

Cards available for purchase; seeing what others buy provides information.

---

## Conflict Resolution

### Pattern: Deterministic Combat

Outcomes calculable before commitment. No dice.

**Benefit:** Skilled play rewarded.
**Risk:** Can feel bloodless.

### Pattern: Modified Randomness

Dice/cards affected by position, preparation, commitment.

**Example:** Base roll + terrain bonus + troop quality + commander skill

**Benefit:** Uncertainty exists but preparation matters.

### Pattern: Blind Bidding Combat

Both sides commit resources secretly; reveal determines outcome.

**Benefit:** Psychological tension; bluffing possible.

### Pattern: Attrition

Combat doesn't produce immediate victories; wears down both sides.

**Narrative effect:** Makes war costly, encourages negotiation.

---

## Common Pitfalls

### Pitfall: Theme Bolted On

**Symptom:** Players never mention the theme; just say "get 3 blue cubes."

**Fix:** Ask: "Would a player who hasn't read the theme understand why this rule exists?"

### Pitfall: Runaway Leader

**Symptom:** Once ahead, player becomes unbeatable.

**Fixes:**
- Catch-up mechanisms (weaker players get advantages)
- Kingmaking (other players can collectively stop leader)
- Victory conditions that leaders can't prevent

### Pitfall: Analysis Paralysis

**Symptom:** Turns take forever as players calculate optimal moves.

**Fixes:**
- Simultaneous action selection
- Time pressure
- Hidden information (can't calculate perfectly anyway)
- Reduce number of viable options

### Pitfall: Kingmaker Without Agency

**Symptom:** Losing player determines winner but has no interesting reason to choose.

**Fix:** Give losing players meaningful reasons to prefer one winner over another.

### Pitfall: Mechanical Orphans

**Symptom:** Rules that exist but don't connect to anything interesting.

**Fix:** Every mechanism should either create decisions or enable other decisions. Cut orphans.

### Pitfall: False Choices

**Symptom:** One option obviously better; "choice" is actually a trap.

**Fix:** Either make options genuinely comparable or remove the choice.

---

## Testing Checklist

After each playtest, ask:

1. **What stories did players tell?** (If none, emergent narrative is failing)
2. **What surprised you?** (Surprises reveal system interactions)
3. **Where did players agonize?** (Good agonizing = meaningful choices)
4. **Where did players disengage?** (Bad; fix pacing or relevance)
5. **Did the theme come up in discussion?** (If not, integration is weak)
6. **Who won and why?** (Verify victory conditions are achievable and interesting)
7. **Would players swap factions and replay?** (Tests asymmetric appeal)
8. **What would players change?** (Reveals friction points)
