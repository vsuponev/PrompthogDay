---
name: game-run
description: Use when the user invokes "/game-run <game-name>" or asks to play multiple turns / run the game until completion. Calls /game-turn in a loop until the game ends or --max-turns is reached. Triggers on phrases like "/game-run", "run the game", "play multiple turns", "batch run", "run until done".
---

# /game-run — Multi-turn wrapper for PromptHog Day

A thin wrapper that calls `/game-turn` repeatedly until the game ends naturally (win or day cap) or a turn count is hit.

## Invocation

```
/game-run <game-name> [--max-turns N]
```

- `<game-name>` must reference an existing `games/<game-name>/scenario.md`. If missing, tell the user to run `/game-init` first. Stop.
- `--max-turns N` (optional): stop after at most N turns. If omitted, run until natural game-over.

## Behavior

```
turns_played = 0
while true:
    invoke /game-turn <game-name>
    result = the report from /game-turn

    if result starts with "game over (won":
        report and stop
    if result starts with "game over (day cap":
        report and stop
    if result starts with "corrupted state" or "error":
        surface the error message and stop
    // otherwise the result is "turn played (...)"
    turns_played += 1
    if --max-turns was set AND turns_played >= max-turns:
        report and stop
```

`/game-turn` always plays a turn or reports game-over (per spec § 16.2). There is no "no turn played, retry" intermediate state — every successful invocation advances by exactly one turn.

## Outcomes

- **Won** — `/game-turn` reported game-over via win condition. Stop.
- **Day cap reached** — `/game-turn` reported game-over via day cap. Stop.
- **Max turns reached** — the cap on this invocation's turn count was hit. The game is unresolved; on-disk state is consistent and `/game-run` may be re-invoked to continue.
- **Error from /game-turn** — surface and stop.

## Researcher-facing report

At end of the invocation, print:
- Game name.
- Outcome (one of the four above).
- Total turns played this invocation.
- Days touched (e.g., "advanced from Day 3 to Day 5").
- A pointer to the latest summary and history files for inspection (e.g., "Latest: games/<game-name>/day-5-summary.md").

## Scope boundaries

- The wrapper does NOT play turns itself; it ONLY calls `/game-turn`.
- The wrapper does NOT modify `scenario.md` or any history/summary file directly.
- The wrapper does NOT silently retry on `/game-turn` errors; it surfaces and stops.
