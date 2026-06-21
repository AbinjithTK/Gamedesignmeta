# Production Plan: Resurrection Protocol
### Version 2.0 | June 2026 | Competition Submission

---

## Document Info

| Field | Value |
|-------|-------|
| **Engine** | Unity 2023 LTS (URP) |
| **Timeline** | 44 weeks (11 months) to soft launch |
| **Peak Team** | 13 people |
| **MVP Philosophy** | If a tester says "I don't know what to do next" — we've failed |
| **Document Status** | Final — Competition Ready |

---

## 1. MVP Definition

### What MVP Proves

One thing: **the player always has something fun to do, and the world visibly responds to their work.**

### MVP Scope

| Feature | Why It's In MVP | Success Criteria |
|---------|-----------------|-----------------|
| Glass Plains zone (full) | Teaches everything, proves FTUE | 80%+ testers craft within 90s |
| Underground Caves (partial) | First exploration payoff | 80%+ testers find cave without help |
| 8 resource types | Enough variety for crafting decisions | Players make 3+ meaningful choices |
| 15 craftable items | Always something new to build | Never stuck for more than 60 seconds |
| 5 buildable structures | Base feels real and useful | Testers feel ownership |
| 1 drone type | Automation proves powerful | "I want more drones" feedback |
| Research Lab + 6 projects | "What does this do?" loop | Testers use lab without prompting |
| Scanner tool | Drives exploration naturally | 100% of testers use scanner |
| Energy Budget system | Resource decisions from day 1 | Players choose between power sinks |
| First terraform (water + 1 plant) | Planet responds to you | Emotional reaction visible in testers |
| 1 creature (Glass Beetle from DNA) | Life revival tease | "Can I get more?" feedback |
| 3 memory chips | Story breadcrumbs | Testers ask questions about the world |
| Discovery Queue system | No dead moments ever | 0 testers idle for >90 seconds |
| Offline collection (drones work while away) | Reason to come back | >50% return within 24 hours |

### What's NOT in MVP

| Feature | Phase | Reason |
|---------|:-----:|--------|
| Ocean, Mountain, Sky, Space zones | 3-5 | Need full tech tree first |
| Full creature system (25+ species) | 4 | Biology needs ecosystem to support |
| Vehicles (Rover, Sub, Jetpack, Rocket) | 3-5 | Need zones to drive them |
| Weather control | 4 | Requires atmosphere system |
| Full automation chains | 3 | Complexity after core proven |
| DNA combining / hybrids | 5 | Endgame feature |
| Living Time system | 3 | Needs player data to tune |
| World Consciousness | 4-5 | Late-game surprise |
| Season Pass / cosmetics shop | 6 | Monetization after retention proven |
| Meta Horizon VR version | Post-launch | Platform expansion |
| Multiplayer (cooperative restoration) | Post-launch | Needs stable solo first |

---

## 2. Build Schedule

### Phase 1: Core Feel (Weeks 1-4)

**Goal:** Does mining, crafting, building feel GOOD? Is the 30-second loop fun without any art?

**Deliverables:**
- Grey-box Glass Plains (flat terrain, placeholder objects)
- Player movement + camera (smooth, responsive, 60fps)
- Tap-to-collect interaction with haptic + audio feedback
- Basic inventory system (max 20 slots, expandable later)
- Crafting system (recipe list → tap to craft → result)
- 5 tools: Pick, Scanner, Drill, Hammer, Collector
- Resource spawning across map (density passes)
- Build-placement system (snap grid + freeform option)
- Energy Budget prototype (sources vs sinks, visual indicator)
- Discovery Queue system (anti-idle alerts at 20/40/60 seconds)

**Playtest Protocol (5 kids age 10-14, 5 adults age 20-35):**

| Question | Pass Criteria |
|----------|:---:|
| Do they tap things without being told? | 8/10 |
| Do they figure out crafting alone? | 8/10 |
| Is picking stuff up satisfying? | 9/10 say yes |
| Do they craft first tool within 90 seconds? | 8/10 |
| Do they smile or show positive affect? | 7/10 |
| Can a 10-year-old play without help? | 10/10 |
| Are there any idle moments >60 seconds? | 0/10 |

