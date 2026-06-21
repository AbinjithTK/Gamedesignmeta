# Resurrection Protocol — Game Design Document
### Version 2.0 | June 2026 | Competition Submission

---

## Document Info

| Field | Value |
|-------|-------|
| **Game Title** | Resurrection Protocol |
| **Genre** | Survival & Resource Management / Exploration / Research |
| **Platform** | Mobile (iOS/Android), Meta Horizon (VR/MR) |
| **Target Audience** | Ages 10+ |
| **Tagline** | *"Dead world. One robot. Build everything."* |
| **Document Status** | Final — Competition Ready |

---

## Design Pillars

Three principles that resolve every design debate. If a feature doesn't serve at least one pillar, it doesn't belong.

| Pillar | Statement | Decision Test |
|--------|-----------|---------------|
| **1. Always Something To Do** | The player is never more than 60 seconds from a meaningful action. | "If I add this, does it create a dead moment or fill one?" |
| **2. The World Remembers** | Every action visibly transforms the planet. The sky, the soil, the creatures — all respond to the player's labor. | "If I add this, will the player SEE its impact on the world?" |
| **3. Curiosity Rewarded** | Every corner explored, every object scanned, every path taken yields something worth finding. | "If the player goes here, what do they get? If the answer is 'nothing' — fix it." |

---

## 1. Concept Overview

### What Is This Game?

You are **Prometheus** — a robot that wakes up on a dead planet. Everything is gone. No trees, no water, no animals, no people. Just ash, broken rocks, and a purple sky.

Your job: **Bring it all back.**

You start with nothing. You dig, you discover, you build, you research, you explore. Piece by piece, you turn a dead world into a living one. There's ALWAYS something new to find, something new to build, something new to figure out.

### The Emotional Promise

| Session | What The Player Feels |
|---------|----------------------|
| First 5 minutes | "What IS all this? I want to explore everything." |
| First 30 minutes | "I built something. I changed something. I want MORE." |
| First 3 hours | "This is MY planet. I can see what I've done. It's alive because of ME." |
| First week | "I can't stop thinking about what I'll do next session." |
| First month | "Look at my world. I built this from NOTHING." |

### Why It's Different

| Other Builders | Resurrection Protocol |
|----------------|---------------------|
| Build to survive | Build to bring a world BACK TO LIFE |
| Random static world | World that TRANSFORMS because of you |
| Static environment | Sky clears, plants grow, creatures appear |
| Just mining/crafting | Mining + Research + Terraforming + Biology + Exploration + Automation |
| One environment type | Build on land, underground, underwater, in sky, in space |
| Lonely | You populate the world with creatures YOU revive |
| No story | Mystery of what happened unfolds as you explore |
| Punishes failure | No death. No loss. Only forward progress. |

---

## 2. Target Audience

### Primary Audiences

| Segment | Age | They Love | Session Pattern |
|---------|-----|-----------|-----------------|
| **Young Builders** | 10-14 | Minecraft, Astroneer, Slime Rancher | 15-30 min, 3-5x daily |
| **Teen Explorers** | 15-19 | Subnautica, Terraria, No Man's Sky | 30-60 min, 1-2x daily |
| **Adult Optimizers** | 20-35 | Factorio, Satisfactory, Stardew Valley | 30-90 min, 1-2x daily |
| **VR Enthusiasts** | 16-40 | Beat Saber, Gorilla Tag, Meta Horizon | 20-45 min, daily |

### What They All Share

- They want to DO things constantly — no waiting, no idle
- They want visible results from their effort
- They enjoy "just one more thing" gameplay loops
- They like seeing progress over time
- They want agency — choices matter, the world responds

### Player Motivation Profile (Quantic Foundry Mapping)

| Motivation | How RP Serves It |
|-----------|------------------|
| **Completion** | Discovery Journal (100% fillable), zone reveals, creature encyclopedia |
| **Discovery** | 8 zones, hidden secrets, buried story, alien signals |
| **Mastery** | Automation optimization, research combos, tech tree depth |
| **Creativity** | Base design, habitat building, creature hybrids, world shaping |
| **Relaxation** | No death, no time pressure, chill building at your own pace |

---

## 3. The World — Planet Edea

### Overview

**Planet:** Edea — dead for 10,000 years after human extinction  
**Current State:** Vitrified glass surface, purple toxic sky, no organic life  
**Your Mission:** Rebuild everything — terrain, water, atmosphere, creatures, ecosystems

### Zone Architecture

```
         [SPACE DEBRIS FIELD] ─── Tech Level 6 (Stellar)
               ↑
    [MOUNTAIN PEAKS] ← [FLOATING ISLANDS] ─── Tech Level 5 (Quantum)
         ↑
    [GREEN VALLEYS] ← [OCEAN DEPTHS] ─── Tech Level 4 (Crystal)
         ↑
    [UNDERGROUND CAVES] ─── Tech Level 2-3 (Iron/Electric)
         ↑
    [THE GLASS PLAINS] ─── Tech Level 1 (Scrap) ← START
         ↑
    [DEEP CORE] ─── Tech Level 3 (Electric)
```

