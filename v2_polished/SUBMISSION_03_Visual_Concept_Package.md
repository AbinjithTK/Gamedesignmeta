# RESURRECTION PROTOCOL
## Visual Concept Package

---

### 1. Art Direction Statement

**"Beautiful Ruin."**

This is a dead world that still looks like something worth saving. The visual tone sits between haunting beauty and hopeful decay. Think: Hayao Miyazaki drew a post-nuclear landscape. Everything is broken but bathed in strange, gorgeous light. The purple sky makes even rubble look like art.

As players rebuild, the world gets MORE colorful — that visual progression IS the reward. Start in purple silence. End in green, blue, living color.

**Reference Triangle:**
- Miyazaki's post-apocalypse (Nausicaä's toxic jungle — beautiful and dangerous)
- Monument Valley's isometric elegance (clean geometry, bold color, readable at a glance)
- Frostpunk's atmosphere (weight, consequence, weather as mood)

---

### 2. Visual Perspective: Isometric

**Why isometric:**
- Shows your shelter AND the world around it simultaneously
- Perfect for mobile (no camera rotation needed, tap-friendly)
- Beautiful at small screen sizes (clean silhouettes)
- Easy to read social situations (see who's nearby, what they're doing)
- Proven on mobile (Clash of Clans, Last Day on Earth, Frostpunk Mobile)

**Camera rules:**
- 45° isometric angle, fixed
- Pinch to zoom (shelter detail ↔ map overview)
- Tap to move character / interact
- Pan by dragging
- No rotation (keeps visual consistency, reduces disorientation)

---

### 3. Color System

**The Grand Color Journey (as you restore the world):**

```
START:    Purple + Gray + Amber glow (dead, quiet, your light is the only warmth)
MONTH 1:  Purple + Green patches (your terraforming is visible!)
MONTH 2:  Blue sky emerging + expanding green + water blue
ENDGAME:  Full color — green land, blue sky, creatures in every shade. ALIVE.
```

**Functional Color Language:**

| Color | Hex | Meaning | Usage |
|-------|-----|---------|-------|
| Purple | `#7E57C2` | Dead world / mystery / locked | Sky, toxic zones, unexplored |
| Amber | `#FFB74D` | Energy / warmth / YOUR light | Battery, shelters, fire, smelters |
| Blue | `#42A5F5` | Information / water / AI | Scanner, HUD, restored water |
| Green | `#66BB6A` | Life / growth / restored | Plants, terraformed areas |
| Red | `#EF5350` | Danger / low battery / creatures | Radiation, warnings, aggression |
| Silver | `#B0BEC5` | Robots / neutral / metal | All player characters, machinery |
| Gold | `#FFD54F` | Rare / discovery / reward | DNA fragments, legendary items |

---

### 4. Zone Visual Identity

| Zone | Palette | Key Visual Elements | Mood |
|------|---------|--------------------:|------|
| **Glass Plains** | Purple glass + amber ruins + silver robots | Reflective ground, scattered metal, gentle rolling terrain | Empty workshop — "fill me" |
| **Crystal Caves** | Deep blue + cyan glow + pink crystal | Massive crystal formations, underground pools, bioluminescence | Magical geode |
| **Radiation Zones** | Sickly green + warning red + dark rock | Glowing ground, distorted air, heavy creatures | Dangerous beauty |
| **Military Ruins** | Gray concrete + rust orange + dark shadows | Blast craters, collapsed buildings, war machines | Heavy history |
| **Restored Valleys** | Bright green + sky blue + flower colors | Player-placed vegetation, flowing water, creatures | Pride manifest |
| **Ocean Floor** | Deep blue gradient + coral warm + bioluminescent | Sunken buildings, dead coral reviving, fish schools | Peaceful depth |
| **Mountains/Sky** | White snow + sunset orange + wind blue | Exposed peaks, turbines spinning, view of the whole map | Freedom, perspective |

---

### 5. Character Design: The Robots

**Design Principle:** All 50 robots share the same base body but customize through upgrades and wear.

**Base Robot:**
- Height: roughly human-child proportioned (1.2m equivalent)
- Shape: chunky rectangle body, rounded edges (friendly, not military)
- Two circular eyes (binocular-style, glow amber when powered)
- Two modular arms (tool sockets visible)
- Short sturdy legs (stompy, characterful walk cycle)
- Small antenna (wiggles with state: curious, alert, sleepy)
- Backpack module (shows current tech level)

**Customization through gameplay (NOT purchase):**

| Tech Level | Visual Change |
|-----------|---------------|
| Scrap (start) | Dented, mismatched panels, one dim eye |
| Iron | Clean plating, both eyes bright, tool rack visible |
| Electric | Blue energy lines trace the body, antenna upgraded |
| Crystal | Crystal accents on shoulders, lens over one eye |
| Nuclear | Glowing core visible in chest, floating elements |

**Shutdown state:** Eyes dark. Antenna drooped. Body slumped. Instantly readable: "this player needs help (or is lootable)."