**Team:** 1 Designer, 1 Programmer, 1 Tech Artist (3 people)

---

### Phase 2: The Loop + First Content (Weeks 5-10)

**Goal:** Full core loop working with production art. First external playtests.

**Deliverables:**
- Final art: Glass Plains environment, lighting, skybox (purple gradient)
- Prometheus character model + 8 animations (walk, mine, build, scan, collect, idle, craft, discover)
- Smelter, Workbench, Storage, Research Lab (modeled + functional)
- Research system (insert item → 30-second timer → result + fanfare)
- Scanner mechanic (point at things → info appears → journal logs)
- Underground Cave zone (first 50% — crystals, ore veins, ancient machine)
- Sound effects for ALL interactions (tap, craft, mine, build, discover, unlock)
- Discovery Journal UI (grid that fills in, completion %, tap for info)
- 15 crafting recipes with clear material icons
- First drone: build, assign, watch it work, collect deliveries
- Energy Budget UI (power bar showing generation vs consumption)
- Session end hooks (world anticipation forecast, progress snapshot)
- Emotional micro-loop markers (sensory feedback at every transition)

**Playtest Protocol (20 external testers, mixed ages, 30 minutes each):**

| Question | Pass Criteria |
|----------|:---:|
| Do testers find the cave on their own? | 16/20 |
| Do they build Research Lab without prompting? | 14/20 |
| After 30 min: "Do you want to keep playing?" | 16/20 say yes |
| Idle moments >90 seconds? | 0/20 |
| Can they explain the game to a friend in 1 sentence? | 16/20 |
| Do they mention the plant/terraform moment specifically? | 12/20 |
| Discoveries per 10 minutes? | 5+ average |

**Team adds:** +1 Environment Artist, +1 Animator, +1 Sound Designer, +1 UI Designer (7 people total)

---

### Phase 3: Expansion + Automation (Weeks 11-18)

**Goal:** Multiple zones. Automation feels powerful. The world gets BIG.

**Deliverables:**
- Underground Caves zone (complete — machine repair, locked tunnels, fossils)
- Green Valley zone (player-created — grows as they terraform)
- Deep Core zone (lava rivers, rare metals, geothermal)
- Rover vehicle (3x exploration speed)
- 3 drone types: Mining, Scout, Builder
- Scout Drone discovery system (returns with anomaly reports)
- Drone patrol routes (visual path on map, set and forget)
- Production chains: Mine → Smelt → Craft (automated with conveyors)
- Water system: pump, pipes, sprinklers, rivers (visual flow)
- Plant system: 10 types, 4 growth stages each, spreading mechanics
- Sky color system (changes as atmosphere improves — purple → gray → blue)
- 5 creatures (DNA → Lab → Incubate → Release → Behave)
- Creature behavior system (wander, eat, interact, help player, personality variance)
- Creature emotional attachment (imprinting, naming, milestones)
- Terrain modification (dig, flatten, raise)
- Living Time system v1 (daily consistency bonuses, return creature)
- Energy Budget expanded (more sources, more sinks, meaningful daily choices)

**Playtest Protocol (50 testers, 3-day play period):**

| Question | Pass Criteria |
|----------|:---:|
| Do players notice sky color change? | 30/50 |
| Is automation satisfying (not confusing)? | 40/50 |
| After 3 days, still finding new stuff? | 40/50 |
| Do they name their creatures? | 35/50 |
| "Nothing to do" feedback? | <5% |
| Day 1 return rate? | >50% |
| Day 3 return rate? | >30% |

**Team adds:** +1 AI Programmer, +1 Backend Engineer (9 people total)

---

### Phase 4: Full World + Depth (Weeks 19-28)

**Goal:** All zones accessible. Full creature ecosystem. Research tree complete. World Consciousness introduced.

