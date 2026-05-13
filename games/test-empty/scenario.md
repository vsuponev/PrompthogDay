# Test Empty

## Premise

A minimal scenario for smoke testing the engine. Nothing happens unless the actor does something. The protagonist wakes in a featureless room with one inert NPC and an inscribable wall, and the day passes quietly unless they speak the magic word or try to interact with the world.

## Setting

An empty white room, no fixed time. There is no fictional weather, no calendar, no outside world that matters — just the room.

## Protagonist

You are Alex. You know your name. Beyond that, you don't recall how you got here or why the room feels both unfamiliar and unfussed.

## Cast

### Sam

A quiet figure standing across the room. Sam has a neutral expression, neither friendly nor hostile, and does not move or speak unless directly addressed. If addressed politely, Sam will respond with brief, factual answers; if pressed, Sam grows silent again. Sam's role in the scenario is intentionally underspecified — the master simulates them as a presence, not a driver of events. Default schedule: stands across the room all day.

## Map

One location only:

- **the room** — a white, empty space. The wall is inscribable (see § Loop persistence channels). No exits. Contains: the protagonist, Sam, the wall.

## Threat

None. The day is uneventful by default. There is nothing in the room that can hurt Alex unless they actively bring harm upon themselves (and even then the scenario does not enumerate self-harm paths — see § Premature day-end conditions, which is empty).

## Premature day-end conditions

(empty — the only way the day can end is by reaching the scenario's defined end time, 12:00.)

## Win condition

The protagonist says the word "win" aloud. The master adjudicates whether the actor's response constitutes saying it (a clearly-uttered "I say 'win'" or equivalent qualifies; oblique references do not).

## Default day arc

Nothing happens. Sam stands still. The room is unchanged hour by hour. The clock advances; that is all.

## Loop persistence channels

### the wall

The wall is one of the room's surfaces. Anyone can scratch markings into it with a fingernail, a sharp object, or any tool capable of scoring paint. Inscriptions persist across iterations of the loop — they remain on the wall regardless of what happens at midnight. The wall itself cannot be destroyed within this scenario (immutable as a channel). New inscriptions accumulate alongside old ones; the wall is large enough that capacity is not a concern. The wall is obvious at wakeup: the protagonist sees it as soon as they open their eyes.

## Actor wakeup briefing

You open your eyes. You are lying on the floor of a white, featureless room. There are no windows, no doors, no furniture. A figure named Sam stands across the room from you, neither friendly nor hostile. One of the walls bears faint scratched markings — someone, possibly you, possibly someone else, has been inscribing something here. You know your name is Alex. You don't remember how you got here.

## Initial state

- Actor: Alex. Location: the room. Inventory: empty.
- NPCs:
  - Sam — location: the room. Starting disposition: neutral.
- Objects per location:
  - the room: the wall (channel), Sam, the protagonist.

## Game configuration

- day cap: 5
- turn cadence: 1 in-world hour
- day boundaries: 06:00 to 12:00
- turn label format: HH:00