### Zone Detail Matrix

| Zone | Unique Resources | Creatures Found | Key Discovery | Unlock Tool |
|------|-----------------|-----------------|---------------|-------------|
| **Glass Plains** | Iron, Copper, Silicon, Energy Nodes | Sand Skipper | Memory Chip #01, School Ruin | Starting area |
| **Underground Caves** | Crystal Ore, Cobalt, Pure Water, Dormant Seeds | Glass Beetle, Glow Mite, Glow Frog | Ancient Machine, Transit Tunnel | Pickaxe |
| **Deep Core** | Lava Glass, Stardust Ore, Pressurized Crystals | Thermal Crawler | PR-04 Memory Core, Cascade Formula | Power Drill |
| **Green Valleys** | Organic Material, Pollen, Fertile Soil, Clean Air | Moss Rabbit, Edean Sparrow, Edean Deer | Dormant seeds from deep soil | Water Pump + Seeds |
| **Mountain Peaks** | Sky Minerals, Wind Energy, Preserved Ice | Crystal Bird, Cloud Hawk, Storm Caller | Observatory Signal, Orbital Coordinates | Glider |
| **Ocean Depths** | Coral Substrate, Deep Metals, Marine DNA | Crystal Fish, Glow Jellyfish, Great Whale | Marine Genome Database | Submarine |
| **Floating Islands** | Anti-Gravity Crystals, Sky Seeds, Star Fragments | Sky Leviathan, Star Moth | Anti-Gravity Theory Document | Jetpack |
| **Space Debris** | Satellite Components, Quantum Data Cores, Human DNA | None (mechanical zone) | Creator's Message, Alien Signal | Rocket |

### Zone Density Rule

**Per 1 minute of traversal time across any zone:**
- 2+ collectible resources visible
- 1 scannable object
- 1 environmental point of interest
- 0.5 hidden secrets (1 every 2 minutes of thorough exploration)

If any zone fails this density check → add content until it passes.

---

## 4. Core Gameplay Loop

### The Primary Loop

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  EXPLORE ──→ DISCOVER ──→ COLLECT ──→ RESEARCH ──→ BUILD   │
│     ↑          │             │            │           │     │
│     │      [curiosity]   [satisfaction] [anticipation] [pride]
│     │                                                  │     │
│     └──────────── (Building unlocks new exploration) ──┘     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### Emotional Micro-Loop (Between Each Step)

Every transition has a sensory marker that triggers a specific emotion:

| Transition | Sensory Marker | Emotion |
|-----------|----------------|---------|
| Explore → Discover | Scanner ping escalates in frequency | Anticipation builds |
| Discover → Collect | 0.5s freeze-frame, camera zoom, particle burst, sound sting | Dopamine hit |
| Collect → Research | Researchable items glow/pulse in inventory | Itch to investigate |
| Research → Build | Schematic unfolds, fanfare, item spins in 3D | Eureka moment |
| Build → Explore | New structure shows directional indicator toward unexplored territory | Wonder / "what's next?" |

### The Six Activity Pillars

At any moment, the player has **at least 3-4 of these available:**

#### 1. BUILD
- Base structures (workshops, labs, storage)
- Machines (drills, smelters, drones, vehicles)
- World structures (bridges, platforms, terraformers)
- Creature habitats (terrariums, ponds, forests)
- **Connects to:** Collect (needs resources), Research (unlocks recipes), Terraform (enables world change)

#### 2. EXPLORE
- Walk/drive/fly/swim into new territory
- Find hidden caves, buried vaults, crashed ships
- Discover new zones via stronger tools
- **Connects to:** Discover (every exploration rewards), Collect (find new resources), Build (new tools unlock new zones)

#### 3. RESEARCH
- Study blueprints and strange objects in your Lab
- Combine discoveries to invent new things
- Research tree provides clear "what's next" goals
- **Connects to:** Collect (needs specimens), Build (unlocks recipes), Discover (reveals world secrets)

#### 4. COLLECT
- Mine ores (iron, copper, crystal, stardust, lava glass)
- Harvest plants (once grown)
- Catch creatures (for study or habitats)
- Gather energy (sun, wind, geothermal, waves)
- **Connects to:** Build (provides materials), Research (provides specimens), Terraform (provides seeds/water)

#### 5. TERRAFORM
- Clean toxic soil → make it fertile
- Pump water → create rivers and lakes
- Plant seeds → watch forests grow
- Release creatures → build ecosystems
- Change weather → clear ash from sky
- **Connects to:** Creatures (provides habitats), Explore (opens new sub-zones), Discover (terraforming reveals buried objects)

#### 6. DISCOVER
- Find memory chips (10-second clips of the old world)
- Decode alien signals from space
- Uncover what happened to the planet
- Find DNA samples of extinct creatures
- Fill the Discovery Journal
- **Connects to:** Research (provides study material), Story (reveals narrative), Creatures (provides DNA)