**Deliverables:**
- Ocean zone (submarine, underwater ruins, coral, deep creatures)
- Mountain zone (glider → jetpack progression, observatories, weather stations)
- Full weather system (rain, storms, clear skies — tied to terraform progress)
- Advanced research tree (50+ total projects, combo system)
- 20 creature species (full ecosystem: food chains, habitats, behaviors)
- Creature habitats (buildable terrariums, ponds, forests for specific creatures)
- DNA combining system (hybrid creatures, variable results)
- Base expansion (multi-level, decorations, organization tools)
- Ancient machine storyline (5 machines → repair each → major tech unlock)
- Dynamic events (meteor showers, creature migrations, storm reveals)
- Map system (explored/unexplored, resource locations, drone routes visible)
- Prometheus Paradox stance meter (shifts based on discoveries)
- World Consciousness system (subtle environmental responsiveness)
- 30+ achievements/milestones with visible rewards
- Full Accessibility suite (colorblind, one-hand, simple mode, motor accommodation)

**Playtest Protocol (200 testers, 7-day period):**

| Question | Pass Criteria |
|----------|:---:|
| At hour 10, still discovering? | 80% yes |
| Creature ecosystems feel alive? | 70% yes |
| Research tree clear? Know what to aim for? | 80% yes |
| Day 7 retention? | >20% |
| Average session length? | 12+ minutes |
| World Consciousness noticed? | 40% (should be subtle) |

**Team adds:** +1 QA, +1 Data Analyst (11 people total)

---

### Phase 5: Endgame + Polish (Weeks 29-36)

**Goal:** Sky and Space zones complete. Full transformation visible. Everything polished to ship quality.

**Deliverables:**
- Floating Islands zone (anti-gravity, sky creatures, vertical building)
- Space Debris zone (rocket, satellites, alien signal, story conclusion)
- Full sky transformation journey (purple → gray → hazy → blue → alive)
- The Prometheus Paradox: final choice implementation (both endings)
- Full World Consciousness arc (inert → coincidences → undeniable → alive)
- Challenge zones (optional: timed runs, puzzle areas, rare rewards)
- Full sound design pass (ambient per zone, adaptive music, transitions)
- Performance optimization (30fps stable on low-end, 60fps on mid+)
- Tutorial refinement (zero text — all contextual, all learned by doing)
- Complete accessibility testing and certification
- Bug fixing + balance pass (resource rates, discovery spacing, energy curves)
- Localization (10 languages, RTL support, cultural sensitivity pass)

**Team adds:** +2 QA contractors (13 people total, peak)

---

### Phase 6: Soft Launch (Weeks 37-44)

**Goal:** Real players. Real data. Tune everything before global.

**Activities:**
- Soft launch in 3 markets (Canada, Philippines, Netherlands)
- Full analytics live (all events tracked, dashboards running)
- Cosmetic shop (Prometheus skins, building themes, creature colors)
- Season Pass v1 (30 tiers, free + paid tracks)
- Push notifications (respectful: "Your drone found something cool!")
- Daily discovery system live (one new thing per real-world day)
- Balance tuning from real data (fix drop-off points, dead zones)
- A/B testing (6 tests: discovery density, drone timing, sky speed, research timers, first creature timing, base building style)
- Prep for global launch

**Kill Criteria (Must fix before global):**

| Signal | Threshold | Action |
|--------|:---------:|--------|
| Day 1 retention | <35% | Rebuild FTUE |
| Crash rate | >1% | Emergency engineering |
| "Boring" / "nothing to do" reviews | >5% | Add content density |
| Average session | <6 minutes | Audit engagement loop |
| Energy/power complaints | >10% | Rebalance economy |

---

## 3. Analytics Implementation

### Event Taxonomy

