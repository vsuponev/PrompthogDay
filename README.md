# PromptHog Day

A Groundhog Day-style time-loop simulator where the protagonist is played by a fresh Claude subagent every day. The only information that crosses the loop boundary is what the previous protagonist deposited into a scenario-defined persistence channel (a guest book, a tattoo, an obelisk).

## What's here

- `.claude/skills/` — the three Claude Code skills:
  - `/game-init <game-name>` — author a new scenario interactively.
  - `/game-iterate <game-name>` — play one iteration (one in-fiction day) of the game.
  - `/game-run <game-name> [--max-iterations N]` — call `/game-iterate` in a loop until win, day cap, or max-iterations.
- `games/` — one folder per game. Each contains `scenario.md` plus accumulated `day-N-intro.md` (the brief FOR Day N) and `day-N-history.md` (Day N's transcript) files as the game progresses. The bootstrap `day-1-intro.md` is composed from `scenario.md` alone on first run; subsequent intros are written when the prior day ends.
- `docs/design.md` — design spec (authoritative source for file formats and skill protocols, and for the iteration/turn terminology).
- `docs/superpowers/plans/` — historical v1 implementation plan (kept as a record of what was built; not authoritative for current state).
- `start.md` — original concept document (Russian + English).

## Terminology

- **Iteration** — one loop iteration, typically one in-fiction day. Iteration N has an input brief (`day-N-intro.md`) and a transcript (`day-N-history.md`); at iteration's end the master writes `day-(N+1)-intro.md` as the closing act. One `/game-iterate` invocation plays one iteration.
- **Turn** — one master-narration → actor-response exchange within an iteration, recorded as one `## Turn K` entry in the history file. An iteration contains one or more turns depending on the scenario's `turn cadence` (day-cadence = one turn per iteration; sub-day cadence = many).

## Getting started

1. Open this folder in Claude Code.
2. Invoke `/game-init my-first-game` and walk through the authoring conversation.
3. Invoke `/game-iterate my-first-game` to play a single iteration, or `/game-run my-first-game --max-iterations 5` to play five days.

## Reference scenario

`games/the-dinner-party/` ships as the v1 dogfooding scenario. See its `scenario.md` and accumulated day files for an end-to-end example.

## Specification

Read [`docs/design.md`](docs/design.md) for the full design: file formats, skill protocols, isolation guarantees.
