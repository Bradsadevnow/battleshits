# BATTLESHITS: THE ROGUELIKE
### *Climb the Stalls. Become the Shit.*

> **⚠️ LEGACY DOC — SUPERSEDED BY BATTLESHITS_RAID.md**
> This was the roguelike card battler direction. The design pivoted to a turn-based boss gauntlet / raid design. Kept for reference and scavenging. Core lore, terminology, The Clog, POOPKNIFE, the name system, the death reel, the difficulty voice, and the fast food floor structure all carry forward. The card/deck system does not.

Working design doc. Roguelike pivot. Messy on purpose.

---

## The Pitch

You are not the hero. You are not even the gas.

You are **POOPKNIFE** — the janitor. The poor bastard with the plunger sent to clean up after Brad, a man who worked at Arby's, McDonald's, Taco Bell, KFC, and Burger King in under a year and left a trail of biological devastation across the entire fast food bathroom ecosystem.

Brad is gone. Brad is ALWAYS already gone. You are the consequence.

Climb the stalls. Fight through the Lil' Revilers Brad created. Unclog the plumbing he destroyed. Face his magnum opus — **The Taco Bell Clog** — a being of pure accumulated Stank that has been fermenting since Brad clocked out, that cannot be flushed, that can only be defeated, and that knows your name because Brad told it about you specifically before he left.

> *"You thought YOU had a shitty job...?"*
> *"He made the mess. You are the consequence."*

**Slay the Spire** for the run structure and deck building.
**Star Renegades** for the card leveling metaprogression.
**Darkest Dungeon** for the authored-floor-with-shuffled-node-pools structure.
**Your gut after 3am Taco Bell** for the vibe.

### Opening cinematic
Brad walks out the door eating a Gordita Crunch. Thumbs up to no one. Gets in his car. Drives away. Camera slowly pans to the bathroom door. Title card: **BATTLESHITS**.

---

## What Already Exists (scavenged from FartVibe 6)

FartVibe 6 (`/landing/public/slot.js`) contains **69 fully written fart entries** across 6 rarity tiers. These ARE the card pool.

Each entry has:
- `name` — the card name
- `emoji` — visual identity
- `rarity` — common/uncommon/rare/epic/legendary/mythic
- `stars` — 1–6
- `title` — flavor subtitle (e.g. "Corporate Emission", "Road Trip Ruiner")
- `lore` — one-liner flavor text, already written and mostly hilarious
- `stats`:
  - `volume` → **Stank output** (offensive value)
  - `wetness` → **Status modifier** (applies conditions, reduces Hold, etc.)
  - `duration` → **Lingering effect** (DoT, zone control)
  - `regret` → **Self-damage risk** (drawback/cost)

### Full card pool by tier:

| Tier | Count | Evolution Stage | Notes |
|---|---|---|---|
| Common | 20 | Starting Gas | Your starter deck pulls from here |
| Uncommon | 15 | First Evolution | Unlocks after surviving floor 1 |
| Rare | 15 | Second Evolution | Mid-game power cards |
| Epic | 10 | Third Evolution | Boss-tier escalation |
| Legendary | 6 | Fourth Evolution | Run-defining power |
| Mythic | 3 | Final Form | The Brown Note. The Big Bang. Fartimus Prime. |

### Starter Gas options (from battleshit_starters.md)

Pre-written with visual vibes and flavor text:
- Oh, Just a Little Gas
- Grocery Store Sushi
- Thanks for Coming, Susan
- Let's Go Swimming
- It Was Only One Bite
- I've Had Worse
- It's Just Nerves
- A Long Drive Ahead
- Didn't Smell That Bad
- I'll Just Hold It

These are your run-start character select options.

---

## The Dungeon: The Bathroom Ladder

You climb a ladder of fast food restaurant bathrooms. Each floor is a distinct biome with its own enemy types, events, and floor lord boss.

### Proposed ladder (draft — bullshit as needed):

Brad's route. In order. You clean up after him.

