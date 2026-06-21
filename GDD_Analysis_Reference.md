# Analysis of 6 Classic Game Design Documents

What each document did, what it got right, what's outdated, and what still applies with modern technology.

---

## 1. The Doom Bible (Tom Hall, 1992)

### What It Is
The original design document for DOOM — written by Tom Hall before id Software simplified it into the final product. It's 80+ pages covering characters, story, world design, weapons, enemies, and level concepts for what became one of the most influential games ever made.

### What It Proposed
- Named characters with backstories and personalities (a full cast of marines)
- A complex story with acts, cutscenes, and character development
- Detailed world-building with specific locations, cultures, and lore
- Inventory system, multiple interaction types, puzzle mechanics
- Hub-based level structure connecting thematic zones

### What Actually Shipped (What They Cut)
id Software stripped nearly everything from the Doom Bible. Final DOOM had:
- One unnamed marine (no personality, no backstory)
- No story during gameplay (just "kill demons")
- No inventory, no puzzles beyond keys/doors
- Linear levels, no hub structure
- Pure action: move, shoot, survive

### Key Lessons

| Lesson | Why It Matters |
|--------|---------------|
| **Scope kills projects** | The Doom Bible was too ambitious. The shipped game was a fraction of it — and it's the one that changed gaming. |
| **A great game can emerge from CUTTING a GDD** | The final DOOM is better BECAUSE they cut the story and characters. The simplicity IS the design. |
| **Identity comes from saying NO** | DOOM's identity ("fast, violent, visceral") only emerged when they removed everything that wasn't that. |
| **A GDD is a starting point, not scripture** | The Doom Bible is a thinking tool, not a blueprint. The real design happened during production. |
| **Environmental storytelling > exposition** | Even without the Doom Bible's story, DOOM tells stories through dead marines, bloody walls, and demon-infested labs. |

### What's Outdated
- Long prose-style documentation (modern teams use wikis, Notion, Confluence)
- Assuming one person writes the whole design (modern design is collaborative)
- No mention of playtesting or iteration (waterfall thinking)
- No analytics or data-driven validation
- Fixed platform assumptions (DOS, fixed hardware)

### What Still Applies in 2025+
- **Level design fundamentals are eternal**: Flow, pacing, secrets, reward placement. Every game still needs these.
- **Enemy design as communication**: Each enemy teaches the player something. This hasn't changed.
- **The power of simplicity**: In an era of bloated live-service games, "simple premise + deep systems" is more relevant than ever.
- **Visual clarity at speed**: DOOM's enemy silhouettes were readable in milliseconds. Critical for mobile games today.

### Modern Equivalent
A modern Doom Bible would be a **Notion workspace** with linked pages for each system, embedded prototypes (Figma/Unity WebGL), and Miro boards for level flow. It would link to analytics dashboards showing where playtesters got stuck.

---

## 2. The Diablo Pitch Document (David Brevik, 1994)

### What It Is
David Brevik's original pitch to Condor (later Blizzard North). It's remarkably concise — just a few pages that sold the concept of what became one of the most influential action RPGs ever. It was originally pitched as a turn-based roguelike before Allen Adham suggested making it real-time.

### What It Proposed
- Turn-based dungeon crawler with permanent death
- Randomly generated levels (infinite replayability)
- Simple control scheme (click to move, click to attack)
- Rich loot system with randomized attributes
- Dark, gothic medieval aesthetic
- Single-player with optional multiplayer
- "Easy to learn, hard to master" philosophy

### What Actually Shipped (Evolution)
- Real-time instead of turn-based (pivoted during development)
- Random loot became THE defining feature (the entire game revolves around it)
- Multiplayer (Battle.net) became a major selling point
- Permanent death removed from default (softcore/hardcore split came later)
- The "just one more level" feeling became the game's core identity

### Key Lessons

| Lesson | Why It Matters |
|--------|---------------|
| **A pitch should fit on a napkin** | If you can't explain your game in 2 minutes, you don't understand it yet. |
| **Variable rewards drive engagement** | Diablo proved that RANDOMIZED rewards create stronger pull than FIXED rewards. This is now the foundation of F2P games. |
| **The core loop must be fun in 30 seconds** | Kill → Loot → Equip. If that 30-second loop isn't satisfying, no content saves you. |
| **Accessibility unlocks markets** | Click-to-play was radical for RPGs in 1994. It opened the genre to millions who'd never play Ultima. |
| **Design pivots aren't failure** | Turn-based → Real-time was a pivot during development. The willingness to change made the game. |

