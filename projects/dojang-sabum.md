---
kind: project
title: Dojang Sabum
status: idea
owner: Michael Knepprath
date: 2026-12-15
---

# Dojang Sabum

A top-down iOS pixel game, built with Swift and SpriteKit. The player is the Head Sabum, the head black belt of a taekwondo dojang, running a class through black belt assistants called Kyosanim. The Head Sabum gives orders to the Kyosanim; each Kyosanim teaches and disciplines a group of lower-belt students.

This is the game design document. The concept is the owner's, defined 2026-12-15, with the instructor hierarchy, discipline system and student archetypes added the same day. Anything marked **(proposed)** was added while drafting this document to make the concept concrete; it is a starting point, not a decision. All numbers are proposed and untested.

## Problem

No evidence recorded yet. This project starts from a game idea, not an observed need; whether the core loop is fun is the first thing to test.

## Goal

The player can run a class from line-up to bow-out on an iPhone, see each group respond to the orders given to its Kyosanim, and finish with a report whose result follows from how the class was run.

## Design pillars (proposed)

1. **The Head Sabum orders; the Kyosanim teach; the students perform.** Input is always an order to a Kyosanim, never a command to, or direct control of, a student.
2. **The floor is the feedback.** Sync, readiness and morale are visible in the sprites before they appear in a meter.
3. **Timing is judgment, not reflex.** The skill is reading when the room is ready.

## Core loop

### Within a class

1. Read the room: who is ready, who is drifting, how much time is left.
2. Choose a Kyosanim, or all of them, and an order from the palette.
3. The Kyosanim calls the command, and their group responds according to rank, morale, archetype and the clarity of the command.
4. Timing and execution quality change the class score and student morale.
5. Deal with mistakes and misbehavior through the group's Kyosanim.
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
| Head Sabum | The player; one per dojang | Orders | Kyosanim |
| Kyosanim | Black belt assistants, several per dojang | Commands, corrections, punishments | Their assigned group |
| Students | White to red belts | Nothing | Nobody |

In this document an *order* goes from the Head Sabum to a Kyosanim, and a *command* goes from a Kyosanim to students. Sabum is the Korean term for a master instructor and kyosanim for an instructor ranked below one (recalled, not checked).

Rules:

- Each Kyosanim is assigned a group of students to teach.
- The player never addresses a student directly. Anything meant for one student goes through that student's Kyosanim.

Proposed details:

- The player assigns groups before class and can move a student to another Kyosanim during it, at the cost of class time.
- A Kyosanim calls an order as a command immediately, so timing stays the player's judgment.
- A Kyosanim whose group is left without a new order keeps the last drill going. The group's morale falls the longer that lasts.
- A larger group is harder to hold: drift and misbehavior spread further before the Kyosanim contains them.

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
| Morale | Per class | Low morale causes drift |
| Readiness | Per command | Whether the student can act on the next command |
| Sync offset | Per command | Delay between the group's beat and the student's animation |

### Archetypes

Some students have a named personality type. Archetype is separate from rank, so either type can wear any belt below black (proposed).

| Archetype | Behavior | Effect on the group |
| --- | --- | --- |
| Teacher's Pet | Does everything correctly, eager to please, always first to respond | Steady; needs little attention |
| Class Clown | Consistently does things wrong and distracts other students | Undermines class morale if not managed; a positive force if disciplined or redirected well |

Proposed mechanics:

- **Teacher's Pet:** always performs at the skill cap for their rank and does not drift. "Correctly" means the best that belt can do, so a white belt Teacher's Pet is still a white belt. Being ready first makes them a false cue: the player who orders on their readiness orders too early for everyone else.
- **Class Clown, unmanaged:** misses commands on purpose, pulls neighboring students out of sync, and drains class morale until someone steps in.
- **Class Clown, managed:** each well-judged punishment or redirection moves them toward a turned state that persists between classes. A turned Class Clown performs normally and raises the morale of nearby students. Ignoring or over-punishing them moves them back.
- **Placement:** placing a Class Clown beside a Teacher's Pet limits the spread of distraction, since the Teacher's Pet does not drift.

Students without an archetype follow rank and morale alone.

### Drift

Students fall out of sync when morale drops or commands are unclear.

A command is unclear (proposed) when it is issued before students finish the last one, when it skips a required setup command, or when it is above a student's rank. Drift recovers through a reset such as "Attention", at the cost of class time (proposed).

### Mixed-belt rooms

Mixed rooms require differentiated instruction: one command rarely suits everyone.

Each group has its own Kyosanim, so groups can do different work at once. Proposed mechanic: the player selects a Kyosanim before giving an order, so red belts can run a pattern while white belts drill stances. Each extra group divides the player's attention, and a group left without orders drifts.

## Discipline system

Kyosanim can punish students who perform moves incorrectly or misbehave. The player's part is to judge whether a student needs punishing, and how, then order it through the Kyosanim (proposed).

| Response | Fits (proposed) | Cost and effect (proposed) |
| --- | --- | --- |
| Push-ups | Misbehavior, talking, distracting others | Quick; stops the behavior, small morale loss for the student |
| Hold a horse stance | Sloppy or careless technique | Longer; small skill gain, tires the student if held too long |
| Sit out a rotation | Repeated misbehavior | Removes the distraction; the student gains nothing from that rotation |
| Redirect: count the cadence, hold a bag, lead a warm-up | A Class Clown seeking attention | No morale loss; fails if the group is already drifting |

