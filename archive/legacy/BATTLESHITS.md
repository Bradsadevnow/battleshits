# BATTLESHITS

Working design doc. Human-readable. Messy on purpose.

## Current shape

- Genre shell: tight duel game, inspired-by fighting/duel card games rather than a board tactics game
- Setting: two opposing bathroom stalls; no board, no movement grid
- Title: **Battleshits**
- Creature/universe line: **Lil' Revilers**

## Core spatial model

- There are **2 stalls total**
- Each player occupies **1 stall**
- No board is needed beyond that relationship: your stall vs their stall

## Core health / win condition

- Your health bar is your **sphincter / hold meter**
- You are not dealing generic damage; you are applying **Stank**
- Loss condition / game over phrasing: **pinch it off**
- Win condition: fill your opponent's **Stank Meter** until they have to pinch it off

### Terminology lock

- **Stank** = the main player-generated offensive value
- **Passive Stank** = the automatic per-round buildup because two people are in adjacent stalls playing Battleshits and it fucking stinks in there
- **Hold Meter** = the meter being filled
- **Constipation** = a defensive status that prevents the player from permeating Stank for 2 rounds
- "Pressure" can still be used conversationally, but the game term is **Stank**

### Meter model (current lock)

- **Max Hold Meter:** 100
- **Soft danger zone:** 70+
- **Critical zone:** 90+
  - should get visual/audio stress feedback

Why 100 works:
- easy to reason about
- lots of room for spikes / scaling / modifiers
- supports multipliers later without immediate math ugliness

## Passive Stank

This stays.

### Rule
Every round, both players gain **+5 Passive Stank**.

Why:
- prevents infinite stall loops
- forces action
- makes Hold/Relieve meaningful
- creates inevitability
- reinforces the fiction: two people are battling in neighboring stalls, so of course the room gets worse over time

## Round structure (prototype lock)

### Simultaneous Reveal System
Each round:

1. Both players choose **1 action**
2. Reveal simultaneously
3. Resolve in grouped order:
   - **Charge**
   - **Push / Relieve**
   - **Hold modifiers**

Notes:
- no complex priority system yet
- no interrupt system in v1
- grouped resolution is enough for prototype testing
- we can complicate later only if needed

## Universal actions (v1)

These are the 4 actions every fighter gets.

### 1. Push
- Apply **+12 Stank** to opponent
- Baseline offensive action

### 2. Hold
- Reduce incoming Stank by **50%**
- If your Hold Meter does **not** get broken by a meaningful spike (**15+ total Stank after bonuses**), you gain a passive boost to your next action
- Exact size of that boost still needs playtesting

### 3. Relieve
- Reduce your own meter by **15**
- Has a future hook for self-exposure / punishability

### 4. Charge
- Your next Push gains **+10 bonus Stank**
- No interrupt system for now; simultaneous reveal means it just resolves cleanly in its place

## Fighter structure

Each fighter gets:

- 4 universal actions
- 5 signature / flavored actions

Total action pool per fighter: **9**

## Current fighter roster direction

### 1. Gym Bro
- Role: aggro / burst pressure
- Fantasy: loud, protein-fueled overcommitment
- Signature examples:
  - Protein Fart
  - Deadlift Detonation
  - Pre-Workout Belch
  - Bulk Season
  - Skull Rip

### 2. Tired Dad With Twin Toddlers
- Role: stall / endurance / pressure management
- Fantasy: sleep-deprived survivor who has seen too much
- Signature examples:
  - Puddle of Mudd
  - Bluey Timeout
  - Cold Coffee Resolve
  - You Wake Them, You Take Them
  - Car Seat Cracker

### 3. Divorced Line Cook
- Role: grimey midrange / trickster / residue warfare
- Fantasy: burnt-out kitchen veteran running on grease and hostility
- Still needs full toolkit writeup

### 4. Gas Station Mystic
- Role: combo / prophecy / weird setup payoff (the octave shifter)
- Fantasy: building toward a singular, stall-ending chord
- Signature examples:
  - Third Eye Blind
  - Curry Madness
- Still needs final toolkit writeup

## Mystic escalation language

Do **not** use sterile numbered tiers in rules text.

Current language:

- normal use
- **slips an octave**
- **BROWNNOTE**

This is much better than generic level language.

Rare future beyond-BROWNNOTE event name:
- **ex-stink-tion level event**

That is expansion / ultra-rare territory, not base-game baseline.

## Naming notes

- **Battleshits** = actual game title
- **Lil' Revilers** = creature / roster / universe line

## Things that feel locked enough to keep

- no board
- two stalls only
- stank instead of generic damage
- hold meter / sphincter as HP metaphor
- stall decks literally being stall decks
- 4 universal + 5 signature action structure
- grotesque but intuitive vocabulary
- 100-point hold meter
- +5 passive stank every round
- simultaneous reveal with grouped resolution
- no interrupt system for v1
- Steady is cut

## Fuzzy spine still to clarify

- exact meaning of a "meaningful spike" in edge cases
- whether Momentum should modify any actions beyond Push / Relieve
- whether passive stank and player-generated stank ever interact differently beyond card checks
- first real status list (Muck, Constipation, Stank modifiers, etc.)
- how signature actions mutate / bend the 4 universal verbs
- finalized full toolkits for Line Cook and Mystic
- actual playtest match length once the numbers hit the table
ook and Mystic
- actual playtest match length once the numbers hit the table
 bend the 4 universal verbs
- finalized full toolkits for Line Cook and Mystic
- actual playtest match length once the numbers hit the table