### Systems Interaction Web

Every system feeds every other system. Nothing exists in isolation:

```
EXPLORATION ──finds──→ RESOURCES ──feeds──→ BUILDING
    │                      │                    │
    │finds                 │smelts              │powers
    ↓                      ↓                    ↓
BLUEPRINTS ──unlocks──→ RESEARCH ──enables──→ TERRAFORM
    │                      │                    │
    │reveals               │discovers           │grows habitats for
    ↓                      ↓                    ↓
STORY ◄──informs───── CREATURES ──produce──→ ECOSYSTEM
    │                      │                    │
    │builds toward         │find resources      │changes
    ↓                      ↓                    ↓
THE CHOICE ◄───────── AUTOMATION ──sustains──→ WEATHER/SKY
(Bring back humans?)       │
                           │enables deeper
                           ↓
                    EXPLORATION (new zones)
```

**Critical connection — Creatures as Active Tools:**
- Beetles produce fertilizer (speeds plant growth)
- Birds carry seeds to new areas (spreads vegetation)
- Fish clean water (improves water quality)
- Deer paw at ground near buried resources (exploration aid)
- Birds circle above hidden caves (discovery aid)

**Critical connection — Weather as Opportunity/Friction:**
- Storms reveal buried objects (exploration opportunity)
- Rain accelerates plant growth (terraform bonus)
- Toxic winds slow exposed machinery (energy management challenge)
- Clear skies boost solar energy (energy bonus)

---

## 5. Progression System

### Tech Levels

| Level | Name | Hours | What You Unlock | Key Milestone |
|-------|------|:---:|-----------------|---------------|
| 1 | **Scrap** | 0-3 | Hand tools, basic smelting, simple shelter, scanner | First base built |
| 2 | **Iron** | 3-6 | Power tools, first machines, better base, first drone | Caves entered |
| 3A | **Electric** | 6-8 | Powered equipment, drill, first drone fleet | Deep Core access |
| 3B | **Electric+** | 8-10 | Vehicles (Rover), automation routes, drone upgrades | Full cave completion |
| 4A | **Crystal** | 10-12 | Advanced labs, terraforming basics, seed launcher | First plant grows |
| 4B | **Crystal+** | 12-14 | Underwater gear, submarine, ocean access | Ocean zone entered |
| 5 | **Quantum** | 14-18 | Flying machines, weather control, DNA research, creature revival | First creature revived |
| 6 | **Stellar** | 18-24 | Space travel, anti-gravity, life creation, final tech | Space access, endgame |

**Note:** Levels 3 and 4 are split into sub-levels to prevent feature overwhelm. Players absorb 2-3 new concepts per sub-level, not 6-8 at once.

### The Research Tree

Visible from the start. Players always see what's unlocked (✓), what's next (highlighted), and what's coming (grayed out, teasing).

```
SCRAP TECH (Level 1)
├── Stone Pick → Iron Pick ─────────────────────────→ Power Drill → Laser Cutter
├── Campfire → Smelter ─────────────────────────────→ Arc Furnace → Quantum Forge
├── Lean-to → Metal Shelter ────────────────────────→ Full Base → Sky Platform
└── Scanner Lv1 → Scanner Lv2 ─────────────────────→ Deep Scanner → Orbital Scanner

ELECTRIC TECH (Level 3)
├── Solar Panel → Wind Turbine ─────────────────────→ Geothermal Tap → Fusion Core
├── Basic Drone → Mining Drone → Scout Drone ───────→ Builder Drone
├── Rover → Submarine → Hovercraft ────────────────→ Rocket
└── Soil Cleaner → Water Pump → Seed Launcher ─────→ Weather Tower

QUANTUM TECH (Level 5)
├── Incubation Chamber → DNA Analyzer → Gene Splicer → Ecosystem Designer
├── Glider → Jetpack → Anti-Grav Platform ─────────→ Sky City Module
├── Weather Sensor → Rain Maker → Storm Controller ─→ Climate Engine
└── Signal Decoder → Alien Translator → Star Map ──→ Quantum Radio
```

### Discovery Journal

Everything found goes in the Journal — a visual collection that fills as you play:

| Category | Items | Completion Target |
|----------|:---:|---|
| **Materials** | 40+ | All ores, plants, compounds |
| **Creatures** | 25+ | Every species (with fun facts, behavior notes) |
| **Blueprints** | 60+ | All tech recipes |
| **Memories** | 10 | Video clips from the old world |
| **Zones** | 8 | Map sections revealed |
| **Milestones** | 30+ | "First rain," "First tree," "First creature," etc. |

**Endowed Progress:** Journal starts at 2% (Prometheus himself is the first discovery). This triggers the completion drive from moment one.

### Multiple Goal Scales (Always Active)

