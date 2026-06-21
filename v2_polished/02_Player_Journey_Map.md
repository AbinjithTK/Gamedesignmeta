# Player Journey Map: Resurrection Protocol
### Version 2.0 | June 2026 | Competition Submission

---

## Document Info

| Field | Value |
|-------|-------|
| **Scope** | First 30 minutes (beat-by-beat) + Mid-game session + Endgame loop |
| **Design Rule** | Player never goes more than 60 seconds without DOING something meaningful |
| **North Star** | 5+ discoveries per 10 minutes at every stage |
| **Document Status** | Final — Competition Ready |

---

## Flow Overview

```
    FIRST 30 MINUTES (This Document)
    ─────────────────────────────────
    [0-3 min]  Wake Up + First Tools
         ↓
    [3-7 min]  Build First Base
         ↓
    [7-12 min] Explore + Find Cave
         ↓
    [12-16 min] Mine + Discover Ore
         ↓
    [16-20 min] Research + Unlock Tech
         ↓
    [20-25 min] Build Machines + Drones
         ↓
    [25-30 min] Reach New Zone + Big Discovery
```

---

## Minute-By-Minute Breakdown

### Minute 0-3: Wake Up + First Tools

**Player's first input wakes Prometheus.** Not a cutscene — a TAP. Agency from second zero.

**Beat Sheet:**

| Second | Player Action | Game Response | Emotion |
|:------:|--------------|---------------|---------|
| 0-5 | **Tap screen** | Prometheus's eyes flicker on. Stands up. | Agency — "I did that" |
| 5-15 | Look around (swipe) | Barren glass plain revealed. Scrap metal nearby with blinking icons. | Curiosity — "What is all this?" |
| 15-30 | **Tap first scrap piece** | Picks it up. "Iron Scrap ×3" pops up. Satisfying *clink* sound. | Satisfaction — "I can DO things" |
| 30-60 | Tap 4 more nearby objects | Gets Iron, Copper, Silicon. Each with unique pickup sound. | Momentum — "More, more" |
| 60-75 | Crafting icon pulses → **tap it** | Crafting menu opens. "Stone Pick — needs 3 Iron" ✓ (green = can afford) | Clarity — "I know what to do" |
| 75-90 | **Craft the pick** | Pick appears in hand. 0.5s celebration particle burst. | Pride — "I MADE something" |
| 90-110 | **Hit a rock with pick** | Rock cracks! Ore chunks scatter! Impact screen shake + *crack* sound. | Power — "I can break things!" |
| 110-130 | Collect scattered ore | Gets new material type (copper ore). Inventory grows. | Collection drive |
| 130-150 | Crafting icon pulses again → craft Scanner | Scanner appears. Blue ring emanates. Nearby objects highlight. | Wonder — "What else is here?" |
| 150-180 | **Use scanner on scrap pile** | "Damaged Circuit — Rare. Useful for: ???" logged in Journal. | Discovery — first journal entry! |

**What's learned (without being told):**
- ✅ Tap stuff = pick it up
- ✅ Collect materials = craft tools
- ✅ Better tools = access more stuff
- ✅ Scanner reveals hidden info
- ✅ Journal tracks everything

**Engagement check:** 2 items crafted, 10+ items collected, 1 journal entry — in 3 minutes. Hands constantly busy.

**Design note:** First craft at 75 seconds (target was 90 — we beat it by 15 seconds for extra snappiness).

---

### Minute 3-7: Build First Base

**What happens:** Scanner reveals a flat area with faint blue outline → "Suitable Location Detected"

**Beat Sheet:**

| Minute | Player Action | Game Response | Emotion |
|:------:|--------------|---------------|---------|
| 3:00 | Walk toward blue marker | Arrive at build spot. Build menu icon appears. | Purpose — "I'm going somewhere" |
| 3:30 | **Open build menu** | 3 options with clear icons: Workbench, Storage Box, Smelter | Clarity — limited choices = no overwhelm |
| 4:00 | **Place Workbench** | Snaps into position. Prometheus builds it (2 sec animation). Amber light flickers on. | Pride — "This is MY workshop" |
| 4:30 | **Place Storage Box** | Inventory capacity expands notification. Relief. | Relief — more space! |
| 5:00 | **Place Smelter** | Needs fuel. Nearby glowing energy nodes pulse brighter (the game helping). | Challenge — "I need something" |
| 5:30 | **Collect energy nodes** | Satisfying harvest. Smelter fires up with warm amber glow against purple sky. | THE "AHA" MOMENT — one warm light in a dead world |
| 6:00 | **Feed ore to smelter** | Processing bar (15 seconds). *Ding!* "Iron Bar ×1" — feels valuable. | Anticipation → Reward |
| 6:30 | Check Workbench | 6 new recipes shown. 3 craftable NOW. 3 need materials you DON'T HAVE YET. | Curiosity + Goals — "Where do I find Crystal?" |

