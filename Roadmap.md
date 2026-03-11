# VillageCraft - Product Requirements Document (PRD)
**Option A: Full Vision**

**Version:** 1.0
**Date:** March 11, 2026
**Author:** Spock (CTO, Wembassy)
**Target:** Minecraft Forge 1.20.1+

---

## Executive Summary

### Goal
Create a deep, autonomous village simulation mod for Minecraft that transforms passive villages into dynamic societies with player-driven reputation systems, technology progression, production automation, diplomatic relationships, and emergent gameplay including potential decline into banditry.

### Current State
VillageCraft is 25% complete with scaffolding (40+ professions, blocks, items) but no core gameplay loop. Critical bugs block playability: AI goals are empty, data persistence is broken.

### Scope
**Timeline:** 6-9 months (part-time development)
**Effort:** High (major mod release)

---

## Definition of Done (DoD)

**For each feature in this PRD, "done" means:**

| Requirement | Description |
|-------------|-------------|
| **1. Branch Created** | Feature branch exists: `feature/<feature-name>` (e.g., `feature/ai-goals`, `feature/reputation-system`) |
| **2. Tests Defined** | Unit tests and integration tests exist for the feature. All tests pass. Coverage target: 70%+ for new code |
| **3. Error-Free Code** | No compilation errors. No runtime exceptions. Mod loads and runs without issues |
| **4. Assets Complete** | All required graphical assets (textures, models) and sound assets (if applicable) are included and properly referenced |
| **5. Documentation Complete** | Feature documented: code comments, JavaDoc, in-game tooltips, and/or wiki update |
| **6. GitHub Workflow** | Branch pushed to GitHub. PR created with description, linked to related issues. PR passes review |

**Additional Requirements:**
- Code follows existing project style and conventions
- Feature works in both single-player and multiplayer (if applicable)
- No breaking changes to existing features (backward compatible)
- Performance acceptable (no FPS drops >10% during feature use)

**Definition of Done Checklist Template:**
```
[ ] Branch: feature/<feature-name> created from master
[ ] Tests: Unit tests written and passing
[ ] Code: Compiles without errors, runs without crashes
[ ] Assets: Textures/models/audio included
[ ] Docs: Code commented, feature documented
[ ] GitHub: Branch pushed, PR created
[ ] Review: PR approved and ready to merge
```

---

## 1. GOAL

**One Sentence:**
Transform Minecraft villages from static trade posts into living, autonomous societies where players can become mayors, traders, or raiders across interconnected villages with technology progression, economic simulation, and emergent social dynamics.

---

## 2. INPUTS & OUTPUTS

### 2.1 Player Inputs

| Input Type | Format | Description |
|------------|--------|-------------|
| **Reputation Actions** | Integer delta | Trading (+rep), quests (+rep), stealing (-rep), attacking (-rep) |
| **Village Commands** | Right-click GUI | Assign professions, set work zones, declare policies |
| **Research Selection** | Tech tree UI | Choose research from unlocked branches |
| **Diplomatic Actions** | Embassy UI | Trade agreements, alliances, declarations of war |
| **Mission Progress** | Delivery/Build events | Complete objectives to advance tiers |
| **Resource Supply** | Inventory transfer | Feed villagers, supply buildings, trade goods |

### 2.2 Configuration Inputs

| Config | Default | Purpose |
|--------|---------|---------|
| `villageTickRate` | 20 ticks | How often village AI updates |
| `reputationDecay` | 0.1/day | Passive reputation loss for inactivity |
| `hungerRate` | 10/day | Food consumption per villager |
| `growthThreshold` | 100% | Food surplus needed for new villagers |
| `maxVillages` | 50 | Per-world village limit |
| `npcVillageChance` | 30% | Chance of autonomous village spawn |

### 2.3 Data Outputs

| Output | Format | Storage |
|--------|--------|---------|
| **World Data** | SQLite | `world/data/villagecraft.db` |
| **Player Reputation** | JSON/NBT | Player data compound |
| **Village State** | Binary blob | WorldSavedData + per-chunk |
| **Quest Progress** | JSON | Server-side tracking |
| **Tech Tree** | JSON | World-level persistence |