```
ENGAGEMENT EVENTS:
─────────────────
- item_collected(item_type, zone, time_since_last_collect, rarity)
- item_crafted(recipe, materials_used, time_since_last_craft, tech_level)
- building_placed(building_type, zone, base_size, energy_budget_remaining)
- zone_entered(zone_name, time_since_game_start, tools_equipped)
- tool_used(tool_type, target, zone, duration)

DISCOVERY EVENTS:
─────────────────
- new_material_found(material_type, zone, total_discovery_count, session_discovery_count)
- creature_discovered(creature_type, zone, method)
- creature_revived(creature_type, total_creatures, name_given)
- creature_milestone(creature_id, milestone_type, days_alive)
- blueprint_found(blueprint_id, zone, completion_fraction)
- memory_chip_found(chip_id, zone, story_beat_number)
- research_completed(project_id, result_type, combo_used)
- zone_unlocked(zone_name, hours_played, tech_level)

TERRAFORM EVENTS:
─────────────────
- plant_placed(plant_type, location, total_plants)
- water_created(volume, location, total_water_coverage)
- sky_color_changed(new_stage, hours_played, terraform_actions_total)
- creature_released(creature_type, habitat_type, ecosystem_size)
- soil_status_changed(location, from_state, to_state)

RETENTION EVENTS:
─────────────────
- session_start(time_since_last_session, first_action_taken)
- session_end(duration, last_action, active_goals_count, discoveries_this_session)
- drone_collection_on_return(items_collected_offline, time_offline)
- daily_discovery_claimed(streak_length, discovery_type)
- world_anticipation_shown(forecast_type, player_returned_for_it)
- one_more_thing_triggered(accepted_or_quit, signal_type)

ECONOMY EVENTS:
───────────────
- energy_budget_state(generation, consumption, deficit_or_surplus)
- resource_decision(chose_A_over_B, context, tech_level)
- storage_full(zone, last_action_before_full)

PROBLEM SIGNALS:
────────────────
- idle_time(duration_seconds, zone, last_action) ← RED FLAG if >60s
- discovery_queue_triggered(trigger_level, zone, intervention_type)
- same_zone_stuck(zone, time_in_zone, no_new_discoveries)
- inventory_full_no_action(duration)
- quit_after_confusion(last_5_actions_before_quit)
- energy_budget_zero(duration_at_zero, buildings_paused)
```

### Key Dashboards

**Dashboard 1: Engagement Density (Real-Time)**

| Metric | Good | Needs Work | Failing |
|--------|:----:|:----------:|:-------:|
| Discoveries per 10 min | 5+ | 3-4 | <3 |
| Crafts per 10 min | 2+ | 1-2 | <1 |
| Idle time per session | <5% | 5-10% | >10% |
| Discovery Queue triggers/session | <2 | 2-4 | 5+ (too many = not enough content) |

**Dashboard 2: Progression Flow**

| Day | Zone Target | Tech Level | Creatures | Terraform |
|:---:|-------------|:----------:|:---------:|-----------|
| Day 1 | Caves entered | 2 (Iron) | 1 beetle | Water + 1 plant |
| Day 3 | Valleys + Caves done | 3 (Electric) | 3-5 | Small forest |
| Day 7 | Ocean or Mountain started | 4 (Crystal) | 8-10 | Visible world change |
| Day 14 | Sky clearing visible | 5 (Quantum) | 15+ | Multiple biomes |
| Day 30 | Space accessible | 5-6 | 20+ | World transformed |

**Dashboard 3: Retention Cohorts**

| Return Trigger | % of Returns | If Low → |
|---------------|:---:|---|
| Collect drone deliveries | 35% | Make deliveries more exciting |
| Check research results | 25% | Add completion notification |
| Explore new area | 20% | World is compelling (good) |
| Plant/terraform | 10% | Building satisfaction (good) |
| Daily discovery | 8% | Increase daily event quality |
| Immediately quit | 2% | Investigate last session for frustration |

**Dashboard 4: Dead Moment Alert**

Real-time: if >5% of players idle >60 seconds in same zone → alert.  
Response: Check density → add scanner ping / drone alert / visible object.

### A/B Tests (First 6)

| Test | Variants | Success Metric |
|------|----------|----------------|
| Discovery density | 1 per 60s vs 1 per 90s vs 1 per 120s | D3 retention |
| Drone unlock timing | Minute 20 vs 25 vs 30 | "Want more" feedback rate |
| First creature timing | Minute 25 vs 35 vs 45 | D1 retention |
| Sky change speed | Noticeable daily vs every 3 days | Screenshot/share rate |
| Research timers | 15 sec vs 30 sec vs 60 sec | Flow state maintenance |
| Energy budget tightness | Tight (50% surplus) vs Loose (100% surplus) | Decision engagement |

