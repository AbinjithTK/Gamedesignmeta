# Production Plan: Resurrection Protocol

---

## 1. What We're Building (MVP)

The MVP proves one thing: **the player always has something fun to do.**

If a tester ever says "I don't know what to do next" — we've failed. If they say "I want to keep playing" after 15 minutes — we've succeeded.

### What's IN the MVP

| Feature | Why It Matters |
|---------|---------------|
| Glass Plains zone (full) | Starting area, teaches everything |
| Underground Caves zone (partial) | First exploration payoff |
| 8 resource types | Enough variety to make crafting interesting |
| 15 craftable items | Always something new to build |
| 5 buildable structures | Base feels real and useful |
| 1 drone type | Automation feels amazing |
| Research Lab + 6 projects | "What does this do?" loop |
| Scanner tool | Drives exploration naturally |
| First terraforming (water + 1 plant) | The planet responds to you |
| 1 creature (Cave Beetle from DNA) | Life revival tease |
| 3 memory chips | Story breadcrumbs (short, optional) |
| Offline collection (drones work while away) | Reason to come back |

### What's NOT in MVP (Build Later)

| Feature | When |
|---------|------|
| Ocean, Mountain, Sky, Space zones | Beta (Phase 3-4) |
| Full creature system (20+ species) | Beta (Phase 4) |
| Vehicles (Rover, Sub, Jetpack, Rocket) | Phase 3-5 |
| Weather control | Phase 4 |
| Full automation chains | Phase 3 |
| Creature combining / hybrids | Phase 5 |
| Multiplayer / sharing | Post-launch |
| Meta Horizon VR version | Post-launch |
| Monetization (cosmetics) | Soft launch |

---

## 2. Build Schedule

### Phase 1: Core Feel (Weeks 1-4)

**Goal:** Does mining, crafting, building feel GOOD? Is the loop fun without any art?

**What gets built:**
- Grey-box Glass Plains (flat terrain, placeholder rocks/scrap)
- Player movement + camera (smooth, responsive, 60fps target)
- Tap-to-collect interaction
- Basic inventory system
- Crafting system (recipe list → tap to make)
- 5 tools: Pick, Scanner, Drill, Hammer, Collector
- Resource spawning across the map
- Simple build-placement system (snap grid)

**Playtest questions:**
- Is picking stuff up satisfying? (Sound, feedback, speed)
- Is crafting clear? (Can a 10-year-old figure it out?)
- Does the player know what to do without ANY text tutorial?
- Do they want to keep picking things up?

**Team:**
- 1 Designer
- 1 Programmer
- 1 Tech Artist (particles/feedback)

---

### Phase 2: The Loop + First Content (Weeks 5-10)

**Goal:** Full core loop working with real art. First external playtests.

**What gets built:**
- Final art for Glass Plains (environment, lighting, skybox)
- Prometheus character model + animations (walk, mine, build, scan)
- Smelter, Workbench, Storage, Research Lab (modeled + functional)
- Research system (insert item → wait short time → get result)
- Scanner mechanic (point at things → info appears)
- Underground Cave zone (first 50% — crystals, ore veins, ancient machine)
- Sound effects for ALL interactions (tap, craft, mine, build, discover)
- Discovery Journal UI (simple grid that fills in)
- 15 crafting recipes with clear material icons
- First drone: build it, assign it, watch it work

**Playtest questions:**
- Do testers find the cave on their own? (No arrow needed?)
- When they find crystal ore, do they immediately want to smelt it?
- Do they build the Research Lab without being told to?
- After 15 minutes, do they have 3+ things they want to do?
- Can a 12-year-old play without help?

**Team adds:**
- +1 Environment Artist
- +1 Animator
- +1 Sound Designer
- +1 UI Designer

---

### Phase 3: Expansion + Automation (Weeks 11-18)

**Goal:** Multiple zones. The world gets BIG. Automation makes the player feel powerful.

