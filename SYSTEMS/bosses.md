# Bosses

## Purpose

Define the five-boss route and what each boss is teaching.

## Route

| Floor | Location | Boss | Core lesson |
|---|---|---|---|
| 1 | Arby's | The Beef | timeline literacy, movement discipline, and baseline damage tuning |
| 2 | McDonald's | Grimace | spacing and AOE discipline |
| 3 | KFC | The Colonel's Ghost | status management and cleansing |
| 4 | Burger King | The King | adaptation and read-based punishment |
| 5 | Taco Bell | The Clog | final exam on pressure, curse management, and execution |

## Boss Standards

- Every boss needs a readable identity.
- Every boss must punish one clear category of bad play.
- Every boss should make at least one specialist feel smart.
- Enrage should intensify the boss's identity, not become generic extra damage.

## Floor 1 Spec — The Beef

### Encounter role
The Beef is the **first tuning boss**.

He is a Patchwerk-style check in the sense that he is there to answer blunt questions early:
- can the player read the timeline
- can the player pay movement costs without falling apart
- can the squad sustain enough output while repositioning
- are baseline damage and healing numbers in the right neighborhood
- does the shared room Stank meter rise at the right pace for a floor-1 DPS check

He should feel fair, slow, readable, and a little humiliating if you fail. The game told you what was coming.

### Identity
- Ancient
- Patient
- Inevitable
- Slow pressure, no trickery
- Pure respect test for the combat language

### What this boss teaches
- Read the timeline or eat the hit.
- Reposition **before** the attack lands.
- Losing actions to movement is part of the encounter tax.
- "Safe" turns are still part of the DPS check because the room never fully stops getting worse.
- The first boss is not supposed to cheat. If the player dies, they should know why.

### v1 scope guardrail
The Beef should stay simple.

That means:
- no adds in the base encounter
- on `Get Fucked`, The Beef is allowed to spawn adds specifically to violate the normal floor-1 teaching contract
- no complicated statuses beyond what the core system already needs
- no fakeout telegraphs
- no gimmick phase transition
- no bespoke side system that exists only for this boss
- the Stank meter exists as soft enrage only; The Beef's pressure comes from his rotation, not passive Stank buildup

If The Beef kills players, it should be because the fundamentals are working.

### Core tuning purpose
Use The Beef to tune:
- baseline specialist HP
- baseline Mateo recovery output
- baseline Kyleigh mitigation value
- baseline Megan ramp speed
- baseline ARC damage contribution
- movement tax at 1 AP per 2 hexes
- how visible the soft-enrage slope feels in a "simple" fight

### Pattern overview
The Beef runs a small, repeating rotation. The point is readability, not surprise.

| Turn | Ability | What it does | What the player should learn |
|---|---|---|---|
| 1 | **Simmer** | The Beef gains a self-buff: +X damage for 2 turns | DPS check starts immediately; the buff can be stripped but there are consequences |
| 2 | **Drip** | Single-hex hit targeting the frontmost unit | Basic timeline read; Kyleigh's anchor position has a cost |
| 3 | **Slow Render** | 3-hex arc sweep toward the densest cluster | Spread out; lazy formations get punished |
| 4 | **Patience** | Chip damage to whoever is in the front hex only | Don't clock out; Kyleigh eats this for free if anchored |
| Repeat | — | Rotation loops, pacing tightens slightly | Familiarity should help, not remove tension |

### Ability notes

#### Simmer
- The Beef buffs himself: increased damage output for 2 turns
- Applies a visible self-buff status that Mateo can cleanse off him
- Primary job: establish the fight as a DPS check and introduce enemy-targeted cleanse
- Stripping Simmer is optional and rewarded — but see Dispel Mechanic below
- Tuning lever: damage bonus value and duration

#### Drip
- Single-hex hit
- Always targets the frontmost unit (Kyleigh in standard deployment)
- Teaches the most basic timeline read in the game
- If the player gets hit by Drip, they should feel correctly punished, not confused
- Tuning lever: damage number

#### Slow Render
- 3-hex arc AOE sweep
- Always sweeps toward the densest cluster of units
- Punishes lazy formation and clustering behind the tank
- Tuning lever: arc width and damage

