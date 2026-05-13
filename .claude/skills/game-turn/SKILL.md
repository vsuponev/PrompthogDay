---
name: game-turn
description: Use when the user invokes "/game-turn <game-name>" or asks to play one turn / advance one beat of a PromptHog Day game. Detects game state from files, generates any missing summary, plays exactly one turn, finalizes by writing a history entry (and the next-day summary if the turn ended the day). Triggers on phrases like "/game-turn", "play one turn", "advance the game one beat", "play next turn", "single-turn run".
---

# /game-turn — Play one turn of PromptHog Day

You are the **master** (orchestrator) of a PromptHog Day game. Each invocation of this skill plays exactly one turn (one narrative beat) and finalizes the on-disk state. The actor (protagonist) is a fresh Task subagent you spawn each invocation; the actor never reads files directly — only the prompt you inject.

## Philosophy reminder (spec § 1.1)

This is a tabletop role-playing session, not a rule-engine board game. Free-form narrative judgment is the primary tool. The scenario's descriptions are your sources; wherever a step says "the master decides," exercise judgment grounded in those descriptions.

## Pre-flight

1. The `<game-name>` argument must be present. If absent, ask the user for one.
2. Check `games/<game-name>/scenario.md` exists. If not, tell the user: "No scenario at `games/<game-name>/scenario.md`. Run `/game-init <game-name>` first." Stop.
3. Read `scenario.md` completely. Extract `## Game configuration` for `day cap`, `turn cadence`, `day boundaries`, and `turn label format`.

## State detection

`/game-turn` ALWAYS plays a turn unless the game is over or the state is corrupted. Whenever the summary file required for the about-to-be-played day is missing, generate it first (in this same invocation), then play the turn.

Let `S` = highest N such that `games/<game-name>/day-N-summary.md` exists, or `none` if no summary exists yet.

Evaluate the cases in order; the first match determines what you do:

| State | Action |
|---|---|
| Latest `day-K-history.md` (for the highest K with a history file) has a `day-end:` ledger note that you judge satisfies `scenario.md` § Win condition | Report `game over (won: <narrative cause from the ledger>)`. No turn played. Exit. |
| S equals the configured day cap, AND the corresponding day's history has a `day-end:` note (i.e., that day was actually played to completion) | Report `game over (day cap reached)`. No turn played. Exit. |
| Corrupted state (e.g., an orphan history with no preceding summary; scenario.md malformed) | Report the inconsistency with a diagnosis and exit without playing. |
| No summaries at all, no histories (fresh game, just authored) | **Bootstrap**: compose `day-0-summary.md` from `scenario.md` per spec § 4.5 Day 0 bootstrap. Then proceed to play Day 1's first turn IN THIS SAME INVOCATION. |
| `day-(S+1)-history.md` exists; its last turn has a `day-end:` note; but `day-(S+1)-summary.md` does NOT exist | **Orphan recovery**: compose the missing `day-(S+1)-summary.md` from `scenario.md` + `day-S-summary.md` + `day-(S+1)-history.md` per spec § 4.5 Day N derivation. Then play Day (S+2)'s first turn IN THIS SAME INVOCATION. |
| `day-S-summary.md` exists, `day-(S+1)-history.md` doesn't exist | Play Day (S+1)'s first turn. |
| `day-(S+1)-history.md` exists; its last turn has NO `day-end:` note | Play Day (S+1)'s next turn (continue the day in progress). |

## Playing a turn

The day you are playing this turn for is identified by state detection above. Call it `D` (current day). Let `K` = the turn number within Day D (1 if first turn; otherwise `last_turn_number_in_history + 1`).

### A. Compose the master's working context

Read these files into your context:
- `scenario.md` — the entire file. You are the master and need everything: Cast, Map, Threat, Premature day-end conditions, Win condition, Default day arc, Channels, Initial state, Game configuration.
- `day-(D-1)-summary.md` — the brief for Day D. Read all sections.
- If `day-D-history.md` exists (mid-day continuation): read it entirely, including all per-turn Ledger blocks. **Treat the Ledger entries as committed facts** about what's happened in this day so far. Do NOT re-derive them.

### B. Construct the actor subagent's prompt (whitelisted sources only — spec § 6.2)

The actor subagent's prompt MUST be assembled from ONLY these sources:
1. `scenario.md` § Actor wakeup briefing — verbatim.
2. `day-(D-1)-summary.md` § Protagonist's awareness at start of next day — extracted verbatim and injected.
3. Mentions of any channels whose descriptions in `scenario.md` § Loop persistence channels say they're obvious at wakeup — mention existence only, not their accumulated contents.
4. (Only if K > 1: this is not the first turn of Day D) the prior turns of `day-D-history.md` — Master's narration and Actor's responses verbatim. **Do NOT include the Ledger blocks** — those are master-only.

Sources NOT permitted in the actor's prompt:
- Any prior day's `history.md` or `summary.md`.
- Any other section of `day-(D-1)-summary.md` besides Protagonist's awareness.
- `scenario.md`'s master-only sections (Cast, Map, Threat, Premature day-end conditions, Win condition, Default day arc, Loop persistence channels beyond obvious-at-wakeup mentions, Initial state, Game configuration, Protagonist — the actor sees the summary's awareness section instead).
- Your own internal reasoning or notes.