**What's learned:**
- ✅ Build by placing structures in the world
- ✅ Machines need resources to run
- ✅ Better stations = more recipes
- ✅ Some things need materials from OTHER places (reason to explore)

**The hook:** Workbench shows recipes needing Crystal and Copper Ore. The player now has REASONS to explore. The game just created goals without telling you.

**Energy Budget Introduction:** The smelter uses 3 energy. Solar panel (shown grayed-out in build menu) produces 5. The player sees: "I'll need power eventually." Planted seed of future decision-making.

---

### Minute 7-12: Explore + Find Cave

**What happens:** Scanner Lv1 detects underground signal. Pulsing icon appears on ground nearby.

**Beat Sheet:**

| Minute | Player Action | Game Response | Emotion |
|:------:|--------------|---------------|---------|
| 7:00 | See scanner ping → walk toward it | Signal gets stronger (ping frequency increases). | Anticipation builds |
| 7:30 | Find crack in glass surface → **enter** | Transition to cave. Dark. Prometheus's eyes light up (flashlight). | Wonder — new environment! |
| 8:00 | **Mine Crystal Ore on wall** | NEW MATERIAL! "Crystal Ore ×5" + discovery particle burst + journal ping. | Dopamine — "I found something new!" |
| 8:30 | Go deeper → find locked door | "Requires: Crystal Key" (don't have yet). Door has visible keyhole. | Curiosity — "I'll come back for this" |
| 9:00 | Turn left → find broken machine | **Scan it** → "Ancient Drill Blueprint (Partial — 1/3 fragments)" | Goal created — "Find the other 2 parts" |
| 9:30 | Keep exploring → find memory chip on ground | Pick up → **5-second clip:** Children playing in a park. Laughter. Then static. | Emotion — "Humans were here..." |
| 10:00 | Find rare ore vein (copper + crystal mixed) | Mine it! Big reward — multiple materials at once. Satisfying. | Abundance — "Jackpot!" |
| 10:30 | Discover underground pool | **Scan water** → "Pure H₂O — Purity: 98%. Applications: Terraforming." Journal entry. | Knowledge — "This is useful later" |
| 11:00 | Find exit on other side of cave | Emerge somewhere NEW on surface. Different terrain visible ahead. | Expansion — "The world is bigger than I thought" |
| 11:30 | See: ruined building in distance | Scanner pings it. It's marked on your now-visible mini-map. | Future goal — "I'll go there next" |

**What's learned:**
- ✅ Explore = find new zones
- ✅ Scan everything = get blueprints and knowledge
- ✅ Some things are locked for later (keeps curiosity alive)
- ✅ The world has LAYERS (surface, caves, depths)
- ✅ Story is found, not told

**Engagement check:** In 5 minutes of exploration, the player found:
- 2 new materials
- 1 blueprint piece (1/3 — incomplete pattern tension!)
- 1 story clip
- 1 locked mystery
- 1 new zone exit
- 1 scannable water source

That's a discovery roughly every 50 seconds. Above our 90-second target.

---

### Minute 12-16: Mine + Discover

**Beat Sheet:**

| Minute | Player Action | Game Response | Emotion |
|:------:|--------------|---------------|---------|
| 12:00 | Return to base with loot | Satisfying inventory dump into storage. Numbers go up. | Collection satisfaction |
| 12:30 | Put Crystal Ore in Smelter | Processing... 15 seconds (NOT minutes). Timer visible. | Anticipation |
| 13:00 | While waiting: scanner blips nearby | Walk over, **dig** → find buried tech part! "Damaged Circuit ×2" | Surprise — "The game rewards my curiosity" |
| 13:30 | Smelter *dings!* | Crystal Shards ready. Can now craft Crystal Pick (mines faster). | Upgrade excitement |
| 14:00 | **Craft Crystal Pick** | Visible tool upgrade — old pick replaced. Shinier. Better sounds. | Power growth — "I'm getting stronger" |
| 14:30 | Workbench shows new recipe: "Research Lab" | Needs: 5 Iron Bars + 3 Crystal Shards + 1 Circuit. Have everything except Circuit. | Goal — clear, achievable |
| 15:00 | Scanner shows circuits in the ruin building spotted earlier | Direction clear. Quick run to ruin. | Purpose — "I know exactly where to go" |
| 15:30 | **Arrive at ruin → grab Circuit from debris** | Also find: a faded mural fragment (scan → "Educational facility. Purpose: Learning.") | Story + collection in one action |

**What's learned:**
- ✅ Smelting makes better materials
- ✅ Upgrades feel good and are VISIBLE
- ✅ The game always points toward the next thing (not with arrows — with LOGIC)
- ✅ Wait times are SHORT (seconds, not minutes)
- ✅ Even "side trips" reward you

**Energy system deepens:** Smelter ran out of fuel during this segment. Player collected more energy nodes. The seed: "I need consistent power eventually" — foreshadows Solar Panel at next tier.

---

### Minute 16-20: Research + Unlock New Tech

**Beat Sheet:**

| Minute | Player Action | Game Response | Emotion |
|:------:|--------------|---------------|---------|
| 16:00 | **Build Research Lab** | Bigger than other buildings. Impressive assembly animation. Glows blue when active. | Pride — "My base is growing" |
| 16:30 | Insert blueprint fragment | "Researching... Ancient Drill" (30 sec timer). Progress bar fills. | Anticipation + patience (short enough) |
| 17:00 | While waiting: **insert water sample** | "Analyzing... H₂O Purification Method" (another 30 sec — runs in parallel!) | Efficiency — "I'm doing two things!" |
| 17:30 | **Decode memory chip** | 5-second clip: Scientist saying "The soil can be saved. We just need time..." | Story + motivation — "My mission matters" |
| 18:00 | Drill research *dings!* | NEW RECIPE: Power Drill — mines 3× faster, reaches deep ore! Schematic unfolds beautifully. | Eureka! — major upgrade |
| 18:30 | Water research *dings!* | NEW RECIPE: Water Pump — create water sources! First terraforming tool! | Empowerment — "I can change the WORLD now" |
| 19:00 | **Craft Power Drill** | Big upgrade visible on Prometheus. Sound is chunkier. | Power growth |
| 19:30 | **Test drill on previously unbreakable rock** | CRUMBLES! Reveals a hidden chamber behind it! | "YES!" — barrier broken |

**What's learned:**
- ✅ Research Lab turns mystery items into useful tech
- ✅ Multiple research projects run simultaneously (no bottleneck)
- ✅ Breakthroughs unlock both TOOLS and WORLD ACCESS
- ✅ The story validates your mission

**Research Combo teased:** Lab shows: "Combine Crystal + Energy research = ???" — player sees the depth layer is there, waiting.

---

### Minute 20-25: Build Machines + First Drone + First Terraform

**Beat Sheet:**

| Minute | Player Action | Game Response | Emotion |
|:------:|--------------|---------------|---------|
| 20:00 | Explore chamber behind drilled rock | Find: **Complete Drone Blueprint** + Rare Ore vein! | Jackpot — "This is my reward for exploring" |
| 20:30 | Back to Workbench → "Mining Drone" recipe available | Needs: 5 Iron Bars, 2 Crystal Shards, 1 Circuit. (Can afford!) | "I can build this NOW!" |
| 21:00 | **Craft Mining Drone** | A little robot buzzes to life! Flies up, rotates, looks at you. Antenna wiggles. | Delight — "It's CUTE" |
| 21:30 | **Assign drone to mine iron** | It flies off toward rocks. Starts working. Audio: distant *tink-tink-tink*. | Empowerment — "Things work FOR me now" |
| 22:00 | **Build Water Pump near underground pool** | Water starts flowing through pipe to surface. Splash sound at output. | Control — "I'm reshaping this world" |
| 22:30 | **Place water at a dirt patch** | Soil darkens. Gets wet. UI hint: "Fertile Soil Created" | THE TERRAFORM MOMENT — first world change |
| 23:00 | New recipe unlocked: "Seed Pod" | Needs: Organic Material. Scanner pings something in the wet soil... | Curiosity — "What's down there?" |
| 23:30 | **DIG in wet soil** | "Dormant Seed" found! Been waiting 10,000 years underground! | Story + gameplay fusion |
| 24:00 | **Plant the seed in fertile soil** | Tiny green sprout appears. FIRST PLANT. Journal milestone: "First Life" | ✨ PEAK EMOTION — "I just created LIFE on a dead world" |
| 24:30 | Drone returns with iron! | Notification: "Drone delivered 12 Iron Ore" — appears in storage automatically. | Satisfaction — "Automation works!" |

**What's learned:**
- ✅ Drones work FOR you while you do other stuff
- ✅ Terraforming visibly changes the world
- ✅ New actions unlock new discoveries (water → seeds → life)
- ✅ The planet RESPONDS to what you do
- ✅ Automation multiplies your effort

**The emotional hook:** That tiny plant is the first living thing on a dead world in 10,000 years. The player made that happen. They want MORE.

---

### Minute 25-30: Reach New Zone + Big Discovery

**Beat Sheet:**

| Minute | Player Action | Game Response | Emotion |
|:------:|--------------|---------------|---------|
| 25:00 | See zone barrier → **use Power Drill to break in** | NEW ZONE UNLOCKED! Fanfare sound! "Underground Caves" title card fades in. | Achievement — "I earned this" |
| 25:30 | Enter massive underground cavern | Wow moment — huge space. Crystals glow. Bioluminescent mushrooms. Echoing drips. | AWE — "This is beautiful" |
| 26:00 | **Scan glowing mushrooms** | "Bioluminescent Organism — can be farmed! Colony Status: Dormant." Journal entry. | Discovery |
| 26:30 | **Mine new ore type** | "Cobalt ×8" — NEW MATERIAL. Blue-silver. Different sound than iron. | Collection drive expanded |
| 27:00 | Find MASSIVE ancient machine in center of cavern | **Scan** → "Geothermal Generator — Status: Damaged. Repair possible." | Major goal — "I WANT to fix this" |
| 27:30 | Check repair requirements | Need parts you can craft (good) + parts you need to FIND (exploration pull). | Planning — "I know what I need to do" |
| 28:00 | Spot 2 side tunnels (locked behind different tools) | One needs submarine (water tunnel). One needs drill upgrade. | Future goals — "I'll be back" |
| 28:30 | Find **creature fossil** in the wall! | Scan → "DNA Sample: Glass Beetle — Species Status: Extinct. Revival: Possible." | Wow — "I can bring it BACK?" |
| 29:00 | Head back toward base | World feels different now. You've been underground. Surface feels new again. | Perspective shift |
| 29:30 | Base notification: "Plant has grown!" | The sprout is now a small bush. Visibly larger. Leaves moving. | Joy — "The world is CHANGING" |

---

## Session End State (Minute 30)

The player now has:

| Category | What They Have |
|----------|---------------|
| **Base** | Workbench, Smelter, Storage, Research Lab |
| **Tools** | Crystal Pick, Power Drill, Scanner |
| **Automation** | 1 Mining Drone (working) |
| **Terraform** | Water system active, first plant growing |
| **Upgrades** | 2 tool upgrades visible on Prometheus |
| **Zones** | Glass Plains + Underground Caves (entered) |
| **Discoveries** | 1 DNA sample, 2 memory chips, 1 blueprint fragment |
| **Goals Active** | 10+ things calling them back |

### The "10 Things To Do Next" Test

When the player puts down the game, they should have 10+ things pulling them back:

1. Repair the ancient Geothermal Generator
2. Research the DNA sample (revive first creature?)
3. Farm the glowing mushrooms
4. Explore the 2 locked tunnels (need better tools)
5. Collect drone deliveries
6. Plant more seeds / expand terraform area
7. Build new recipes from Cobalt
8. Find the other 2 blueprint fragments (1/3 found)
9. Smelt new ores into new materials
10. Expand base with new structures
11. Decode the memory chip found earlier
12. Follow the scanner signal that's been pinging in the distance

**Twelve things. That's the target. When the player leaves, they should have 10+ things calling them back.**

---

## Mid-Game Session Deep Dive (Hour 5-6)

### Context: The Player at Hour 5

By hour 5, the player has:
- Full base with automation running
- Tech Level 3 (Electric)
- 3-5 creatures revived and released
- Green Valley partially formed (visible green patches)
- Multiple drones collecting
- Sky noticeably lighter (purple → gray-purple)

### A Typical 15-Minute Mid-Game Session

| Minute | Action | Systems Engaged | Emotion |
|:------:|--------|----------------|---------|
| 0:00 | **Login** | — | "What happened while I was gone?" |
| 0:30 | Collect drone deliveries (auto-popup) | Automation, Collection | Instant reward — "Free stuff!" |
| 1:00 | Check research → 2 projects complete! | Research | Eureka × 2 |
| 1:30 | New recipe: Electric Furnace. Build it immediately. | Building, Energy Budget | Upgrade satisfaction |
| 2:00 | Notice: plant area has expanded. 3 new sprouts grew while away. | Terraform, Living Time | Pride — "My world is growing without me" |
| 3:00 | Creature notification: "Glass Beetle found something" | Creatures as tools | Curiosity — "What did it find?" |
| 3:30 | Follow beetle → it's near a buried object. **Dig** → Rare blueprint! | Creature, Exploration, Research | Delight — creature HELPED me |
| 4:30 | Research the blueprint (starts 30-sec timer) | Research | Anticipation |
| 5:00 | While waiting: explore new cave tunnel (just unlocked with drill upgrade) | Exploration | Adventure |
| 6:00 | Find 2nd blueprint fragment (2/3 now!) | Discovery, Incomplete Pattern | "So close! Where's the 3rd?" |
| 7:00 | Research *dings*! New recipe: Scout Drone | Research → Building | Goal shift — "I want to build this" |
| 8:00 | Build Scout Drone. Assign to "explore sector 4" | Building, Automation | "It'll find things FOR me" |
| 9:00 | Return to Green Valley. Plant 5 more seeds. Water flows nicely. | Terraform | Zen/creativity |
| 10:00 | A Moss Rabbit does something unexpected: it FOLLOWS a beetle around | Creatures, Emergent behavior | Delight — "They interact!" |
| 11:00 | Scout drone returns! "Anomaly detected in Sector 4: Unknown Signal" | Automation → Exploration hook | "I need to go there next time" |
| 12:00 | Check energy budget. Running low. Build another solar panel. | Energy management, Decisions | Strategic thinking |
| 13:00 | Stand on hill, look at valley. Green patches. Flowing water. Creatures moving. | World Change (visible) | PRIDE — "I built all of this" |
| 14:00 | Set research to run overnight. Assign drones to new routes. | Setup for next session | Planning |
| 15:00 | **Logout.** Know exactly what to do tomorrow: go to Sector 4, find 3rd blueprint. | — | Strong return hook |

**Session analysis:**
- Discoveries in 15 minutes: 8 (blueprint, creature behavior, scout report, recipe, research results ×2, world growth, energy challenge)
- That's 5.3 per 10 minutes ✓ (above north star)
- Dead moments: 0 (always something happening or something to move toward)
- Sessions engaged: Build, Explore, Research, Terraform, Creature, Automation — ALL SIX in one session

---

## Endgame Loop (Hour 20+)

### Context: The Player at Hour 20

- Tech Level 5 (Quantum)
- 15+ creatures, full ecosystem forming
- Multiple zones open (Caves, Core, Valleys, Ocean started)
- Sky is blue-gray (almost clear)
- Full automation chains running
- World looks fundamentally DIFFERENT from start

### What Keeps Endgame Players Engaged

| Activity | Why It's Fresh | How Long It Lasts |
|----------|---------------|:-----------------:|
| Ocean zone (massive new area) | Entire underwater world to explore | 5-8 hours |
| Creature DNA combining | Variable results, surprise hybrids | Ongoing |
| Ecosystem balancing | Predator/prey chains need tuning | Ongoing |
| Mountain + Sky zones | Vertical exploration, new movement | 5-8 hours |
| Weather control | Change the world dynamically | Ongoing |
| Space zone (final) | Story conclusion, alien signal, the Choice | 3-5 hours |
| World optimization | Perfecting automation, base aesthetics | Endless |
| Journal 100% | Finding every last secret | 10+ hours |
| Screenshot moments | Showing off YOUR world | Endless |
| The Prometheus Paradox | Building toward the final choice | Ongoing emotional weight |

### Endgame Session Structure

```
LOGIN → Living world greets you (creatures move, weather happens, things grew)
  ↓
REVIEW → Check automation output, drone discoveries, research results
  ↓
MAJOR PROJECT → Work on current big goal (restore the ocean, reach space)
  ↓
SURPRISE → World consciousness moment (flowers bloom in your path)
  ↓
CREATIVE → Arrange habitats, optimize automation, design ecosystems
  ↓
DISCOVERY → Always something left unfound (0.5% journal completion per session)
  ↓
SETUP → Multiple long-term projects running in parallel
  ↓
LOGOUT → The world will keep growing while you're away
```

---

## Retention Flow Chart (Session-to-Session)

### What Brings Players Back by Day

| Day | Primary Hook | Secondary Hook | Emotion |
|:---:|-------------|----------------|---------|
| Day 1, Session 2 | Drone deliveries waiting | Research complete | "Free rewards!" |
| Day 1, Session 3 | Plant grew! World changed! | New recipe available | "It's ALIVE!" |
| Day 2 | New zone accessible | Creature can be revived | "So much to do" |
| Day 3 | Ecosystem forming | Daily discovery event | "My world is complex now" |
| Day 5 | Sky color noticeably different | Major zone to explore | "I'm really changing things" |
| Day 7 | Ocean/Mountain unlocking | Multiple creatures interacting | "This is MY planet" |
| Day 14 | World looks completely different from start | Story building toward choice | Identity invested |
| Day 30 | Full ecosystem, weather control | Space zone, final mystery | "I can't abandon this" |

---

## Pacing Rules (For Designers)

1. **Something new every 60-90 seconds.** New material, recipe, area, creature, story bit, or world change.
2. **Never wait more than 30 seconds** for any timed process. If research takes time, there are 5 other things to do RIGHT NOW.
3. **Every unlock opens 2+ new paths.** One key never opens one door — it opens three.
4. **Show what's NEXT.** Research tree, locked zones, grayed-out recipes all say "keep going."
5. **Reward exploration ALWAYS.** No empty corners. Every cave has something. Every ruin has a find.
6. **Let the world respond.** Plant → see it grow. Clear air → see sky change. Revive beetle → see it scurry.
7. **Multiple scales of goals.** Something finishable in 1 minute, 5 minutes, 30 minutes, and 3 hours — ALL active simultaneously.
8. **No punishment.** Can't die. Can't lose progress. Only forward.
9. **Celebrate everything.** Discovery → sound + particles + journal entry. Make the player feel smart.
10. **Simple words always.** If a 10-year-old wouldn't understand the tooltip, rewrite it.
11. **The "One More Thing" trigger fires once per session** when player appears to be wrapping up.
12. **Incomplete patterns persist.** Never let all active collections resolve in a single session.

---

## Key Metrics (What We Measure)

| What We Track | Why | Target | Red Flag |
|---------------|-----|--------|----------|
| Time to first craft | Is the start too slow? | <75 seconds | >120 seconds |
| Time to first base building | Engaged enough to commit? | <5 minutes | >7 minutes |
| Discoveries per 10 min | Delivering enough "new"? | 5+ | <3 |
| Zones entered in first week | Progression pace right? | 3+ by day 7 | <2 |
| Return within 24 hours | Did we hook them? | >50% | <35% |
| Sessions per day | Enough to do? | 2-4 | <1.5 |
| Journal completion (D7) | Collectors engaged? | 20%+ | <10% |
| Creatures revived (D7) | Biology system landing? | 3+ | <1 |
| Terraform actions (D7) | World-building satisfying? | 10+ | <5 |
| "Nothing to do" survey | THE failure signal | <5% | >10% |
| Idle time per session | Dead moments? | <5% | >10% |
| Session end with 0 active goals | Retention failure? | 0% (never happens) | Any occurrence |

---

## One Sentence Summary

**Every time you pick up this game, something cool happens within 60 seconds, and when you put it down, you already know 5 things you want to do next time.**