### 2.4 Player-Facing Outputs

| Output | Format | Display |
|--------|--------|---------|
| **Reputation UI** | Screen overlay | Bar with tier name + progress |
| **Village Info** | GUI Panel | Population, needs, production rates |
| **Research Progress** | Tech tree | Locked/available/completed nodes |
| **Mission Tracker** | Quest log | Current objectives + rewards |
| **Diplomacy Map** | World map | Village locations + relationships |
| **Happiness Particles** | Visual FX | Icons above villagers (sleep, food, social) |

---

## 3. ACCEPTANCE CRITERIA

### 3.1 Release Criteria (Must Pass)

| ID | Criteria | Measurement |
|----|----------|-------------|
| AC-01 | AI Villagers perform tasks | 90%+ of villagers actively working within 5 minutes of assignment |
| AC-02 | Progress persists across saves | All village data loads correctly, 0% loss on world reload |
| AC-03 | Profession progression functional | Player can upgrade 5+ villagers through full chains (Worker->Tier 2->Tier 3) |
| AC-04 | Basic economy functional | Resources flow from gatherers->crafters->finished goods |
| AC-05 | Reputation system responsive | Player actions reflect in reputation within 1 action (no delay) |
| AC-06 | Tech research complete cycle | Player can queue, fund, and complete a research project |
| AC-07 | Autonomous NPC villages spawn | 3+ autonomous villages generate in fresh world |
| AC-08 | Inter-village trade functional | Resources move between allied villages |
| AC-09 | Mission system progression | Player completes Hub 1->2, unlocks appropriate content |
| AC-10 | Bandit conversion working | At least one village converts to bandits and behaves hostilely |

### 3.2 Quality Criteria (Should Pass)

| ID | Criteria | Target |
|----|----------|--------|
| QC-01 | No crashes in 8-hour play session | <1 crash per player-week |
| QC-02 | Performance with full village | 60 FPS with 50 villagers active |
| QC-03 | Balance progression | First Hub takes 2-4 hours of gameplay |
| QC-04 | Documentation | All features documented in in-game book |
| QC-05 | Multiplayer sync | Reputation/states sync across clients (within 5 seconds) |

---

## 4. FEATURE 1: PLAYER-TO-VILLAGE REPUTATION

### 4.1 Description
A dynamic reputation system creating meaningful relationship depth between player and village.

### 4.2 Reputation Tiers

| Tier | Range | Effects |
|------|-------|---------|
| **Hostile** | -100 to -50 | Guards attack on sight, no trading, raiders summoned |
| **Unfriendly** | -50 to -25 | Trades cost 50% more, no quests, wary guards |
| **Neutral** | -25 to +25 | Basic trades, standard prices |
| **Friendly** | +25 to +50 | Better trades (-20%), quest access, lodgings |
| **Honored** | +50 to +100 | Enhanced items unlocked, housing available, tax discount |
| **Exalted** | +100+ | Unique items, Mayor title eligibility, custom buildings |

### 4.3 Reputation Modifiers

| Action | Delta | Frequency |
|--------|-------|-----------|
| Successful trade | +1 to +5 | Per trade |
| Complete quest | +10 to +25 | Per quest |
| Defend village | +25 | Per raid repelled |
| Steal from chest | -10 | Per incident |
| Kill villager | -50 | Per villager |
| Attack village | -100 | One-time |
| Fail quest | -5 | Per failure |

### 4.4 Enhanced Items System

| Item Type | Minimum Rep | Tier |
|-----------|-------------|------|
| Masterwork Tools | Friendly | Iron/Diamond with +20% efficiency |
| Enchanted Armor | Honored | Pre-enchanted Protection II+ |
| Unique Blocks | Honored | Chiseled variants, stained glass patterns |
| Legendary Weapons | Exalted | Named items with custom lore |
| Building Schematics | Exalted | Large structures (castle parts) |

### 4.5 Acceptance Criteria