**What gets built:**
- Underground Caves zone (complete — machine repair, locked tunnels, fossils)
- Green Valley zone (your terraform area — grows as you work)
- Rover vehicle (explore 3x faster)
- 3 drone types: Mining, Scout, Builder
- Drone patrol routes (set and forget)
- Production chains: Mine → Smelt → Craft (automated with conveyors)
- Water system: pump, pipes, sprinklers, rivers
- Plant system: 10 plant types, growth stages, spreading
- Sky color system (changes as you clean the air — purple → gray → hints of blue)
- 5 more creatures (from DNA → Lab → Release into world)
- Creature behaviors (wander, eat, interact with each other)
- Terrain modification (dig, flatten, raise)

**Playtest questions:**
- When the sky changes color, do players notice? Do they screenshot?
- Is automation satisfying or confusing?
- Are there enough things to do that players never feel stuck?
- After 3 days, are they still finding new stuff?

**Team adds:**
- +1 AI Programmer (creature behaviors, drones)
- +1 Backend Engineer (save system, offline progression)

---

### Phase 4: Full World + Depth (Weeks 19-28)

**Goal:** All zones accessible. Full creature ecosystem. Research tree complete.

**What gets built:**
- Ocean zone (submarine needed — underwater ruins, coral, deep creatures)
- Mountain zone (glider → jetpack progression)
- Full weather system (rain, storms, clear skies — tied to terraform progress)
- Advanced research tree (50+ total projects)
- 20 creature species (full ecosystem: food chains, habitats)
- Creature habitats (build terrariums, ponds, forests for specific creatures)
- Base expansion (multi-level, decorations, organization)
- Ancient machine storyline (repair 5 machines → unlock major tech each time)
- Dynamic events (meteor showers drop rare resources, creature migrations)
- Map system (shows explored/unexplored areas, resource locations)
- Achievements / milestones (40+ goals with rewards)

**Playtest questions:**
- At hour 10, is there still stuff to discover?
- Do creature ecosystems feel alive and interesting?
- Is the research tree clear? Do players know what to aim for?
- Are events exciting or annoying?

---

### Phase 5: Endgame + Polish (Weeks 29-36)

**Goal:** Sky and Space zones. Player can see their total world transformation. Everything polished.

**What gets built:**
- Floating Islands zone (anti-gravity tech, sky creatures)
- Space Debris zone (rocket, satellites, alien signals)
- Full sky transformation (purple → blue journey complete)
- Creature combining system (mix DNA = new hybrids)
- Challenge zones (optional hard content — timed, puzzle, boss)
- Full sound design pass (ambient per zone, music, transitions)
- Performance optimization (stable 30fps on low-end, 60fps on mid+)
- Tutorial refinement (zero text — all contextual)
- Bug fixing + balance pass
- Localization (10 languages)

---

### Phase 6: Soft Launch + Live Tuning (Weeks 37-44)

**Goal:** Real players. Real data. Tune everything.

**What gets built/done:**
- Soft launch in 3 test markets (Canada, Philippines, Netherlands)
- Analytics tracking live
- Cosmetic shop (Prometheus skins, building themes, creature colors)
- Push notifications (simple: "Your drone found something cool!")
- Daily discovery system (one new thing per real-world day)
- Balance tuning based on real data
- Fix drop-off points identified by analytics
- Prep for global launch

---

## 3. Analytics (What We Measure + Why)

### The 3 Questions Analytics Must Answer

1. **Is the player always engaged?** (Are there dead moments?)
2. **Is the player always discovering?** (Is the world delivering enough "new"?)
3. **Is the player coming back?** (Are hooks working?)

### Event Tracking

