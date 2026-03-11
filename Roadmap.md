# VillageCraft Mod - Product Requirements Document

## Document Information

| Field | Value |
|-------|-------|
| **Project** | VillageCraft |
| **Version** | 2.0 (Rewrite) |
| **Target Platform** | Minecraft 1.20.1 (Neoforge) |
| **Document Status** | Draft |
| **Last Updated** | 2026-03-11 |

---

## Definition of Done

For each feature/system in this roadmap, the following criteria must be met before it is considered complete:

1. **Branch Created**: Feature work exists in a dedicated Git branch named `feature/<phase>-<description>`
2. **Tests Defined**: Unit/integration tests exist for the feature and all tests pass
3. **Error-Free Code**: Mod compiles without errors and loads successfully in a Minecraft client
4. **Assets Complete**: All required graphical textures, models, sounds, and localization files included
5. **Documentation**: Code is documented with JavaDoc; user-facing features have in-game tooltips/book entries
6. **GitHub Integration**: Branch pushed to origin, Pull Request created with clear description of changes

---

## 1. Executive Summary

### 1.1 Mod Overview
VillageCraft transforms Minecraft villages from static trading posts into dynamic simulation systems where villages grow, evolve, and interact based on resource availability, player reputation, and technological advancement.

### 1.2 Design Philosophy
- **Depth over Breadth**: Fewer, deeper systems vs. many shallow features
- **Player Agency**: Systems respond to player choices without requiring constant micromanagement
- **Emergent Stories**: Interconnected systems create unique situations per world
- **Multiplayer-First**: All systems designed for server environments

### 1.3 Success Criteria
- Player can observe meaningful village progression over 10+ hours
- Interconnected systems create non-obvious strategic decisions
- Performance remains stable with 5+ villages loaded simultaneously

---

## 2. Core Systems Architecture

### 2.1 System Dependency Graph

```
┌─────────────────────────────────────────────────────────────┐
│                    TECHNOLOGY TREE                          │
│         (System 2 - Central Progression Hub)                │
└──────────────────┬──────────────────┬───────────────────────┘
                   │                  │
         ┌─────────▼─────────┐       ▼
         │  REPUTATION       │  ┌──────────────────┐
         │  + ENHANCED ITEMS │  │  AUTOMATION      │
         │  (System 1)       │  │  LOOPS           │
         └─────────┬─────────┘  │  (System 3)      │
                   │            └────────┬─────────┘
                   │                     │
         ┌─────────▼─────────┐       ┌──▼──────────┐
         │  QUEST/MISSION    │       │  VILLAGE    │
         │  SYSTEM           │       │  LIFECYCLE  │
         │  (System 4)       │       │  (System 6) │
         └───────────────────┘       └──────┬──────┘
                                          │
                              ┌───────────▼───────────┐
                              │  NPC VILLAGES +        │
                              │  INTER-VILLAGE         │
                              │  POLITICS              │
                              │  (System 5)            │
                              └────────────────────────┘
```

### 2.2 Data Flow Overview

All systems operate on **Village Data** - a persistent per-village registry storing:
- Reputation tiers (per player UUID)
- Technology unlocked flags
- Resource stockpiles
- Happiness metrics
- Active quest state
- Diplomatic relations

---

## 3. System Specifications

### System 1: Player-to-Village Reputation + Enhanced Items

#### Goal
Create faction-like reputation system where player standing unlocks tiered rewards and NPC behavior changes.

#### Inputs & Outputs

| Input | Type | Source |
|-------|------|--------|
| reputation_change | float | Quest completion, trade volume, gifts, attacks |
| player_uuid | UUID | Minecraft player entity |
| village_id | String | Village registry identifier |
| villager_experience | int | Vanilla trade XP |

| Output | Type | Trigger |
|--------|------|---------|
| reputation_tier | Enum (Hostile/Neutral/Trusted/Respected/Revered) | Threshold crossing |
| trade_pool_unlock | List<Item> | Tier achievement |
| villager_behavior | Enum | Active tier check |

#### Acceptance Criteria

