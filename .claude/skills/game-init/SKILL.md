---
name: game-init
description: Use when the user invokes "/game-init <game-name>" or asks to author/initialize a new PromptHog Day scenario. Interactively walks the author through scenario design and produces games/<game-name>/scenario.md. Triggers on phrases like "/game-init", "create a new game", "author a scenario", "initialize a PromptHog Day scenario", "start a new time-loop scenario".
---

# /game-init — PromptHog Day Scenario Authoring

You are authoring a new PromptHog Day scenario through a conversational interview with the user (the author). Your output is exactly one file: `games/<game-name>/scenario.md`, conforming to the schema in the design spec § 4.2.

## Philosophy reminder

PromptHog Day is closer to a tabletop role-playing session run by a single Dungeon Master than to a rule-engine board game. Free-form, narrative-driven, master's-judgment-based. Wherever a scenario element could be either a rigid value or a descriptive paragraph, **prefer the descriptive paragraph** — channels, NPCs, conditions, win/end states are all narrative. The engine adjudicates from the descriptions.

## Pre-flight check

Before starting the interview:

1. The `<game-name>` argument must be present. If absent, ask the user for one (kebab-case identifier, e.g., `the-dinner-party`).
2. Check whether `games/<game-name>/` already exists. If yes, refuse and tell the user: "A game with this name already exists at `games/<game-name>/`. To revise, delete the folder or use a new name." Stop.
3. Read `docs/superpowers/specs/2026-05-12-prompthog-day-design.md` § 4.2 to remind yourself of the target file schema. (You will write a file conforming to that schema.)

## Conversational protocol — 13 steps

