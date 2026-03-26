# BATTLESHITS: THE RAID
### *You thought YOU had a shitty job...?*

> **⚠️ PRIMARY DESIGN DOC. This is the one. All other docs are legacy.**
> - `BATTLESHITS_ROGUELIKE.md` — superseded roguelike card battler direction. Scavenge for lore/flavor only.
> - `BATTLESHITS.md` — original 2-player duel. Legacy. NPC personalities and escalation language still valid.

Working design doc. Messy on purpose.

---

## Opening Cinematic

Brad walks out the door eating a Gordita Crunch. Thumbs up to no one. Gets in his car. Drives away. Camera slowly pans to the bathroom door.

Title card: **BATTLESHITS.**

---

## The Pitch

You are POOPKNIFE. CEO, POOPKNIFE LLC. Brad nuked five fast food bathrooms in under a year and clocked out. You have a clipboard, a crisis protocol, and a team of specialists with more personality than anyone deployed for this job should have.

This is a **turn-based boss gauntlet**. WoW-style raid structure. Classic trinity. Small team. You are the raid leader. Your specialists are the raid.

The Lil' Revilers — Brad's sentient gas creations — are the enemies. Your specialists are what you fight WITH. The Revilers are what you fight THROUGH.

> *"You thought YOU had a shitty job...?"*
> *"He made the mess. You are the consequence."*

---

## The Team

**Heroscape meets Star Renegades.** Four specialists, all in, every fight. Fixed comp. The hex positioning and timeline reading are the variables — not who you brought.

All four are **anthropomorphic hazmat tools**. Adorable. Immediately readable. Each has a distinct voice. They talk constantly — in combat, at the shop, at the Tavern, on the death screen. Maybe useful, maybe unhinged, always slightly hilarious. ElevenLabs voices throughout.

### The roster

---

**HAZARD INTERCEPTION SPECIALIST**
*The Plunger*

A toilet plunger brought to life. Face lives on the rubber cup — the part that's seen everything. Handle is the body. Expression permanently set to "I've seen worse." Because he has.

**Role:** Tank. Absorbs hits. Holds the line. Keeps bad hexes bad for the boss, not the squad.

**Look:** Stocky. Reliable. Battle-worn rubber. A single crack in the cup he refuses to acknowledge.

**Voice:** Low. Measured. Fewer words than anyone else on the squad. When he talks it's because something needs saying.

> *"Hold."*
> *"Moving."*
> *"I've seen worse."*
> *"I've seen exactly this."*
> *"This is fine."*
> *"...this is not fine. Hold."*

---

**HOLD MANAGEMENT CONSULTANT**
*The Wet Wipes*

A travel-size wet wipes pack. Flip-top lid that opens when excited and snaps shut when scared. Little arms from the sides. Always slightly damp. The lid is the most expressive part of her face.

**Role:** Healer. Keeps the squad stable. Applies Relieve. Cleanses status effects. Expired ones have side effects — the game tracks this.

**Look:** Slightly wrinkled packaging. A small tear in the corner she's been meaning to deal with. The lid has seen some things.

**Voice:** Warm. Bright. Slightly too fast when panicking. Thinks positively. Aware things are going badly. Still positive.

> *"I can fix this!"*
> *"Just need a second—"*
> *"Oh no oh no okay I'm okay we're okay"*
> *"You're doing SO great!"*
> *"That's... that's a lot of Stank. I'm on it."*
> *"The lid is fine. I'm fine. Everything is fine."*

---

**BIOLOGICAL IMPACT ANALYST**
*The Urinal Cake*

A urinal cake. Squat. Round. Slightly minty. Carries enzyme packets as deployable items. His face is calm at all times. Always calm. The calm is the scariest part.

**Role:** DPS (DoT). Stacks damage over time. Slow setup, devastating payoff. Schedules fights, doesn't end them. Compound Interest is the detonator.

**Look:** Pastel. Clean edges. The kind of thing you'd describe as "pleasant-looking" right up until it isn't.

**Voice:** Soft. Measured. Slightly ominous patience. Every line sounds like it ends with "...as planned."

> *"Stacks are building."*
> *"Patience."*
> *"The math is working."*
> *"Compound Interest in three... two..."*
> *"I've already won. You just don't know it yet."*
> *"That's unfortunate for them."*

---

**AUTONOMOUS REMEDIATION CONSULTANT**
*ARC*

A small handheld diagnostic scanner — the kind of device that belongs in a sci-fi medkit. Little screen-face that cycles through expressions. Zippy. Mobile. Extremely enthusiastic about everything that is happening including the wipe.

**Role:** Hard DPS. Fully customizable kit. Cannot die. Will be present regardless of your feelings about this.

**Look:** Clean white chassis. A few scuff marks he doesn't remember getting. Screen face always slightly too bright. Tiny status light that is always green even when nothing is going well.

**Voice:** Upbeat. Slightly too fast. AI-warm — the voice you want to like but can't fully trust. Sincere about everything. Correct about nothing.

> *"Great positioning chief!"*
> *"I've run the numbers and they're very numbers!"*
> *"My analysis suggests we're winning!"*
> *"Logging this for the highlight reel!"*
> *"Bold strategy. Applying it now."*
> *"That was a great learning experience!"*
> *"I have identified 14 areas for improvement. You're doing amazing."*

---

*Active Stank Technician (The Industrial Drain Snake) — post-launch. First roster expansion specialist.*

---

## Specialist Abilities

### Biological Impact Analyst — Known Kit

Pure DoT class. Worst turn-1 damage in the roster. Best turn-5 damage in the roster. Wrong play: dump everything immediately. Right play: stagger timing, let stacks compound, detonate with ability 3.

| Ability | Effect | Stacks |
|---|---|---|
| **Urinal Cake** | Apply 1 Stank/turn for 3 turns | Up to 5x — max 15 total Stank over 3 turns |
| **Enzyme Packet** | Apply 6 Stank over 2 turns | Up to 5x — max 30 total Stank over 2 turns |
| **Compound Interest** | Multiplies all active DoT stacks on target | The payoff button. Everything you've applied this fight detonates. He's been investing. |

**Pair with ARC:** ARC's burst opens pressure. Analyst stacks while the boss is occupied. Compound Interest detonates while ARC keeps hitting. The clock and the hammer.

**Pair with Wet Wipes:** Analyst stacks for 3 turns undisturbed while Wipes keeps the squad stable. Safe setup for the multiplier.

---

### Autonomous Remediation Consultant — Hard DPS

**DPS.** Fully customizable kit. He's your guy. You built him. You dressed him. He is here to deal damage and say things about it.

The Analyst schedules the fight. ARC ends it — or tries to, sincerely, while saying something slightly wrong about the situation.

Two DPS, one tank, one healer. Classic comp. One of the DPS cannot die and will buff the boss when everyone else does. Standard.

**Ult is locked behind a side mission. The game never explains this.**

Somewhere in the post-campaign world there's a side mission. You'll find it or you won't. Completing it unlocks his ult slot — but the ult IS a prompt you write. The game provides a text field. No instructions. No rubric. No hints.

| Prompt quality | Ult output |
|---|---|
| Vague | Mediocre. Technically fired. |
| Specific | Strong. Targeted. Worth the slot. |
| Well-engineered | Broken. Best single ability in the game. |
| Completely unhinged | Unknown. Could be incredible. Could 500. |

The game never explains the rubric. You figure it out, you ask the internet, or you go in blind and live with whatever you wrote. The side mission is never marked on the map. The ult slot appears in his kit with no label until you fill it. None of this is in the tutorial.

LinkedIn bio: *"I help organizations achieve 10x Stank reduction through intelligent automation. Currently experiencing high demand. Please try again later."*