```
ENGAGEMENT EVENTS:
- item_collected(item_type, zone, time_since_last_collect)
- item_crafted(recipe, materials_used, time_since_last_craft)
- building_placed(building_type, zone, base_size)
- zone_entered(zone_name, time_since_game_start)
- tool_used(tool_type, target, zone)

DISCOVERY EVENTS:
- new_material_found(material_type, zone, discovery_count)
- creature_discovered(creature_type, zone)
- blueprint_found(blueprint_id, zone)
- memory_chip_found(chip_id, zone)
- research_completed(project_id, result_type)
- creature_revived(creature_type, total_creatures)
- zone_unlocked(zone_name, hours_played)

TERRAFORM EVENTS:
- plant_placed(plant_type, location)
- water_created(volume, location)
- sky_color_changed(new_color_state, hours_played)
- creature_released(creature_type, habitat)

RETENTION EVENTS:
- session_start(time_since_last_session, first_action_taken)
- session_end(duration, last_action, active_goals_count)
- drone_collection_on_return(items_collected_offline)
- daily_discovery_claimed(streak)

PROBLEM SIGNALS:
- idle_time(duration_seconds, zone, last_action)  ← RED FLAG if >60s
- same_zone_stuck(zone, time_in_zone, no_new_discoveries)
- inventory_full_no_action(duration)
- quit_after_confusion(last_3_actions_before_quit)
```

### Key Dashboards

**Dashboard 1: Engagement Density**

Tracks: discoveries-per-minute across all players

| Target | Good | Needs Work | Failing |
|--------|------|-----------|---------|
| Discoveries per 10 min | 5+ | 3-4 | <3 |
| Crafts per 10 min | 2+ | 1-2 | <1 |
| Idle time per session | <5% | 5-10% | >10% |

If idle time goes above 10% in any zone → ADD MORE STUFF to that zone.

**Dashboard 2: Progression Flow**

Shows where players are at Day 1, Day 3, Day 7:

| Day | Zone Reached | Tech Level | Creatures Found | Terraform % |
|-----|-------------|-----------|-----------------|-------------|
| Day 1 target | Caves entered | Level 2 (Iron) | 1 beetle | Water + 1 plant |
| Day 3 target | Green Valley + Caves done | Level 3 (Electric) | 3-5 | Small forest |
| Day 7 target | Ocean or Mountain started | Level 4 (Crystal) | 8-10 | Visible world change |

If players are behind → speed up resource drops in their zone.  
If players are ahead → they're super engaged, unlock bonus content.

**Dashboard 3: Return Reasons**

When players come back, what do they do FIRST?

| First Action | Meaning | If Low... |
|-------------|---------|-----------|
| Collect drone deliveries | Offline hook working | Make deliveries more exciting |
| Check research results | Curiosity hook working | Add notification for completed research |
| Go explore | World is compelling | Good — do nothing |
| Plant/terraform | Building satisfaction | Good — do nothing |
| Open shop | Monetization healthy | Don't overdo it |
| Immediately quit | Something is wrong | Check last session for frustration |

**Dashboard 4: The "Dead Moment" Detector**

Real-time alert: if more than 5% of active players are idle for >60 seconds in the same zone → investigate immediately.

Possible causes:
- Not enough stuff to find in that area
- Player doesn't know what to do next (unclear goal)
- A mechanic is confusing
- They completed available content in zone (need new unlock)

Fix: Add a scanner ping, a drone discovery alert, or a visible new object.

### A/B Tests To Run

| Test | Variants | What We Learn |
|------|----------|---------------|
| Tutorial style | No text vs. 3 tooltip hints | Which gets faster first-craft? |
| Discovery density | 1 per minute vs 1 per 2 min | Which retains better at Day 3? |
| Drone unlock timing | Minute 20 vs Minute 30 | Which feels more rewarding? |
| Sky change speed | Noticeable daily vs. weekly | Which drives more screenshots/shares? |
| Research timers | 15 sec vs 30 sec vs 60 sec | Which keeps flow without trivializing? |
| First creature timing | 20 min in vs 45 min in | Which hooks deeper engagement? |
| Base building flexibility | Snap grid vs Freeform | Which do kids prefer? |

