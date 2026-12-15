---
kind: observation
title: Bishop approval and outbox delivery paths, measured
date: 2026-12-15
source: queries against ~/.bishop/observability.db, 2026-12-15
projects: [bishop]
---

# Bishop approval and outbox delivery paths, measured

Queries run against `~/.bishop/observability.db` and the `bishop` and
`BishopCockpit` working copies on 2026-12-15, while assessing whether to move
Bishop's interface to Slack.

## How proposals were resolved

`select timestamp, substr(message,1,100) from events where type='proposal_approved'`

```
2026-12-09 14:42:30|#44 merge-dependabot-prs via ios-app: Major version bump: octokit 4→5 …
2026-11-27 04:02:06|#43 ad-hoc via conversation (already carried out)
2026-11-17 19:46:05|#42 merge-dependabot-prs via ios-app: @types/node 22 → 26 …
2026-10-14 16:32:20|#26 merge-dependabot-prs via ios-app: tiny-mystery-club: 4 Dependabot PRs …
2026-09-11 16:06:57|#25 merge-dependabot-prs via ios-app: 2 Dependabot PRs need attention …
2026-09-08 13:02:04|#21 merge-dependabot-prs via ios-app: cypress 15 → 16 …
2026-09-07 13:38:26|#20 merge-dependabot-prs via ios-app: Cypress 15→16 major bump …
2026-09-02 21:07:17|#19 merge-dependabot-prs via ios-app: @octokit/types 17 → 18 …
2026-08-24 16:27:09|#18 document-capture via ios-app: Owen school forms need parent signature …
2026-08-13 13:56:33|#14 merge-dependabot-prs via api: eslint-plugin-cypress 6→7 …
2026-08-12 16:35:53|#9 approval-test: Append today's date to maintenance log
2026-08-12 16:17:33|#7 proposal-e2e: Append E2E-OK to proposal-e2e.txt
2026-08-12 15:50:49|#4 proposal-smoke-test: SMOKE-TEST-MARKER
2026-08-12 15:47:20|#3 proposal-smoke-test: SMOKE-TEST-MARKER
```

Eight of the ten non-test approvals are tagged `via ios-app`, one `via api`, one
`via conversation`. None is tagged `via telegram-button`.

`bishop/bot.js:322-331` registers the inline-button handler and passes
`"telegram-button"` as the `via` value:

```js
bot.action(/^prop:(approve|reject):(\d+)$/, async (ctx) => {
  …
  await resolveAndReport(ctx, id, action, null, "telegram-button");
```

`bishop/dashboard.js:421` records the comment "Client declares its channel
(ios-notification, ios-app, …) so the audit trail shows where a decision came
from, not just that it happened."

## Proposal outcomes

`select count(*), status from proposals group by status`

```
approved  10
expired   19
rejected   3
```

Every row carries a non-null `telegram_message_id` (10/10, 19/19, 3/3).

## Outbox dispositions

`select disposition, count(*) from outbox group by disposition`

```
(null)     1
drop     128
push      23
task      26
```

## iOS app and its push stack

`select id, environment, registered_at, last_seen from device_tokens`

```
1|sandbox|2026-08-12 14:15:08|2026-12-09 15:00:47
```

`bishop/observability.js:124-125` notes the environment "is learned from APNs
rather than configured." `bishop/apns.js` is 194 lines and declares
`BUNDLE_ID = "com.mknepprath.bishop-cockpit"`, requiring Keychain secrets
`apns-key-id`, `apns-team-id` and `apns-key-p8`.

`BishopCockpit`: 12 Swift files, 1223 lines, 2 commits (`1f3c656` initial,
`954e5cf` "Surface real approval errors instead of swallowing them").

## Slack has never appeared in the bishop repository

```
$ git grep -i slack $(git rev-list --all)
$ git log --all -S"slack" -i --oneline
```

Both produced no output. Telegram is present in the repository's first commit,
`5b7e85a` (2026-05-26 21:29), itself titled "Restructure Bishop as a
declarative, CLI-managed agent".

Telegram references by file: `scheduler.js` 24, `index.js` 20, `bot.js` 20
(528 lines total), `tools/proposals.js` 7, `tools/outbox.js` 6,
`observability.js` 5, plus a `proposals.telegram_message_id` column
(`observability.js:143`).

## Conversation session handling

`bishop/bot.js:38-40`:

```js
let session = [];
const SESSION_TTL = 60 * 60 * 1000; // Reset after 1 hour of inactivity
```

`bot.js` calls `runAgent` at lines 157, 208 and 394. `grep -c semaphore bot.js`
returns 0. The only concurrency bound in the repository is
`const jobSemaphore = createSemaphore(2)` at `scheduler.js:106`, acquired at
`scheduler.js:595` for scheduled job runs.

## Matrix bridge support for interactive components

[mautrix/slack PR #172](https://github.com/mautrix/slack/pull/172) is an open
pull request to render Slack action-block buttons as text; link buttons become
links and click-only buttons get a line telling the reader to click in the Slack
app. Whether it has merged or shipped was not established. Equivalent
mautrix-telegram behaviour for inline keyboards was searched for and not found.
