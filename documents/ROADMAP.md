# Roadmap

Status: Groomed 2026-12-03 under D-032. This replaces the multi-horizon planning
roadmap, which is preserved at [archive/ROADMAP_THROUGH_2026-11.md](archive/ROADMAP_THROUGH_2026-11.md).
Planning model: evidence-gated horizons, not date commitments. Windows below are
sequencing targets.
Primary rule: do not advance a horizon because code exists; advance when its exit
evidence exists.

## Where the product stands

Verified 2026-12-03. Hosted facts are from the [hosted state receipt](operations/HOSTED_STATE_2026-12-03.md).

| Area | State |
|---|---|
| Code | 42 pull requests merged. `main` is `9aa7c75`; CI passed on it and it is the production deployment (November 19). No change since. |
| Tests | 977 database assertions, 441 web, 88 node, 93 worker, all passing locally on November 18. Axe runs by script, not in CI. |
| Hosted schema | All 14 migrations applied. The repository's records still say seven are pending; there is no apply receipt. |
| Tending | Built end to end. Every switch is off, the allowlist is empty, no model is pinned, the worker is not known to be deployed. Two passes exist; the supervised run on November 2 returned four marks and no bloom. Nightly tending has never run. |
| Deletion | Built at every level, switched off in the database and the web app. |
| Phone and App Store | Phone-first navigation, client data layer, browser store and static export are merged, the last two behind flags. No native shell exists. ADR-009 is still "proposed". Nothing has been checked on a real phone or in Safari. |
| People | One tenant, the owner. |
| Evidence | None of the twelve research questions is closed. All eighteen risks are open. The brief's success definition has not been tested. |
| Measurement | None. No analytics by decision; no content-free counts either. |

## Assessment

The build is two horizons ahead of the evidence. By what exists, the product is at the
end of H2 on the web. By what has been shown, it has not left H1: nobody, including
the owner, has woken to a bloom from their own writing in production, so the question
the product exists to answer (K-001: is this better than a journal plus a weekly
summary?) is untouched.

Three finished tracks are parked behind switches (tending, deletion, the browser data
path and static export), and every one of them is waiting on the owner rather than on
engineering. Adding a fourth surface would deepen that queue. The next unit of
progress is evidence, and the only way to get it is to turn tending on for the owner
and use it.

## PI-1 · First light

**Objective.** Kyle wakes to real blooms from his own writing for four weeks, and
decides on recorded evidence whether to continue, narrow, reposition or stop.

**Target window.** 2026-12-07 to 2027-02-14, ten weeks. The four dogfood weeks start
when nightly tending is on, whenever that is; the window moves with it.

**Freeze.** No new product surface, visual polish, growth lane, pricing work or pilot
preparation during PI-1, except fixes that the owner's daily use turns up. The
November 4 growth hypotheses stay unmeasured until there are people to measure.

### Objectives

| # | Objective | Value | Done when |
|---|---|---|---|
| O1 | Evaluation receipt with a pinned model | 10 | Runbook 0.4 is "Go": every threshold measured on the exact worker request, blind-scored by the owner, receipt committed. |
| O2 | Tending live for the owner's tenant | 10 | Runbook phases 1 to 4b have receipts; `nightly_enabled` is on; one observed night recorded. |
| O3 | Four weeks of nightly tending with a record | 9 | Four weekly reviews, a content-free count report per week, and two blind comparisons against a plain weekly summary. |
| O4 | A verdict | 9 | A decision-log entry scoring the seven success conditions and six stop conditions, and a PI-2 plan that follows from it. |
| O5 | Phone truth and deletion live | 6 | Real-iPhone check done and its findings fixed; the app installed to the owner's Home Screen; deletion switched on after a throwaway-account run. |
| S1 | Stretch: TestFlight internal build | 4 | Only if ADR-009 is accepted, Apple Developer enrolment exists and O5 passed. Not started before dogfood week 2. |
| S2 | Stretch: accessibility residue | 3 | Axe runs in CI; one screen-reader pass recorded. |

### Sequence