---

## 4. Technical Architecture

### Engine: Unity 2023 LTS (URP)

**Why:** Best mobile performance (URP), strong VR support (Meta Quest), proven asset ecosystem, team familiarity.

### System Architecture

```
┌─────────────────────────────────────────────────────┐
│                    GAME CLIENT                        │
├──────────┬───────────┬───────────┬──────────────────┤
│ Zone     │ Crafting  │ Research  │ Terraform        │
│ Manager  │ System    │ System    │ System           │
├──────────┼───────────┼───────────┼──────────────────┤
│ Creature │ Drone     │ Build     │ Energy Budget    │
│ AI       │ System    │ System    │ Manager          │
├──────────┼───────────┼───────────┼──────────────────┤
│ Discovery│ Session   │ Living    │ World            │
│ Queue    │ Manager   │ Time      │ Consciousness    │
├──────────┴───────────┴───────────┴──────────────────┤
│              CORE ENGINE (Unity URP)                  │
├─────────────────────────────────────────────────────┤
│              SAVE SYSTEM (Delta + Cloud)              │
└─────────────────────────────────────────────────────┘
                    ↕ Cloud Sync
┌─────────────────────────────────────────────────────┐
│                     BACKEND                           │
├──────────────┬──────────────┬───────────────────────┤
│ Save Storage │ Analytics    │ Push Notifications     │
│ (PlayFab)    │ (Firebase →  │ (Firebase Cloud       │
│              │  BigQuery)   │  Messaging)            │
└──────────────┴──────────────┴───────────────────────┘
```

### Performance Targets

| Device Category | Target FPS | Max Visible Objects | Draw Distance | Examples |
|----------------|:---:|:---:|---|---|
| Low-end | 30 stable | 100 | Medium | iPhone SE, Galaxy A14 |
| Mid-range | 60 | 250 | Full | iPhone 12, Galaxy S21 |
| High-end | 60 | 500+ | Maximum | iPhone 15, Galaxy S24 |
| Meta Quest 3 | 72-90 | 200 | Full | Quest 3, Quest 3S |

### Technical Solutions

| Challenge | Solution | Phase |
|-----------|----------|:-----:|
| Many world objects (plants, creatures, buildings) | Object pooling + LOD + GPU instancing for vegetation | 1 |
| Sky color real-time change | Pre-computed gradient LUT, cheap interpolation | 2 |
| Creature AI (25+ species) | Simple state machines (wander, eat, flee, sleep, help) — NOT complex AI | 3 |
| Vegetation growth | Growth stages as mesh swaps (4 meshes per plant, not real-time deformation) | 3 |
| Large world (8 zones) | Zone streaming — only active zone + neighbors loaded | 3 |
| Offline progression | Timestamp-based calculation on session start, server-validated | 3 |
| Save data (complex world state) | Delta saves — only changed data since last save. Auto-backup every 5 min. | 2 |
| Energy Budget system | Event-driven recalculation (not per-frame). UI updates on change only. | 1 |
| Discovery Queue | Timer-based background check every 10 seconds. Lightweight. | 1 |
| World Consciousness | Scripted trigger points tied to terraform %. Not real AI. | 4 |
| VR performance | Fixed foveated rendering, aggressive LOD, reduced particle counts | 5 |

---

## 5. Risk Register