- [ ] Each village tracks independent reputation per player
- [ ] 5 reputation tiers with distinct UI indicators
- [ ] Tiers gate specific trade pools (Hostile = no trade, Revered = masterworks)
- [ ] Enhanced items require both reputation tier AND villager experience level
- [ ] Reputation decays over time if no positive interactions (prevents one-time grind)
- [ ] Cross-village reputation impacts (attacking one village affects nearby villages)

#### Dependencies
- **Requires**: Quest System (reputation gains from missions)
- **Required By**: Technology Tree (some research requires reputation)
- **Required By**: Inter-Village Politics (reputation affects diplomacy)

#### Technical Notes

**Data Storage**:
```java
// Capability attached to Village Data
public interface IVillageReputation {
    float getReputation(UUID playerId);
    void modifyReputation(UUID playerId, float delta, ReputationSource source);
    ReputationTier getTier(UUID playerId);
    Map<UUID, ReputationHistory> getHistory();
}
```

**Trade Pool Injection**:
- Override `VillagerTradesEvent` to filter offers based on reputation
- DeferredRegister for custom trade types (CraftedToOrderTrade)

---

### System 2: Technology/Research System

#### Goal
Provide long-term progression anchor through branching technology tree that unlocks content across all other systems.

#### Inputs & Outputs

| Input | Type | Source |
|-------|------|--------|
| research_points | int | Scribe/Librarian villager output, quest rewards |
| prerequisite_tech | Set<String> | Tech tree definition |
| village_resources | Map<Resource, int> | Village stockpiles |

| Output | Type | Trigger |
|--------|------|---------|
| tech_unlocked | boolean | Points + prerequisites met |
| unlocked_recipes | List<Recipe> | Tech flag active |
| unlocked_buildings | List<Block> | Tech flag active |
| village_buffs | List<StatusEffect> | Passive with active tech |

#### Acceptance Criteria

- [ ] Tech tree with 4 primary branches: Agriculture, Industry, Commerce, Warfare
- [ ] Each branch has 5 tiers, tiers have prerequisites
- [ ] Research table GUI with drag-drop UI for resource contribution
- [ ] Tech unlocks persist per-village (not player-bound)
- [ ] Visual tech tree browser (like Thaumonomicon but simpler)
- [ ] Research speed affected by number of research-specialized villagers
- [ ] Some techs require minimum village population

#### Dependencies
- **Requires**: Village Lifecycle (population gates research)
- **Required By**: Reputation + Items (enhanced items need tech)
- **Required By**: Automation Loops (processing tiers need tech)

#### Technical Notes

**Research Table Block**:
- Container with 6 input slots (research materials)
- Progress bar updated server-side every tick
- Particle effects when research completes

**Tech Tree JSON**:
```json
{
  "agriculture_irrigation": {
    "display_name": "Irrigation Systems",
    "branch": "agriculture",
    "tier": 2,
    "requires": ["agriculture_basic_farming"],
    "cost_research": 500,
    "cost_resources": {"minecraft:water_bucket": 10, "minecraft:brick": 32},
    "unlocks": ["villagecraft:irrigation_channel", "villagecraft:water_wheel"],
    "effects": {"crop_growth": 1.25}
  }
}
```

---

### System 3: Automation Loops & Crafting Chains

#### Goal
Enable player-defined production chains where villagers process materials through multi-step workflows.

#### Inputs & Outputs

| Input | Type | Source |
|-------|------|--------|
| work_order | JSON | Player GUI interaction |
| input_materials | ItemStack[] | Chest/hopper input |
| villager_assignments | Map<Profession, int> | Village worker pool |

| Output | Type | Trigger |
|--------|------|---------|
| output_items | ItemStack[] | Chain completion |
| process_progress | float (0-1) | Tick update per station |
| completion_event | Event | Final step finished |

#### Acceptance Criteria

- [ ] "Work Order" GUI accessible from Village Center block
- [ ] Player defines input → Recipe → Output chain (up to 5 steps)
- [ ] Chains auto-assign available villagers by profession
- [ ] Each step has processing time (affected by villager tier)
- [ ] Items move between stations via "Courier" villagers (abstracted, not physical)
- [ ] Failed chains (missing materials) pause and notify player
- [ ] Visualization: Work order status viewable on Village Center screen

#### Dependencies
- **Requires**: Technology Tree (automation tiers unlock chain length/speed)
- **Required By**: Village Lifecycle (production affects growth)