---

## 4. Technical Stack

### Engine: Unity 2023 LTS (URP)

**Why:**
- Best mobile performance with Universal Render Pipeline
- Strong shader support (sky gradient, water, vegetation)
- Asset store accelerates art production
- Proven on iOS + Android + Meta Quest

### Architecture

```
┌─────────────────────────────────────────┐
│              GAME CLIENT                 │
├──────────┬──────────┬──────────┬────────┤
│ Zones    │ Crafting │ Research │ Terra- │
│ Manager  │ System   │ System   │ form   │
├──────────┼──────────┼──────────┼────────┤
│ Creature │ Drone    │ Build    │ Save   │
│ AI       │ System   │ System   │ System │
├──────────┴──────────┴──────────┴────────┤
│           CORE ENGINE (Unity)            │
└─────────────────────────────────────────┘
         ↕ Cloud Save + Analytics
┌─────────────────────────────────────────┐
│              BACKEND                     │
├──────────┬──────────┬───────────────────┤
│ Save     │Analytics │ Push Notifications│
│ (PlayFab)│(Firebase)│ (Firebase)        │
└──────────┴──────────┴───────────────────┘
```

### Performance Targets

| Device | FPS | Max Visible Objects | Draw Distance |
|--------|-----|--------------------:|---------------|
| Low-end (iPhone SE, Galaxy A14) | 30 stable | 100 | Medium |
| Mid (iPhone 12, Galaxy S21) | 60 | 250 | Full |
| High (iPhone 15, Galaxy S24) | 60 | 500+ | Maximum |
| Meta Quest 3 | 72 | 200 | Full |

### Tech Challenges + Solutions

| Challenge | Solution |
|-----------|----------|
| Many objects in world (plants, creatures, buildings) | Object pooling + LOD system + GPU instancing for vegetation |
| Sky color real-time change | Pre-computed gradient lookup table, cheap to interpolate |
| Creature AI (20+ species) | Simple state machines, not complex AI. Behaviors: wander, eat, flee, sleep |
| Procedural vegetation growth | Growth stages as mesh swaps (not real-time mesh deformation) |
| Large world map (8 zones) | Zone streaming — only active zone + neighbors loaded |
| Offline progression | Timestamp-based calculation on session start. Server-validated. |
| Save data (complex world state) | Delta saves — only save what changed since last save |

---

## 5. Testing Plan

### Phase 1 Testing: Does It Feel Right?

**Who:** 5 kids (ages 10-14), 5 adults (ages 20-35)  
**What:** Grey-box prototype, 15 minutes  
**Watch for:**
- Do they tap things without being told?
- Do they figure out crafting alone?
- Do they smile?
- Do they ask "what's that?" about things on the horizon?

**Pass criteria:** 8/10 testers craft their first tool within 90 seconds without help.

### Phase 2 Testing: Does the Loop Work?

**Who:** 20 external testers, mixed ages  
**What:** Full MVP, play for 30 minutes  
**Watch for:**
- Does anyone get stuck? Where?
- Does anyone say "what do I do now?" (FAILURE)
- Do they find the cave on their own?
- Do they build the Research Lab without prompting?
- After 30 min: "Do you want to keep playing?" (must be >80% yes)

**Pass criteria:**
- 0/20 testers idle for >90 seconds
- 16/20 reach Underground Caves
- 18/20 say they'd play again

### Phase 3 Testing: Does Retention Work?

**Who:** 200 testers, week-long play period  
**What:** Full Beta build, play naturally  
**Track:**
- Day 1 return: target >50%
- Day 3 return: target >30%
- Day 7 return: target >20%
- Average session: target 12+ minutes
- "Idle moments" per session: target <3

**Pass criteria:** Day 7 retention >20% AND average session >10 minutes.