| Risk | Impact | Likelihood | Mitigation | Owner |
|------|:------:|:----------:|-----------|-------|
| Players get bored (not enough discoveries) | Critical | Medium | Density rule: something new every 90s. Discovery Queue system as safety net. Test at every phase. | Designer |
| Too confusing for kids | High | Medium | Test with actual kids every phase. Simplify until 10-year-old succeeds. Zero text tutorials. | Designer |
| Performance on old phones | High | High | Performance budget from day 1. Profile weekly. Zone streaming. LOD aggressive. | Programmer |
| Scope too big (8 zones) | High | High | Each zone is separate milestone. Ship zones 1-3 first. Later zones are expansions. | Producer |
| Creatures feel lifeless | Medium | Medium | Focus on personality variance + 5 good behaviors over 50 species. Quality > quantity. | AI Programmer |
| Energy budget frustrating | Medium | Medium | Default to generous. A/B test tightness. Nothing ever BREAKS from low power. | Designer |
| Terraforming too slow to notice | High | Medium | A/B test speed. Default FASTER. Sky change visible within 2-3 sessions. | Designer |
| Save corruption | Critical | Low | Triple redundancy: local + cloud + auto-backup. Rollback to last-good on corruption. | Backend |
| World Consciousness feels random (not intentional) | Medium | Medium | Tie ALL consciousness events to specific terraform % thresholds. Nothing random. | Designer |
| Living Time feels manipulative | Medium | Low | All effects are POSITIVE (never punish absence). Transparent in settings. | Designer |
| VR motion sickness | High | Medium | Teleport + snap turn defaults. Comfort vignette. All optional. | Programmer |
| Monetization perceived as unfair | High | Low | Cosmetic ONLY. No gameplay advantage. Season pass has strong free tier. | Producer |

---

## 6. Team Structure

| Role | Count | Joins | Key Responsibility |
|------|:-----:|:-----:|-------------------|
| Game Designer / Director | 1 | Phase 1 | Vision, balance, pacing, player experience |
| Producer | 1 | Phase 1 | Schedule, scope, risk management |
| Systems Programmer | 1 | Phase 1 | Core loop, crafting, energy, save system |
| Tech Artist | 1 | Phase 1 | Particles, feedback, shaders, performance |
| Environment Artist | 1 | Phase 2 | Zones, terrain, props, lighting |
| Character/Creature Artist | 1 | Phase 2 | Prometheus, 25 creatures, animations |
| Animator | 1 | Phase 2 | All character/creature/machine animations |
| Sound Designer | 1 | Phase 2 | SFX, adaptive music, ambient |
| UI/UX Designer | 1 | Phase 2 | All interfaces, accessibility, VR UI |
| AI Programmer | 1 | Phase 3 | Creature behaviors, drones, Discovery Queue |
| Backend Engineer | 1 | Phase 3 | Save, analytics pipeline, push notifications |
| QA Lead | 1 | Phase 3 | Test plans, regression, compatibility |
| Data Analyst | 1 | Phase 4 | Dashboards, A/B tests, retention analysis |

**Peak team: 13 people | Timeline: 44 weeks to soft launch**

---

## 7. Post-Launch Roadmap

| When | Content | Why |
|------|---------|-----|
| +2 weeks | Balance patch (resource rates, density, energy curves) | Fix data-identified dead spots |
| +1 month | "Deep Core" expansion (full zone) | New area for engaged players |
| +2 months | 5 new creatures + ecosystem events | Fresh content for returners |
| +3 months | Base decoration + photo mode + sharing | Creative expression, viral |
| +4 months | Challenge mode (timed runs, leaderboards) | Competitive layer for older players |
| +6 months | "Floating Islands" expansion (full zone) | Major content drop |
| +8 months | Creature Creator (full hybrid system) | Deep engagement for dedicated players |
| +10 months | Co-op mode (Cooperative Restoration — visit/help friend's planet) | Social layer |
| +12 months | Meta Horizon VR version | Platform expansion |
| +14 months | "Space" expansion + story conclusion | Complete the narrative |

---

## 8. Success Criteria

The game succeeds when:

1. **Players always have something to do.** Zero "dead moment" complaints in reviews.
2. **Kids can play it.** A 10-year-old understands everything in 2 minutes.
3. **The world transforms visibly.** Players screenshot their planets and share them.
4. **People keep coming back.** Day 7 retention >25%.
5. **4.5+ star rating.** Reviews say "addictive," "always something new," "can't put it down."
6. **The planet feels alive.** Players express emotional connection to their world.

### The One-Number Metric

> **Discoveries per 10 minutes of play = 5+**

Everything we build serves this number. If players find 5+ new things every 10 minutes — material, recipe, creature, area, story bit, world change — the game is working.