| Scale | Example | Resolves In |
|-------|---------|:-----------:|
| **1 Big Goal** | "Reach the ocean" / "Unlock flying" | 3-5 hours |
| **2-3 Medium Goals** | "Build a better smelter" / "Find 3 crystal types" | 1-2 hours |
| **5+ Small Goals** | "Mine 50 iron" / "Scan that rock" / "Place 4 solar panels" | 5-15 minutes |
| **1 Micro-Goal** | "Pick up that glowing thing 10 steps away" | 15-60 seconds |

When one goal completes → a new one appears. The list never empties. Rule: player always has 10+ things they COULD do next.

---

## 6. Economy & Resource Management

### The Energy Budget (Core Tension System)

Everything you build consumes energy. Energy is generated by power structures. You must CHOOSE what runs:

```
ENERGY SOURCES (Generation)          ENERGY SINKS (Consumption)
─────────────────────────────        ─────────────────────────
Solar Panel: 5 units/cycle           Smelter: 3 units/cycle
Wind Turbine: 8 units/cycle          Research Lab: 4 units/cycle
Geothermal Tap: 15 units/cycle       Drone (each): 2 units/cycle
Fusion Core: 50 units/cycle          Water Pump: 3 units/cycle
                                     Atmosphere Scrubber: 5 units/cycle
                                     Incubation Chamber: 6 units/cycle
```

**Design Intent:** At every tech level, the player has SLIGHTLY more sinks available than sources can power. This creates meaningful choices:
- "Do I run the smelter OR the research lab right now?"
- "Do I build another solar panel, or save those materials for a drone?"
- "I need to find geothermal vents to power everything I want to build"

**Critical Rule:** Nothing BREAKS from low power. Things just PAUSE. No punishment — only prioritization.

### Resource Flow Architecture

```
RAW ORE ──[Smelter]──→ METAL BARS ──[Workbench]──→ COMPONENTS ──[Assembly]──→ MACHINES
   │                       │                            │                         │
   │ (some used directly)  │ (trade material)           │ (research fodder)       │ (world change)
   ↓                       ↓                            ↓                         ↓
BASIC TOOLS            STRUCTURES                  RESEARCH FUEL            TERRAFORM TOOLS
```

### Resource Scarcity Design

| Resource | Abundance | Where | Design Purpose |
|----------|:---------:|-------|----------------|
| Iron Scrap | Very High | Plains (surface) | Early confidence, never feel stuck |
| Copper Wire | High | Plains (buried) | Teaches digging mechanic |
| Silicon | High | Glass Plains (ground itself) | Teaches tool use |
| Crystal Ore | Medium | Caves only | Forces first exploration |
| Cobalt | Medium-Low | Caves deep | Rewards thorough exploration |
| Pure Water | Low | Caves underground | Critical for terraforming — motivates cave exploration |
| Lava Glass | Rare | Deep Core only | High-tier crafting, rewards danger |
| Stardust Ore | Very Rare | Deep Core / Space | Endgame material, strong pull |
| Anti-Gravity Crystal | Very Rare | Floating Islands only | Gate for sky tech |

**Scarcity Curve Rule:** At each tech level, the player should have:
- 2 resources in abundance (confidence)
- 2 resources requiring effort (engagement)
- 1 resource that's genuinely hard to find (aspiration)

### Decisions, Not Accumulation

The economy creates meaningful choices at every tier:

| Tech Level | Decision Example |
|-----------|-----------------|
| Scrap | "Craft the scanner OR the better pick? I only have enough iron for one." |
| Iron | "Build the drone OR the smelter upgrade? Both need the same crystal." |
| Electric | "Power the lab OR the drill? Not enough energy for both yet." |
| Crystal | "Research the water pump OR the seed launcher? Both need crystal shards." |
| Quantum | "Incubate the beetle OR the bird? Only one chamber, limited DNA." |
| Stellar | "Build toward space OR finish the ocean? Resources stretch both ways." |

---

## 7. Creature System — The Emotional Engine

### How Creatures Work

```
FIND DNA ──→ RESEARCH DNA ──→ GROW IN CHAMBER ──→ RELEASE ──→ ECOSYSTEM FORMS
(buried,      (Lab, 30 sec)   (Incubator,        (player      (creatures
frozen,                        2-5 min)           places it)   interact)
in space)
```

### Creature Tiers

| Tier | Size | Examples | Ecosystem Role | Player Attachment |
|------|------|----------|----------------|-------------------|
| **1. Tiny** | Insect-sized | Glass Beetle, Root Worm, Glow Mite | Decomposition, soil aeration | "My first creature!" nostalgia |
| **2. Small** | Cat-sized | Edean Sparrow, Moss Rabbit, Crystal Fish | Seed spreading, water filtering | Cute, visible, reactive to player |
| **3. Medium** | Dog-to-deer-sized | Edean Deer, Pack Runner, Reef Builder | Population balance, habitat creation | Named, personality emerges |
| **4. Large** | Bus-sized | Great Whale, Iron Bear, Sky Leviathan | Keystone species, awe | Rare, majestic, screenshot moments |
| **5. Unique** | Varies | Player-created hybrids | Custom function | "MY creation" — ultimate ownership |