---

### 6. Shelter Visuals

**Visual progression of a shelter over time:**

```
DAY 1:   [Simple room]
         4 wooden walls, flat roof, single solar panel, door.
         Looks vulnerable. IS vulnerable.

DAY 7:   [Fortified home]  
         Iron walls, turret on corner, camera above door,
         small creature pen with a beetle inside.
         Looks defended. Feels like YOURS.

DAY 21:  [Mini-fortress]
         Crystal walls glowing faintly, drone patrol circle visible,
         Storm Hawk on the roof, garden patch growing beside it.
         Looks impressive. Others notice.

DAY 45:  [Compound]
         Connected to 3 other shelters. Shared wall perimeter.
         Nuclear reactor humming. Multiple creatures visible.
         Looks like a COMMUNITY. That's the point.
```

**Raid damage is visible:** Scorched walls, broken panels, patched repairs — your shelter tells its own story of what it survived.

---

### 7. Creature Visual Style

**All creatures follow:**
- Rounded forms (never spiky/aggressive baseline — even predators are "cool," not "scary")
- Bioluminescent accents (glow markings that indicate mood/species)
- Simple color palette per species (2-3 colors max)
- Readable silhouette at isometric distance (know what it is from far away)
- Size indicates tier clearly (tiny = common, massive = legendary)

**Examples:**

| Creature | Shape Language | Colors | Glow |
|----------|--------------|--------|------|
| Glow Beetle | Round shell, stubby legs | Blue-green iridescent | Pulsing teal |
| Rust Hound | Lean, canine, alert ears | Orange-brown + silver joints | Amber eyes |
| Crystal Stalker | Low, angular, lizard-like | Transparent crystal + deep blue | Pink internal glow |
| Shield Tortoise | Dome shell, massive, slow | Gray-green + mossy | Warm amber underneath |
| Storm Hawk | Wingspan, sharp geometry | Silver + electric blue | Wing-edge lightning |
| Radiation Bear | Massive bulk, heavy stance | Dark brown + green radiation glow | Green cracks in fur |
| Leviathan | Whale-serpent, enormous | Deep purple + gold markings | Trailing light particles |

---

### 8. UI Design (Isometric Mobile)

**Principle: The world IS the interface. Minimal HUD overlay.**

```
┌─────────────────────────────────────────────┐
│  [🔋 73%]              [12:47 cycle time]   │  ← Battery + Day/Night
│                                             │
│                                             │
│           [ISOMETRIC WORLD VIEW]            │
│                                             │
│         (tap anything to interact)          │
│                                             │
│                                             │
│  [🏠]  [🔨]  [📡]  [🧬]  [💬]             │  ← Home/Build/Scan/Creatures/Chat
└─────────────────────────────────────────────┘
```

- **Top left:** Battery bar (always visible — your life)
- **Top right:** Day/night cycle indicator
- **Bottom:** 5 action buttons (Home, Build, Scan, Creatures, Social)
- **Center:** The world. Tap to move. Tap objects to interact. Long-press for info.

**When tapping an object:**
- Floating tooltip appears above it (name, status, action available)
- One-tap interaction (no sub-menus for common actions)

**Build mode:**
- Grid overlay appears on your plot
- Drag items from palette onto grid
- Green = valid placement, Red = blocked
- One tap confirms

---

### 9. AI Art Generation Prompt Hierarchy

**To maintain visual consistency, generate assets in this ORDER:**

**Step 1 — Foundation Assets (generate these FIRST, use as style reference for everything after):**

1. The Robot (base model, all angles, all states: active, shutdown, mining, building)
2. The Glass Plains environment (ground texture, sky gradient, ambient light)
3. One complete shelter (all upgrade tiers shown)

**Step 2 — Environment Extensions (reference Step 1 for style):**

4. Crystal Caves (use robot scale for size reference)
5. Military Ruins (use shelter architecture style as human-building reference)
6. Radiation Zone (use glass plains palette shifted toward green/red)

