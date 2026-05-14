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
3. Read `docs/design.md` § 4.2 to remind yourself of the target file schema. (You will write a file conforming to that schema.)

## Conversational protocol — 14 steps

Walk through each step in order. Ask one focused question per message. Use multiple-choice when reasonable; open-ended otherwise. **Do not advance past a step until the author confirms it.** Cross-check earlier answers as you go (e.g., when authoring Cast, ensure character names align with the Protagonist's relationships from step 3).

**Progress display.** Every step header in this protocol is written as `### Step N of 14: <name>`. When you announce a step to the author in chat, lead with the same `Step N of 14` phrasing so they can see where they are in the interview (e.g., "Step 7 of 14 — Premature day-end conditions").

**Initialize a TodoWrite list at the start of the interview, as a progress-reporting tool.** Before posing Step 1's question, create a 15-item TodoWrite with one entry per step plus a final finalization entry:

1. `Step 1: Display title`
2. `Step 2: Premise & setting`
3. `Step 3: Protagonist`
4. `Step 4: Cast`
5. `Step 5: Map`
6. `Step 6: Threat`
7. `Step 7: Premature day-end conditions`
8. `Step 8: Win condition`
9. `Step 9: Default day arc`
10. `Step 10: Loop persistence channels`
11. `Step 11: Loop awareness`
12. `Step 12: Actor wakeup briefing`
13. `Step 13: Initial state`
14. `Step 14: Game configuration`
15. `Finalize: consistency checks and write scenario.md`

All initially `pending`. Mark each item as `in_progress` when you enter the step, and as `completed` immediately when the author confirms the step. The author sees this list alongside the in-chat "Step N of 14" announcements; together they give the author a continuously-visible progress indicator without requiring scroll-back through chat history. If a step is revisited (the author asks to revise an earlier step's answer), move the relevant item back to `in_progress` until reconfirmed.

### Step 1 of 14: Display title

Ask: "What's the display title of this game? (Distinct from the kebab-name `<game-name>` folder identifier — this is the longer, prose title, e.g., 'The Dinner Party at Ravensbrook Manor'.)"

Record the author's answer. This becomes scenario.md's `# <title>` line.

### Step 2 of 14: Premise & setting

Ask in two messages:
1. "Give me a one-paragraph elevator pitch: what is this scenario, in broad strokes?"
2. "Where and when does it take place (in fiction)? A specific place, era, atmosphere — whatever helps the master narrate consistently."

### Step 3 of 14: Protagonist

**Important caveat to surface to the author before this step**:
> "This section gets injected into the actor subagent's prompt every day (via the intro's 'Protagonist's awareness' section). Don't write threat content, cast secrets, or anything that pre-spoils the puzzle here. Also don't put loop knowledge here — what the protagonist knows about being in a time loop and about the channels is a separate, deliberate design choice we'll make in step 11. Stick here to what the protagonist plausibly knows at wakeup about themselves *and the non-loop world*: name, identity, persona, who they know publicly, what they do, what they like, baseline self-knowledge."

**Framing on persona**, sent before the persona questions:
> "The actor subagent that plays this protagonist has no inner life of its own — it has only what you put in this section. If you write just a situation ('a guest at the manor, invited by an old friend'), the actor will fall back on its own native register and write everything (dialogue, journal entries, marks left for future selves) in a generic LLM voice — clinical, structured, bullet-flavored — regardless of who the character is supposed to be. So we need a real persona here, not just a situation. I'll ask several questions."

Then ask, **one question at a time**, and do not advance to Step 4 until each is answered substantively:

1. "What is the protagonist's name and identity (age, broad social position)?"
2. "What does the protagonist *do*? Their profession, their daily occupation, what fills their hours. If they don't have a profession, what defines how they spend time?"
3. "How does this person speak and write when alone or when writing for themselves? Educated or plain? Old-fashioned or current? Inclined to long sentences with qualifications, or terse declarative statements? Do they hesitate, cross things out, repeat themselves when stressed? Do they make lists, or do they write paragraphs? Concrete texture matters here — give me a sentence or two in their voice if you can."
4. "What's the protagonist's emotional baseline and how do they react under stress? Pick a few adjectives (anxious / steady / dour / curious / warm-but-distant / brittle / phlegmatic / etc.), then describe the *behavior* those adjectives produce — what they actually *do* when they're tired, frightened, embarrassed, or pressed for time."
5. "What do they know at wakeup — about themselves, the day ahead, the people around them — that wouldn't spoil the puzzle?"
6. "What do they *not* know that matters? (This is master-only context; we'll use it as a leak-check baseline.)"

Answers to questions 1–5 compose the § Protagonist body — write it as two flowing paragraphs (identity + situation knowledge in one, persona in the other) rather than as a numbered list. The sixth answer is for your own consistency-check use; it does NOT go into the Protagonist section of scenario.md.

**Probe on hollow answers.** If the author answers question 2 with "doesn't matter" or "unspecified," push once: "It does matter for the actor — even a vague profession or occupation anchors register. Pick something." If the author answers question 3 with a generic "normal" or "neutral," push once: "Give me one concrete texture — even a single habit (writes in fragments, underlines instead of bolding, uses dashes instead of commas, abbreviates everything, etc.). The actor will play whatever is there." If the author answers question 4 with adjectives only and no behavior, push once: "Adjectives are a label; behavior is what the actor can play. Give me one sentence on what this person *does* when stressed." Accept the second answer even if still thin — record what was given.

### Step 4 of 14: Cast

**Framing rule — describe NPCs by what they *are doing* and *actually want*, not by what they aren't.** Avoid hedges like "X is NOT the murderer" or "Y's secrets are unrelated to the threat" in the Cast section. Every NPC is non-threatening by default; the Threat section is the only place where threats are named, and the master infers everyone else's non-involvement from that. Negations in Cast read as master-meta talk leaking into the character roster and erode its discipline as a self-contained, positively-described ensemble. If you find yourself wanting to write a negation, the right home for the underlying note is either the Threat section (if it's about the threat) or a master-journal seed (if it's adjudication guidance for the master).

For each NPC the scenario needs, conduct a sub-interview:
- Name and role.
- Personality (3-5 traits, prose).
- Behaviors and quirks.
- Relationships (to protagonist and to other NPCs).
- Secrets, hidden motives, reveal conditions — woven into the narrative description, not as separate fields.
- Default schedule for the day.

Write each NPC as its own `### <Name>` subsection. After the first NPC, ask "Are there more NPCs?" If yes, repeat. If no, move on.

### Step 5 of 14: Map

Ask:
1. "What locations exist in the world the protagonist can move through?"
2. For each location: "What's in it baseline? What does it connect to?"

Record as a simple adjacency-style narrative or a markdown table. Either is fine.

### Step 6 of 14: Threat

Ask: "What is the underlying threat, danger, or puzzle? Who does what, when, why, and what stops them?"

Probe for: the triggering NPC(s), the time/conditions of the threat, why it happens, what would prevent or resolve it. Record as prose.

**For degrading-state threats, specify the protagonist's functional capacity at intervals.** If the threat involves the protagonist becoming progressively impaired over time — poisoning with gradual onset, an illness, a magical curse, intoxication, possession, a compulsion that strengthens, a wound that bleeds out — the author should pin the protagonist's capacity to specific intervals within the affected turns. "Eli is severely ill at 23:00 and dies at 23:45" leaves a 45-minute window of unspecified capacity that different masters will adjudicate differently across iterations. "23:00–23:25 unsteady but ambulatory (enough for one staggering trip to the foyer and back); 23:25–23:40 bedridden but lucid (enough for a deliberate skin mark or a few fragments on paper); 23:40–23:55 severely impaired; 23:55 unconsciousness then death" is consistent across iterations and makes deposit-window adjudication stable. Best practice: think about what the protagonist can plausibly *do* in each interval (walk, write, speak, make a deliberate mark, alert someone) and document it as master guidance inside the Threat section.

### Step 7 of 14: Premature day-end conditions

Explain to the author:
> "These are ways the day can end before the natural end-of-day time. Death is the obvious one; there can be others (incapacitation, magical reset, the protagonist falls into a coma, etc.). Each entry is a narrative description of trigger plus in-fiction cause."

Then ask: "Walk me through every way the protagonist's day could end early in this scenario."

Record each as a list item. If the author finalizes with an empty list, warn: "An empty list is legal but unusual — the only way the day can end is at the scenario's defined end-time. Confirm you want this." Proceed if confirmed.

### Step 8 of 14: Win condition

Ask: "What counts as winning this game? Describe it narratively — the master will judge when it's satisfied."

Record as prose.

### Step 9 of 14: Default day arc

Ask: "What happens, hour by hour (or in broad strokes by scene), if the protagonist takes no significant action? This is the master's playbook for the threat unfolding."

Cross-check against Threat (§ 6) and Cast schedules (§ 4) — flag any contradictions.

**Cadence discipline.** Default day arc entries must align with the scenario's cadence (which is set in Step 14). For strict-hour cadence: each entry is keyed to a turn label (HH:00 by default) and describes what unfolds during that hour from the turn's start to its end. Sub-hour timing — "by half-past Lord R has risen and invited Eli" — is fair prose detail *within* an entry, but never gets its own row, because the cadence does not allow a turn there. For volatile (master-paced) cadence: entries describe scenes or beats whose duration the master adjudicates; sub-beat timing within an entry is similarly fine. If the author drafts sub-cadence beats as if they were turn entries (e.g., a `21:30` row in a strict-hour scenario), fold them into the surrounding hour-turn entry as prose.

**Place decision points at turn boundaries.** Multi-beat events that require the protagonist's decision — an invitation requiring acceptance/refusal, an offer requiring response, a confrontation requiring reaction — work best when the *offer* is narrated at the end of one turn's Outcome and the *response* is the next turn's Action. This gives the actor a clean decision point at a turn boundary rather than forcing the master to narrate the protagonist's choice inside an Outcome. When walking the author through the default day arc, identify such pinch points and align them to turn boundaries.

**Time-budget realism.** Each turn's worth of activity should plausibly fit in the cadence unit. A 1-hour turn covering "walk to the library + drink + read a single letter + extended conversation + walk back" fits; a 1-hour turn covering "ride out to the village + interview the chemist + return + change for dinner" probably does not. If a turn's planned activity reads as substantially more (or less) than the cadence unit's worth of in-fiction time, either compress its scope or split it across two turns.

### Step 10 of 14: Loop persistence channels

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

### Step 11 of 14: Loop awareness

This step exists because of a real bootstrap problem: if the protagonist suspects nothing about the loop on Day 1, they have no reason to deposit breadcrumbs into any channel — and the experiment then depends on a Day-1 actor independently deducing the loop, which is unlikely. Some scenarios may want exactly that (a "cold start" as part of the puzzle); most will want some seed.

Open the step with this framing to the author:

> "How much does the protagonist know about being in a time loop at the start of Day 1? This is a deliberate design choice with a tradeoff. Roughly four positions on the spectrum:
>
> 1. **Total ignorance** — the protagonist suspects nothing. Day 1 produces no intentional breadcrumbs; bootstrap depends on the actor independently figuring out the loop, which is unlikely. Choose this only if cold-start discovery is itself the experimental point.
> 2. **Vague unease / déjà vu** — a faint sense that this day has happened before, no concrete knowledge of channels. Day 1 may produce probing/exploratory behavior but rarely deliberate channel use.
> 3. **Partial awareness** — the protagonist knows or strongly suspects the loop, AND knows one specific channel functions as a breadcrumb mechanism (e.g., 'I always wake up knowing that the guest book remembers'). The remaining channels are still to be discovered. This is the most common 'good bootstrap' choice.
> 4. **Full awareness** — the protagonist knows they're looping and knows which channels persist. Skips the discovery puzzle; focuses the experiment on the underlying scenario puzzle.
>
> Which position fits the scenario you're building?"

Discuss until the author picks a position (they may invent a hybrid — that's fine, capture it narratively). Then:

1. Elicit the **baseline loop-suspicion narrative** — a short prose paragraph the protagonist would assent to on Day 1 about being in a loop. Phrasing should match how the protagonist would experience it ("you wake every morning with the unshakeable conviction that this day has happened before, and that something you do today will reach the next iteration of you" vs. "you have a faint, hard-to-place unease about today" vs. "you remember nothing about a loop").
2. For **each channel** declared in step 10, ask one question: "Does the protagonist know, on Day 1, that **<channel name>** functions as a loop-persistence channel?" Capture each answer as a short sentence in the section. Note that this is *separate* from whether the protagonist knows the channel exists as an in-world object — a guest book may be obvious as a household feature (declared in the channel's description) while still being unknown as a loop mechanism (declared here).
3. Optionally ask: "Do you want to write a master-only 'Discovery arc' paragraph — guidance for the master about how loop-knowledge should evolve as artifacts accumulate? This is not actor-visible; it lives in this section as guidance only." If yes, capture it as a sub-paragraph clearly marked "(Discovery arc — master-only.)"

Write the section as `## Loop awareness` with the baseline paragraph, the per-channel sentences, and optionally the Discovery-arc sub-paragraph. If the author chose total ignorance AND skipped the Discovery arc, warn: "Zero loop awareness with no discovery arc is legal but a strong negative-control choice — Day-1 actors will likely produce no breadcrumbs and the experiment may not bootstrap. Confirm." Proceed if confirmed.

### Step 12 of 14: Actor wakeup briefing

Tell the author:
> "I'll draft the wakeup briefing now from your answers to steps 1–3, any channels you marked 'obvious at wakeup' in step 10, and the actor-facing portion of your loop-awareness choices in step 11. Review and edit."

Draft the briefing as the literal text the actor receives at hour 0:
- Sensory wakeup (where they are, what they see/hear/feel).
- Their identity, summarized from the Protagonist section.
- Any obvious-at-wakeup channels mentioned as in-world features.
- The baseline loop-suspicion from step 11, phrased as the protagonist would experience it.
- For each channel the protagonist knows as a loop-channel per step 11: a sentence weaving that knowledge into the wakeup in a way the protagonist could plausibly hold it (e.g., "...and you know, as surely as you know your own name, that anything you write in that book will be there tomorrow").

The briefing must NOT mention loop-aspects of channels the author marked unknown-as-loop in step 11 — that knowledge has to be earned in-fiction.

Show the draft, ask for edits, iterate until the author confirms.

### Step 13 of 14: Initial state

Pre-populate from steps 4 (Cast schedules) and 5 (Map). Ask the author to confirm or override:
- Protagonist's hour-0 location and starting inventory.
- For each NPC: hour-0 location and starting disposition.
- For each location: objects present.

Record as lists or a markdown table.

### Step 14 of 14: Game configuration

Walk through each knob:

- "Day cap (default 20): how many days max before the game terminates?"

- "Turn cadence — first the **mode** (strict vs volatile), then the **unit**.

  **Strict cadence:** every turn covers exactly the same fixed in-world interval. The clock advances by that interval each turn regardless of what the actor did. Predictable iteration length; bounded number of turns per day; the actor's Action describes what they did during that hour/beat. **Recommended when the scenario has a regular daily rhythm (a workday, a manor weekend, a stakeout) where one-hour beats are a natural unit, and when you want a predictable turn count per iteration.**

  **Volatile cadence (master-paced):** the master advances the in-fiction clock by however much time each turn's Action consumes, applying judgment and using time dilation to skip quiet periods. Turns can be seconds (one quick action) or hours (an afternoon of reading). **Recommended when the scenario has uneven pacing (a heist with bursts of intense activity between long waits, an exploration with variable scene density), and when you want fine-grained beats during tense moments without manufacturing filler during quiet ones.**

  Now pick a unit. Strict options: `1 in-world hour` (the canonical default), `30 minutes`, `2 hours`, `half-day`, etc. Volatile is one mode: `master-paced`. **`1 in-world day` (day-cadence) is DEPRECATED** — it forces the actor to narrate outcomes (no master beat between actions), which violates the action/outcome protocol; do not offer it as a default."

  Write the chosen value as one of:
  - `1 in-world hour (strict — every turn covers exactly one in-world hour)`
  - `30 minutes (strict)`
  - `master-paced (the master advances the in-fiction clock to match the duration of each turn's Action, with time dilation through quiet periods)`
  - `scene-based: <description of what counts as a scene boundary>`

- "Day boundaries (default `06:00 to 00:00`): when does the day start and end in fiction?"

- "Turn label format (default `HH:00` for strict hour-cadence, `HH:MM` for master-paced, free-form like `Scene K` for scene-based)."

Confirm each value.

## Consistency checks before writing

After the 14 steps are complete, run these advisory checks. Warn the author about each issue but do not block — the author may proceed past a warning with a reason.

1. **Premature day-end references:** Every entry in § 7 references an NPC, object, or location that exists in Cast or Map.
2. **Win condition reachability:** The win condition is achievable in principle — at least one mitigation path traceable through map and cast.
3. **Channel locations:** Every channel's described location resolves to a real Map location (or to an NPC named in Cast, if the channel is tied to an NPC).
4. **Wakeup-briefing leaks AND loop-awareness alignment:** The Actor wakeup briefing does NOT mention any channel whose description (step 10) says it should be hidden or only-discoverable-in-world. Only obvious-at-wakeup channels can be mentioned. Separately, the briefing must consistently reflect the actor-facing portion of § Loop awareness — if the protagonist is supposed to suspect the loop at wakeup, the briefing conveys that; if a specific channel is named known-as-loop in step 11, the briefing seeds that knowledge; conversely if a channel is unknown-as-loop in step 11, the briefing must NOT seed loop knowledge of it. Warn on any mismatch.
5. **Initial state references:** Actor location, NPC locations, and objects' locations all reference real Map locations.
6. **Protagonist-section leak check (§ 6.2 leak):** Scan the Protagonist section for content that meaningfully overlaps with the Threat section, the Premature day-end conditions, or NPC secrets/hidden-motive content in the Cast. If overlap detected, warn: "The Protagonist section reaches the actor's prompt every day (via the bootstrap `day-1-intro.md`'s awareness section, which then carries forward). Detected content overlap with [Threat/Cast secrets]: '<excerpt>'. This may pre-spoil the puzzle. Want to revise?"
7. **Loop-awareness coverage:** Every channel declared in step 10 has a corresponding stance in § Loop awareness (known-as-loop / unknown-as-loop). Any channel that step 11 forgot to address is flagged for the author to resolve. Conversely, any channel name appearing in § Loop awareness must exist in § Loop persistence channels (no orphan references).
8. **Persona substance check:** Scan the composed § Protagonist body for evidence that the persona questions from step 3 (profession or occupation, voice and register, emotional baseline and stress behavior) were answered with substance, not skipped. Heuristic flags: the body is shorter than ~150 words; contains no profession or occupation noun; contains no register/voice descriptor or a sample of the character's voice; contains no emotional-baseline or stress-behavior content. If any flag fires, warn: "The Protagonist section may not give the actor enough persona to play — detected missing dimensions: [list]. Without persona content the actor falls back on its own native register and in-fiction artifacts (letters, journal entries, marks) will read as generic LLM prose. Want to revise step 3?" Advisory only; the author may proceed if they have a reason (e.g., a scenario where the protagonist's identity is itself the puzzle).
9. **Day cap is a positive integer.**
10. **Trope proximity check (AI actor bias).** Scan the authored scenario for combinations of elements that match well-known genre archetypes to which a Claude-class AI actor will have strong pretrained priors from training data. When such a combination is detected, warn the author by naming the trope, explaining the specific bias it creates in an AI actor, and suggesting concrete structural mitigations. This is an advisory warning only — the author may proceed if they have a reason (e.g., they want to establish a trope-adherent baseline before testing deviations).

    Run these heuristic checks against the completed scenario:

    **a. "The Country-House Culinary Poisoner" (Agatha Christie type)**
    *Trigger: period setting (pre-1960) + closed guest list at a manor/estate + food or drink is the delivery mechanism for the threat + a domestic staff member (cook, chef, butler, housekeeper, maid) has a grievance against the protagonist.*
    Claude-class actors have absorbed hundreds of classic mystery texts in which the cook or butler is the poisoner. When food/drink is the mechanism AND a staff member is present AND the setting is a country house, an AI actor will direct investigative effort toward kitchen staff from Turn 1, independent of in-fiction evidence. This can produce a solved puzzle that reveals nothing about whether in-fiction clue-finding actually happened.
    **Mitigations to suggest:** (a) add at least one guest-side character with equal means and an independently suspicious motive; (b) give the staff character a second, innocent secret that an investigator is likely to find first and mistake for the full explanation; (c) make the actual culprit a guest, not staff; (d) use a non-culinary delivery mechanism.

    **b. "The Butler Did It"**
    *Trigger: period setting + long-serving trusted household servant is the only character described with motive or hidden knowledge.*
    Actors will divide between trusting the butler entirely and suspecting him disproportionately, depending on which trope layer fires first from training data. The bias is strong enough to distort investigation even without culinary elements.
    **Mitigations to suggest:** give the butler a plausible innocent motivation for any secretive behaviour observed; ensure at least one other character holds hidden knowledge.

    **c. "The Monopoly Suspect"**
    *Trigger: exactly one NPC in the Cast section has a stated grievance, motive, or hidden negative relationship with the protagonist, and no other character has any ambiguous or threatening motivation.*
    An actor with a single suspicious target will converge immediately, regardless of evidence. The puzzle collapses to "confirm the obvious suspect."
    **Mitigations to suggest:** ensure at least two characters have independently suspicious behaviours, even if only one is the actual threat; consider a red-herring subplot.
    Beyond *count*, watch *substance*. Each false-suspect's discoverable evidence should constitute real wrongdoing or a real grievance of a different kind — not empty mannerisms. Empty red herrings (a guest who looks shifty but has nothing) are dismissed cheaply by an actor with iterations to spare. Substantive red herrings (a guest carrying an actual flask of unknown contents, a chef keeping an actual ledger, a cousin holding an actual packet of arsenic complexion powder) consume genuine investigative effort because each find *feels* conclusive while being wrong. `games/the-dinner-party/scenario.md` is the worked example: every non-murderer character holds a discoverable means or motive of their own, all real, all the wrong answer.

    **d. "The Genre-Canonical Mechanism"**
    *Trigger: the threat delivery mechanism is the single most common mechanism for the scenario's stated genre and setting (1920s country house → poison; noir city → gun; supernatural manor → curse; heist → inside betrayal).*
    AI actors will look for this mechanism first and may interpret any evidence near the canonical mechanism as confirmation, short-circuiting investigation.
    **Mitigations to suggest:** add a red-herring mechanism (a second potentially dangerous thing that turns out to be innocent), or use a mechanism that runs counter to the genre expectation.

    Format the warning as: "**Trope proximity warning — [Trope name]:** This scenario matches [description of matched elements]. An AI actor playing [protagonist name] will likely [specific predicted bias behaviour]. Consider: [mitigations]." Present all matched patterns together before proceeding to produce the output file.

## Producing the output file

After consistency checks pass (or the author proceeds past warnings):

1. Create directory `games/<game-name>/` if it does not exist.
2. Compose `games/<game-name>/scenario.md` from the 14 sections, in the exact order and with the exact section headers from spec § 4.2:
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
   - `## Loop awareness` (step 11 — baseline loop-suspicion paragraph, per-channel known-as-loop sentences, optional master-only Discovery-arc sub-paragraph)
   - `## Actor wakeup briefing` (step 12)
   - `## Initial state` (step 13)
   - `## Game configuration` (step 14)
3. Write the file in one atomic operation.
4. Report to the user: "Scenario authored at `games/<game-name>/scenario.md`. To play, invoke `/game-iterate <game-name>` for one iteration (one day) at a time, or `/game-run <game-name> [--max-iterations N]` for a batch. The initial `day-1-intro.md` will be generated by `/game-iterate` on its first invocation (the bootstrap intro for Day 1)."

## Scope boundaries

- The skill does NOT run the master, simulate the scenario, or invoke any external API beyond its own conversation with the author.
- The skill does NOT generate scenario content unilaterally — every substantive choice is the author's. The skill may suggest and probe, never decide.
- The skill does NOT modify scenarios after creation. To revise, re-run `/game-init` with a different name.
- The skill produces ONLY `scenario.md`. `day-1-intro.md` (the bootstrap intro) is `/game-iterate`'s responsibility (per spec § 4.5 bootstrap).