### Creature Emotional Attachment System

**1. Imprinting:**
Every creature's first 60 seconds — it looks at the player. Follows them briefly. The first thing it sees is YOU. This creates a bond moment.

**2. Naming Ceremony:**
When released, the game pauses for 1 second. Creature turns to look at you. Naming prompt appears. Eye contact + naming = ownership.

**3. Individual Personality:**
Same species, different behavior. Your beetle might be:
- Lazy (sleeps a lot, slow to respond)
- Curious (follows you, investigates new objects)
- Industrious (works extra fast, finds things)

Personality is discovered through observation. Players talk about "MY beetle."

**4. Creature Milestones:**
- First time it finds food on its own
- First interaction with another creature
- First time it brings YOU something (drags a resource to base)
- First baby born (if two of same species + right conditions)

**5. The Farewell:**
After many real-world days, elderly creatures go to their favorite spot, lie down peacefully, and become part of the ground. A flower grows where they rested. Journal entry: "Returned to the planet it helped rebuild." No death screen. Only transformation.

### Creatures as Gameplay Tools (Not Just Collectibles)

| Creature | Gameplay Function | How It Helps |
|----------|------------------|-------------|
| Glass Beetle | Produces fertilizer | Speeds plant growth by 30% near base |
| Root Worm | Aerates soil | Doubles terraform speed in area |
| Edean Sparrow | Carries seeds | Vegetation spreads to places you haven't manually planted |
| Moss Rabbit | Grazes, fertilizes | Creates "alive" feeling in valleys |
| Crystal Fish | Filters water | Improves water quality (needed for advanced plants) |
| Edean Deer | Paws at ground near buried objects | Living exploration tool |
| Cloud Hawk | Circles above hidden caves | Discovery aid from the sky |
| Pack Runner | Scares smaller pests from crops | Protects farm areas |
| Great Whale | Songs carry across ocean | Ambient life indicator, awe |
| Sky Leviathan | Produces atmospheric particles | Speeds atmosphere cleaning |

### DNA Combining (Endgame Depth)

Combine TWO base creature DNAs → semi-random hybrid:
- Crystal Fish + Glow Mite = Bioluminescent Eel (lights up deep ocean)
- Edean Sparrow + Moss Rabbit = Gliding Squirrel (spreads seeds aerially)
- Glass Beetle + Thermal Crawler = Magma Beetle (breaks down lava glass faster)

Rules:
- Hybrids can't reproduce (prevents overpopulation)
- Results are partially random (variable reward psychology)
- Player names them permanently
- Some combinations unlock "Legendary" hybrids (very rare outcomes — 5% chance)

---

## 8. The Story — Told Through Discovery

### Delivery Philosophy

Story is never forced. It's found through play. Every piece is:
- Optional to find
- Under 3 sentences (or 10-second clips)
- Connected to what you're currently DOING
- Understandable by a 10-year-old

### Story Formats

| Format | Length | Where Found | Example |
|--------|--------|-------------|---------|
| **Memory Chip** | 5-10 seconds | All zones | Video clip: kids playing, scientists working |
| **Scan Note** | 1-2 sentences | Any scannable object | "Object: Desk lamp. Purpose: Illumination. Usage: Extinct." |
| **Computer Log** | 2-3 sentences | Near old computers | "Day 47 of quarantine. Atmospheric readings still rising." |
| **Prometheus Note** | 1 sentence | After milestones | "First plant grew today. I am... pleased?" |

### The 10 Story Beats (Discovered Gradually)

| # | Revelation | Zone | Player Impact |
|---|-----------|------|---------------|
| 1 | "Humans lived here" | Glass Plains | Establishes premise |
| 2 | "Something poisoned the air" | Caves | Raises mystery |
| 3 | "They dug too deep" | Deep Core | Reveals cause |
| 4 | "Someone built YOU to fix this" | Caves (Vault) | Personal connection |
| 5 | "The rich ran away to space" | Mountain observatory | Moral dimension |
| 6 | "The ocean died first" | Ocean ruins | Shows the cascade |
| 7 | "They tried to save what they could" | DNA archives | Hope in despair |
| 8 | "Your creator was Dr. Amara Osei" | Deep Core (PR-04) | Names your "parent" |
| 9 | "The orbital platforms failed" | Space (Platform Ceres) | No one escaped |
| 10 | "You are not alone in the universe" | Space (alien signal) | Opens the future |

### The Prometheus Paradox — Moral Through-Line

The big choice ("bring back humans or not") isn't a surprise ending — it's a THROUGH-LINE that builds across the entire game:

**The Stance Meter (visible in Journal):**
- Starts neutral
- Shifts based on what you FIND (not what you choose — findings are passive)
- Memory chips showing human kindness → shifts toward resurrection
- Ruins showing industrial destruction → shifts against
- Thriving ecosystem without humans → shifts against
- A child's drawing: "I want to see the stars" → shifts toward

