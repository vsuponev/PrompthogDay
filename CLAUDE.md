# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is — and isn't

PromptHog Day is **not a software project**. There is no build, no tests, no language runtime, no CLI. The entire system is three Claude Code skills (`/game-init`, `/game-iterate`, `/game-run`) plus the markdown files those skills read and write. The "code" is natural-language protocol — SKILL.md files telling a master orchestrator (you, when a skill is invoked) how to spawn actor subagents, adjudicate scenes, and finalize day files. Treat changes to SKILL.md and `docs/design.md` as the equivalent of changing core source.

There is nothing to build, lint, or run as a command. Validation is *scenario-based manual smoke runs* of the skills (see `games/test-empty/`, `games/test-orphan/`, `games/test-wrapper/` for fixtures, and `games/the-dinner-party/` for the reference scenario).

## Authoritative docs

[`docs/design.md`](docs/design.md) is the single source of truth for the file schemas, skill protocols, isolation rules, and terminology. The historical plan at `docs/superpowers/plans/` documents what was built in v1 and is **not** authoritative for current state — do not propagate from it.

## Architecture in one diagram (conceptual)

```
researcher (human)
   │
   │ /game-init <name>             → games/<name>/scenario.md
   │ /game-iterate <name>          → reads scenario.md + day-(N-1)-intro.md
   │                                 spawns Task subagent(s) for Day N
   │                                 appends day-N-history.md
   │                                 writes day-N-intro.md when day ends
   │ /game-run <name> [--max-iterations N]
   │   loops /game-iterate until win, day cap, or N iterations
   ▼
master session (Claude Code session in which a skill runs)
   │   narrates scenes, voices NPCs, adjudicates ledger,
   │   composes intros — all from scenario.md descriptions
   │
   │ Task tool (one subagent per iteration; multi-turn conversation within — § 6.1 isolation)
   ▼
actor subagent (the protagonist; cannot read files; sees only
the prompt the master constructs from a strict whitelist — § 6.2)
```

## Two terms that must not be conflated

- **Iteration** = **a main loop stage** (e.g., one in-fiction day) — the unit that resets when the loop closes. Bounded by one `day-N-history.md` + `day-N-intro.md` pair. One `/game-iterate` invocation plays exactly one iteration.
- **Turn** = **a step within an iteration** (e.g., one in-fiction hour) — one master/actor exchange, recorded as one `## Turn K` entry in the history file. Day-cadence scenarios (the default) have one turn per iteration; sub-day cadence scenarios have many.

If a contributor or user uses "turn" loosely to mean "iteration," correct the usage before acting on it — confusing the two will produce wrong file structures.

## Non-negotiable rules

1. **Two-layer actor isolation (`docs/design.md` § 6).** The actor subagent must not see prior-day content unless it was discovered through in-fiction action. The Task tool enforces structural isolation (the subagent has no file access), and the master must additionally apply a *whitelist* to the prompt it constructs — see § 6.2 for the exact allowed sources. Violating either layer invalidates the experiment. The whitelist forbids quoting `## Surviving artifacts`, `## Channel state`, prior days' files (except the latest intro's `## Protagonist's awareness` section), `Cast`, `Map`, `Threat`, `Win condition`, etc.

2. **Scene → Action → Outcome → Ledger turn protocol (`docs/design.md` § 3.1, skill § C–G).** A turn is a TTRPG-style action/outcome split. The actor states **what the protagonist does, says, attempts, or perceives** — never the result. The master narrates **what happens** as the actor would perceive it (the Outcome), and separately records the **canonical truth** (the Ledger). Outcome and Ledger usually coincide; they are allowed to diverge when the scenario supports a perceptual gap (subtle poisoning, possession, an NPC's hidden lie, a missed clue). The actor never sees the Ledger. **Day-cadence (`turn cadence: 1 in-world day`) is DEPRECATED** because it structurally forces the actor to narrate outcomes — there's no master beat between actions. New scenarios must use sub-day cadence (default `1 in-world hour`, or scene-based). Legacy day-cadence scenarios still run but produce degraded data.

3. **Files are append-only / immutable in spirit.** `day-N-intro.md` once written is immutable. `day-N-history.md` is append-only (one full turn entry per append). `scenario.md` is never modified by `/game-iterate` or `/game-run`. To revise a scenario, author a new one with a different name.

4. **The master adjudicates narrative judgment, grounded in canon.** The actor will often invent scenario details (new NPCs, motives, room layouts) that aren't in `scenario.md`. The master honors creative additions only when they don't contradict the canonical scenario; threats, mechanisms, and motives stated in `scenario.md` always win. Under the action/outcome protocol (rule #2), this means: if the actor's stated Action would, in canon, fail or produce a different result than they might expect, the Outcome the master narrates reflects canonical reality (or a perceptual gap consistent with it), and the Ledger records canonical truth. The actor never gets to declare their own outcome.

## File layout per game

```
games/<name>/
├── scenario.md          # static, written by /game-init
├── day-0-intro.md     # bootstrap initial state, written by first /game-iterate
├── day-1-history.md     # appended by /game-iterate as Day 1 plays
├── day-1-intro.md     # written by /game-iterate when Day 1 ends
├── day-2-history.md
├── day-2-intro.md
└── ...
```

State detection in `/game-iterate` keys off which of these files exist and whether the latest history's last turn carries a `day-end:` ledger note. Orphan recovery (history with `day-end:` but no matching intro) is a real state the skill handles in the same invocation that plays the next iteration — see the state-detection table in `.claude/skills/game-iterate/SKILL.md`.

## Editing the skills

When changing skill behavior, edit `.claude/skills/<skill>/SKILL.md` and the corresponding section in `docs/design.md` together — the spec and the skill are a contract and must stay aligned. Body edits to a SKILL.md file are picked up on the next `Skill` tool invocation in the same session; only frontmatter changes (`name`, `description`) are cached at session start.

If you rename a skill, move the folder under `.claude/skills/` and update every reference in `docs/design.md`, the other SKILL.md files, `README.md`, and the active game files (test scenarios and dinner-party day intros). The historical plan file is the only place where old skill names are deliberately preserved.

## Turn summary discipline

`/game-iterate` ends every iteration by printing a concise summary to the session chat: a status line, a 2–5 sentence digest of what happened, and an *optional* one-sentence insight. **The insight line is forbidden to be a stub** — phrases like "the actor played the day," "the loop continues," or "an artifact was deposited" are noise and must be omitted entirely if nothing genuinely meaningful happened. Better silent than noise.
