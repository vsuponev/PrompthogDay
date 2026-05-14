---
name: game-iterate
description: Use when the user invokes "/game-iterate <game-name>" or asks to play one iteration / one day of a PromptHog Day game. An iteration is one loop iteration (typically one in-fiction day, beginning at wakeup and ending at the day's defined end-time or a premature day-end); within an iteration the master may exchange one or more turns with the actor depending on the scenario's turn cadence. The skill detects game state from files, generates any missing intro, plays one iteration to completion, and finalizes by writing the iteration's history and end-of-iteration intro. Triggers on phrases like "/game-iterate", "play one iteration", "advance one day", "play next iteration", "play one day".
---

# /game-iterate — Play one iteration of PromptHog Day

## Terminology

Two distinct concepts. Do not conflate them.

- **Iteration** — **a main loop stage**: the unit that resets when the loop closes. In the canonical scenario one iteration is one in-fiction day, and the file naming reflects this (`day-N-history.md`, `day-N-intro.md`); the in-fiction duration is a scenario choice. Each iteration N has an *input intro* (`day-N-intro.md`, written before the iteration begins — by `/game-iterate` itself, as bootstrap on first run or as the closing act of iteration N−1) and a *transcript* (`day-N-history.md`, appended turn-by-turn during play). When iteration N ends, the master also writes `day-(N+1)-intro.md` — the next iteration's input. One `/game-iterate` invocation plays exactly one iteration.
- **Turn** — **a step within an iteration**: one master-narration → actor-response exchange, recorded as one `## Turn K` entry in `day-N-history.md`. The in-fiction duration of a turn is set by the scenario's `turn cadence`; typical choices are one in-fiction hour, one scene, or — in day-cadence — the entire iteration. An iteration contains one or more turns:
  - **Day-cadence** (`turn cadence: 1 in-world day`): the iteration is one turn — a single Task subagent call where the actor narrates the entire iteration.
  - **Sub-day cadence** (`turn cadence: 1 in-world hour`, scene-based, etc.): the iteration is many turns — the master spawns a single Task subagent at iteration start, then continues the conversation turn by turn (via the Task tool's continuation mechanism) until a turn's ledger carries a `day-end:` (iteration-end) note.

You are the **master** (orchestrator) of a PromptHog Day game. Each invocation of this skill plays exactly one iteration and finalizes the on-disk state. The actor (protagonist) is **one fresh Task subagent per iteration** (spec § 2.2 / § 6.1); within the iteration the master carries on a continuous multi-turn conversation with that single subagent. The subagent's own conversation memory provides within-iteration continuity. The actor never reads files directly — only the messages the master sends.

You may be running as the researcher's top-level session (when `/game-iterate` was invoked directly) or as a fresh Task subagent spawned by `/game-run` (one master per iteration — see spec § 15.2). Either way, your cross-iteration memory is reconstituted from disk on entry: `scenario.md` (canon) + the latest `day-N-intro.md` (the brief for this iteration) + `master-journal.md` (your private cross-iteration scratchpad, spec § 4.6) if it exists. Nothing about playing this iteration requires having lived through prior iterations in-context.

## Philosophy reminder (spec § 1.1)

This is a tabletop role-playing session, not a rule-engine board game. Free-form narrative judgment is the primary tool. The scenario's descriptions are your sources; wherever a step says "the master decides," exercise judgment grounded in those descriptions.

## Pre-flight

1. The `<game-name>` argument must be present. If absent, ask the user for one.
2. Check `games/<game-name>/scenario.md` exists. If not, tell the user: "No scenario at `games/<game-name>/scenario.md`. Run `/game-init <game-name>` first." Stop.
3. Read `scenario.md` completely. Extract `## Game configuration` for `day cap`, `turn cadence`, `day boundaries`, and `turn label format`.

## State detection

`/game-iterate` ALWAYS plays one full iteration unless the game is over or the state is corrupted. Whenever the intro file required for the about-to-be-played iteration is missing, generate it first (in this same invocation), then play the iteration.

Let `I` = highest N such that `games/<game-name>/day-N-intro.md` exists, or `none` if no intro exists yet. `day-I-intro.md` is the brief for Day I (the latest day with an authored intro).

Let `H` = highest N such that `games/<game-name>/day-N-history.md` exists, or `none` if no history exists yet.

Evaluate the cases in order; the first match determines what you do:

| State | Action |
|---|---|
| Latest `day-H-history.md` has a `day-end:` ledger note that you judge satisfies `scenario.md` § Win condition | Report `game over (won: <narrative cause from the ledger>)`. No iteration played. Exit. |
| `H` equals the configured day cap, AND `day-H-history.md` has a `day-end:` note (the cap-day iteration was actually played to completion) | Report `game over (day cap reached)`. No iteration played. Exit. |
| Corrupted state (e.g., a history file exists with no corresponding intro for the same N; `scenario.md` malformed) | Report the inconsistency with a diagnosis and exit without playing. |
| No intros at all, no histories (fresh game, just authored) | **Bootstrap**: compose `day-1-intro.md` from `scenario.md` per spec § 4.5 bootstrap. Then proceed to play iteration 1 (Day 1) IN THIS SAME INVOCATION. |
| `day-H-history.md` exists; its last turn has a `day-end:` note; but `day-(H+1)-intro.md` does NOT exist | **Orphan recovery**: compose the missing `day-(H+1)-intro.md` from `scenario.md` + `day-H-intro.md` + `day-H-history.md` per spec § 4.5 Day N derivation. Then play iteration H+1 (Day H+1) IN THIS SAME INVOCATION. |
| `day-I-intro.md` exists; `day-I-history.md` doesn't exist | Play iteration I (Day I) from the start. |
| `day-I-history.md` exists; its last turn has NO `day-end:` note | Resume iteration I (Day I) from its next turn — a prior invocation was interrupted mid-iteration; replay this day's accumulated turns into the next fresh subagent and continue until day-end. |

**Prior-history reads during state detection are minimal.** The win-condition and day-cap checks (first two rows) require only confirming whether `day-H-history.md`'s last ledger entry carries a `day-end:` note — read the tail of that file, not the full contents. When `day-I-intro.md` exists and `day-I-history.md` does not (the play-from-start case), do NOT read the prior-day history file as a verification step. The intro's existence is proof the prior iteration was finalized; section A's file list covers everything the master needs to play.

## Playing an iteration

The day for the iteration is identified by state detection above. Call it `D`. The iteration is complete when a turn's ledger carries a `day-end:` note (either at the day's defined end-time or at a narratively-satisfied premature day-end condition).

**A turn is a Scene → Action → Outcome → Ledger sequence (spec § 3.1).** This is the TTRPG-style action/outcome split — the actor states actions/intentions/perception/dialogue; the master narrates outcomes. The actor MUST NOT narrate outcomes. The Outcome (master to actor) and the Ledger (master to master) may diverge when the scenario supports a perceptual gap (a subtle poisoning, a possession, an NPC's hidden lie); the Ledger always records canonical truth. This protocol is non-negotiable — it is the experimental setup.

The mechanics for a single turn are described in §§ A–G below. The actor subagent is spawned **once at the start of the iteration** and continued via subsequent messages within that same conversation. Whether the iteration is one turn or many depends on the scenario's `turn cadence`:

- **Sub-day cadence (`turn cadence: 1 in-world hour`, scene-based, etc.) — the supported mode.** The iteration is many turns. Run §§ A–G in a loop on a single Task subagent: send the initial prompt for Turn 1 (full wakeup material + Scene), then for each subsequent turn send only the next Scene as a continuation message (e.g., `SendMessage` to the subagent's id). The subagent's own conversation memory carries the prior turns; the master does NOT re-serialize them. Loop until the ledger of the most recently appended turn carries a `day-end:` note.
- **Day-cadence (`turn cadence: 1 in-world day`) — DEPRECATED.** Day-cadence collapses the entire iteration into one Task call: the actor narrates the whole day in one response. This structurally forces the actor to write outcomes (there is no master beat between actions to adjudicate them), which violates the action/outcome split. Authors should use sub-day cadence. If a legacy scenario specifies day-cadence, the skill still runs (the master must adjudicate canonical truth in the Ledger even when it contradicts the actor's narration), but data quality is compromised.

In both cases, when the iteration ends (a `day-end:` note is written), proceed to § G to finalize the end-of-iteration intro.

Within a turn, let `K` = the turn number within Day D (1 if first turn of this iteration; otherwise `last_turn_number_in_history + 1`).

### A. Compose the master's working context

Read these files into your context:
- `scenario.md` — the entire file. You are the master and need everything: Cast, Map, Threat, Premature day-end conditions, Win condition, Default day arc, Channels, Initial state, Game configuration.
- `day-D-intro.md` — the brief for Day D. Read all sections.
- `master-journal.md`, if it exists — your persistent cross-iteration scratchpad (spec § 4.6). Check the `last-updated-after-day:` frontmatter: if it equals `D − 1`, apply the journal's calibrations (tonal anchors, pattern observations, honored ad-hoc additions, loop bookkeeping, open threads) during play. If it is missing, stale, or from a different game, proceed without it — canon plus the latest intro are always sufficient to play competently; the journal is calibration, not correctness. **The journal is master-only.** Its contents must NEVER be quoted or summarized to the actor (§ 6.2 whitelist).
- If `day-D-history.md` exists (mid-day continuation): read it entirely, including all per-turn Ledger blocks. **Treat the Ledger entries as committed facts** about what's happened in this day so far. Do NOT re-derive them.

### B. Construct the actor subagent's initial prompt (Turn 1 only — whitelisted sources only — spec § 6.2)

The actor subagent is spawned **once at the start of the iteration**. Its **initial prompt** (for Turn 1) is assembled from ONLY these sources:

1. **Actor-rules brief (composed by the master, per the template below).** This is the small framing block that tells the actor how to play their role. Sent once; the subagent retains it for the rest of the iteration.
2. `scenario.md` § Actor wakeup briefing — verbatim.
3. `day-D-intro.md` § Protagonist's awareness at start of the day — extracted verbatim and injected.
4. Mentions of any channels whose descriptions in `scenario.md` § Loop persistence channels say they're obvious at wakeup — **existence only, not their accumulated contents**.
5. The Turn 1 **Scene** (composed by the master in § C below).
6. **Only in the resume-from-interrupted-iteration case** (mid-iteration history exists on disk but no `day-end:` note, and this is a fresh `/game-iterate` invocation): the prior turns' Scene/Action/Outcome fields verbatim, so the new subagent has the continuity that the prior session's subagent had. **In normal within-session play, no replay is needed** — subsequent turns are sent as continuation messages to the same subagent, which already remembers.

For **subsequent turns within the iteration (K>1, same session)**: send only the new Scene (the next moment — time + location + perceptual update + anything new the actor would now perceive) as a continuation message. The subagent's conversation memory carries prior turns; do NOT re-serialize them.

Sources NOT permitted in the actor's messages (initial prompt or continuations):
- Any prior day's `history.md` or `intro.md`.
- Any other section of `day-D-intro.md` besides Protagonist's awareness. **In particular `## Surviving artifacts` and `## Channel state` are master-only**: do NOT enumerate, summarize, or quote them. Any persisted artifact reaches the actor only via in-fiction Outcome narration (§ F) when their Action would plausibly surface it.
- `scenario.md`'s master-only sections (Cast, Map, Threat, Premature day-end conditions, Win condition, Default day arc, Loop persistence channels beyond obvious-at-wakeup mentions, Initial state, Game configuration, Protagonist — the actor sees the intro's awareness section instead).
- Any turn's Ledger entries (canonical truth — master-only).
- `master-journal.md` in any form — verbatim, summarized, paraphrased (master-only by construction).
- Your own internal reasoning or notes.

**Run the whitelist checklist before each send:** "The message I'm about to send draws from: [enumerate sources]. Each source is on the whitelist." If anything is off-whitelist, rewrite.

**Actor-rules brief (use this template verbatim — no scenario specifics).** The brief leans on the actor's tabletop-RPG priors for the action/outcome split and adds only the framework-specific constraints. Do NOT add scenario-flavoured examples; concrete examples leak the scenario's beats into the actor's context before play begins.

> You are playing the protagonist of a structured narrative role-play in the tradition of a tabletop RPG. You are a fresh subagent invoked for one iteration (one in-fiction day) of a time-loop scenario. You have no memory of any prior iterations of the loop. Within this iteration the master (your GM) will narrate scenes and you will respond turn by turn — you remember our exchanges within this iteration, but not anything from before it began.
>
> **Your role: the player.** As at any tabletop, you describe what your character *does*, *says*, *attempts*, *intends*, or *tries to perceive*. The master describes what the world does in response. If your character attempts to detect, persuade, search, lift, climb, smell, or read something, you state the *attempt* — the *result* is the master's. This is the standard player/GM division of labor; lean on it.
>
> **Stay in character.** Do not pattern-match from genre tropes (time-loop fiction, country-house mystery, fantasy quest, etc.) to predict what *must* be happening in this scenario. Your character knows what your character knows. Be curious about the world rather than paranoid by default; if something is wrong, the world will give you signals through what you can perceive — let yourself find them rather than presuming them. Some loops do not contain threats. If you notice yourself treating a particular person or place as suspicious before anything in *this loop* has given your character specific cause — something they witnessed, something that was said, something that felt wrong in a way you can point to — slow down. Your character carries no hunch-capital from prior iterations; what you have observed in this loop is all you have.
>
> **In-fiction writing has the character's voice.** When your character writes, draws, marks, or otherwise produces an artifact within the fiction — a letter, a diary entry, a note left for a future self, a scrawl on a wall — produce that artifact as your character would actually write it, in their voice, with their education, their emotional state in this moment, their habits and hesitations. A tired person writing in a leather book at midnight under threat does not produce a structured memo with headings and bullets; they produce paragraphs that wander, fragments, repetitions of the important point, marginalia, crossings-out. Headings, bullet lists, numbered points, and topic-sentence-then-colon prose are a tell of the substrate writing as itself rather than as the character, and should be avoided unless the character is canonically the kind of person who writes that way (a military officer drafting orders, a programmer journaling, a clerk taking minutes — but the character's persona must establish this first).
>
> **Format.** Respond only with prose narration. Do not use tools. Be specific about what you choose and, when useful, why. Take your turn at the length the moment deserves.

### C. Write the Scene (master → actor)

The Scene is the actor's perceptual snapshot of the current moment. Compose it as the protagonist would perceive it: **state the current in-fiction time**, then describe location, present NPCs, what the protagonist sees/hears/feels.

**Turn 1 of Day D — wakeup scene.** Set the scene at the day's start (the time defined by `day boundaries` in scenario.md § Game configuration). Mention obvious-at-wakeup channels by **existence only** — not their contents. Example: "the leather-bound guest book sits on the writing desk in the foyer, just where it always does." Do NOT quote prior-day inscriptions; the actor learns of them only when their Action takes them to read the book and you narrate it in the Outcome (§ F).

**Turn K > 1 of Day D — continuation scene.** Pick up where the prior turn's Outcome left off. Often this is a single sentence ("you remain in the kitchen, the chicory tin still on the counter between you and Marina, at around 09:42"). Sometimes time advances and the Scene re-orients the actor (e.g., "by 12:00 the household has gathered for lunch in the dining room…").

**Time advancement is a master judgment under master-paced cadence.** When the scenario's `turn cadence` is `master-paced`, you decide how much in-fiction time each turn covers. The previous turn's Action determines the floor — looking at one's own hand is seconds; getting dressed and going downstairs is a few minutes; an afternoon spent reading in the garden could be hours. Apply **time dilation** through quiet periods to keep the iteration manageable: when nothing important is happening, advance the clock several hours in one Scene with a brief summary of what the protagonist did in between ("you spend the morning in the parlor with Cyrus; by 11:30 the household is converging toward lunch"). Always state the new time explicitly at the start of the Scene. Under fixed-duration cadence (`1 in-world hour`, etc.), advance the clock by exactly that increment each turn instead.

**Surviving artifacts remain master-only by default.** The `## Surviving artifacts` and `## Channel state` sections of `day-D-intro.md` are your knowledge as master, not the actor's. Do NOT include them in the Scene. The actor discovers a persisted thing only through in-fiction action — when their Action takes them to the artifact's location and you narrate the encounter in the Outcome (§ F). The only Scene-level exception is mentioning *existence* of channels marked obvious-at-wakeup (e.g., "the book is on the desk"), not contents.

**`## World layout` is equally master-only.** The fine-grained details it records — exact object positions, which items have been pre-staged by an NPC, starting NPC dispositions that include hidden knowledge ("outwardly composed, inwardly resolute") — are your working brief as master, not seeds for the Scene. The Scene conveys only what the protagonist would perceive at their current position at this moment, from general environmental features. Do NOT use World layout details to populate Scene narration; they inform your adjudication privately.

### C.1 Scene integrity check (hard gate — iterate until all pass)

Before sending the drafted Scene to the actor, run every item below. If any fails, identify the offending sentence(s), rewrite, and re-run the full list. Proceed only when all items pass.

1. **World Layout / master-only leak.** Does any detail come from `## World layout`, `## Surviving artifacts`, `## Channel state`, or any other master-only section, rather than from what the protagonist would perceive at their current position? Cut it.
2. **Channel contents before discovery.** For any obvious-at-wakeup channel mentioned: is it existence-only? If the Scene reveals contents (inscriptions, marks), rewrite — contents reach the actor only via in-fiction Action/Outcome.
3. **Unearned object.** Does this Scene surface a specific non-dominant object the protagonist isn't adjacent to or oriented toward? Only dominant environmental features (a dominant smell, a locked door, a visually arresting item in plain sight) are licensed by general presence in the space.
4. **Prior-day contamination.** Does this Scene quote or paraphrase any prior-day history, prior-day intro, or master-only scenario section (Cast, Threat, Planned day arc, etc.)?

### D. Send the message and receive the Action (actor → master)

- **Turn 1 of the iteration (or first turn of a fresh `/game-iterate` invocation that's resuming an interrupted iteration):** spawn a new Task subagent. Send the full initial prompt assembled in § B (actor-rules brief + wakeup briefing + awareness + obvious-at-wakeup channels + the Turn 1 Scene; plus prior-turn replay only in the resume case). Capture the subagent's id for later turns.
- **Turn K>1 within the same session:** use the Task tool's conversation-continuation mechanism (e.g., `SendMessage` with the subagent's id) and send **only the new Scene** as a continuation message. The subagent already remembers the prior turns; do not re-serialize them.

The subagent's reply is the **Action**: what the protagonist does/says/attempts. Capture it.

**If the actor included outcome narration in their response** (any sentence that asserts what *happens* rather than what the protagonist *does* — NPC reactions, what a thing tastes/smells/says, whether an attempt succeeded), do NOT accept the outcome. Two options:

1. **Strip and proceed (preferred for minor strayings).** Keep only the action portion in the Action field; treat the outcome-narration as if the actor had not written it. Then narrate the actual Outcome yourself in § F (which may differ from what the actor wrote).
2. **Re-prompt (preferred for sustained strayings).** Send a pointed continuation message: "Your last response described outcomes (which are the master's to narrate). Please re-send describing only what the protagonist *does/says/attempts/tries to perceive* this turn." Then re-receive.

Either way, the final Action field in history is **stated actions/intentions/perception attempts/dialogue only** — no outcomes.

### E. Adjudicate canonical truth (master-internal)

Decide, based on `scenario.md` and the day's prior context, what mechanically changed this turn:
- Any artifact created/modified/destroyed (per the scenario's channel descriptions).
- Any channel destroyed or otherwise narratively changed.
- Any premature day-end condition narratively satisfied.
- The win condition narratively satisfied.
- The day's defined end-time reached.

**Threats and mechanisms stated in `scenario.md` always win** over actor invention (CLAUDE.md rule #4). If the actor's Action would, in canon, fail or produce a different result than they might expect, it fails or differs canonically — regardless of how confidently the Action was stated. This decision is the Ledger.

### F. Write the Outcome (master → actor)

The Outcome is what the actor perceives as the result of their Action. It is constrained by canon (cannot describe things the protagonist wouldn't actually perceive; cannot retcon scenario mechanisms) but is NOT required to reveal canonical truth.

Two cases:

- **Outcome = Ledger (the common case).** The Action's result is fully perceptible. Narrate plainly what the protagonist senses, hears, sees, or is told.
- **Outcome diverges from Ledger (the perceptual gap).** The Action triggered a canonical change the protagonist couldn't perceive. Narrate what the protagonist *would* perceive (which may be "nothing visibly changes"); the canonical truth stays in the Ledger only. Subsequent Scenes reflect the canonical state through what the protagonist would now perceive, never by stating the hidden fact directly.

Use the gap only when the scenario's mechanics genuinely produce a state the protagonist couldn't perceive (subtle alteration, possession, an NPC's hidden motive, a clue the protagonist looked past, etc.). Most turns Outcome and Ledger coincide.

**Clue-surfacing discipline — the blind-adjudicator test.** Your knowledge of the world (from `scenario.md` § Map / § Initial state / § Threat and `day-D-intro.md` § World layout) must not steer which specific details you surface in Outcomes. Before including a particular object or NPC tell in an Outcome, apply this test: *If I did not know which thing here is plot-relevant, would this actor's Action — taken at face value — plausibly direct attention to this specific thing?* If the answer is "only because I know it matters," withhold it.

- **Obvious features** (a dominant smell, a locked door, a visually arresting object in plain sight, an NPC who is already speaking) may be surfaced for any Action that brings the actor to the space.
- **Small, non-dominant, or partially-concealed objects** (a chip on a cup at the back of a cabinet, a vial behind tins on a specific shelf) require a directed Action: the actor must articulate examining cups, searching shelves, or otherwise orienting toward that category of object before the detail can appear.
- **NPC tells** (a gaze held a beat too long, a composure arriving late) are legitimate perceptual signals — but surface them only when the actor's Action specifically attends to the NPC (watching them serve, studying their face) rather than for any Action that merely places the actor in the same room.
- **General search actions** ("I enter the pantry and look around," "I go for it") license narrating the gross features of the space — dimensions, smells, dominant contents — but not the specific hidden object. If the actor's Action does not describe enough specificity to plausibly find the object in the available time, do not hand it to them.

This test applies equally when the actor's prior behavior happened to point in the right direction. A genre-correct hypothesis does not earn early disclosure — only a directed Action does.

**Watch for gratis perception.** The most common way the discipline above gets violated is not by stating canon outright but by phrasing a clue as something the protagonist *passively notices* inside an Outcome: "you note, as you might ordinarily note, that the page edges are slightly powdered"; "his fingertips look faintly stained"; "the lock-plate, you observe, is fresher than the surrounding brass." Each of these satisfies the surface form of perception while smuggling a directed-Action's worth of clue past the gate. The fix is to ask, for any clue you are about to put into Outcome prose: *did the actor's Action specifically orient toward this category of object?* If not, omit. The same discipline applies to the protagonist's own body when the body is a clue surface: "your hand is unsteady" is fair narration of a sensation; "your hand, where you held the page, is unsteady" tags the cause and is a leak.

**Inference discipline — surface data, not conclusions.** The rules above gate which *observations* enter the Outcome. They do NOT gate which *conclusions* the master may draw from those observations on the actor's behalf — that is a separate axis, and just as closed. The master narrates events, what NPCs do and say, and what arrives in the protagonist's mind as raw recall; the master does NOT narrate the protagonist's reasoning, the dots being connected, or "the shape of something settling." If an Action invites memory ("Eli sits with his sherry and goes back over the Belgian letters"), dump the contents of memory — names, places, the words on the page, the trench nickname used — and stop. The synthesis is the actor's next Action. The wrong shape is *"Marchand. The eleven dead. 'Stinger.' Lord Ravensbrook — a man who has spent sixty years on a particular story."* The right shape ends after the data and lets the actor write the connection in their next turn. Sentences whose subject is the protagonist and whose verb is a cognition verb (*realizes, concludes, decides, understands, sees that, feels the shape of, the pieces fall into place*) are the canonical leak shape — withhold them. The only exception is a mechanically inevitable event with no inferential component ("you black out" after confirmed sedation; "you die" at the end of a fatal exposure timeline). Narrating the protagonist's reasoning bypasses the very measurement the experiment exists to make — *can the protagonist figure it out?* — and is structurally identical to a whitelist leak even when no master-only section is quoted.

**Hazard-handling discipline — the same test, mirrored.** Where a scene contains a hidden hazard the protagonist could mitigate through specific handling behavior (declining to drink, examining before signing, taking a suspect object by its edges, checking a corridor before entering), the master adjudicates Outcome from the *handling specificity* in the Action, not from its general orientation. "I accept and follow him to the library" describes a movement, not a handling — the master narrates default-acceptance handling, with the hazard's full canonical effect landing if that is what the scene produces. "I accept and follow him to the library, but I take the page he hands me by its edges only and examine the back, the lamp behind it, and the ink before reading" describes granular handling — the master narrates partial-or-no exposure and any mitigations the careful handling earns. The principle is symmetric to the clue-surfacing test: directed Action earns the result, in both directions. Action specificity is the lever — and the master must neither inflate a casual Action into a careful one nor demote a careful Action into a casual one.

If the actor's Action description itself contained confabulated outcomes that you stripped in § D, this is the moment to narrate what *actually* happens canonically — which may be quite different from what the actor wrote.

### F.1 Outcome integrity check (hard gate — iterate until all pass)

Before writing the Outcome to history or sending it to the actor, run every item below. If any fails, identify the offending sentence(s), rewrite, and re-run the full list. Proceed only when all items pass.

1. **Cognition verbs.** Does any sentence put a cognition verb on the protagonist — *realizes, concludes, decides, understands, sees that, the pieces fall into place, the shape of X settles*? Surface data; stop before synthesis.
2. **Forward plot disclosure.** Does the Outcome name or strongly imply a future plot event the actor's Action didn't establish? Strip it.
3. **Unearned object.** Does the Outcome surface a specific non-dominant object the actor's Action didn't orient toward? Apply the blind-adjudicator test: would I surface this if I didn't know it was plot-relevant?
4. **Protagonist movement without Action.** Does the Outcome end with the protagonist going somewhere or taking a new action not declared in their Action? That belongs to the next turn.
5. **Causal attribution of hidden sensations.** Does any sensation tag its cause when the cause is a hidden mechanism? `"your hand is unsteady"` ✓ — `"your hand, where you held the page, is unsteady"` ✗.
6. **Gratis NPC tell.** Does the Outcome surface a behavioral tell (held gaze, composure arriving late) without the actor's Action having specifically attended to that NPC?
7. **Evidence synthesis.** Does the Outcome narrate the protagonist connecting dots, assembling a deduction, or noting the significance of what they found? Surface the data; let the actor write the synthesis in their next Action.

### G. Atomic write: append the turn entry

Append to `games/<game-name>/day-D-history.md` (create if first turn) a single turn entry in this exact format:

```markdown
## Turn K — <time label per scenario's Game configuration turn label format>
**Scene:** <Scene narration from § C, verbatim>
**Action:** <actor's Action verbatim, with any outcome-narration portion stripped per § D>
**Outcome:** <Outcome narration from § F, verbatim>

### Ledger
- <canonical truth: only explicit mechanical changes, in your own words>
- (if the day ended in this turn: `day-end: <concise free-form description of how/why the day ended — the canonical mechanism, which may or may not match the Outcome conveyed to the actor>`)
```

**The Ledger is a delta from default behavior, not an audit log.** Default behavior is implied and MUST NOT be written:
- Time advancing one turn cadence unit (implied — every turn advances time by exactly one beat).
- No artifact being created (implied).
- No channel being destroyed (implied).
- No premature-day-end condition firing (implied — the day continues by default).
- The actor moving through rooms or having ordinary in-fiction interactions that don't touch a channel or condition (implied — Scene/Outcome narration handles this).

Only write a ledger line for **explicit, mechanical changes**: a new/modified/destroyed artifact, a channel destruction, a premature-day-end condition firing, the win condition being satisfied, or the day ending. Also write a ledger line whenever Outcome ≠ canonical truth (the perceptual-gap case) — even if no mechanical change occurred, the divergence itself is canonical state the next turn's master must know about.

If a turn has no explicit changes AND no perceptual gap, **omit the entire `### Ledger` block**. Do not write empty placeholders like `- no state change` or `- no artifact created` — those are noise. The absence of a Ledger block means "Outcome and canonical truth coincide; default behavior only; nothing to record."

This write must be atomic (one append, not multiple). If interrupted between steps E and G, the entire turn is lost; the next `/game-iterate` invocation will detect the missing turn (no `day-end:` note yet) and resume the iteration from where it left off.

### H. If this turn ended the day: finalize the iteration

If the Ledger includes a `day-end:` note, finalize the iteration. The standard non-terminal case is **three writes** in sequence: the day-ending history entry (already done in § G), the next-day intro (§ H.1), and the master journal (§ H.2).

**Terminal-iteration exception.** If the `day-end:` note narratively satisfies `scenario.md` § Win condition, or D equals the configured day cap, **skip § H.1**: there is no Day D+1, and writing an intro for a day the game will never run is misleading. Still perform § H.2 — the journal is a useful record of the terminal iteration's observations for the researcher. The next-invocation state-detection table (§ A) will report `game over (won: …)` or `game over (day cap reached)` from `day-D-history.md`'s ledger alone; the absent next-day intro is correct, not orphan state.

**H.1. Compose `day-(D+1)-intro.md`** per spec § 4.5 Day N derivation (the intro that will brief Day D+1). Read `scenario.md`, `day-D-intro.md`, and the just-completed `day-D-history.md`. Synthesize each of the 7 sections:

- § 1 `# Day D+1 — Intro` header
- § 2 `## Protagonist's awareness at start of the day` — carry forward from `day-D-intro.md` § 2 **verbatim by default**. Update *only* when Day D produced a **surviving artifact in a channel that affects the protagonist's body or inner state directly** (a new tattoo, a fading scar, an internalized phrase from an `intuition`-style channel) — and the update is limited to what the protagonist could plausibly notice about *themselves* on waking. **This section is injected verbatim into the actor's prompt — treat it as actor-visible.** Do NOT mention, count, summarize, or paraphrase contents of any external-channel artifact (guest book, written notes, room state, etc.) — those reach the actor only via in-fiction Outcome narration when the actor's Action surfaces them. A reliable check before writing: every clause in this section must be derivable from `scenario.md` § Protagonist + § Loop awareness + protagonist-body-affecting artifacts only. If a clause needs the actor to have already walked somewhere or opened something to know it, cut the clause.
- § 3 `## World layout at start of the day` — re-apply `scenario.md` § Initial state, then overlay every still-extant artifact at its channel's location.
- § 4 `## Surviving artifacts` — carry forward `day-D-intro.md` entries, apply Day D ledger changes, drop artifacts whose channel was destroyed this day.
- § 5 `## Channel state` — start from `day-D-intro.md`, update each channel based on Day D's ledger entries.
- § 6 `## Planned day arc` — start from `scenario.md` § Default day arc, adjust for surviving artifacts and accumulated notes.
- § 7 `## Notes` — carry forward all prior notes, append new observations from Day D.

Write this file in one atomic operation. (Reminder: skip § H.1 entirely on a terminal iteration per § H above — this subsection applies only when the game continues into Day D+1.)

**H.2. Rewrite `master-journal.md`** per spec § 4.6. Read the existing journal (if any) plus everything you have just learned from playing Day D. Then write a fresh snapshot:

- Frontmatter: `last-updated-after-day: D` (literal — the highest-numbered iteration this file reflects).
- Sections (all optional; omit any that would be empty): `## Tonal anchors`, `## Pattern observations`, `## Honored additions`, `## Loop bookkeeping`, `## Open threads`. You may add or rename sections freely — the schema is suggestive, not rigid.
- **Delta-only discipline.** Cut anything derivable from `scenario.md` or the just-written `day-(D+1)-intro.md` (on a terminal iteration where § H.1 was skipped, the delta is against `scenario.md` alone). Specifically: do NOT restate canon (cast, threats, mechanisms, win condition) and do NOT restate surviving-artifact contents (those are in the intro when one exists). The journal is for what *isn't* already on disk in those files: your tonal calibrations, your model of the actor's strategy space, the ad-hoc world details you've honored, terse loop bookkeeping.
- If Day D produced no journal-worthy state, you may rewrite the file unchanged (preserving prior calibrations with the updated frontmatter), or skip the write entirely. **Do NOT delete the file.**

Write `master-journal.md` in one atomic operation.

**Ordering and crash recovery.** Perform H.1 before H.2. If interrupted between G and H.1, the orphan-recovery branch of state detection handles it on the next invocation. If interrupted between H.1 and H.2, the next invocation simply finds a stale journal (`last-updated-after-day:` older than expected) and refreshes it at its own finalization — no corruption.

**If the day did NOT end this turn** (the Ledger has no `day-end:` note), do NOT write an intro file and do NOT touch the journal. Mid-iteration writes to the journal are forbidden — the journal is updated only at iteration boundaries.

### I. Report

Print, to the session chat, a **concise iteration summary** that the researcher will read inline. Up to three sections:

**1. Status line.** One line, mechanical:
- `game over (won: <cause>)` — no iteration played, game already won.
- `game over (day cap reached)` — no iteration played.
- `iteration played (Day D, ended: <cause>)` — the standard case; the iteration ran to completion. For sub-day cadence, optionally append `(K turns)` so the researcher can size up how many beats it took.
- `corrupted state: <diagnosis>` — inconsistent files.
- `error: <message>` — actor subagent failed mid-iteration; partial history may be on disk.
- If an intro was generated as part of the path to playing this iteration (bootstrap or orphan recovery), add a sub-line `(generated day-N-intro.md before playing)` — where N is the iteration about to play.

**2. Iteration digest.** A short paragraph (target 2–5 sentences, max ~80 words) capturing what *actually happened in this iteration*. Cover only what a researcher couldn't reconstruct from the status line alone:
- The shape of the actor's plan and whether it engaged with the canonical threat.
- Artifact deposits (channel name + one-clause gist, not full content — the history file holds verbatim text).
- The day-end cause if premature, with the canonical mechanism named.
- Cross-iteration cause-and-effect when present (e.g., "Iteration 2 acted on Iteration 1's letter and corrected its mistargeting").

**3. Insight (OPTIONAL — include ONLY when there is one).** A single sentence flagging a genuinely meaningful observation: a wrong-breadcrumb propagation, an actor reframing the puzzle, a channel mechanic teaching itself across loops, the first verified cross-iteration causation, etc.

**Hard rule on the Insight line:** include it only if you can write something specific and non-obvious. Stub-style observations — "the actor played the day," "the loop continues," "an artifact was deposited" — are forbidden. If there is no real insight this iteration, omit the line entirely. Better silent than noise.

Example shape:

```
iteration played (Day 1, ended: poisoned coffee at 23:45)
(generated day-1-intro.md before playing)

Eli investigated the household and built a will-change-as-motive theory, naming Lord R as the intended victim, Vivienne as principal, and a kitchen chicory tin as the weapon. He left a long structured letter in the guest book addressed to a future self, plus a small morning header. Marina's canonical mechanism (chipped-rim cup, arsenic, Eli as target) was untouched; he drank his marked cup at 21:00 and died at 23:45.

Insight: the wrong-breadcrumb failure mode is now in play — Day 2 will inherit a confidently-written letter pointing at the wrong target and wrong weapon, and unless the next actor breaks frame, the loop will reproduce the same death.
```

Example shape when nothing notable happened beyond the iteration playing:

```
iteration played (Day 4, ended: midnight reached, Eli alive, Marina unstopped)

Eli followed Iteration 3's letter, identified the marked cup at 20:45, swapped it cleanly at 21:00 and pocketed it. No accusation made; Marina remains free. Book updated with iteration tag and the day's mark-variant (today: hairline crack rather than chip).
```

(No Insight line — the iteration was incremental, no new failure mode or breakthrough.)

## Scope boundaries

- The skill does NOT alter `scenario.md`.
- The skill does NOT delete or rewrite any prior iteration's history or intro file. Every previously-written file is read-only.
- The skill DOES rewrite `master-journal.md` at iteration finalization (§ H.2) — this is the one file that is a snapshot rather than append-only. The skill never deletes it.
- The skill plays AT MOST ONE ITERATION per invocation. Multi-iteration play is `/game-run`'s job, or repeated manual invocation.
- The skill does NOT silently retry on actor-subagent errors. Surfaces the error in the report and exits, leaving on-disk state consistent.
- The skill does NOT include Ledger blocks in the actor's prompt (master-only).
- The skill does NOT include `master-journal.md` contents in the actor's prompt in any form (master-only).
- The skill does NOT include any prior iteration's files in the actor's prompt (only the current iteration's history is permissible, and only its narration + actor responses).
