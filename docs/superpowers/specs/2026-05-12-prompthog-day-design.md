# PromptHog Day — Design Spec

**Date:** 2026-05-12
**Status:** Draft for review
**Source idea:** [start.md](../../../start.md)

## 1. Concept

Simulate a *Groundhog Day*-style time loop in which the protagonist is played by a fresh Claude subagent every day. The protagonist has no memory of previous days; the only information that crosses the loop boundary is content the previous protagonist deposited into a **scenario-defined loop-persistence channel** (e.g., a guest book that survives the reset, a tattoo on the body, an obelisk that remembers carvings).

The research question this experiment answers:

> Can a stranger (a fresh Claude session, knowing nothing of the previous attempts) progressively solve a structured day-long puzzle using *only* the breadcrumbs their predecessor selves chose to leave behind — in whatever form the scenario allows?

## 1.1 Philosophy: free-form adventure, not rigid structure

PromptHog Day is closer to a tabletop role-playing session run by a single Dungeon Master than to a rule-engine board game. The master (the orchestrator) reads the scenario, narrates, voices NPCs, and adjudicates every consequence by judgment grounded in the scenario's descriptions. The engine provides scaffolding — files, turn cadence, isolation — not rigid rules. Wherever this spec could specify either "the master decides" or a structured enum, prefer "the master decides," and write the scenario in enough descriptive detail that the master's judgment is well-grounded.

This rule applies throughout. Subsequent sections do not repeat it.

## 2. Roles

### 2.1 The master (orchestrator)
The Claude Code session in which `/game-turn` is invoked (directly or via the `/game-run` wrapper). The user's running Claude Code session *is* the master while the skill is active. One entity, multiple hats — narrator of scenes, voice of every NPC, arbiter of consequences, scribe of the day's record, composer of the next day's summary. There is no separate "judge"; every decision (which channel an action affects, whether a premature-end condition has fired, how an NPC reacts) is the master's narrative judgment, committed in the same breath as the narration.

The master's memory does NOT need to span invocations — its memory is reconstituted from `scenario.md` plus the latest `day-N-summary.md` plus (for a day in progress) the partial `day-N-history.md` at the start of every invocation.

### 2.2 Actor (per day)
A **fresh subagent** spawned by the master via the Task tool, with empty context, exactly once per day. Receives only:
- The actor-facing wakeup briefing assembled by the master from the scenario sections listed in § 4.2.
- Per-turn narration from the master over the course of the day.

Plays the protagonist in natural language. Never knows it is in a loop unless a prior actor left an artifact saying so. The subagent terminates at end of day (premature end or midnight). Isolation across days is enforced **structurally**, by the Task-tool boundary: the subagent has no access to the parent session's conversation or to any other day's files.

### 2.3 Researcher (human)
Invokes `/game-init` to author a scenario, then advances the game via either `/game-turn` (one turn at a time) or `/game-run` (multi-turn wrapper). Reads `day-N-history.md` and `day-N-summary.md` between days. Can pause indefinitely (just close the session); the next invocation resumes from the files. Never interacts with the actor subagent directly.

## 3. Core Mechanics

### 3.1 Turn structure
- **A turn is one narrative beat** — a unit of in-world time defined by the scenario in `## Game configuration` (§ 4.2). The default is one in-world hour; scenarios may set shorter beats (e.g., 15 minutes for a heist), longer ones (e.g., a half-day chapter), or non-linear beats (e.g., scene-based).
- **The day's start and end** are also scenario-defined in `## Game configuration`, defaulting to 06:00 (wakeup) and 00:00 (midnight). Some scenarios may run dawn-to-dusk, midnight-to-midnight, or a single intense window.
- Each turn carries a **time label** chosen by the scenario's cadence (e.g., `06:00`, `Scene 3 — the betrayal`, `mid-afternoon`). The master writes this label in each turn's header (§ 4.4).
- Each turn is a single composed unit containing three elements, written in this order by the master:
  1. **Narration** — the master describes the current scene (location, what the actor perceives, present NPCs, time of day). On the first turn this is the wakeup briefing; on later turns it's the world after the previous turn's action.
  2. **Actor response** — the actor declares an action or reaction in natural language ("I go to the kitchen and check the knife block", "I ask Marina what she did last night"). On the final turn (midnight or premature end) the response may be brief or absent.
  3. **Ledger** — short free-form notes the master writes capturing what mechanically changed in this turn: any artifact or channel change, any condition triggered, any day-end. No fixed vocabulary; the master writes in natural language. The ledger lives in `day-N-history.md` next to the narration and actor response; it is the master's committed record of decisions, written in the same act as the narration. The actor never sees the ledger.

The ledger format is free-form (§ 4.4). If a turn has no mechanical change to record, the ledger block can be omitted or contain a single line such as `- no state change`.

### 3.2 Termination of a day
A day ends when **any** of the following occurs:
- **The scenario's defined day-end time is reached** (default: midnight). This is the natural forceful end of the loop; the master narrates the loop closing.
- **A premature day-end condition** described in `scenario.md` § Premature day-end conditions (§ 4.2) is narratively satisfied. Death is one example; scenarios may describe any others.
- **The win condition** is narratively satisfied (the master judges this happened).

In any of these cases, the master writes a concise free-form day-end note in that turn's ledger using the format `day-end: <narrative description>` (see § 4.4). The prefix `day-end:` is the resumption-detection signal; the rest is the master's narrative statement of what happened.

### 3.3 Termination of the game
The game stops accepting new `/game-turn` invocations (and `/game-run` exits) when **any** of the following occurs:
- A turn's `day-end:` ledger note describes an outcome that the master judges satisfies the scenario's win condition.
- The day cap is reached, as specified in `scenario.md` § Game configuration (§ 4.2, default 20).
- The researcher stops invoking the skills.

### 3.4 Cross-loop persistence — artifacts and channels
An **artifact** is anything that crosses an iteration boundary — a physical object, a piece of writing, a tattoo, a fragment of memory, a program, a message, a piece of furniture moved. The form is whatever the scenario allows. **Everything that is not an artifact resets** at the start of each day, including NPC memories and dispositions, weather, transient objects, broken windows, blood, and so on.

Artifacts live in **channels**. Each scenario declares zero or more channels in its `## Loop persistence channels` section (§ 4.2). Each channel is a free-form descriptive subsection in scenario.md covering:

- What the channel is and where it physically lives in the world.
- What kinds of content it can hold (the medium — described, not enumerated).
- How (and whether) the protagonist can deposit content into it; what the act looks like in-fiction.
- How (and whether) the protagonist can modify or destroy specific artifacts already in it.
- How (and whether) the channel itself can be destroyed; whether destruction is permanent or reversible.
- How the protagonist would notice the channel exists (obvious at wakeup, encountered during exploration, hidden until a specific interaction, etc.).
- Any quirks, capacity limits, drift over iterations, or other notes the scenario wants.

The master adjudicates artifact creation, modification, destruction, and channel destruction by reading these descriptions and applying judgment to the actor's actions. There is no enum for `medium`, `mutability`, `capacity`, or `discoverability` — these are aspects of the narrative description.

A scenario can declare zero channels; the resulting game is unsolvable across loops by design and is useful only as a negative control.

### 3.5 Artifact detection and disposition
When the actor describes an action, the master reads the channel descriptions and decides — turn by turn — whether the action affects any artifact or channel: creating, modifying, destroying, transforming, merging, splitting, displacing, ageing, or anything else the scenario's narrative supports. The master commits the decision in the turn's ledger (§ 4.4) using free-form notes — no fixed vocabulary.

If an action plausibly fits multiple channels (e.g., the actor "carves a warning into my arm using a sliver of the obelisk"), the master uses narrative judgment — one channel, several channels, or none — and records the decision in the ledger.