| Floor | Location | Vibe | Floor Lord |
|---|---|---|---|
| 1 | Arby's | The beginning. Roast beef residue everywhere. A slow-building horror. | The Beef — ancient, patient, inevitable |
| 2 | McDonald's | Sticky. Smells like fry oil and shattered dreams. Brad corrupted the Grimace. | Grimace (corrupted by Brad, unrecognizable) |
| 3 | KFC | 11 herbs and something that should not have been an herb. | The Colonel's Ghost — applies every status effect at once |
| 4 | Burger King | Aggressive. Still on fire. Brad was here yesterday. | The King (dethroned, feral, blames you personally) |
| 5 | Taco Bell | The sacred stall. Brad's magnum opus. The final plumbing. | **THE CLOG** — Brad's last act. Has been fermenting. Knows your name. Cannot be flushed. Can only be defeated. |

### Brad — the ghost of the dungeon
Brad is never the boss. Brad is never there. Brad is the negative space.

Evidence of Brad is everywhere:
- A relic called **The Grease-Stained Name Tag** (+15 Stank, smells like regret)
- An event node on floor 2 that is just a half-eaten sandwich he left
- Bathrooms that are clearly post-Brad
- The Burger King cashier who says *"oh yeah he was just here. said something about a gauntlet. left like 20 minutes ago. you want a Whopper or not?"*
- The Clog itself, which Brad apparently introduced himself to before leaving

Brad was the tutorial. You are the consequence.

---

## The Difficulty Voice

The game has a consistent narrator attitude that scales with your chosen difficulty. One voice. One energy. All the time.

| Difficulty | Energy | Example |
|---|---|---|
| Easy | Overly enthusiastic hype man. Aggressively supportive. Condescendingly kind. Offers help unprompted. Celebrates everything. | *"BRO YOU GOT THIS. want a level up? you sure? OKAY CHIEF HERE YOU GO!!"* |
| Medium | Neutral. Professional. Slightly tired. Acknowledges your choices without judgment. | *"you took the card. noted. the dungeon has been informed."* |
| Hard | Dry. Sparse. Watches you suffer without intervening. Occasional disappointed sigh. | *"sure."* |
| Get Fucked | Personally offended that you exist. Escalating. Remembers everything you did wrong. Brings it up later. Specifically. | *"you held on turn 3. against THE BEEF. we all saw it. POOPKNIFE."* |

The voice is always the Line Cook. He's seen everything. He's tired. His investment in your survival varies wildly by difficulty setting.

---

## Death Screen — DUMB SHIT YOU DID THIS RUN

Not a stats screen. Not "you dealt 847 stank total." A **highlight reel**. The game was watching. It took notes. It has opinions.

### What makes the reel
- Held when your Hold Meter was at 94
- Pushed into a fully charged enemy
- Bought the Expired Wet Wipes relic and immediately took a 40 Stank hit
- Went to the Tavern at 91 Hold when the Rest node was RIGHT THERE
- Lost to floor 1. The Arby's. The first floor.
- Used Relieve at 12 Hold Meter. Gained 15. Died two turns later anyway.
- Pulled the slot machine 4 times in a row
- Skipped the only card offer on floor 1 and spent the run with a 3-card deck

### Reel narration by difficulty

| Difficulty | Narration energy |
|---|---|
| Easy | *"okay so SOME things happened but honestly you were SO CLOSE and next time is gonna be YOUR time CHIEF"* |
| Medium | *"turn 7. you held. the enemy charged. turn 8. you held again. this is a highlight reel."* |
| Hard | *"the Arby's beat you."* |
| Get Fucked | *"we've compiled 14 separate incidents. POOPKNIFE. FOURTEEN."* |

The reel always ends with the run's cause of death presented as a documentary title card. Voiced by ElevenLabs. The Line Cook sounds genuinely disappointed on Hard. On Easy he sounds like he's trying not to cry because he believes in you so much.

---

## THE CLOG — Final Boss Design

*"It cannot be flushed. It can only be defeated. It has been waiting."*

Inspired by Giygas. The Clog is not a monster. It is not a character. It is an **accumulation**. Everything Brad left behind, everything that festered, given form by the pipes of the Taco Bell and a level of ambient Stank that should not be possible.

It knows your name. Brad told it.

### Phase 1 — The Sentient Stank
The Clog whispers your real-life name. Scraped from system data / save file (OS username, save profile name — whatever it can find). Displayed on screen mid-combat in the damage text, in the flavor text, in the log feed.

*"POOPKNIFE. He said you'd come."*
*"POOPKNIFE. You smell like effort."*
*"POOPKNIFE. He left this for you."*