**Step 3 — Creatures (reference the robot's design language: rounded, readable, friendly-to-cool):**

7. Each creature tier (use robot next to creature for scale)
8. Creature states (idle, alert, attacking, tamed)

**Step 4 — UI & Effects:**

9. HUD elements (match color system established in Step 1)
10. Particle effects (match glow colors from creatures/crystals)

---

### 10. Key Art Prompts (For AI Image Generation)

**Prompt 1 — Hero Shot (Game Cover):**
```
Isometric view of a small glowing robot standing on a vast purple glass plain, looking at the ruins of a city in the distance. Purple-lavender sky. Scattered amber lights from the robot's shelter behind it. In the far distance, hints of green where restoration has begun. Mood: lonely but hopeful. Style: Monument Valley meets Nausicaä. Clean, geometric, beautiful. Mobile game key art.
```

**Prompt 2 — The Robot (Character Sheet):**
```
Character design sheet of a small chunky robot, approximately child-sized. Isometric perspective. Rounded rectangular body, two large circular eyes glowing amber, short sturdy legs, small wiggling antenna on top, modular tool arm, backpack module. Five states shown: active (walking), mining (arm extended), shutdown (slumped, eyes dark), scanning (blue ring emanating), building (placing a wall). Style: Astroneer meets WALL-E. Friendly, readable, characterful. Game-ready concept art.
```

**Prompt 3 — Shelter Progression:**
```
Isometric view showing four stages of a shelter side by side. Stage 1: simple wooden walls, basic door, one solar panel. Stage 2: iron walls, turret on corner, camera above door. Stage 3: crystal walls glowing faintly, drone patrolling, creature pen. Stage 4: compound with multiple connected shelters, nuclear reactor, lush garden growing beside crystal walls. Purple glass terrain beneath all. Consistent art style throughout. Clean isometric mobile game art.
```

**Prompt 4 — Creature Lineup:**
```
Isometric lineup of six creatures in order of size. Tiny glowing beetle (teal), medium wolf-like hound (amber/orange), camouflaged lizard (crystal/transparent), massive tortoise (gray-green with moss), hawk with lightning wings (silver/blue), enormous bear-like creature with radiation cracks (dark brown/green glow). All have rounded friendly forms with bioluminescent accents. Consistent style: colorful, clean, readable at small size. Mobile game creature concept art.
```

**Prompt 5 — The World (Overview):**
```
Bird's-eye isometric map of a post-apocalyptic planet. Glass terrain with purple reflections dominates. Scattered ruins (gray concrete). Player shelters visible as small glowing amber structures. One area has green patches (restored by players). A cave entrance visible. In the distance: mountains with snow. The sky transitions from purple at horizon to darker purple above. Small robots (dots with amber glow) moving on paths between shelters and ruins. Style: Frostpunk map overview meets Monument Valley aesthetics. Beautiful, haunting, inviting.
```

---

### Visual Direction Summary

The visual identity of Resurrection Protocol is built on three pillars:

1. **Purple to green:** The macro journey from death to life — visible in the sky, the ground, and the creatures
2. **Amber warmth in a cold world:** Your robot, your shelter, your fire — always the warm spot in the purple expanse
3. **Readable at a glance:** Isometric clarity means you always know: what's mine, what's dangerous, what's new, and who's nearby

Everything you see tells you something. Every color means something. And the world gets more beautiful because of YOUR work.

---

### 11. Sound Design Direction

**Principle:** Sound tells you what you cannot see. In isometric view, audio is your peripheral vision.

| Sound | What It Tells You | Emotional Purpose |
|-------|-------------------|-------------------|
| Mining: chunky *crack-tink* | "I'm making progress" | Satisfaction loop |
| Battery warning: ascending beep (slow → fast) | "Time running out" | Tension escalation |
| Creature nearby: species-specific growl/chittering | "Something's close — what direction?" | Spatial awareness |
| Another player walking: distant metallic footsteps | "Someone is near — friend or threat?" | Social tension |
| Shelter alarm: sharp ping (push notification too) | "Someone's at your door" | Urgency, even offline |
| Incubation reveal: musical rising chime + egg-crack | "IT'S HATCHING!" | Anticipation payoff |
| Lore scan: somber single piano note + page-turn | "History here" | Emotional weight |
| Restoration milestone: server-wide gentle bell cascade | "We did something together" | Collective pride |
| Rescue (charging another player): warm hum building to *ding* | "You saved them" | Gratitude, heroism |
| Shutdown: descending power-down whine + silence | "You're helpless" | Vulnerability |

**Ambient per zone:**
- Glass Plains: wind over glass (eerie, hollow, open)
- Crystal Caves: echoing drips, resonant hums, distant chimes
- Radiation Zone: crackling static, Geiger-counter ticking
- Military Ruins: creaking metal, distant thuds, wind through gaps
- Restored Areas: birdsong, water, rustling leaves (THE REWARD — you HEAR life returning)

**Music:** Minimal. Ambient drones that shift with zone. Never overwhelming. The world's sounds ARE the soundtrack. Music only swells during: Leviathan events, the first creature reveal, and the final restoration vote.

---

### 12. Visual States for Raid Damage

**How shelter damage reads in isometric view:**

| Damage Level | Visual | Player Reads As |
|:---:|---|---|
| 0% (intact) | Clean walls, lights on, antenna spinning | "Safe, nobody's been here" |
| 25% (probed) | Scuff marks on walls, one camera flickering | "Someone tried, didn't get in" |
| 50% (breached outer) | One wall cracked, debris on ground, smoke wisp | "They got through the first layer" |
| 75% (serious breach) | Open hole in wall, turret sparking, scattered items | "Major damage — what did they take?" |
| 100% (fully raided) | Walls standing but empty inside, door forced open, lights off | "They cleaned me out. Time to rebuild." |

Repair is visible too: patches show as slightly different-colored panels (your shelter tells its own war story).