**The Final Choice:**
After 20+ hours of cumulative evidence gathering, the player decides:
- **Resurrect:** Small human settlement grows beside your base. They call you "The Guardian."
- **Don't Resurrect:** Pristine planet, full of life, Prometheus as eternal caretaker.
- **Both are valid. Neither is punished.** The game respects your choice.

---

## 9. Session Design

### The Ideal Session Arc (Any Length)

```
LOGIN ──→ Immediate reward (drone delivery, growth, research done)
  ↓
CHOICE ──→ 2-3 clear things I could do right now
  ↓
ACTION ──→ I pick one and DO it (3-10 minutes)
  ↓
SURPRISE ──→ Something unexpected during that action
  ↓
CHAIN ──→ That surprise leads to a new thing I want to do
  ↓
RESOLVE ──→ I finish one satisfying thing
  ↓
SETUP ──→ I start something for next time (research, planting, drone task)
  ↓
LOGOUT ──→ I know exactly what I'll do when I come back
```

### Pacing Architecture (Hard Design Rules)

| Time Scale | What Must Happen | Examples |
|-----------|-----------------|----------|
| Every 15-30 sec | Micro-action | Pick up resource, tap something, movement |
| Every 60-90 sec | Small discovery | New material type, scannable object, environmental detail |
| Every 3-5 min | Medium discovery | New recipe unlocked, zone feature found, creature spotted |
| Every 10-15 min | Major moment | New zone entered, creature revived, tech level up |
| Every 30-60 min | Transformative event | Sky changes, biome forms, major build complete |

**The 90-Second Rule:** The player is NEVER more than 90 seconds from something meaningful happening. If they are → the Discovery Queue system activates.

### The Discovery Queue (Anti-Dead-Moment System)

A background system that tracks time since last meaningful interaction:

| Idle Time | System Response |
|:---------:|----------------|
| 20 sec | Subtle environmental cue (sparkle, distant sound) |
| 40 sec | Scanner auto-pings something nearby |
| 60 sec | A drone arrives with something, or a creature reacts to player |
| 90 sec | **Never reached.** The above interventions prevent it. |

### Session End Psychology (The "One More Thing" Architecture)

**At the ~11 minute mark** (typical mobile session endpoint):
1. A research project completes → result shown → "New recipe available"
2. A drone reports something unusual → "Anomaly detected"
3. A plant blooms or creature does something new

**At the ~13 minute mark** (if still playing):
4. World anticipation forecast: "Storm approaching in 4 hours — may reveal something"
5. Progress snapshot: "Today: +2 plants, +1 creature, +5% atmosphere"

**The "One Last Thing" trap** (once per session max):
When player opens menu (likely to quit), scanner shows: "Strong signal detected 30 seconds away..."

### Retention Hooks (What Brings Them Back)

| Hook Type | Implementation | Emotion |
|-----------|---------------|---------|
| **Offline Progress** | Drones collect, plants grow, research continues | "What did I miss?" (curiosity) |
| **Incomplete Patterns** | Always leave 1 collection at 60-80% done | "I'm so close..." (completion drive) |
| **World Anticipation** | Forecasts shown at session end | "I know what's coming" (planning excitement) |
| **Living Time** | Planet subtly responds to player schedule | "The world knows me" (relationship) |
| **Daily Discovery** | One new signal/spawn/event per real day | "There's something new today" (routine) |

---

## 10. Building System

### How Building Works

1. **Open Build Menu** (simple grid of icons, max 6 visible)
2. **Select what to build** (shows required materials — green check or red X)
3. **Place it** (drag to position, snap to grid or freeform)
4. **Watch it work** (machines animate, produce output)

### Building Categories

| Category | Examples | Function | Energy Cost |
|----------|----------|----------|:-----------:|
| **Production** | Smelter, Refinery, Lab | Turn raw materials into useful things | 3-6 units |
| **Power** | Solar, Wind, Geothermal, Fusion | Generate energy for everything | 0 (source) |
| **Storage** | Bins, Tanks, Vaults | Hold resources | 0 |
| **Transport** | Conveyors, Pipes, Drone Paths | Move things automatically | 1-2 units |
| **Terraform** | Scrubbers, Planters, Water Pumps | Change the environment | 3-5 units |
| **Research** | Scanners, Labs, Computers | Unlock new tech | 4-8 units |
| **Exploration** | Vehicles, Bridges, Platforms | Reach new places | 2-4 units |
| **Living** | Habitats, Terrariums, Ecosystems | House creatures | 2-3 units |

### Automation System (Depth Layer)

Unlocks at Electric level (hours 6-8). Allows:
- Drones mine on patrol routes (set and forget)
- Conveyors move resources between machines
- Auto-planters grow forests while you explore
- Scout drones find new discoveries
- Research stations run experiments while you're away

**Key insight:** Automation doesn't REPLACE player activity — it MULTIPLIES it. The player still explores and discovers. Drones handle the repetitive collection.

