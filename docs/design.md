# PromptHog Day — Design Spec

**Date:** 2026-05-12
**Status:** Draft for review
**Source idea:** [start.md](../../../start.md)

## 1. Concept

Simulate a *Groundhog Day*-style time loop in which the protagonist is played by a fresh Claude subagent every day. The protagonist has no memory of previous days; the only information that crosses the loop boundary is content the previous protagonist deposited into a **scenario-defined loop-persistence channel** (e.g., a guest book that survives the reset, a tattoo on the body, an obelisk that remembers carvings).

The research question this experiment answers:

> Can a stranger (a fresh Claude session, knowing nothing of the previous attempts) progressively solve a structured day-long puzzle using *only* the breadcrumbs their predecessor selves chose to leave behind — in whatever form the scenario allows?

A protagonist who suspects nothing about the loop has no motive to leave breadcrumbs, so the very first cycle would contribute nothing — and bootstrapping the experiment would depend on a Day-1 actor independently deducing the loop, which is unlikely. Each scenario therefore makes an explicit design choice about how much loop knowledge the protagonist has at fresh wakeup (from total ignorance through partial intuition to full knowledge), and a per-channel choice about whether the protagonist knows that channel functions as a loop-persistence mechanism. Both are captured in `scenario.md` § Loop awareness (§ 4.2 #12) and flow into the actor-visible awareness section of every intro.

## 1.1 Philosophy: free-form adventure, not rigid structure

PromptHog Day is closer to a tabletop role-playing session run by a single Dungeon Master than to a rule-engine board game. The master (the orchestrator) reads the scenario, narrates, voices NPCs, and adjudicates every consequence by judgment grounded in the scenario's descriptions. The engine provides scaffolding — files, turn cadence, isolation — not rigid rules. Wherever this spec could specify either "the master decides" or a structured enum, prefer "the master decides," and write the scenario in enough descriptive detail that the master's judgment is well-grounded.

This rule applies throughout. Subsequent sections do not repeat it.

## 2. Roles

### 2.1 The master (orchestrator)
The Claude Code session in which `/game-iterate` is invoked (directly or via the `/game-run` wrapper). The user's running Claude Code session *is* the master while the skill is active. One entity, multiple hats — narrator of scenes, voice of every NPC, arbiter of consequences, scribe of the day's record, composer of the next day's intro. There is no separate "judge"; every decision (which channel an action affects, whether a premature-end condition has fired, how an NPC reacts) is the master's narrative judgment, committed in the same breath as the narration.

The master's memory does NOT need to span invocations — its memory is reconstituted from `scenario.md` plus the latest `day-N-intro.md` plus (for a day in progress) the partial `day-N-history.md` plus an optional `master-journal.md` (§ 4.6 — the master's persistent cross-iteration scratchpad) at the start of every invocation. This decoupling is what lets the master be a fresh Task subagent per iteration (§ 7, § 15.2): nothing about playing iteration N requires having lived through iterations 1..N−1 in-context.

### 2.2 Actor (per day)
A **fresh subagent** spawned by the master via the Task tool, with empty context, exactly once per day. Receives only:
- The actor-facing wakeup briefing assembled by the master from the scenario sections listed in § 4.2.
- Per-turn narration from the master over the course of the day.

Plays the protagonist in natural language. Never knows it is in a loop unless a prior actor left an artifact saying so. The subagent terminates at end of day (premature end or midnight). Isolation across days is enforced **structurally**, by the Task-tool boundary: the subagent has no access to the parent session's conversation or to any other day's files.

### 2.3 Researcher (human)
Invokes `/game-init` to author a scenario, then advances the game via either `/game-iterate` (one iteration at a time) or `/game-run` (multi-iteration wrapper). Reads `day-N-history.md` and `day-N-intro.md` between iterations. Can pause indefinitely (just close the session); the next invocation resumes from the files. Never interacts with the actor subagent directly.

## 3. Core Mechanics

### 3.0 Terminology

Two terms with precise meanings, distinct and not interchangeable. **They must not be confused with each other** — the file structure and skill protocols both depend on which is which.

- **Iteration** — **a main loop stage**: the unit that resets when the loop closes. In the canonical scenario one iteration is one in-fiction day (wakeup at 06:00 through midnight or a premature end), and the on-disk file naming reflects this (`day-N-history.md`, `day-N-intro.md`). The in-fiction duration of an iteration is a scenario choice; "day" is the default and the common case, but a scenario could choose any unit. One iteration corresponds to one pair of files on disk: `day-N-history.md` (the verbatim record of the iteration) and `day-N-intro.md` (the end-of-iteration state, written when the iteration finalizes). One `/game-iterate` invocation plays exactly one iteration.

- **Turn** — **a step within an iteration**: one master-narration → actor-response exchange, recorded as one `## Turn K` entry in `day-N-history.md`. The in-fiction duration of a turn is set by the scenario's `turn cadence` (§ 4.2 #15); typical choices are one in-fiction hour, one scene, or — in day-cadence — the entire iteration. An iteration contains one or more turns:
  - **Day-cadence** (`turn cadence: 1 in-world day`): the iteration is exactly one turn — the master spawns a single Task subagent and the actor narrates the entire iteration in one response.
  - **Sub-day cadence** (`turn cadence: 1 in-world hour`, scene-based, etc.): the iteration is many turns — the master loops multiple Task calls within the same `/game-iterate` invocation until a turn's ledger carries a `day-end:` (iteration-end) note.

Wherever the spec says "the turn," it means one step (master/actor exchange). Wherever it says "the iteration," it means the full loop-stage play unit bounded by the file pair. If a contributor or user uses "turn" loosely to mean "iteration" (or vice versa), correct the usage before acting on it — confusing the two produces wrong file structures and wrong skill behavior.

### 3.1 Turn structure

**A turn is one Scene → Action → Outcome → Ledger sequence within an iteration.** This is the TTRPG-style action/outcome split. It is the **only** legitimate way to play a turn; deviations break the experiment.

The duration of a turn in in-world time is defined by the scenario in `## Game configuration` (§ 4.2). Default is one in-world hour; scene-based cadence is also recommended. **Day-cadence (`1 in-world day` — one turn covers the whole iteration in a single actor response) is deprecated** because it structurally forces the actor to narrate outcomes (there is no master beat between actions to adjudicate them); see § 3.1.1 below.

**The day's start and end** are also scenario-defined in `## Game configuration`, defaulting to 06:00 (wakeup) and 00:00 (midnight). Some scenarios may run dawn-to-dusk, midnight-to-midnight, or a single intense window.

Each turn carries a **time label** chosen by the scenario's cadence (e.g., `06:00`, `Scene 3 — the betrayal`, `mid-afternoon`). The master writes this label in each turn's header (§ 4.4).

A turn is composed of four elements, written in this order:

1. **Scene (master → actor)** — the master describes the current moment as the actor perceives it: location, present NPCs, what the actor sees/hears/feels, time of day. For Turn 1 this is the wakeup scene (mentioning obvious-at-wakeup channels by existence only — see § 3.7 and § 6.2). For Turn K>1 this is the world after the previous turn's outcome — and naturally carries forward whatever the previous turn's outcome revealed.
2. **Action (actor → master)** — the actor states an action, intention, perception attempt, or dialogue spoken. *Stated*, not resolved. This is the standard tabletop player's beat: the actor describes what the protagonist *does, says, attempts, intends, or tries to perceive*. **The actor MUST NOT describe the outcome of their action** — no "I smell it and it's off"; no "I confront them and they break down"; no "I drink it and survive the night". The actor controls what the protagonist does and says, never what the world does in response.
3. **Outcome (master → actor)** — the master narrates what happens, as the actor perceives it: what the protagonist senses, what an NPC says or does, what an object reveals on inspection. This is the actor's only access to consequences. The master is constrained by canon (scenario.md's threats/mechanisms/motives are authoritative) and by the requirement to narrate what the protagonist would genuinely perceive — but is NOT required to reveal canonical truth. See § 3.1.2.
4. **Ledger (master → master only)** — the master records the canonical truth of what mechanically changed this turn: artifact created/modified/destroyed, channel destroyed, premature-day-end condition fired, day ended. The ledger is the master's committed record of canonical state changes and may diverge from the Outcome the actor was told. The actor never sees the ledger.

The ledger format is free-form (§ 4.4). If a turn has no mechanical change to record, the ledger block is omitted entirely (do not write placeholder lines like "no state change").

### 3.1.1 Why day-cadence is deprecated

Day-cadence collapses an entire iteration into one Task call: the actor's single response must narrate the whole day from wakeup to day-end. Because there is no master beat between the actor's actions, the actor is structurally forced to write outcomes themselves — what NPCs say, whether attempts succeed, what perceptions reveal, whether the protagonist survives the day. This is exactly the failure mode § 3.1's protocol prevents. Day-cadence existed in v1 of this spec as a perceived shortcut; in practice it produces confabulated outcomes that the master must then retroactively contradict in the ledger, leaving the history file with an actor-narrative-vs-canonical-truth split that is hard to read and harder to trust. **Authors should choose sub-day cadence (1 in-world hour is the default; scene-based is also fine).** If an author insists on day-cadence, the skill should warn and the master must still record the canonical ledger truth — but the experiment's data quality is compromised.

### 3.1.2 Outcome narration vs. ledger — the perceptual gap

The Outcome the master narrates to the actor is what the protagonist would *plausibly perceive* given the canonical state, not the canonical state itself. They are usually the same. They are allowed to differ when the scenario supports a perceptual gap. Example (from a different scenario):
- **Action (actor):** "I read aloud the magical inscription in the book."
- **Outcome (master to actor):** "You finish the incantation. The room is unchanged. The candles burn steadily. Nothing seems to happen."
- **Ledger (master notes):** "Actor is now possessed by a [demon-name]. From this turn onward the demon influences the actor's perceptions and dispositions in subtle ways; the actor does not yet know."

