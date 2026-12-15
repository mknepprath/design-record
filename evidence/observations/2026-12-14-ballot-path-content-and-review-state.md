---
kind: observation
title: Ballot Path content and review state
date: 2026-12-14
source: Python counts over the app's bundled JSON files and content folder in the private ballot-path repo at commit da07a13, 2026-12-14
projects: [outcome-voter-guide]
---

# Ballot Path content and review state

Measured once, on 2026-12-14, by loading each bundled JSON file and counting its entries.

| File | Measured |
| --- | --- |
| Curated content (`seed.json`) | 16 outcomes (6 with a shared aim, 3 judged by research only), 13 proposals, 21 evidence items, 4 mechanisms, 10 roll calls, 1,050 member records |
| Curated proposal effects | 19: 13 with basis "design", 3 "evidence", 3 "aim" |
| Federal bills (`bills.json`, built 2026-12-14 13:30 UTC) | 140 bills, 18 roll calls, 551 member records; summaries from the Congressional Research Service for 107, official title only for 33 |
| Federal bill effects | 63: 62 with basis "draft" (written by a local model), 1 "design" |
| State bills (`state_bills.json`, built 2026-12-14 11:06 UTC) | 23 bills across 5 states, 8 roll calls, 295 member records |
| Claims awaiting review (`docs/REVIEW.md`) | 108 |
| Claims marked reviewed (`content/reviewed.json`) | 0: the file does not exist |

All 4 mechanisms concern crime. The app has one TestFlight user, the owner; no other testers have been added.

## Correction, 2026-12-14, later

The 108 above is wrong. It came from `grep -c` over `docs/REVIEW.md` counting both heading lines and checklist lines. The sheet's own generator, `tools/review_sheet.py`, reported 96 claims at commit da07a13 and 102 at commit b06f2cf after six claims were added.

Also not recorded above: drafted effects do not count toward a bill's fit until the user confirms them in the app (`countedEffects` in `BallotPath/Store.swift`). Unconfirmed drafts leave a bill unassessed rather than labeled.

