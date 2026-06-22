# RESURRECTION PROTOCOL
## Game Design Document

---

### Concept

You are one of fifty robots. You wake up on a planet that died ten thousand years ago — not from a meteor, not from a plague, but from war. Humans destroyed themselves and left you behind to pick up the pieces.

The ground is glass. The sky is purple. The ruins tell their story in broken concrete and scorched metal: a civilization that had everything and chose to tear itself apart.

Now you stand in the aftermath with forty-nine others, each carrying the same directive: **Rebuild. Resurrect.**

But here is the question the game never stops asking — the last civilization could not cooperate. Can you?

**Genre:** Survival & Resource Management  
**Platform:** Mobile (iOS / Android)  
**Perspective:** Isometric (bird's-eye view)  
**Players:** 50 per persistent server  
**Sessions:** 10–20 minutes (mobile-optimized)  
**Audience:** 13+  
**Day/Night Cycle:** 1 in-game day = 20 real minutes (day: 12 min, night: 8 min)  
**Monetization:** Cosmetic-only (skins, shelter themes, creature colors, emotes)

---

### Target Player

Players who love:
- Building something permanent in a shared world (Clash of Clans, Rust)
- Exploring mysteries and piecing together a story (Subnautica, Journey)
- Social survival where trust is currency (DayZ, Among Us, GTA RP)
- Taming and growing creatures (ARK, Pokémon)
- Watching their work accumulate over days and weeks (Stardew Valley, Factorio)

They play on the bus, during lunch, before bed. They think about the game between sessions. They check notifications wondering: did something happen to my shelter overnight? what my friend done when i am away ,will the incubation completed what creature might be it , is my upgrade finished 

---

### Core Loop

The game has one loop you feel every ten seconds, and one you feel across weeks. Both work together.

**The Ten-Second Loop:**
```
See something → Go to it → Interact → Get reward → See the next thing
```

**The Session Loop (10–15 min):**
```
Log in → Check what happened while away → Choose what to do → Act → Set up for next time → Log off
```

**The Survival Loop (underneath everything):**
```
Battery full → Venture out → Battery drains → Risk increases → Do I push further or go home?
```

**Why this works on mobile:** Your battery IS your session timer. You naturally play for 10–15 minutes because that is how long your charge lasts for meaningful exploration. Then you go home, recharge, and log off knowing exactly what you will do tomorrow.

---

### The Numbers (Balance At A Glance)

**Battery:**
- Full charge = 100 units. Passive drain: 1 unit/min. Sprint: 3/min. Mine: 2/min. Scan: 1.5/min. Combat: 4/min.
- A full battery gives ~15 minutes of active exploration (mixed actions), creating natural mobile sessions.
- Recharge: Solar panel in shelter = 5 units/min (daytime only). Charging station = 8/min. Battery pack = instant +30 units.

**Resources (time to gather):**

| Resource | Time Per Unit | Where | Needed For |
|----------|:---:|---|---|
| Iron Scrap | 3 sec | Surface, everywhere | Walls, tools, turrets |
| Copper Wire | 5 sec | Inside ruins | Electronics, cameras |
| Silicon | 4 sec | Glass plains surface | Solar panels, glass |
| Cobalt | 8 sec | Caves (creatures nearby) | Batteries, power |
| Crystal | 12 sec | Deep caves (Stalkers) | Advanced tech, shields |
| Titanium | 10 sec | Military ruins (wolves) | Armor, heavy defense |
| Uranium | 20 sec | Radiation zones (+battery drain) | Nuclear power, endgame |

**Key recipes:**

| Item | Cost | Build Time |
|------|------|:---:|
| Wood Wall | 10 Iron + 5 Polymer | 10 sec |
| Iron Wall | 20 Iron | 30 sec |
| Crystal Wall | 15 Crystal + 10 Titanium | 60 sec |
| Camera | 5 Copper + 3 Silicon | 20 sec |
| EMP Turret | 20 Iron + 10 Copper + 5 Crystal | 45 sec |
| Incubator | 10 Iron + 5 Copper + 3 Silicon | 30 sec |
| Battery Pack (consumable) | 3 Cobalt + 2 Copper | 15 sec |
| Scanner | 5 Copper + 3 Silicon | 15 sec |

**Raiding timers (how long to break through):**

| Wall Type | Break Time (with basic tools) | Break Time (with advanced tools) |
|-----------|:---:|:---:|
| Wood | 30 min | 15 min |
| Iron | 2 hours | 45 min |
| Crystal | 6 hours | 2 hours |
| Quantum (endgame) | 24 hours | 8 hours |

---

### Player Protection Systems

**New Player Shield:** First 72 hours on a server, your shelter CANNOT be raided. Visible as a blue shimmer around your base. Gives time to build defenses and find allies.

**Offline Protection:** When you log off, a 4-hour raid shield activates automatically. After 4 hours, your shelter defenses are the only protection. This prevents "raid while they sleep" griefing during normal offline periods.

**Anti-Snowball:** Resource nodes near spawn are abundant but low-tier. Veteran players have no reason to camp newbie areas — the resources there are worthless to them. Progression naturally moves players outward.

**Server Population Management:** If a server drops below 20 active players (7-day rolling), it merges with another low-pop server. Shelters teleport to open plots on the merged map. No progress lost.

**Anti-Multi-Accounting:** One shelter per device fingerprint. Accounts must verify with phone number. Flagged duplicates get merged or banned.

---

### Communication System

**How players talk to each other:**

| Method | Range | Use Case |
|--------|-------|----------|
| **Emotes** (8 preset gestures) | Visible to anyone looking at you | Quick expression: wave, thank, point, danger, help, trade, follow, celebrate |
| **Pings** (tap the map) | Visible to allies within 200m | "Come here," "Danger here," "Resource here" |
| **Text chat** (opt-in) | Server-wide (with mute/block) | Coordination, trading, social |
| **Proximity indicators** | 50m radius | See nearby player names + emote bubbles |
| **Trade UI** | Direct (tap another player) | Safe resource exchange, both confirm |
| **Compound chat** | Alliance members only | Private group coordination |
| **Bulletin board** (at trade hubs) | Server-wide, persistent | "Wanted" notices, job postings, alliance recruitment |

**Moderation:** Automated profanity filter. Player-driven mute/block. Report system with 24hr review. Repeated offenders lose chat access (can still play, just silently).

---

### Restoration Meter — How It Works

**What contributes:**

| Action | Restoration Points |
|--------|:---:|
| Plant a tree/plant in the world | +1 |
| Clean 1 tile of toxic soil (Purifier machine) | +2 |
| Release a tamed creature into the wild | +5 |
| Complete a server-wide cooperative mission | +10 (to all contributors) |
| Contribute Human DNA fragment to the Vault | +20 |
| Operate an Atmosphere Scrubber for 24 hours | +3 |

**Total needed for full restoration:** 10,000 points (server-wide collective)  
**Estimated time to complete:** 6–10 weeks with 50 active players  

**Can it be undone?** No. Restoration progress is permanent and one-directional. Raiding does NOT reduce it. This prevents griefing the collective goal.

**The Vote:** When restoration hits 100%, a 48-hour voting window opens. All players who contributed 50+ points can vote. Simple majority (51%) decides. Both outcomes trigger unique endgame content.

---

### What You Do (The Five Pillars)

**1. SURVIVE**
Your battery drains every minute. Sprint, mine, scan, fight — everything costs charge. If it hits zero, you shut down where you stand. Other players find your body. They choose: rescue you (costs them a battery pack) or loot your exposed inventory and walk away. You watch it happen. You remember who helped. You remember who didn't.

**2. BUILD**
Your shelter is your life. Build it anywhere on the open-world isometric map. Walls, turrets, cameras, creature pens, solar panels — all upgradeable. When you log off, your robot sleeps inside. If someone raids while you are away, your defenses hold them off (or don't). Check camera footage next login. See who tried. Plan accordingly.
build portals for fast travals,buil the overall world with the friends roads portals plan and manage the world togather contribute resources togather to build the common infrastructures 
**3. EXPLORE**
The world is one continuous map: glass plains on the surface, crystal caves below, radiation zones at the edges, ocean beneath, sky above. Every direction holds resources, ruins with lore, and creatures guarding valuable territory. The further you go from safety, the better the rewards — and the greater the risk of running out of battery before you get home.

**4. GROW**
Find DNA fragments in the ruins. Put them in your incubator. Wait (real-time: hours to days). Something hatches — you do not know exactly what until it reveals. A mutation? A rare variant? A legendary? The creature becomes yours. Name it. Train it. Use it to guard your shelter, scout ahead, carry resources, or fight. Breed two creatures together. See what their offspring inherits. Modify genes for new abilities. The endgame creature: a human being. The rarest, most complex DNA in the game. Requires the entire server cooperating to reconstruct.

**5. CONNECT**
Fifty players. One planet. You can trade, form alliances, build compounds, contribute to server-wide restoration projects, hunt the radiation mutated Leviathan together, or go solo and raid everyone. The game creates conditions for GTA-RP-level social drama without scripting any of it: betrayals, rescues, power struggles, heroism, revenge. All player-driven.

---

### Worst Case Scenario Design

**"What if my shelter gets fully raided while I'm gone for 3 days?"**

Worst case: walls breached, open storage looted. But:
- Foundation is INDESTRUCTIBLE (you never lose your plot)
- Vault storage survives (expensive to build, but your most important items stay safe)
- Creatures bonded to you return to you on login (they flee during raids, come back after)
- Restoration contributions are permanent (your progress toward the collective goal is never undone)
- Insurance: a "Recovery Cache" gives you 20 Iron + 10 Copper on login if you were raided to zero — just enough to rebuild basic walls in one session

**The philosophy:** Getting raided hurts. But it never sets you back to zero. It sets you back 2-3 sessions — frustrating but recoverable. The STORY of being raided (and who did it) becomes more valuable than what was lost.

---

### Progression, Depth & Retention

**Progression across weeks:**

| Week | What You Have | What You Feel |
|:---:|---|---|
| 1 | Tiny shelter. Basic tools. One tamed beetle. Fear the dark. | Vulnerable. Determined. |
| 2 | Iron walls. Drones mining. A Rust Hound guards your door. | Stable. Proud. |
| 3 | Crystal tech. Alliance with 4 players. Creatures breeding. | Powerful. Connected. |
| 4 | Compound with shared defenses. Contributing to restoration. | Purposeful. |
| 6 | Endgame tech. Server at 80% restoration. Politics happening. | Invested. Passionate. |
| 8+ | The vote approaches. Humanity's resurrection depends on cooperation. | Meaningful. |

**What keeps them coming back:**
- "What happened to my shelter while I was away?" (check cameras, collect solar charge)
- Research/incubation timers completing (what hatched? what did I unlock?)
- Server restoration progress (we are 3% closer — collectively meaningful)
- Social bonds (my ally messaged me, the compound needs materials, someone raided my neighbor)
- Incomplete patterns (I need 2 more DNA fragments, my creature is 80% grown, my walls are halfway upgraded)
- World events (Leviathan coming in 4 hours — be there or miss it)

**Depth layers:**
- **Surface:** Mine, build, survive. Accessible in minutes.
- **Systems:** Energy management, creature genetics, crafting chains. Emerges over hours.
- **Social:** Politics, alliances, betrayals, trade economics. Emerges over days.
- **Meaning:** The story. The ruins. The moral question. Builds over weeks.

---

### What Makes It Fun (The "One More Round" Pull)

**1. The Rescue Moment.** Your battery dies in the field. You watch, helpless, as another player approaches your shutdown body. Do they help? Do they steal? When someone saves you — spending their own resources — it creates the strongest bond in gaming. You carry that memory for weeks.

**2. The Hatch Reveal.** You put DNA in the incubator 6 hours ago. Now it is ready. You tap "Reveal." What comes out? A standard Rust Hound? A rare frost mutation? A legendary that the server has never seen? That moment of opening is pure anticipation. Every time.

**3. The Camera Footage.** You log in. Notification: "Shelter breach attempted." You open camera footage. You watch a player spend 40 minutes trying to break your wall — then your turret stuns them. They run. You see their face. You know who it was. Now: do you tell everyone? Do you raid them back? Do you forgive? YOUR choice.

**4. The Collective Achievement.** The restoration meter hits 75%. In chat, someone writes "WE DID IT." You look at the map — green patches where there was glass. Water flowing where it was dry. Creatures roaming where it was silent. And you know: you built that. Together with 49 strangers who became allies.

**5. The Temptation.** Your neighbor has a chest full of crystal. They are offline. Your scanner shows it clearly. Nobody is watching. No cameras on this side. You COULD take it. It would save you three days of mining. But if they find out... The game puts this choice in front of you constantly. What you do defines who you are on this server.

---

### If I Had More Time

With unlimited scope, this game expands into:
- **Inter-server visiting** (visit a friend's planet, see how their 50 players built differently)
- **Creature PvP arenas** (pit your bred creature against others, spectator mode, betting)
- **The Second Planet** (after resurrection, humans and robots coexist — new dynamics)
- **Seasonal events** (radiation storms, meteorite impacts, creature migrations that reshape the map)
- **Creator tools** (design custom shelter layouts, share blueprints with the community)
- **The Human Phase** (once resurrected, play AS a human on the rebuilt planet — entirely new gameplay layer)

But the MVP proves one thing first: is it fun when 50 robots share a dead planet and have to decide if they trust each other? Everything else layers on top of that answer.