### What's Outdated
- No mention of retention or session design (games were sold in boxes — no need for "return hooks")
- No monetization thinking (premium model assumed)
- No analytics framework (couldn't measure player behavior)
- PC-only assumptions (no mobile, no touch input)
- No social features beyond basic multiplayer
- No accessibility considerations

### What Still Applies in 2025+
- **The loot loop is the basis of mobile F2P**: Every gacha game, every live-service game uses Diablo's variable reward psychology.
- **Randomization = replayability**: Procedural generation (levels, loot, encounters) is used everywhere from roguelites to open-world games.
- **Click-to-play simplicity**: Touch interfaces on mobile are the modern equivalent. One tap = one action. Diablo was designed for touch 20 years before touch existed.
- **The pitch format works**: Short, punchy, clear differentiation. Investors, publishers, and competition judges all want this.

### Modern Equivalent
A modern Diablo pitch would include a **10-second gameplay GIF**, a **core loop diagram**, **3 competitor comparisons**, **projected D1/D7/D30 retention** targets, and a **monetization model**. It would still be 2-3 pages max.

---

## 3. Silent Hill Design Document (Konami, ~1996-1998)

### What It Is
The design document for the original Silent Hill — a survival horror game that fundamentally changed the genre by shifting from "action horror" (Resident Evil) to "psychological horror." The document covers atmosphere design, sound architecture, camera systems, puzzle logic, and narrative integration.

### What It Proposed
- Fog as a core mechanic (hides draw distance AND creates atmosphere)
- Radio static as enemy proximity detection
- Ordinary-person protagonist (not a soldier/cop — a regular dad)
- Psychological horror over jump scares
- Multiple endings based on player behavior
- Camera angles as emotional manipulation
- Puzzles that integrate thematically with narrative
- Two parallel worlds (normal and "otherworld")

### What Actually Shipped
Nearly everything in the design doc shipped. Silent Hill is one of the rare cases where the final game closely matches the original design vision. The team had extraordinary clarity about what they wanted and executed precisely.

### Key Lessons

| Lesson | Why It Matters |
|--------|---------------|
| **Technical limitations can become design features** | PS1 couldn't render far. Fog hid this. The fog BECAME the game's identity. Constraint breeds creativity. |
| **Atmosphere > action** | You don't need to shoot things every 10 seconds to engage a player. Tension, dread, and mystery are equally powerful. |
| **Sound is 50% of experience design** | Silent Hill's audio design is as important as its visual design. Most GDDs barely mention sound. |
| **Camera is a design tool, not just a viewport** | Where the player can and can't look IS gameplay. Information control = tension control. |
| **Emotional tone is a designable property** | "The player should feel [vulnerable/disoriented/guilty]" is as valid a design requirement as "the player can jump 3 meters." |
| **Thematic consistency > variety** | Every element (puzzles, enemies, locations, music) serves the same theme. Nothing is arbitrary. |

### What's Outdated
- Fixed camera angles (mostly replaced by free camera in modern games, though some indie games return to this)
- Tank controls (modern players expect fluid movement)
- PS1 hardware constraints (modern hardware can render far, making fog a CHOICE not a necessity)
- No mention of player accessibility or difficulty options
- No data-driven design (no way to track where players got stuck)
- Text-heavy documentation (modern design uses visual references more heavily)

### What Still Applies in 2025+
- **Constraint as creative tool**: Every platform has limitations. Mobile has small screens and touch-only input. VR has comfort boundaries. Great designers turn these into features.
- **Sound design as game mechanic**: Spatial audio in VR/MR games, directional sound cues in mobile games — sound is still massively underutilized in design documents.
- **Emotional design**: Designing for HOW the player feels (not just what they do) is the foundation of modern engagement design.
- **Psychological systems**: Games like Hellblade, Celeste, and OMORI prove that psychological/emotional design is a growing market.
- **Multiple endings/player agency**: Branching narratives are huge in modern games (Detroit: Become Human, Baldur's Gate 3).

### Modern Equivalent
A modern Silent Hill doc would include **binaural audio specs**, **VR comfort guidelines**, **procedural atmosphere generation** details, **machine learning for adaptive difficulty**, and **analytics tracking player stress levels** (through playtime, pause frequency, and session abandonment points).

---

## 4. Halo 3 HUD Spec (Bungie, ~2006-2007)

### What It Is
A specialized technical/design document for Halo 3's heads-up display. Not a full GDD — it's a focused spec for the interface layer. It covers every UI element visible during gameplay: health, shields, weapons, radar, waypoints, notifications, and contextual prompts. This is a professional-grade spec that an engineering team can build from directly.

### What It Proposed
- Minimalist HUD philosophy (show only what's needed, when it's needed)
- Shield/health visualization through a single arc meter
- Contextual weapon display (changes based on equipped weapon)
- Motion sensor with specific range and behavior rules
- Waypoint system for objectives and multiplayer callouts
- Damage direction indicator
- Grenade selection display
- Pickup prompts that appear only in range
- Medal and kill notifications with specific timing

### What Makes It Exceptional

| Quality | How |
|---------|-----|
| **Pixel-perfect specs** | Every element has exact positioning, size, color values, animation timing |
| **State documentation** | Every element shows: default, active, warning, critical, empty, hidden states |
| **Edge cases covered** | What happens with 0 ammo? Split-screen? Colorblind mode? All specified |
| **Animation timing** | Fade durations, pulse rates, flash frequencies all documented |
| **Information hierarchy** | Clear priority: health > ammo > objective > social (medals/kills) |
| **Accessibility built in** | High-contrast modes, scalable elements, non-color-dependent information |

### Key Lessons

| Lesson | Why It Matters |
|--------|---------------|
| **A UI spec is a design document** | Interface IS game design. How you show information changes how people play. |
| **Every state matters** | A button has 6+ states. A health bar has 10+ states. Document ALL of them or engineers will guess wrong. |
| **Timing is design** | How long a notification stays on screen (0.5s vs 3s) changes the game. These aren't arbitrary. |
| **Less is more** | Halo's HUD is famous for being CLEAN. Every element earned its place through necessity. |
| **Specs that engineers love** | No ambiguity. No "make it look good." Exact values. Clear logic. This gets built correctly the first time. |

### What's Outdated
- Fixed screen resolution assumptions (modern games run on phones to ultrawide monitors)
- No touch/gesture considerations
- Xbox-specific button prompts
- No adaptive/contextual HUD based on player behavior
- No AI-driven interface personalization
- Static document format (modern specs use Figma with interactive prototypes)

### What Still Applies in 2025+
- **Information hierarchy is eternal**: Players still need health > ammo > objective prioritization regardless of platform.
- **State-based design**: Every UI element in a mobile game needs the same rigor: default, pressed, disabled, loading, error, success.
- **Minimal HUD philosophy**: More relevant on mobile where screen space is precious. Show less, show it better.
- **Spec precision**: Engineers in 2025 still need exact values. The format changes (Figma, Zeplin, Storybook) but the need doesn't.
- **Contextual showing/hiding**: Mobile UIs need this MORE than console — screen real estate is expensive.

### Modern Equivalent
A modern Halo HUD spec would be a **Figma file with interactive prototypes**, **component states documented in Storybook**, **animation specs in Rive or Lottie**, **responsive breakpoints for different device sizes**, and **A/B test variants** for notification timing.

---

## 5. Fallout: Brotherhood of Steel 2 Design Document (~2003-2004)

### What It Is
A full, comprehensive GDD for the cancelled sequel to Fallout: Brotherhood of Steel (the action-RPG spinoff, not the main Fallout series). This is a massive document covering story, world design, characters, quests, combat systems, progression, items, enemies, and level layouts. It represents the "traditional" full GDD approach — trying to document everything before building.

### What It Proposed
- Action RPG with real-time combat (not turn-based like Fallout 1/2)
- Multiple playable characters with unique abilities
- Branching storyline with major choices
- Detailed world map with interconnected zones
- Crafting system, vehicle system, companion system
- Full dialogue trees with skill checks
- Extensive enemy bestiaries with behaviors documented
- Economy and loot tables

### What Happened
The game was cancelled. Interplay went bankrupt. The document is preserved as a historical artifact of "what was planned but never built."

### Key Lessons

| Lesson | Why It Matters |
|--------|---------------|
| **A perfect document doesn't guarantee a shipped game** | This is meticulously detailed and the game never existed. Documents don't ship games — teams do. |
| **Over-documentation is a risk** | 200+ pages means no one reads it all. Important decisions get buried in detail. |
| **Design in layers, not all at once** | Modern practice: design the core loop first, validate it, THEN document systems around it. |
| **Branching content is exponentially expensive** | Every branch multiplies content cost. This doc has extensive branching that would've been impossible to implement on budget. |
| **Systems interact in unexpected ways** | Documenting combat, economy, progression, and narrative separately doesn't capture how they INTERACT. Systems thinking > siloed thinking. |

### What's Outdated
- Waterfall documentation approach (document everything → build everything)
- No iteration/validation built into the process
- No analytics or player data consideration
- No mobile/touch considerations
- No live-service or retention thinking (boxed product assumption)
- Assuming all content must be handcrafted (no procedural generation)
- Monolithic document format

### What Still Applies in 2025+
- **Combat system specification quality**: The rigor of documenting damage types, resistances, status effects, and AI behaviors is still needed.
- **Quest design structure**: Branch/flag/consequence documentation is still how studios spec branching content (now in tools like Articy, Twine, Ink).
- **Economy documentation**: Resource flows, sink/source analysis, inflation prevention — these are even MORE important in F2P.
- **World design coherence**: Each zone having unique identity, resources, enemies, and narrative purpose is still the gold standard.

### Modern Equivalent
A modern version would be **modular Notion pages** (not one monolithic doc), **economy modeled in Machinations.io**, **quest logic in Articy Draft**, **combat prototyped in engine before documenting**, and **validated by playtest data before committing to full documentation**.

---

## 6. Wasteland 2 Vision Document (Brian Fargo / inXile, ~2012)

### What It Is
Brian Fargo's vision document for Wasteland 2 — the Kickstarter-funded sequel to the 1988 RPG that inspired Fallout. This is NOT a full GDD. It's a **vision document** — shorter, higher-level, designed to align a team (and in this case, convince Kickstarter backers) around a shared creative direction.

### What It Proposed
- Spiritual successor to classic isometric RPGs (Wasteland, Fallout 1/2)
- Turn-based tactical combat (not real-time)
- Post-apocalyptic setting with dark humor
- Meaningful choices with real consequences
- No hand-holding, respect player intelligence
- Party-based (4 Rangers you create)
- Deep skill system affecting dialogue and world interaction
- Multiple solutions to every problem

### Design Pillars (The Core of the Document)
1. **Player agency**: Your choices MATTER. NPCs remember. The world reacts.
2. **Consequence**: Good intentions can have bad outcomes. No "undo."
3. **Exploration**: Reward curiosity. Hide content for the thorough.
4. **Tactical depth**: Combat is chess, not checkers.
5. **Dark humor**: The world is bleak but people cope with comedy.

### What Actually Shipped
Wasteland 2 shipped remarkably close to the vision doc. It was a critical success and commercial success (relative to its budget). The Kickstarter campaign raised $2.9M because the vision doc made people BELIEVE in the game.

### Key Lessons

| Lesson | Why It Matters |
|--------|---------------|
| **Vision docs sell games** | This document raised $2.9M. It didn't describe every mechanic — it made people WANT the game. |
| **Pillars are decision tools** | "Does this feature serve player agency?" If no → cut it. Pillars prevent scope creep. |
| **Reference games clarify intent** | "Like Fallout 1/2 but with modern UI and tactical combat depth" instantly communicates volumes. |
| **"Why now" is powerful** | The doc argued: this genre has been abandoned, fans are hungry, technology is ready, we're the right team. |
| **Scope honesty builds trust** | The doc was clear about what WOULDN'T be in V1. This transparency built backer confidence. |
| **Passion is visible in writing** | You can FEEL Fargo's love for the genre. That passion is contagious and inspiring. |

### What's Outdated
- Kickstarter-specific context (not all games need crowdfunding)
- PC-only focus (no mobile, no VR consideration)
- No F2P or retention thinking
- No analytics framework
- Nostalgia-driven positioning (works for sequels, less for new IP)
- No discussion of onboarding for new players unfamiliar with the genre

### What Still Applies in 2025+
- **The vision doc format itself**: Before writing 200 pages, write 10 that make people EXCITED. This is more valuable now than ever — it's what competition judges, investors, and team leads want FIRST.
- **Design pillars as filters**: In an era of feature creep and live-service bloat, "does this serve our pillars?" is essential discipline.
- **"Why this game, why now"**: Mobile game markets are saturated. You NEED a compelling answer to "why should this exist?"
- **Scope honesty**: Especially for indie/small teams, showing you understand what to CUT is as impressive as showing ambition.
- **Reference-based communication**: "Minecraft exploration + Factorio automation + Subnautica discovery" communicates more than 10 pages of mechanics descriptions.

### Modern Equivalent
A modern vision doc would be a **3-minute video pitch** + **5-page written document** + **30-second gameplay prototype GIF**. It would include **market positioning** (comparable games + what's different), **retention hypothesis** (why players stay), and **monetization model** (how it makes money). Distributed on Notion with embedded videos, not a PDF.

---

## Cross-Document Analysis: Patterns That Matter

### What ALL Six Documents Have In Common

1. **Clear core identity** — Every doc knows what its game IS at a fundamental level
2. **Specificity over vagueness** — Concrete examples, not abstract theory
3. **Audience awareness** — They know WHO will play and WHY
4. **Differentiation** — They articulate what makes this game DIFFERENT from alternatives

### What NONE of These Documents Have (That Modern Docs Need)

| Missing Element | Why It's Essential Now |
|----------------|----------------------|
| **Retention design** | Games are services now. D1/D7/D30 must be designed intentionally. |
| **Analytics framework** | You can't improve what you don't measure. Every modern GDD needs an event taxonomy. |
| **Monetization model** | Even premium games need monetization thinking (DLC, seasons, cosmetics). |
| **Mobile/touch design** | 50%+ of gaming revenue is mobile. Touch UX is a primary consideration. |
| **Accessibility** | No longer optional. Legal requirements in some markets. Ethical requirement everywhere. |
| **Live-service thinking** | Day 1 is the beginning, not the end. Post-launch content plans are essential. |
| **Social/viral mechanics** | Sharing, co-op, community — how does the game spread? |
| **Platform diversity** | Cross-platform, cloud gaming, VR/MR — games exist on multiple surfaces. |
| **AI integration** | Procedural content, adaptive difficulty, dynamic narratives — AI is a design tool. |
| **Data privacy** | GDPR, COPPA, children's data — compliance is a design constraint. |

### Evolution of Game Design Documentation: 1992 → 2025

```
1992 (Doom Bible)
├── Format: Word document, 80+ pages, one author
├── Audience: Internal team only
├── Assumption: Ship once in a box, done
└── Validation: Play it and see

2003 (Fallout BoS2)
├── Format: Massive PDF, 200+ pages, design team
├── Audience: Internal team + publisher
├── Assumption: Ship once, maybe expansion pack
└── Validation: Milestone reviews with publisher

2012 (Wasteland 2)
├── Format: Vision doc + detailed GDD + Kickstarter page
├── Audience: Team + backers + press
├── Assumption: Ship, patch, maybe DLC
└── Validation: Kickstarter funding + Early Access feedback

2025+ (Modern)
├── Format: Living wiki (Notion/Confluence) + Figma + Miro + Video
├── Audience: Team + stakeholders + analytics + players (Early Access)
├── Assumption: Ship, live-service, update forever
├── Validation: Prototypes, playtests, soft launch data, A/B tests
├── Tools: AI generation, procedural testing, player simulation
└── Lifecycle: GDD is never "done" — it evolves with the game
```

---

## Technology That Changes Game Design Today

These technologies didn't exist when these documents were written, but fundamentally change what's possible:

### AI & Machine Learning
| Application | Impact on Design |
|-------------|-----------------|
| Procedural content generation | Infinite levels/items/quests without handcrafting each one |
| Adaptive difficulty | Game adjusts to player skill in real-time |
| NPC behavior/dialogue | AI-driven NPCs that respond dynamically to player actions |
| Playtesting at scale | Simulate thousands of players to find balance issues |
| Personalization | Each player gets slightly different experience based on behavior |

### Cloud & Streaming
| Application | Impact on Design |
|-------------|-----------------|
| Server-side computation | Complex simulations that device hardware can't handle |
| Cross-platform saves | Play on phone, continue on PC, show off in VR |
| Real-time updates | Patch content without player downloading anything |
| Massive shared worlds | Thousands of players in one persistent world |

### Mobile & Touch
| Application | Impact on Design |
|-------------|-----------------|
| Always-in-pocket gaming | Session design for 2-minute AND 30-minute play |
| Touch-native input | Designing for fingers, not buttons |
| Push notifications | Return hooks outside the game |
| Camera/AR integration | Overlay game on real world |
| Haptic feedback | Tactile response to game events |

### VR/MR (Meta Horizon)
| Application | Impact on Design |
|-------------|-----------------|
| Spatial interaction | Physically grab, throw, build with hands |
| Presence/scale | Stand IN your world at real scale |
| Social VR | See other players' avatars, gesture, voice chat |
| Room-scale play | Physical movement as game input |
| Mixed reality | Game objects in your real room |

### Data & Analytics
| Application | Impact on Design |
|-------------|-----------------|
| Real-time player behavior tracking | See exactly where players quit, get stuck, or thrive |
| A/B testing infrastructure | Test two versions of any feature simultaneously |
| Predictive churn models | Identify at-risk players before they leave |
| Funnel optimization | Measure conversion at every step |
| Automated balancing | Adjust difficulty/economy based on population data |

---

## Summary: What To Take From Each Document

| Document | Take This | Leave This |
|----------|-----------|------------|
| **Doom Bible** | Identity through simplicity. Level design as language. | Monolithic prose format. Over-ambition. |
| **Diablo Pitch** | Concise pitch format. Core loop clarity. Variable rewards. | PC-only assumptions. No retention thinking. |
| **Silent Hill** | Atmosphere design. Sound as mechanic. Emotional intent. | Fixed cameras. Tank controls. Hardware-driven limits. |
| **Halo 3 HUD** | Spec precision. State documentation. Information hierarchy. | Static document format. Single-platform assumptions. |
| **Fallout BoS2** | System documentation rigor. Economy design. Quest structure. | Waterfall approach. Over-documentation before validation. |
| **Wasteland 2** | Vision doc format. Pillars as decisions. "Why now" argument. | PC-nostalgia focus. No analytics. No mobile. |

---

## The Template for 2025+

Combining the best of ALL six documents with modern technology:

```
1. VISION DOC (5 pages) — from Wasteland 2
   - Why this game? Why now? Why us?
   - 3-5 design pillars
   - Core loop diagram
   - Reference games + differentiators
   
2. PITCH DECK (10 slides) — from Diablo
   - 30-second hook
   - Gameplay GIF
   - Market positioning
   - Monetization + retention hypothesis

3. CORE DESIGN (10-20 pages) — from Doom Bible + Silent Hill
   - Mechanics documentation (clear, specific)
   - Emotional design goals
   - Level/world philosophy
   - Audio/atmosphere direction

4. SYSTEMS SPECS (living wiki) — from Fallout BoS2 + Halo 3 HUD
   - Each system as its own modular page
   - State diagrams for all interactive elements
   - Economy model (Machinations.io)
   - Quest/narrative logic (Articy/Ink)
   - UI specs (Figma prototypes)

5. ANALYTICS + VALIDATION LAYER (new, no precedent)
   - Event taxonomy
   - KPI targets per milestone
   - A/B test plan
   - Playtest protocol
   - Soft launch criteria

6. LIVE ROADMAP (new, no precedent)
   - Post-launch content plan
   - Season/event cadence
   - Community feedback integration
   - Feature deprecation criteria
```

This combines the clarity of the old masters with the rigor modern development demands.