| Iteration | Target | Work | Gate to leave |
|---|---|---|---|
| I0 · Reconcile and unblock | Week 1 | B-01 to B-03, B-05, B-15 | Owner decisions made; provider project and key ready; hosted record matches reality. |
| I1 · Evaluate | Week 2 | B-04 | 0.4 "Go". If it fails: one week to revise the workflow and re-run, then stop and record the result per ADR-004. |
| I2 · Activate | Week 3 | B-06 to B-10, B-12, B-13 | Canaries pass, restore drill done, first invited reflection received by the owner. |
| I3 · Nightly dogfood | Weeks 4 to 7 | B-11, B-14, weekly reviews; fixes from use; stretch items | Four reviews recorded. |
| I4 · Verdict | Week 8 | B-16 | Decision recorded. Weeks 9 and 10 are slack for the evaluation retry and the holidays. |

### Verdict criteria

Continue requires all seven conditions in the [project brief](PROJECT_BRIEF.md)
("Success definition"), the headline being at least one bloom per active week that is
kept, extended or discussed. Stop or reposition on any of the six conditions in
[product framing](product/PRODUCT_FRAMING.md) ("Disconfirming evidence"), chiefly:
the blooms do not beat a plain weekly summary of the same entries. If only the writing
proves valuable, the no-AI garden continues on its own.

This PI deliberately substitutes real hosted tending for the Wizard-of-Oz study in the
archived H1.3 and runs it together with the archived H2.4 dogfood. D-032 records the
substitution.

### What the owner has to do

About five hours before nightly tending is on, then about thirty minutes a week.
Nothing on the critical path moves without these.

1. Activation decision pack (B-02), one sitting.
2. Provider project, spend limit, key rotation, data-terms read (B-03).
3. Blind-score the evaluation packet (B-04), one to two hours.
4. Fifteen minutes with the app on an iPhone (B-15).
5. Go or no-go at each runbook phase; watch the provider console during canaries.
6. Choose the three dogfood gardens and write in them at least four days a week.
7. Weekly review, then the verdict.

### Risks to this PI

- **Owner time is the critical path.** Every blocking item is the owner's. Mitigation:
  batch the decisions into one sitting with recommendations prepared.
- **The evaluation may fail.** The only run on real writing returned no bloom.
  Mitigation: a one-week retry is budgeted; a fail is a recorded result, not a slip.
- **Too little writing to judge.** Sparse nights correctly return nothing, and four
  quiet weeks would prove nothing. Mitigation: the writing cadence in B-12, and
  "nights with a bloom" in the weekly counts.
- **First hosted execution.** The worker function has never run; the 150-second limit,
  `pg_net` delivery and Vault are unverified. Mitigation: phase 2 and 3 exist for this.
- **Provider retention.** The batch route is reported as ineligible for zero
  retention, on search-summary evidence. Mitigation: first-party read in B-03 before
  the transport is chosen.

## Backlog

Sizes are for agent execution: S up to a day, M two to four days, L one to two weeks.
Owner time is listed separately. Items are in priority order within each band.

### Now · PI-1 committed

