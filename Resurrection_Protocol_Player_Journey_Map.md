# Player Journey Map: Resurrection Protocol

---

## How The First 30 Minutes Work

The first 30 minutes teach EVERYTHING by DOING. No tutorial screens. No text walls. The player is always active, always finding something, always building something.

**Rule:** The player should never go more than 60 seconds without DOING something meaningful.

---

## Flow Overview

```mermaid
graph TD
    A[0-3 min: Wake Up + First Tools] --> B[3-7 min: Build First Base];
    B --> C[7-12 min: Explore + Find Cave];
    C --> D[12-16 min: Mine + Discover Ore];
    D --> E[16-20 min: Research + Unlock New Tech];
    E --> F[20-25 min: Build Machines + Drones];
    F --> G[25-30 min: Reach New Zone + Big Discovery];

    A -.- A_Do(DO: Dig, Craft, Scan)
    B -.- B_Do(DO: Place walls, Build smelter)
    C -.- C_Do(DO: Walk, Climb, Find secrets)
    D -.- D_Do(DO: Mine, Collect, Fill inventory)
    E -.- E_Do(DO: Use lab, Learn recipes, Combine)
    F -.- F_Do(DO: Automate, Deploy drones, Upgrade)
    G -.- G_Do(DO: New area, New creatures, New materials)
```

---

## Minute-By-Minute Breakdown

### Minute 0-3: Wake Up + First Tools

**What happens:**
- Screen powers on. Prometheus boots up. Simple animation: eyes light up, stands up.
- Player is on a flat plain of glass and ash. Broken junk all around.
- A blinking icon appears on a piece of scrap metal nearby → tap it.
- Prometheus picks it up. **"Iron Scrap x3"** pops up.
- More icons appear on nearby objects. Player taps them all.

**What the player DOES:**
| Second | Action | Result |
|--------|--------|--------|
| 0-15 | Watch boot-up (short!) | Prometheus stands, ready |
| 15-30 | Tap first scrap piece | Gets Iron Scrap. Satisfying *clink* |
| 30-60 | Tap 4 more pieces nearby | Gets Iron, Copper, Silicon |
| 60-90 | Crafting icon pulses → tap it | Sees: "Stone Pick — needs 5 Iron" ✓ |
| 90-120 | Craft the pick | Pick appears in hand. Can now mine rocks |
| 120-150 | Hit a rock with pick | Rock breaks! Ore falls out! |
| 150-180 | Collect ore, craft Scanner | Scanner lets you see hidden stuff |

**What's learned (without being told):**
- Tap stuff = pick it up ✓
- Collect materials = craft tools ✓
- Better tools = access more stuff ✓

**Engagement check:** Player has crafted 2 things and collected 10+ items in 3 minutes. Hands are busy. Brain is engaged.

---

### Minute 3-7: Build First Base

**What happens:**
- Scanner reveals a flat area with a faint blue outline → "Good spot for a base"
- Build menu opens for the first time. Three things available:
  - **Workbench** (unlocks more crafting)
  - **Storage Box** (hold more stuff)
  - **Smelter** (turn ore into metal bars)

**What the player DOES:**
| Minute | Action | Result |
|--------|--------|--------|
| 3:00 | Walk to blue area | Arrive at build spot |
| 3:30 | Open build menu | See 3 options with clear icons |
| 4:00 | Place Workbench | Snaps into position. Prometheus builds it (2 sec animation) |
| 4:30 | Place Storage Box | Inventory expands. Relief — more space! |
| 5:00 | Place Smelter | Needs fuel. Look around — glowing energy nodes nearby |
| 5:30 | Collect energy nodes | Smelter fires up! Feed it raw ore |
| 6:00 | Smelt first iron bar | *Ding!* "Iron Bar x1" — feels valuable |
| 6:30 | Workbench shows new recipes | Pick Lv2, Metal Wall, Scanner Lv2 — things to build! |

**What's learned:**
- Build stuff by placing it in the world ✓
- Machines need resources to run ✓
- Better stations = more recipes ✓

**The hook:** The Workbench shows 6 recipes but 3 need materials you DON'T HAVE YET. Where do you find Crystal? Where's Copper Ore? The game just gave you reasons to explore.

---

### Minute 7-12: Explore + Find Cave

**What happens:**
- Scanner Lv2 detects something underground nearby (pulsing icon on ground)
- Player walks toward it. Finds a crack in the glass → entrance to a cave!
- Cave is dark. Prometheus's eyes light up (built-in flashlight).
- Inside: glowing crystals, ore veins, old machines, a small puzzle.

