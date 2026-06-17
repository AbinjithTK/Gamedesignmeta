# Production Plan: Arboria - Echoes of the Canopy

## 1. MVP Scoping (Minimum Viable Product)

The goal of the MVP is to prove the core loop is satisfying and the technical foundation for a massive vertical environment is viable.

**What is IN the MVP:**
*   **The Trunk & Basic Branches:** A static central trunk with predefined "nodes" where branches can be grown.
*   **Two Core Resources:** Sunlight (passive collection) and Water (active farming).
*   **Three Building Types:** Housing (Leaf Tent), Production (Dew Catcher), and Storage.
*   **Basic Arboreans:** Generic workers with no distinct traits, capable of being assigned to buildings.
*   **The Core Loop:** Harvesting resources -> Building branches -> Building structures -> Assigning workers -> Generating more resources.
*   **One Camera Perspective:** A locked, orbital camera that can pan up and down the existing structure.

**What is CUT from the MVP (Deferred to Beta/Launch):**
*   Complex Arborean traits and happiness systems (Spirit Sap).
*   Multiple biomes and advanced weather systems.
*   Narrative elements ("Echoes") and the Forest Spirit visitors.
*   Social features, guilds, and inter-tree trade.
*   Expedition mini-games.
*   Monetization implementation (ads/IAP hooks).

## 2. Build Sequencing

Development is structured into four major milestones leading to Soft Launch.

**Phase 1: Prototyping & Core Tech (Weeks 1-4)**
*   *Focus:* "Greybox" gameplay and camera systems.
*   *Deliverables:* A playable, untextured prototype. The camera can pan vertically and rotate smoothly. The math behind the resource generation loop works in a spreadsheet and is implemented in code. Branch snapping logic is functional.

**Phase 2: The Visual Slice & MVP (Weeks 5-8)**
*   *Focus:* Art implementation and core loop validation.
*   *Deliverables:* The MVP features listed above are fully playable with finalized 3D models, textures, and lighting for the base biome. The UI is implemented. First internal playtest to validate the "feel" of harvesting and building.

**Phase 3: Systems Depth & Metagame (Weeks 9-14)**
*   *Focus:* Adding complexity and long-term retention hooks.
*   *Deliverables:* Arborean trait system implemented. Happiness/Spirit Sap loop added. Progression milestones and unlocking the second biome (Mossy Hollows). Daily quests implemented.

**Phase 4: Polish, Performance & Soft Launch Prep (Weeks 15-20)**
*   *Focus:* Optimization, bug fixing, and onboarding.
*   *Deliverables:* Tutorial implementation (The Awakening sequence). Deep performance profiling (especially regarding the number of active Arboreans on screen). Integration of analytics and crash reporting tools.

## 3. Technical Dependencies & Risks

*   **Game Engine:** Unity 3D (URP - Universal Render Pipeline). Chosen for strong mobile performance and excellent tools for custom shaders (needed for the bioluminescence and foliage).
*   **Performance Risk (The "Many Objects" Problem):** As the tree grows, rendering hundreds of leaves, buildings, and moving Arboreans will strain mobile GPUs/CPUs.
    *   *Mitigation:* Aggressive object pooling for resources and characters. LOD (Level of Detail) systems for branches and buildings as the camera zooms out. Using GPU instancing for foliage.
*   **Camera System Risk:** Navigating a massive vertical cylinder can be disorienting.
    *   *Mitigation:* Implementing a customized orbital camera script with strict clamping and "magnetic" snapping to points of interest to prevent the player from getting lost inside the tree mesh.
*   **Backend Services:** PlayFab or Unity Gaming Services for player saves, leaderboards, and basic social features.

## 4. Testing Approach

*   **Paper Prototyping (Pre-production):** The economic balance (resource costs, generation rates, timer lengths) will be rigorously tested in Machinations.io or Excel before code is written.
*   **Automated Testing:** Unit tests for the core economic math and inventory systems to ensure no resource duplication exploits exist.
*   **Usability Testing (Phase 2):** Bringing in external testers with the MVP to observe UI friction. Specifically watching if they understand how to assign workers to buildings without explicit instructions.
*   **Performance Profiling (Continuous):** Weekly builds tested on low-end target devices (e.g., iPhone 8, older Samsung Galaxy A-series) to ensure stable 30fps framerates early in development.
*   **Soft Launch:** Releasing the game in a specific geo-market (e.g., Philippines or Canada) to gather live data on Day 1, Day 7, and Day 30 retention, and balancing the mid-game economy based on real player behavior before global release.