#### Technical Notes

**No Physical Item Transport**:
- Items teleport between stations (performance)
- "Courier" villager rendered walking between buildings (visual only)
- If courier path obstructed: timeout, retry, notification

**Work Order Definition**:
```java
public class WorkOrder {
    UUID orderId;
    ResourceLocation villageId;
    List<ProductionStep> steps;
    int priority; // Player can prioritize orders
    
    public static class ProductionStep {
        ResourceLocation professionRequired;
        Recipe recipe;
        int villagerCount; // Parallel processing
        int baseProcessTime; // Ticks
    }
}
```

---

### System 4: Quest/Mission System

#### Goal
Provide structured goals that teach mechanics and reward progression while offering infinite replayability through procedural content.

#### Inputs & Outputs

| Input | Type | Source |
|-------|------|--------|
| trigger_check | Event | Block place, item craft, reputation change |
| daily_reset | Timestamp | Server clock |
| available_pool | List<Quest> | Quest registry |

| Output | Type | Trigger |
|--------|------|---------|
| active_quests | List<QuestInstance> | Player acceptance |
| quest_completion | Event | Objective met |
| rewards | ItemStack[] + rep + research | Completion |

#### Acceptance Criteria

- [ ] Story Quests: Fixed sequence (10 quests) teaching all systems
- [ ] Daily Quests: Procedural (3 available, 1 accepted per day)
- [ ] Village Requests: Contextual (current need generates quest)
- [ ] Chain Quests: Multi-step with checkpoints
- [ ] Quest board item/block for village placement
- [ ] All quests show: objective tracker, rewards, timeout
- [ ] Quest failure consequences (reputation loss, resource drain)

#### Dependencies
- **Requires**: All other systems (quests reference mechanics)
- **Required By**: Reputation (quest rewards are primary rep source)

#### Technical Notes

**Quest Types**:
1. **Gather**: Bring X items to village (reputation)
2. **Craft**: Create specific enhanced item (tutorial)
3. **Escort**: Protect merchant caravan (combat)
4. **Research**: Contribute to village tech (progression)
5. **Diplomacy**: Courier to other village (politics system)

**Daily Quest Generation**:
```java
public Quest generateDaily(VillageData village) {
    // Weighted random based on village needs
    if (village.getFoodStock() < threshold) return new FoodGatherQuest();
    if (village.getHappiness() < threshold) return new FestivalQuest();
    return new TradeVolumeQuest();
}
```

---

### System 5: Autonomous NPC Villages + Inter-Village Politics

#### Goal
Create living world where NPC villages evolve independently and form relationships creating emergent geopolitics.

#### Inputs & Outputs

| Input | Type | Source |
|-------|------|--------|
| tick_update | Scheduled event | Server tick (daily)
| resource_survey | Biome scan | Chunk generation / exploration |
| village_relations | Map<VillageID, Relation> | Diplomatic events |

| Output | Type | Trigger |
|--------|------|---------|
| village_expansion | Block placement | Growth threshold |
| caravan_spawn | Entity spawn | Trade agreement active |
| raid_spawn | Entity spawn | Conflict threshold |
| treaty_offer | Event | Relation threshold positive |

#### Acceptance Criteria

- [ ] NPC villages spawn in unexplored chunks (configurable rate)
- [ ] Villages auto-grow buildings from "blueprint pool" based on tech
- [ ] Diplomatic states: Unknown → Neutral → Friendly → Allied OR Hostile → War
- [ ] Trade routes visualize with caravan entities (cosmetic, not physical transport)
- [ ] Villages can merge (Alliance) or destroy (War)
- [ ] Bandit villages spawn from failed villages (see System 6)
- [ ] Player can broker peace/war between NPC villages (diplomat role)

#### Dependencies
- **Requires**: Village Lifecycle (all village state)
- **Required By**: Quest System (diplomacy quests)

#### Technical Notes

**Simulation Depth**:
- Unloaded chunks: Abstracted simulation (X% growth per day, flat calculation)
- Loaded chunks: Full simulation with entities