**What the player DOES:**
| Minute | Action | Result |
|--------|--------|--------|
| 7:00 | See scanner ping → walk toward it | Discover cave entrance |
| 7:30 | Enter cave | New environment! Dark, glowing things |
| 8:00 | Find Crystal Ore on wall → mine it | NEW MATERIAL! "Crystal Ore x5" |
| 8:30 | Go deeper → find a locked door | Needs a key or tool you don't have yet (tease!) |
| 9:00 | Turn left → find a broken machine | Scan it → "Ancient Drill Blueprint (Partial)" |
| 9:30 | Keep exploring → find a memory chip on ground | Pick up → 5-second clip of old world (short!) |
| 10:00 | Find rare ore vein (copper + crystal mixed) | Mine it! Big reward |
| 10:30 | Discover underground pool | Scan water → "Pure H₂O — useful for terraforming" |
| 11:00 | Find exit on other side | Emerge somewhere NEW on surface |
| 11:30 | See: a ruined building in the distance | New thing to explore (later) |

**What's learned:**
- Explore = find new zones ✓
- Scan everything = get blueprints and knowledge ✓
- Some things are locked for later (keeps you curious) ✓
- The world has LAYERS — surface, caves, depths ✓

**Engagement check:** In 5 minutes of exploration, the player found: 2 new materials, 1 blueprint piece, 1 story clip, 1 locked mystery, 1 new zone entrance. That's a discovery roughly every 50 seconds.

---

### Minute 12-16: Mine + Discover

**What happens:**
- Player has Crystal Ore. Back at base, the Workbench now highlights new recipes that use it.
- But also: the Smelter can process Crystal Ore into Crystal Shards (more useful form).
- While smelting, scanner picks up something buried nearby.

**What the player DOES:**
| Minute | Action | Result |
|--------|--------|--------|
| 12:00 | Return to base with loot | Satisfying inventory dump |
| 12:30 | Put Crystal Ore in Smelter | Processing... (15 seconds, not minutes!) |
| 13:00 | While waiting: scanner blips nearby | Walk over, dig → find buried tech part |
| 13:30 | Smelter dings! Crystal Shards ready | Can now craft Crystal Pick (mines faster) |
| 14:00 | Craft Crystal Pick | Upgrade! Old pick replaced. Visible improvement |
| 14:30 | New recipe available: "Research Lab" | Needs: 5 Iron Bars + 3 Crystal Shards + 1 Circuit |
| 15:00 | Have everything except Circuit | Scanner shows circuits in the ruin building you saw earlier |
| 15:30 | Quick run to ruin → grab Circuit from debris | Got it! |

**What's learned:**
- Smelting makes better materials ✓
- Upgrades feel good and are visible ✓
- The game always points you toward the next thing ✓
- Wait times are SHORT (seconds, not minutes) ✓

**The hook:** Research Lab recipe is ready to build. The player KNOWS it will unlock new stuff. They rush back to build it.

---

### Minute 16-20: Research + Unlock New Tech

**What happens:**
- Player builds the Research Lab. It's bigger than other buildings — feels important.
- First thing: the partial blueprint from the cave can now be studied.
- Also: the memory chip can be decoded. And the water sample can be analyzed.

**What the player DOES:**
| Minute | Action | Result |
|--------|--------|--------|
| 16:00 | Build Research Lab | Big placement, satisfying build animation |
| 16:30 | Insert blueprint fragment | "Researching... Ancient Drill" (30 sec timer) |
| 17:00 | While waiting: insert water sample | "Analyzing... H₂O Purification Method" |
| 17:30 | Decode memory chip | Short clip plays: scientist saying "The soil can be saved" |
| 18:00 | Drill research complete! | NEW RECIPE: Power Drill — mines 3x faster, reaches deep ore |
| 18:30 | Water research complete! | NEW RECIPE: Water Pump — start creating water sources |
| 19:00 | Craft Power Drill | Big upgrade. Can now break through hard rock |
| 19:30 | Test drill on previously unbreakable rock | CRUMBLES! New stuff behind it! |

**What's learned:**
- Research Lab turns mystery items into useful tech ✓
- Multiple research projects can run at once ✓
- Breakthroughs unlock both TOOLS and WORLD ACCESS ✓

**Engagement check:** In 4 minutes, the player unlocked 2 new recipes, decoded a story piece, and broke into a previously locked area. Constant momentum.