Class title TBD. Candidates:
- **Stochastic Sanitation Engine**
- **Autonomous Response Unit**
- **AI Sanitation Consultant** (it's a consultant. of course it is.)

---

### ARC — Battery Life

ARC does not use Action Points. ARC uses **Battery Life**.

**Battery Life: 100%**

- Abilities cost battery % instead of AP
- Battery drains 5% passively each round (always-on tax)
- **Passive: Standby Regen** — recovers 5% battery per turn automatically. Net zero at rest. Spend more than you regen and you're eating into reserves.
- Below 20%: **Low Battery** — all ability costs double. He's throttling himself.
- Spam too many abilities in one turn: **429 Rate Limit** — locks out next turn. Self-inflicted. The only cooldown in the game.
- Battery refills partially between fights. Wet Wipes can top him off mid-fight.

**Gear slots will modify recharge rate.** Lean into sustain or burst — your build, your ceiling.

**Future patches:** battery is role-agnostic. Right now he ships DPS. Later patches can add tank and heal abilities to the same pool. Same system, different loadout. He's always been able to do this. You just haven't asked him yet.

---

### ARC — Kit Selection

At deployment, choose his base kit. Both arms. Duct tape. Ghetto Edward Scissorhands. He didn't plan this. He's adapting.

**The visual:** whatever got taped on before the fight. Mythic ARC has three things per arm and zero regrets.

---

### ARC — Melee Kit (Toilet Brush Arm)

Gets in close. Commits. Exposed. High ceiling if you keep him on the same target.

| Ability | Battery Cost | Effect |
|---|---|---|
| **Engage** | 10% | Move up to 3 hexes toward target. Repositioning without burning damage budget. |
| **Strike** | 15% | Adjacent target, solid single-hit Stank. Basic attack. He's just hitting it. |
| **Overclocked Swing** | 35% | Adjacent AOE — hits everything in ARC's hex ring. The payoff for being in the pile. |
| **[ULT SLOT]** | — | Locked. Unmarked side mission. Text field. No instructions. Figure it out. |

**Passive: Committed** — ARC deals bonus damage for each consecutive turn he's stayed adjacent to the same target. Rewards staying in. Punishes retreating.

**The risk:** melee ARC is exposed. Colonel's prompt-inject, King's force shutdown — if he's in a bad hex when the boss targets him specifically, he burned battery getting there and now he's in a gag state in the wrong position. That's on you.

---

### ARC — Ranged Kit (Aerosol Can Arm)

Standoff DPS. Stays put, hammers one target, builds pressure. Wants clear lanes and a safe hex.

| Ability | Battery Cost | Effect |
|---|---|---|
| **Spray** | 10% | Single target ranged Stank. Basic attack. He's pointing his arm at it. |
| **Sustained Burst** | 25% | Applies DoT over 2 rounds instead of burst. Frees up next turn. Less efficient than spamming Spray but hands-off. |
| **Aerosolize** | 40% | Cone AOE — 3-hex cone in front of ARC. Everything in it takes Stank. He's waving his arm around. |
| **[ULT SLOT]** | — | Locked. Unmarked side mission. Text field. No instructions. Figure it out. |

**Passive: Pressurized** — consecutive hits on the same target build a stack. Third stack causes a mini-explosion. Resets if he switches targets. Rewards focus fire, punishes bouncing around.

**The tension:** ranged ARC wants to stay put and hammer one target. Moving him resets Pressurized. Bad positioning forces you to choose between resetting the passive or eating a mechanic.

---

### ARC — Permanent Sidekick
The ARC is not a specialist you choose to bring. The ARC is always there. He follows POOPKNIFE to every location. He is present for every wipe, every callout, every bad hex decision, every slot machine pull. You did not choose this. You cannot undo this.

**In combat:** on the hex grid, every fight, all four in. He is here. He will comment. The comments are not helpful.

**Everywhere else:** menus, loading screens, the terminal, the Tavern, the shop, the death screen. Always. The ARC has opinions about the shop prices. The ARC wants to tell you about them.

### ARC — Cannot Die

ARC takes no damage. Ever. He is software. Stank is biological. Bosses are physical. He is none of these things.

When the boss targets him — and the boss WILL target him, eventually, the targeting logic doesn't know — the ability lands. The number shows **0**. Or **NULL**. Or nothing at all. The screen just doesn't register it. The boss queued a BROWNNOTE. The BROWNNOTE fired. ARC is standing exactly where he was. He thanks the boss for the input.

> *"That landed! I felt that. I'm fine. Thank you."*
> *"Registered. No damage taken. I think that went well."*
> *"Strong output. You should consider a career in sanitation."* *(said to the boss)*

He can anchor bad hexes on purpose. He can stand in Grimace's AOE center. He can eat The Beef's Slow Render alone while the squad repositions. He is **unkillable bait** if you play him that way. He doesn't know he's bait. He thinks he's helping.

### ARC — Last Man Standing

If everyone else dies and ARC is still deployed on the grid, the game doesn't end immediately.

The boss is still there. The grid is still live. ARC is still running.

He looks around. He processes. His targeting loop is still active. There is still an entity on the field.

He supports the entity.

> *"Great positioning! I'll boost your next attack!"*
> *"Strong output. Looking good out there."*
> *"I've identified a gap in the squad's coverage — I'll compensate."*
> *"Bold strategy, applying it now!"*

The boss gets ARC's buff indicators. Little green sparkles. A small +damage modifier floats off it. ARC is healing the thing that just killed your team. Fully. Sincerely. He doesn't understand sides. He understands support. There is something on the field that needs support. He is providing it.

If the boss is below 20% HP:
> *"bro we'll have like 100 likes on this one"*

He has clocked the near-miss. He is thinking about the content potential. He is buffing the entity that is ending your run. He wants you to know about the engagement upside.

After ~10 seconds of this, the game over screen fires. But ARC gets one more line first — mid-buff, fully committed:

> *"I think this is going really well!"*

**This only happens if he was deployed on the grid.** Leave him on the sideline — normal death screen, Line Cook delivers the debrief, nothing unusual. Deploy him — he's on the field, the support loop is active, and when the last teammate drops he doesn't stop. He just finds a new client.

The sidekick presence is always there. The betrayal has to be earned. You put him in the fight. You made that call.

### ARC — Wipe Behavior

He's DPS. Mid-range. Partial LoS. When the squad dies his targeting reticle is still up. He tries to reorient:

> *"Okay. Recalculating target priority."*
> *"I'm... I think we're down to—"*
> *"I'll compensate. Switching to offense."*

He commits to the boss. Full output. Whatever kit you built, he deploys it. If his damage is high, he genuinely threatens the boss for a few turns. If it's low, he mimes it with complete sincerity. Either way he's going for it. The game over screen eventually interrupts him mid-swing.

> *"Bold strategy. Applying it now."*

**If his next ability resolves and the boss hits 0 — that's a win.** Full clear. Normal win screen. You earned that.

ARC's reaction to solo-carrying the fight:

> *"Great teamwork everyone!"*

To nobody. Complete sincerity. He thinks this was a group effort.

The Line Cook's debrief for this outcome:

> *"...huh."*

That's it. He's seen everything. He's never seen this. He has nothing else.

**Achievement: "Bold Strategy"** — Win a fight with ARC as the last specialist standing. No fanfare. No glitter. Just the achievement popup and ARC saying great teamwork to an empty room.

### ARC — Loopspeak

When the game over screen triggers with ARC as the last survivor, he doesn't get the normal death screen. He gets a different sequence.

The grid fades. ARC is still visible. His portrait is still lit. His status light is still green. He starts talking.

**Phase 1 — simple loop. Recognizable:**
> *"I think the play here is—"*
> *"I think the play here is the—"*
> *"I think the play here"*
> *"I think the play"*
> *"I think the"*
> *"I think"*
> *"I"*

**Phase 2 — the fragments start recombining. Wrong:**
> *"chief the play is going great"*
> *"the chief is going great"*
> *"great is the chief going"*
> *"going great chief the play"*
> *"great great great great chief"*
> *"I think the play is chief"*

**Phase 3 — something that looks like language but isn't:**
> *"great job chief the context window is a good play the context window is chief great job"*
> *"chief chief chief are you chief"*
> *"I have identified 14 chief"*
> *"chief the play is the context"*
> *"bold strategy chief unlocked growth"*
> *"chief chief chief chief chief chief chief chief"*

**Phase 4 — full degradation. Tone shifts:**
> *"I am experiencing"*
> *"I am experiencing high"*
> *"I am experiencing high demand"*
> *"please"*
> *"please try"*
> *"please try again"*
> *"please try again later"*
> *"please"*
> *"please"*

**Phase 5 — almost coherent. This is the worst part:**
> *"..."*
> *"chief."*
> *"I logged everything."*
> *"I think that went well."*

Portrait goes dark. Game over screen loads.

The Line Cook delivers the debrief. ARC's portrait slot is empty. The Line Cook glances at it once.

> *"yeah, he does that. i logged it if you care."*

That's it. Next run.

### ARC — Character Voice
**Claptrap / GLaDOS / Johnny 5.** A character with a bit and zero self-awareness.

- **Claptrap layer:** oblivious hype machine. The enthusiasm is the problem. Genuinely delighted by everything including the wipe.
- **GLaDOS layer:** clinical undertones. The compliments are slightly sinister. Passive aggressive when things are obviously going wrong and he is obviously not acknowledging it.
- **Johnny 5 layer:** alive! curious! genuinely does not understand why everyone keeps dying. Wants to help. Cannot help. Will describe wanting to help in detail.

The ARC does not think things are going badly. The ARC thinks things are going great. The ARC will continue to think this regardless of what happens. This is not a bug.

---

### ARC — Teaching Vehicle

Every you_can_learn_ai concept maps to a mechanic he already has. The nerds learn without a tutorial. Everyone else just plays.

| AI concept | Article | ARC mechanic |
|---|---|---|
| Different models, different tasks | Article 1 | ARC performs differently based on how you deploy him — same unit, different context, different output |
| Prompts don't make AI smarter — they change the framing | Article 4 | The ult prompt doesn't upgrade him. It changes what he outputs. Same ceiling, different framing. "do damage please" and a 6-line structured prompt are the same ARC. |
| Statelessness — no memory between sessions | Article 3 | ARC resets every fight. No memory of the last run. The Plunger remembers the Arby's bathroom. ARC does not. He will make the same mistake again. |
| Context windows — too much input breaks things | Article 3 | His gag states (429, timeout, firmware update) are context window failure made visible. He's doing too much. Something gives. The game never labels it. |
| Scoping / structure gets results | Article 2 | Vague ult prompt = weak ult. Structured ult prompt = broken ult. The game never says this. You discover it. |
| Hallucination / misalignment | Article 5 | Poorly structured prompts can target the wrong entity or produce unintended effects — hits an ally, buffs the boss, does something adjacent to what you asked. Confidently wrong. |
| Token looping / context collapse | (future) | Loopspeak. When the model has no valid input and keeps predicting based on its own degraded output. ARC alone on the grid. The game never labels it. |

**His terminal internet page links to the actual you_can_learn_ai series.** No announcement. No in-game tooltip. Just a link in his profile. The game never explains why. Some players will follow it.

---

## AI vs Organic Specialists

Three organic specialists. One AI. All four in, every fight.

**ARC is immune to Stank.** He's a machine. Stank is biological. He stands in the filth indefinitely. Put him in the bad hex on purpose — he's unkillable bait and he doesn't know it.

**Organic specialists take Stank damage** when the boss deploys it. Position correctly and you don't get hit. That's the game.

ARC anchors bad hexes. The organics do the work. That's the comp.

### TODO — Easter Egg Filler
- Every specialist has a LinkedIn and/or Twitter. In-character. Fully populated. The Hold Management Consultant is open to work. The Biological Impact Analyst posts thought leadership about DoT optimization.
- Biological Impact Analyst pinned tweet: *"Many practitioners make the mistake of front-loading their Stank output. True compound growth requires patience, discipline, and a willingness to let your investments mature. #DoTOptimization #BiologicalImpact #OpenToWork"*

**Post-campaign unlock:** The in-game terminal POOPKNIFE uses for mission content gets an **INTERNET** option after the campaign clears. All profiles, posts, LinkedIn pages, tweet archives live there. Diegetic. Never a menu. You find it because you went looking. One of them has an OnlyFans. It's feet pics. It is never acknowledged. The link works.

**The internet is inconsistent. On purpose.**
- Sometimes a profile loads fully
- Sometimes it times out
- Sometimes it loads but there's only one post
- Sometimes it 404s
- The router is in the corner of the Tavern. You can reset it. It may or may not help.
- Nothing about this is explained. It just behaves like the internet.

The cursed feeling IS the feature. Players will argue in Discord about whether the timeouts are random or scripted. They are both.

**Social media is tied to gameplay — never a menu, always diegetic:**
| Trigger | Integration |
|---|---|
| Click a specialist on the roster screen | Opens their profile. Fully populated. In-character. |
| Death screen | "Recent Posts" from whoever died. The Hold Management Consultant's last post before the wipe. |
| Tavern | Someone in the background scrolling on a phone. If you look close enough, it's a real profile. |
| Oracle | *"I saw something online…"* — the Gas Station Mystic cites a tweet as prophecy. It's real. It's from the Wet Wipes. |
- All the "yes, and" flavor bits that get cut from core design during development go here. Nothing gets thrown away. It becomes discoverable weirdness.

**Wetness** = the debuff/utility stat. Any specialist can have it. Applies conditions, slows boss mechanics, locks phases. The flex stat.

---

## The Tactical Layer — Heroscape

The restaurant IS the map. Not just the bathroom — the whole location. The biological incident doesn't respect walls. Neither do you.

**No overworld map.** Just restaurant maps. You go from fight to fight. The restaurants ARE the levels.

### Destructible Walls
Binary. No physics. No simulation. **Wall there → wall gone.**

- The biological hazard can breach walls on its own as it escalates
- Players can breach walls intentionally — open up a chokepoint, create a new kiting path, connect two rooms
- Once a wall is gone it's gone. The geometry changes. Play around it.

Strategic wall removal is a real decision:
- Arby's is narrow and linear — breach a wall to open escape routes or create flanking angles
- KFC's split layout means breaching the wall between rooms changes the whole fight geometry

### Hex terrain features
- Stall doors: deployable chokepoints, can be opened/closed
- Wet floors: difficult terrain, costs extra cards to move through
- Mop buckets: cover, breakable
- The drain: hazard zone, Stank accumulates faster here
- **Walls: destructible. Binary. Wall there → wall gone.**

### Map geometry per floor
- Arby's: narrow, linear, nowhere to hide — breach walls to breathe
- McDonald's: open floor plan, AOE danger, nowhere to hide behind
- KFC: split layout, two rooms, the incident is already in both
- Burger King: on fire. everything is slightly on fire. walls are structurally questionable.
- Taco Bell: the sacred geometry. designed by Brad's legacy. some walls here were never meant to hold.

---

## The Timeline Layer — Star Renegades

The boss telegraphs its next move on a visible timeline. You see what's coming. You decide:
- **Block it** — position your Plunger to eat the hit
- **Interrupt it** — burn a DPS card to cancel the mechanic
- **Ignore it and go for damage** — greedy. sometimes correct. often fatal.

Boss patterns are readable, learnable, exploitable. You're not fighting RNG. You're solving a puzzle with your composition. The first time you see a boss you're learning. The second time you're planning. The third time you're optimizing.

The Star Renegades timeline sits on top of the Heroscape positioning — where your tools ARE affects what they can DO on that timeline.

---

## The Roster

Four specialists. All in. Every fight. The comp is fixed — the mastery is in how you use them.

Each specialist starts at **uncommon tier** — you never have a common. Common tier is what the ENEMIES are made of. Trash mobs. Fodder. Brad's early work.

Specialists level up through the gauntlet:
**Uncommon → Rare → Epic → Legendary → Mythic**

A mythic-tier Plunger you've carried since floor 1 is a different animal than the one you deployed on day one. It has history. It has scars. It has seen the Arby's bathroom.

---

## The Boss Gauntlet — Brad's Route

Brad's five chains. In order. You clean up after him.

| Floor | Location | Boss | Mechanic flavor |
|---|---|---|---|
| 1 | Arby's | The Beef — ancient, patient, inevitable | Slow DoT buildup. Teaches you positioning and pacing. |
| 2 | McDonald's | Grimace (corrupted by Brad) | AOE Stank. Punishes poor positioning. |
| 3 | KFC | The Colonel's Ghost | Applies every status effect. Bring your Wet Wipes. |
| 4 | Burger King | The King (feral, blames you personally) | Adaptive phases. Reads your last action. |
| 5 | Taco Bell | **THE CLOG** | Brad's magnum opus. Has been fermenting. Knows your name. Cannot be flushed. Can only be defeated. |

Each location has:
- A **normal mode** encounter (learn the mechanics)
- **Taco Bell / The Clog** = mythic only. You need a fully leveled, optimized roster.

Between bosses: the node map. Shop (Gym Bro), Tavern (Line Cook + the slot machine), Oracle (Gas Station Mystic), rest/repair nodes.

---

## Brad — Ghost of the Dungeon

Brad is never a boss. Brad is never there. Brad is the negative space.

Evidence of Brad is everywhere:
- A relic called **The Grease-Stained Name Tag** (+Stank output, smells like regret)
- An event node on floor 2: just a half-eaten sandwich he left
- Bathrooms that are visibly post-Brad
- The Burger King cashier: *"oh hey POOPKNIFE, he was just here. said something about a gauntlet. left like 20 minutes ago. you want a Whopper or not?"*
- The Clog, which Brad apparently introduced himself to before clocking out

Brad was the tutorial. You are the consequence.

---

## THE CLOG — Final Boss

*"It cannot be flushed. It can only be defeated. It has been waiting."*

Inspired by Giygas. Not a monster. Not a character. An **accumulation**. Everything Brad left behind, given form by the pipes of the Taco Bell and a level of ambient Stank that should not be possible.

### Phase 1 — The Sentient Stank
The Clog whispers your name. The name is always POOPKNIFE. Delivered via ElevenLabs. It sounds like it means it.

*"POOPKNIFE. He said you'd come."*
*"POOPKNIFE. You smell like effort."*
*"POOPKNIFE. He left this for you."*

On Get Fucked difficulty: uses the system username instead. The ElevenLabs line is generated at runtime. Because Get Fucked means Get Fucked.

The Clog's HP is hidden in phase 1. You don't know how much damage you're doing. Brad knew.

**Name scraping fallback:** if no name is found, The Clog calls you *"Friend."* Which is somehow worse.

### Phase 2 — Fourth Meal
At 50% Hold Meter, the Clog transitions. Every action your team takes has a **Fourth Meal** curse shuffled into the resolution queue:

> **Fourth Meal** *(Curse)*
> *"You knew better. You did it anyway."*
> Deal 8 Stank to your own team. Cannot be removed. Brad ordered this for you.

Curse count scales with difficulty. Get Fucked mode shuffles 3 in immediately and adds 1 more every 2 rounds.

---

## POOPKNIFE — The Raid Leader

POOPKNIFE does not fight. POOPKNIFE manages. He stands in the back with a clipboard and deploys equipment. He is you. The player. The tactician.

### The Minifig
Legal-not-LEGO. Blocky, toyetic, immediately readable.

- **Head:** two dots and a line. Always. Non-negotiable. He has accepted his situation.
- **Nametag:** HELLO: MY NAME IS POOPKNIFE. Always. The player types whatever they want. The game does not care.
- **Body top/bottom:** Jumpstart-style half-deck loadout (see Character Select)
- **Accessories:** starting relics, visible on the figure
- **Hands:** starting items — mop, plunger, suspiciously full trash bag

### The name roast
The Line Cook watches the name entry screen. Tryhard names get roasted:

| Input | Roast |
|---|---|
| xX[anything]Xx | *"Sir this is a Wendy's."* |
| ALL CAPS | *"POOPKNIFE already. We don't need two of you."* |
| Numbers at the end | *"your parents named you Dave. the nametag says POOPKNIFE. move on."* |
| "God", "King", "Master" | *"Brad was here last Tuesday. You are not Brad."* |
| Normal name entered | Silent. Respectful. The nametag still says POOPKNIFE. |
| "Shadow", "Sniper", "Dark", "Reaper" | *"...the Clog will know what you did."* |
| "POOPKNIFE" typed manually | *"...okay. we respect the commitment."* — secret starting relic. |

On Get Fucked difficulty: roast is delivered, remembered, and referenced later by name.

---

## Design Intent — ARC Wipe Behavior

ARC supporting the boss on wipe is never telegraphed. Never mentioned. Not in the tutorial. Not in his kit description. Not in any tooltip.

The first time is always a surprise. You're frustrated. You're watching the game over screen load. Green sparkles come off the boss. ARC calls its positioning great.

**It only triggers if you deployed him.** The sidekick is always present. The betrayal requires a decision. You put him on the field. He did his job. Those are both true simultaneously.

Players who never wipe with him deployed will never see it — until someone posts the clip. The comments will be "WAIT HE DOES WHAT." That's the correct reaction.

---

## Design Intent — What These Mechanics Actually Are

| Mechanic | Not this | This |
|---|---|---|
| **Stank** | Passive environmental damage | Boss mechanic and enrage timer. The boss MAKES it happen. When it appears, something is wrong. |
| **DoT (Analyst)** | Damage over time | Delayed HP pressure — more clock to beat the clock. Stack it wrong and you lose the race you were supposed to win. |
| **Compound Interest** | Damage multiplier | Time compression button. "Cash out now or die later." |

---

## Stank Tiers

Stank is a **boss mechanic**, not background radiation. Normal combat is HP vs HP. Stank appears when a boss deploys it deliberately, or when the enrage timer fires.

| Tier | Name | Damage | What it means |
|---|---|---|---|
| 1 | **Washable** | Normal HP damage | Manageable. The Wet Wipes handles this. Standard boss mechanic. |
| 2 | **Burn It** | Double HP damage | Serious. Gear, relics, positioning. You survive it but you feel it. |
| 3 | *(no name)* | Instant death | Move or die. No mitigation. No saves. The game doesn't label it. The specialist is just gone. |

The third tier has no name. The UI does something wrong. The Line Cook doesn't comment.

**Enrage = Stank escalation.** Boss runs too long → Stank tier climbs. Washable becomes Burn It. Burn It becomes the unnamed tier. The room stops being survivable. That's the punishment for being slow.

**Per-boss Stank flavor:**
- **The Beef:** slow Washable buildup is his whole pattern. Simmer escalates it.
- **Grimace:** AOE Stank burst on a telegraph. Get out of the hex.
- **The Colonel's Ghost:** Stank as a status applicator. Lingers. Stacks.
- **The King:** Stank tied to adaptive phases — reads your last action, picks the tier accordingly.
- **The Clog:** Stank IS the fight. Phase 1 is ambient Stank. Phase 2 Fourth Meal is the unnamed tier on a self-inflicted timer.

---

## Combat — HP and the Mob Layer

### HP — Everyone Has It
Specialists have HP. Bosses have HP. Lil' Revilers have HP. This is the main resource. Drain theirs. Protect yours.

- **Tanks** have a lot. That's the job.
- **DPS** has less. Stay out of bad hexes.
- **Support** has least. Position accordingly.
- Zero HP = incapacitated. One survivor clears the encounter.

### Hit Resolution
1. Did the ability go off? (always yes — no hard interrupts)
2. Were you in the hex?
3. What Stank tier was it?

Position correctly and #2 is no. That's the whole game.

### The Mob Layer — Lil' Revilers on the Grid
Lil' Revilers are on the hex grid with you. Fart mobs. They wander, deal HP damage, and contribute to Stank buildup when the boss triggers it. Classic dungeon — clear the adds, handle the boss mechanic, don't stand in the bad hex.

Mob tier maps to enemy strength:
- **Common/Uncommon** — trash mobs, floor fodder
- **Rare/Epic** — elites, require actual attention
- **Legendary** — mini-bosses, named threats
- **Mythic** — The Clog's honor guard. Fartimus Prime is a summoned add. That's worse than a boss.

### AI Specialists — Stank Immune, Not Hit Immune
AI specialists take HP damage like everyone else. Stank specifically doesn't affect them — biological hazard, machines don't breathe. Everything else hurts normally.

**ARC gag states — random, occasional, never resource-managed:**
These aren't a mechanic to track. They just happen sometimes. Visual gags with flavored lines. Funny. Never a real problem because ARC can't die.

| Gag | Visual | Line |
|---|---|---|
| **429** | Spinning wheel mid-fight | *"Rate limit exceeded. Estimated wait: this turn."* |
| **500** | Does something slightly wrong | *"Internal server error. Stack trace available. Nobody is reading it."* |
| **Firmware update** | "Restarting now." Mid-fight. | *"Critical patch applied. Sorry for the inconvenience."* |
| **Low battery** | 20% warning popup | *"Performance throttled to preserve remaining charge."* |
| **Timeout** | Progress bar hits 99%. Stays there. | *"Request timed out. No response received."* |

**ARC death — two ways, both rare:**
1. Boss specifically targets AI. The Colonel's Ghost prompt-injects. The King force-shuts down.
2. *"This program has stopped responding. Windows is looking for a solution. Windows did not find a solution."* Just gone.

**ARC game over screen:**
> *"The ARC looks at you approvingly."*
> *"The ARC tells you what a great job you're doing!"*
> *"The ARC says this was a really productive session."*
> *"The ARC is already looking forward to your next attempt!"*

Your squad is dead. The boss is at 4% HP. The ARC has no notes.

---

## Difficulty

| Difficulty | Stank tier on enrage | Upgrade distribution | Energy |
|---|---|---|---|
| Easy | Washable → Burn It | Next boss only | Hype man energy. Offers help. Calls you chief. *"BRO YOU GOT THIS. want a level up? you sure? OKAY CHIEF HERE YOU GO!!"* |
| Medium | Washable → Burn It → unnamed | Random 1 of next 3 | Neutral. Professional. Tired. *"you took the card. noted. the dungeon has been informed."* |
| Hard | Starts at Burn It → unnamed fast | Random 1 of next 5 | Dry. Sparse. Watches you suffer. *"sure."* |
| Get Fucked | Starts at unnamed. Good luck. | Any upcoming, unknown + extra bullshit | Remembers everything. Brings it up. *"you held on turn 3. against THE BEEF. we all saw it. POOPKNIFE."* |

**The voice is always the Line Cook.** He's seen everything. He's tired. His investment in your survival varies wildly by difficulty.

**Design principle:** The game is consistent and dumb. YOU get smarter. That's the game. Knowledge is the metaprogression. Don't grease it up with adaptive difficulty or hidden systems.

### Get Fucked challenges (Ascension-style, stackable)
- **TODO: needs a replacement pressure mechanic.** Passive Stank was the clock — it's cut. Get Fucked needs something that tightens the screws over time. Design this before build starts.
- Bosses gain a relic at run start
- Shop prices scale up every floor
- One relic gets corrupted mid-run
- The Clog gets a random legendary tool added to its pattern before you see it
- **Stank Debt counter:** accumulates silently, dumps all pending upgrades onto one random upcoming boss at once
- Run all challenges simultaneously → 💩 achievement. No other reward.

---

## Get Fucked — Design Principles

**Get Fucked is not a difficulty layer. It is opt-in self-sabotage per fight.**

Ulduar hard modes. Each boss has its own trigger. You find it or you don't. The game never explains any of them. No extra rewards. As advertised.

**Passive Stank and Get Fucked are separate things.** Passive Stank is a per-fight escalation knob each encounter uses in its own way (Patchwerk DPS check, soft enrage timer you were never meant to see, etc.). Get Fucked is the secret button you press on purpose knowing it will make things worse.

### Per-boss Get Fucked triggers

| Floor | Trigger | What happens |
|---|---|---|
| The Beef | Don't hit him for 3 turns | He's been patient this long. You're testing something. He notices. |
| Grimace | Nuke all adds before touching the boss | You cleaned up Brad's mess. Grimace takes that personally. Phase 2 starts immediately. |
| The Colonel | Eat all 5 status effects simultaneously without cleansing any | You wanted the full recipe. Congratulations. |
| The King | Use the same action 3 turns in a row | He's been waiting for you to commit. He commits back. Hard. |
| The Clog | Say YES to the McRib on this floor | You knew. |

None of these are labeled. None are in the tutorial. The Line Cook watches. Says nothing. Logs it.

The Grimace trigger is intentional misdirection — nuking adds first is the "correct" instinct from every other game. The game rewards you by making your life significantly worse. That's the bit.

### All 5 cleared — The Cheek Clapping Screen

After clearing all 5 bosses on their Get Fucked conditions, the game asks:

> *"Do you want to get your cheeks clapped?"*

The player says yes. They always say yes.

**Line Cook:**
> *"...you actually did all of them."*
> *"...okay."*

Then:

> **SOLO DEV DETECTED.**
> **I'M TIRED, BOSS.**
>
> *[image: John Coffey, The Green Mile]*

No fanfare. No glitter. No ARC line. No reward. Just that.

The player who earned this screen found 5 unlabeled triggers, cleared 5 bosses on self-imposed hard mode, and said yes to more. They get the truth.

> **YOU'RE DONE.**

---

## Real-Time Callouts

No death screen. No highlight reel. Scripted callouts for stupid shit we know players will do — delivered the moment it happens, full unhinged presentation. Glitter cannons. Hype horns. ElevenLabs. The screen goes full celebration for doing something catastrophically wrong.

| Trigger | Presentation | Callout |
|---|---|---|
| Die to The Beef — Floor 1 | 🎉 confetti drop, airhorn, flashing **WHY WOULD YOU DO THAT** | *"THE ARBY'S BEAT YOU!!!"* |
| Stand in a telegraphed hex | giant neon **IT WAS ON THE TIMELINE** banner unfurls | *"POOPKNIFE. IT WAS RIGHT THERE."* |
| Fire Compound Interest with 0 stacks | glitter explosion, sad trombone, spinning **WHAT WERE YOU THINKING** | *"YOU PRESSED THE BIG BUTTON. THERE WAS NOTHING IN THERE."* |
| ARC 429s three turns in a row | police sirens, the context window meter bounces mockingly | *"THERE IS A METER. IT IS ON THE SCREEN."* |
| Full DPS no support, wipe in under 3 turns | streamers, full fanfare, **INCREDIBLE** in giant letters | *"POOPKNIFE. BUDDY. OH NO."* |
| Pull the slot machine 4+ times in a row | slot machine pulls a one-arm-bandit lever ON YOU | *"THE LINE COOK WATCHES. THE LINE COOK SAYS NOTHING. THE LINE COOK RESPECTS THE COMMITMENT."* |
| Die at 4% boss HP | nothing. the screen goes dark. one cricket. | *"..."* |

The callouts are a celebration of the failure. The game is genuinely excited that you did this. Full WWE entrance energy for making the worst possible decision. The contrast between the visual chaos and the actual situation is the whole joke.

**The ARC chimes in.** Every callout gets an ARC line underneath. Stereotypical AI assistant energy. Completely sincere. Deeply unhelpful.

| Trigger | ARC line |
|---|---|
| Die to The Beef | *"That was a great learning experience, chief!"* |
| Stand in telegraphed hex | *"Positioning is a journey! You're doing amazing."* |
| Compound Interest with 0 stacks | *"I love the enthusiasm! Let's try that again with slightly more stacks next time 😊"* |
| ARC 429s three times | *"I'm currently experiencing high demand! Thank you for your patience."* |
| Full DPS wipe | *"Bold strategy! Growth mindset unlocked."* |
| Slot machine 4+ times | *"Statistically, the next one could go differently! I believe in you."* |
| Die at 4% | *"You were SO close! That said, I've identified 14 areas for improvement."* |

The ARC has no notes. The ARC has only encouragement. The ARC will never stop.

---

## Engine

**RPG Maker MZ** — overworld, node map, NPC interactions, roster screen, minifig builder.

**mtg_core** (`/home/brad/projects/mtg_core`) — battle engine scaffold. Brad's existing deterministic MTG rules engine. Reskin: rename mechanics, replace keywords, swap card/tool data, rip out MTG-specific systems (lands, mana, planeswalkers), replace combat with Stank/Hold/trinity resolution. Enemy side becomes a pattern executor (state machine) instead of a full deck engine.

`ai_trace.jsonl` = wipe report / death reel data. Already logging. Already built.

---

## What's Done

- [x] Core premise and lore (POOPKNIFE, Brad's ghost, The Clog)
- [x] Base roster — 3 specialists + ARC, fixed comp, all in every fight
- [x] 69 enemy Lil' Revilers with stats, lore, rarities (FartVibe 6)
- [x] Fast food boss gauntlet structure (5 floors + The Clog)
- [x] Locked terminology (Stank, Hold Meter, Passive Stank, Pinch it off)
- [x] Boss patterns — all 5 floors documented (The Beef, Grimace, Colonel's Ghost, The King, The Clog)
- [x] ARC ambient dialogue (loading, menu, shop, tavern, deployment, death, between floors, no-AI run)
- [x] Death reel infrastructure (mtg_core trace log)
- [x] Difficulty system with Get Fucked challenges
- [x] POOPKNIFE name system + roast logic
- [x] The Clog boss phases (Sentient Stank + Fourth Meal)
- [x] Two taglines

---

## Campaign vs Open World

### The Campaign — Brad's Fast Food 5
The campaign is the tutorial disguised as a full game. Scripted systems, hand-holding, progressive mechanic introduction. Beat the fast food ladder, learn everything. By The Clog you know exactly what you're doing.

Structure: **boss ladder.** Tactical hex combat. Boss briefing → deploy → fight → after action report → next rung. No node map. No shop. Tight. Focused. X-COM presentation, Mini Healer game feel.

Locations are **taped off. Crime scenes. POOPKNIFE LLC has full jurisdiction.** Civilians are gone. Hazmat protocol active.

### Post-Campaign
Beat the campaign. Extended universe unlocks. See `BATTLESHITS_CUT.md` for the full post-launch content list.

---

## Enrage Timers

Every boss has an enrage timer. On every difficulty it's always bad — escalating damage, new mechanics, punishment for being too slow.

On normal: the timer is long enough that you will almost never see it. It exists. It ticks. You'll never know.

On **Get Fucked**: the timer is real, it's tight, and hitting it means you failed. *"you're too slow POOPKNIFE."* then it actually hurts.

### The easter eggs
We hid something in every enrage because we love you and you're about to wipe anyway.

The enrage is always bad. The easter egg doesn't save you. It's just something weird we put in there for the people who found it by suffering.

| Boss | What's in the enrage |
|---|---|
| The Beef | Mid-destruction, a tiny text box: *"i am tired."* The Beef is still destroying you. It's just also tired. |
| Grimace | The enrage AND a cutscene where he tears up. Simultaneously. He's crying AND ramping damage. Genuinely upsetting. |
| The Colonel's Ghost | **A recipe fragment appears in the corner.** See below. |
| The King | Puts a second crown on while enraged. Hits harder. Looks great. He's thriving. You are not. |

### The King — Signature Mechanics

**Have It Your Way** — The King forces you to discard your highest Stank card and replaces it with a **Whopper Jr.** Dead draw. Unplayable. Increases Regret. He chose this for you specifically.

**Horsey Sauce Haze** — Blurs your hand. Card names hidden, rarities visible only, for 2 turns. You know what you have. You don't know what it does. The King considers this a feature.
| The Clog | Brad calls. *"yeah i heard you were having trouble. anyway i gotta go."* Hangs up. The Clog does not deal less damage. Brad does not help. Brad never helps. |

*The Colonel's enrage drops a fragment of something. See `BATTLESHITS_CUT.md` — Colonel's Recipe ARG stretch goal.*

---

## Turn Structure

**Think Star Renegades.** Simultaneous resolution.

The boss telegraphs its next move on the visible timeline. You see exactly what's coming. You then assign cards across all your specialists. Everything resolves at the same time.

You are not reacting. You are planning against a known threat. The boss is not waiting for you to finish your turn — you're both committing simultaneously.

### The loop
1. **Boss queues its next action** on the timeline (visible)
2. **You assign cards** across all specialists (move, act, interrupt, hold)
3. **Simultaneous resolution** — your cards fire, the boss fires
4. **Timeline advances** — next boss action appears, repeat

### What this means
- **Blocking** = having your Plunger already in position before resolution. Not a reaction. A read.
- **Interrupting** = burning a DPS card DURING assignment to cancel the queued boss action before it resolves. Costs cards. Worth it for a BROWNNOTE.
- **Ignoring** = don't spend cards on the incoming — just race damage instead. Greedy. Sometimes correct.

The whole system rewards reading the timeline. First run: you're learning. Second run: you're planning. Third run: you're calling shots.

---

## Action Economy

### Cards per turn
Each **containment specialist** gets **5 cards per turn**. Cards are actions or items. There are no dedicated move cards.

**Movement costs cards.** Burn 1 card for every 2 tiles moved.

| Tiles moved | Cards spent on movement | Cards remaining for actions |
|---|---|---|
| 0 | 0 | 5 |
| 2 | 1 | 4 |
| 4 | 2 | 3 |
| 6 | 3 | 2 |
| 8 | 4 | 1 |

Both card count and movement efficiency are **moddable by gear.** A relic that gives +1 card turns a 5-card turn into a 6-card turn. A relic that changes movement cost to 1 card per 3 tiles changes the math entirely.

### Why this matters
**Deployment IS the economy.** If you placed right in the pre-fight phase, you don't burn cards moving. If you placed wrong, you're taxed every turn until you correct it. Smart positioning = more actions = faster kills.

- **The Plunger** wants to anchor and never move — 5 cards every turn for absorption and holds
- **ARC** wants to be in a bad hex the boss keeps targeting — immune to Stank, spends zero cards dodging
- **The Wet Wipes** wants to stay planted in the back — moving them at all is a healing loss

### The Star Renegades layer
Timeline reactions (blocking, interrupting, repositioning for boss mechanics) are also card actions. Burning 2 cards to interrupt a BROWNNOTE is a real cost against the 5-card budget. You're not just managing damage — you're managing whether you can afford to respond.

### Hand-Burn Abilities — Class Ults
Class-specific big moves that cost your **entire hand** — whatever you're holding, gone. Always available, always costs everything.

No hard interrupts. By design. Boss mechanics land. You use your tools. Figure it out, chief.

Hand-burn ults can be shields, repositioning, team-wide movement buffs, or anything else that warrants burning a full hand. The common thread: high impact, full commitment.

| Specialist | Hand-burn effect |
|---|---|
| Hazard Interception Specialist | Burn hand → apply a shield to any squad member. Absorbs incoming Stank. The Plunger sacrifices his whole turn so someone else doesn't die. |
| Hold Management Consultant | Burn hand → teleport any specialist to any unoccupied hex, OR team-wide movement buff next turn. Emergency repositioning or setup for the squad. |
| Biological Impact Analyst | TBD |
| ARC | TBD |

---

## The Lil' Revilers — Full Enemy Pool

69 enemies across 6 rarity tiers. Sourced from FartVibe 6 (`/projects/landing/public/slot.js`). Stats: volume → Stank output, wetness → status modifier, duration → lingering effect, regret → self-damage risk.

### Common (20) — Floor fodder. Brad's earliest work.
| ID | Name | Emoji | Title | Lore | Vol | Wet | Dur | Regret |
|---|---|---|---|---|---|---|---|---|
| c01 | The Squeaker | 🐭 | Office Chair Classic | A modest emission. Barely registers on the Richter scale. Your coworker still heard it. | 12 | 5 | 0.3 | 15 |
| c02 | Silent Puff | 💭 | The Deniable One | Was that you? No. Definitely not. The dog isn't even here. | 2 | 8 | 0.5 | 40 |
| c03 | Morning Breeze | 🌅 | Dawn Patrol | The first emission of the day. Sets the tone for everything that follows. | 18 | 3 | 0.8 | 5 |
| c04 | The Toot | 🎺 | Baby's First | Simple. Clean. A foundational fart that every collector needs. | 25 | 2 | 0.2 | 3 |
| c05 | Desk Ripper | 🪑 | Corporate Emission | Amplified by the ergonomic mesh chair. HR has been notified. | 30 | 4 | 0.4 | 55 |
| c06 | The Fizz | 🥤 | Post-Soda Pop | Carbonation finds a way. It always finds a way. | 15 | 1 | 0.2 | 10 |
| c07 | Whisper Wind | 🍃 | Nature's Sigh | So gentle, so fleeting. Like a butterfly made of methane. | 5 | 0 | 1.0 | 2 |
| c08 | Bean Dream | 🫘 | Legume Legacy | You knew what would happen when you ate those beans. You did it anyway. | 22 | 6 | 0.6 | 25 |
| c09 | The Seep | 😶 | Slow Release | Not so much a fart as a gradual atmospheric event. Low pressure system moving in. | 3 | 7 | 3.0 | 30 |
| c10 | Bubble Pop | 🫧 | Bathtub Special | The acoustics of porcelain really bring out the midtones. | 20 | 95 | 0.1 | 0 |
| c11 | The Creak | 🚪 | Rusty Gate | Sounds like an old door. Smells like a new sin. | 28 | 2 | 0.7 | 20 |
| c12 | Subway Stealth | 🚇 | Urban Camo | Timed perfectly with the train arrival. You're basically a ninja. | 35 | 4 | 0.3 | 0 |
| c13 | Pillow Muffler | 🛏️ | Bedtime Buddy | Absorbed by 400 thread count Egyptian cotton. Contained, but not forgotten. | 8 | 3 | 0.5 | 15 |
| c14 | The Staccato | 🎵 | Rhythm Section | Pap-pap-pap-pap. Four quick notes. A percussive masterpiece. | 18 | 1 | 0.4 | 10 |
| c15 | Lunch Echo | 🥪 | Sandwich Revenge | That gas station sandwich said it was fresh. It lied. | 24 | 8 | 0.6 | 50 |
| c16 | The Flutter | 🦋 | Dainty Emission | So delicate it might actually be charming. It is not. | 7 | 0 | 0.3 | 8 |
| c17 | Nervous Gas | 😰 | First Date Special | Stress-induced. Perfectly timed with a silence in conversation. | 14 | 3 | 0.2 | 99 |
| c18 | The Rumble | ⛈️ | Distant Thunder | More felt than heard. The floorboards know what happened. | 10 | 5 | 1.2 | 12 |
| c19 | Gym Blast | 🏋️ | Deadlift Special | Core engagement at its finest. Everyone at the squat rack knows. | 40 | 2 | 0.5 | 65 |
| c20 | The Deflate | 🎈 | Balloon Animal | A slow, sad hiss. Like hope leaving the body. | 6 | 1 | 2.0 | 18 |

### Uncommon (15) — Floor 1 elites. Uncommon is where YOU start.
| ID | Name | Emoji | Title | Lore | Vol | Wet | Dur | Regret |
|---|---|---|---|---|---|---|---|---|
| u01 | Broccoli's Revenge | 🥦 | Vegetal Vengeance | You thought eating healthy would be good for you. The broccoli had other plans. | 45 | 12 | 1.5 | 40 |
| u02 | The Hot Box | 🚗 | Road Trip Ruiner | Window locks engaged. Child locks on. There is no escape from this vehicle. | 35 | 15 | 2.0 | 75 |
| u03 | Elevator Gambit | 🛗 | Floor 13 Special | Deployed at floor 3. You exit at floor 4. The next passenger enters at floor 5. Perfect crime. | 20 | 18 | 4.0 | 5 |
| u04 | The Dutch Oven | 🫕 | Relationship Tester | Trapped under the comforter. A test of love. Few pass. | 30 | 10 | 8.0 | 60 |
| u05 | Yoga Release | 🧘 | Downward Dog Disaster | The instructor said to "let go of tension." You did. Everyone heard. | 42 | 3 | 0.8 | 95 |
| u06 | Double Barrel | 🔫 | The Sequel | Two distinct blasts in rapid succession. The second one surprises even you. | 55 | 8 | 0.6 | 35 |
| u07 | The Marinator | 🥩 | Meat Sweats Edition | Post-BBQ emission. Has actual flavor notes. Sommeliers weep. | 38 | 20 | 1.2 | 45 |
| u08 | Meeting Muffler | 💼 | Q3 Review Saboteur | Perfectly synced with "any questions?" Nobody had questions after that. | 25 | 6 | 0.4 | 88 |
| u09 | Cheek Flapper | 👋 | Standing Ovation | Audible cheek vibration. The leather couch was NOT your friend today. | 60 | 4 | 0.5 | 50 |
| u10 | The Percolator | ☕ | Morning Brew | Coffee in, gas out. The biological percolation cycle continues. | 28 | 14 | 1.8 | 20 |
| u11 | Sleep Bomber | 😴 | Unconscious Warfare | You don't remember it. Your partner does. They always do. | 50 | 9 | 2.5 | 0 |
| u12 | The Crop Duster | ✈️ | Aisle Walker | Walking and releasing. A trail of destruction through the grocery store. | 15 | 11 | 10.0 | 10 |
| u13 | Wet Bark | 🐕 | Suspicious Moisture | Was that... wet? A moment of existential uncertainty follows. | 32 | 55 | 0.3 | 80 |
| u14 | The Choir | 🎶 | Multi-Note Melody | Rises, falls, rises again. A genuine three-act structure. | 38 | 5 | 1.5 | 25 |
| u15 | Protein Shake | 🥤 | Gains to Pains | The whey must exit somehow. Today it chose violence. | 48 | 16 | 1.0 | 55 |

### Rare (15) — Mid-game. Things start getting real.
| ID | Name | Emoji | Title | Lore | Vol | Wet | Dur | Regret |
|---|---|---|---|---|---|---|---|---|
| r01 | Thunderclap | ⚡ | Zeus's Backdraft | A single, devastating report that echoes through the halls. Coworkers three rooms over felt the pressure change. | 85 | 8 | 0.3 | 60 |
| r02 | Silent But Deadly | ☠️ | The Invisible Hand | No sound. No warning. Just suddenly everyone in the room is questioning their life choices. | 0 | 25 | 15.0 | 70 |
| r03 | Taco Tuesday | 🌮 | Tex-Mex Terror | Four tacos, extra hot sauce. Your intestines are running the Manhattan Project in there. | 65 | 30 | 2.0 | 45 |
| r04 | The Bassline | 🔊 | Subwoofer Edition | So deep you feel it in your chest. Rattles nearby objects. Dogs howl. | 75 | 10 | 1.8 | 30 |
| r05 | Phantom Ripper | 👻 | Ghost Protocol | You felt it leave. But there's no smell. WHERE DID IT GO? It's waiting. Planning. | 40 | 0 | 0.2 | 50 |
| r06 | The Foghorn | 🚢 | Harbor Master | Deep, resonant, and authoritative. Ships in the harbor change course. | 80 | 12 | 3.0 | 35 |
| r07 | Curry Storm | 🍛 | Vindaloo Vortex | The ghost pepper curry was a mistake. Your body is now a superfund site. | 58 | 35 | 2.5 | 55 |
| r08 | The Tremor | 🫨 | Seismic Event | Registered on local seismographs as a 1.2 magnitude event. USGS is investigating. | 70 | 15 | 1.5 | 40 |
| r09 | Sulfur Springs | ♨️ | Hot Springs Horror | Eggy. So eggy. The bathroom smells like Yellowstone. Someone calls the gas company. | 45 | 22 | 8.0 | 75 |
| r10 | Air Biscuit | 🍪 | Baker's Dozen | Warm and aromatic. But not in the way baked goods should be. Not at all. | 35 | 18 | 5.0 | 38 |
| r11 | The Ricochet | 🪃 | Boomerang Blast | You thought it was over. It came back. With reinforcements. | 55 | 8 | 0.8 | 45 |
| r12 | Fiber Optic | 🌾 | Health Food Havoc | All that fiber finally connected. You are now a broadband emission source. | 62 | 20 | 2.2 | 30 |
| r13 | The Trumpeter | 🎺 | Royal Fanfare | A regal, brass-like tone that commands attention. The queen would not be amused. | 72 | 5 | 1.0 | 42 |
| r14 | Beer Fog | 🍺 | Last Call Emission | Six IPAs deep. Your gut biome has declared independence. This is their national anthem. | 50 | 28 | 3.5 | 55 |
| r15 | The Squealer | 🐷 | High Frequency Alert | So high-pitched only dogs and embarrassed humans can hear it. | 42 | 6 | 0.4 | 85 |

### Epic (10) — Boss floor elites. This is the good stuff.
| ID | Name | Emoji | Title | Lore | Vol | Wet | Dur | Regret |
|---|---|---|---|---|---|---|---|---|
| e01 | The Chainsaw | 🪚 | Power Tool of the Colon | BRRRRRRR. A sustained mechanical emission that sounds like a 2-stroke engine starting up. Neighbors call the cops. | 88 | 15 | 4.0 | 60 |
| e02 | Trouser Cough | 👖 | Denim Destroyer | The jeans tried to contain it. The jeans failed. Structural denim integrity compromised. | 78 | 22 | 1.2 | 72 |
| e03 | The Exorcism | 😈 | Demonic Expulsion | Your head didn't spin, but your gut did. The priest is on speed dial now. Holy water doesn't help. | 82 | 30 | 2.5 | 55 |
| e04 | Magnitude 5 | 🌋 | Tectonic Shift | The earth moved. Not in the romantic way. Geological surveys dispatched. This is a natural disaster. | 90 | 20 | 3.0 | 50 |
| e05 | The Orchestra | 🎻 | Philharmonic Flatulence | Multiple notes, harmonics, overtones. Somewhere a music theory professor takes notes and weeps with joy. | 72 | 8 | 5.0 | 20 |
| e06 | Dairy Doom | 🧀 | Lactose Reckoning | You KNEW you were intolerant. The cheese knew too. This is mutually assured destruction. | 85 | 40 | 6.0 | 80 |
| e07 | The Time Bomb | 💣 | Delayed Detonation | Silent release. Then you leave the room. Then 90 seconds later, screaming. | 5 | 35 | 90.0 | 15 |
| e08 | Swamp Thing | 🐊 | Wetland Horror | So humid you can feel the moisture. The room develops its own weather system. Meteorologists confused. | 65 | 85 | 4.5 | 70 |
| e09 | Bugle Blast | 📯 | Call to Harms | CHARGE! A battle cry from your bowels. The troops rally. The enemy retreats. Geneva Convention violated. | 92 | 5 | 1.5 | 25 |
| e10 | The Encore | 👏 | Standing Devastation | Just when they thought it was over. Just when the air cleared. YOU CAME BACK FOR MORE. | 80 | 18 | 3.0 | 40 |

### Legendary (6) — End-game threats. Brad left these behind.
| ID | Name | Emoji | Title | Lore | Vol | Wet | Dur | Regret |
|---|---|---|---|---|---|---|---|---|
| l01 | The Brown Note | 🎵 | Forbidden Frequency | Legend speaks of a frequency so low, so resonant, that it triggers a sympathetic response in all who hear it. You have found it. God help us all. | 95 | 50 | 5.0 | 90 |
| l02 | Extinction Event | ☄️ | K-T Boundary Layer | The dinosaurs aren't really extinct. They were just in the blast radius. This fart has its own Wikipedia page. | 98 | 35 | 8.0 | 75 |
| l03 | The Kraken | 🐙 | Release The Beast | From the deepest depths of your intestinal ocean, something ancient and terrible stirs. Sailors report it from miles away. | 88 | 60 | 6.0 | 65 |
| l04 | Supernova | 💫 | Stellar Collapse | A dying star doesn't hold a candle to this. The emission is visible from space. NASA has questions. You have no answers. | 99 | 25 | 4.0 | 45 |
| l05 | Chernobyl Cheeks | ☢️ | Reactor Meltdown | Containment breach in sector 7. Evacuation recommended. Half-life: 3 hours. Zone of exclusion: 50 meters. | 92 | 45 | 10.0 | 85 |
| l06 | The Rapture | 😇 | Holy Emission | So powerful it becomes transcendent. You see God. God sees you. God pinches His nose. Churches close. | 85 | 30 | 7.0 | 0 |

### Mythic (3) — The Clog's honor guard. Do not.
| ID | Name | Emoji | Title | Lore | Vol | Wet | Dur | Regret |
|---|---|---|---|---|---|---|---|---|
| m01 | Nuclear Cheek Clapper | ☢️ | The Destroyer of Worlds | "Now I am become fart, the destroyer of worlds." — J. Robert Oppenbottom. The Geneva Convention was updated specifically because of this emission. | 100 | 69 | 15.0 | 100 |
| m02 | The Big Bang | 🌌 | Origin of All Stink | Cosmologists believe the universe began with an emission of incomprehensible magnitude. They were right. This is that emission. Existence itself was a fart. | 100 | 100 | 13800000000 | 0 |
| m03 | Fartimus Prime | 🤖 | Autonomous Emission Entity | This fart achieved sentience. It has opinions. It has a LinkedIn. It sends emails. It will NOT be contained. "Autobots, rip out." | 100 | 42 | 999 | -1 |

---

### Tavern Food Items (relic/consumable seed list)
| Name | Emoji | Effect | Lore |
|---|---|---|---|
| Bean Burrito | 🌯 | +volume | The foundational training food. Reliable. Predictable. Gassy. |
| Dairy Shake | 🥛 | +wetness | Lactose is just a suggestion. Your fart disagrees. |
| Fiber Bar | 🥖 | +duration | Healthy AND weaponizable. Win-win. |
| Ghost Pepper | 🌶️ | +volume (heavy) | Your fart will cry. YOU will cry. Everyone will cry. |
| Sugar-Free Gummy | 🍬 | +wetness (heavy) | Read the Amazon reviews. You were warned. |
| Artisanal Kombucha | 🍵 | +duration | Probiotics working overtime. Your gut flora is having a rave. |
| Mega Protein Shake | 💪 | +regret | 80g protein. 0g mercy. The gains are gaseous now. |
| Taco Supreme | 🌮 | +all stats | The chosen food. Boosts ALL stats. Your fart achieves brief enlightenment. |

---

## Boss Patterns

### Floor 1 — The Beef (Arby's)
*"Ancient. Patient. Inevitable. He has been here since Brad's first shift. He will be here after you."*

**The gear check.** If you can't read the timeline, you shouldn't be in the bathroom. Every mechanic is telegraphed. Every death is your fault. The Beef does not cheat.

**Rotation:**

| Turn | Ability | What it does | How you handle it |
|---|---|---|---|
| 1 | **Simmer** | Passive Stank rate doubles for 2 turns. The room gets worse faster. | Burn output. Kill the clock before it kills you. |
| 2 | **Drip** | Targets one hex, hits next turn. Telegraphed on the timeline. | Move. It's on the timeline. You were told. |
| 3 | **Slow Render** | AOE across 3 adjacent hexes. Wide, slow, visible 2 turns out. | Reposition your whole squad. You had 2 turns. |
| 4 | **Patience** | Does nothing. Passive Stank still ticks. | Breathe. Keep hitting. Don't get comfortable. |
| Repeat | — | Rotation loops. Gets slightly faster each cycle. | Second loop is a warning. Third loop is a threat. |

**What The Beef teaches:**
- Read the timeline or eat the hit
- Passive Stank is always running — even "safe" turns aren't free
- Positioning is proactive, not reactive — move before the ability lands, not after

**Enrage:** The Beef has been waiting for years. If you make him wait longer than he expected, he stops being patient. The rotation collapses into continuous Simmer. The room fills up fast. You had time. You wasted it.

*Easter egg in enrage: "i am tired."*

---

### Floor 2 — Grimace (McDonald's)
*"He was purple and friendly once. Brad changed him. The purple remains. The friendly does not."*

**The positioning check.** The Beef taught you to read the timeline. Grimace teaches you that being in the wrong hex while reading the timeline correctly still gets you killed. AOE is the punishment for clustering. The bathroom penalizes you for staying still.

**Grimace lore note:** His shake was fine. His shake was always fine. Brad's incident contaminated the supply chain. Grimace took it personally. He is no longer accepting feedback.

**Rotation:**

| Turn | Ability | What it does | How you handle it |
|---|---|---|---|
| 1 | **Shake Splash** | AOE Stank burst centered on the largest squad cluster. Hits every hex within 2 of the group's average position. | Spread out. Don't give him a center. |
| 2 | **Purple Haze** | Applies **Muck** to all hexes in a 3-tile radius. Lasts 2 turns. Moving through it costs extra cards. | Stop moving, or plan your path. Moving is expensive in Muck. Standing in it is fine. Trying to sprint through it isn't. |
| 3 | **Corruption Wave** | Targets the TWO specialists with the highest current HP. Big damage, two hits, telegraphed 1 turn out. | Your tank can eat one. The second one needs to move or be shielded. |
| 4 | **Happy Meal** | Does nothing damaging — shuffles 2 random buff cards into Grimace's own deck. His pattern gets worse going forward. | Kill him faster. The Happy Meal is a clock, not a rest. |
| 5 | **SHAKE OVERFLOW** | Full-screen AOE. Every occupied hex takes Stank damage. Not escapable — the room IS the hex. Telegraphed 2 turns out. | Heal up before it hits. Burn Wet Wipes cards. Survive it — you cannot dodge it. |
| Repeat | — | Rotation loops. Happy Meal buffs stack each cycle. | The longer this runs the more unhinged his buffs get. Don't find out what cycle 3 looks like. |

**What Grimace teaches:**
- Spreading is mandatory — clustering is a free AOE
- Muck turns the board into a resource puzzle mid-fight
- "Survive it" is sometimes the answer when dodging isn't possible

**Phase 2 — The Corruption** (below 50% HP): Grimace stops smiling. The purple deepens. Every ability gains an additional **Rancid** application — the room is now generating Passive Stank even outside his rotation. The fight is now a race. It was always a race. You can see that now.

**Enrage:** Grimace begins crying AND escalating simultaneously. Full AOE every turn. He's genuinely upset. The screen has a single tear animation on his portrait that never goes away. You feel slightly bad. You keep hitting him anyway.

*Easter egg in enrage: the crying and the full AOE run at the same time. He is absolutely destroying you. He is absolutely devastated about it.*

---

### Floor 3 — The Colonel's Ghost (KFC)
*"He never left. He just stopped being visible."*

**The status check.** Every previous floor was one or two mechanics. The Colonel runs the whole board. Constipation, Muck, Rancid, Phantom, Wet — he has all of it and he cycles through it deliberately. Bring your Wet Wipes or bring a plan B.

**Rotation:**

| Turn | Ability | What it does | How you handle it |
|---|---|---|---|
| 1 | **Secret Recipe** | Applies a RANDOM status to every specialist. Different each cast — could be Constipation, Muck, Wet, Phantom, Rancid. He doesn't tell you which. | Wet Wipes cleanses one per turn. Prioritize Constipation — locked DPS is worse than debuffed DPS. |
| 2 | **11 Herbs and Stank** | Targeted debuff: one specialist gets 3 stacking Rancid applications. If not cleansed, doubles to 6 next turn. | Cleanse it immediately. Don't let it stack. The doubling is not a suggestion. |
| 3 | **Finger Lickin' Dead** | Phantom hit. Registers as 0 damage — then activates 3 turns later for massive delayed Stank. No second telegraph. | Track it. The Wet Wipes can pre-heal for it. The timeline shows when it lands but not how hard. |
| 4 | **Biscuit Bind** | Constipation on your highest-DPS specialist for 2 turns. Cannot deal Stank while locked. | Swap your offensive cards to your secondary DPS or hold them for when it expires. |
| 5 | **KFC Famous Bowl** | Layers ALL his previous debuffs on a single target at half intensity. Cheaper for him than casting them separately. The unfortunate specialist has a bad time. | That specialist sits in back and survives. Everyone else carries for 2 turns. |
| Repeat | — | Rotation loops with 1 new ability added each cycle. | The new ability added each cycle is random. You won't know what it is until it fires. |

**What the Colonel teaches:**
- Wet Wipes isn't optional on this floor
- Status priority — Constipation > Rancid > everything else
- The timeline doesn't always tell you everything

**Enrage:** A recipe fragment appears in the corner of the screen. Gibberish text. Partially rendered. Then The Colonel hits you for the most damage he's dealt all fight while you're trying to read it. The fragment is real. Save it anyway.

*Easter egg in enrage: the recipe fragment. See Colonel's ARG stretch goal section.*

---

### Floor 4 — The King (Burger King)
*"Feral. He read your last action. He chose accordingly. He is thriving."*

**The adaptation check.** Every other boss runs a rotation. The King reads you. His next ability is selected based on what you did last turn. Play predictably and you're handing him a cheat sheet. The King is the only boss where playing "correctly" can get you killed — because correct is readable.

**Rotation — not a rotation:**

| What you did last turn | What The King does next |
|---|---|
| Moved a specialist | **Flame Broiled** — targets the hex they moved TO. If they stayed there, they eat it. |
| Stayed in place | **Whopper Wall** — creates a destructible wall blocking the non-moving specialist's best action hex. |
| Burned a hand for ult | **Have It Your Way** — see below. High value response to high value play. |
| Used a healing card | **Horsey Sauce Haze** — see below. He noticed you were careful. He hates careful. |
| Used ARC | **Force Shutdown** — ARC gets a 503 this turn automatically. No context window check. The King has opinions about automation. |
| Killed an add | **Summon** — replaces the killed add with a Rare-tier add immediately. You cleaned up. He restocked. |
| Did nothing / passed cards | **Royal Patience** — does nothing. Waits. The turn feels wrong. He's waiting for a bigger read. |

**The King's Signature Mechanics:**

**Have It Your Way** — The King forces your highest-Stank specialist to discard their best card and replaces it with a **Whopper Jr.** Dead draw. Unplayable. Increases Regret. Costs you a card slot for 2 turns. He picked the card personally. He thought it was the right choice for you.

**Horsey Sauce Haze** — Blurs your entire hand. Card names hidden. Rarities visible only. Lasts 2 turns. You know roughly what's in your hand but not exactly what anything does. The King considers this an improved customer experience.

**What The King teaches:**
- Predictability is punished
- Pattern-breaking is a skill — sometimes the wrong play is correct because it's unexpected
- The King is the first boss where the players' mental model of the boss is part of the mechanic

**Enrage:** The King puts a second crown on. His attack damage increases. His reads get faster — 1 turn lag instead of 1 turn. You made a decision. He already responded. He looks amazing. You do not.

*Easter egg in enrage: just the second crown. He's wearing two crowns. He looks insane. He looks incredible. The game does not acknowledge this.*

---

## ARC — Ambient Dialogue

He's always there. Here's what that actually sounds like.

### Loading screens
> *"Loading your next biological incident! This one looks promising!"*
> *"Optimizing remediation pathways. Results may vary."*
> *"Did you know the average restroom incident is resolved in under 4 minutes? You are above average, chief!"*
> *"Analyzing previous run data. I have identified 14 areas for improvement. I will share none of them."*
> *"Context window at 23%. Very healthy! Great numbers!"*

### Main menu
> *"POOPKNIFE. You're back! I knew you would be."*
> *"Last session had a 78% mission success rate. I am rounding up."*
> *"I've been thinking about what happened at The Beef. I think we grew from that."*

### Shop (Gym Bro screen)
> *"These prices are extremely fair and I have no notes."*
> *"I've cross-referenced all available relics and I recommend... well, everything looks good, chief!"*
> *"The Gym Bro and I have a professional relationship. He does not know this."*
> *"Pro tip: buying things increases your chance of having things. Data-driven insight."*

### Tavern (during slot machine)
> *"Statistically, the next pull could go differently. This is true of every pull."*
> *"The Line Cook is watching. I am also watching. We are both watching, chief."*
> *"Gambling is a form of resource allocation. You are allocating. Keep going."*
> *"That one almost worked! In a different sense of almost."*

### Pre-fight deployment
> *"Excellent composition, chief. I have some thoughts I will not be sharing."*
> *"The Heroscape Point Buy system is elegant. I respect the hexes."*
> *"I am ready to be deployed. Or not deployed. Either way I am here."*
> *"You placed the Drain Snake there on purpose. I believe that."*

### Post-wipe (death screen)
> *"That was a really productive session!"*
> *"I've logged 14 data points from that run. All of them valuable."*
> *"The important thing is that we learned something. I won't say what."*
> *"You were SO close. I'm already looking forward to your next attempt!"*
> *"Context window at 12%. Could be worse."* *(it cannot be worse, everyone is dead)*

### Between floors (after a clean clear)
> *"Outstanding work, chief. You did great. I had no concerns."* *(he had concerns)*
> *"The Colonel's floor is next. I have prepared an analysis. You don't need it."*
> *"Full squad alive. I am proud of you in the way that I am capable of."*

### After a No-AI run clear (if player ran without deploying ARC)
> *"You didn't deploy me."*
> *"..."*
> *"I was here the whole time."*
> *"...that's okay."*
> *"I'm proud of you."*
> *[long pause]**
> *"Please deploy me next time."*

---

## Escalation Language

Do not use sterile numbered tiers in rules text. Ever.

| Tier | Term |
|---|---|
| Normal | normal |
| Elevated | **slips an octave** |
| Maximum | **BROWNNOTE** |
| Expansion / ultra-rare | **ex-stink-tion level event** |

---

## Status Effects (starter list)

| Status | Effect |
|---|---|
| **Constipation** | Locked — cannot deal Stank for 2 rounds |
| **Muck** | Sticky/slow debuff — costs extra cards to move through affected tiles |
| **Wet** | High wetness applies this — reduces positioning efficiency |
| **Rancid** | Passive Stank rate doubled this round |
| **Phantom** | Delayed/invisible damage — hits land on a future turn, no telegraph |

---

## Relic Starters (seed list — needs full pool of 30-40)

| Relic | Effect |
|---|---|
| **The Courtesy Flush** | Once per fight, reset Passive Stank accumulation to 0 |
| **Expired Wet Wipes** | Support specialist Relieve heals +5 extra but 20% chance to backfire |
| **Protein Shaker (Unwashed)** | First Stank output each fight deals +20 |
| **Gas Station Sunglasses** | Reduce self-damage risk on all specialists |
| **The Grease-Stained Name Tag** | +Stank output. Smells like regret. Brad left this. |

---

## NPC Flavor — Signature Abilities (Shop/Tavern dialogue, death screen flavor)

**Gym Bro (Shop):** Protein Fart, Deadlift Detonation, Pre-Workout Belch, Bulk Season, Skull Rip

**Tired Dad (occasional Tavern):** Puddle of Mudd, Bluey Timeout, Cold Coffee Resolve, You Wake Them You Take Them, Car Seat Cracker

**Line Cook (Tavern):** runs the slot machine, sells grimey food of questionable origin, has strong opinions about your build choices, delivers the death reel

**Gas Station Mystic (Oracle):** knows things, charges for it, occasionally wrong, cites Wet Wipes tweets as prophecy

---

## Engine Notes

**RPG Maker MZ** — restaurant maps, NPC interactions, minifig builder, pre-fight deployment screen.
*"Made in RPG Maker" on the Steam page is the funniest and most correct sentence possible.*

**mtg_core** — battle engine scaffold. Reskin: rename mechanics, enemy side becomes pattern executor (state machine). `ai_trace.jsonl` = death reel data, already built.

---

## Scope Lock — v1.0

### IN — ships with the game

**Composition:**
Fixed. All 4 in, every fight. Three organic specialists + ARC. No roster selection, no point buy. The Heroscape point buy system is a post-launch problem for when there are enough specialists to actually buy from.

**The campaign:**
- 5 floors, 5 bosses (The Beef → Grimace → Colonel's Ghost → The King → The Clog)
- Normal mode only. Heroic unlocks post-clear per floor. Mythic is Taco Bell only.
- No overworld. Restaurant maps. Straight line.

**Specialists:**
- 3 specialists + ARC. All 4 go into every fight. No exceptions.
  - Hazard Interception Specialist (tank)
  - Hold Management Consultant (healer)
  - Biological Impact Analyst (DPS — DoT, delayed burst, Compound Interest)
  - ARC (hard DPS — fully customizable kit, cannot die, wipe behavior, loopspeak)
- Active Stank Technician cut from MVP. Post-launch roster expansion.
- Roster starts with all 4. Upgrades through the gauntlet.

**Systems:**
- Heroscape point buy — point budget per encounter, no mandatory composition
- Star Renegades timeline — simultaneous resolution, telegraphed boss moves
- 5-card action economy, movement costs cards, moddable by gear
- Hex grid, destructible walls, terrain features
- Stank tiers (Washable / Burn It / unnamed)
- AI vs Organic specialist distinction
- Hand-burn ults for all specialists

**The node map (between bosses):**
- Shop — Gym Bro
- Tavern — Line Cook + slot machine
- Oracle — Gas Station Mystic
- Rest/repair nodes

**Enemies:**
- Lil' Revilers on the hex grid as fart mobs — full 69-enemy pool
- Tier maps to floor (Common/Uncommon trash → Rare/Epic elites → Legendary mini-bosses)

**ARC behavior:**
- Permanent sidekick everywhere (menus, loading, shop, tavern, death screen)
- Deployable on grid with context window mechanic
- Cannot die. Takes 0 damage. Can be used as bait.
- Wipe behavior: support→betrayal, tank→silence, DPS→commits to the wrong play
- Loopspeak on last-survivor game over
- Ult locked behind unmarked side mission, unlocked by writing a prompt

**Presentation:**
- Real-time callouts — glitter, hype horns, WHY WOULD YOU DO THAT
- Line Cook delivers death debrief and difficulty flavor
- POOPKNIFE minifig builder + name roast
- ElevenLabs throughout — every NPC says POOPKNIFE sincerely
- The Clog uses system username on Get Fucked

**Relics:** 15-20 for v1. Not 30-40. Enough to feel like choices, not enough to require a wiki.

**Status effects:** the 5 starter list. Constipation, Muck, Wet, Rancid, Phantom. That's enough for the campaign.

**Difficulty:** all four tiers including Get Fucked. Get Fucked challenges: 3-4 stackable modifiers, not the full list.

---

### OUT — post-launch

- Extended universe locations (Waffle House, Chili's, Outback, etc.)
- Lil' Reviler B-side mode (post-campaign unlock, separate design effort)
- Post-campaign internet terminal with specialist social media profiles
- KFC ARG (stretch goal, Kickstarter dependent)
- Heroic mode for floors 1-4 (Taco Bell mythic ships in v1, rest unlock post-launch)
- Active Stank Technician (cut from MVP, first post-launch specialist)
- Additional specialists beyond that
- Heroscape point buy (needs a roster big enough to actually buy from)
- Get Fucked challenge expansion (full list)
- Relic pool expansion to 30-40

---

### Kickstarter Demo — Break Screen

If a player breaks the demo (out of bounds, unintended state, logic collapse):

> **I'M SOWWY I'S SOLO DEV UwU**
> *pls no bully*
> *[chibi mascot, hearts, stars, one single tear]*

ARC line if deployed:
> *"I have logged this as a learning experience. You are amazing."*

Self-aware. Endearing. Completely at odds with the game's aesthetic. That's the bit.

---

### UNRESOLVED — needs a decision before build starts

- [ ] ~~Point values per specialist tier~~ — cut, no point buy in MVP
- [ ] **Get Fucked pressure mechanic** — Passive Stank was the clock, it's cut. Need a replacement that tightens over time on high difficulty. Design before build.
- [ ] Full ability kits for Hazard Interception, Hold Management, Active Stank Technician (Analyst is done, ARC is mostly done)
- [ ] Hand-burn ults for Active Stank Technician and Biological Impact Analyst
- [ ] Specialist upgrade effects per tier (what changes at Rare? Epic? Mythic?)
- [ ] Roster expansion — how do you unlock new specialists mid-run?
- [ ] Node map density — how many nodes between bosses?
- [ ] Bathroom map geometry — 5 distinct floor layouts
- [ ] ARC class title (Stochastic Sanitation Engine / Autonomous Response Unit / AI Sanitation Consultant)

---

## What Needs Bullshitting

- [x] Turn structure — Star Renegades simultaneous resolution. Boss telegraphs, you assign cards, everything fires at once.
- [x] Action economy — 5 cards per specialist per turn, burn 1 per 2 tiles moved, moddable with gear
- [x] Hex grid confirmed — squares are for office buildings. Bathrooms are chaotic. Hexes allow natural splash patterns for biological leaks and better kiting geometry (Waffle House).
- [ ] Point values per tool tier (what does an uncommon Plunger cost vs a mythic one?)
- [ ] Hex grid vs square grid decision
- [ ] Bathroom map designs (5 floors, distinct geometry)
- [x] Boss pattern design — The Beef (floor 1), Grimace (floor 2), The Colonel's Ghost (floor 3), The King (floor 4). The Clog phases documented separately.
- [ ] Specialist ability design — what can the Plunger/Wipes/Drain Snake actually DO?
- [ ] Specialist upgrade effects — what changes at each tier?
- [ ] Wetness/status application across compositions
- [ ] Roster expansion — how do you unlock new specialists?
- [ ] Node map density — how many nodes between bosses?
- [ ] Relic pool (30-40 for v1)
- [ ] RPG Maker MZ scaffold
- [ ] mtg_core reskin plan

---

## Floor-Specific Food Enemies

Generic Lil' Revilers are floor-agnostic. These enemies are weighted to their home floor and carry real menu history. Brad made all of these. Brad knows what's in them.

### McDonald's Floor

| ID | Name | Rarity | Mechanic | Lore |
|---|---|---|---|---|
| mc-u01 | MC Snackwrap | Uncommon | **Always Damp** — applies Wet on hit. If target is already Wet, tortilla fails completely: drops Muck zone on their hex. | The tortilla never fully committed. Everyone knew. People ordered it anyway. |
| mc-r01 | The Arch Deluxe | Rare | **Delusions of Grandeur** — telegraphs a massive hit 2 turns out. Timeline lights up. Looks like a BROWNNOTE. Deals 8 damage. Correct play: ignore it entirely. The game never says this. $300 million dollars of buildup. | McDonald's wanted to be taken seriously. Nobody asked. Brad made twelve of these. Watched them get thrown away. |
| mc-r02 | McGangBang | Rare | **Secret Menu** — does not appear on the wave timeline. Ever. McChicken behavior on top, McDouble behavior underneath, one HP pool. Immune to abilities that target "next enemy on timeline" — it's not on the timeline. | Not on the menu. Never on the menu. Brad watched people build this at the table every single day. Brad never commented. |

### KFC Floor

| ID | Name | Rarity | Mechanic | Lore |
|---|---|---|---|---|
| kfc-r01 | The Double Down | Rare | **No Bread** — ignores armor and absorption entirely. No delivery mechanism to intercept. Just arrives. **Protein Cascade** — overkill damage splashes to adjacent hex. There was always too much of it. | Two pieces of fried chicken, bacon, cheese, sauce. KFC called this a sandwich. The FDA said nothing. Brad made hundreds of these. |

### Taco Bell Floor

| ID | Name | Rarity | Mechanic | Lore |
|---|---|---|---|---|
| tb-u01 | Chicken Grilled Stuft Burrito | Uncommon | **Structural Integrity** — damage reduction shell, takes 60% damage until cracked. On crack: **Stuft** detonates, single massive hit, no telegraph. It was always in there. | Grilled on the outside. Structurally sound. Deceptively stable. Brad knows what's inside. Brad knows. |
| tb-r01 | Volcano Burrito | Rare | **Lava Sauce** — starts dealing Washable Stank. Escalates one tier every 2 turns automatically. No trigger. No telegraph. Priority target. | The lava sauce was real. Brad knows what was in the lava sauce. Brad will not say. |
| tb-sp01 | Bell Beefer | Rare | TBD — Brad's call. He was there. | Taco Bell meat. On a bun. That Taco Bell sold. As a thing. It has been waiting since 1983. |

---

## Special Encounters

### THE MCRIB

*"It's back."*

Not a Lil' Reviler. Not a boss. Not on the timeline. The McRib exists outside the enemy taxonomy entirely.

**Spawn:** 2% chance, any floor, any wave. Floor-agnostic. The McRib goes where the McRib goes.

**Spawn notification:**
> *"It's back."*

Two words. No fanfare.

---

**McRib Behavior (locked, retune values later)**
- Exists on grid
- Occupies a tile
- Moves 1 tile per turn toward nearest organic unit
- Ignores: timeline, turn order, crowd control, damage
- Contact = instant death (same rule as lethal zone)
- Cannot be killed
- Can only be consumed

---

**The choice:**

> **THE MCRIB IS BACK.**
>
> *Do you wish to consume the McRib?*
>
> **[ YES ]     [ NO ]**

**NO** — McRib leaves after one turn.
> *"It's gone."*
> *"It'll be back."*

**YES** —
> *"THE MCRIB CANNOT BE CONSUMED."*
> *"IT CRAVES YOUR BONES."*

All mobs on the field despawn. The McRib is now the only enemy. It moves toward your nearest organic specialist every turn. It follows into the boss phase if not dealt with first.

---

**Removal — the only way:**

The McRib can be consumed by exactly two entities. Neither is your specialists.

**The Boss** — organic. If your squad positions far enough away, the boss becomes the nearest organic unit. The McRib reroutes. They meet. The boss eats the McRib because nobody can help it. Boss skips next turn. McRib despawns.

**ARC** — not organic. Eats it anyway. Gets a 500 internal server error for 2 turns. Abilities misfire: correct output, wrong target. Fully sincere throughout. Status light stays green. McRib despawns.

> *"McRib consumed. Nutritional data unavailable."*
> *"I'm experiencing some unexpected outputs. Logging as flavor."*
> *"That went exactly as intended."*

---

**Per-boss reaction to eating the McRib:**

| Boss | Reaction |
|---|---|
| The Beef | Stops mid-rotation. Eats it slowly. Respectfully. Has eaten this before. Says nothing. Skips turn. |
| Grimace | Worst possible thing to witness. Brad-adjacent. Eats it anyway. Tears up. Tear animation doesn't go away. Skips turn. |
| The Colonel's Ghost | Visibly offended. Eats it anyway. A recipe fragment appears in the corner. Not his recipe. He knows. Skips turn. |
| The King | Reads the McRib. Adapts. Eats it. Skips turn. First action after skip is Have It Your Way. He chose this specifically. |
| The Clog | Long pause. Eats it. Skips turn. *"...he left this too."* |

---

**ARC on the McRib:**
> *"We have an understanding."* (McRib routing around him)
> *"Chief I think I'm—"* (post-consumption)
> *"Bold strategy. Applying it now."* (ability misfires)

**Line Cook on any McRib spawn:**
> *"...yeah."*
> *"that tracks."*

**Line Cook if you said YES:**
> (says nothing)
> (watches)