**Diplomacy State Machine**:
```java
public enum DiplomaticStatus {
    UNKNOWN,      // No contact
    NEUTRAL,      // Aware, no interaction
    FRIENDLY,     // Trade active
    ALLIED,       // Military aid, shared research
    HOSTILE,      // Trade embargo
    WAR,          // Raiders spawn
    SUBJUGATED    // One village absorbed
}
```

---

### System 6: Needs-Based Village Lifecycle

#### Goal
Create dynamic simulation where village success depends on resource balance, creating challenge for player management and consequences for neglect.

#### Inputs & Outputs

| Input | Type | Source |
|-------|------|--------|
| consumption_rate | Map<Resource, float> | Per-villager per-day |
| production_rate | Map<Resource, float> | Work orders + buildings |
| security_level | float | Guards + fortifications |

| Output | Type | Trigger |
|--------|------|---------|
| happiness | float (-100 to 100) | Calculated from needs |
| growth_speed | float | Positive happiness |
| decline_speed | float | Negative happiness |
| village_state | Enum | Thresholds |
| emigration | Event | Critical unhappiness |

#### Acceptance Criteria

- [ ] 4 Core Needs tracked: Food, Shelter, Security, Luxuries
- [ ] Each need has consumption (villager count) and production (jobs/buildings)
- [ ] Happiness calculated from needs fulfillment (0-100 scale)
- [ ] Growth: New villager spawn every X days if happiness > 75
- [ ] Decline: Villagers leave if happiness < 25 for 5 days
- [ ] Critical: At happiness 0 for 10 days → Village converts to Bandit Camp
- [ ] Bandit villages persistently hostile, spawn raiders to other villages
- [ ] Player can intervene to reverse decline (emergency food, quests)

#### Dependencies
- **Requires**: Automation Loops (production feeds needs)
- **Requires**: Technology (buildings improve production)
- **Required By**: Inter-Village Politics (failed villages become bandits)

#### Technical Notes

**Daily Calculation** (run at sleep/wake cycle):
```java
public void dailyUpdate() {
    // Consumption
    float foodNeed = population * FOOD_PER_VILLAGER;
    float foodSurplus = foodStock - foodNeed;
    
    // Production
    float foodIncome = getActiveFarmers() * FARMER_YIELD;
    
    // Net
    foodStock = Math.min(MAX_FOOD, foodStock + foodSurplus + foodIncome);
    
    // Happiness from fulfillment ratio
    float foodHappiness = Math.min(1.0f, foodStock / (foodNeed * 3)); // 3 day buffer
    
    // Weighted average of all needs
    happiness = (foodHappiness * 0.4f) + (shelter * 0.2f) + (security * 0.2f) + (luxury * 0.2f);
    
    // Threshold checks
    if (happiness < BANDIT_THRESHOLD && daysBelowZero > 10) {
        convertToBanditCamp();
    }
}
```

---

## 4. Implementation Roadmap

### Phase 0: Foundation (2–3 weeks)
**Goal**: Working Neoforge 1.20.1 build with base systems

| Task | Est. Days | Deliverable |
|------|-----------|-------------|
| Port to Neoforge 1.20.1 | 3 | Builds without errors |
| Create Village Data capability system | 4 | Data persists, syncs client-server |
| Implement Registry wrappers | 2 | Blocks, Items, BlockEntities deferred |
| Placeholder assets | 3 | 16x16 block textures (solid colors acceptable) |
| Basic Village Center block | 3 | Block exists, opens GUI |

**Blockers**: None. Foundation work.

---

### Phase 1: Technology Tree + Research (3–4 weeks)
**Goal**: Central progression system functional

| Task | Est. Days | Deliverable |
|------|-----------|-------------|
| Tech tree JSON schema | 2 | Document, validate JSON |
| Research Table block + GUI | 4 | Crafting-like interface for research |
| Tech data persistence | 2 | Unlocked techs save/load |
| Visual tech tree browser | 5 | Screen with tree layout, locked/unlocked |
| 20 base technologies | 3 | JSON definitions |

**Blockers**: Phase 0 complete.

---

### Phase 2: Reputation + Enhanced Items (2–3 weeks)
**Goal**: Social progression layer active