---

### Minute 20-25: Build Machines + Drones

**What happens:**
- The Power Drill opened a new path. Inside: a drone blueprint (complete!).
- Player can now build their first drone. This is a BIG moment — first helper.
- Meanwhile, the Water Pump lets them start the first terraforming action.

**What the player DOES:**
| Minute | Action | Result |
|--------|--------|--------|
| 20:00 | Explore new area (behind drilled rock) | Find: Drone Blueprint + Rare Ore |
| 20:30 | Back to Workbench → "Mining Drone" recipe available | Needs: 5 Iron Bars, 2 Crystal Shards, 1 Circuit |
| 21:00 | Craft the Mining Drone | A little robot buzzes to life! |
| 21:30 | Assign drone to mine iron | It flies off and starts working FOR you |
| 22:00 | Build Water Pump near the underground pool | Water starts flowing to surface |
| 22:30 | Place water at a dirt patch | Soil gets wet. A tiny UI hint: "Fertile Soil Created" |
| 23:00 | New recipe unlocked: "Seed Pod" | Needs: Organic Material (where is that??) |
| 23:30 | Scanner pings something in the wet soil | DIG! → "Dormant Seed" found! |
| 24:00 | Plant the seed in fertile soil | A tiny green sprout appears. FIRST PLANT! |
| 24:30 | Drone returns with iron! Notification: "Drone delivered 12 Iron Ore" | Automation working! |

**What's learned:**
- Drones work FOR you while you do other stuff ✓
- Terraforming changes the world visibly ✓
- New actions unlock new discoveries (water → seeds) ✓
- The planet is responding to what you do ✓

**The hook:** That tiny plant is ALIVE. The first living thing on a dead world. The player made that happen. They want MORE.

---

### Minute 25-30: Reach New Zone + Big Discovery

**What happens:**
- The player's map shows a zone boundary nearby they couldn't reach before (needed Power Drill or Crystal Pick).
- They break through → NEW ZONE: Underground Caves (proper, not just the small tunnel from before).
- Massive cavern. Glowing mushrooms. Strange sounds. New ores on every wall.
- And in the center: a huge ancient machine, dormant.

**What the player DOES:**
| Minute | Action | Result |
|--------|--------|--------|
| 25:00 | See zone barrier → use Power Drill to break in | NEW ZONE UNLOCKED! Fanfare sound! |
| 25:30 | Enter massive underground cavern | Wow moment — huge, glowing, beautiful |
| 26:00 | Scan glowing mushrooms | "Bioluminescent Organism — can be farmed!" |
| 26:30 | Mine new ore type (Cobalt!) | NEW MATERIAL in inventory |
| 27:00 | Find ancient machine in center | Scan → "Geothermal Generator — needs repair" |
| 27:30 | Check repair requirements | Need parts you can craft + parts you need to FIND |
| 28:00 | Spot 2 side tunnels (locked behind different tools) | Future exploration teased |
| 28:30 | Find a creature fossil in the wall! | Scan → "DNA Sample: Cave Beetle" |
| 29:00 | Head back toward base (or keep going — player choice) | |
| 29:30 | Base notification: "Plant has grown!" | The sprout is now a small bush. World is changing! |

**Session end state — the player now has:**
- A base with Workbench, Smelter, Storage, Research Lab ✓
- A Mining Drone working automatically ✓
- A water system with first plant growing ✓
- Crystal Pick + Power Drill (2 tool upgrades) ✓
- A new zone discovered (Underground Caves) ✓
- A machine to repair (big goal) ✓
- 2 locked tunnels to reach later (curiosity hooks) ✓
- A DNA sample (tease for creature revival) ✓
- 3+ research projects they COULD start ✓

**How many things can the player do when they come back?**
1. Repair the ancient machine
2. Research the DNA sample
3. Farm the glowing mushrooms
4. Explore the locked tunnels (once they get the right tool)
5. Collect drone deliveries
6. Plant more seeds
7. Build new recipes from cobalt
8. Go find more blueprint fragments
9. Smelt new ores
10. Expand their base

**Ten things. That's the target. When the player leaves, they should have 10+ things calling them back.**

---

## What Keeps Players Playing (Session 2 and Beyond)

### Session 2 (Day 1, second play): ~15 minutes
- Collect drone deliveries (instant reward on login)
- Plant has grown! Water area expanded. The world is CHANGING.
- Research DNA → unlock Incubation Chamber recipe
- Repair ancient machine → GEOTHERMAL POWER! Unlimited energy!
- Energy unlocks: Electric Furnace, Advanced Lab, Bigger Drones