### Phase 4 Testing: Performance + Polish

**Who:** QA team + device lab  
**What:** 2-hour stress tests on 10 device models  
**Track:**
- Frame rate during heavy scenes (many drones, creatures, weather)
- Load times between zones (<3 seconds)
- Memory usage over extended play (no leaks)
- Battery drain per hour (<15% on modern phones)
- Save/load reliability (zero data loss)

### Soft Launch Testing

**Markets:** Canada, Netherlands, Philippines  
**Duration:** 6 weeks  
**Kill criteria (must fix before global):**
- Day 1 retention <35%
- Crash rate >1%
- 1-star reviews mention "boring" or "nothing to do"
- Average session <6 minutes

---

## 6. Team

| Role | People | Joins In |
|------|--------|----------|
| Game Designer / Director | 1 | Phase 1 |
| Programmer (Systems) | 1 | Phase 1 |
| Tech Artist | 1 | Phase 1 |
| Environment Artist | 1 | Phase 2 |
| Character/Creature Artist | 1 | Phase 2 |
| Animator | 1 | Phase 2 |
| Sound Designer | 1 | Phase 2 |
| UI/UX Designer | 1 | Phase 2 |
| AI Programmer | 1 | Phase 3 |
| Backend Engineer | 1 | Phase 3 |
| QA | 1 | Phase 3 |
| Data Analyst | 1 | Phase 4 |
| Producer | 1 | Phase 1 |

**Peak team: 13 people**  
**Timeline: 44 weeks (11 months) to soft launch**

---

## 7. Risks

| Risk | How Bad | How Likely | What We Do |
|------|---------|-----------|------------|
| Players get bored (not enough to discover) | Critical | Medium | Design rule: something new every 2-3 min. Test constantly. |
| Too confusing for kids | High | Medium | Test with actual kids at every phase. Simplify until clear. |
| Performance on old phones | High | High | Budget from day 1. Profile weekly. Zone streaming. |
| Scope too big (8 zones) | High | High | Each zone is a separate milestone. Ship zones 1-3 first. |
| Creatures feel lifeless | Medium | Medium | Focus on 5 good behaviors over 50 species. Quality > quantity. |
| Crafting system overwhelms | Medium | Low | Max 6 recipes visible at once. Unlock gradually. |
| Terraforming too slow to notice | High | Medium | A/B test speed. Default to FASTER visual change. |
| Save corruption | Critical | Low | Redundant saves (local + cloud). Auto-backup every 5 min. |

---

## 8. After Launch

| When | What | Why |
|------|------|-----|
| +2 weeks | Balance patch (resource rates, discovery spacing) | Fix any dead spots found in data |
| +1 month | "Deep Core" zone expansion | New area for engaged players |
| +2 months | 10 new creatures + ecosystem events | Fresh content for returners |
| +3 months | Base decoration + showcase system | Creative expression, sharing |
| +4 months | Challenge mode (timed runs, leaderboards) | Competitive layer for older players |
| +6 months | "Floating Islands" zone expansion | Major new content drop |
| +8 months | Creature Creator (hybrid system) | Deep engagement for dedicated players |
| +10 months | Co-op mode (visit friend's planet) | Social + sharing |
| +12 months | Meta Horizon VR version | Platform expansion |

---

## 9. How We Know We Succeeded

The game succeeds when:

1. **Players always have something to do.** Zero "dead moment" complaints.
2. **Kids can play it.** A 10-year-old understands it in 2 minutes.
3. **The world transforms visibly.** Players screenshot their planets and share them.
4. **People keep coming back.** Day 7 retention >25%.
5. **4.5+ star rating.** Reviews say "addictive," "always something new," "can't put it down."

**The one-number metric:**

> **Discoveries per 10 minutes of play = 5+**

If players are finding 5+ new things every 10 minutes (new material, new recipe, new creature, new area, new story bit), the game is working. Everything we build serves that number.
