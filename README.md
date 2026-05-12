# PromptHog Day

A Groundhog Day-style time-loop simulator where the protagonist is played by a fresh Claude subagent every day. The only information that crosses the loop boundary is what the previous protagonist deposited into a scenario-defined persistence channel (a guest book, a tattoo, an obelisk).

## What's here

- `.claude/skills/` — the three Claude Code skills:
  - `/game-init <game-name>` — author a new scenario interactively.
  - `/game-turn <game-name>` — play one turn of the game.
  - `/game-run <game-name> [--max-turns N]` — call `/game-turn` in a loop until win, day cap, or max-turns.
- `games/` — one folder per game. Each contains `scenario.md` plus accumulated `day-N-summary.md` and `day-N-history.md` files as the game progresses.
- `docs/superpowers/specs/` — design spec (authoritative source for file formats and skill protocols).
- `docs/superpowers/plans/` — implementation plan.
- `start.md` — original concept document (Russian + English).

## Getting started

1. Open this folder in Claude Code.
2. Invoke `/game-init my-first-game` and walk through the authoring conversation.
3. Invoke `/game-turn my-first-game` to play a single turn, or `/game-run my-first-game --max-turns 18` to play a full day.

## Reference scenario

`games/the-dinner-party/` ships as the v1 dogfooding scenario. See its `scenario.md` and accumulated day files for an end-to-end example.

## Specification

Read `docs/superpowers/specs/2026-05-12-prompthog-day-design.md` for the full design: file formats, skill protocols, isolation guarantees.