| ID | Item | Size | Waiting on |
|---|---|---|---|
| B-01 | Hosted state receipt and roadmap grooming. Done 2026-12-03. | S | — |
| B-02 | Activation decision pack: the ten owner decisions in the [runbook](operations/AI_ACTIVATION_RUNBOOK.md) (model snapshot, reasoning effort, caps, transport, scheduler, restore-drill acceptance, receipt form, dropped marks, web flag, F-3/F-4/F-5), each with a recommendation, decided in one sitting and logged. | S | Owner, 45 min |
| B-03 | Provider setup, runbook 1.1 to 1.4: first-party read of data terms, dedicated project with a spend limit, rotate the November 2 key, generate and set both function secrets. | S | Owner, 45 min |
| B-04 | Evaluation receipt, runbook 0.4: pinned dated snapshot, the exact worker request, the 30-case and 48-case packets, blind scoring, all thresholds measured, receipt committed. Closes initiative 4's residue. | M | B-02, B-03; owner 1–2 h |
| B-05 | Advisor and security preconditions: fix the mutable `search_path` on `private.run_nightly_enqueue` by migration; record accept or change for the eight `SECURITY DEFINER` functions (D-026's revisit trigger fired); confirm no password sign-in path; owner acceptance of F-3, F-4, F-5 (runbook 0.5). | S | Owner sign-off |
| B-06 | Worker deploy with the runtime off, runbook phase 2: first execution of the Edge Function, authenticated request, worker URL in Vault, 150-second limit checked. | M | B-04 |
| B-07 | Synthetic canaries, runbook 3.0 to 3.12, including the restore drill (3.10, also closes F-9) and deletion with provider work pending (3.9). | M | B-06 |
| B-08 | Deletion live: throwaway-account run at every level, hosted check of the re-sign-in dialog, then both switches on. | S | B-06 |
| B-09 | Owner activation, runbook phase 4: allowlist the owner's tenant, runtime on, `GARDEN_AI_ENABLED` in Vercel, first invited reflection, receipt. | S | B-07; owner go |
| B-10 | Minimum safety for unattended runs: a content-free failure alert and a provider budget alarm. | S | B-06 |
| B-11 | Nightly on, runbook 4b: 3.12 canary, one observed night, `nightly_enabled`, receipt. | S | B-09, B-10; owner go |
| B-12 | Dogfood protocol: three gardens (a decision, a creative or product problem, a research question), writing cadence, weekly review template, fixed rules with no tuning to single outputs, private notes kept outside Git and a content-free summary in `operations/`. Includes one real import on hosted. | S | Owner picks gardens |
| B-13 | Content-free weekly counts: passes, blooms published and withheld, responses by kind, nights with nothing, cost. A script over counts only. | S | B-09 |
| B-14 | Weekly-summary baseline (R-002): in weeks 2 and 4, a blind comparison of that week's blooms against a plain summary of the same entries. | M | B-11; owner 30 min each |
| B-15 | Real-iPhone check: save bar above the keyboard (audit #3), safe areas (#7), meadow smoothness and stillness (D-030), Home Screen install. Then fix what it finds. | S–M | Owner, 15 min |
| B-16 | Verdict and PI-2 plan. | S | Four weekly reviews |

### Now · PI-1 stretch

| ID | Item | Size | Waiting on |
|---|---|---|---|
| B-17 | Decide ADR-009, then a Capacitor shell spike to a TestFlight internal build: Keychain session storage, kill and reopen, sign-out erasure, share-sheet export. | L | ADR-009 accepted; Apple Developer enrolment (owner spend); B-15 |
| B-18 | Accessibility residue: axe step in CI; one real screen-reader pass (audit #26; initiatives 3, 7, 8); mobile-first CSS in the four desktop-down stylesheets (audit #29). | M | — |
| B-19 | Document debt, listed under "Known stale records" below. | S–M | — |
| B-20 | Repository hygiene: remove four local `codex/growth-*` branches (patch-equivalent to `main`), the `slow-garden-pr42` worktree, and eight merged remote branches. | S | Owner yes |

### Next · PI-2 candidates

Only if the verdict is continue or narrow. This is the pilot-readiness set; order will
be reset by what the dogfood shows.

| ID | Item | Size |
|---|---|---|
| B-21 | Privacy architecture decision: [options](architecture/PRIVACY_ARCHITECTURE_OPTIONS.md) A to B (per-user envelope keys, key destruction on deletion), whether zero retention is a requirement, final transport. Owner decision first. | L |
| B-22 | Session revocation gap (D-029): a copied access token works against the data API for up to an hour after global sign-out. Database session check or shorter lifetime. Required before the browser store is the default or any second account exists. | M |
| B-23 | Deletion for other people's accounts: retention window revisit (D-025), durable deletion receipt (T-13), email in the auth audit log, orphan retry ceiling. | M |
| B-24 | Security review closure: F-1 nonce CSP, F-2 authenticated CSP receipt, F-4 RLS negative matrix, F-6 logging canary, F-7 draft encryption, F-8 export re-authentication, F-10, T-07; hosted header check. | L |
| B-25 | Browser store as the default, then removal of the server path (D-027 conditions, including two-account RLS through a browser on hosted). | M |
| B-26 | App Store submission pack: AI consent screen, privacy policy and support address, privacy label, review account, screenshots. | L |
| B-27 | Pilot pack: beachhead choice, consent and privacy explanation, ten to twenty invited writers, a support channel. | M |
| B-28 | Comprehension test with real people: the five-second level test and observation-versus-inference (R-005). | S–M |
| B-29 | Tending fairness and cost from D-028's known limits: zero-share passes that still cost money, unused shares, scopes over twenty topics, invited passes outside the nightly budget. Only what the dogfood shows to matter. | M |
| B-30 | Remaining trust responses: annotate and promote (the trust contract defines five; three are shipped). | M |

### Later

| ID | Item |
|---|---|
| B-31 | Billing vendor decision and the $8 / $12 / $15 price tests. |
| B-32 | Content-free push notification; offline read cache and write outbox. |
| B-33 | Attachments and image understanding, after an object-backup restore gate (K-016). |
| B-34 | Explore mode and external research (archived H3.2). |
| B-35 | Kyle Knowledge integration and the Codex workbench (archived H3.3, H3.4; R-010, R-011). |
| B-36 | More import formats, server full-text search, cross-device draft sync, manual theme toggle. |
| B-37 | Thousand-thought performance on a real phone. |

### Not doing

| Item | Why |
|---|---|
| Native SwiftUI client (`applications/ios`) | Preserved prototype. If there is an App Store app, it is the web build in a shell (ADR-009, pending acceptance). Two clients for one tenant is K-011 by choice. |
| Team greenhouse and platform APIs (archived H4.2, H4.3) | Speculative until a second real context exists. |
| Chat, autocomplete, live critique, streaks, mood scores, engagement notifications, public links, whole-vault ingestion | Rejected by the product invariants and the brief. |
| Android, paid acquisition, enterprise compliance, annual plans | Rejected for now in the business model review. |
| New surfaces, polish or growth lanes before the verdict | The PI-1 freeze. |

## Owner decision queue

In the order they block work.

1. **Hosted apply.** Confirm who applied the seven November 16 migrations and whether
   a recovery point was taken ([receipt](operations/HOSTED_STATE_2026-12-03.md)).
2. **Activation decision pack** (B-02).
3. **Provider spend**: project, limit and key (B-03). Spending needs your say-so.
4. **Go or no-go** at runbook phases 2, 3, 4 and 4b.
5. **ADR-009**: accept or reject. Three of its stages are merged while it is still
   "proposed". Acceptance is what authorises a shell.
6. **Apple Developer enrolment**, only if you want S1 in this PI.
7. **Repository visibility and licence.** The repository is public with no licence
   file; the task to decide this before creating a remote was never closed.
8. **Working name.** "Slow Garden" and slowgarden.app are in use; the archived task to
   choose a final name is still open. Recommendation: close it as decided.

## Earlier waves, closed out

A merged pull request is intermediate state. These waves are closed as waves; what
they left unproven is carried by the backlog items named.

| Wave | Merged | What it left open | Carried by |
|---|---|---|---|
| Web thinking garden, September 7–9 (#1–#4) | Yes | Hosted and physical-device evidence for persistent login and navigation. | B-15 |
| September initiative wave (#6–#16) | Yes | See the table below. | — |
| Living garden and tending tiers, October (#20–#26) | Yes | The owner go/no-go gate. | PI-1 |
| Tending readiness, November 1–2 (#27, #28) | Yes | Superseded by the November 16 prerequisites. | B-04 to B-11 |
| Growth lanes, November 4 (#29, #30) | Yes | Five hypotheses, none measured. | Frozen until there are users |
| Market readiness, deletion, mobile-first, data layer, static export, November 15–19 (#31–#42) | Yes | Everything hosted, everything on a real phone, ADR-009 acceptance. | B-05 to B-11, B-15, B-17, B-22, B-25 |

September initiatives, residue beyond the merge:

| # | Initiative | Still unproven | Carried by |
|---|---|---|---|
| 1 | Test foundation | Non-English locale rendering only. | Accepted as closed |
| 2 | Durable writing | Editor on hosted; Safari and Firefox private modes; a device. | B-15 |
| 3 | Return Cabinet | A real screen reader; the real-data path. | B-09, B-18 |
| 4 | Evaluation corpus | Blind human scoring of model output. | B-04 |
| 5 | Activation readiness | Every hosted receipt. | B-06, B-07 |
| 6 | Import and portability | An end-to-end import on hosted; the source-date decision. | B-12 |
| 7 | Chronology and search | A real session; screen reader; a large garden. | B-18, B-37 |
| 8 | Accessibility and mobile | A device; assistive technology; axe in CI. | B-15, B-18 |
| 9 | Security hardening | Hosted header check; F-1, F-2, F-7, F-8. | B-24 |
| 10 | First-run onboarding | Superseded by the November 4 recovery work and the seed-pack first run (#33). | Closed as superseded |

## Horizon status

| Horizon | Question | Status |
|---|---|---|
| H0 · Frame | Is delayed, visual synthesis better than journaling plus a weekly summary? | Framing documents complete. The diary study, concept-language test and interviews were never run. Exit gate not met. |
| H1 · Prove | Can the seed-to-bloom loop create value without interrupting or overpowering the person? | Interaction and visual design are done and built. The batch-quality study was never run. Exit gate not met. PI-1 is aimed here. |
| H2 · Build | Can the loop run safely and reliably across isolated private tenants? | Built for the web under D-019 rather than native-first. Unproven on hosted and on a phone. The four-week dogfood has not started. PI-1 covers it. |
| H3 · Extend | Which adjacent workflows strengthen the core? | Not started. Deferred. |
| H4 · Generalize | Can this serve people other than the owner? | Go-to-market and pricing are drafted as hypotheses. Not started. Deferred. |

## Known stale records

Carried as B-19. These documents are contradicted by later decisions or by the hosted
project; this roadmap and the decision log win until they are corrected.

- [Project brief](PROJECT_BRIEF.md): says iOS first with a weekly default. D-019 is web
  first, tending is nightly (D-022, D-028), and D-024 asks for mobile first.
- [Delivery record, November 16](operations/DELIVERY_2026-11-16.md) and the
  [runbook](operations/AI_ACTIVATION_RUNBOOK.md): say the November 16 migrations are
  not applied, and give the count variously as four, five, six and seven. All seven are
  applied.
- Runbook and ADR-008: disagree with D-026 on whether the worker secret is in Vault;
  ADR-008 names `enqueue_nightly_passes()` where the job runs `run_nightly_enqueue()`.
- ADR-009: header still "proposed"; "stage 3" means three different things across the
  ADR, the operations records and D-029.
- [Deletion record](operations/DELETION_2026-11-16.md), step 12: names only the web
  flag. D-026 requires the database switch too.
- [Go-to-market](product/GO_TO_MARKET.md): suggests softening "Wake to a bloom"
  (D-024 keeps it) and lists deletion as available.
- [Business model review](product/BUSINESS_MODEL_REVIEW.md): assumes an iOS
  subscription and batch pricing, both now in question.
- [Living garden design](design/LIVING_GARDEN.md): uses Garden / List where D-023 uses
  Meadow / Pages.
- [Research register](RESEARCH_REGISTER.md): R-009 is "proposed" although the privacy
  research exists.
- `applications/web/scripts/audit-gate.mjs`: the `braces` exception expired on
  November 9 and is still listed.

## Roadmap maintenance

- Review at each PI boundary, and whenever a gate passes or fails.
- Update an item only with an owner, an evidence link or an explicit decision.
- Record reversals in the decision log; do not silently rewrite past rationale.
- A hosted change gets a dated receipt under `operations/` on the day it is made.
- Merged code, a finished agent task and a deployed build are intermediate state. An
  objective is done when its "done when" is true.