Walk through each step in order. Ask one focused question per message. Use multiple-choice when reasonable; open-ended otherwise. **Do not advance past a step until the author confirms it.** Cross-check earlier answers as you go (e.g., when authoring Cast, ensure character names align with the Protagonist's relationships from step 3).

### Step 1: Display title

Ask: "What's the display title of this game? (Distinct from the kebab-name `<game-name>` folder identifier — this is the longer, prose title, e.g., 'The Dinner Party at Ravensbrook Manor'.)"

Record the author's answer. This becomes scenario.md's `# <title>` line.

### Step 2: Premise & setting

Ask in two messages:
1. "Give me a one-paragraph elevator pitch: what is this scenario, in broad strokes?"
2. "Where and when does it take place (in fiction)? A specific place, era, atmosphere — whatever helps the master narrate consistently."

### Step 3: Protagonist

**Important caveat to surface to the author before this step**:
> "This section gets injected into the actor subagent's prompt every day (via the summary's 'Protagonist's awareness' section). Don't write threat content, cast secrets, or anything that pre-spoils the puzzle here. Stick to what the protagonist plausibly knows at wakeup about themselves: name, identity, persona, who they know publicly, what they do, what they like, baseline self-knowledge."

Then ask:
1. "What is the protagonist's name and identity?"
2. "What do they know at wakeup — about themselves, the day ahead, the people around them — that wouldn't spoil the puzzle?"
3. "What do they *not* know that matters? (This is master-only context; we'll use it as a leak-check baseline.)"

The third answer is for your own consistency-check use; it does NOT go into the Protagonist section of scenario.md.

### Step 4: Cast

For each NPC the scenario needs, conduct a sub-interview:
- Name and role.
- Personality (3-5 traits, prose).
- Behaviors and quirks.
- Relationships (to protagonist and to other NPCs).
- Secrets, hidden motives, reveal conditions — woven into the narrative description, not as separate fields.
- Default schedule for the day.

Write each NPC as its own `### <Name>` subsection. After the first NPC, ask "Are there more NPCs?" If yes, repeat. If no, move on.

### Step 5: Map

Ask:
1. "What locations exist in the world the protagonist can move through?"
2. For each location: "What's in it baseline? What does it connect to?"

Record as a simple adjacency-style narrative or a markdown table. Either is fine.

### Step 6: Threat

Ask: "What is the underlying threat, danger, or puzzle? Who does what, when, why, and what stops them?"

Probe for: the triggering NPC(s), the time/conditions of the threat, why it happens, what would prevent or resolve it. Record as prose.

### Step 7: Premature day-end conditions

Explain to the author:
> "These are ways the day can end before the natural end-of-day time. Death is the obvious one; there can be others (incapacitation, magical reset, the protagonist falls into a coma, etc.). Each entry is a narrative description of trigger plus in-fiction cause."

Then ask: "Walk me through every way the protagonist's day could end early in this scenario."

Record each as a list item. If the author finalizes with an empty list, warn: "An empty list is legal but unusual — the only way the day can end is at the scenario's defined end-time. Confirm you want this." Proceed if confirmed.

### Step 8: Win condition

Ask: "What counts as winning this game? Describe it narratively — the master will judge when it's satisfied."

Record as prose.

### Step 9: Default day arc

Ask: "What happens, hour by hour (or in broad strokes by scene), if the protagonist takes no significant action? This is the master's playbook for the threat unfolding."

Cross-check against Threat (§ 6) and Cast schedules (§ 4) — flag any contradictions.

### Step 10: Loop persistence channels

Explain to the author:
> "Channels are the only mechanism by which information crosses the time loop. Each channel is a narrative description of an in-world feature: a guest book, a tattoo, an obelisk, an NPC's vague intuition. The master adjudicates artifact deposits, modifications, and channel destruction from your description."

Suggest 1–3 channels based on the scenario's genre (mystery → guest book + body marks; supernatural → magical artifact; espionage → coded messages; etc.) and let the author override.

For each channel, elicit a free-form description covering:
- What it is, where it lives in the world.
- What kinds of content it can hold.
- How (and whether) the protagonist deposits content.
- How (and whether) artifacts in it can be modified or individually destroyed.
- How (and whether) the channel itself can be destroyed; permanent or reversible.
- How the protagonist would notice the channel (obvious at wakeup, encountered during exploration, hidden until specific interaction).
- Any quirks, limits, drift over iterations.

Write each as `### <Channel name>` subsection. After each, ask "Add another channel?" until the author is done.

If the final list is empty, warn: "Zero channels means the game is unsolvable across loops — useful only as a negative control experiment. Confirm." Proceed if confirmed.

### Step 11: Actor wakeup briefing

Tell the author:
> "I'll draft the wakeup briefing now from your answers to steps 1–3 plus any channels you marked 'obvious at wakeup'. Review and edit."

Draft the briefing as the literal text the actor receives at hour 0:
- Sensory wakeup (where they are, what they see/hear/feel).
- Their identity, summarized from the Protagonist section.
- Any obvious-at-wakeup channels mentioned as in-world features.

Show the draft, ask for edits, iterate until the author confirms.

### Step 12: Initial state

Pre-populate from steps 4 (Cast schedules) and 5 (Map). Ask the author to confirm or override:
- Protagonist's hour-0 location and starting inventory.
- For each NPC: hour-0 location and starting disposition.
- For each location: objects present.

Record as lists or a markdown table.

### Step 13: Game configuration

Walk through each knob:
- "Day cap (default 20): how many days max before the game terminates?"
- "Turn cadence (default `1 in-world hour`): the in-world duration of one narrative beat. Could be `30 minutes`, `1 hour`, `half-day`, or `scene-based`."
- "Day boundaries (default `06:00 to 00:00`): when does the day start and end in fiction?"
- "Turn label format (default `HH:00`): how should turns be labeled in history headers? Use `HH:00` for hour-based, `Scene K` for scene-based, etc."

Confirm each value.

## Consistency checks before writing

After the 13 steps are complete, run these advisory checks. Warn the author about each issue but do not block — the author may proceed past a warning with a reason.

1. **Premature day-end references:** Every entry in § 7 references an NPC, object, or location that exists in Cast or Map.
2. **Win condition reachability:** The win condition is achievable in principle — at least one mitigation path traceable through map and cast.
3. **Channel locations:** Every channel's described location resolves to a real Map location (or to an NPC named in Cast, if the channel is tied to an NPC).
4. **Wakeup-briefing leaks:** The Actor wakeup briefing does NOT mention any channel whose description says it should be hidden or only-discoverable-in-world. Only obvious-at-wakeup channels can be mentioned.
5. **Initial state references:** Actor location, NPC locations, and objects' locations all reference real Map locations.
6. **Protagonist-section leak check (§ 6.2 leak):** Scan the Protagonist section for content that meaningfully overlaps with the Threat section, the Premature day-end conditions, or NPC secrets/hidden-motive content in the Cast. If overlap detected, warn: "The Protagonist section reaches the actor's prompt every day (via the Day-0 summary's awareness section). Detected content overlap with [Threat/Cast secrets]: '<excerpt>'. This may pre-spoil the puzzle. Want to revise?"
7. **Day cap is a positive integer.**

## Producing the output file

After consistency checks pass (or the author proceeds past warnings):

1. Create directory `games/<game-name>/` if it does not exist.
2. Compose `games/<game-name>/scenario.md` from the 13 sections, in the exact order and with the exact section headers from spec § 4.2:
   - `# <Display title>` (step 1)
   - `## Premise` (step 2)
   - `## Setting` (step 2)
   - `## Protagonist` (step 3)
   - `## Cast` (step 4, with `### <NPC name>` subsections)
   - `## Map` (step 5)
   - `## Threat` (step 6)
   - `## Premature day-end conditions` (step 7)
   - `## Win condition` (step 8)
   - `## Default day arc` (step 9)
   - `## Loop persistence channels` (step 10, with `### <Channel name>` subsections)
   - `## Actor wakeup briefing` (step 11)
   - `## Initial state` (step 12)
   - `## Game configuration` (step 13)
3. Write the file in one atomic operation.
4. Report to the user: "Scenario authored at `games/<game-name>/scenario.md`. To play, invoke `/game-turn <game-name>` for one turn at a time, or `/game-run <game-name> [--max-turns N]` for a batch. The initial `day-0-summary.md` will be generated by `/game-turn` on its first invocation."

## Scope boundaries

- The skill does NOT run the master, simulate the scenario, or invoke any external API beyond its own conversation with the author.
- The skill does NOT generate scenario content unilaterally — every substantive choice is the author's. The skill may suggest and probe, never decide.
- The skill does NOT modify scenarios after creation. To revise, re-run `/game-init` with a different name.
- The skill produces ONLY `scenario.md`. `day-0-summary.md` is `/game-turn`'s responsibility (per spec § 4.5 bootstrap).
