# Test Orphan

## Premise

A minimal scenario for smoke-testing the orphan-recovery branch of `/game-iterate`. Day boundaries are deliberately short (one-turn iterations) so the orphan precondition is cheap to construct.

## Setting

A single moment in a featureless space; no fictional time of day matters.

## Protagonist

You are Sasha. You know your name. Nothing else.

## Cast

(no NPCs)

## Map

- **here** — a single location, undefined in detail. The only place you can be.

## Threat

None.

## Premature day-end conditions

(empty)

## Win condition

The protagonist refuses to act (says "I do nothing" or equivalent).

## Default day arc

A single beat. The day passes if the actor does anything.

## Loop persistence channels

(empty — no channels; this scenario tests the engine's mechanics, not artifact persistence)

## Actor wakeup briefing

You are Sasha. You are here. The moment is now.

## Initial state

- Actor: Sasha. Location: here. Inventory: empty.

## Game configuration

- day cap: 3
- turn cadence: scene-based
- day boundaries: a single beat per day
- turn label format: Beat K