| ID | Criteria |
|----|----------|
| REP-01 | Reputation changes reflect within 1 second of action |
| REP-02 | UI displays current tier with progress bar to next tier |
| REP-03 | Items above current tier are hidden in trade GUI |
| REP-04 | Enhanced items show custom lore indicating they're "blessed" by village |
| REP-05 | Hostile reputation causes guards to aggro on sight |

---

## 5. FEATURE 2: TECHNOLOGY/RESEARCH SYSTEM

### 5.1 Description
A technology tree unlocking new professions, buildings, and capabilities through research investment.

### 5.2 Tech Branches

| Branch | Focus | Unlock Examples |
|--------|-------|-----------------|
| **Agriculture** | Farming efficiency | Beekeeping, irrigation, fertilizer |
| **Architecture** | Building capabilities | Multi-story, decorative materials, blueprints |
| **Military** | Combat superiority | Siege weapons, fortifications, advanced armor |
| **Industry** | Production automation | Conveyor belts, power systems, factories |
| **Arcane** | Magic integration | Enchantment boosting, golem creation, portals |

### 5.3 Research Mechanics

To Research:
1. Have Research Bench (crafted by Architect)
2. Assign Librarian/Learned professions
3. Provide resources (Paper, Books, Emeralds)
4. Wait time (configurable: minutes to hours)
5. Optional: boost speed with player interaction

### 5.4 Research Points Generation

| Source | Points/Tick | Notes |
|--------|-------------|-------|
| Basic Librarian | 0.1 | Standard researcher |
| Veteran Librarian | 0.3 | Faster research |
| Scholar (new profession) | 0.5 | Post-update profession |
| Enchanted Books | +50 | Consumable boost |
| Ancient Tomes | +200 | Rare consumable |

### 5.5 Acceptance Criteria

