# Player Journey Map: The First 15 Minutes (Arboria)

## Visual Flowchart (Text Representation)

```mermaid
graph TD
    A[Minute 0: The Awakening] --> B[Minute 1-3: The First Sprout];
    B --> C[Minute 4-7: First Inhabitants];
    C --> D[Minute 8-10: The Needs Loop];
    D --> E[Minute 11-14: The First Choice];
    E --> F[Minute 15: The Canopy Opens - Session End];

    %% Emotional States
    A -.- A_Emote(Emotion: Wonder, Curiosity)
    B -.- B_Emote(Emotion: Satisfaction, Tactile Joy)
    C -.- C_Emote(Emotion: Attachment, Responsibility)
    D -.- D_Emote(Emotion: Engagement, Focus)
    E -.- E_Emote(Emotion: Agency, Strategy)
    F -.- F_Emote(Emotion: Anticipation, 'One More Round' Pull)
```

---

## Annotated Timeline

### Minute 0: The Awakening (Onboarding & Mood Setting)
- **What the player sees:** A cinematic pan down through clouds, revealing a massive, ancient tree stump in a serene, glowing forest. A small, glowing wisp (The Guide) taps the stump. A single, vibrant green sapling bursts forth.
- **Action:** Player is prompted to tap the sapling to "Breathe Life" into it.
- **Emotion:** Wonder, calm, curiosity.
- **Mechanic Introduced:** Basic interaction.

### Minute 1-3: The First Sprout (Core Harvest/Invest Loop)
- **What the player sees:** The sapling has grown into a small tree. Glowing orbs of 'Sunlight' appear on leaves.
- **Action:** Player taps orbs to collect Sunlight. Guide prompts player to spend Sunlight to "Grow Branch." A satisfying *snap* and *whoosh* animation plays as a branch extends.
- **Emotion:** Satisfaction, tactile joy.
- **Mechanic Introduced:** Harvesting primary resource, spending to expand playable space.
- **Difficulty Curve:** Very low. Strictly guided.

### Minute 4-7: First Inhabitants (Introduction to Management)
- **What the player sees:** An air-balloon arrives, dropping off two cute, seed-like characters (Arboreans). They wander aimlessly on the new branch.
- **Action:** Player uses Sunlight to build a 'Leaf Tent' (Housing) and a 'Dew Catcher' (Water Farm). Player drags and drops an Arborean into the Dew Catcher.
- **Emotion:** Attachment, light responsibility.
- **Mechanic Introduced:** Construction, population, worker assignment, secondary resource generation (Water).

### Minute 8-10: The Needs Loop (Introducing Friction & Depth)
- **What the player sees:** Arboreans generate a thought bubble indicating they need 'Spirit Sap' (Happiness). Water production slows down.
- **Action:** Player realizes they need a 'Nectar Shrine' to produce Spirit Sap. They must gather enough Sunlight and Water to afford it. They actively wait and collect resources.
- **Emotion:** Engagement, focus, mild urgency.
- **Mechanic Introduced:** Interlocking resource dependencies, addressing negative states.
- **Difficulty Curve:** Low-Medium. The guide steps back; the player must identify the need and execute the solution.

### Minute 11-14: The First Choice (Agency & Strategy)
- **What the player sees:** The tree has reached a growth milestone. The player levels up. They are presented with two distinct "Branch Blueprints" for the next expansion.
- **Action:** *First Meaningful Choice.*
    - Option A: "Sturdy Bough" (Provides bonus housing space, slower growth).
    - Option B: "Sun-seeker Frond" (Provides bonus Sunlight generation, fragile).
- **Decision Point:** The player must evaluate their current bottleneck (need more workers vs. need more resources) and choose.
- **Emotion:** Agency, strategic thinking.
- **Mechanic Introduced:** Long-term build strategy, divergent paths.

### Minute 15: The Canopy Opens (Session Climax & Hook)
- **What the player sees:** The chosen branch grows dynamically. The camera zooms out, revealing the next massive vertical section of the tree, shrouded in fog, with the silhouette of a ruined structure (a mystery).
- **Action:** A "Daily Goals" UI pops up, showing 1/3 goals completed. A timer starts on the newly built branch before it can support advanced buildings (e.g., 2 hours).
- **Emotion:** Anticipation, a sense of scale, the "one more round / come back later" pull.
- **End of First Session:** The player has short-term goals (finish daily tasks), a medium-term goal (wait for branch timer), and a long-term mystery (what is in the fog?).
