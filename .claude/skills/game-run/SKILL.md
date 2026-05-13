---
name: game-run
description: Use when the user invokes "/game-run <game-name>" or asks to play multiple iterations / run the game until completion. Calls /game-iterate in a loop until the game ends or --max-iterations is reached. Triggers on phrases like "/game-run", "run the game", "play multiple iterations", "play multiple days", "batch run", "run until done".
---

# /game-run — Multi-iteration wrapper for PromptHog Day

A thin **shepherd** loop that delegates each iteration to a fresh Task subagent (the per-iteration master) until the game ends naturally (win or day cap) or an iteration count is hit.

You are the **shepherd**: the top-level Claude Code session that invoked `/game-run`. You do **not** play iterations yourself. Each iteration is played by a separate, freshly-spawned subagent that executes `/game-iterate <game-name>` from a cold context and returns its iteration report to you. Your job is the loop, the counter, and the final researcher-facing report — nothing more. This is what lets the per-iteration master fit in a 200k-context model: nothing about iteration N stays in your context after the subagent returns; cross-iteration state lives on disk (in `day-N-intro.md` and `master-journal.md`).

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
    # Spawn a fresh subagent (the per-iteration master) via the Task tool.
    # Prompt template (see "Subagent prompt" below for the exact form):
    #   "Invoke the /game-iterate skill for game <game-name> and return the
    #    iteration summary it prints, verbatim. Do not add commentary."
    report = Task(prompt=<see below>)

    if report.status starts with "game over (won":
        surface report; stop
    if report.status starts with "game over (day cap":
        surface report; stop
    if report.status starts with "corrupted state" or "error":
        surface report; stop
    // otherwise the status is "iteration played (...)"
    iterations_played += 1
    if --max-iterations was set AND iterations_played >= max-iterations:
        report and stop
```

`/game-iterate` always plays one full iteration or reports game-over (per spec § 16.2). There is no "no iteration played, retry" intermediate state — every successful subagent return advances the game by exactly one iteration.

## Subagent prompt (the per-iteration master)

Spawn each iteration's subagent with a prompt of this shape (substitute `<game-name>` literally):

```
You are the per-iteration master of a PromptHog Day game. Your job is to play
exactly one iteration of game "<game-name>".

Invoke the /game-iterate skill (via the Skill tool) with argument "<game-name>"
and follow it to completion. The skill will:
  - Detect the game's current state from files in games/<game-name>/.
  - Generate any missing intro file (bootstrap or orphan recovery).
  - Play one iteration (one day) turn by turn, spawning an actor subagent.
  - Finalize by writing the day's history, the next day's intro, and refreshing
    master-journal.md.
  - Print a concise iteration summary to your session.

When the skill has finished and printed the iteration summary, return that
summary verbatim as your final message. Do not add commentary, framing,
preamble, or sign-off. The shepherd parses your final message as the iteration
report.

Do not invoke /game-run yourself. You play exactly one iteration.
```

The subagent inherits no context from the shepherd beyond this prompt. Its master state is reconstituted from disk on entry: `scenario.md` + the latest `day-N-intro.md` + `master-journal.md` (per spec § 4.6 and `/game-iterate` § A).

## Parsing the subagent's return

The subagent's final message is the iteration report `/game-iterate` printed. Its first line is the **status line** (see `/game-iterate` § I.1). Parse on the status line's prefix:

- `game over (won` — natural win; stop.
- `game over (day cap` — day cap reached; stop.
- `iteration played` — one iteration advanced; loop continues unless `--max-iterations` was set and hit.
- `corrupted state` — the subagent detected inconsistent files; stop and surface the diagnosis.
- `error` — the subagent surfaced an actor-subagent failure or other error; stop and surface.

Capture each iteration's digest (lines after the status line) and stash it — it goes into the final researcher-facing report.

## Outcomes

- **Won** — a subagent reported game-over via win condition. Stop.
- **Day cap reached** — a subagent reported game-over via day cap. Stop.
- **Max iterations reached** — the cap on this invocation's iteration count was hit. The game is unresolved; on-disk state is consistent and `/game-run` may be re-invoked to continue.
- **Error from /game-iterate** — surface and stop.

## Researcher-facing report

At end of the invocation, print:
- Game name.
- Outcome (one of the four above).
- Total iterations played this invocation.
- Days touched (e.g., "advanced from Day 3 to Day 5").
- A pointer to the latest intro and history files for inspection. The latest intro after playing Day K is `day-(K+1)-intro.md` (since each day's finalization writes the next day's intro); the latest history is `day-K-history.md`. Example: "Latest: games/<game-name>/day-6-intro.md, games/<game-name>/day-5-history.md".
- The per-iteration digests collected during the loop, in order, so the researcher can read the run inline without paging through history files.

## Scope boundaries

- The wrapper does NOT play iterations itself; it ONLY spawns subagents that run `/game-iterate`.
- The wrapper does NOT read `scenario.md`, intro files, history files, or `master-journal.md`. All file I/O is the per-iteration subagent's job.
- The wrapper does NOT modify any game file directly.
- The wrapper does NOT silently retry on subagent errors; it surfaces and stops.
- The wrapper does NOT accumulate per-iteration master context in its own session — that is the whole point of the Task hop. If you find yourself "remembering" what happened in iteration N while running iteration N+1, you are doing it wrong; the only carryover between iterations is what is on disk (intros + journal).