| ID | Criteria |
|----|----------|
| RES-01 | Research bench has GUI showing available/locked/completed tech |
| RES-02 | Research progress persists across saves |
| RES-03 | Completed tech unlocks appropriate content (recipes, professions) |
| RES-04 | Research speed scales with researcher quality (Librarian -> Scholar) |
| RES-05 | Branch prerequisites enforced (can't skip Irrigation for Beekeeping) |

---

## 6. FEATURE 3: AUTOMATION LOOPS & CRAFTING CHAINS

### 6.1 Description
Deep production chains requiring multiple professions to complete complex goods.

### 6.2 Production Chain Example

Steel Tool Production:
1. Miner -> Iron Ore
2. Miner -> Coal
3. Blast Furnace -> Steel Ingot
4. Blacksmith -> Rough Tool Head  
5. Enchanter -> Enchanted Tool Head
6. Carpenter -> Tool Handle (Wood + Leather)
7. Blacksmith -> Masterwork Steel Pickaxe

**Quality Tiers:**
| Tier | Quality | Requirements |
|------|---------|--------------|
| Rough | 80% durability | Any blacksmith |
| Standard | 100% durability | Level 2+ blacksmith |
| Good | 120% durability | Level 3+ blacksmith, quality materials |
| Masterwork | 150% durability | Level 4+, rare materials, enchanter blessing |
| Legendary | 200% durability + bonus | Exalted reputation, quest reward, unique |

### 6.3 Acceptance Criteria

| ID | Criteria |
|----|----------|
| CHAIN-01 | 5-step production chain completes without player intervention |
| CHAIN-02 | Transport system moves items from A to B (100% reliability) |
| CHAIN-03 | Hauler AI doesn't get stuck on simple obstacles (95%+ success) |
| CHAIN-04 | Quality tier visibly affects item stats and durability |
| CHAIN-05 | Bottlenecks identified and shown in Village Manager GUI |

---

## 7. FEATURE 4: MISSION SYSTEM

### 7.1 Description
Tiered objectives guiding player progression, unlocking content through completion.

### 7.2 Hub Structure

**Hub 1: Foundation (Tutorial)**
| Mission | Objective | Reward |
|---------|-----------|--------|
| First Steps | Spawn Village, talk to Mayor | Tool set, starter house |
| Gatherer | Collect 64 wood, 64 stone | Hauler assignment |
| First Profession | Upgrade Worker to Farmer | Farm plot, seeds |
| Shelter | Build 5 houses | New villagers spawn |
| Storage | Build Warehouse | Storage system tutorial |
| Trade | Complete 10 trades | Merchant unlocked |

### 7.3 Acceptance Criteria

| ID | Criteria |
|----|----------|
| MISSION-01 | Hub 1 completable in 2-4 hours by new player |
| MISSION-02 | Objectives show progress counters (X/Y format) |
| MISSION-03 | Rewards unlock appropriately (no premature access) |
| MISSION-04 | Side quests generate daily with variety |
| MISSION-05 | Mission log persists across sessions |

---

## 8. FEATURE 5: AUTONOMOUS NPC VILLAGES

### 8.1 Description
Villages that operate independently of player as autonomous agents with their own priorities.

### 8.2 Inter-Village Reputation

**Reputation Range:** -100 to +100

| Range | Relationship | Effects |
|-------|--------------|---------|
| +80 to +100 | Allied | Free trade, military support, shared tech |
| +50 to +80 | Friendly | Trade bonuses, cooperative projects |
| +30 to +50 | Cordial | Standard trade, neutral stance |
| -30 to +30 | Neutral | Limited interaction |
| -50 to -30 | Rival | Trade tariffs, border disputes |
| -80 to -50 | Hostile | Embargo, sporadic raids |
| -100 to -80 | War | Open warfare, sieges, destruction |

### 8.3 Acceptance Criteria

| ID | Criteria |
|----|----------|
| NPC-01 | At least 5 autonomous villages spawn in 5000x5000 block test world |
| NPC-02 | Villages grow without player intervention (buildings + population) |
| NPC-03 | Inter-village trade occurs autonomously (verifiable in logs) |
| NPC-04 | War can break out between NPC villages (player observes conflict) |
| NPC-05 | Diplomatic UI allows player to negotiate with NPC leaders |
| NPC-06 | Villages respond to resource scarcity (e.g., food shortage -> unrest) |

---

## 9. FEATURE 6: NEEDS SYSTEM + BANDIT VILLAGES

### 9.1 Description
Villagers have individual and collective needs. Failure leads to decline and potential bandit conversion.

### 9.2 Individual Villager Needs Hierarchy

(Maslow-style, each layer requires the one below)

| Layer | Need | Satisfied By | Consequence of Deprivation |
|-------|------|--------------|---------------------------|
| **Physiological** | Food | Eating from village stock | Starvation -> Death |
| **Physiological** | Water | Drinking (if modded) | Thirst -> Debuffs |
| **Physiological** | Sleep | Bed access, night cycle | Sleep deprivation -> Slowdown |
| **Safety** | Shelter | Living in structure | Exposure -> Sickness |
| **Safety** | Security | Guard presence, walls | Fear -> Reduced efficiency |
| **Social** | Community | Interaction with villagers | Loneliness -> Depression |
| **Social** | Entertainment | Tavern visits, music | Boredom -> Unhappiness |
| **Esteem** | Purpose | Having assigned profession | Resentment |
| **Esteem** | Recognition | Reputation, titles | Low morale |
| **Self-Actualization** | Growth | Learning, promotions | Leaves village |

### 9.3 Decline States

Healthy Village
    -> Food shortage OR Happiness < 50%
Discontent (Warning state)
    - Slower work rates
    - Villagers complain (chat messages)
    -> Continued shortage OR Security drops
Unrest (Dangerous state)
    - Emigration (villagers leave)
    - Crimes increase (thefts)
    - Reduced trade efficiency
    -> Severe conditions maintained
Bandit Conversion (Catastrophic)
    - Remaining villagers become hostile
    - Village converts to bandit camp
    - Attacks traders and other villages
    - Can be reclaimed through conquest

### 9.4 Acceptance Criteria

| ID | Criteria |
|----|----------|
| NEEDS-01 | Individual villagers show need indicators (particles/icons) |
| NEEDS-02 | Starvation causes death (verifiable through testing) |
| NEEDS-03 | Village converts to bandits when conditions met (automated) |
| NEEDS-04 | Reclaiming bandit village is possible through combat |
| NEEDS-05 | Happiness affects work efficiency (speed variance visible) |
| NEEDS-06 | Migration events occur (villagers leave for better villages) |

---

## 10. TECHNICAL ARCHITECTURE

### 10.1 Data Layer

**Primary Storage: SQLite**
```
Database: world/data/villagecraft.db

Tables:
- villages (id, name, x, y, z, nation_id, happiness, resources)
- villagers (id, village_id, profession, level, happiness, hunger)
- player_reputation (player_uuid, village_id, score)
- inter_village_rep (village_a, village_b, score)
- tech_tree (world_id, tech_id, unlocked, points)
- quests (player_uuid, quest_id, progress, completed)
- production (source, dest, item, quantity, status)

NBT Backup:
- Critical state mirrored in WorldSavedData for recovery
```

**Rationale:** SQLite handles complex queries, scales better than NBT for large worlds.

### 10.2 Performance Targets

| Metric | Target | Worst Case |
|--------|--------|------------|
| Villagers ticked | <50 per frame | Batch over multiple frames |
| Database reads | 1/sec cached | Per-village cache |
| Memory per village | <10mb | Compress NBT |
| World load time | <5s | Lazy load villages |

---

## 11. PHASES & MILESTONES

### Phase 1: Foundation (Months 1-2)
**Goals:** Fix current bugs, establish core loop
**Features:**
- AI tick implementation (villagers work)
- Data persistence (SQLite integration)
- Worker profession fully functional
- Basic needs (food only)

**Deliverables:**
- Playable prototype with working villagers
- Save/load functional
- One complete profession chain

### Phase 2: Economy (Months 3-4)
**Goals:** Working production and trade
**Features:**
- Crafting chains (3-step minimum)
- Transport systems (haulers)
- Basic reputation system
- Enhanced items (2 tiers)

**Deliverables:**
- Production flow: Miner -> Smelter -> Blacksmith -> Tool
- Player can build and manage a village

### Phase 3: Progression (Months 5-6)
**Goals:** Content and depth
**Features:**
- Tech/Research system (1 full branch)
- Mission system (Hub 1-2)
- Player reputation complete
- 10 professions fully implemented

**Deliverables:**
- Meaningful progression arc
- Player can reach Hub 2
- Technology unlocks content

### Phase 4: World Simulation (Months 7-9)
**Goals:** Living world
**Features:**
- Autonomous villages (3+ types)
- Inter-village politics
- Needs system complete
- Bandit conversion working
- Full profession roster (40+)

**Deliverables:**
- v1.0 Release candidate
- All 6 feature systems operational
- Balance passes complete
- Documentation complete

---

## 12. RELEASE CRITERIA SUMMARY

| Feature | Criteria | Status |
|---------|----------|--------|
| AI | 90%+ villagers active | [ ] |
| Persistence | 0% data loss | [ ] |
| Professions | 5+ full chains | [ ] |
| Economy | Resource flows | [ ] |
| Reputation | Player-village functional | [ ] |
| Tech | 1 complete branch | [ ] |
| Automation | 5-step chain works | [ ] |
| Missions | Hub 1-2 playable | [ ] |
| NPC Villages | 5+ types spawn | [ ] |
| Politics | Alliances/wars work | [ ] |
| Needs | Happiness system | [ ] |
| Bandits | Conversion works | [ ] |

---

## 13. RISKS & MITIGATIONS

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| SQLite performance issues | Medium | High | Caching layer, batch operations |
| AI pathfinding bugs | High | Medium | Use vanilla pathfinding, test heavily |
| Scope creep | High | Medium | Phase 1: only core professions |
| Multiplayer sync issues | Medium | High | Server-authoritative, frequent testing |

---

**PRD END**

This document serves as the authoritative specification for VillageCraft Option A development. All features described herein constitute the full vision scope. Changes require PRD update and stakeholder approval.

Prepared by: Spock (CTO, Wembassy)
Date: March 11, 2026