| Task | Est. Days | Deliverable |
|------|-----------|-------------|
| Reputation capability | 2 | Per-village per-player tracking |
| Reputation tier system | 2 | 5 tiers, threshold definition |
| Enhanced item registry | 2 | Item classes with tier requirements |
| Trade pool injection | 2 | Override vanilla trades based on rep |
| 10 enhanced items | 3 | Weapons, tools, armor with visual distinction |

**Blockers**: Phase 1 (some enhanced items need tech unlocked).

---

### Phase 3: Automation Loops (3–4 weeks)
**Goal**: Production chains player-defined

| Task | Est. Days | Deliverable |
|------|-----------|-------------|
| Work Order GUI | 4 | Drag-drop chain builder |
| Profession assignment logic | 3 | Auto-assign available villagers |
| Processing tick system | 4 | Time-based production |
| Courier visual system | 2 | Rendered villagers walking (no pathfinding) |
| 5 production buildings | 3 | Mill, Bakery, Smithy, etc. |

**Blockers**: Phase 1 (some production needs tech).

---

### Phase 4: Village Lifecycle (2 weeks)
**Goal**: Simulation core operational

| Task | Est. Days | Deliverable |
|------|-----------|-------------|
| Needs calculation | 3 | Daily food/security/happiness update |
| Growth/decline mechanics | 2 | Villager spawn/leave logic |
| Visual indicators | 2 | Village border markers, prosperity HUD |
| Bandit conversion | 2 | Village type change, block replacement |

**Blockers**: Phase 3 (production feeds needs).

---

### Phase 5: Quest System (2 weeks)
**Goal**: Structured gameplay objectives

| Task | Est. Days | Deliverable |
|------|-----------|-------------|
| Quest data structure | 2 | JSON schema, Java classes |
| Quest board block | 2 | GUI listing available quests |
| Story quest chain (10) | 3 | Scripted with cutscenes/dialog |
| Procedural daily quest generator | 2 | Weighted random from templates |

**Blockers**: Phases 3-4 (quests reference production/reputation).

---

### Phase 6: Inter-Village Politics (3–4 weeks)
**Goal**: World simulation complete

| Task | Est. Days | Deliverable |
|------|-----------|-------------|
| NPC village spawning | 3 | Configurable rate, biome checking |
| Diplomacy state machine | 3 | Relations, treaties, war |
| Caravan entities | 2 | Visible trade routes |
| Raid/bandit spawn | 3 | Combat encounters |
| Peace broker UI | 2 | Player-mediated conflict resolution |

**Blockers**: Phase 4 (villages must have state to simulate).

---

### Phase 7: Polish (2–3 weeks)
**Goal**: Release-ready

| Task | Est. Days |
|------|-----------|
| Localization (en_us.json) | 3 |
| Particle effects | 2 |
| Sound design | 2 |
| Performance profiling | 3 |
| Bugfix pass | 5 |

---

## 5. Cross-System Interactions

### Reputation × Technology
- Some technologies require minimum village reputation with player
- High reputation unlocks "Technology Sharing" (research speed boost)

### Technology × Automation
- Automation chain length gated by technology tier
- Higher tech = faster processing, more parallel steps

### Automation × Village Lifecycle
- Production surplus feeds village growth
- Production deficit causes starvation → decline
- Automation chains can be optimized for specific needs (prioritize food vs. luxury)

### Village Lifecycle × Inter-Village
- Failed villages (happiness collapse) become bandit camps
- Bandit camps raid other villages, affecting *their* happiness
- Successful villages attract immigrants from declining villages

### Quest × All Systems
- Daily quests generated based on current village needs
- "Produce 64 bread" → feeds automation system
- "Reach Revered reputation" → reputation system
- "Research Irrigation" → tech system

---

## 6. Asset Requirements

### Blocks (Estimated: 45)
| Category | Count | Examples |
|----------|-------|----------|
| Production | 10 | Mill, Bakery, Smithy, Kiln, Brewery |
| Research | 3 | Research Table, Library, University |
| Housing | 8 | Small House, Large House, Manor |
| Governance | 5 | Village Center, Embassy, Town Hall, Prison |
| Defense | 6 | Guard Tower, Wall Segment, Gate |
| Decorative | 13 | Statue, Well, Fountain, Flag |

