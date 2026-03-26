# Combat Core

## Purpose

Define the rules that make a fight readable, tunable, deterministic, and shippable.

## Direction Lock

`Battleshits` is **not** a card battler.

- No deckbuilding in combat.
- No hand draw.
- No RNG-driven action access.
- The player should lose because they positioned badly, read the timeline wrong, or committed the wrong specialist to the wrong problem.

The game wants **pure tactics**: fixed kits, visible threats, deterministic resolution.

## Locked

### Core resources
- Everyone has HP.
- Bosses, adds, and specialists all operate on the same baseline health language.
- Zero HP means incapacitated.
- If at least one specialist survives when the boss goes down, the encounter is cleared.

### Stank
- Every boss encounter has a **room Stank meter**.
- Stank slowly fills over the course of the fight.
- **100% Stank = dead.** The room has become unlivable.
- In most normal fights, Stank acts as a soft enrage that many players will never actually hit if they are playing cleanly.
- Bosses that need extra tuning pressure can push, spike, stall, or manipulate the meter more aggressively.

| Tier | Name | Effect | Meaning |
|---|---|---|---|
| 1 | Washable | early / manageable room pressure | Standard rising danger. The player should feel it coming. |
| 2 | Burn It | serious pressure and visible panic zone | The fight is running long or the boss has accelerated the room. |
| 3 | 100% | death | You let the room get away from you. |

### Hit resolution
1. The ability resolves.
2. Check whether the target was in the relevant hex, lane, cone, or blast area.
3. Apply HP damage, Stank meter changes, and statuses.

There are no hidden hit rolls. If the read was right, the player sees that they solved it.

### Turn structure
1. Boss telegraphs its next action on the timeline.
2. Player issues movement and ability commands across the squad.
3. Player actions and boss actions resolve simultaneously.
4. Timeline advances.

The player is planning against a known event, not drawing into an answer.

### Action economy
Locked v1 direction:

- Each specialist gets **3 action points per round**.
- Action points are deterministic, always available, and **moddable by gear and stats**.
- Movement is deterministic and spends action points.
- Baseline movement cost: **1 action point to move up to 2 hexes**.
- Standard abilities cost **1 action point**.
- Signature plays and panic buttons can cost **2 or 3 action points** depending on power.

Why this direction:
- keeps the game tactical instead of card-like
- preserves the old "movement taxes output" idea without a hand system
- gives each specialist enough room to move, act, and still express role identity
- leaves space for gear/stat progression to matter without introducing draw RNG
- is readable for a 4-unit squad

### Ability model
Recommended v1 direction:

- Each specialist has a **fixed combat kit**.
- Basic actions are always available.
- Signature actions are always available.
- Variation comes from positioning, target choice, boss states, gear, and progression unlocks.
- If cooldowns exist, they should be rare and readable, not a second economy blob.

### Adds
- Lil' Revilers can share the map with the boss.
- Adds deal baseline HP pressure and can support or accelerate Stank escalation.
- Adds should create tactical texture, not drown out the boss.

## Working Rules

### Blocking
Blocking means placing the right specialist in the right place before resolution. It is a read, not a reaction.

### Interrupting
Locked v1 direction:
- there are **no hard interrupts**
- boss actions do not get canceled once committed to the timeline
- the answer is to move, mitigate, cleanse, absorb, or kill fast enough that the trade is worth it

The game shows you the hit. Your job is to solve it, not delete it.

### Hold
Recommended v1 direction:
- **do not** keep Hold as a universal named action from the duel game
- keep the fantasy of bracing/absorbing pressure, but express it through specialist abilities
- The Plunger should own most explicit guard, intercept, and shield behavior
- Wet Wipes can own cleansing and recovery responses

This preserves the useful fantasy without dragging duel-game vocabulary into the raid game.

### Status list
Recommended v1 starter list:
- **Guarded**: reduced incoming HP damage or redirected hit coverage
- **Exposed**: takes extra HP damage from the next hit or next round
- **Contaminated**: increases incoming Stank gain or converts future boss effects into stronger room pressure
- **Slowed**: movement costs more or movement distance shrinks
- **Cleansed**: removes one active negative status or downgrades an incoming Stank interaction

This is enough to make bosses and specialists distinct without turning v1 into a keyword swamp.

### Analyst damage model
Locked v1 direction:
- the Analyst does **not** need an extra detonation setup state at the start
- base gameplay is straightforward DoT stacking plus a multiplier payoff
- early readability matters more than combo ceremony
- heavier burst/nuke variants can unlock later through progression

This keeps the class understandable on first contact while leaving room for mythic-tier nonsense later.

### Ult usage
Locked v1 direction:
- each specialist gets **their own ult charge**
- ults are **once per character per fight** in the baseline game
- one specialist burning their ult does **not** lock the rest of the squad out of theirs
- ults should feel like real commitments, not rotational buttons

This keeps clutch moments strong without turning the player's whole recovery plan into a single shared panic resource.

### Get Fucked exception
Recommended direction for Get Fucked:
- challenge mode can override normal ult generosity
- if the player opts into suffering, shared-lock or harsher ult rules are fair game
- baseline combat should stay harsh but readable; Get Fucked is where the game gets personal

### Movement commitment
Locked v1 direction:
- there are **no free moves**
- every reposition costs action points
- if the player placed badly, they pay for it this round
- full telegraphs and the timeline layer are the fairness

This game does not owe the player a bailout for bad setup. The boss told you what was coming. Figure it out.

### Information clarity
Recommended v1 direction:
- show exact boss telegraphs and target shapes
- show current statuses clearly
- show current room Stank clearly when relevant
- show when a boss action will accelerate the Stank meter
- do **not** drown the player in full damage spreadsheets every turn

The player should understand consequences, not audit a combat log.

### Enrage
Every boss has a soft enrage through the room Stank meter.
- On normal difficulty, many players should finish the fight before the meter becomes catastrophic.
- On high difficulty, the Stank meter becomes a real fail state much more often.
- Bosses can have additional enrage behavior, but the shared baseline is always that the room is getting worse.
- This shared pressure model is also a good place to hang easter eggs and "you took too long" bits that most players will rarely see.

## Directional Questions Answered

### Is this a card battler?
No. Fixed kits, deterministic action economy, no draw randomness.

### What replaces cards?
A fixed per-unit action-point budget and fixed specialist abilities.

### Does Hold survive?
Not as a universal action. Its defensive fantasy survives inside specialist kit design.

### What should the player always know?
Boss intent, attack shape, status state, current room Stank, and whether they can answer the threat this round.

## Adds Direction

Locked v1 direction:
- adds are **boss-dependent**, not a universal requirement in every encounter
- floor 1 should stay clean in the baseline game so The Beef can function as a pure boss tuning check
- the second boss is the likely point where the campaign introduces adds in the normal teaching ladder
- `Get Fucked` is allowed to break this rule early and put adds into The Beef fight on purpose

This keeps the first clear readable while still giving challenge mode permission to be a dickhead.

## Remaining Open Questions

- How many add types are required before the mob layer stops feeling repetitive?
- What is the minimum distinct add behavior set we need once bosses start introducing them?

## Cut From v1

- Any system that requires randomness to make the action menu interesting.
- Any resource layer that is basically mana by another name.
- Duel-game leftovers like the old hold-meter-as-HP structure.
- Broad cooldown webs that make the game feel like bookkeeping instead of tactics.
