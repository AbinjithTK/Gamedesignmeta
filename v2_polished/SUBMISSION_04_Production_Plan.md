# RESURRECTION PROTOCOL
## Production Plan

---

### 1. Build Sequencing — What Gets Built First

**Phase 1: Core Feel (Weeks 1–4)**
Prove: Is the battery-survival loop fun? Does tapping feel good? Does the isometric world invite exploration?

Build:
- Isometric world rendering (2D isometric tile system, Unity)
- Robot movement + tap-to-interact
- Battery drain/recharge system
- Basic resource collection (iron, copper, silicon)
- Crafting system (3 recipes)
- Simple shelter placement (foundation + 4 walls)
- One creature type (Glow Beetle — encounter + flee behavior)
- Day/night cycle affecting solar charge

Test: Give 10 people the prototype. Do they want to keep playing after 5 minutes?

**Phase 2: Social + Content (Weeks 5–12)**
Prove: Do players interact meaningfully? Do they care about their shelter?

Build:
- Multiplayer server (20 players for testing)
- Other players visible on map
- Shelter raiding mechanics (basic walls breakable over time)
- Camera system (record + review)
- Shelter defenses (turrets, alarms)
- Trade system (simple direct trade)
- 5 resource types + smelting chain
- Incubator + DNA system (1 creature with reveal mechanic)
- First lore pieces (5 scannable story items)
- Push notification system ("shelter approached")

Test: Do players come back the next day? Do they talk about other players?

**Phase 3: Depth + Retention (Weeks 13–24)**
Prove: Does the game sustain engagement over two weeks?

Build:
- Full 50-player server
- Complete creature system (5 tiers, mutations, breeding)
- Full resource chain (all materials, all crafting recipes)
- Shelter upgrade tree (wood → iron → crystal → quantum)
- Creature assignments (guard, scout, transport)
- Cooperative missions (server-wide goals)
- Restoration meter (collective progress tracking)
- Full environmental storytelling (20+ lore entries)
- Compound system (linked shelters)
- Expanded map (caves, radiation zones, ruins)
- Mini-games (crafting precision, research puzzles, hacking sequences)

**Phase 4: Polish + Soft Launch (Weeks 25–36)**
- Full audio pass (ambient per zone, interaction sounds, music)
- Performance optimization (stable 30fps on low-end, 60fps mid+)
- Balance pass (resource rates, battery drain curves, raid timing)
- Localization (5 languages at launch)
- Soft launch (3 markets: Canada, Philippines, Netherlands)
- Analytics live, A/B testing active
- Monetization layer (cosmetic skins, shelter themes — cosmetic only)

---

### 2. MVP Scoping — The Minimum That Proves Fun

**The MVP test is this:** Put 20 robots on a map. Give them battery survival, basic shelters, one creature to hatch, and the ability to help or steal from each other. Is it fun?

**What is IN the MVP:**

| Feature | Why It Must Be Here |
|---------|---------------------|
| Battery drain + recharge | THE core tension. Without it, no survival. |
| Basic shelter (walls + door) | Something to protect. Something to lose. |
| 3 resource types (iron, copper, silicon) | Minimum for meaningful crafting. |
| Other players visible + interactable | The social layer is the GAME. |
| Shutdown + rescue mechanic | Creates the strongest social bonds. |
| 1 creature incubation (beetle) | The anticipation reveal hook. |
| 5 lore items (scannable) | Proves the world has meaning. |
| Day/night cycle | Natural session rhythm. Solar = day recharge. |

**What is NOT in MVP:**

| Cut Feature | Why It Can Wait |
|-------------|-----------------|
| 50 players (start with 20) | Prove fun at small scale first |
| Raiding + cameras | Add once shelters feel valuable |
| Creature breeding + modification | Depth layer after core is fun |
| Restoration meter | Meta-goal after daily loops proven |
| All 8 zones | Start with surface + one cave |
| Weapons/combat | Social dynamics first, combat second |
| Mini-games | Polish layer, not core loop |
| Cosmetic monetization | Retention first, revenue second |

---

### 3. Technical Dependencies — What the Game Needs

**Engine:** Unity 2023 LTS with 2D isometric rendering (URP for lighting/effects)

**Critical systems:**