On Get Fucked difficulty, replaces POOPKNIFE with the system username. The ElevenLabs line is pre-generated as POOPKNIFE for all other difficulties. Get Fucked difficulty generates a new line with the actual username at runtime.

Mechanically standard-ish — high Stank output, heavy Passive Stank, hits hard. The horror is the personalization.

### Phase 2 — Fourth Meal
At 50% Hold Meter, The Clog transitions.

Every card you draw for the rest of the fight has a **Fourth Meal** curse shuffled in behind it. Fourth Meal is not a playable card. It triggers automatically on draw:

> **Fourth Meal** *(Curse)*
> *"You knew better. You did it anyway."*
> Deal 8 Stank to yourself. Cannot be removed. Cannot be held. Brad ordered this for you.

Your deck is now actively working against you. The only way out is through.

### Design notes
- The name scraping should fail gracefully — if nothing is found, it falls back to *"Friend"*, which is somehow worse
- Fourth Meal curse count scales with difficulty — Easy gets 1 per phase trigger, Get Fucked mode shuffles in 3 immediately and adds 1 more every 2 rounds
- The Clog has no visible Hold Meter in phase 1. It appears at phase 2 transition. You didn't know how much damage you were doing. Brad knew.

Each floor has:
- A map node structure (see Node Types below)
- Floor-specific enemy types that reflect the restaurant's vibe
- A floor lord with a full boss fight

---

## Roguelike Structure — The Dungeon Model

**Authored floors, shuffled node pools within each floor, curated enemy rosters per floor, consistent bosses.**

The dungeon is a consistent place. McDonald's always feels like McDonald's. The Clog is always The Clog. The node layout within each floor shuffles between runs, and the encounters draw from a floor-specific pool — but the structure doesn't change. You learn the dungeon. The dungeon does not learn you.

No metagaming. No adaptive difficulty. No hidden systems that read your deck and adjust. The dungeon is consistent and dumb. YOU get smarter. That's the game.

Knowledge IS the metaprogression layer on top of card leveling — by run 5 you know KFC floor hits hard with status effects and you draft accordingly. That's earned. That's correct. Don't grease it up.

---

## Node Types (STS-style map)

| Node | Operator | Description |
|---|---|---|
| **Combat** | Random enemy | Standard fight. You get XP + a card on win. |
| **Elite** | Harder enemy | Better reward, feeds more upgrades downstream. Run them carefully. |
| **Boss** | Floor Lord | End of each floor. Big fight. Big upgrade distribution. |
| **Tavern** | Divorced Line Cook | Rest, gamble, buy sketchy food items. The FartVibe slot machine lives here. |
| **Shop** | Gym Bro | Cards, relics, upgrades. Protein energy. |
| **Oracle** | Gas Station Mystic | Prophecy events. Curse/boon tradeoffs. Chaotic setup payoff. |
| **Event** | Narrative node | Random encounter seeded from the starter lore pool. |
| **Rest** | Empty stall | Straight Relieve — reduce your Hold Meter, no frills, no cost. |

### The Tavern Slot Machine
The FartVibe 6 slot machine (`/landing/public/slot.js`) is already fully built and live. The logic, symbols, paylines, and payout table get ripped directly and reskinned. Winnings pay out as cards, relics, or Flush Tokens. On Get Fucked difficulty, a loss still feeds an upgrade to an upcoming enemy. The Line Cook shrugs.

### The Original Fighters as NPCs
The fighters from the original 2-player Battleshits draft are repurposed as permanent map characters:
- **Gym Bro** — runs the Shop. Sells performance items, charges too much, has opinions about your build.
- **Tired Dad** — runs the Rest node occasionally. Sometimes gives a passive buff because he has survived worse than this.
- **Divorced Line Cook** — runs the Tavern. Operates the slot machine. Sells grimey food items of questionable origin.
- **Gas Station Mystic** — runs the Oracle node. Knows things. Charges for it. Occasionally wrong.

---

## Reward System & Dynamic Difficulty

### Per-combat rewards
Every combat win gives you:
1. **XP** — contributes to card leveling (metaprogression)
2. **A card** — drafted from your current evolution tier pool

### The Reactive World
Every reward you accept feeds an upgrade to upcoming enemies. The dungeon scales with your choices, not on a fixed curve.