#### Patience
- Chip damage to whoever occupies the front hex
- Not a free turn — Kyleigh eats this well, anyone else eats it badly
- Gives the squad room to heal, reposition, and re-stack pressure
- Tuning lever: chip damage value and whether Simmer is still active

### Dispel mechanic — hidden skill test

Mateo's cleanse can target anyone, including enemies. A player who figures this out can strip Simmer off The Beef.

**What happens when Simmer is stripped:**
- The Beef abandons his rotation and spends his next turn recasting Simmer with no other action
- This can be done **twice** safely — the player gets two free turns if they find it
- The game does not tell the player there is a limit

**Dispel lines:**
- Dispel 1: *"FUCK OFF I NEED THAT"*
- Dispel 2: *"I SAID I FUCKING NEEDED THAT"*
- Dispel 3: *"THEN I SHALL PICK MY TEETH WITH YOUR BONES"* → full wipe

**Get Fucked:**
- Dispel 1: *"I SAID I FUCKING NEEDED THAT"*
- Dispel 2: *"THEN I SHALL PICK MY TEETH WITH YOUR BONES"* → full wipe

**Boss state required:**
- `dispel_count` flag tracked internally, never surfaced to the player
- On dispel 3 (normal) or dispel 2 (Get Fucked): queue wipe move regardless of rotation

**Design intent:**
- Casual players fight The Beef straight and never find this
- Players who find the strip get rewarded twice and feel smart
- Players who go for a third strip either didn't read the room or wanted to see what happens
- Both outcomes are valid; one of them is dead

### Enrage
When The Beef enrages, the fight should stop pretending it is patient.

Recommended v1 direction:
- rotation collapses into repeated **Simmer** pressure
- room Stank gain becomes obviously losing
- the message is simple: you had enough time and wasted it

The enrage is not there to surprise the player. It is there to confirm the DPS check failed. Most normal clears should never see the full stupid version of it.

### Success criteria for prototype
The Beef is working if:
- first-time players understand what killed them
- timeline reads matter immediately
- movement feels expensive but not impossible
- Wet Wipes and Plunger both feel relevant without hard-carrying the fight
- the squad can win without ults if played well
- ults feel like correction tools, not required openers

### Failure signs in tuning
The Beef is failing if:
- players wipe without understanding what happened
- the correct strategy is obvious turtling
- movement cost makes the fight feel sticky instead of demanding
- Analyst never has time to matter
- ARC solves too much of the encounter by himself
- the boss feels like a tutorial dummy instead of a threat

## Signature Notes

### Grimace
- Bigger area pressure.
- Exposes greedy clustering and sloppy spacing.
- First normal-campaign boss to introduce adds.
- Normal encounter adds: **Happy Meal Toy** and **Double Cheeseburgers**.
- `Get Fucked` variant removes adds and instead creates a two-boss problem via **Ronald**.
- Hard-mode trigger concept: a visible button labeled **CALL RONALD (do not call ronald)**.
- Like other `Get Fucked` variants, this should grant no extra loot. The reward is that Ronald did not kill you.

### The Colonel's Ghost
- Status soup.
- Forces the Wet Wipes to matter.

### The King
- Reads your habits and punishes predictable play.
- Strong place for adaptive phases and signature joke mechanics.

### The Clog
- Final accumulation boss.
- Hidden HP phase in phase 1.
- Fourth Meal curse escalates self-inflicted pressure.
- Should feel like the whole game's logic collapsing into one final authored disaster.

## Open Questions

- How many add types are required before the mob layer stops feeling repetitive?
- How should the Happy Meal Toy and Double Cheeseburgers differ mechanically so Grimace teaches two-entity pressure without becoming clutter soup?
- What exactly does Ronald do in the `Get Fucked` double-boss version of the fight once the player presses **CALL RONALD (do not call ronald)**?
- How much add pressure should later bosses carry once The Beef proves the no-add baseline?
- Which “funny” mechanics are real shippable mechanics versus great lines in the archive?
- Do we want a formal boss template for implementation, or keep bosses bespoke until prototyping proves the shared fields?

## Cut From v1

- Extra heroic routes for every floor.
- Post-campaign extended universe bosses.
- ARG behavior as core fight structure.
