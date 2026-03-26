# Battleshits

Current documentation hub for the live `Battleshits` direction.

## Read This First

- [`VISION.md`](./VISION.md) — product pitch, pillars, anti-goals, and v1 scope.
- [`BATTLESHITS_RAID.md`](./BATTLESHITS_RAID.md) — short live overview and routing doc.
- [`battleshits_map.json`](./battleshits_map.json) — compact agent handoff for AI tools.

## System Docs

- [`SYSTEMS/combat_core.md`](./SYSTEMS/combat_core.md) — HP, Stank, turn flow, action economy, status, and open combat questions.
- [`SYSTEMS/tactical_layer.md`](./SYSTEMS/tactical_layer.md) — hex maps, deployment, timeline, line of sight, walls, and encounter geometry.
- [`SYSTEMS/roster.md`](./SYSTEMS/roster.md) — specialist roster, team identity, and required roles.
- [`SYSTEMS/arc.md`](./SYSTEMS/arc.md) — ARC-only mechanics, battery rules, prompt ult, wipe behavior, and AI-learning layer.
- [`SYSTEMS/bosses.md`](./SYSTEMS/bosses.md) — boss route, boss teaching goals, and signature mechanics.
- [`SYSTEMS/campaign_and_progression.md`](./SYSTEMS/campaign_and_progression.md) — campaign structure, progression, unlock philosophy, and rewards.
- [`SYSTEMS/difficulty.md`](./SYSTEMS/difficulty.md) — difficulty voices, enrage philosophy, and Get Fucked rules.

## Content Docs

- [`CONTENT/dialogue_and_voice.md`](./CONTENT/dialogue_and_voice.md) — recurring voice, dialogue, and flavor buckets.
- [`BATTLESHITS_CUT.md`](./BATTLESHITS_CUT.md) — canon parking lot for things we are cleanly not shipping in v1.

## Archive

- [`archive/legacy/BATTLESHITS_RAID_FULL.md`](./archive/legacy/BATTLESHITS_RAID_FULL.md) — preserved full raid draft before the split.
- [`archive/legacy/BATTLESHITS.md`](./archive/legacy/BATTLESHITS.md) — original duel direction.
- [`archive/legacy/BATTLESHITS_ROGUELIKE.md`](./archive/legacy/BATTLESHITS_ROGUELIKE.md) — roguelike/card battler direction.
- [`archive/legacy/battleshit_starters.md`](./archive/legacy/battleshit_starters.md) — legacy starter gas list from the roguelike branch.

## Rules For Future Docs

- Keep one source of truth per topic.
- If an idea is not shipping in v1, move it to `BATTLESHITS_CUT.md` instead of leaving it half-live in a system doc.
- If a system doc disagrees with the archive, the live system doc wins.
- If `battleshits_map.json` disagrees with the live markdown, update the JSON.