**You can skip the card and just take XP.** Sometimes the power spike isn't worth what you're handing the dungeon.

### Upgrade distribution by difficulty

| Difficulty | Where the upgrade goes | Tooltip |
|---|---|---|
| Easy | Next battle only | "Training wheels. Still spicy." |
| Medium | Random one of next 3 battles | "You can feel it. You can plan." |
| Hard | Random one of next 5 battles | "Every reward is a negotiation." |
| Get Fucked | Any upcoming battle, you don't know which + additional bullshit | "Get Fucked." |

### Get Fucked mode — additional bullshit
On top of paranoid upgrade distribution, Get Fucked stacks **challenges** (Ascension-style modifiers). Stack them. Suffer voluntarily.

**Passive Suffering**
- Passive Stank starts at +10 instead of +5
- Hold Meter starts at 80 instead of 100
- Relieve heals 10 instead of 15

**Economy Hatred**
- Cards cost 2x Flush Tokens to level
- Shop prices scale up every floor
- Tavern slot machine cuts winnings in half but upgrade distribution is unchanged

**Dungeon is Alive**
- Floor lords gain a relic at run start
- Elites start with their Hold Meter already at 20 (they're also about to lose it)
- Enemies can Charge on turn 1

**Pure Malice**
- Your starter card is randomly replaced after floor 1
- One relic you own gets corrupted mid-run (negative version of its effect)
- The Taco Bell final boss gets a random legendary card added to its deck before you see it
- Enemies get upgraded on elite clears *regardless* of whether you take the reward
- A hidden "Stank Debt" counter accumulates and randomly dumps all pending upgrades onto one upcoming enemy at once

Run with all challenges active → 💩 achievement. No other reward. You know what you did.

---

## Character Select — The Minifig Builder

Before each run you assemble POOPKNIFE. Legal-not-LEGO minifig. Blocky, toyetic, immediately readable.

### The head
Two dots and a line. Always. Non-negotiable. POOPKNIFE does not have opinions about his situation. He just works here. The head is never customized.

The minifig has a nametag: **HELLO: MY NAME IS POOPKNIFE**

The player can type whatever they want in the name field. The game does not care. The nametag says POOPKNIFE. Every NPC calls them POOPKNIFE. The Line Cook calls them POOPKNIFE. The Mystic calls them POOPKNIFE like a prophecy. The Burger King cashier says "oh hey POOPKNIFE, he was just here." The game is voiced via ElevenLabs — every NPC says POOPKNIFE with complete sincerity.

### The name field roast system
The name entry screen has a vibe check. Tryhard names get roasted by the Line Cook, delivered with the flat affect of a man who has mopped that floor and feels nothing.

| Input pattern | Roast |
|---|---|
| xX[anything]Xx / X-wrapped | *"Sir this is a Wendy's."* |
| ALL CAPS | *"POOPKNIFE already. We don't need two of you."* |
| Numbers at the end | *"your parents named you Dave. the nametag says POOPKNIFE. move on."* |
| "God", "King", "Master", "Lord" | *"Brad was here last Tuesday. You are not Brad."* |
| "Shadow", "Sniper", "Dark", "Reaper" | *"...the Clog will know what you did."* |
| Actual normal name | Silent. Respectful. The nametag still says POOPKNIFE but the game acknowledges your dignity briefly before taking it away. |
| "POOPKNIFE" entered manually | *"...okay. okay fine. we respect the commitment."* — grants a secret starting relic. |

The roast fires before the nametag is stamped. The nametag always says POOPKNIFE. The roast changes nothing. That's the joke.

The Clog whispers POOPKNIFE in phase 1. It sounds like it means it.

**Exception:** Get Fucked difficulty uses the system username instead. Because Get Fucked means Get Fucked.

### The body (Jumpstart deck building)
- **Top half** — one themed half-deck (e.g. aggressive stank, status applicator, Charge synergy)
- **Bottom half** — another themed half-deck (e.g. defensive hold management, Relieve synergy, economy)
- Mix and match = your starting deck. Two halves combine into a coherent build with emergent synergy.
- The visual IS the build summary. No UI explanation needed. You can read the run from the figure.

Target for v1: **6 tops × 6 bottoms = 36 starting configurations.** Enough to feel meaningful, not overwhelming.

### Accessories = starting relics
Visible on the figure. Hat, backpack, belt, whatever fits. Equipping an accessory = starting the run with that relic.

### Hands = starting items
What POOPKNIFE is carrying into the dungeon. Right there in the art. Could be a mop, a plunger, a suspiciously full trash bag.

### The assembly screen
You are literally building your janitor before the run. The figure you assemble IS your starting loadout. When you walk into the Arby's bathroom on floor 1, that's the guy. That's what you made. Own it.

---

## Core Loop (per run)

1. **Assemble POOPKNIFE** — mix top/bottom halves, equip accessories and items
2. **Build your deck** as you climb — draft new cards at nodes, find relics at shops
3. **Win combat** by filling the enemy's Hold Meter to 100 (Pinch It Off)
4. **Don't get Pinched** — manage your own Hold Meter, which does NOT refill between battles
5. **Evolve** — every N battles you level up, unlock the next card tier, and get your ONLY full Hold Meter refill
6. **Reach the Taco Bell** and defeat The Clog
7. **Die. Run again.** Cards you leveled persist.

---

## Health / Hold Meter Economy

You are a janitor in food service. You do not get breaks. The game does not care about your Hold Meter. This is the job.

### The rules
- **Hold Meter does NOT refill between battles.** Ever. On any difficulty except Easy.
- **Easy** — refills between battles, because we don't fully hate Easy players. Just mostly.
- **Every other difficulty** — you carry your damage forward into the next fight. Always.
- **Level up** (every N battles, form evolution) — the ONLY automatic full refill in the game. The one moment the game is nice to you. It means something because it's the only time.
- **Tavern** — the Line Cook MAY sell a partial refill for Flush Tokens. It costs too much. He knows it. You'll buy it anyway.
- **Relics** — the only other healing source in the game. Makes them genuinely precious. Build around them if you find them.
- **Rest node** — does not exist. There are no breaks. This is food service.

### The Ghostbusters model
POOPKNIFE's janitor mobile is Ghostbuster-adjacent. You are one guy in a jumpsuit dealing with something that should not exist. Your deck is the Proton Pack. There is no Egon to call. You do not get to go back to the firehouse between ghosts.

The tension loop:
> Enter battle at 65 Hold → take hits → win at 82 Hold → next battle starts at 82 → scrape through at 91 → EVOLVE → full refill → one breath → floor lord incoming

---

## Metaprogression (Star Renegades-style)

Cards can be leveled between runs. A card you've upgraded carries that upgrade permanently into future runs.

**How leveling works (draft):**
- Win combats → earn **Flush Tokens**
- Spend Flush Tokens at the shop to level a card in your collection (not just your current deck)
- A leveled card appears in future draft pools with upgraded stats
- Leveling is permanent across runs
- Max level per card: 3 (working number)

**Level effects (draft):**
- **Level 1 → 2:** +25% volume, unlock a secondary effect
- **Level 2 → 3:** secondary effect upgraded, regret reduced OR new bonus trigger added

This means a 30-run player has a fundamentally different card pool than a first-timer, even before they've gotten good at the game.

---

## Evolution

How your form evolves within a run is still TBD. Two options on the table:

**Option A: Floor-gated**
- Survive Floor 1 → unlock Uncommon cards in draft pool
- Survive Floor 2 → unlock Rare cards
- etc.
- Simple. Predictable. Easy to balance.

**Option B: Meter-based**
- Deal X total Stank in a run → evolve
- More organic. Could feel earned. Harder to balance.

**Current lean:** Floor-gated for v1. Meter-based as an upgrade path.

---

## Combat System (inherits from original BATTLESHITS.md)

### Core mechanics (locked)
- **Hold Meter:** max 100. Soft danger 70+, critical 90+
- **Passive Stank:** +5 per round to both players. Creates inevitability.
- **Simultaneous reveal** with grouped resolution (Charge → Push/Relieve → Hold modifiers)
- **No interrupt system in v1**

### Universal actions (every form has these)
- **Push** — +12 Stank to opponent
- **Hold** — reduce incoming Stank 50%; bonus next action if not broken by 15+ spike
- **Relieve** — reduce own meter by 15
- **Charge** — next Push gains +10 bonus Stank

### Cards modify, extend, and mutate these verbs
Signature cards (drawn from the fart pool) are the interesting layer. They don't replace the universal actions — they warp them.

---

## Status Effects (starter list — needs expansion)

| Status | Effect |
|---|---|
| **Constipation** | Locked — cannot deal Stank for 2 rounds |
| **Muck** | TBD — probably a sticky/slow debuff |
| **Wet** | High wetness cards apply this — probably reduces Hold efficiency |
| **Rancid** | Passive Stank doubled this round |
| **Phantom** | TBD — something about delayed/invisible damage |

---

## Items / Relics (needs full design)

Slay the Spire-style passive relics found on runs. Placeholder examples:

- **Gas Station Sunglasses** — reduce regret on all your cards by 10
- **Wet Wipes (Expired)** — Relieve heals 5 extra but has a 20% chance to backfire
- **The Courtesy Flush** — Once per combat, reset Passive Stank counter to 0
- **Protein Shaker (Unwashed)** — First Push each combat deals +20 Stank

---

## Engine

**RPG Maker MZ** for the overworld — map traversal, node structure, NPC interactions, narrative events, the minifig builder screen. Event-driven by nature. Slightly janky, deeply committed. "Made in RPG Maker" on the Steam page is the funniest and most correct sentence possible. Brad's last RPG Maker experience: RPG Maker III on PS2. Still counts.

**mtg_core as the battle engine scaffold.** Brad already built a complete, deterministic, schema-constrained MTG rules engine at `/home/brad/projects/mtg_core`. 4,400 lines. LLM AI opponent. Full combat resolution. Data-driven card effects. Replay logging. The architecture maps directly onto Battleshits combat — rename the mechanics, replace the keywords, swap the card data, rip out MTG-specific concepts (lands, mana, planeswalkers), replace combat resolution with Stank/Hold resolution.

### The mapping

| MTG concept | Battleshits equivalent |
|---|---|
| `ActionType` enum | Push, Hold, Relieve, Charge + signature cards |
| `VisibleState` | What POOPKNIFE sees each turn |
| `ActionSurface` | Legal action enumeration (can't Push if Constipated, etc.) |
| `engine.py` | Stank resolution, Hold Meter, Passive Stank tick, status effects |
| `GameState` | Hold Meters, status effects, deck state, Stank counters |
| Keywords | Constipation, Wet, Muck, Rancid, Phantom |
| Triggered abilities | "when you play this card" effects, Stank application |
| `ai_live.py` | Enemy AI selecting from legal action schema |
| `ai_trace.jsonl` | **The death reel.** Every action logged. "Dumb shit you did this run" is a filter pass over the trace. Already built. |

### Order of operations
1. Design the full card set (69 base cards already written in FartVibe 6)
2. Map them to the engine's data-driven card schema
3. Rename mechanics throughout
4. Strip MTG-specific systems (lands, mana, planeswalkers, layers)
5. Replace combat resolution with Stank/Hold resolution
6. Wire into RPG Maker MZ via plugin/API boundary

Not building an engine. Reskinning one that already works in a harder domain.

---

## What's Done vs What Needs Bullshitting

### Done (scavenged or locked)
- [x] 69 cards with names, lore, stats, rarities
- [x] 10 starter gas options with flavor text and visual vibes
- [x] Core combat system (Hold Meter, Stank, Passive Stank, 4 universal actions)
- [x] Locked terminology
- [x] Rarity = evolution tier mapping
- [x] Metaprogression concept (card leveling)
- [x] Art style (chibi blob Lil' Revilers — see images/s1.png, s2.png)

### Needs bullshitting
- [ ] Floor lord boss designs (5 bosses — Beef, Grimace, Colonel's Ghost, The King, The Clog)
- [ ] The Clog — remaining phases (post phase 2), full HP/meter design
- [ ] Enemy roster per floor (grunts, elites)
- [ ] Status effect full list and mechanics
- [ ] Card leveling exact mechanics (XP thresholds, what triggers a level)
- [ ] Evolution trigger (floor-gated vs meter)
- [ ] Relic pool (30-40 relics for v1)
- [ ] Shop economy (what costs what, Flush Token earn rates)
- [ ] Event pool (narrative nodes seeded from starter lore)
- [ ] Stank Debt counter design (when does it dump, how does it telegraph)
- [ ] Godot project scaffold
- [ ] UI layout (combat screen, map screen, deck view, shop, tavern)
