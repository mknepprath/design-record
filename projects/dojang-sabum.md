---
kind: project
title: Dojang Sabum
status: idea
owner: Michael Knepprath
date: 2026-12-15
---

# Dojang Sabum

A top-down iOS pixel game, built with Swift and SpriteKit. The player is the Head Sabum, the head black belt of a taekwondo dojang, running a class through black belt assistants called Kyosanim. The Head Sabum gives orders to the Kyosanim; each Kyosanim teaches and disciplines a group of lower-belt students in their own way, according to their personality. The Head Sabum steps in with a student directly only when the moment calls for it.

This is the game design document. The concept is the owner's, defined 2026-12-15, including the instructor hierarchy, Kyosanim personalities, discipline system and student archetypes. Anything marked **(proposed)** was added while drafting this document to make the concept concrete; it is a starting point, not a decision. All numbers are proposed and untested.

## Problem

No evidence recorded yet. This project starts from a game idea, not an observed need; whether the core loop is fun is the first thing to test.

## Goal

The player can run a class from line-up to bow-out on an iPhone, see each group respond to the player's orders and to the Kyosanim teaching it, and finish with a report whose result follows from how the class was run.

## Design pillars (proposed)

1. **The Head Sabum orders; the Kyosanim teach; the students perform.** Input is normally an order to a Kyosanim. Addressing a student directly is a rare, deliberate exception, and no student is ever controlled like a game character.
2. **The Kyosanim are people, not buttons.** They act on their own judgment, so running the class means knowing who to trust with whom, and when to step in.
3. **The floor is the feedback.** Sync, readiness and morale are visible in the sprites before they appear in a meter.
4. **Timing is judgment, not reflex.** The skill is reading when the room is ready.

## Core loop

### Within a class

1. Read the room: who is ready, who is drifting, how much time is left.
2. Choose a Kyosanim, or all of them, and an order from the palette.
3. The Kyosanim calls the command, and their group responds according to rank, morale, archetype and the clarity of the command.
4. Timing and execution quality change the class score and student morale.
5. Watch how each Kyosanim handles mistakes and misbehavior; let it stand, override it or escalate it.
6. Repeat, moving through the phases, until bow-out.

### Class phases

The Head Sabum sequences the phases.

| Phase | What happens | What it tests (proposed) |
| --- | --- | --- |
| Warm-up | Jogging in place, jumping jacks | Pacing: raises readiness, costs time |
| Stretching | Held stretches | Patience: cutting a hold short loses its benefit |
| Patterns | Poomsae / forms, executed as a synchronized group | Cadence: keeping mixed ranks together |
| Bag work | Students rotate through kicking bags | Throughput: calling rotations without idle lines |
| Sparring | Paired students | Matching: pairing ranks well, stopping on time |
| Cool-down / bow out | Class settles, lines up and bows | Closing: finishing in order and on time |

Sequencing rules (proposed):

- Every class opens with a line-up and bow, and ends with a bow-out.
- The middle phases can be reordered or skipped. Skipping warm-up or stretching lowers execution quality in later phases.
- Staying in one phase too long lowers morale; leaving too early forfeits improvement.

## Instructor hierarchy

| Role | Who | Gives | To |
| --- | --- | --- | --- |
| Head Sabum | The player; one per dojang | Orders; by exception, direct address | Kyosanim; by exception, a student |
| Kyosanim | Black belt assistants, several per dojang | Commands, corrections, punishments | Their assigned group |
| Students | White to red belts | Nothing | Nobody |

In this document an *order* goes from the Head Sabum to a Kyosanim, a *command* goes from a Kyosanim to students, and a *direct address* goes from the Head Sabum to one student. Sabum is the Korean term for a master instructor and kyosanim for an instructor ranked below one (recalled, not checked).

Rules:

- Each Kyosanim is assigned a group of students to teach.
- Kyosanim run the drills the Head Sabum orders, but correct and punish students on their own initiative, according to their personality.
- The Head Sabum can override or escalate anything a Kyosanim decides.
- The Head Sabum normally reaches students through their Kyosanim, and can address one directly when needed.

Proposed details:

- The player assigns groups before class and can move a student to another Kyosanim during it, at the cost of class time.
- A Kyosanim calls an order as a command immediately, so timing stays the player's judgment.
- A Kyosanim whose group is left without a new order keeps the last drill going. The group's morale falls the longer that lasts.
- A larger group is harder to hold: drift and misbehavior spread further before the Kyosanim contains them.

### Kyosanim personalities

Each Kyosanim has a distinct personality and strength. Personality decides when they punish, what they choose and how their group feels about it.

| Personality | Teaching style | Strength (proposed) | Weakness (proposed) | Discipline on their own initiative |
| --- | --- | --- | --- | --- |
| The Strict One | High standards; students fear and respect them | Misbehavior rarely spreads | Morale wears down over a long class | Quick to punish; small mistakes count (proposed) |
| The Encouraging One | Patient; builds confidence | Morale holds and recovers quickly | Misbehavior can spread before they act | Slow to punish; tries a redirect first (proposed) |
| The By-the-Book One | Follows the curriculum precisely, no improvisation | Clean, synchronized patterns | Does not adapt to a student who needs something different | Same response to the same offense, whoever commits it (proposed) |
| The Competitor | Pushes students hard, focused on tournament performance | Fast skill growth in sparring and bag work; tournament preparation | Tires students and leaves slower ones behind | Punishes low effort more than mischief (proposed) |