### Items (Estimated: 60)
| Category | Count |
|----------|-------|
| Enhanced Weapons/Tools | 15 |
| Profession Tokens | 12 |
| Consumables (beer, etc.) | 8 |
| Quest Items | 15 |
| Crafting Ingredients | 10 |

### Entities (Estimated: 8)
- Courier villager (visual only)
- Caravan merchant/llama
- Bandit raider variants (3)
- Village guard variants (2)

### GUIs (Estimated: 12)
- Village Center main
- Tech tree browser
- Research table
- Work order builder
- Quest board
- Reputation viewer
- Diplomacy status
- Trade negotiation

---

## 7. Learning Goals

This project teaches the team:

1. **Game Design**: Systems design, balancing, emergent gameplay
2. **Java Development**: Neoforge modding, OOP patterns
3. **Data-Driven Design**: JSON configs, registries, capability systems
4. **Network Programming**: Client-server sync, packet handling
5. **Asset Pipeline**: Blockbench, texture creation, sound integration
6. **Project Management**: Phased development, dependency tracking

---

## 8. Stretch Goals (Post-MVP)

### High Value
- **World Map**: Cartography table showing all discovered villages, trade routes
- **Player Title System**: Earn titles ("Village Protector", "Trade Magnate") with gameplay affects
- **Seasonal Events**: Harvest festival, winter survival challenges

### Medium Value
- **Village Specializations**: Mining town, farming commune, trade hub (affects building pool)
- **Custom Structures**: Player-designed buildings added to village template pool
- **Pets/Livestock**: Village animals with their own needs/produce

### Low Priority
- **Voice Acting**: Quest dialogue voice lines
- **In-Game Wiki**: Guide book with lore

---

## 9. Constraints & Limitations

### Technical Limitations
- **Chunk Loading**: Villages beyond render distance simulate abstractly (no entities)
- **Entity Count**: Max 50 villagers per village (performance)
- **Multiplayer**: All data stored server-side, synced on request
- **Compatibility**: Avoid mixins where possible (fragile), prefer events/capabilities

### Design Limitations
- **No Chunk Claiming**: Villages expand naturally, don't prevent other players building
- **No Forced Protection**: Player can still attack villagers (reputation consequence)
- **No Global Chat**: Quests use books/letters, not floating text

---

## 10. Testing Strategy

### Unit Tests (where applicable)
- Village data serialization/deserialization
- Reputation calculation formulas
- Technology prerequisite validation

### Integration Tests
- Full chain: Quest → Reputation → Tech → Automation → Growth
- Multiplayer sync: Two players, one village

### Manual QA Checklist
- [ ] New village spawns, baseline needs met
- [ ] Player completes quest → reputation increases → new trades
- [ ] Research completes → building unlocks
- [ ] Production chain runs without intervention
- [ ] Village exceeds capacity → happiness drops → emigration
- [ ] Neglected village converts → bandit raids spawn

---

## 11. Reference Mods

For implementation patterns:
- **MineColonies** (village building/survival)
- **Thaumcraft** (tech tree browser design)
- **Tinkers' Construct** ( crafting stations with GUIs)
- **Create** (visual automation chains - aspirational)

---

## Appendix A: Glossary

- **Capability**: Forge/Neoforge system for attaching data to entities/block entities
- **DeferredRegister**: Registration pattern for mod content
- **Point of Interest (POI)**: Minecraft system for villager job sites
- **Tech Tree**: Hierarchical unlock system
- **Work Order**: Player-defined production task

---

## Appendix B: File Structure

```
src/main/java/com/villagecraft/
├── VillageCraft.java           # Main mod class
├── api/                        # Public API for other mods
├── capabilities/               # Data attachment system
│   ├── reputation/
│   ├── village_data/
│   └── technology/
├── block/                      # Block definitions
├── entity/                     # Villager AI, caravan, bandit
├── gui/                        # Screen implementations
├── item/                       # Item definitions
├── network/                    # Packet definitions
├── quests/                     # Quest system
├── village/                    # Village data, lifecycle
└── util/                       # Helper classes

src/main/resources/
├── assets/villagecraft/        # Textures, models, sounds
├── data/villagecraft/          # Recipes, advancements, tags
├── META-INF/
│   └── mods.toml               # Mod metadata
└── pack.mcmeta
```

---

*End of Document — Ready for Review*