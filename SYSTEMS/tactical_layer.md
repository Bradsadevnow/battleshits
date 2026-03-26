# Tactical Layer

## Purpose

Define how fights use space, telegraphs, and map geometry.

## Locked

### Hex combat
- Battles happen on hex maps.
- The full restaurant is the playable space, not just the bathroom stall.
- Positioning is one of the main skill tests.

### Timeline layer
- The boss telegraphs actions on a visible timeline.
- The player plans against known threats instead of reacting to hidden ones.
- The timeline and the map should talk to each other: where you stand affects what you can answer.

### Destructible geometry
- Walls are binary: present or gone.
- Wall destruction changes routes, chokepoints, and line-of-sight.
- Breaching should be strategic, not a visual gimmick.

### Terrain vocabulary
- Stall doors can create or remove chokepoints.
- Wet floors tax movement.
- Mop buckets can act as temporary cover or obstacles.
- Drains and similar hazard tiles can intensify the bad part of a fight.

## Floor Geometry Goals

- Arby's: narrow and instructional.
- McDonald's: more open, exposes poor spacing.
- KFC: split spaces and status pressure.
- Burger King: unstable, aggressive, phase-heavy geometry.
- Taco Bell: final exam geometry built around the Clog.

## Deployment Principles

- Good deployment saves actions later.
- The tank wants anchor positions.
- Support wants safety and sightlines.
- ARC can intentionally occupy dangerous spaces other units should avoid.

## Directional Calls

### Tactical identity
- The map is not flavor pasted behind the combat.
- The map is the combat test.
- Boss mechanics should ask positional questions first and number questions second.

### Movement philosophy
- Movement must be cheap enough to feel tactical, but expensive enough that bad placement hurts.
- Repositioning should be a real decision, not a free undo button.
- A good read before resolution should feel more powerful than a scramble after the fact.

### Shape readability
- Cones, lines, rings, and blast zones should be immediately legible.
- If the player dies to an AOE, the mistake should be spatially obvious.
- Fancy map gimmicks lose to clarity every time.

## Open Questions

- How much line-of-sight complexity do we actually want in v1?
- Which terrain types are worth shipping on day one versus being flavor-only map dressing?
- Should destruction be boss-driven, player-driven, or both on every map?
- How many map-specific gimmicks can each floor support before the campaign becomes too bespoke to tune?

## Cut From v1

- Physics-heavy destruction.
- Map gimmicks that only exist for a single joke and never return.
- Restaurant-wide free-roam overworld ambitions.