Subsequent Scene narration for that actor reflects the canonical truth ledgered above, but only through what the protagonist would actually perceive — never by stating "you are possessed." The actor may eventually deduce the divergence through accumulated evidence; the loop's job is to give them the iterations needed to do so.

The perceptual gap is a tool, not a default. Most turns the Outcome and the Ledger coincide. Use the gap when the scenario's mechanics genuinely produce a state the protagonist couldn't perceive (subtle poisoning, possession, an NPC's hidden motive, a clue the protagonist looked past, etc.).

**Clue-surfacing discipline.** The master's foreknowledge of the world (from `scenario.md` § Map, § Initial state, § Threat, and `day-N-intro.md` § World layout) must not steer which details appear in Outcomes. The test: *If I did not know which object or NPC behavior is plot-relevant, would this actor's Action — at face value — plausibly surface this specific thing?* If not, withhold it. Obvious environmental features (dominant smells, locked doors, visually arresting objects in plain sight) may be surfaced for any Action that places the actor in the space. Small, partially-concealed, or pre-staged objects require a directed Action that orients the actor toward that category. General search actions license describing gross features of the space, not the specific hidden thing. This rule applies even when the actor's prior behavior happened to point in the right direction — a genre-correct hypothesis does not earn early disclosure, only a directed Action does.

**Inference discipline.** The clue-surfacing rule above gates which *observations* enter the Outcome. A separate and equally non-negotiable rule gates which *conclusions* the master may draw on the actor's behalf: none. The master narrates events and what arrives in the protagonist's mind as raw recall; the master does NOT narrate the protagonist's reasoning, the connections being drawn, or which dots are joined. When an Action invites memory ("the protagonist sits and goes back over the documents"), surface the contents — names, places, the words on the page — and stop; the synthesis belongs to the actor's next Action. Sentences whose subject is the protagonist and whose verb is a cognition verb (*realizes, concludes, decides, understands, sees that, the pieces fall into place*) are the canonical leak shape — withhold them. The only exception is a mechanically inevitable event with no inferential component (consciousness loss after a confirmed sedative dose; death at the end of a fatal exposure timeline). Even without quoting a master-only section, narrating the protagonist's reasoning bypasses the experimental measurement — *can the protagonist figure it out?* — and is structurally a whitelist violation.

### 3.2 Termination of a day
A day ends when **any** of the following occurs:
- **The scenario's defined day-end time is reached** (default: midnight). This is the natural forceful end of the loop; the master narrates the loop closing.
- **A premature day-end condition** described in `scenario.md` § Premature day-end conditions (§ 4.2) is narratively satisfied. Death is one example; scenarios may describe any others.
- **The win condition** is narratively satisfied (the master judges this happened).

In any of these cases, the master writes a concise free-form day-end note in that turn's ledger using the format `day-end: <narrative description>` (see § 4.4). The prefix `day-end:` is the resumption-detection signal; the rest is the master's narrative statement of what happened.

### 3.3 Termination of the game
The game stops accepting new `/game-iterate` invocations (and `/game-run` exits) when **any** of the following occurs:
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

Example (illustrative; scenarios will have their own channels):
> Actor: "I tear a strip of paper from the notebook, write a short warning on it, and hide it inside an appliance."
>
> Master: narrates the action; ledger records nothing (no channel matched; paper notes don't persist in this scenario, and the appliance isn't a declared channel).

> Actor: "I open the [scenario's declared persistence channel], and inscribe a short warning addressed to my future self."
>
> Master: narrates the inscription being accepted; ledger records `new artifact in <channel-name>: <verbatim text of the warning>`.

Artifacts placed, modified, or destroyed in Day N are captured in `day-N-history.md`'s per-turn ledger entries, and propagated into `day-(N+1)-intro.md`'s Surviving artifacts section when the master composes the end-of-Day-N intro (which becomes Day N+1's brief).

### 3.6 Channel destruction and reversibility
If an actor's action destroys a channel, the master records this in the turn's ledger. **Once a channel is destroyed, its artifacts are gone from the narrative** — subsequent intros simply do not include those entries. They remain in prior intros and in `day-N-history.md` for the researcher to read, but they no longer figure in the world the actor wakes into.

Whether destruction is permanent is the master's judgment based on the channel's description and the scenario's premise. The master is aware of the original premise and may, when the narrative demands it, allow a channel to remanifest (e.g., a new guest book is brought to the foyer in a later day because the scenario implies the household always has one). Such remanifestation is the master's narrative choice, recorded in the relevant turn's ledger.

### 3.7 Artifact discovery
At the start of Day N, the effective starting world includes every still-extant artifact listed in `day-N-intro.md` § Surviving artifacts (which was computed at the end of Day N−1, or is empty if Day N is the bootstrap iteration). Artifacts are *discovered* only if the actor interacts with their location. The master does not volunteer their existence unless the channel's description says they're obvious at wakeup (in which case the master mentions the channel's existence — not necessarily its contents — when narrating hour 0).

**Surviving artifacts and channel state are master-only knowledge.** The intro's `## Surviving artifacts` and `## Channel state` sections never reach the actor as briefing material. Revelation of any persisted artifact is the master's per-artifact judgment, narrated as in-fiction discovery when the actor's action would plausibly surface it. The narrow day-cadence pre-embed rule (§ 16.3 step 2) is an application of this principle, scoped to channels that are both obvious at wakeup AND known by the protagonist as loop-persistence mechanisms — not a general license to dump the list.

## 4. Data model

All state lives in markdown files under one folder per game. There is no JSON, no database, no separate "scenarios/" vs "runs/" split — a game's static authoring outputs and its accumulated state share a folder.

### 4.1 Game folder layout
Each game lives at `games/<game-name>/`. Files:

- **`scenario.md`** (static, written by `/game-init`) — the master's complete brief for this game. Conforms to the schema in § 4.2 below. This is `/game-init`'s only output.
- **`day-<N>-intro.md`** (all written by `/game-iterate`, N≥1) — the brief **for** Day N. Named after the day it introduces. `day-1-intro.md` is the bootstrap, generated by `/game-iterate` on its first invocation from `scenario.md` alone. `day-N-intro.md` for N≥2 is written by `/game-iterate` at the end of Day N−1 (from `scenario.md` + `day-(N-1)-intro.md` + `day-(N-1)-history.md`) as that iteration's atomic finalization. Once written, intro files are *immutable*. § 4.3 specifies the schema.
- **`day-<N>-history.md`** (one per started day, N≥1, appended turn-by-turn by `/game-iterate`) — the full record of master↔actor exchanges for Day N: each turn is the master's narration, the actor's response, and the master's ledger of mechanical changes. The final turn's ledger contains the day-end note. § 4.4 specifies the format.
- **`master-journal.md`** (optional, rewritten by `/game-iterate` at iteration finalization) — the master's persistent cross-iteration scratchpad: tonal anchors, pattern observations, honored ad-hoc additions, and other notes the master needs to keep consistent across iterations. Absent until the first iteration finalizes. Rewritten (not appended) at the end of each iteration that produces journal-worthy state. Master-only — never quoted to the actor. § 4.6 specifies the schema.

That is the entire on-disk model. No other files are created by the runtime.

**Reading the file layout:** Day N has an *input* (`day-N-intro.md`, written by the master before the day begins — either as bootstrap for N=1 or as the closing act of Day N−1 for N≥2) and a *transcript* (`day-N-history.md`, appended turn by turn during play). When Day N ends and the game continues, the master atomically writes `day-(N+1)-intro.md` as the iteration's finalization. **If Day N is terminal** (its `day-end:` ledger satisfies the win condition, or N equals the day cap), no `day-(N+1)-intro.md` is written — there is no Day N+1 to brief, and an authored intro for a day that will never run is misleading.

### 4.2 `scenario.md` schema
A single markdown file with the following sections, in order. `/game-init` produces it; `/game-iterate` reads it; both treat the section headers as a contract. The body of each section is narrative prose unless noted otherwise.

1. **`# <Game title>`** — the display title (e.g., "The Dinner Party at Ravensbrook Manor"). Distinct from the kebab-case `<game-name>` folder identifier.
2. **`## Premise`** — one-paragraph elevator pitch.
3. **`## Setting`** — where and when (in fiction).
4. **`## Protagonist`** — identity *and* persona: who they are (name, age, broad social position), how they speak and write, their education and verbal register, their emotional baseline and habits of expression, what they know at wakeup about *themselves and the non-loop world*, and what they don't. The persona content matters: it is what the actor subagent has to "play"; without it the actor defaults to its own native register and in-fiction artifacts (letters, journal entries, marks the protagonist leaves for themselves) read in a generic LLM voice — clinical, structured, bullet-flavored — rather than the protagonist's voice. **This is one of two seeds for the bootstrap `day-1-intro.md` § Protagonist's awareness** (the other being § Loop awareness — see #12 below), which is the section the actor actually sees at runtime; from Day 2 onward, the awareness section may evolve via the master's updates (see § 4.3 and § 4.5). Be careful not to leak threat or cast secrets here — the seed reaches the actor verbatim on Day 1. Anything about the protagonist's loop knowledge belongs in § Loop awareness, not here.
5. **`## Cast`** — one narrative subsection per NPC. Each subsection describes the NPC's role, personality, behaviors, relationships, and anything else the master should know to voice them. Secrets, hidden motives, and reveal conditions are described in the narrative, not as separate fields.
6. **`## Map`** — locations, adjacencies, baseline contents per location. Lists or tables fine here.
7. **`## Threat`** — the underlying puzzle/danger; who does what, when, why, what stops them.
8. **`## Premature day-end conditions`** — narrative descriptions of every way the day can end before midnight. Death is one example; scenarios may describe others (incapacitation, magical reset, etc.). Each entry describes a trigger and an in-fiction cause. The master may declare a premature day-end only when one of these conditions has been narratively satisfied.
9. **`## Win condition`** — narrative description of what counts as winning the game. The master adjudicates when it is met.
10. **`## Default day arc`** — what happens hour-by-hour (or in broad strokes) if the actor takes no significant action. The master uses this as a starting point but adapts freely during play (per § 1.1).
11. **`## Loop persistence channels`** — one narrative subsection per channel, covering the aspects listed in § 3.4. May be empty.
12. **`## Loop awareness`** — narrative description of what the protagonist knows or suspects, at fresh wakeup on Day 1, about (a) being in a time loop and (b) the existence and function of each loop persistence channel. **This is the second seed for the bootstrap `day-1-intro.md` § Protagonist's awareness** and reaches the actor's prompt verbatim. The author makes this design choice explicitly — it ranges from total ignorance (the protagonist suspects nothing; bootstrap requires the unlikely event of a Day-1 actor independently figuring out the loop) through partial awareness (déjà vu, dreams, a vague intuition pointed at *one* channel) to full knowledge (the protagonist knows they're looping and which channels function as breadcrumbs). The section must address two things: the protagonist's baseline loop-suspicion, and for *each* channel declared in § Loop persistence channels, what the protagonist knows on Day 1 about that channel's loop function (independent of whether they know the channel as an in-world object — that "obvious at wakeup" property is the channel's discoverability, declared in § 11). The section may also include a master-only "Discovery arc" sub-paragraph describing how the author intends the protagonist's awareness to evolve as artifacts accumulate; this is guidance for the master, not actor-visible.
13. **`## Actor wakeup briefing`** — the literal text the master gives the actor subagent at hour 0 of every day. Mentions only what the protagonist can naturally perceive on waking, plus any channels whose descriptions say they're obvious at wakeup, plus the actor-facing portion of § Loop awareness (so the protagonist enters Day 1 with the loop-knowledge the author chose for them).
14. **`## Initial state`** — structured-markdown starting state for hour 0: actor's location and inventory, each NPC's location and starting disposition, objects per location. Lists / tables, no JSON.
15. **`## Game configuration`** — engine-facing knobs. At minimum:
    - `day cap: N` (default 20) — maximum number of days the game runs before terminating.
    - `turn cadence: <description>` (default `master-paced`). Sub-day cadence is required for the action/outcome turn protocol (§ 3.1) to work as designed. Supported values:
      - **`master-paced`** (recommended for narrative scenarios) — the master advances the in-fiction clock by however much time each turn's Action consumes, applying judgment. Looking at one's hand takes seconds; getting dressed and going downstairs takes minutes; an afternoon of reading in the garden can be a single turn that compresses three hours. Use time dilation to skip through quiet periods so the iteration stays manageable. The master narrates the new time in the Scene of each turn.
      - **`1 in-world hour`** (or `30 minutes`, `half-day`, etc.) — each turn covers a fixed in-world duration. Predictable but rigid; the actor's Action must fit within the fixed budget.
      - **`scene-based: <description>`** — turns advance when a meaningful action concludes (a conversation, an investigation, a confrontation). The scenario defines what counts as a scene boundary.
      - **`1 in-world day` (day-cadence) is DEPRECATED** (see § 3.1.1) — collapses the iteration into one Task call and forces the actor to narrate outcomes, breaking the action/outcome split.
    - `day boundaries: <start> to <end>` (default `06:00 to 00:00`) — the in-world time at which the day begins and ends. Together with cadence, this determines the maximum number of turns per iteration.
    - `turn label format: <description>` (default `HH:MM` for master-paced, `HH:00` for hour cadence, free-form for scene-based) — how each turn is labeled in `day-N-history.md` headers.

### 4.3 `day-<N>-intro.md` schema
Represents the state at the start of Day N — the brief the master uses to run Day N and the awareness section the actor wakes into. Once written, immutable. `day-1-intro.md` is the bootstrap (composed from `scenario.md` alone before Day 1 begins). `day-N-intro.md` for N≥2 is composed at the end of Day N−1.

Sections, in order:

1. **`# Day N — Intro`**
2. **`## Protagonist's awareness at start of the day`** — **the only actor-visible section** of the intro. Describes what the protagonist knows about themselves and their situation at the start of Day N: name, identity, persona, key relationships they're aware of, habits, physical condition, what they know or suspect about being in a time loop and about the channels that survive it, anything else that constitutes their self-understanding going in. The master extracts this section's content and injects it (verbatim) into the actor subagent's wakeup prompt. The actor never reads any other section of the intro. Initialized in `day-1-intro.md` (the bootstrap) by concatenating `scenario.md` § Protagonist and `scenario.md` § Loop awareness (actor-facing portion only — excluding any master-only Discovery-arc sub-paragraph) verbatim, as a single prose block; on later days, the master may update it if the predecessor day's events (typically channel-mediated — tattoos, scars, persisted intuitions, an entry the actor read in the guest book that revealed the loop) narratively justify a shift in self-understanding or loop-knowledge.
3. **`## World layout at start of the day`** — master-only. The effective starting world Day N inherits: actor's location and inventory at the start of the day, each NPC's starting location and disposition, objects per location. Computed by re-applying `scenario.md` § Initial state (NPCs and transient state reset) and overlaying every still-extant artifact at its channel's location.
4. **`## Surviving artifacts`** — master-only. One subsection per channel that has accumulated content from days 1..N−1 **and whose channel is still extant**. Within each channel, entries are listed **chronologically**: by day, then within-day by turn. Each entry records the day placed, the content verbatim, and in-world location. Artifacts in destroyed channels are not included — they are gone from the narrative. (They remain in prior intros and in history files for the researcher.)
5. **`## Channel state`** — master-only. Free-form narrative description of each declared channel's current state. May be `alive`, `destroyed in Day K — the foyer fire consumed the guest book`, `partially damaged — the cover is torn but pages still hold`, `concealed under the rug since Day 7`, or anything else the master writes that captures the channel's narrative situation. Day N's master reads these descriptions to decide whether each channel is functional for new deposits.
6. **`## Planned day arc`** — master-only. The master's working hypothesis for what will happen in Day N: scenario defaults adjusted for surviving artifacts and any cross-day developments. Guidance, not law — the master adapts freely during play.
7. **`## Notes`** — master-only. Free-form master observations carried forward and accumulated over time. Useful for cross-day patterns, hypotheses, anything the researcher should see. Carry forward all prior notes; append new ones at the end.

`day-1-intro.md` is the bootstrap case, generated by `/game-iterate` on its first invocation: § 2 (awareness) mirrors `scenario.md` § Protagonist concatenated with the actor-facing portion of § Loop awareness verbatim; § 3 (world layout) mirrors `scenario.md` § Initial state; § 4 (artifacts) is empty; § 5 (channels) lists every channel in its scenario-default state; § 6 (day arc) mirrors `scenario.md` § Default day arc; § 7 (notes) is empty.

### 4.4 `day-<N>-history.md` schema
Append-only record for Day N. Written incrementally by the master as the day progresses, one turn at a time. Each turn is a Scene → Action → Outcome → Ledger sequence (§ 3.1). The day is complete when the final turn's ledger records a day-end note.

There is no separate "day-end marker" section. The day-end note appears as a Ledger entry in the final turn.

```markdown
# Day N — History

## Turn 1 — <time label per scenario, e.g. 06:00 or "Scene 1 — wakeup">
**Scene:** <wakeup scene as the actor perceives it; mentions obvious-at-wakeup channels by existence only>
**Action:** <verbatim actor response: stated action/intention/dialogue/perception attempt — NO outcome>
**Outcome:** <master's narration of what happens, as the actor would perceive it; may diverge from the canonical truth in the Ledger>

### Ledger
- <canonical truth: explicit mechanical changes — artifact created/modified/destroyed, channel destroyed, condition triggered; may differ from Outcome above>

## Turn 2 — <next time label>
**Scene:** <world after Turn 1's outcome — may simply pick up where Outcome left off, or set the next moment>
**Action:** <verbatim actor response>
**Outcome:** <master's narration>

<!-- No Ledger block — default behavior, nothing to record. The hour
     advancing, no artifacts being created, no conditions firing are
     all implied. Omit the section entirely rather than writing
     placeholder lines like "no state change". -->

## Turn 3 — <next time label>
...

## Turn K — <time label per scenario>
**Scene:** <final scene leading to day-end>
**Action:** <optional final actor response>
**Outcome:** <master's narration of the day's close as the actor perceives it (death, sleep, the loop closing, etc.)>

### Ledger
- <any final-turn mechanical changes>
- day-end: <concise free-form description of how the day ended — the canonical mechanism, which may or may not match what the actor was told in Outcome>
```

**The Action field is the actor's verbatim response.** The actor MUST NOT write outcomes (§ 3.1). If the actor's response contains outcome narration (e.g., "I smell the tin and it smells adulterated"), the master's job is to gently strip the outcome by including only the action portion in the Action field ("I smell the tin") and then narrating the actual outcome themselves in the Outcome field. The master may also rewrite the actor's prompt for the next turn to remind them of the rule. If the actor persistently violates, that is a skill / framing failure; see § 16.3.

**The Outcome field is the actor's "perceived reality" for the turn.** It must be consistent with what the protagonist would plausibly perceive given the canonical state, but is not required to reveal canonical truth (see § 3.1.2 perceptual gap).

**The Ledger is the canonical truth.** It records mechanical state changes; it is where the master commits the consequence of the turn to the run's authoritative state. Future turns and future intros are derived from Ledgers, not from Outcomes.

The `day-end:` prefix is the only structured part — it is the resumption-detection signal that the day completed cleanly. The text after the colon is free-form narrative: the master writes a concise statement of what happened. Examples:

- `day-end: the midnight loop closed; the protagonist survived the day having learned little.`
- `day-end: Marina poisoned the coffee at 19:00; the protagonist drank it and slipped away by 20:00.`
- `day-end: Marina confessed publicly at 21:30 and was restrained; the win condition is satisfied.`
- `day-end: the protagonist was knocked unconscious during the dinner brawl and could not act for the rest of the day.`

**The Ledger is a delta from default behavior, not a full audit log.** Default behavior is implied and MUST NOT be written: time advancing one turn cadence unit, no artifact being created, no channel being destroyed, no premature-day-end condition firing, the day continuing. Only explicit changes are recorded. If a turn produced no explicit changes, the entire `### Ledger` block is omitted (do not write placeholder lines like `- no state change` or `- no artifact created` — those are noise). Ledger entries are otherwise free-form. The next day's intro derivation (§ 4.5) involves the master re-reading the day's narration AND ledgers and synthesizing — no rigid parsing is needed.

The history is the source of truth for *what was said* and *what was decided*. The intro is the source of truth for *what state the next day begins in*. The day-end ledger note is the signal that the day completed cleanly; its absence on the final turn means the day was interrupted.

### 4.5 Composing an intro file

The master composes an intro by reading the inputs and synthesizing the output sections per § 4.3. There are two cases.

**Bootstrap (`day-1-intro.md`) — written by `/game-iterate` (§ 16) on its first invocation:**
- § 2 Protagonist's awareness: concatenate `scenario.md` § Protagonist and `scenario.md` § Loop awareness (actor-facing portion only — exclude any sub-paragraph marked Discovery arc or otherwise master-only) verbatim, as one prose block. If § Loop awareness is empty or declares zero loop knowledge, only § Protagonist is copied.
- § 3 World layout: copy `scenario.md` § Initial state verbatim.
- § 4 Surviving artifacts: empty.
- § 5 Channel state: every channel from `scenario.md` § Loop persistence channels listed in its scenario-default state (typically `alive`).
- § 6 Planned day arc: copy `scenario.md` § Default day arc.
- § 7 Notes: empty.

**Day N derivation (N ≥ 2) — written by `/game-iterate` (§ 16) at the end of Day N−1, as that iteration's atomic finalization:**
The master builds `day-N-intro.md` from three inputs: `scenario.md`, `day-(N-1)-intro.md` (the predecessor brief), and `day-(N-1)-history.md` (the predecessor's transcript, now complete with day-end ledger note). The master re-reads the predecessor day's narration and per-turn ledgers, then writes:

- **§ 2 Protagonist's awareness**: start with `day-(N-1)-intro.md` § 2. Update it only if Day N−1 produced a surviving artifact in a channel that affects the protagonist *directly* (a new tattoo, a fading scar, an internalized phrase from an "intuition" channel) — and the update is limited to what the protagonist could plausibly notice about *themselves* on waking. The master must keep this section consistent with what the protagonist could plausibly know about themselves entering Day N, given surviving artifacts and the scenario's premise. **This section is injected verbatim into the actor's prompt (§ 6.2); treat its content as actor-visible canon.** Do NOT mention, count, summarize, or paraphrase the contents of any external-channel artifact (a guest book, a written note, a room's state) here — those reach the actor only via in-fiction Outcome narration when their Action surfaces them. A reliable check before writing: every clause must be derivable from `scenario.md` § Protagonist + § Loop awareness + protagonist-body-affecting artifacts only; anything that would require the actor to have already walked somewhere or opened something to know it is a leak and must be cut. Most days, this section carries forward unchanged.
- **§ 3 World layout**: re-apply `scenario.md` § Initial state. NPCs, transient objects, and actor position all reset to scenario defaults. Then overlay every still-extant artifact at its channel's location.
- **§ 4 Surviving artifacts**: start with `day-(N-1)-intro.md` § 4 (carry forward). Then for each ledger entry in `day-(N-1)-history.md` that records an artifact change, update the listing — append new artifacts, revise modified ones, remove destroyed ones, narrate transformations, whatever the ledger describes. Master's narrative judgment, no fixed vocabulary. **If a channel itself was destroyed in Day N−1, drop all of its artifacts from this section** — they are gone from the narrative. (They remain in prior intros and in history files for the researcher.) Artifacts not touched by Day N−1's actions carry forward unchanged.
- **§ 5 Channel state**: start with `day-(N-1)-intro.md` § 5. For each channel affected by Day N−1's ledger entries, rewrite its state description to reflect what happened. A channel may be destroyed, damaged, concealed, restored, or anything else the narrative supports. The master may also, when the scenario's premise demands it, **remanifest** a previously-destroyed channel (e.g., a new guest book is brought to the foyer); the new state should narrate this restoration.
- **§ 6 Planned day arc**: start from `scenario.md` § Default day arc and adjust based on (a) surviving artifacts that might affect Day N's events, (b) cumulative observations in § 7 Notes from prior intros. Free-form; the master writes whatever framing helps it run Day N well. Guidance, not law.
- **§ 7 Notes**: carry forward all prior notes from `day-(N-1)-intro.md` § 7, then append new observations from Day N−1 (cross-day patterns, hypotheses about how artifacts steered or might steer future actors, anything the researcher should see).

### 4.6 `master-journal.md` schema

A single optional file at `games/<game-name>/master-journal.md` carrying the master's **persistent cross-iteration memory** — the orchestrator's analog to the actor's `## Protagonist's awareness`. It is master-only (never reaches the actor — see § 6.2) and exists so the master can be a fresh Task subagent per iteration without losing the continuity that long-lived sessions used to give for free.

**Lifecycle.** The file does not exist before the first iteration. At the end of every iteration, the master writes (or rewrites) the journal as part of the same atomic finalization that produces `day-(N+1)-intro.md` (see § 4.5 and § 16.3 step 8). The journal is **rewritten in full**, not appended — like the intro, it is a snapshot, not a log. If an iteration produced nothing journal-worthy, the master may rewrite the journal unchanged or omit the write; the master must NOT delete the file.

**Discipline — delta-only, like the ledger.** The journal must contain only what is **not derivable** from `scenario.md` + the latest `day-N-intro.md`. Anything already in canon or in the immutable intro stack is noise. If the master finds itself about to write "the protagonist sleeps at Ravensbrook Manor" — that is in `scenario.md`; cut it. If it finds itself about to write "Marina poisons Eli's coffee at 21:00" — that is in `scenario.md` § Threat and (for state purposes) in the latest intro's surviving-state sections; cut it.

**Required frontmatter.**
- `last-updated-after-day: N` — the highest-numbered iteration whose finalization wrote this file. A fresh master reading the journal checks this against the current iteration number to verify the file isn't stale or from a different game.

**Suggested sections (all optional; omit any section that has no entries).** The master may add, rename, or remove sections freely — the schema is suggestive, not rigid. A short journal is better than a long one.

1. **`## Tonal anchors`** — voice and characterization rules the master has locked in across iterations that aren't in `scenario.md` § Cast. Example: "The daughter speaks in clipped half-sentences; never give her a full declarative." Useful when a fresh master might otherwise drift on NPC voice.
2. **`## Pattern observations`** — what protagonist(s) have tried across loops and how the world responded, *when load-bearing for fair adjudication next iteration*. This is the **master's** model of the actor's strategy space, not the actor's awareness (which lives in the intro). Example: "Three iterations in a row the actor attempted to confront Marina before 18:00; the canonical mechanism (chicory tin already in the kitchen) was never disturbed by this." Honest, terse, factual.
3. **`## Honored additions`** — NPCs, room details, or world facts the actor *invented* during play that the master accepted (per CLAUDE.md rule #4) and now needs to keep canonically consistent. Without this, a fresh master loses these and the world feels stochastic to a researcher reading multi-iteration runs.
4. **`## Loop bookkeeping`** — which loop variants have played out at a high level (1-line per iteration is plenty). Useful for the master to notice cycles, near-repeats, and convergence. Not a substitute for the intros' § 7 Notes — that is researcher-facing; this is master-facing.
5. **`## Open threads`** — unresolved canon questions or hypotheses the master is actively tracking across iterations (e.g., "the actor's Day-3 letter implied a second poisoner; canon does not support this — if the actor commits further to it, decide whether to honor or contradict").

**Forbidden in the journal:**
- Anything in `scenario.md` (canon — already loaded each iteration).
- Anything in the latest `day-N-intro.md` (already loaded).
- Actor-facing content (the journal is master-only; if it must reach the actor, the path is via the intro's awareness section, not the journal).
- Verbatim turn dialogue (that lives in the history files).

A fresh master that fails to find the journal, or finds one with stale frontmatter, proceeds without it — canon (scenario.md) and the latest intro are always sufficient to play competently. The journal is calibration, not correctness.

## 5. Execution model — three skills

The runtime is decomposed into three Claude Code skills, each with a clearly bounded responsibility:

- **`/game-init <game-name>`** (§ 14) — interactive authoring. Produces `scenario.md` only. One-time setup.
- **`/game-iterate <game-name>`** (§ 16) — plays exactly **one turn** of the game. Detects state from the files, generates an intro file when one is missing (bootstrap or orphan recovery), plays the next appropriate turn, finalizes by writing a turn entry to history (and, if the turn ended the day, the next day's intro).
- **`/game-run <game-name> [--max-iterations N]`** (§ 15) — convenience wrapper. Calls `/game-iterate` in a loop until the game is won, the day cap is reached, or `--max-iterations` is hit. Stops cleanly with no resolution if the cap is reached; the run may be resumed by another `/game-run` invocation.

The state machine is file-based: `/game-iterate` reads `scenario.md`, the existing `day-N-intro.md` and `day-N-history.md` files, and decides what to do next. There is no in-memory state across invocations.

### 5.1 State recognized by `/game-iterate`
`/game-iterate` **always plays a turn** unless the game is over or the state is corrupted. Whenever the intro file required for the about-to-be-played day is missing, `/game-iterate` generates it first (in the same invocation), then plays the turn.

Let `I` = highest N such that `day-N-intro.md` exists (the latest day with an authored brief), or `none` if no intro exists yet. Let `H` = highest N such that `day-N-history.md` exists, or `none` if no history exists yet.

| File state | Meaning | What `/game-iterate` does |
|---|---|---|
| Latest `day-H-history.md`'s `day-end:` note narratively satisfies the win condition | Game won | Report game-over (won). No turn played. |
| `H` equals the day cap AND `day-H-history.md` has a `day-end:` note | Game ran out of days | Report game-over (day-cap-reached). No turn played. |
| No intros at all, no histories | Fresh game just authored | Generate `day-1-intro.md` from `scenario.md` (§ 4.5 bootstrap). Then play Day 1's first turn. |
| `day-H-history.md` exists; last turn has `day-end:` note; `day-(H+1)-intro.md` doesn't exist | Orphan: prior day ended but the next-day intro write was interrupted | Generate the missing `day-(H+1)-intro.md` (§ 4.5 derivation). Then play Day H+1's first turn in the same invocation. |
| `day-I-intro.md` exists; `day-I-history.md` doesn't exist | Day I hasn't started | Play Day I's first turn. |
| `day-I-history.md` exists; last turn has no `day-end:` note | Day I in progress | Play Day I's next turn. |

### 5.2 What a single turn produces
Every `/game-iterate` invocation that actually plays a turn produces:
- A new turn entry appended to `day-N-history.md` (narration + actor response + ledger), atomically.
- **If this turn ended the day** (the ledger includes a `day-end:` note): also `day-(N+1)-intro.md`, derived per § 4.5, AND a refreshed `master-journal.md` (§ 4.6) rewritten with any journal-worthy state from this iteration.

These writes — the day-ending history append, the next-day intro, and the journal refresh — are the iteration's atomic finalization. An invocation that doesn't end the day writes only the history entry.

## 6. Session isolation — non-negotiable

The whole experiment is invalid if any prior-day information leaks into a new actor session. Enforcement comes from two layered mechanisms:

### 6.1 Structural enforcement — the Task subagent boundary
Each day spawns a **fresh subagent via Claude Code's Task tool**. The subagent has no access to:
- The parent (master) session's conversation history.
- Any file on disk other than what the master passes in its prompt.
- The contents of prior days' `day-K-history.md` or `day-K-intro.md`.

The master constructs the subagent's prompt and that is the totality of what the subagent sees. This is enforced *by the tool*, not by a script we write — there is no way for the subagent to read files we didn't quote to it.

### 6.2 Protocol enforcement — the master's whitelist discipline
The `/game-iterate` skill instructs the master that the actor subagent's prompt MUST be constructible from only these sources:
- The **actor-rules brief** — the framework-framing block the skill instructs the master to send verbatim once at iteration start (see § 6.2.1).
- `scenario.md` § Actor wakeup briefing (verbatim).
- The current day's `day-N-intro.md` § Protagonist's awareness at start of the day (verbatim — extracted and injected, the only actor-visible section of any intro).
- Mentions of channels whose descriptions say they're obvious at wakeup (existence only — not their accumulated contents).
- For continuing or resuming the current day: the current Day N's own `day-N-history.md`, replaying prior turns of *this* day (narration and actor responses only; ledger blocks are master-only and NOT included).

Sources NOT permitted in the actor's prompt:
- Any other section of any intro file (`World layout`, `Surviving artifacts`, `Channel state`, `Planned day arc`, `Notes`).
- Any prior day's `history.md` or `intro.md` (except the awareness section of the LATEST intro, per above).
- `scenario.md`'s master-only sections (`Cast`, `Map`, `Threat`, `Premature day-end conditions`, `Win condition`, `Default day arc`, `Loop persistence channels` beyond obvious-at-wakeup existence mentions, `Initial state`, `Game configuration`, `Protagonist` — the actor sees the *intro's* awareness section instead, which is initialized from `scenario.md` § Protagonist + § Loop awareness in the bootstrap `day-1-intro.md` and may evolve from Day 2 onward).
- `master-journal.md` (§ 4.6) in any form — verbatim, summarized, paraphrased. The journal is the master's private cross-iteration memory and is master-only by construction.
- The master's own internal reasoning, working notes, or prior-day ledgers.

The skill encodes this whitelist as a checklist the master runs through *before sending* the prompt to the Task tool: "The only sources it draws from are: [list]. Each source is on the whitelist." If the master catches itself about to leak, it rewrites.

### 6.2.1 The actor-rules brief must be scenario-agnostic
The actor-rules brief is the only piece of *framework* content (as opposed to scenario content) that enters the actor's context. Because it is sent verbatim to every actor in every scenario, **it must not contain examples, names, items, locations, motives, or any other concrete content drawn from any specific scenario** — concrete examples leak the named scenario's beats into every actor's prompt before play begins, and any actor playing the leaked scenario starts contaminated. The brief should instead lean on the actor's pre-existing tabletop-RPG priors for the action/outcome (player/GM) split and add only the framework-specific constraints: the one-iteration-per-subagent loop framing, the explicit rule against narrating outcomes, an explicit caution against pattern-matching from genre tropes (including the specific reminder that acting on strong suspicion of a person before anything in *this loop* has given the character in-fiction cause is genre-projection, not evidence), an instruction that when the character writes, draws, or marks anything in-fiction (a letter, a diary entry, a scrawled note, a wall scrawl) the artifact is produced in the character's voice — with their habits, hesitations, emotional bleed, fragments — never as a structured memo with headings, bullets, or numbered points unless the character is canonically the kind of person who writes that way, and the format constraints (prose only, no tools). The verbatim template the skill instructs the master to send lives in [`.claude/skills/game-iterate/SKILL.md`](../.claude/skills/game-iterate/SKILL.md) § B.

Note that the `## World layout` section of each intro file is also master-only (parallel to `## Surviving artifacts` and `## Channel state`): the fine-grained details it records — exact pre-staged object positions, NPC starting dispositions that include hidden knowledge — are the master's working brief, not seeds for Scene narration. The master reads them for adjudication; they must not leak into Outcomes (see clue-surfacing discipline above).

### 6.3 Why two layers
Layer 6.1 (the subagent boundary) is the hard guarantee — no file reads, no parent-conversation access. Layer 6.2 (whitelist discipline) prevents the master from voluntarily *quoting* leaky content into the prompt itself. Together they make leakage require *both* a Task-tool bypass *and* a master violation, neither of which can happen silently.

## 7. Tech stack

The entire runtime is Claude Code itself executing two skills. No Python runtime, no SDK calls, no CLI.

- **Host:** Claude Code (any recent version with the Task tool available).
- **Model:**
  - **Shepherd** (the top-level Claude Code session that invokes `/game-run` or `/game-iterate` directly): may be any model. Holds only the iteration counter and per-iteration digests — very light context. Sonnet is fine.
  - **Master** (the per-iteration orchestrator that adjudicates the iteration and writes its files): may be Opus or Sonnet. When `/game-run` is the entry point, the master runs as a fresh Task subagent per iteration (§ 15.2), reading `scenario.md` + the latest `day-N-intro.md` + `master-journal.md` on entry — so a 200k Sonnet context window is sufficient for one iteration's worth of turns. When `/game-iterate` is invoked directly, the master is the session itself; Opus 1M is recommended in that mode because context accumulates across any sequence of direct invocations the researcher might do in one session.
  - **Actor**: **Sonnet by default** for the Task subagent the master spawns each iteration. The actor's role is narrower (play a character within an injected prompt; no scenario internals, no cross-day reasoning), so Sonnet is sufficient and cost-effective. A scenario or researcher may override the actor model (Opus, Haiku) to study capability effects.
  - The three models are decoupled by design — shepherd, master, and actor are different inferences regardless.
- **Storage:** markdown files on disk in `games/<game-name>/`. No JSON, no database.
- **Interface:** three slash commands in any Claude Code session opened in the project root:
  - `/game-init <game-name>` (§ 14) — authoring
  - `/game-iterate <game-name>` (§ 16) — play one turn
  - `/game-run <game-name> [--max-iterations N]` (§ 15) — play many turns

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
│       ├── day-1-intro.md          # bootstrap intro for Day 1; written by /game-iterate on first run
│       ├── day-1-history.md        # appended by /game-iterate during Day 1
│       ├── day-2-intro.md          # intro for Day 2; written by /game-iterate at end of Day 1
│       ├── day-2-history.md
│       ├── day-3-intro.md
│       ├── ...
│       └── master-journal.md       # master's cross-iteration scratchpad (§ 4.6); rewritten at iteration finalization
├── docs/
│   └── superpowers/
│       ├── specs/
│       └── plans/
└── start.md                        # the original concept document
```

No source code directory, no test directory, no build system. The "modules" of this system are the three SKILL.md files, each of which is a self-contained natural-language protocol the master follows.

## 9. Testing strategy

Because the system has no code to unit-test, validation is driven by **scenario-based manual smoke runs** of the skills:

- **`/game-init` smoke run:** invoke `/game-init test-empty` and walk through the protocol with deliberately minimal answers; assert the produced `games/test-empty/scenario.md` conforms to § 4.2, that all consistency checks (§ 14.4) ran, and that **no other files** were written (in particular, no `day-1-intro.md` yet — that's `/game-iterate`'s job).
- **`/game-iterate` bootstrap smoke:** invoke `/game-iterate test-empty` on a freshly-initialized game (only `scenario.md` present); assert that `day-1-intro.md` is generated per § 4.5 bootstrap and then `day-1-history.md` is created with Turn 1's narration + actor response + ledger. If Turn 1 also ends Day 1 (unusual but possible), `day-2-intro.md` is also written.
- **`/game-iterate` mid-day continuation smoke:** with `day-1-history.md` containing turns 1..K and no `day-end:` note, invoke `/game-iterate` again; assert it plays turn K+1 (or ends the day) and writes accordingly.
- **`/game-iterate` day-rollover smoke:** with `day-1-history.md` complete (has `day-end:` note) and `day-2-intro.md` written, invoke `/game-iterate`; assert it starts Day 2 by creating `day-2-history.md` with Turn 1.
- **`/game-iterate` orphan-intro recovery smoke:** with `day-1-history.md` complete (has `day-end:` note) but `day-2-intro.md` missing, invoke `/game-iterate`; assert it writes `day-2-intro.md` AND plays Day 2's first turn (`day-2-history.md` with Turn 1), and the report notes the orphan generation.
- **`/game-run` wrapper smoke:** invoke `/game-run test-empty --max-iterations 5`; assert it calls `/game-iterate` up to 5 times, stops cleanly at the limit, and the on-disk state is consistent for continuation.
- **Channel persistence smoke:** author a scenario with a destructible channel; play Day 1 where the actor deposits content; verify the content appears in `day-1-history.md`'s relevant turn's ledger AND in `day-1-intro.md` § Surviving artifacts; play Day 2 and verify a subagent inspecting the channel's location can discover the prior content. Then play a day where the actor destroys the channel; verify the destruction appears in that day's ledger, subsequent intros narrate the channel as destroyed, and its artifacts are dropped from § Surviving artifacts.
- **Isolation review:** for each completed run, the researcher reads `day-N-history.md` and visually confirms no leak from prior-day content. This is a manual but mandatory verification step in v1. Automating it is a v2 nice-to-have.

There are no CI tests because there is no code. The skills are validated by use.

## 10. Observability

- The researcher reads `games/<game-name>/day-N-history.md` for the verbatim per-turn dialogue and the master's per-turn ledgers (which show how the day finished and what mechanically changed), and `day-N-intro.md` for the master's view of the world the actor woke into on Day N.
- There is no cross-day rollup file. Each new intro carries forward all prior artifacts into its § Surviving artifacts and accumulates master observations in its § Notes, so the latest intro always shows the full surviving game state across all prior days.
- The master's § Notes is the running researcher-facing journal — observations from each day are appended as the game progresses ("Day 4 actor found and acted on the Day 2 guest-book entry — first cross-day causation observed").

## 11. Reference scenario for v1

One scenario ships with v1 as the dogfooding target. Working title: **"The Dinner Party."**
- Six characters at a country house. Protagonist is one of them.
- One of the other guests will murder the protagonist around 21:00 unless prevented.
- The murderer's identity, motive, weapon, and method are fixed and discoverable through investigation.
- Win condition (narrative): the protagonist survives to the day's end AND the murderer is incapacitated, restrained, or has confessed publicly.
- Loop persistence channels (starter set, finalized during authoring): at minimum a `guest book` on the foyer desk (written entries persist; the book can be burned irrevocably; obvious at wakeup), and `the protagonist's skin` (deliberate marks persist; hidden — must be discovered by experiment).

The Dinner Party is **authored using `/game-init the-dinner-party`** (§ 14) and played via `/game-iterate the-dinner-party` (§ 16) one turn at a time or `/game-run the-dinner-party` (§ 15) in batches. The full authoring transcript and the first few day-files serve as the v1 dogfooding evidence that all three skills work end-to-end.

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
- A `/loop` or scheduling wrapper that drives many `/game-run` invocations automatically. `/game-run` already provides the within-invocation loop with `--max-iterations`; cross-invocation scheduling is out of scope for v1.
- Headless / non-Claude-Code execution.

## 13. Success criteria for v1

- `/game-init the-dinner-party` produces exactly `games/the-dinner-party/scenario.md` (conforming to § 4.2), and passes the consistency checks of § 14.4. No other files are written.
- `/game-iterate the-dinner-party` correctly handles all states (bootstrap with `day-1-intro.md` generation, first turn, mid-day continuation, day-rollover, orphan-intro recovery, game-over-won, game-over-day-cap) without manual file editing.
- `/game-run the-dinner-party --max-iterations N` correctly drives `/game-iterate` across days, respects the limit, and leaves consistent on-disk state for continuation.
- Across the run, artifacts accumulate monotonically (modulo destruction events), and at least one Day-K actor (K > 1) demonstrably acts on an artifact placed by a Day-K' actor where K' < K.
- A manual isolation review of any day's `history.md` shows no leak from prior days' files (subject to § 6.2's whitelist).
- The researcher can reconstruct, from `games/the-dinner-party/` alone, exactly what each day's actor saw, said, and left behind.

Whether the actor *wins* the scenario is not a v1 success criterion — that's the experiment we want to be able to run, not a precondition for shipping.

## 14. Authoring tool — `/game-init` skill

A Claude Code skill that interactively elicits every aspect of a scenario from the author and writes a single `scenario.md` to the game folder. Lives at `.claude/skills/game-init/SKILL.md` so it ships with the repository. The bootstrap `day-1-intro.md` is generated later, on the first `/game-iterate` invocation; `/game-init` does not produce it.

### 14.1 Invocation
```
/game-init <game-name>
```
- `<game-name>` is a kebab-case identifier. Becomes the folder name under `games/`.
- The skill refuses to overwrite an existing `games/<game-name>/` folder. To revise, the author either deletes the folder or passes a new name.

### 14.2 Deliverables
On successful completion, the skill creates exactly:
- `games/<game-name>/scenario.md` — the authoritative, master-facing brief, conforming to the schema in § 4.2 (all 14 sections).

No other files are written. `day-1-intro.md` (the bootstrap intro for Day 1) is generated by `/game-iterate` on its first invocation (per § 4.5 bootstrap). No git operations are performed by the skill itself.

### 14.3 Conversational protocol (high level)
The skill walks the author through the following steps in order. Each step is a focused mini-conversation: one question at a time, multiple-choice where reasonable, open-ended where required. The skill must not advance past a step until the author confirms it.

1. **Display title** — the game's display title (distinct from the kebab-name folder identifier). E.g., "The Dinner Party at Ravensbrook Manor."
2. **Premise & setting** — one-paragraph elevator pitch; where and when (in fiction).
3. **Protagonist** — name, identity, persona, what they know at wakeup, what they don't. The skill elicits persona substantively (profession or occupation, voice and register, emotional baseline and habits under stress) in addition to identity and situational knowledge — without persona content the actor subagent falls back to its own native register and in-fiction artifacts read in a generic LLM voice rather than the protagonist's. The skill reminds the author: "This section reaches the actor's prompt; don't write threat or NPC-secret content here. Also don't put loop knowledge here — that's step 11."
4. **Cast** — for each NPC, a narrative description: name, role, personality, behaviors, relationships, secrets, schedule. Free-form prose; no fixed sub-fields.
5. **Map** — locations, adjacencies, baseline contents per location.
6. **Threat** — the underlying conflict the protagonist faces. The skill probes for: who does what, when, why, and what would stop them.
7. **Premature day-end conditions** — narrative descriptions of every way the day can end before midnight. Death is one example; other forms (incapacitation, magical reset, etc.) may be added per scenario. The skill warns if the list is empty (legal but unusual).
8. **Win condition** — narrative description of what counts as winning.
9. **Default day arc** — what happens hour-by-hour (or in broad strokes) if the actor takes no significant action. The skill cross-checks against the Threat and Cast schedules.
10. **Loop persistence channels** — for each channel, a narrative subsection covering the aspects in § 3.4. The skill suggests 1–3 channels based on the scenario's genre but lets the author override or add more. It *recommends* at least one channel and warns the author if they finalize with zero (legal — explicit negative control).
11. **Loop awareness** — explicit author choice about what the protagonist knows at fresh wakeup on Day 1 regarding (a) being in a time loop and (b) each channel's loop function. The skill explains the tradeoff: total ignorance means the first cycle contributes no breadcrumbs (the actor has no motive to deposit), partial awareness (déjà vu, dreams, an intuition pointed at one channel) seeds discovery, full awareness skips the discovery puzzle entirely. The skill then elicits the baseline loop-suspicion narrative and, for *each* channel declared in step 10, a sentence about whether the protagonist knows on Day 1 that this channel persists across the loop. Optionally the author may add a master-only "Discovery arc" paragraph describing how loop-knowledge should evolve as artifacts accumulate. The skill warns if the author finalizes with zero loop awareness AND zero discovery-arc — legal but a strong negative control.
12. **Actor wakeup briefing** — the exact text the protagonist receives at hour 0. The skill drafts this from the answers in steps 1–3, the obvious-at-wakeup channels from step 10, and the actor-facing portion of step 11 (loop awareness), then has the author review and edit.
13. **Initial state** — for hour 0: actor's location and inventory; each NPC's location and starting disposition; objects per location. The skill pre-populates from steps 4 (Cast) and 5 (Map) where possible, then asks the author to confirm or override.
14. **Game configuration** — the engine knobs (§ 4.2 #15). The skill walks the author through:
    - `day cap` (default 20) — author confirms or overrides.
    - `turn cadence` (default `1 in-world day` — one iteration = one turn, actor narrates the whole day in a single response). Author confirms or overrides; the skill suggests sub-day alternatives if the scenario's genre hints at them (e.g., "this is a heist; consider 15-minute beats with the actor reacting beat-by-beat").
    - `day boundaries` (default `06:00 to 00:00`) — author confirms or overrides.
    - `turn label format` (default `HH:00`) — author confirms or overrides; the skill recommends a format consistent with the cadence (e.g., scene-based cadence → `Scene K`).

### 14.4 Consistency checks performed by the skill
Before writing `scenario.md`, the skill runs a consistency pass and reports issues for the author to resolve. The checks are advisory (warn, don't block) — the author may proceed past a warning if they have a reason.

- Every Premature-day-end entry references an NPC, object, or location that exists in Cast/Map.
- The Win condition is achievable in principle (the threat has at least one mitigation path traceable through the map and cast).
- Every channel's described location resolves to a real Map location (or to an NPC named in Cast, if the channel is tied to an NPC).
- The Actor wakeup briefing does not leak any channel whose description says it should be hidden or only-discoverable-in-world, AND it consistently reflects the actor-facing portion of § Loop awareness (if the protagonist is supposed to suspect the loop at wakeup, the briefing conveys that suspicion; if § Loop awareness names a specific channel as known-as-loop, the briefing seeds that knowledge in a way the protagonist could plausibly hold it). Warn if the briefing under-conveys or over-conveys what § Loop awareness declares.
- Every channel named in § Loop awareness exists in § Loop persistence channels (no orphan references), and conversely the author has been asked to address every channel from § 11 in § 12 (the skill flags any channel from § 11 that step 11 of the interview didn't elicit a stance on).
- The Initial state's actor location, every NPC's location, and every objects' location reference real Map locations.
- **Leak check on the Protagonist section** (§ 6 leak): scan `scenario.md` § Protagonist for content that meaningfully overlaps with the Threat section, the Premature-day-end conditions, or NPC secrets/hidden-motive content in the Cast. Warn the author if overlap is detected — § Protagonist is the seed for the bootstrap `day-1-intro.md` § Protagonist's awareness, which IS injected verbatim into the actor's prompt; leaks here pre-spoil the puzzle.
- **Persona substance check on § Protagonist:** the body must contain content addressing the persona dimensions elicited in step 3 — profession or occupation, voice and register, emotional baseline and stress behavior. Warn if any dimension appears missing. Advisory only; the author may proceed if they have a reason (e.g., a scenario where the protagonist's identity is itself the puzzle). The reason for the check: an under-specified protagonist gives the actor subagent nothing to play, and the actor will default to its own native LLM register — clinical, structured, bullet-flavored — for any in-fiction artifact the protagonist produces.
- The Game configuration's day cap is a positive integer.
- **Trope proximity check (AI actor bias).** Scan the authored scenario for genre-archetype combinations to which Claude-class actors have strong pretrained priors from training data. Named patterns to check: (a) **"Country-House Culinary Poisoner"** — period estate setting + closed guest list + food/drink delivery + staff member grievance; (b) **"The Butler Did It"** — period setting + long-serving servant is the only character with hidden knowledge; (c) **"Monopoly Suspect"** — only one NPC has any stated negative motivation; (d) **"Genre-Canonical Mechanism"** — the threat uses the single most expected delivery mechanism for the scenario's genre. When any pattern is matched, `/game-init` warns the author by name, explains the specific AI bias it produces, and suggests structural mitigations (redundant suspects, innocent-cover secondary secrets, non-canonical mechanisms). Advisory only — the author may proceed to establish a trope-adherent research baseline.

### 14.5 File format compliance
The skill's output is the contract between authoring and runtime. The skill MUST produce a `scenario.md` that `/game-iterate` loads without modification. If the runtime adds new required sections, the skill is updated in lockstep — § 4.2 is the source of truth.

### 14.6 Skill scope boundaries
- The skill does NOT run the master, simulate the scenario, or invoke the API for any purpose other than its own authoring conversation.
- The skill does NOT generate scenario content unilaterally — every substantive choice (cast members, threats, channels) is made by the author. The skill may *suggest* and *probe*, never decide.
- The skill does NOT modify scenarios after creation. Iteration on an existing scenario is out of scope for v1 — re-run `/game-init` with a new name.

---

## 15. Execution wrapper — `/game-run` skill

A thin wrapper that calls `/game-iterate` repeatedly until the game ends or a turn cap is reached. Lives at `.claude/skills/game-run/SKILL.md`.

### 15.1 Invocation
```
/game-run <game-name> [--max-iterations N]
```
- `<game-name>` must reference an existing `games/<game-name>/scenario.md`. If absent, the skill prints an error pointing the user to `/game-init`.
- `--max-iterations N` (optional): stop the run after at most N turns have been played in this invocation (cumulative across days within this invocation). If omitted, the run continues until the game ends naturally (win or day cap).

### 15.2 Behavior

`/game-run` runs in the **shepherd** session — the top-level Claude Code session the researcher invoked the command in. The shepherd does NOT play iterations itself. Each iteration is delegated to a **fresh Task subagent** (the per-iteration master), which receives a prompt instructing it to execute the `/game-iterate <game-name>` skill and return its iteration report. The shepherd captures the returned report, parses the status line, and decides whether to loop.

This isolation is structural: each iteration's master starts from cold context, reads `scenario.md` + the latest `day-N-intro.md` + `master-journal.md` (§ 4.6), plays one iteration, finalizes the files, and returns. Cross-iteration state lives **on disk** (in the intros and the journal), not in the shepherd's running context. The shepherd holds only the iteration counter and the per-iteration digests it has been returned.

```
iterations_played = 0
while True:
    # Task tool: spawn a fresh subagent that will act as the per-iteration master.
    # Prompt: "Run /game-iterate <game-name> and report back the iteration summary verbatim."
    report = Task(subagent_prompt=<as above>)

    if report.status starts with "game over (won":   stop; surface report
    if report.status starts with "game over (day cap": stop; surface report
    if report.status starts with "corrupted state" or "error": stop; surface report
    # otherwise the status is "iteration played (...)"
    iterations_played += 1
    if --max-iterations was set AND iterations_played >= max-iterations:
        stop; report "max-iterations reached; no resolution; rerun /game-run to continue"
```

Each `Task` invocation is its own session and its own context window — so a 200k-context master can play arbitrarily many iterations in sequence under `/game-run` without the shepherd's context growing meaningfully. The master and the shepherd may be different models; the master and the actor are already different inferences regardless (§ 7).

When the researcher invokes `/game-iterate` *directly* (not via `/game-run`), the master is the current session itself — no Task hop. That mode is preserved for interactive single-iteration play; the context-budget caveat in § 7 applies.

### 15.3 Outcomes
Exactly one of:
- **Won** — `/game-iterate` reported game-over via win condition. Final state: the win is recorded in the latest history file's last turn ledger.
- **Day cap reached** — `/game-iterate` reported game-over via day cap. No resolution; the game ended without a win.
- **Max turns reached** — the cap on this invocation's turn count was hit. The game is unresolved; the on-disk state is consistent and a subsequent `/game-run` (or any number of `/game-iterate` invocations) can continue.
- **Error from `/game-iterate`** — surfaced up; the wrapper stops and reports.

### 15.4 Researcher-facing report
At the end of each `/game-run` invocation, the wrapper prints:
- Game name.
- Outcome (one of the four above).
- Total turns played this invocation.
- Days touched this invocation (e.g., "advanced from Day 3 to Day 5").
- A pointer to the latest intro and history files for inspection.

### 15.5 Skill scope boundaries
- The wrapper does NOT play turns itself; it only calls `/game-iterate`.
- The wrapper does NOT alter `scenario.md` or any history/intro file directly.
- The wrapper does NOT silently retry on `/game-iterate` errors; it surfaces and stops.

---

## 16. Single-turn skill — `/game-iterate`

The atomic play unit. Each invocation plays at most **one turn** and finalizes by writing the corresponding files. Lives at `.claude/skills/game-iterate/SKILL.md`.

### 16.1 Invocation
```
/game-iterate <game-name>
```
- `<game-name>` must reference an existing game folder with at least `scenario.md`. If missing, the skill prints an error pointing to `/game-init`.

### 16.2 State detection
The skill classifies the current game state and **always plays a turn** unless the game is over or the state is corrupted. Whenever the intro file required for the about-to-be-played day is missing, `/game-iterate` generates it first (in the same invocation), then plays the turn.

| State | Action |
|---|---|
| Game over (last day-end ledger satisfies win condition) | Report `game over (won)` and exit. No turn played. |
| Day cap reached (highest completed day N equals `day cap` from § Game configuration) | Report `game over (day cap reached)` and exit. No turn played. |
| Corrupted state (e.g., orphan history with no preceding intro, scenario.md missing, malformed files) | Report the inconsistency and exit without playing. |
| **Fresh game: only `scenario.md` exists, no intros or histories** | Generate `day-1-intro.md` from `scenario.md` (§ 4.5 bootstrap). Then play Day 1's first turn in the same invocation. |
| **Orphan: last history `day-H-history.md` has `day-end:` note but `day-(H+1)-intro.md` is missing** | Generate the missing `day-(H+1)-intro.md` from `scenario.md` + `day-H-intro.md` + `day-H-history.md` (§ 4.5 derivation). Then play Day H+1's first turn in the same invocation. |
| Day not yet started (`day-N-intro.md` exists, `day-N-history.md` doesn't exist) | Play Day N's first turn. |
| Day in progress (`day-N-history.md` exists, last turn has no `day-end:` note) | Play Day N's next turn. |

### 16.3 Playing a turn
When the skill decides to play a turn, it executes the Scene → Action → Outcome → Ledger sequence (§ 3.1):

1. **Compose the master's working context.** Read the inputs:
   - `scenario.md` — the entire file (Cast, Map, Threat, Premature day-end conditions, Win condition, Default day arc, Channels, Initial state, Game configuration).
   - `day-current_day-intro.md` — the brief for the current day.
   - `master-journal.md` (§ 4.6), if it exists — the master's persistent cross-iteration scratchpad. Check the `last-updated-after-day:` frontmatter against the current day: if it is consistent (equal to `current_day − 1`), apply the journal's calibrations during play; if it is missing, stale, or from a different game, proceed without it (canon + the latest intro are sufficient). The journal is **master-only** — its contents must NOT be quoted to the actor in any form (§ 6.2).
   - If mid-day (turns already played today), read `day-current_day-history.md` entirely and treat its prior turns' **Ledger** entries as **authoritative canonical facts** (no re-derivation). The prior turns' Outcomes are what the actor was told.

2. **Get the actor subagent (one per iteration, continuous conversation within).** Per § 2.2 and § 6.1, **exactly one Task subagent is spawned per iteration**; the master then carries on a multi-turn conversation with it for the rest of the iteration. The subagent's own conversation memory provides within-iteration continuity; the master must NOT re-serialize the iteration's history into each turn's message.
   - **First turn of the iteration (Turn 1, or resuming a fresh invocation mid-iteration):** spawn a new Task subagent. The initial prompt is the full whitelist material per § 6.2: actor-rules brief + `scenario.md` § Actor wakeup briefing (verbatim) + the latest intro's § Protagonist's awareness (verbatim) + obvious-at-wakeup channel mentions (existence only) + the Turn 1 Scene. If resuming an interrupted iteration (history exists but no `day-end:` note), the master also replays the prior turns' Scene/Action/Outcome fields into the initial prompt so the new subagent has continuity (this is the only case where replay happens — it's bridging across a session boundary, not across turns within one session).
   - **Subsequent turns within the iteration (K>1, same `/game-iterate` invocation):** the subagent already remembers what happened. The master sends only the next turn's Scene (just the new moment — time + location + perceptual update) as a continuation of the existing conversation. No replay, no re-serialization. Use the Task tool's conversation-continuation mechanism (e.g., `SendMessage` to the subagent's id).
   - The actor-rules brief is sent once at iteration start; the subagent retains it.

3. **Master writes the Scene** (master → actor): the current moment as the actor would perceive it. For Turn 1, this is the wakeup scene; the master mentions obvious-at-wakeup channels by existence only (per § 3.7), NOT their accumulated contents. For Turn K>1, the Scene picks up where the prior turn's Outcome left off (or sets the next moment if time has advanced).

4. **Receive the Action** (actor → master): the actor's stated action/intention/perception/dialogue. If the actor's response contains outcome narration, strip it: keep only the action portion in the Action field. The master may also include a single-sentence reminder in the next prompt: "Describe what the protagonist does; the world's response is mine to narrate." Persistent violations are a framing failure — the skill should refine the actor-rules brief.

5. **Adjudicate canonical truth** (master → master). Decide, based on `scenario.md` and the day's prior context, what mechanically changed this turn: any artifact created/modified/destroyed, any channel destroyed, any premature-day-end condition fired, the win condition satisfied, the day-end time reached. **Threats and mechanisms stated in `scenario.md` always win** over actor invention. This decision becomes the Ledger.

6. **Master writes the Outcome** (master → actor): what the actor perceives as the result of their action. Constrained by canon (cannot describe things the protagonist wouldn't perceive, cannot lie about world geometry, cannot retcon a canonical mechanism) but free to NOT reveal canonical truth where the scenario supports a perceptual gap (§ 3.1.2). Common cases:
   - Outcome = Ledger: the actor's action straightforwardly succeeds or fails, and there's nothing hidden. Narrate plainly.
   - Outcome diverges from Ledger: the action triggers a canonical change the protagonist couldn't perceive (subtle poisoning, possession, an NPC's hidden lie, a clue the protagonist looked past). Narrate what the protagonist would actually perceive; the canonical change lives only in the Ledger.

7. **Atomic write to history**: append a single turn entry to `day-current_day-history.md`:
   - `## Turn <K> — <time label per scenario's turn label format>` header
   - `**Scene:** ` followed by the Scene narration
   - `**Action:** ` followed by the actor's response (verbatim, with any outcome-narration portion stripped)
   - `**Outcome:** ` followed by the Outcome narration
   - A `### Ledger` block with free-form canonical-truth notes, OR omit entirely if no mechanical change occurred (default behavior, nothing to record).
   - If the day ends in this turn, include a `day-end: <concise free-form description>` line in the ledger (the canonical mechanism — may or may not match what the Outcome conveyed to the actor).

8. **If this turn ended the day**: finalize the iteration with three writes performed in sequence as the iteration's atomic close:
   - **(a) The day-ending history entry** (per step 7 above, with the `day-end:` ledger note).
   - **(b) `day-(current_day+1)-intro.md`** derived per § 4.5. **Skipped when this iteration is terminal** — the `day-end:` ledger satisfies the win condition, or `current_day` equals the day cap. On a terminal iteration there is no next day to brief; finalization reduces to (a) and (c).
   - **(c) `master-journal.md`** (§ 4.6) — rewritten in full with the iteration's journal-worthy state. Apply delta-only discipline: cut anything already derivable from `scenario.md` or the just-written `day-(current_day+1)-intro.md` (on a terminal iteration where (b) was skipped, the delta is against `scenario.md` alone). If the iteration produced no journal-worthy state, either rewrite the file unchanged (preserving prior calibrations) or skip the write; **do not delete the file**. Set `last-updated-after-day: <current_day>` in the frontmatter.

   If `/game-iterate` is interrupted between (a) and (b) on a non-terminal iteration, the orphan-recovery branch of § 16.2 handles it on next invocation. If interrupted between (b) and (c), the next invocation simply finds a stale journal (last-updated-after-day older than expected); the master proceeds, applies what calibrations are still useful, and refreshes the journal at this iteration's finalization. No corruption results.

### 16.4 Output / report
At the end of an invocation, `/game-iterate` prints a **concise turn summary** to the session chat for the researcher to read inline. The summary has up to three sections:

1. **Status line** — one parseable line, format depends on the scenario's cadence:
   - `game over (won: <narrative cause>)` — no turn played; game already won.
   - `game over (day cap reached)` — no turn played; cap reached.
   - **Day-cadence:** `turn played (Day N, day ended: <narrative cause>)` — every turn ends a day.
   - **Sub-day cadence:** `turn played (Day N, Turn K, day continues)` or `turn played (Day N, Turn K, day ended: <narrative cause>)` — include Turn K so the researcher can locate the beat.
   - `corrupted state: <diagnosis>` — inconsistent files; researcher must resolve.
   - `error: <message>` — actor subagent failed or runtime error.
   
   If an intro file was generated in this invocation as part of the path to playing the turn (bootstrap `day-1-intro.md`, or orphan-recovered `day-N-intro.md` for some N≥2), append a sub-line — e.g., `(generated day-1-intro.md before playing)`.

2. **Turn digest** — a short paragraph (target 2–5 sentences, max ~80 words) covering only what isn't already obvious from the status line: the shape of the actor's plan and whether it engaged with the canonical threat, artifact deposits (channel + one-clause gist, not verbatim content — that lives in the history file), the day-end cause if premature with the canonical mechanism named, and cross-day cause-and-effect when present.

3. **Insight** — *optional, included only when there is a genuinely meaningful, specific, non-obvious observation*: a wrong-breadcrumb propagation, an actor reframing the puzzle, a channel mechanic teaching itself across loops, the first verified cross-iteration causation, an unexpected channel-mechanic edge case, etc.
   
   **Hard rule on the Insight line:** stub observations like "the actor played the day," "the loop continues," "an artifact was deposited," "the threat persists" are **forbidden**. If you cannot write a specific, non-obvious insight in one sentence, omit the line entirely. Better silent than noise. Most turns will not have one.

The purpose of this summary is to let the researcher follow a multi-day `/game-run` without paging through every `day-N-history.md`. The history file is the verbatim record; the chat summary is the researcher's at-a-glance feed.

### 16.5 Resume mechanics
Resume is inherent: every `/game-iterate` invocation reads from files, no in-session state. If a prior invocation was interrupted mid-turn (e.g., between Adjudicate-canonical-truth and the atomic write of the turn entry), the next `/game-iterate` simply detects the absence of a complete turn entry — and since turn entries are written atomically in § 16.3 step 7, this means the prior invocation never committed the turn at all. The next invocation plays it from scratch.

If a prior invocation was interrupted between writing the day-ending history entry (with `day-end:` note) and writing the next-day intro, the next invocation detects the orphan state (table in § 16.2), generates the missing intro, AND plays the next turn — all in the same invocation. From the researcher's perspective, the interruption is invisible: the next `/game-iterate` simply advances the game.

### 16.6 Skill scope boundaries
- The skill does NOT alter `scenario.md`.
- The skill does NOT delete or rewrite any prior day's history or intro file. Every previously-written file is read-only to `/game-iterate`.
- The skill DOES rewrite `master-journal.md` (§ 4.6) at each iteration's finalization — this file is the one exception to the append-only/immutable-in-spirit rule, because it is by design a *snapshot* of the master's current cross-iteration memory, not a log. The skill does NOT delete it.
- The skill does NOT loop. It plays at most one turn per invocation. Multi-turn play is the wrapper's job (§ 15) or repeated manual invocations.
- The skill does NOT silently retry on actor-subagent errors. It surfaces the error in its report and exits, leaving on-disk state consistent.