Matching Kyosanim to students is therefore a decision in its own right. The [archetypes](#archetypes) below say who suits whom.

### Direct address

Direct address is the exception, not the norm. It has three uses:

| Use | When | Effect (proposed) |
| --- | --- | --- |
| Override | A Kyosanim's response is wrong for the student or the cause | Cancels or replaces the response |
| Escalation | The Kyosanim's response has not worked | Stops the behavior at once and settles nearby students |
| Special recognition | A student has earned notice in front of the class | Large morale gain for the student, smaller for the group |

Override and escalation can also go through the Kyosanim as an order, which is the usual route (proposed). Direct address is stronger but has a price (proposed): it takes the player's attention off every other group, each use in a class has less effect than the last, and correcting a student over a Kyosanim's head weakens that Kyosanim's hold on the group for the rest of the class. Recognition does not weaken the Kyosanim.

## Student system

### Ranks

Belts run from white to red, all below the black belts of the Head Sabum and Kyosanim. Each rank has a skill cap: the best execution a student can reach, however well the class is run.

| Belt (proposed ladder) | Skill cap (proposed) | Behavior |
| --- | --- | --- |
| White | 40% | Fumbles patterns |
| Yellow | 55% | Knows the opening moves, loses the sequence (proposed) |
| Green | 70% | Holds the sequence, timing varies (proposed) |
| Blue | 85% | Reliable unless morale is low (proposed) |
| Red | 100% | Executes cleanly |

### Student state (proposed)

| Attribute | Lifetime | Effect |
| --- | --- | --- |
| Rank | Persistent | Sets the skill cap |
| Archetype | Persistent | Sets how the student behaves; see [Archetypes](#archetypes) |
| Skill | Persistent | Grows toward the cap through good classes |
| Morale | Per class | Low morale causes drift; the Kyosanim's personality affects how fast it falls and recovers |
| Readiness | Per command | Whether the student can act on the next command |
| Sync offset | Per command | Delay between the group's beat and the student's animation |

### Archetypes

Some students have a named personality type. Archetype is separate from rank, so any type can wear any belt below black, though the Little Kids are mostly white and yellow belts (proposed).

| Archetype | Behavior | Effect on the group | What they need |
| --- | --- | --- | --- |
| Teacher's Pet | Does everything correctly, eager to please, always first to respond | Steady | Little attention |
| Class Clown | Consistently does things wrong and distracts other students | Undermines class morale if not managed; a positive force if disciplined or redirected well | Well-judged discipline or a job to do |
| The Shining Star | Naturally talented; picks up techniques fast | Sets a visible standard (proposed) | Challenge, or they become complacent |
| The Little Kids | Young; don't fully grasp instruction, easily distracted | The class has a soft spot for them; even the strictest Kyosanim softens around them | Gentle handling; they can't be disciplined harshly |
| The Awkward One | Tries hard, but coordination is off; often out of sync | Breaks the group's sync without meaning to (proposed); a big payoff moment when they finally nail a technique | Patient instruction |

Proposed mechanics:

- **Teacher's Pet:** always performs at the skill cap for their rank and does not drift. "Correctly" means the best that belt can do, so a white belt Teacher's Pet is still a white belt. Being ready first makes them a false cue: the player who orders on their readiness orders too early for everyone else.
- **Class Clown:** unmanaged, misses commands on purpose, pulls neighboring students out of sync and drains class morale until someone steps in. Each well-judged punishment or redirection moves them toward a turned state that persists between classes. A turned Class Clown performs normally and raises the morale of nearby students; ignoring or over-punishing them moves them back.
- **The Shining Star:** gains skill faster than anyone. Repeating drills they have mastered makes them complacent: skill growth stops and execution turns careless. Harder work, a stronger sparring partner or the Competitor brings them back. Unlike the Teacher's Pet, they are talented rather than dependable.
- **The Little Kids:** become ready slowly, follow only short, familiar commands, and wander when a drill runs long. Push-ups and horse stance holds are unavailable for them; every Kyosanim, the Strict One included, redirects instead. Handling them kindly raises the whole class's morale.
- **The Awkward One:** carries a constant sync offset that is not drift, so a reset does not fix it. Patient repetition builds hidden progress on a technique, and punishment or rushing stalls it. When they finally nail the technique, the class reacts, morale jumps across the room, and the offset for that technique is gone for good. It is the best moment for special recognition.

Proposed pairings:

| Student | Suits | Clashes with |
| --- | --- | --- |
| Teacher's Pet | Anyone | Nobody |
| Class Clown | The Strict One contains them; the Encouraging One turns them | The By-the-Book One, who never thinks to redirect |
| The Shining Star | The Competitor | The By-the-Book One, who will not skip ahead |
| The Little Kids | The Encouraging One | The Competitor, who sets too hard a pace |
| The Awkward One | The Encouraging One | The Strict One, who reads a lack of coordination as a lack of care |

Position within a group matters too: placing a Class Clown beside a Teacher's Pet limits the spread of distraction, since the Teacher's Pet does not drift.

Students without an archetype follow rank and morale alone.

### Drift

Students fall out of sync when morale drops or commands are unclear.

A command is unclear (proposed) when it is issued before students finish the last one, when it skips a required setup command, or when it is above a student's rank. Drift recovers through a reset such as "Attention", at the cost of class time (proposed).

### Mixed-belt rooms

Mixed rooms require differentiated instruction: one command rarely suits everyone.

Each group has its own Kyosanim, so groups can do different work at once. Proposed mechanic: the player selects a Kyosanim before giving an order, so red belts can run a pattern while white belts drill stances. Each extra group divides the player's attention, and a group left without orders drifts.

## Discipline system

Kyosanim punish students who perform moves incorrectly or misbehave, on their own initiative and in keeping with their personality. No order is needed. The player's part is to judge the Kyosanim's judgment: let it stand, override it or escalate it.

| Response | Fits (proposed) | Cost and effect (proposed) |
| --- | --- | --- |
| Push-ups | Misbehavior, talking, distracting others | Quick; stops the behavior, small morale loss for the student |
| Hold a horse stance | Sloppy or careless technique | Longer; small skill gain, tires the student if held too long |
| Sit out a rotation | Repeated misbehavior | Removes the distraction; the student gains nothing from that rotation |
| Redirect: count the cadence, hold a bag, lead a warm-up | A Class Clown seeking attention; Little Kids losing focus | No morale loss; fails if the group is already drifting |

Proposed flow:

1. A Kyosanim notices a problem in their group and signals the response they intend, shown on the floor above the student. How soon they notice and what they choose depend on their personality.
2. The player has a short window to step in, through the Kyosanim or by direct address. Doing nothing lets the Kyosanim's decision stand.
3. The response is carried out while the rest of the group continues.
4. If the Kyosanim misses a problem or chooses to wait, the player can order a response or address the student directly.

Proposed judgment rules, which apply whether the Kyosanim or the player chose the response:

- **Fair:** the response fits the cause and the student. The behavior stops and group discipline rises.
- **Unfair:** punishing a mistake caused by an unclear command, a move above the student's rank, or the Awkward One's coordination costs morale across the group. The fault was not the student's.
- **Excessive:** repeated punishment of one student loses effect and lowers their morale.
- **Ignored:** misbehavior left alone spreads to neighboring students.
- **Overridden:** overriding an unfair response prevents its morale cost. Overriding a fair one tells the group that the Kyosanim can be ignored, and discipline drops.

## Command system

The player gives orders from a tap-to-select palette: first the Kyosanim, or all of them, then the order. The Kyosanim calls it to their group as a command. Overrides, escalations and direct address use the same palette (proposed).

| Command | Purpose | Requires all students ready (proposed) |
| --- | --- | --- |
| "Line up" | Form rows | No |
| "Attention" / "Charyut!" | Bring the class to attention; reset drift | No |
| "Kyungye!" | Bow | Yes |
| "Back kick — bag!" | Start a bag drill | Yes |
| "Free spar" | Start paired sparring | Yes |
| "Bow out" | End the class | Yes |

Charyut is the Korean command for attention and kyungye the command to bow (recalled, not checked). "Attention" and "Charyut!" are treated here as one command in two languages; whether they should be separate is an open question.

### Timing windows

Ordering the next command too early or too late hurts class flow. Windows are tracked per group (proposed). Each command opens a window once students have carried it out.

| Timing | Result (proposed) |
| --- | --- |
| Early | Unready students miss the command and drift; discipline drops |
| In window | Full execution quality; small morale gain |
| Late | Students fidget; morale and time management drop |

Some commands wait on everyone they address: all students in the group, or in the whole room when the order goes to every Kyosanim, must be ready first. Issuing one early does not start it (proposed); it counts as an unclear command.

### Palette behavior (proposed)

- Show only orders valid for the selected Kyosanim's group in the current phase, plus "Attention".
- Show discipline responses when that Kyosanim has signaled a problem, with their intended response marked, or when the player taps a misbehaving student.
- Tapping a student, rather than a Kyosanim, opens the direct address options: override, escalate, recognize. They look different from ordinary orders, so stepping in is never accidental.
- Keep the palette in the lower third of the screen, within thumb reach and clear of the floor.
- Show readiness on the students, not as a countdown on the button.

## Scoring

### End-of-class report

| Measure | Inputs (proposed) |
| --- | --- |
| Student improvement | Skill gained, relative to each student's cap |
| Class discipline | Commands issued in window, time spent in sync, misbehavior handled fairly by the player and the Kyosanim |
| Time management | Phases completed, idle time, finishing on schedule |

Each class earns 1 to 3 stars. Proposed thresholds on the average of the three measures: one star for completing the class, two at 60%, three at 85%. The report names the moment that cost the most, so a low score can be acted on (proposed).

### Belt test mode

Students pass or fail based on class quality. A pass promotes the student to the next belt and raises their skill cap (proposed). A fail leaves rank unchanged and costs morale at the start of the next class (proposed).

## Meta and progression

- **Dojang growth:** more students, more Kyosanim and harder belt levels over time.
- **Staff:** new Kyosanim bring different personalities, so a growing dojang offers better matches between instructors and students (proposed).
- **Commands:** new command types unlock.
- **Tournament mode:** named in the concept; its format is not designed. The Competitor's focus is preparing students for it.

Proposed order:

| Stage | Room | Introduces |
| --- | --- | --- |
| 1 | One row, white belts, the Encouraging One | Giving orders, line-up, bowing, warm-up, timing windows |
| 2 | Two rows, white and yellow, the Encouraging One | Patterns, drift, stretching, Teacher's Pet, Little Kids |
| 3 | Mixed up to green; the Strict One joins | Bag rotations, group assignment, Class Clown, discipline and overrides |
| 4 | Mixed up to blue; the By-the-Book One joins | Sparring pairs, first belt test, Awkward One, special recognition |
| 5 | Full room up to red; the Competitor joins | Shining Star, tournament mode |

## Visual design

- Top-down view of the dojang floor.
- Students stand in rows, the traditional dojang formation.
- Each student sprite has a belt-colored outline.
- Each Kyosanim stands with their group; the Head Sabum stands at the front of the room (proposed).
- Kicks, stances and patterns are animated, and visibly in or out of sync.

Proposed details:

- Sync is shown by offsetting each student's animation start, so a drifting class reads as a ripple across the rows.
- Belt color is paired with a second cue, such as a belt mark or label on tap, so rank does not depend on color vision. White outlines also need contrast against the floor.
- Head Sabum and Kyosanim have black belts and distinct silhouettes, so they read apart from students and from each other.
- Personality shows in posture and idle behavior, not a label:
  - Students: the Teacher's Pet snaps to attention, the Class Clown turns to neighbors, the Shining Star moves crisply and looks bored when unchallenged, the Little Kids are smaller sprites that wander, and the Awkward One moves a beat off and looks around to check.
  - Kyosanim: the Strict One stands with arms folded, the Encouraging One crouches beside students, the By-the-Book One carries a clipboard, and the Competitor paces.
- When the Head Sabum addresses a student directly, they step onto the floor and the room turns to look, so the exception feels like one.
- Higher ranks hold cleaner poses; lower ranks get wobble frames.

Minimum animation set (proposed): idle, attention, bow, jog, jumping jack, stretch, stance, punch, front kick, back kick, spar, fidget, clown around, push-up, horse stance hold, sit out, stumble, wander, celebrate; for Kyosanim, a personality idle, call a command and signal an intended response; for the Head Sabum, step forward and address a student.

## Technical design

- Platform: iOS
- Engine: Swift and SpriteKit

Proposed structure:

| Part | Responsibility |
| --- | --- |
| Class simulation | Phases, timing windows, Kyosanim groups and their autonomous decisions, student state, archetypes, discipline, scoring. Plain Swift with no SpriteKit dependency, so rules can be unit tested |
| Floor scene | SpriteKit scene that draws simulation state and plays animations |
| Command palette | Sends the player's orders to the simulation; holds no rules |
| Content data | Commands, punishments, Kyosanim personalities, archetypes, belts and stages as data files, so tuning needs no code change |
| Save data | Student and Kyosanim rosters, ranks, personalities, archetypes, unlocks and star ratings, stored on device |

## Constraints

- iOS only, in Swift and SpriteKit.
- All input is by tap.
- The player works through the Kyosanim by default. Direct address to a student is limited to override, escalation and special recognition.

## Scope

- In: the six class phases, the Head Sabum and Kyosanim hierarchy, the four Kyosanim personalities, direct address, student ranks and morale, the five student archetypes, the discipline system, the command palette with timing windows, the end-of-class report, star ratings, belt tests, dojang growth, command unlocks, tournament mode.
- Out (proposed): multiplayer, direct control of a fighter, other platforms, other martial arts.

### First playable (proposed)

One Kyosanim with one row of white belts, three phases (warm-up, patterns, bow-out), placeholder sprites, timing windows, and a one-screen report. It answers one question: is reading the room and choosing the moment fun without progression around it? Multiple Kyosanim, personalities, discipline and archetypes come after that answer.

## Open questions

1. Are "Attention" and "Charyut!" one command or two?
2. Does the player build the phase sequence before class, or choose each phase live?
3. How long is a class in real time?
4. Does the belt ladder follow a particular school's colors?
5. What is tournament mode: the player's students competing, or a scored demonstration?
6. Is the repository private or public?
7. How often can the Head Sabum address students directly before it stops being an exception: a soft cost, as proposed, or a hard limit per class?
8. Can a dojang have two Kyosanim with the same personality, and do personalities change over time?

## Code

No repository yet. It will be created at `mknepprath/dojang-sabum`; private or public is undecided.

## Status

Concept defined 2026-12-15 by Michael Knepprath; the instructor hierarchy, Kyosanim autonomy and personalities, discipline system and five student archetypes were set the same day. No code written yet. Nothing in this document has been prototyped or playtested.