---

## 11. Exploration Design

### Zone Exploration Rules

Every zone contains:
- **Resources** unique to that zone (can't get elsewhere — forces exploration)
- **Secrets** hidden behind puzzles or hard-to-reach spots (rewards curiosity)
- **Blueprints** for zone-specific tech (progression pull)
- **Creatures** only found there (creature motivation)
- **A Story Piece** (memory chip showing what this place was)
- **A Boss Challenge** (optional, big reward — ancient machine to repair)

### Exploration Tools (Progressive Unlock)

| Tool | Tech Level | What It Does | Zone It Opens |
|------|:---:|-------------|---------------|
| Pickaxe | 1 | Break through rock | Underground Caves |
| Power Drill | 3A | Bore deep tunnels, break hard rock | Deep Core |
| Rover | 3B | Move 3x faster on surface | Expanded Plains/Valleys |
| Submarine | 4B | Move underwater | Ocean Depths |
| Glider | 5 | Fly short distances | Mountain Peaks |
| Jetpack | 5 | Fly high, hover | Floating Islands |
| Rocket | 6 | Leave atmosphere | Space Debris Field |

### Environmental Storytelling (Per Zone)

Every zone has silent stories told through WHAT YOU SEE:

**Glass Plains:**
- A parking lot (cars melted into glass — fused metal in a grid pattern)
- Traffic lights still standing (everything around them gone)
- A swimming pool (tile pattern visible, toys fused to the bottom)

**Underground Caves:**
- A subway platform where people sheltered (belongings in family groups)
- Graffiti progression: "Stay calm" → "Day 47. No one is coming."
- A child's height marks on a shelter wall (three dates, then nothing)

**Ocean Depths:**
- A school of fish fossils swimming IN FORMATION (died instantly, preserved)
- A sunken playground (slide, swings — now coral grows on them)
- A message in a bottle (never delivered)

---

## 12. Controls

### Mobile Controls (Touch-First)

| Action | Input | Haptic |
|--------|-------|--------|
| Move | Virtual joystick (left thumb) | None |
| Look around | Swipe (right thumb) | None |
| Interact/Pick up | Tap object | Light pulse |
| Use tool | Tap button (right side) | Impact vibration |
| Open menu | Tap menu icon (top) | None |
| Place building | Drag from menu | Snap confirmation |
| Scan | Hold scan button, point at thing | Rising pulse as you get closer |

**Touch target minimum:** 44×44 points  
**One-hand mode:** All critical buttons reachable with right thumb  
**Rule:** Any new player understands controls in 30 seconds without text tutorial

### Meta Horizon VR Controls

| Action | Input | VR-Specific Feel |
|--------|-------|------------------|
| Move | Thumbstick (teleport + smooth options) | Comfort vignette during movement |
| Grab/Pick up | Hand grab gesture | Physics-based weight feel |
| Use tool | Trigger (tool in hand) | Controller vibration on impact |
| Build | Grab from wrist palette, place in world | Spatial placement with snapping |
| Scan | Point controller + hold trigger | Blue ring emanates from hand |
| Menus | Wrist-mounted holographic display | Spatial UI at comfortable reading distance |

### VR-Specific Design Moments

| Moment | VR Experience |
|--------|---------------|
| Cave entry | Look UP at 30-meter crystal formations towering above you |
| Mountain Peaks | Look DOWN at YOUR planet — green patches visible below |
| First creature | Reach out — Moss Rabbit sniffs your hand |
| Ocean | Fish swim PAST you. Whale shadow passes overhead. |
| Building | Physically place walls, snap them together with hands |
| Space | Float. Grab satellite debris. See Edea below — YOUR world, now green. |

---

## 13. Monetization Design

### Philosophy

**The game makes money by being good, not by being annoying.**

Monetization is COSMETIC ONLY. It aligns with engagement — never fights it.

### Revenue Model

| What We Sell | Type | Price Range | Rule |
|-------------|------|:-----------:|------|
| Prometheus skins | Visual customization | $2-$8 | Never affects stats or gameplay |
| Building themes | Aesthetic variants | $3-$5 | Same function, different look |
| Creature color palettes | Visual variants | $1-$3 | No gameplay advantage |
| Season Pass (cosmetic rewards) | 30-tier progression | $5/season | Free tier gets 40% of rewards |
| Expansion zones (post-launch) | Premium content | $5-$10 | Full new experiences |

### What We NEVER Do

- ❌ Pay to skip time (research, growth, building)
- ❌ Pay for better tools (no stat advantages)
- ❌ Lootboxes or gacha (everything is direct purchase)
- ❌ Ads interrupting gameplay (zero ads in-game)
- ❌ Pay-to-win anything
- ❌ Energy systems / play limits
- ❌ Predatory targeting of children

### Season Pass Structure (Ethical Design)

- 30 tiers, 1 per day of play
- **Free tier:** 12 rewards (skins, colors, build themes — good stuff, not scraps)
- **Paid tier:** 18 additional rewards (premium skins, exclusive colors, animated effects)
- No FOMO: past seasons rotate back at reduced price after 3 months
- Progress through PLAY, not purchase (no tier-buying)

---

## 14. The "Living Time" System (Innovation Anchor)

The planet doesn't just change from your ACTIONS — it subtly responds to your RELATIONSHIP:

| Player Behavior | World Response |
|----------------|----------------|
| Always plays at night | More bioluminescent creatures spawn naturally |
| Plays daily consistently | Growth rates slightly faster (world "expects" you) |
| Takes a 3-day break | A creature waits at your base entrance (it "missed" you) |
| 30 real days of playtime | Oldest tree shows 30 growth rings (real-time aging) |
| First time back after absence | Drone greets you with a rare find (welcome back gift) |

**Design Intent:** This makes the planet feel ALIVE and aware. Not as punishment ("you didn't play, things died") but as RELATIONSHIP ("the world knows you, grows WITH you").

**Why this is innovative:** No other survival builder creates a one-directional positive relationship between play patterns and world behavior. The world ADAPTS to you.

---

## 15. World Consciousness (The Secret Layer)

The planet slowly shows signs of awareness as you restore it:

| Game Phase | World Behavior | Player Perception |
|-----------|---------------|-------------------|
| **Early** (hours 0-5) | Completely inert. No response. | "I'm changing dead matter." |
| **Mid** (hours 5-12) | Subtle coincidences. Resource appears where needed. Paths seem to open. | "That's convenient... coincidence?" |
| **Late** (hours 12-20) | Undeniable. Ground rumbles near danger (warning). Vines grow toward base. | "The planet is... helping me?" |
| **Endgame** (hours 20+) | Active response. Flowers bloom in your path. Wind blows toward you. | "It's ALIVE. It KNOWS me." |

**The Twist:** This transforms the Prometheus Paradox. If the planet itself is awakening... do you introduce the species that killed it last time? The choice is no longer abstract ethics — it's "do I risk my relationship with this being?"

---

## 16. Success Metrics

### North Star Metric

> **Discoveries per 10 minutes of play = 5+**

If players find 5+ new things every 10 minutes (material, recipe, creature, area, story bit), the game is working. Everything serves this number.

### Key Performance Indicators

| Metric | Target | Why | Red Flag |
|--------|--------|-----|----------|
| Day 1 Retention | >50% | First 10 min packed with discovery | <35% = FTUE broken |
| Day 7 Retention | >30% | Research tree + zones pull forward | <20% = mid-game stalls |
| Day 30 Retention | >15% | World is personal, creatures attached | <10% = endgame empty |
| Session Length | 12-20 min avg | Something for quick AND long | <6 min = not engaging |
| Sessions/Day | 2-4 | Multiple hooks pull back | <1.5 = hooks not working |
| Discoveries/10 min | 5+ | Core pacing promise met | <3 = zone density too low |
| Idle time/session | <5% | No dead moments | >10% = ADD MORE STUFF |
| Journal completion (D7) | >20% | Collectors engaged | <10% = discoveries too hidden |
| Creatures revived (D7) | 3+ | Biology system landing | <1 = DNA too hard to find |
| "Nothing to do" survey | <5% | THE failure signal | >10% = fundamental design failure |

### The "Dead Moment" Detector

Real-time alert: if >5% of active players are idle for >60 seconds in the same zone → investigate immediately.

Response protocol:
1. Check zone density (not enough content?)
2. Check player goals (unclear what to do next?)
3. Check mechanics (something confusing?)
4. Fix: Add scanner ping / drone alert / visible new object

---

## 17. Accessibility

| Feature | Implementation | Why |
|---------|---------------|-----|
| Colorblind support | All color-coded info has shape/icon backup | 8% of male players are colorblind |
| Large text option | All text scales with system settings | Readability for all |
| One-hand mode | All buttons reachable with one thumb | Accessibility + convenience |
| Sound descriptions | Visual indicators for all audio events | Deaf/HoH players |
| Simple mode | Reduced UI, fewer choices at once | Younger/cognitive accessibility |
| No time pressure | Nothing bad happens if you stop. Ever. | Anxiety-free play |
| No failure states | Can't die. Can't lose. Only build. | Removes performance anxiety |
| Adjustable text speed | Scan notes and logs display at player's pace | Reading accommodation |
| Haptic alternatives | All haptic events have visual equivalent | Players with haptic disabled |
| Motor accessibility | Auto-collect option, aim assist on scanner | Reduced motor demands |

---

## 18. Summary

Resurrection Protocol is a game where you're a robot on a dead planet and you bring it back to life. You start with a rock and end with a living world full of forests, oceans, creatures, and blue sky. There's always something to do, always something to find, and the planet visibly transforms — then RESPONDS to — your work.

The world remembers you. The creatures know you. The planet wakes up because of you.

Simple to understand. Impossible to put down. Impossible to forget.

**Dead world. One robot. Build everything.**