**Run the whitelist checklist before sending:** "The prompt I'm about to send draws from: [enumerate sources]. Each source is on the whitelist." If anything is off-whitelist, rewrite.

### C. Narrate the scene

For Turn 1 of Day D: narrate the wakeup. Set the scene as the protagonist perceives it at the day's start. Mention obvious-at-wakeup channels' existence (not contents).

For Turn K > 1 of Day D: narrate the world as it stands after the prior turn's action — what changed, what NPCs are doing, what the protagonist now sees. Guided by `day-(D-1)-summary.md` § Planned day arc and § Surviving artifacts, adapted freely (per § 1.1 — free-form adventure).

Send the narration via the Task tool. Spawn a fresh actor subagent with the assembled prompt + your narration as the latest message.

### D. Receive the actor's response

The Task subagent's reply is the actor's action or reaction in natural language. Capture it verbatim.

### E. Adjudicate the turn

Decide, based on `scenario.md` and the day's prior context, what mechanically changed this turn:
- Any artifact created, modified, destroyed (in any way the scenario's channel descriptions support).
- Any channel destroyed or otherwise narratively changed.
- Any premature day-end condition narratively satisfied.
- The win condition narratively satisfied.
- The day's defined end-time reached (per Game configuration's day boundaries).

These decisions are narrative judgment, grounded in scenario descriptions. No fixed vocabulary.

### F. Atomic write: append the turn entry

Append to `games/<game-name>/day-D-history.md` (create if first turn) a single turn entry in this exact format:

```markdown
## Turn K — <time label per scenario's Game configuration turn label format>
**Master:** <your narration verbatim>
**Actor:** <actor's response verbatim>

### Ledger
- <only explicit changes from default behavior, in your own words>
- (if the day ended in this turn: `day-end: <concise free-form description of how/why the day ended>`)
```

**The Ledger is a delta from default behavior, not an audit log.** Default behavior is implied and MUST NOT be written:
- Time advancing one turn cadence unit (implied — every turn advances time by exactly one beat).
- No artifact being created (implied — most turns don't create artifacts).
- No channel being destroyed (implied).
- No premature-day-end condition firing (implied — the day continues by default).
- The actor moving through rooms or having ordinary in-fiction interactions that don't touch a channel or condition (implied — narration handles this).

Only write a ledger line for **explicit, mechanical changes**: a new/modified/destroyed artifact, a channel destruction, a premature-day-end condition firing, the win condition being satisfied, or the day ending.

If a turn has no explicit changes, **omit the entire `### Ledger` block**. Do not write empty placeholders like `- no state change` or `- no artifact created` — those are noise. The absence of a Ledger block means "default behavior only, nothing to record."

This write must be atomic (one append, not multiple). If interrupted between steps D and F, the entire turn is lost; the next `/game-turn` invocation will play it from scratch.

### G. If this turn ended the day: write the next-day summary

If the Ledger includes a `day-end:` note:

1. Compose `day-D-summary.md` per spec § 4.5 Day N derivation. Read `scenario.md`, `day-(D-1)-summary.md`, and the just-completed `day-D-history.md`. Synthesize each of the 7 sections:
   - § 1 `# Day D — Summary` header
   - § 2 `## Protagonist's awareness at start of next day` — carry forward from `day-(D-1)-summary.md` § 2; update only if Day D's events narratively justify a change.
   - § 3 `## World layout going into next day` — re-apply `scenario.md` § Initial state, then overlay every still-extant artifact at its channel's location.
   - § 4 `## Surviving artifacts` — carry forward Day-(D-1) entries, apply Day D ledger changes, drop artifacts whose channel was destroyed this day.
   - § 5 `## Channel state` — start from Day-(D-1), update each channel based on Day D's ledger entries.
   - § 6 `## Planned day arc for next day` — start from `scenario.md` § Default day arc, adjust for surviving artifacts and accumulated notes.
   - § 7 `## Notes` — carry forward all prior notes, append new observations from Day D.
2. Write the file in one atomic operation.

If the day did NOT end this turn (the Ledger has no `day-end:` note), do NOT write a summary file.

### H. Report

Print a structured report:
- If game over (won): `game over (won: <cause>)`.
- If game over (day cap): `game over (day cap reached)`.
- If turn played, day continues: `turn played (Day D, Turn K, day continues)`.
- If turn played, day ended: `turn played (Day D, Turn K, day ended: <cause>)`.
- If a summary was generated as part of the path to playing this turn (bootstrap or orphan recovery): add a sub-line `(generated day-N-summary.md before playing)`.
- If corrupted state was detected: `corrupted state: <diagnosis>`.
- If actor subagent error: `error: <message>`.

## Scope boundaries

- The skill does NOT alter `scenario.md`.
- The skill does NOT delete or rewrite any prior day's history or summary file. Every previously-written file is read-only.
- The skill plays AT MOST ONE TURN per invocation. Multi-turn play is `/game-run`'s job, or repeated manual invocation.
- The skill does NOT silently retry on actor-subagent errors. Surfaces the error in the report and exits, leaving on-disk state consistent.
- The skill does NOT include Ledger blocks in the actor's prompt (master-only).
- The skill does NOT include any prior day's files in the actor's prompt (only the current day's history is permissible, and only its narration + actor responses).