### Session 3-5 (Days 1-2): Building momentum
- First creature revived (Cave Beetle — small, cute, scurries around base)
- Electric tools unlock faster mining and building
- Green Valley zone starts forming (your terraform work is VISIBLE)
- Build a vehicle (Rover) → explore 3x faster
- Find ocean entrance (can't enter yet — need Submarine research)

### Session 6-10 (Days 2-4): Opening up
- Multiple drones working. Base is a productive hub.
- Forest growing. Weather starting to change (less ash).
- Submarine unlocked → OCEAN ZONE opens (huge new area)
- First "big creature" revived (something impressive)
- Sky is noticeably lighter (was purple, now orange-gray)

### Session 11-20 (Days 4-10): The world is ALIVE
- Full ecosystem forming: creatures interact, food chains
- Weather control unlocked (you can make it rain)
- Mountain zone accessible (glider/jetpack)
- Multiple biomes thriving: forest, lake, underground garden
- The planet looks COMPLETELY different from when you started

### Session 20+ (Day 10+): Mastery and expansion
- Flying vehicles → Floating Islands zone
- Space rockets → Space Debris zone
- Full automation: factory-style production chains
- Custom creature creation (DNA combining)
- Challenge zones: timed runs, boss encounters, rare loot
- The world is a living masterpiece YOU built

---

## The "Always Something To Do" Chart

At every stage, the player has options across ALL activity types:

| Stage | BUILD | EXPLORE | RESEARCH | COLLECT | TERRAFORM | DISCOVER |
|-------|-------|---------|----------|---------|-----------|----------|
| First 30 min | Base, tools, smelter | Cave, ruins, new zone | Lab projects, blueprints | 5+ material types | First water, first plant | Memory chip, DNA sample |
| Hours 1-3 | Machines, drones, vehicles | 2-3 zones open | 10+ projects available | 12+ materials | Rivers, small forest | 5+ creatures, signals |
| Hours 3-10 | Underwater base, sky platform | 5+ zones | Advanced tech trees | 25+ materials | Full biomes, weather | Creature ecosystem, story |
| Hours 10+ | Mega builds, space station | All zones + secrets | All tech maxed | 40+ materials | Full planet transformation | 100% journal possible |

---

## Pacing Rules (For Designers)

1. **Something new every 2-3 minutes.** New material, new recipe, new area, new creature, new story bit.
2. **Never wait more than 30 seconds** for any timed process. If research takes time, there are other things to do RIGHT NOW.
3. **Every unlock opens 2+ new paths.** One key never opens one door — it opens three.
4. **Show what's NEXT.** Research tree, locked zones, and grayed-out recipes all say "keep going."
5. **Reward exploration ALWAYS.** No empty corners. Every cave has something. Every ruin has a find.
6. **Let the world respond.** Plant a tree → see it grow. Clear the air → see the sky change. Revive a beetle → see it scurry.
7. **Multiple scales of goals.** Something finishable in 1 minute, 5 minutes, 30 minutes, and 3 hours — all active at once.
8. **No punishment.** You can't die. You can't lose progress. You can only move forward.
9. **Celebrate everything.** New discovery → sound effect + particle burst + journal entry. Make the player feel smart.
10. **Simple words always.** If a 10-year-old wouldn't understand the tooltip, rewrite it.

---

## Key Metrics (What We Measure)

| What We Track | Why | Target |
|---------------|-----|--------|
| Time to first craft | Is the start too slow? | <90 seconds |
| Time to first base building | Are they engaged enough to commit? | <5 minutes |
| Items discovered per session | Are we delivering enough "new"? | 5+ per 10 min |
| Zones entered in first week | Is progression pace right? | 3+ zones by day 7 |
| Return within 24 hours | Did we hook them? | >50% |
| Session count per day | Is there enough to do? | 2-4 sessions |
| Journal completion % | Are collectors engaged? | 20%+ after 7 days |
| Creatures revived | Is the biology system landing? | 3+ by day 7 |
| Terraform actions taken | Is world-building satisfying? | 10+ by day 7 |
| "Nothing to do" survey response | THE failure signal | <5% of players |

---

## One Sentence Summary

**Every time you pick up this game, something cool happens within 60 seconds, and when you put it down, you already know 5 things you want to do next time.**
