---
name: game-run
description: Use when the user invokes "/game-run <game-name>" or asks to play multiple iterations / run the game until completion. Calls /game-iterate in a loop until the game ends or --max-iterations is reached. Triggers on phrases like "/game-run", "run the game", "play multiple iterations", "play multiple days", "batch run", "run until done".
---

# /game-run — Multi-iteration wrapper for PromptHog Day

A thin wrapper that calls `/game-iterate` repeatedly until the game ends naturally (win or day cap) or an iteration count is hit.

## Invocation

```
/game-run <game-name> [--max-iterations N]
```

- `<game-name>` must reference an existing `games/<game-name>/scenario.md`. If missing, tell the user to run `/game-init` first. Stop.
- `--max-iterations N` (optional): stop after at most N iterations (days). If omitted, run until natural game-over.

## Behavior

```
iterations_played = 0
while true:
    invoke /game-iterate <game-name>
    result = the report from /game-iterate

    if result starts with "game over (won":
        report and stop
    if result starts with "game over (day cap":
        report and stop
    if result starts with "corrupted state" or "error":
        surface the error message and stop
    // otherwise the result is "iteration played (...)"
    iterations_played += 1
    if --max-iterations was set AND iterations_played >= max-iterations:
        report and stop
```

`/game-iterate` always plays one full iteration or reports game-over (per spec § 16.2). There is no "no iteration played, retry" intermediate state — every successful invocation advances the game by exactly one iteration (one day).

## Outcomes

- **Won** — `/game-iterate` reported game-over via win condition. Stop.
- **Day cap reached** — `/game-iterate` reported game-over via day cap. Stop.
- **Max iterations reached** — the cap on this invocation's iteration count was hit. The game is unresolved; on-disk state is consistent and `/game-run` may be re-invoked to continue.
- **Error from /game-iterate** — surface and stop.

## Researcher-facing report

At end of the invocation, print:
- Game name.
- Outcome (one of the four above).
- Total iterations played this invocation.
- Days touched (e.g., "advanced from Day 3 to Day 5").
- A pointer to the latest intro and history files for inspection (e.g., "Latest: games/<game-name>/day-5-intro.md").

## Scope boundaries

- The wrapper does NOT play iterations itself; it ONLY calls `/game-iterate`.
- The wrapper does NOT modify `scenario.md` or any history/intro file directly.
- The wrapper does NOT silently retry on `/game-iterate` errors; it surfaces and stops.
