---
kind: adr
number: 0017
title: Move Bishop's operator interface to a dedicated Slack workspace
status: accepted
owner: Michael Knepprath
date: 2026-12-15
projects: [bishop]
evidence:
  - evidence/feedback/2026-12-15-owner-wants-bishop-moved-into-a-dedicated-slack-workspace.md
  - evidence/observations/2026-12-15-bishop-approval-and-outbox-delivery-paths-measured.md
---

# ADR 0017: Move Bishop's operator interface to a dedicated Slack workspace

## Context

Bishop has one operator-facing channel, a Telegram DM, and one read state. Every
job report, watchdog alert, proposal and conversation competes for the same
interrupt. Three mechanisms exist only to manage that scarcity: an agent
(`signal-triage`) deciding per item whether to interrupt, a code-level
`FLOOR_KINDS` set protecting against that agent being wrong, and a
`stalePendingOutbox` heartbeat check protecting against it stopping.

The scarcity shows in the numbers ([measurements](../evidence/observations/2026-12-15-bishop-approval-and-outbox-delivery-paths-measured.md)):

- 128 of 178 outbox items were dropped, meaning recorded and shown to nobody.
  They are readable only in a local web dashboard.
- 19 of 32 proposals expired unanswered, against 10 approved and 3 rejected.
- Every non-test approval arrived through the companion iOS app or the HTTP API.
  The Telegram inline buttons, the channel the project's own notes call
  reliable, have never been used once.

The iOS app that carries every real approval needs inbound reachability over
Tailscale, so an approval tapped off the tailnet fails with no retry. Its one
registered device token is a sandbox token from a debug build.

The owner already runs a Slack workspace alone for project management and GitHub
notifications, and reads both Slack and Telegram through Beeper. He states that
a button in a place he already opens would get pressed where a dedicated app
does not ([feedback](../evidence/feedback/2026-12-15-owner-wants-bishop-moved-into-a-dedicated-slack-workspace.md)).

## Decision

Bishop's operator interface moves to `lilt.slack.com`, a Slack workspace the
owner uses alone.

- **Monitoring is universal; routing governs only what Bishop emits.** Bishop
  listens in every channel and thread it is in. Channels organise its output.
- **Whether something interrupts becomes a per-channel Slack notification
  setting**, owned by the operator, not a judgment Bishop makes. `signal-triage`
  keeps only two decisions: which channel, and whether to create a Todoist task.
- **`FLOOR_KINDS` is retained**, narrowed to mean "post this even if no triage
  pass runs".
- **Approvals work as Block Kit buttons and as plain text**, because interactive
  components do not survive a Matrix bridge, so Beeper must remain a usable
  fallback, and because a single interactive path has already been dead for
  months unnoticed.
- **Interactions arrive over Socket Mode**, removing the inbound-reachability
  requirement that makes the current iOS approval path fail off the tailnet.
- **Reactions are the disposal action.** An acknowledgement resolves the outbox
  row, so a channel does not become another unread inbox.
- **Telegram is retained for `FLOOR_KINDS` alone**, so "Bishop is broken" has a
  path that does not depend on Slack.
- **Bishop may create a channel; it may not archive, rename or delete one.**
  Slack grants all of those under one scope, `channels:manage`, and offers no
  create-only scope, so the boundary is placed in which tools exist rather
  than in the manifest. This follows the same pattern as Photos having no
  delete tool and Todoist having no update tool, and is asserted by a test
  rather than by a comment. Creation is not put behind `propose_action`: a
  channel in a single-member workspace is visible immediately and undone in
  two clicks, and adding low-stakes items to a queue where 19 of 32 proposals
  already expire would make that queue worse at its job.

The companion iOS app, `apns.js`, the `device_tokens` table and three APNs
Keychain secrets are retired only after an approval has demonstrably landed
through Slack.

## Options considered

| Option | For | Against |
| --- | --- | --- |
| Keep Telegram only | No migration; already working for conversation | One read state for every signal; the mechanisms compensating for that are the project's largest source of complexity; 128 dropped items stay invisible |
| Keep the iOS app as the approval surface | Already carries every real approval; native UI for jobs and proposals | Needs inbound reachability over Tailscale, so approvals fail off the tailnet; 1223 lines plus 194 lines of APNs code for one user; a separate app to open |
| Move to Slack (chosen) | Channels give a visible-but-not-interrupting tier that nothing in Bishop can express; threads replace a single global session with a 1-hour TTL; buttons sit where the operator already is; GitHub notifications are already there; retires roughly 1400 lines and three secrets | Concentrates every interface in one vendor; interactive components do not bridge to Beeper; ~100 Telegram references to generalise |
| Build a channel tier inside Telegram | No new vendor | Telegram has no equivalent of a channel with its own read state for a bot DM |

## Consequences

- Slack being unavailable means no reports, no approvals and no triggers.
  Retaining Telegram for `FLOOR_KINDS` preserves one path for Bishop reporting
  its own failure.
- Listening workspace-wide means Bishop sees other bots' messages, including the
  GitHub app's. Filtering its own and other bots' messages has to be an
  invariant in code, or GitHub notifications will start agent runs.
- Responding anywhere the operator posts cannot mean an inference per message.
  A code-level gate is required before any model-based classification.
- The conversation path is currently unbounded: `bot.js` calls `runAgent` at
  three sites and touches no semaphore, and the only bound in the repository is
  `createSemaphore(2)` guarding scheduled runs. Widening the surface from one
  DM to a workspace requires bounding it.
- Thread-keyed sessions remove the 1-hour TTL and the collision between
  concurrent conversations.
- Granting `channels:manage` means the installed app holds archive and rename
  permission that no tool uses. A future tool could reach it, so the absence
  test is the control, and removing that test is the thing to catch in review.
- Reports route by subject to the project channel they concern; proposals and
  Bishop's own failures go to one channel, so a pending decision queue is not
  spread across fifteen places.
- `proposal-approval-flow.md` in the project's memory asserts the opposite of
  what the record shows about which approval channel is reliable, and needs
  correcting independently of this decision.

## As built, 2026-12-15

Carried out the same day it was proposed, in `mknepprath/bishop`.

- Slack app installed in `lilt.slack.com` over Socket Mode, on Node's own
  WebSocket rather than a framework, so the project's dependency count is
  unchanged at five.
- Channels: `#bishop-hq` for proposals and Bishop's own failures, `#bishop-log`
  for reports with no project, project channels by subject. Not `#bishop`:
  Slack shares a namespace between @handles and #channels and the bot's handle
  took the name.
- Reports are routed by a subject matched against a closed vocabulary, and only
  when exactly one destination matches; ambiguity falls back to `#bishop-log`.
- Decisions are made by reacting to the message. Buttons exist but reactions
  are the primary path, because they survive the Matrix bridge the operator
  reads Slack through, and because the operator said plainly they would never
  type a command. A reaction on a report acknowledges it, which is what keeps a
  channel from becoming another unread inbox.
- Telegram is narrowed to `FLOOR_KINDS`. This was held until the heartbeat
  could detect a stalled Slack path (`staleUnpostedOutbox`) and report it over
  Telegram, so that a broken Slack is distinguishable from a quiet week.
- Channel creation is a tool; archive, rename and delete are not, though the
  granted scope permits them. Asserted by test, not by comment.

Not done: the iOS app, `apns.js`, the `device_tokens` table and the three APNs
Keychain secrets are still in place. Their removal is gated on an approval
landing through Slack, and no proposal has been raised since the adapter went
live.