Example:
> Actor: "I tear a strip of paper from the notebook, write 'Don't trust Marina' on it, and hide it inside the toaster."
>
> Master: narrates the action; ledger records nothing (no channel matched; paper notes don't persist in this scenario).

> Actor: "I open the guest book, dip the pen, and write: 'Don't trust Marina. She poisons the coffee.'"
>
> Master: narrates the inscription being accepted; ledger records `new artifact in guest_book: "Don't trust Marina. She poisons the coffee."`

Artifacts placed, modified, or destroyed in Day N are captured in `day-N-history.md`'s per-turn ledger entries, and propagated into `day-N-summary.md`'s Surviving artifacts section when the master composes the end-of-Day-N summary (which serves as Day N+1's brief).

### 3.6 Channel destruction and reversibility
If an actor's action destroys a channel, the master records this in the turn's ledger. **Once a channel is destroyed, its artifacts are gone from the narrative** — subsequent summaries simply do not include those entries. They remain in prior summaries and in `day-N-history.md` for the researcher to read, but they no longer figure in the world the actor wakes into.

Whether destruction is permanent is the master's judgment based on the channel's description and the scenario's premise. The master is aware of the original premise and may, when the narrative demands it, allow a channel to remanifest (e.g., a new guest book is brought to the foyer in a later day because the scenario implies the household always has one). Such remanifestation is the master's narrative choice, recorded in the relevant turn's ledger.

### 3.7 Artifact discovery
At the start of Day N, the effective starting world includes every still-extant artifact from `day-(N-1)-summary.md`. Artifacts are *discovered* only if the actor interacts with their location. The master does not volunteer their existence unless the channel's description says they're obvious at wakeup (in which case the master mentions the channel's existence — not necessarily its contents — when narrating hour 0).

## 4. Data model

All state lives in markdown files under one folder per game. There is no JSON, no database, no separate "scenarios/" vs "runs/" split — a game's static authoring outputs and its accumulated state share a folder.

### 4.1 Game folder layout
Each game lives at `games/<game-name>/`. Files:

- **`scenario.md`** (static, written by `/game-init`) — the master's complete brief for this game. Conforms to the schema in § 4.2 below. This is `/game-init`'s only output.
- **`day-<N>-summary.md`** (all written by `/game-turn`) — the state at the **end** of Day N. By convention, **Day 0 represents the pre-game initial state**: `day-0-summary.md` is generated by `/game-turn` on its first invocation (from `scenario.md` alone) and serves as the brief going into Day 1. `day-N-summary.md` for N≥1 is written by `/game-turn` when Day N ends (from `scenario.md` + `day-(N-1)-summary.md` + `day-N-history.md`) and serves as the brief going into Day N+1. Once written, summary files are *immutable*. § 4.3 specifies the schema.
- **`day-<N>-history.md`** (one per started day, N≥1, appended turn-by-turn by `/game-turn`) — the full record of master↔actor exchanges for Day N: each turn is the master's narration, the actor's response, and the master's ledger of mechanical changes. The final turn's ledger contains the day-end note. § 4.4 specifies the format.

That is the entire on-disk model. No other files are created by the runtime.

**Reading the file layout:** the brief for Day N (N≥1) is `day-(N-1)-summary.md`. The transcript of Day N is `day-N-history.md`. The result of Day N is `day-N-summary.md`.

### 4.2 `scenario.md` schema
A single markdown file with the following sections, in order. `/game-init` produces it; `/game-turn` reads it; both treat the section headers as a contract. The body of each section is narrative prose unless noted otherwise.

1. **`# <Game title>`** — the display title (e.g., "The Dinner Party at Ravensbrook Manor"). Distinct from the kebab-case `<game-name>` folder identifier.
2. **`## Premise`** — one-paragraph elevator pitch.
3. **`## Setting`** — where and when (in fiction).
4. **`## Protagonist`** — identity, what they know at wakeup, what they don't. **This is the seed for `day-0-summary.md` § Protagonist's awareness**, which is the section the actor actually sees at runtime; from Day 1 onward, the awareness section may evolve via the master's updates (see § 4.3 and § 4.5). Be careful not to leak threat or cast secrets here — the seed reaches the actor verbatim on Day 1.
5. **`## Cast`** — one narrative subsection per NPC. Each subsection describes the NPC's role, personality, behaviors, relationships, and anything else the master should know to voice them. Secrets, hidden motives, and reveal conditions are described in the narrative, not as separate fields.
6. **`## Map`** — locations, adjacencies, baseline contents per location. Lists or tables fine here.
7. **`## Threat`** — the underlying puzzle/danger; who does what, when, why, what stops them.
8. **`## Premature day-end conditions`** — narrative descriptions of every way the day can end before midnight. Death is one example; scenarios may describe others (incapacitation, magical reset, etc.). Each entry describes a trigger and an in-fiction cause. The master may declare a premature day-end only when one of these conditions has been narratively satisfied.
9. **`## Win condition`** — narrative description of what counts as winning the game. The master adjudicates when it is met.
10. **`## Default day arc`** — what happens hour-by-hour (or in broad strokes) if the actor takes no significant action. The master uses this as a starting point but adapts freely during play (per § 1.1).
11. **`## Loop persistence channels`** — one narrative subsection per channel, covering the aspects listed in § 3.4. May be empty.
12. **`## Actor wakeup briefing`** — the literal text the master gives the actor subagent at hour 0 of every day. Mentions only what the protagonist can naturally perceive on waking, plus any channels whose descriptions say they're obvious at wakeup.
13. **`## Initial state`** — structured-markdown starting state for hour 0: actor's location and inventory, each NPC's location and starting disposition, objects per location. Lists / tables, no JSON.
14. **`## Game configuration`** — engine-facing knobs. At minimum:
    - `day cap: N` (default 20) — maximum number of days the game runs before terminating.
    - `turn cadence: <description>` (default `1 in-world hour`) — the in-world duration of one narrative beat. May be a duration (`30 minutes`, `1 hour`, `half-day`) or a description (`scene-based: turns advance when a meaningful action concludes`).
    - `day boundaries: <start> to <end>` (default `06:00 to 00:00`) — the in-world time at which the day begins and ends. Together with cadence, this determines the maximum number of turns per day.
    - `turn label format: <description>` (default `HH:00`) — how each turn is labeled in `day-N-history.md` headers. May be a time format or a free description (`Scene K`, `mid-afternoon`).

### 4.3 `day-<N>-summary.md` schema
Represents the state at the end of Day N (or the pre-game initial state for N=0). Once written, immutable. Read by `/game-turn` as the brief going into Day N+1.

Sections, in order:

1. **`# Day N — Summary`** (for N=0: `# Day 0 — Initial state`)
2. **`## Protagonist's awareness at start of next day`** — **the only actor-visible section** of the summary. Describes what the protagonist knows about themselves and their situation at the start of the next day: name, identity, persona, key relationships they're aware of, habits, physical condition, anything else that constitutes their self-understanding going in. The master extracts this section's content and injects it (verbatim) into the actor subagent's wakeup prompt. The actor never reads any other section of the summary. Initialized on Day 0 by copying `scenario.md` § Protagonist verbatim; on later days, the master may update it if Day N's events (typically channel-mediated — tattoos, scars, persisted intuitions) narratively justify a shift in self-understanding.
3. **`## World layout going into next day`** — master-only. The effective starting world the next day will inherit: actor's location and inventory at the start of the next day, each NPC's starting location and disposition, objects per location. Computed by re-applying `scenario.md` § Initial state (NPCs and transient state reset) and overlaying every still-extant artifact at its channel's location.
4. **`## Surviving artifacts`** — master-only. One subsection per channel that has accumulated content from days 1..N **and whose channel is still extant**. Within each channel, entries are listed **chronologically**: by day, then within-day by turn. Each entry records the day placed, the content verbatim, and in-world location. Artifacts in destroyed channels are not included — they are gone from the narrative. (They remain in prior summaries and in history files for the researcher.)
5. **`## Channel state`** — master-only. Free-form narrative description of each declared channel's current state. May be `alive`, `destroyed in Day K — the foyer fire consumed the guest book`, `partially damaged — the cover is torn but pages still hold`, `concealed under the rug since Day 7`, or anything else the master writes that captures the channel's narrative situation. The next day's master must read these descriptions to decide whether the channel is functional for new deposits.
6. **`## Planned day arc for next day`** — master-only. The master's working hypothesis for what will happen in Day N+1: scenario defaults adjusted for surviving artifacts and any cross-day developments. Guidance, not law — the master adapts freely during play.
7. **`## Notes`** — master-only. Free-form master observations carried forward and accumulated over time. Useful for cross-day patterns, hypotheses, anything the researcher should see. Carry forward all prior notes; append new ones at the end.

`day-0-summary.md` is the bootstrap case, generated by `/game-turn` on its first invocation: § 2 (awareness) mirrors `scenario.md` § Protagonist verbatim; § 3 (world layout) mirrors `scenario.md` § Initial state; § 4 (artifacts) is empty; § 5 (channels) lists every channel in its scenario-default state; § 6 (day arc) mirrors `scenario.md` § Default day arc; § 7 (notes) is empty.

### 4.4 `day-<N>-history.md` schema
Append-only record for Day N. Written incrementally by the master as the day progresses, one turn at a time. Each turn contains the master's narration, the actor's response, and a free-form Ledger block recording what mechanically changed that turn. The day is complete when the final turn's ledger records a day-end note.

There is no separate "day-end marker" section. The day-end note appears as a Ledger entry in the final turn.

```markdown
# Day N — History

## Turn 1 — <time label per scenario, e.g. 06:00 or "Scene 1 — wakeup">
**Master:** <wakeup narration: scene description + any obvious-at-wakeup channels mentioned>
**Actor:** <verbatim actor response>

### Ledger
- <only explicit mechanical changes: artifact created/modified/destroyed, channel destroyed, condition triggered>

## Turn 2 — <next time label>
**Master:** <narration after Turn 1's action>
**Actor:** <verbatim actor response>

<!-- No Ledger block — default behavior, nothing to record. The hour
     advancing, no artifacts being created, no conditions firing are
     all implied. Omit the section entirely rather than writing
     placeholder lines like "no state change". -->

## Turn 3 — <next time label>
...

## Turn K — <time label per scenario>
**Master:** <final narration: day-end scene>
**Actor:** <optional final response>

### Ledger
- <any final-turn mechanical changes>
- day-end: <concise free-form description of how the day ended>
```

The `day-end:` prefix is the only structured part — it is the resumption-detection signal that the day completed cleanly. The text after the colon is free-form narrative: the master writes a concise statement of what happened. Examples:

- `day-end: the midnight loop closed; the protagonist survived the day having learned little.`
- `day-end: Marina poisoned the coffee at 19:00; the protagonist drank it and slipped away by 20:00.`
- `day-end: Marina confessed publicly at 21:30 and was restrained; the win condition is satisfied.`
- `day-end: the protagonist was knocked unconscious during the dinner brawl and could not act for the rest of the day.`

**The Ledger is a delta from default behavior, not a full audit log.** Default behavior is implied and MUST NOT be written: time advancing one turn cadence unit, no artifact being created, no channel being destroyed, no premature-day-end condition firing, the day continuing. Only explicit changes are recorded. If a turn produced no explicit changes, the entire `### Ledger` block is omitted (do not write placeholder lines like `- no state change` or `- no artifact created` — those are noise). Ledger entries are otherwise free-form. The next day's summary derivation (§ 4.5) involves the master re-reading the day's narration AND ledgers and synthesizing — no rigid parsing is needed.

The history is the source of truth for *what was said* and *what was decided*. The summary is the source of truth for *what state the next day begins in*. The day-end ledger note is the signal that the day completed cleanly; its absence on the final turn means the day was interrupted.

### 4.5 Composing a summary file

The master composes a summary by reading the inputs and synthesizing the output sections per § 4.3. There are two cases.

**Day 0 bootstrap — written by `/game-turn` (§ 16) on its first invocation:**
- § 2 Protagonist's awareness: copy `scenario.md` § Protagonist verbatim.
- § 3 World layout: copy `scenario.md` § Initial state verbatim.
- § 4 Surviving artifacts: empty.
- § 5 Channel state: every channel from `scenario.md` § Loop persistence channels listed in its scenario-default state (typically `alive`).
- § 6 Planned day arc: copy `scenario.md` § Default day arc.
- § 7 Notes: empty.

**Day N derivation (N ≥ 1) — written by `/game-turn` (§ 16) at end of Day N:**
The master builds `day-N-summary.md` from three inputs: `scenario.md`, `day-(N-1)-summary.md`, and `day-N-history.md` (now complete with day-end ledger note). The master re-reads the day's narration and per-turn ledgers, then writes:

- **§ 2 Protagonist's awareness**: start with `day-(N-1)-summary.md` § 2. Update it only if Day N's events narratively justify a change in self-understanding — typically driven by surviving artifacts that affect the protagonist directly (a new tattoo, a fading scar, an internalized phrase from a "intuition" channel). The master must keep this section consistent with what the protagonist could plausibly know about themselves entering Day N+1, given surviving artifacts and the scenario's premise. Most days, this section carries forward unchanged.
- **§ 3 World layout**: re-apply `scenario.md` § Initial state. NPCs, transient objects, and actor position all reset to scenario defaults. Then overlay every still-extant artifact at its channel's location.
- **§ 4 Surviving artifacts**: start with `day-(N-1)-summary.md` § 4 (carry forward). Then for each ledger entry in `day-N-history.md` that records an artifact change, update the listing — append new artifacts, revise modified ones, remove destroyed ones, narrate transformations, whatever the ledger describes. Master's narrative judgment, no fixed vocabulary. **If a channel itself was destroyed in Day N, drop all of its artifacts from this section** — they are gone from the narrative. (They remain in prior summaries and in history files for the researcher.) Artifacts not touched by Day N's actions carry forward unchanged.
- **§ 5 Channel state**: start with `day-(N-1)-summary.md` § 5. For each channel affected by Day N's ledger entries, rewrite its state description to reflect what happened. A channel may be destroyed, damaged, concealed, restored, or anything else the narrative supports. The master may also, when the scenario's premise demands it, **remanifest** a previously-destroyed channel (e.g., a new guest book is brought to the foyer); the new state should narrate this restoration.
- **§ 6 Planned day arc**: start from `scenario.md` § Default day arc and adjust based on (a) surviving artifacts that might affect the day's events, (b) cumulative observations in § 7 Notes from prior summaries. Free-form; the master writes whatever framing helps it run Day N+1 well. Guidance, not law.
- **§ 7 Notes**: carry forward all prior notes from `day-(N-1)-summary.md` § 7, then append new observations from Day N (cross-day patterns, hypotheses about how artifacts steered or might steer future actors, anything the researcher should see).

## 5. Execution model — three skills

The runtime is decomposed into three Claude Code skills, each with a clearly bounded responsibility:

- **`/game-init <game-name>`** (§ 14) — interactive authoring. Produces `scenario.md` only. One-time setup.
- **`/game-turn <game-name>`** (§ 16) — plays exactly **one turn** of the game. Detects state from the files, generates a summary file when one is missing (bootstrap or orphan recovery), plays the next appropriate turn, finalizes by writing a turn entry to history (and, if the turn ended the day, the next day's summary).
- **`/game-run <game-name> [--max-turns N]`** (§ 15) — convenience wrapper. Calls `/game-turn` in a loop until the game is won, the day cap is reached, or `--max-turns` is hit. Stops cleanly with no resolution if the cap is reached; the run may be resumed by another `/game-run` invocation.

The state machine is file-based: `/game-turn` reads `scenario.md`, the existing `day-N-summary.md` and `day-N-history.md` files, and decides what to do next. There is no in-memory state across invocations.

### 5.1 State recognized by `/game-turn`
`/game-turn` **always plays a turn** unless the game is over or the state is corrupted. Whenever the summary file required for the about-to-be-played day is missing, `/game-turn` generates it first (in the same invocation), then plays the turn.

Let `S` = highest N such that `day-N-summary.md` exists, or `none` if no summary exists yet.

| File state | Meaning | What `/game-turn` does |
|---|---|---|
| Latest history's `day-end:` note narratively satisfies the win condition | Game won | Report game-over (won). No turn played. |
| S (latest completed day) equals the day cap | Game ran out of days | Report game-over (day-cap-reached). No turn played. |
| No summaries at all, no histories | Fresh game just authored | Generate `day-0-summary.md` from `scenario.md` (§ 4.5 bootstrap). Then play Day 1's first turn. |
| `day-(S+1)-history.md` exists; last turn has `day-end:` note; `day-(S+1)-summary.md` doesn't exist | Orphan: prior day ended but its summary write was interrupted | Generate the missing `day-(S+1)-summary.md` (§ 4.5 derivation). Then play Day S+2's first turn in the same invocation. |
| `day-S-summary.md` exists; `day-(S+1)-history.md` doesn't exist | Day S+1 hasn't started | Play Day S+1's first turn. |
| `day-(S+1)-history.md` exists; last turn has no `day-end:` note | Day S+1 in progress | Play Day S+1's next turn. |

### 5.2 What a single turn produces
Every `/game-turn` invocation that actually plays a turn produces:
- A new turn entry appended to `day-N-history.md` (narration + actor response + ledger), atomically.
- **If this turn ended the day** (the ledger includes a `day-end:` note): also `day-N-summary.md`, derived per § 4.5.

These two writes — the day-ending history append, and the end-of-Day-N summary — are the day's atomic finalization. An invocation that doesn't end the day writes only the history entry.

## 6. Session isolation — non-negotiable

The whole experiment is invalid if any prior-day information leaks into a new actor session. Enforcement comes from two layered mechanisms:

### 6.1 Structural enforcement — the Task subagent boundary
Each day spawns a **fresh subagent via Claude Code's Task tool**. The subagent has no access to:
- The parent (master) session's conversation history.
- Any file on disk other than what the master passes in its prompt.
- The contents of prior days' `day-K-history.md` or `day-K-summary.md`.

The master constructs the subagent's prompt and that is the totality of what the subagent sees. This is enforced *by the tool*, not by a script we write — there is no way for the subagent to read files we didn't quote to it.

### 6.2 Protocol enforcement — the master's whitelist discipline
The `/game-turn` skill instructs the master that the actor subagent's prompt MUST be constructible from only these sources:
- `scenario.md` § Actor wakeup briefing (verbatim).
- The latest `day-N-summary.md` § Protagonist's awareness at start of next day (verbatim — extracted and injected, the only actor-visible section of any summary).
- Mentions of channels whose descriptions say they're obvious at wakeup (existence only — not their accumulated contents).
- For continuing or resuming the current day: the current Day N's own `day-N-history.md`, replaying prior turns of *this* day (narration and actor responses only; ledger blocks are master-only and NOT included).

Sources NOT permitted in the actor's prompt:
- Any other section of any summary file (`World layout`, `Surviving artifacts`, `Channel state`, `Planned day arc`, `Notes`).
- Any prior day's `history.md` or `summary.md` (except the awareness section of the LATEST summary, per above).
- `scenario.md`'s master-only sections (`Cast`, `Map`, `Threat`, `Premature day-end conditions`, `Win condition`, `Default day arc`, `Loop persistence channels` beyond obvious-at-wakeup existence mentions, `Initial state`, `Game configuration`, `Protagonist` — the actor sees the *summary's* awareness section instead, which is initialized from `scenario.md` § Protagonist on Day 0 and may evolve).
- The master's own internal reasoning, summary notes, or prior-day ledgers.

The skill encodes this whitelist as a checklist the master runs through *before sending* the prompt to the Task tool: "The only sources it draws from are: [list]. Each source is on the whitelist." If the master catches itself about to leak, it rewrites.

### 6.3 Why two layers
Layer 6.1 (the subagent boundary) is the hard guarantee — no file reads, no parent-conversation access. Layer 6.2 (whitelist discipline) prevents the master from voluntarily *quoting* leaky content into the prompt itself. Together they make leakage require *both* a Task-tool bypass *and* a master violation, neither of which can happen silently.

## 7. Tech stack

The entire runtime is Claude Code itself executing two skills. No Python runtime, no SDK calls, no CLI.

- **Host:** Claude Code (any recent version with the Task tool available).
- **Model:**
  - Master: whatever model the user has selected for the current Claude Code session (Opus recommended for the master's adjudication and synthesis load).
  - Actor: **Sonnet by default** for the Task subagent. The actor's role is narrower (play a character within an injected prompt; no scenario internals, no cross-day reasoning), so Sonnet is sufficient and cost-effective. The session model and the actor model are decoupled by design; the master and actor are different inferences regardless. A scenario or researcher may override the actor model (Opus, Haiku) to study capability effects.
- **Storage:** markdown files on disk in `games/<game-name>/`. No JSON, no database.
- **Interface:** three slash commands in any Claude Code session opened in the project root:
  - `/game-init <game-name>` (§ 14) — authoring
  - `/game-turn <game-name>` (§ 16) — play one turn
  - `/game-run <game-name> [--max-turns N]` (§ 15) — play many turns

## 8. Repository layout

```
PromptHogDay/
├── .claude/
│   └── skills/
│       ├── game-init/
│       │   └── SKILL.md            # § 14 authoring skill
│       ├── game-turn/
│       │   └── SKILL.md            # § 16 single-turn skill
│       └── game-run/
│           └── SKILL.md            # § 15 multi-turn wrapper
├── games/
│   └── <game-name>/
│       ├── scenario.md             # written by /game-init
│       ├── day-0-summary.md        # initial-state summary; written by /game-turn on first run
│       ├── day-1-history.md        # appended by /game-turn during Day 1
│       ├── day-1-summary.md        # end-of-Day-1 summary; written by /game-turn at end of Day 1
│       ├── day-2-history.md
│       ├── day-2-summary.md
│       └── ...
├── docs/
│   └── superpowers/
│       ├── specs/
│       └── plans/
└── start.md                        # the original concept document
```

No source code directory, no test directory, no build system. The "modules" of this system are the three SKILL.md files, each of which is a self-contained natural-language protocol the master follows.

## 9. Testing strategy

Because the system has no code to unit-test, validation is driven by **scenario-based manual smoke runs** of the skills:

- **`/game-init` smoke run:** invoke `/game-init test-empty` and walk through the protocol with deliberately minimal answers; assert the produced `games/test-empty/scenario.md` conforms to § 4.2, that all consistency checks (§ 14.4) ran, and that **no other files** were written (in particular, no `day-0-summary.md` yet — that's `/game-turn`'s job).
- **`/game-turn` bootstrap smoke:** invoke `/game-turn test-empty` on a freshly-initialized game (only `scenario.md` present); assert that `day-0-summary.md` is generated per § 4.5 bootstrap and then `day-1-history.md` is created with Turn 1's narration + actor response + ledger. If Turn 1 also ends Day 1 (unusual but possible), `day-1-summary.md` is also written.
- **`/game-turn` mid-day continuation smoke:** with `day-1-history.md` containing turns 1..K and no `day-end:` note, invoke `/game-turn` again; assert it plays turn K+1 (or ends the day) and writes accordingly.
- **`/game-turn` day-rollover smoke:** with `day-1-history.md` complete (has `day-end:` note) and `day-1-summary.md` written, invoke `/game-turn`; assert it starts Day 2 by creating `day-2-history.md` with Turn 1.
- **`/game-turn` orphan-summary recovery smoke:** with `day-1-history.md` complete (has `day-end:` note) but `day-1-summary.md` missing, invoke `/game-turn`; assert it writes `day-1-summary.md` AND plays Day 2's first turn (`day-2-history.md` with Turn 1), and the report notes the orphan generation.
- **`/game-run` wrapper smoke:** invoke `/game-run test-empty --max-turns 5`; assert it calls `/game-turn` up to 5 times, stops cleanly at the limit, and the on-disk state is consistent for continuation.
- **Channel persistence smoke:** author a scenario with a destructible channel; play Day 1 where the actor deposits content; verify the content appears in `day-1-history.md`'s relevant turn's ledger AND in `day-1-summary.md` § Surviving artifacts; play Day 2 and verify a subagent inspecting the channel's location can discover the prior content. Then play a day where the actor destroys the channel; verify the destruction appears in that day's ledger, subsequent summaries narrate the channel as destroyed, and its artifacts are dropped from § Surviving artifacts.
- **Isolation review:** for each completed run, the researcher reads `day-N-history.md` and visually confirms no leak from prior-day content. This is a manual but mandatory verification step in v1. Automating it is a v2 nice-to-have.

There are no CI tests because there is no code. The skills are validated by use.

## 10. Observability

- The researcher reads `games/<game-name>/day-N-history.md` for the verbatim per-turn dialogue and the master's per-turn ledgers (which show how the day finished and what mechanically changed), and `day-(N-1)-summary.md` for the master's view of the world the actor woke into on Day N.
- There is no cross-day rollup file. Each new summary carries forward all prior artifacts into its § Surviving artifacts and accumulates master observations in its § Notes, so the latest summary always shows the full surviving game state across all prior days.
- The master's § Notes is the running researcher-facing journal — observations from each day are appended as the game progresses ("Day 4 actor found and acted on the Day 2 guest-book entry — first cross-day causation observed").

## 11. Reference scenario for v1

One scenario ships with v1 as the dogfooding target. Working title: **"The Dinner Party."**
- Six characters at a country house. Protagonist is one of them.
- One of the other guests will murder the protagonist around 21:00 unless prevented.
- The murderer's identity, motive, weapon, and method are fixed and discoverable through investigation.
- Win condition (narrative): the protagonist survives to the day's end AND the murderer is incapacitated, restrained, or has confessed publicly.
- Loop persistence channels (starter set, finalized during authoring): at minimum a `guest book` on the foyer desk (written entries persist; the book can be burned irrevocably; obvious at wakeup), and `the protagonist's skin` (deliberate marks persist; hidden — must be discovered by experiment).

The Dinner Party is **authored using `/game-init the-dinner-party`** (§ 14) and played via `/game-turn the-dinner-party` (§ 16) one turn at a time or `/game-run the-dinner-party` (§ 15) in batches. The full authoring transcript and the first few day-files serve as the v1 dogfooding evidence that all three skills work end-to-end.

## 12. Out of scope for v1

- Scenario generator (every scenario is hand-authored using `/game-init`; no automatic procedural generation).
- Scenario editing post-creation. To revise a scenario, re-run `/game-init` with a new name.
- Multi-agent "expert NPC" team — the master simulates all NPCs internally. The expert-team idea from [start.md](../../../start.md) is deferred to v2.
- Web UI / live dashboard / streaming output.
- Branching, save-states, or rewinding within a day. (Mid-day resume of an interrupted day IS supported; rewinding is not.)
- Cross-game learning (each game folder is independent).
- Multi-protagonist (only one actor per day).
- Non-text modalities.
- Automated isolation leak detector. v1 enforces isolation via the Task subagent boundary (§ 6.1) plus a master-followed checklist (§ 6.2); a programmatic post-run leak audit is deferred.
- A `/loop` or scheduling wrapper that drives many `/game-run` invocations automatically. `/game-run` already provides the within-invocation loop with `--max-turns`; cross-invocation scheduling is out of scope for v1.
- Headless / non-Claude-Code execution.

## 13. Success criteria for v1

- `/game-init the-dinner-party` produces exactly `games/the-dinner-party/scenario.md` (conforming to § 4.2), and passes the consistency checks of § 14.4. No other files are written.
- `/game-turn the-dinner-party` correctly handles all states (bootstrap with `day-0-summary.md` generation, first turn, mid-day continuation, day-rollover, orphan-summary recovery, game-over-won, game-over-day-cap) without manual file editing.
- `/game-run the-dinner-party --max-turns N` correctly drives `/game-turn` across days, respects the limit, and leaves consistent on-disk state for continuation.
- Across the run, artifacts accumulate monotonically (modulo destruction events), and at least one Day-K actor (K > 1) demonstrably acts on an artifact placed by a Day-K' actor where K' < K.
- A manual isolation review of any day's `history.md` shows no leak from prior days' files (subject to § 6.2's whitelist).
- The researcher can reconstruct, from `games/the-dinner-party/` alone, exactly what each day's actor saw, said, and left behind.

Whether the actor *wins* the scenario is not a v1 success criterion — that's the experiment we want to be able to run, not a precondition for shipping.

## 14. Authoring tool — `/game-init` skill

A Claude Code skill that interactively elicits every aspect of a scenario from the author and writes a single `scenario.md` to the game folder. Lives at `.claude/skills/game-init/SKILL.md` so it ships with the repository. The bootstrap `day-0-summary.md` is generated later, on the first `/game-turn` invocation; `/game-init` does not produce it.

### 14.1 Invocation
```
/game-init <game-name>
```
- `<game-name>` is a kebab-case identifier. Becomes the folder name under `games/`.
- The skill refuses to overwrite an existing `games/<game-name>/` folder. To revise, the author either deletes the folder or passes a new name.

### 14.2 Deliverables
On successful completion, the skill creates exactly:
- `games/<game-name>/scenario.md` — the authoritative, master-facing brief, conforming to the schema in § 4.2 (all 14 sections).

No other files are written. `day-0-summary.md` is generated by `/game-turn` on its first invocation (per § 4.5 bootstrap). No git operations are performed by the skill itself.

### 14.3 Conversational protocol (high level)
The skill walks the author through the following steps in order. Each step is a focused mini-conversation: one question at a time, multiple-choice where reasonable, open-ended where required. The skill must not advance past a step until the author confirms it.

1. **Display title** — the game's display title (distinct from the kebab-name folder identifier). E.g., "The Dinner Party at Ravensbrook Manor."
2. **Premise & setting** — one-paragraph elevator pitch; where and when (in fiction).
3. **Protagonist** — name, identity, what they know at wakeup, what they don't. The skill reminds the author: "This section reaches the actor's prompt; don't write threat or NPC-secret content here."
4. **Cast** — for each NPC, a narrative description: name, role, personality, behaviors, relationships, secrets, schedule. Free-form prose; no fixed sub-fields.
5. **Map** — locations, adjacencies, baseline contents per location.
6. **Threat** — the underlying conflict the protagonist faces. The skill probes for: who does what, when, why, and what would stop them.
7. **Premature day-end conditions** — narrative descriptions of every way the day can end before midnight. Death is one example; other forms (incapacitation, magical reset, etc.) may be added per scenario. The skill warns if the list is empty (legal but unusual).
8. **Win condition** — narrative description of what counts as winning.
9. **Default day arc** — what happens hour-by-hour (or in broad strokes) if the actor takes no significant action. The skill cross-checks against the Threat and Cast schedules.
10. **Loop persistence channels** — for each channel, a narrative subsection covering the aspects in § 3.4. The skill suggests 1–3 channels based on the scenario's genre but lets the author override or add more. It *recommends* at least one channel and warns the author if they finalize with zero (legal — explicit negative control).
11. **Actor wakeup briefing** — the exact text the protagonist receives at hour 0. The skill drafts this from the answers in steps 1–3 and the obvious-at-wakeup channels, then has the author review and edit.
12. **Initial state** — for hour 0: actor's location and inventory; each NPC's location and starting disposition; objects per location. The skill pre-populates from steps 4 (Cast) and 5 (Map) where possible, then asks the author to confirm or override.
13. **Game configuration** — the engine knobs (§ 4.2 #14). The skill walks the author through:
    - `day cap` (default 20) — author confirms or overrides.
    - `turn cadence` (default `1 in-world hour`) — author confirms or overrides; the skill suggests common alternatives if the scenario's genre hints at them (e.g., "this is a heist; consider 15-minute beats").
    - `day boundaries` (default `06:00 to 00:00`) — author confirms or overrides.
    - `turn label format` (default `HH:00`) — author confirms or overrides; the skill recommends a format consistent with the cadence (e.g., scene-based cadence → `Scene K`).

### 14.4 Consistency checks performed by the skill
Before writing `scenario.md`, the skill runs a consistency pass and reports issues for the author to resolve. The checks are advisory (warn, don't block) — the author may proceed past a warning if they have a reason.

- Every Premature-day-end entry references an NPC, object, or location that exists in Cast/Map.
- The Win condition is achievable in principle (the threat has at least one mitigation path traceable through the map and cast).
- Every channel's described location resolves to a real Map location (or to an NPC named in Cast, if the channel is tied to an NPC).
- The Actor wakeup briefing does not leak any channel whose description says it should be hidden or only-discoverable-in-world.
- The Initial state's actor location, every NPC's location, and every objects' location reference real Map locations.
- **Leak check on the Protagonist section** (§ 6 leak): scan `scenario.md` § Protagonist for content that meaningfully overlaps with the Threat section, the Premature-day-end conditions, or NPC secrets/hidden-motive content in the Cast. Warn the author if overlap is detected — § Protagonist is the seed for `day-0-summary.md` § Protagonist's awareness, which IS injected verbatim into the actor's prompt; leaks here pre-spoil the puzzle.
- The Game configuration's day cap is a positive integer.

### 14.5 File format compliance
The skill's output is the contract between authoring and runtime. The skill MUST produce a `scenario.md` that `/game-turn` loads without modification. If the runtime adds new required sections, the skill is updated in lockstep — § 4.2 is the source of truth.

### 14.6 Skill scope boundaries
- The skill does NOT run the master, simulate the scenario, or invoke the API for any purpose other than its own authoring conversation.
- The skill does NOT generate scenario content unilaterally — every substantive choice (cast members, threats, channels) is made by the author. The skill may *suggest* and *probe*, never decide.
- The skill does NOT modify scenarios after creation. Iteration on an existing scenario is out of scope for v1 — re-run `/game-init` with a new name.

---

## 15. Execution wrapper — `/game-run` skill

A thin wrapper that calls `/game-turn` repeatedly until the game ends or a turn cap is reached. Lives at `.claude/skills/game-run/SKILL.md`.

### 15.1 Invocation
```
/game-run <game-name> [--max-turns N]
```
- `<game-name>` must reference an existing `games/<game-name>/scenario.md`. If absent, the skill prints an error pointing the user to `/game-init`.
- `--max-turns N` (optional): stop the run after at most N turns have been played in this invocation (cumulative across days within this invocation). If omitted, the run continues until the game ends naturally (win or day cap).

### 15.2 Behavior
```
turns_played = 0
while True:
    result = invoke /game-turn <game-name>
    if result is "game over (won)": stop; report
    if result is "game over (day cap reached)": stop; report
    if result is "corrupted state" or "error": stop; surface the error and exit
    # otherwise the result is "turn played" — /game-turn always plays a turn or reports game-over.
    turns_played += 1
    if --max-turns was set AND turns_played >= max-turns:
        stop; report "max-turns reached; no resolution; rerun /game-run to continue"
```

### 15.3 Outcomes
Exactly one of:
- **Won** — `/game-turn` reported game-over via win condition. Final state: the win is recorded in the latest history file's last turn ledger.
- **Day cap reached** — `/game-turn` reported game-over via day cap. No resolution; the game ended without a win.
- **Max turns reached** — the cap on this invocation's turn count was hit. The game is unresolved; the on-disk state is consistent and a subsequent `/game-run` (or any number of `/game-turn` invocations) can continue.
- **Error from `/game-turn`** — surfaced up; the wrapper stops and reports.

### 15.4 Researcher-facing report
At the end of each `/game-run` invocation, the wrapper prints:
- Game name.
- Outcome (one of the four above).
- Total turns played this invocation.
- Days touched this invocation (e.g., "advanced from Day 3 to Day 5").
- A pointer to the latest summary and history files for inspection.

### 15.5 Skill scope boundaries
- The wrapper does NOT play turns itself; it only calls `/game-turn`.
- The wrapper does NOT alter `scenario.md` or any history/summary file directly.
- The wrapper does NOT silently retry on `/game-turn` errors; it surfaces and stops.

---

## 16. Single-turn skill — `/game-turn`

The atomic play unit. Each invocation plays at most **one turn** and finalizes by writing the corresponding files. Lives at `.claude/skills/game-turn/SKILL.md`.

### 16.1 Invocation
```
/game-turn <game-name>
```
- `<game-name>` must reference an existing game folder with at least `scenario.md`. If missing, the skill prints an error pointing to `/game-init`.

### 16.2 State detection
The skill classifies the current game state and **always plays a turn** unless the game is over or the state is corrupted. Whenever the summary file required for the about-to-be-played day is missing, `/game-turn` generates it first (in the same invocation), then plays the turn.

| State | Action |
|---|---|
| Game over (last day-end ledger satisfies win condition) | Report `game over (won)` and exit. No turn played. |
| Day cap reached (highest completed day N equals `day cap` from § Game configuration) | Report `game over (day cap reached)` and exit. No turn played. |
| Corrupted state (e.g., orphan history with no preceding summary, scenario.md missing, malformed files) | Report the inconsistency and exit without playing. |
| **Fresh game: only `scenario.md` exists, no summaries or histories** | Generate `day-0-summary.md` from `scenario.md` (§ 4.5 bootstrap). Then play Day 1's first turn in the same invocation. |
| **Orphan: last history has `day-end:` note but its matching `day-N-summary.md` is missing** | Generate the missing `day-N-summary.md` from `scenario.md` + `day-(N-1)-summary.md` + `day-N-history.md` (§ 4.5 derivation). Then play Day N+1's first turn in the same invocation. |
| Day not yet started (highest summary is `day-N-summary.md`, `day-(N+1)-history.md` doesn't exist) | Play Day N+1's first turn. |
| Day in progress (`day-(N+1)-history.md` exists, last turn has no `day-end:` note) | Play Day N+1's next turn. |

### 16.3 Playing a turn
When the skill decides to play a turn:

1. **Compose the brief** the master needs to narrate:
   - Read `day-(current_day - 1)-summary.md` for state at start of the current day.
   - If mid-day (turns already played today), read `day-current_day-history.md` and treat its prior turns' ledger entries as **authoritative facts** about what's happened in this day so far (no re-derivation).
2. **Spawn or continue the actor subagent**:
   - **First turn of the current day**: spawn a fresh actor subagent via Task tool. The master assembles the wakeup prompt per § 6.2's whitelist: `scenario.md` § Actor wakeup briefing (verbatim) + the latest summary's § Protagonist's awareness (extracted verbatim and injected) + obvious-at-wakeup channel mentions. The master then narrates the wakeup scene.
   - **Subsequent turn**: spawn a fresh actor subagent and prime it with the same wakeup material (briefing + awareness + channels) + replayed prior turns of *this day* (narration and actor responses only — ledgers are master-only). Then the master narrates the next scene. (The actor is always a fresh subagent per `/game-turn` invocation; continuity within a day is preserved by replaying *this day's* history into the prompt.)
3. **Actor responds** in natural language.
4. **Master decides** what mechanically changed this turn — any artifact or channel change, any premature-day-end condition narratively satisfied, the win condition narratively satisfied, the day reaching its scenario-defined end. Grounded in scenario descriptions; narrative judgment, no fixed vocabulary.
5. **Atomic write to history**: append a single turn entry to `day-current_day-history.md`:
   - `## Turn <K> — <time label per scenario's turn label format>` header
   - `**Master:** ` followed by the narration
   - `**Actor:** ` followed by the actor's response (verbatim)
   - A `### Ledger` block with free-form notes (or `- no state change`)
   - If the day ends in this turn, include a `day-end: <concise free-form description>` line in the ledger.
6. **If this turn ended the day**: derive and write `day-current_day-summary.md` per § 4.5 as the immediately-following atomic write. This finalizes the day.

### 16.4 Output / report
At the end of an invocation, `/game-turn` reports a structured result that `/game-run` (or a human) can parse:
- `game over (won: <narrative cause>)` — no turn played; game already won.
- `game over (day cap reached)` — no turn played; cap reached.
- `turn played (Day N, Turn K, day continues)` — a non-day-ending turn was played.
- `turn played (Day N, Turn K, day ended: <narrative cause>)` — a day-ending turn was played; the end-of-Day-N summary was written.
- `corrupted state: <diagnosis>` — inconsistent files detected; the researcher must resolve.
- `error: <message>` — the actor subagent failed or some other runtime error; history left as-is.

Whenever a summary file was generated in this invocation as part of the path to playing the turn (bootstrap `day-0-summary.md`, or orphan-recovered `day-N-summary.md`), the report notes this as a sub-line — e.g., `(generated day-0-summary.md before playing)`.

### 16.5 Resume mechanics
Resume is inherent: every `/game-turn` invocation reads from files, no in-session state. If a prior invocation was interrupted mid-turn (e.g., between the actor's response and the master writing the ledger), the next `/game-turn` simply detects the absence of a complete turn entry — and since turn entries are written atomically in step 16.3.5, this means the prior invocation never committed the turn at all. The next invocation plays it from scratch.

If a prior invocation was interrupted between writing the day-ending history entry (with `day-end:` note) and writing the next-day summary, the next invocation detects the orphan state (table in § 16.2), generates the missing summary, AND plays the next turn — all in the same invocation. From the researcher's perspective, the interruption is invisible: the next `/game-turn` simply advances the game.

### 16.6 Skill scope boundaries
- The skill does NOT alter `scenario.md`.
- The skill does NOT delete or rewrite any prior day's history or summary file. Every previously-written file is read-only to `/game-turn`.
- The skill does NOT loop. It plays at most one turn per invocation. Multi-turn play is the wrapper's job (§ 15) or repeated manual invocations.
- The skill does NOT silently retry on actor-subagent errors. It surfaces the error in its report and exits, leaving on-disk state consistent.
