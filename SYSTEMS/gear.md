# Gear

## Purpose

Define the gear system, slot structure, stat model, and content targets.

## Locked

### Slot structure
Each specialist has **8 gear slots**:
- **4 character-specific slots** — passive behavior modifications unique to that specialist
- **4 shared drip slots** — stat tuning, any specialist can equip from the shared pool

### What each slot type does

| Slot type | Function |
|---|---|
| Character-specific | Modifies passive behavior — how abilities work, conditionals, thresholds, interactions |
| Shared drip | Tunes stats — HP, Power, Speed, Resilience (or Charge/Drain for ARC) |

Character-specific gear is bespoke per specialist and designed around their kit identity.
Shared drip gear pulls from a common pool. Any specialist can equip any drip piece.

### Stat list

| Stat | Who | What it does |
|---|---|---|
| HP | Everyone | How much punishment before going down |
| Power | Everyone | Scales all ability output — damage, heals, cleanse strength |
| Speed | Humans | AP per round |
| Resilience | Everyone | Damage and status mitigation |
| Charge | ARC only | Max battery |
| Drain | ARC only | Passive battery loss per round |

Stats are tuned by drip gear. Character-specific gear does not touch stats directly.

### Design split
- **Passives are managed by character-specific gear**
- **Stats are managed by drip**

## Content Targets

### v1
- **15 character-specific pieces** across the full roster (roughly 3-4 meaningful choices per specialist per slot)
- **50 shared drip pieces** in the pool
- Every piece should feel like it was designed for at least one specific encounter or playstyle

### Stretch goals
- Additional character-specific pieces that unlock post-campaign or on higher difficulties
- Expanded drip pool sized for replayability and comp expression beyond the base campaign
- Exact stretch targets TBD — plan for it in the data model, don't scope it into v1

## Character-Specific Slots

### Kyleigh Mercer
- Hoodie
- The Penjamin
- *(2 more TBD)*

### Mateo Alvarez
- Visor
- Beard / hairnet
- *(2 more TBD)*

### Megan Bargas
- Hat / headwear
- Non-slip shoes
- *(2 more TBD)*

### ARC
- Chassis
- Arm module
- *(2 more TBD)*

## Shared Drip Slot Vocabulary

Drip pieces should stay worker-coded and diegetic — not fantasy RPG gear language.

Examples:
- lanyards
- name tags
- gloves
- aprons
- knee pads
- safety glasses
- ear protection
- utility belts

## Open Questions

- What are the remaining 2 character-specific slots per specialist?
- How is gear acquired — drops, shop, tier advancement, or some combination?
- Does drip gear have rarities, or is it a flat pool?
- Are there gear set bonuses, or does each piece stand alone?

## Cut From v1

- Gear treadmill with escalating stat floors per boss tier.
- Randomized stat rolls on drops.
- Transmog or purely cosmetic gear layer (post-launch).