Proposed flow:

1. A Kyosanim signals a problem in their group, shown on the floor above the student.
2. The player selects that Kyosanim and orders a response, or lets it go.
3. The Kyosanim carries it out while the rest of the group continues.

Proposed judgment rules:

- **Fair:** the response fits the cause. The behavior stops and group discipline rises.
- **Unfair:** punishing a mistake caused by an unclear command, or by a move above the student's rank, costs morale across the group. The fault was the order.
- **Excessive:** repeated punishment of one student loses effect and lowers their morale.
- **Ignored:** misbehavior left alone spreads to neighboring students.

## Command system

The player gives orders from a tap-to-select palette: first the Kyosanim, or all of them, then the order. The Kyosanim calls it to their group as a command. Discipline responses use the same palette (proposed).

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
- Show discipline responses only when that Kyosanim has signaled a problem.
- Keep the palette in the lower third of the screen, within thumb reach and clear of the floor.
- Show readiness on the students, not as a countdown on the button.

## Scoring

### End-of-class report

| Measure | Inputs (proposed) |
| --- | --- |
| Student improvement | Skill gained, relative to each student's cap |
| Class discipline | Commands issued in window, time spent in sync, misbehavior handled fairly |
| Time management | Phases completed, idle time, finishing on schedule |

Each class earns 1 to 3 stars. Proposed thresholds on the average of the three measures: one star for completing the class, two at 60%, three at 85%. The report names the moment that cost the most, so a low score can be acted on (proposed).

### Belt test mode

Students pass or fail based on class quality. A pass promotes the student to the next belt and raises their skill cap (proposed). A fail leaves rank unchanged and costs morale at the start of the next class (proposed).

## Meta and progression

- **Dojang growth:** more students, more Kyosanim and harder belt levels over time.
- **Commands:** new command types unlock.
- **Tournament mode:** named in the concept; its format is not designed.

Proposed order:

| Stage | Room | Introduces |
| --- | --- | --- |
| 1 | One row, white belts, one Kyosanim | Giving orders, line-up, bowing, warm-up, timing windows |
| 2 | Two rows, white and yellow, one Kyosanim | Patterns, drift, stretching, Teacher's Pet |
| 3 | Mixed up to green, two Kyosanim | Bag rotations, group assignment, Class Clown, discipline |
| 4 | Mixed up to blue | Sparring pairs, first belt test |
| 5 | Full room up to red | Tournament mode |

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
- Archetypes show in idle behavior, not a label: the Teacher's Pet snaps to attention, the Class Clown turns to neighbors.
- Higher ranks hold cleaner poses; lower ranks get wobble frames.

Minimum animation set (proposed): idle, attention, bow, jog, jumping jack, stretch, stance, punch, front kick, back kick, spar, fidget, clown around, push-up, horse stance hold, sit out; for Kyosanim, call a command and signal a problem.

## Technical design

- Platform: iOS
- Engine: Swift and SpriteKit

Proposed structure:

| Part | Responsibility |
| --- | --- |
| Class simulation | Phases, timing windows, Kyosanim groups, student state, archetypes, discipline, scoring. Plain Swift with no SpriteKit dependency, so rules can be unit tested |
| Floor scene | SpriteKit scene that draws simulation state and plays animations |
| Command palette | Sends the player's orders to the simulation; holds no rules |
| Content data | Commands, punishments, archetypes, belts and stages as data files, so tuning needs no code change |
| Save data | Student and Kyosanim rosters, ranks, archetypes, unlocks and star ratings, stored on device |

## Constraints

- iOS only, in Swift and SpriteKit.
- All input is by tap.
- The player orders Kyosanim only, never students.

## Scope

- In: the six class phases, the Head Sabum and Kyosanim hierarchy, student ranks and morale, student archetypes, the discipline system, the command palette with timing windows, the end-of-class report, star ratings, belt tests, dojang growth, command unlocks, tournament mode.
- Out (proposed): multiplayer, direct control of a fighter, other platforms, other martial arts.

### First playable (proposed)

One Kyosanim with one row of white belts, three phases (warm-up, patterns, bow-out), placeholder sprites, timing windows, and a one-screen report. It answers one question: is reading the room and choosing the moment fun without progression around it? Multiple Kyosanim, discipline and archetypes come after that answer.

## Open questions

1. Are "Attention" and "Charyut!" one command or two?
2. Does the player build the phase sequence before class, or choose each phase live?
3. How long is a class in real time?
4. Does the belt ladder follow a particular school's colors?
5. What is tournament mode: the player's students competing, or a scored demonstration?
6. Is the repository private or public?
7. Do Kyosanim ever punish on their own initiative, or only when the Head Sabum orders it?
8. Do Kyosanim differ from each other, such as strict or lenient, or in what they teach best?
9. Which other student archetypes are needed beyond Teacher's Pet and Class Clown?

## Code

No repository yet. It will be created at `mknepprath/dojang-sabum`; private or public is undecided.

## Status

Concept defined 2026-12-15 by Michael Knepprath; instructor hierarchy, discipline system and student archetypes added the same day. No code written yet. Nothing in this document has been prototyped or playtested.
