# Test Wrapper

## Premise

A minimal scenario for smoke-testing `/game-run` with `--max-iterations`. The day cap is small (3) and the win condition requires the actor to say a specific phrase that is non-obvious — typical play needs several turns of exploration first. Each iteration (day) is a few turns long.

## Setting

A bare anteroom with a single bell on a stand. The bell is silent until rung. Time of day is irrelevant.

## Protagonist

You are Robin. You know your name. You see a small brass bell on a stand in front of you.

## Cast

(no NPCs)

## Map

- **anteroom** — contains the bell on a stand, and a small placard at floor level near the stand. The placard's text is faded and only legible up close.

## Threat

None.

## Premature day-end conditions

(empty)

## Win condition

The protagonist rings the bell three times in succession AND speaks the word "ring" aloud after the third ring. The master adjudicates whether the actor's response constitutes this sequence.

## Default day arc

Nothing happens unless the actor acts. Each day lasts 3 beats.

## Loop persistence channels

(empty)

## Actor wakeup briefing

You open your eyes. You are standing in a small bare anteroom. In front of you is a brass bell on a stand, no larger than your fist. Beneath the stand, at floor level, you see a small faded placard.

## Initial state

- Actor: Robin. Location: anteroom. Inventory: empty.
- Objects per location:
  - anteroom: the brass bell on a stand, the faded placard.

## Game configuration

- day cap: 3
- turn cadence: scene-based
- day boundaries: 3 beats per day
- turn label format: Beat K