| System | Dependency | Hard Part |
|--------|-----------|-----------|
| Multiplayer server | Dedicated server (Photon/Mirror/custom) | 50-player persistence, always-on |
| World persistence | Database (player shelters, world state) | Save EVERYTHING — every wall, creature, resource |
| Battery system | Server-authoritative timer | Prevents cheating (can't fake battery) |
| Creature incubation | Real-time clock + server logic | Timer must work even when player offline |
| Shelter raid timing | Server tracks break duration | Must be fair — accurate to seconds |
| Camera footage | Server stores 24hr of "events near shelter" | Not video — event log rendered as replay |
| Push notifications | Firebase Cloud Messaging | "Shelter approached" must be timely |

**Performance targets:**

| Device | FPS | Players Visible | Draw Distance |
|--------|:---:|:---:|---|
| Low-end (Galaxy A14, iPhone SE) | 30 | 10 nearby | Medium |
| Mid (iPhone 12, Galaxy S21) | 60 | 25 nearby | Full |
| High (iPhone 15, Galaxy S24) | 60 | 50 (all) | Maximum |

**Key technical risk:** Persistent 50-player servers running 24/7 with world state. Mitigation: Start with 20 players in soft launch. Scale to 50 only after server architecture proven stable.

**Server Economics:**

| Scale | Monthly Cost (estimated) | Revenue Needed |
|-------|:---:|---|
| 10 servers (soft launch, 500 players) | $2,000–3,000/mo | Covered by pre-launch investment |
| 100 servers (global launch, 5,000 players) | $15,000–25,000/mo | Requires ~$1 ARPDAU across player base |
| 1,000 servers (success scenario, 50,000 players) | $100,000–150,000/mo | Sustainable at $0.50+ ARPDAU with cosmetic shop |

Funding strategy: Seed investment covers first 6 months of servers. Cosmetic shop revenue sustains infrastructure from month 4+ (soft launch monetization data validates model before scaling).

**Population Management:**
- Servers dynamically merge when active players drop below 20 (7-day rolling count)
- Merged servers combine maps — shelters relocate to open plots, resources preserved
- "Dormant" servers (below 10 players) enter "Archive" mode — world state frozen, players invited to join active server
- Bot NPCs (non-threatening trader robots) populate quiet servers to prevent "empty world" feeling

**Anti-Cheat Strategy:**
- Server-authoritative architecture: all timers, resources, and combat resolved server-side (client can't spoof)
- Battery, incubation, and raid timers verified against server clock (not device clock)
- Anomaly detection: flagging impossible resource acquisition rates, impossible movement speeds
- Device fingerprinting + phone verification to prevent multi-accounting
- Automated ban review with appeal system (7-day response)

---

### 4. Testing Approach — How We Validate

**Test 1: Core Loop (Week 4) — 10 internal testers**
- Question: Is collecting/crafting/building satisfying in isometric view?
- Pass: 8/10 say "I want to keep playing" after 10 minutes

**Test 2: Social Dynamics (Week 12) — 20 external testers, 3 days**
- Question: Do players interact without being told to? Do they come back?
- Pass: At least 3 organic player interactions per session. D1 return >50%.

**Test 3: Retention (Week 24) — 50 testers, 7 days**
- Question: Does the full loop sustain a week of play?
- Pass: D7 return >20%. Average session >10 minutes. "Nothing to do" complaints <5%.

**Test 4: Soft Launch (Week 30) — Real players, 3 markets**
- Kill criteria: D1 <35% → redesign FTUE. Session <6 min → add content density. Crashes >1% → emergency engineering.
- Success: D7 >25%, average session >12 min, 4+ star rating.

---

### Timeline Summary

| Phase | Weeks | Team Size | Milestone |
|-------|:-----:|:---------:|-----------|
| Core Feel | 1–4 | 3 | Playable prototype, solo |
| Social + Content | 5–12 | 7 | 20-player multiplayer working |
| Depth + Retention | 13–24 | 11 | Full feature set, 50 players |
| Polish + Soft Launch | 25–36 | 13 | Live in 3 markets |
| Global Launch | 37–40 | 13 | Worldwide release |

**Total: 40 weeks (10 months) to global launch with a peak team of 13.**

The MVP exists to prove one thing: when fifty robots share a dead planet, do players help each other or hurt each other — and is THAT fun to find out?

If the answer is yes, everything else layers on top.
