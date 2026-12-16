---
kind: project
title: Dojo Sensei
status: idea
owner: Michael Knepprath
date: 2026-12-15
---

# Dojo Sensei

A top-down iOS pixel game, built with Swift and SpriteKit. The player is a black belt instructor running a taekwondo class: issuing commands to lower-belt students and managing the flow of a full session.

This is the game design document. The concept is the owner's, defined 2026-12-15. Anything marked **(proposed)** was added while drafting this document to make the concept concrete; it is a starting point, not a decision. All numbers are proposed and untested.

## Problem

No evidence recorded yet. This project starts from a game idea, not an observed need; whether the core loop is fun is the first thing to test.

## Goal

The player can run a class from line-up to bow-out on an iPhone, see students respond to each command, and finish with a report whose result follows from how the class was run.

## Design pillars (proposed)

1. **The player teaches; the students perform.** Input is always a command, never direct control of a student.
2. **The floor is the feedback.** Sync, readiness and morale are visible in the sprites before they appear in a meter.
3. **Timing is judgment, not reflex.** The skill is reading when the room is ready.

## Core loop

### Within a class

1. Read the room: who is ready, who is drifting, how much time is left.
2. Choose a command from the palette.
3. Students respond according to rank, morale and the clarity of the command.
4. Timing and execution quality change the class score and student morale.
5. Repeat, moving through the phases, until bow-out.

### Class phases

The instructor sequences the phases.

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

## Student system

### Ranks

Belts run from white to red, all below the instructor's black belt. Each rank has a skill cap: the best execution a student can reach, however well the class is run.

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
| Skill | Persistent | Grows toward the cap through good classes |
| Morale | Per class | Low morale causes drift |
| Readiness | Per command | Whether the student can act on the next command |
| Sync offset | Per command | Delay between the group's beat and the student's animation |

### Drift

Students fall out of sync when morale drops or commands are unclear.

A command is unclear (proposed) when it is issued before students finish the last one, when it skips a required setup command, or when it is above a student's rank. Drift recovers through a reset such as "Attention", at the cost of class time (proposed).

### Mixed-belt rooms

Mixed rooms require differentiated instruction: one command rarely suits everyone.

Proposed mechanic: the player selects a row or belt group before issuing a command, so red belts can run a pattern while white belts drill stances. Each extra group divides the player's attention, and an unattended group drifts.

## Command system

Commands are issued from a tap-to-select palette.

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

Issuing the next command too early or too late hurts class flow. Each command opens a window once students have carried it out.

| Timing | Result (proposed) |
| --- | --- |
| Early | Unready students miss the command and drift; discipline drops |
| In window | Full execution quality; small morale gain |
| Late | Students fidget; morale and time management drop |

Some commands wait on the whole room: all students must be ready first. Issuing one early does not start it (proposed); it counts as an unclear command.

### Palette behavior (proposed)

- Show only commands valid in the current phase, plus "Attention".
- Keep the palette in the lower third of the screen, within thumb reach and clear of the floor.
- Show readiness on the students, not as a countdown on the button.

## Scoring

### End-of-class report

| Measure | Inputs (proposed) |
| --- | --- |
| Student improvement | Skill gained, relative to each student's cap |
| Class discipline | Commands issued in window, time spent in sync |
| Time management | Phases completed, idle time, finishing on schedule |

Each class earns 1 to 3 stars. Proposed thresholds on the average of the three measures: one star for completing the class, two at 60%, three at 85%. The report names the moment that cost the most, so a low score can be acted on (proposed).

### Belt test mode

Students pass or fail based on class quality. A pass promotes the student to the next belt and raises their skill cap (proposed). A fail leaves rank unchanged and costs morale at the start of the next class (proposed).

## Meta and progression

- **Dojo growth:** more students and harder belt levels over time.
- **Commands:** new command types unlock.
- **Tournament mode:** named in the concept; its format is not designed.

Proposed order:

| Stage | Room | Introduces |
| --- | --- | --- |
| 1 | One row, white belts | Line-up, bowing, warm-up, timing windows |
| 2 | Two rows, white and yellow | Patterns, drift, stretching |
| 3 | Mixed up to green | Bag rotations, group selection |
| 4 | Mixed up to blue | Sparring pairs, first belt test |
| 5 | Full room up to red | Tournament mode |

## Visual design

- Top-down view of the dojo floor.
- Students stand in rows, the traditional dojo formation.
- Each student sprite has a belt-colored outline.
- Kicks, stances and patterns are animated, and visibly in or out of sync.

Proposed details:

- Sync is shown by offsetting each student's animation start, so a drifting class reads as a ripple across the rows.
- Belt color is paired with a second cue, such as a belt mark or label on tap, so rank does not depend on color vision. White outlines also need contrast against the floor.
- Higher ranks hold cleaner poses; lower ranks get wobble frames.

Minimum animation set (proposed): idle, attention, bow, jog, jumping jack, stretch, stance, punch, front kick, back kick, spar, fidget.

## Technical design

- Platform: iOS
- Engine: Swift and SpriteKit

Proposed structure:

| Part | Responsibility |
| --- | --- |
| Class simulation | Phases, timing windows, student state, scoring. Plain Swift with no SpriteKit dependency, so rules can be unit tested |
| Floor scene | SpriteKit scene that draws simulation state and plays animations |
| Command palette | Sends commands to the simulation; holds no rules |
| Content data | Commands, belts and stages as data files, so tuning needs no code change |
| Save data | Roster, ranks, unlocks and star ratings, stored on device |

## Constraints

- iOS only, in Swift and SpriteKit.
- All input is by tap.

## Scope

- In: the six class phases, student ranks and morale, the command palette with timing windows, the end-of-class report, star ratings, belt tests, dojo growth, command unlocks, tournament mode.
- Out (proposed): multiplayer, direct control of a fighter, other platforms, other martial arts.

### First playable (proposed)

One row of white belts, three phases (warm-up, patterns, bow-out), placeholder sprites, timing windows, and a one-screen report. It answers one question: is reading the room and choosing the moment fun without progression around it?

## Open questions

1. Should the title keep "Dojo Sensei"? Both words are Japanese, while taekwondo is Korean; the equivalents are dojang and sabum (recalled, not checked).
2. Are "Attention" and "Charyut!" one command or two?
3. Does the player build the phase sequence before class, or choose each phase live?
4. How long is a class in real time?
5. Does the belt ladder follow a particular school's colors?
6. What is tournament mode: the player's students competing, or a scored demonstration?
7. Is the repository private or public?

## Code

No repository yet. It will be created at `mknepprath/dojo-sensei`; private or public is undecided.

## Status

Concept defined 2026-12-15 by Michael Knepprath. No code written yet. Nothing in this document has been prototyped or playtested.
