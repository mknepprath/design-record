---
kind: project
title: Outcome-first voter guide
status: active
owner: Michael Knepprath
date: 2026-12-13
---

# Outcome-first voter guide

An app that starts from the policy outcomes a voter cares about, not from a party or a list of issue stances. Onboarding asks which outcomes matter; the app then walks a path from each outcome to the evidence on what moves it, the real proposals that would, who backs and opposes them, and what is on the voter's own ballot, local races included ([owner's description](../evidence/feedback/2026-12-13-owner-describes-outcome-first-voter-app.md)).

## Problem

Voting is often driven by team loyalty, which the owner calls "sports mentality", more than by what policies do ([owner's description](../evidence/feedback/2026-12-13-owner-describes-outcome-first-voter-app.md)). Political scientists make a similar argument: Achen and Bartels (*Democracy for Realists*, 2016) and Mason (*Uncivil Agreement*, 2018) find that party choice follows group identity and positions follow party (recalled, not checked).

Existing tools ask for stances, not outcomes. Issue quizzes such as iSideWith match answers to candidates; sample-ballot tools such as Ballotpedia and BallotReady list who is running (recalled, not checked). Neither links a choice to evidence on what it does.

## Goal

A voter who picks outcomes gets, for each race on their ballot, what each candidate or measure would do to those outcomes, with every claim linked to its source.

## Model

Carried over from a working prototype, a private record kept for one person:

| Layer | Holds |
| --- | --- |
| Policy | A question, the outcomes that answer it, options, where evidence stops and values start, the strongest case against |
| Evidence | Research, data, primary documents (bill text, roll calls), commentary; append-only, sourced |
| Landscape | Real proposals (bills, laws, ballot measures, platform planks) and actors (parties, officials, organizations), each side backed by a sourced vote, sponsorship or statement |
| Decision | The user's own positions, stated or inferred, kept apart |

Build 1 computed agreement counts per party and official. The owner wanted levers instead: "I want x policy, here are the levers available to me" ([owner's feedback](../evidence/feedback/2026-12-13-owner-describes-outcome-first-voter-app.md)). From build 2 the app shows, for each proposal the user takes a side on, which of their officials can act, their recorded side, a concrete ask that depends on where the proposal stands (cosponsor an introduced bill, protect or repeal an enacted law, reverse an executive action through funding), and a call, contact form and script. Party alignment is not shown.

## Where it adds the most

A party label already predicts many federal votes. The 2022 DISCLOSE Act cloture vote split 49-49 exactly by party ([Senate roll call 346](https://www.senate.gov/legislative/LIS/roll_call_votes/vote1172/vote_117_2_00346.xml)), so for those races an outcome path may only confirm the team vote. It adds information where the label doesn't:

1. Primaries: candidates share a party. On the 2025 Laken Riley Act, 12 Democratic senators voted with every Republican ([Senate roll call 7](https://www.senate.gov/legislative/LIS/roll_call_votes/vote1191/vote_119_1_00007.xml)).
2. Local races, many formally nonpartisan or settled inside one party.
3. Factions that cut across party lines.

## Constraints

- **Local ballot data.** Ballots by address come from commercial providers (Ballotpedia, BallotReady, Democracy Works). Google's free Civic Information representatives lookup was shut down in 2025 (recalled, not checked). Local candidates rarely have voting records, so their sides rest on questionnaires and statements, weaker evidence.
- **Evidence doesn't scale on its own.** In the prototype each proposal took retrieval of primary sources. Coverage of every local race needs editors or automated sourcing with review.
- **Framing.** Which outcomes are offered, what they are called and what counts as the strongest case against have to read as fair to users who disagree. In the prototype, titles named after culture-war topics were found to carry one side's framing and were changed.
- **Outcomes don't settle values.** Two users who pick the same outcome can still disagree on the trade-off. The app shows effects on chosen outcomes; it does not tell users how to vote.
- **Privacy.** A user's positions and address are sensitive; stored per user, never shared.

## Strongest case against

Voter guides already reach people at ballot time, and few voters will walk an evidence path for dozens of races. Research on corrections finds people update specific beliefs but rarely their votes or their views of candidates (recalled, not checked). The app may serve mostly people who are already engaged. The prototype has one user, so it cannot show that outcome-first onboarding changes anyone's vote.

## Scope

- In: outcome picker onboarding; evidence paths per outcome; proposals and actors with sourced sides; ballot lookup by address; per-user positions and computed alignment.
- Out, for now: endorsements or recommendations; candidate scores; any user-generated evidence without review.

## Later

From the owner, 2026-12-13 ([owner's feedback](../evidence/feedback/2026-12-13-owner-describes-outcome-first-voter-app.md)):

- **Sectioning is framing.** Listing abortion beside health coverage instead of under health is itself a position. Done in build 3, with the owner's agreement: onboarding and the path are organized by outcome area (Health; Life and family; Safety and the border; What it costs; Getting around; Democracy), and an outcome can sit in more than one area (infant deaths is under Health and Life and family). Issue names appear only as "the wider question" inside an outcome.
- **The path is an overview.** Build 4, after the owner noted the path tab was only a list: one card per chosen outcome with three steps (what the evidence says, proposals decided, the next ask), and outcome editing behind an Edit button.
- **A social layer, offline.** Revised the same day: collection would be anonymous, so no online organizing. Social means a metric and a way to talk in person ([owner's feedback](../evidence/feedback/2026-12-13-owner-describes-outcome-first-voter-app.md)). Candidates: anonymous district-level counts (no accounts; stances stay on the device; only counts per district and proposal are sent, hidden below a minimum, with one count per device enforced by Apple's App Attest), and comparing takes face to face by scanning each other's QR code, phone to phone with no server, showing shared outcomes and proposals before any party label.
- **Dollars.** Each policy area as a share of federal spending (defense against health, for example), cost estimates on proposals, and a personal estimate of what a user pays in federal taxes and where it goes. Sources to check: OMB historical tables of outlays by function and CBO cost estimates (not yet retrieved). Caveats: deficit spending means taxes don't cover outlays, and payroll taxes are tied to Social Security and Medicare.

- **Self-maintaining data.** Built in build 7. A script finds current-Congress bills from GPO bill status, matching both the policy area and a subject tag to an outcome, and drops spending packages and housekeeping bills. It shows official CRS summaries, actions, cosponsors and passage votes, and features at most three per outcome. A hand-edited overrides file can hide or rewrite any bill. Apple's on-device model writes plain-language versions, labelled, with the official text beside them. A weekly job on the owner's Mac rebuilds, tests, and ships a TestFlight build only when bills changed. There is no server; a remote URL hook exists if one is added. First run: 154 bills, some still loosely matched (for example a changing-table bill under rail service).

- **Goals first, proposals sorted.** Build 9. The user sets a direction for each chosen outcome. Each proposal lists its effects on outcomes, labelled by design (what the text does), measured, or stated aim. Proposals whose effects all match the user's goals are treated as supported, and those that all oppose them as opposed. Only proposals that pull both ways are asked about, as tradeoffs. Effects on outcomes the user didn't pick show as "also". Found bills have no effects yet, so they are listed but not sorted; overrides can add effects.

- **State levers and drafted effects.** Build 10. Current state legislators for every state come from the Open States people dataset (public domain, no key) and are matched to the user's Census state districts, so state decisions get call and write levers. A hand-written Ohio rail proposal (the 3C+D line) carries its own ask. Found bills get effects drafted by a local model (Ollama on the owner's Mac) from the official summary only; each effect must quote the summary word for word or it is dropped. The first run drafted 70 effects on 66 bills with visible errors (a border-penalties bill marked as raising unauthorized entry), so drafts do not sort anything until the user confirms them on the bill's page. State bills and state votes are still missing; those need the Open States API key.

- **Asks only on pending decisions.** Build 11, after the owner questioned an ask to protect the 2021 infrastructure law from repeal when no repeal was moving. Settled laws, finished executive actions and bills that died in a past Congress get no ask; a settled law can name the pending bill that now decides the same thing (the 2021 law points to H.R. 8870, whose summary says the prior authorization expired September 30, 2026). Ohio state bills come from the Open States API with the owner's key, for Ohio only because of the free tier's limits.

- **Conformance gate.** Build 12. `docs/INVARIANTS.md` in the app repo lists rules the built data must meet, each tied to the incident that prompted it where there was one; `tools/conformance.py` checks them and the weekly job ships nothing when one fails. Its first run found two real defects: the featured-bill cap let seven bills through for one outcome, and vote records pointed at hidden bills. Also: state bills rotate through two extra states a week beside Ohio; settled laws list pending bills whose official summaries name them; draft reviews can be exported from the phone and merged into the build.

- **First unattended run.** The weekly job, started through launchd rather than a shell, fetched data, drafted 19 new effects with the local model, passed conformance and tests, committed and uploaded build 13 on 2026-12-13. It missed one generated project file in its commit; fixed. Hand-written claims (87) are now listed for review in the app repo's `docs/REVIEW.md`, sensitive outcomes first.

- **Tighter bill matching.** Build 14. Library of Congress subject tags put voter ID and D.C. statehood under campaign finance and Medicare benefit bills under health coverage. Those outcomes now also require a term in the bill's summary; found bills fell from 161 to 140 (coverage 47 to 17, donors' influence 12 to 4). The new conformance rule caught one more misfiled bill on its first run.

- **Shared aims, judged by research.** Build 15, after the owner pointed out that nobody picks "crime up", so a direction picker there implies an endorsement the evidence doesn't give. Outcomes nearly everyone wants moving one way (crime, infant and maternal deaths, medical debt, coverage, unintended pregnancy) no longer ask for a goal. For crime and deaths, a bill's stated aim doesn't count: bills are tagged by kind of measure (more police, longer sentences, pretrial detention, measures aimed at immigrants) and judged by published research on that kind of measure. The research cuts both ways: more officers cut homicides, while longer sentences, pretrial detention and immigrant-focused measures have not been shown to lower crime. Goal-first sorting stays for outcomes where people want opposite directions, such as rail service and the number of abortions.

- **Verdict labels, not a verdict heading.** Build 16. The crime card's third step was titled "What works" while every bill under it was marked "not shown to work", and the owner read the heading as vouching for them. The step is now "What's proposed", with bills grouped under labels that state the verdict: shown to help, shown to hurt, pulls both ways, not shown to work.
- **Details link fixed.** Build 17. "Details, votes and backers" did nothing from the Levers tab: that tab's navigation path held only proposal ids, so pushing a whole proposal failed silently. Found by the owner on the Ohio rail proposal; it affected every lever page opened from that tab. A goals section headed "Against your goals" also showed matches in green; it is now "How it fits your goals". No automated test covers navigation yet.
- **No text swapped mid-read.** Build 18. The on-device plain-language rewrite replaced the official summary a second or two after a page opened, while the owner was reading it. A rewrite now shows only if it was ready when the page opened; one that finishes later is offered as a button. Rewrites for proposals on the user's path are made in the background ahead of time. Not checked on a device: the simulator has no Apple Intelligence.
- **Ordered by what can be acted on.** Build 19. Lists had followed file order, so a settled law could sit above a bill heading for a vote. Proposals now sort by: pending with a lever not yet used; closeness to a vote (passed a chamber, then reported, then introduced); how many of the user's members are not yet on their side; most recent action. Settled laws sit in their own section on the Levers tab. Outcome cards with a step to take come first, and state legislators are ranked like members of Congress.
- **No direction question without a choice.** Build 21. The "Which way?" onboarding step listed outcomes with a shared aim (crime, infant and maternal deaths, coverage) that have no Up/Down picker, so the screen asked a question it gave no way to answer. The step is now skipped when every chosen outcome has a shared aim. Otherwise the pickers come first and the shared ones sit under "Already set, nothing to choose". Build numbers are assigned at export, so the number on TestFlight can run ahead of the one in the project file.

- **Coverage judged by research too.** Build 22, after the assessment above. Two measure types with peer-reviewed sources read in their PubMed or NBER abstracts on 2026-12-14: expanding Medicaid raises coverage (Courtemanche et al. 2017; Miller, Johnson and Wherry 2021), and Medicaid work requirements lower it without raising employment (Sommers et al. 2019 and 2020, Arkansas). Bills inherit them by matching terms; a first term list matched a bill that cuts funding for the expansion population, so the terms were narrowed until only the COVER Now Act (H.R. 608) matched. A research finding that repeats an effect a proposal already lists no longer shows twice. A third type, the enhanced ACA premium tax credits, was left out: the CBO letter it would rest on refused automated requests, so its figures could not be confirmed.

- **Maternal and infant lists cleaned.** Build 23. Bills were filed under maternal and infant deaths from broad Library of Congress subject tags, so lung cancer screening, breast health, childhood diabetes and school health center bills appeared there. Both outcomes now require a term about pregnancy, birth or infants in the bill's title or summary, as coverage and campaign finance already did. Bills under the two outcomes fell from 33 to 13; the weekly build fell from 140 to 127 bills. Maternal deaths had no evidence at all; it now cites Eliason 2020 (Medicaid expansion associated with about 7 fewer maternal deaths per 100,000 births, one author, difference-in-differences; abstract read in PubMed). A study tying expansion to lower infant deaths (Bhatt and Beck-Sagué 2018) was left out: it compares state means without a causal design. No bill on either list matches a researched measure yet, so all 13 remain unassessed.

## Proposed: who gains, who pays

Not built. The owner asked for a lens applied to every proposal rather than a separate labor topic, kept current without hand upkeep. The proposed design, with what each source was checked to provide on 2026-12-14:

1. Every bill is tagged by kind of measure (tax rates, Medicaid eligibility, tax credits, tariffs, minimum wage, organizing rights, non-compete agreements) from its Library of Congress subject tags and summary, as crime bills are now.
2. Each kind of measure carries a researched answer to who gains and who pays, with primary sources, written once and reviewed. Bills inherit it, labeled "bills like this", not "this bill".
3. Official numbers attach when they exist. The bill status files already downloaded link a CBO cost estimate for 1,182 of 17,330 bills; those estimate budget cost, not distribution. Distributional tables exist mainly for major tax and budget bills.
4. Federal rules become levers with deadlines. The Federal Register API needs no key and returned 1,168 proposed Labor Department rules with comment deadlines.
5. An optional setting weighs every proposal by its effect on working people; off by default.

The case against, kept with the design: a class lens can flatten issues that are not mainly economic to the people who care about them, such as abortion; and most bills will show "not estimated" because official distributional estimates are rare outside budget bills.

## Assessment, 2026-12-14

Asked for by the owner ([request](../evidence/feedback/2026-12-13-owner-describes-outcome-first-voter-app.md)). A working prototype with no measured impact yet: one TestFlight user and no reviewed claims ([content and review state](../evidence/observations/2026-12-14-ballot-path-content-and-review-state.md)).

Working:

- Data refreshes weekly without hand upkeep: 140 federal bills and 23 state bills across 5 states. The first unattended run shipped a build on 2026-12-13, behind a conformance gate.
- Asks are made only on pending decisions, aimed at the user's members not yet on their side, and ordered by closeness to a vote.
- Shared aims replace loaded Up/Down choices, and crime is judged by research rather than by stated aim.

Limiting effectiveness, in order of weight:

1. Judgments are mostly unchecked or missing. 62 of 63 federal bill effects are local-model drafts; they count only after the user confirms them, so most bills show as unassessed rather than mislabeled. None of the claims in the review sheet (96 at the time; first recorded here as 108, [corrected](../evidence/observations/2026-12-14-ballot-path-content-and-review-state.md)) are marked reviewed.
2. The research base was thin: 21 evidence items and 4 mechanisms, all on crime. Coverage was added afterward (below).
3. Coverage is narrow: 16 outcomes, nothing on ballot measures, local government or agency rules.
4. No outcome measure. Whether an ask happened or moved a member is not recorded beyond a self-reported count.
5. No reach beyond the owner.

Potential impact, if those are addressed:

- Individual: modest. Congressional staff surveys by the Congressional Management Foundation rank personalized constituent contact high and form contact low (recalled, not checked). The app gives a targeted ask but not a personal message.
- Aggregate: depends on organized volume. Scattered individual contact rarely moves a vote; the case rests on many users focused on persuadable members, or on adoption by an organization that already has members.
- How users judge bills: possibly the most lasting effect, and untested.

Case against: low-friction civic tools tend to draw people who are already engaged, and impersonal nudges have shown small effects in turnout and contact research (recalled, not checked). An app that looks neutral but rests on unreviewed model drafts could mislead with more authority than a partisan guide, and the weekly pipeline would spread unchecked judgments faster.

What would change this, highest leverage first:

1. Review the claims in the review sheet. Bill drafts are already gated on the user confirming them.
2. Test with 5 to 10 people outside the project, to see whether anyone completes an ask.
3. Pilot with one organization that has members in a few districts.
4. Add research-backed mechanisms beyond crime, starting with coverage and wages.

## Open questions

- Which ballot data provider, and its terms and cost.
- How evidence for local races is sourced and reviewed.
- Who decides the outcome list, and how disputes over framing are settled.
- Whether to test first on primaries and local races only, where the case above is strongest.
- Whether rail service should have a shared aim like coverage. Polls reported at 27 to 30% opposed to more federal rail funding, mostly over cost and who builds it ([polling](../evidence/observations/2026-12-14-passenger-rail-polling.md)); a shared aim cannot express opposition to one specific project.
- Whether "who gains, who pays" ships as an optional weighting or as the default framing for everyone, and how the app keeps the trust of users who do not share that framing.

## Private documents

The repo is private; these links work for collaborators only.

- [Ballot Path repo](https://github.com/mknepprath/ballot-path): the iOS app, its content file and the seed builder

## Status

Started 2026-12-13 as Ballot Path, an iOS app ([owner's request](../evidence/feedback/2026-12-13-owner-describes-outcome-first-voter-app.md)). Kept separate from the private prototype record, which is not linked here because it holds the owner's own political positions.

Built in the first version:

- Onboarding: pick outcomes, then location (device location or a typed address, geocoded on the device; only coordinates go to the US Census geocoder for districts).
- Five policies, 16 outcomes, 16 evidence items and 12 proposals, each linking its source; member votes and sponsorships from 10 roll calls and 4 bill status records.
- The user's members of Congress (from the congress-legislators dataset) with their recorded votes.
- Build 2: onboarding picks topics as bubbles that open into outcome chips, then asks for quick takes on proposals with names and parties hidden; a Levers tab replaces agreement counts; outcomes are toggled in place on the path.

Not covered: state and local races, which need a ballot data provider. Eight unit tests pass in the simulator; screens were checked by screenshot in the simulator, with live member data for a test location. Not yet checked on a device: the location prompt, calling and contact links.
