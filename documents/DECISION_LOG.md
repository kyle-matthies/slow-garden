# Decision log

## D-001: Kyle-first private lab

- Status: Superseded by D-017
- Date: 2026-08-24
- Decision: Design and validate the first experience for Kyle before generalizing to creators, teams, or employers.
- Rationale: Real private workflows provide higher-quality evidence and avoid premature onboarding, collaboration, and market complexity.
- Revisit when: The four-week dogfood passes or the Kyle-first loop fails to transfer in early concept tests.

The local proof of concept remains valid evidence, but it is no longer the product boundary.

## D-002: Spatial garden as the primary surface

- Status: Accepted
- Date: 2026-08-24
- Decision: Use a spatial garden for active thinking; chronology, search, and project views remain secondary lenses.
- Rationale: The product should help ideas relate and evolve rather than reproduce a journal feed with AI summaries.
- Revisit when: Spatial usability testing shows it harms capture speed, accessibility, or long-term retrieval.

## D-003: Meaning and connections as the first return

- Status: Accepted
- Date: 2026-08-24
- Decision: Prioritize recurring themes, tensions, changes, and surprising connections over crafted life stories or action plans.
- Rationale: This best expresses accumulation-dependent value and preserves the user’s role as meaning-maker.
- Revisit when: Comparative studies show another return format creates more durable value with equal or better agency.

## D-004: Prepare, never execute

- Status: Accepted
- Date: 2026-08-24
- Decision: Background AI may synthesize private material and prepare proposals. Consequential external or project actions require explicit approval.
- Rationale: The initial product must earn interpretive trust before receiving operational authority.
- Revisit when: A later Codex workbench has scoped permissions, verified receipts, rollback, and repeated user demand.

## D-005: Documentation-first isolated repository

- Status: Accepted
- Date: 2026-08-24
- Decision: Start in `/Users/kylematthies/Code/GitHub/slow-garden` and keep it independent from the existing Personal OS during concept validation.
- Rationale: The existing app has its own active state and constraints. Isolation makes product evidence easier to interpret and preserves unrelated work.
- Revisit when: The private alpha architecture is selected and integration costs can be compared with evidence.

## D-006: Native iOS first, web companion in parallel

- Status: Accepted; supersedes the 2026-08-24 web-first proposal
- Date: 2026-08-25
- Decision: Treat native iOS as the primary product and the web app as a companion. Validate the visual and interaction model first in a disposable mobile web prototype, then implement the private alpha in SwiftUI while the web companion consumes the same versioned service contracts.
- Rationale: Quiet, one-handed capture, device-native privacy, offline reliability, dictation, share-sheet input, and a deliberate return ritual are central rather than optional platform enhancements. A prototype can still de-risk the experience without making its browser runtime the production architecture.
- Revisit when: Native implementation prevents rapid learning or a measured cross-platform strategy can preserve the iOS-quality bar with less duplication.

## D-007: Weekly default deep pass

- Status: Provisional
- Date: 2026-08-24
- Decision: Use a weekly default for deep Connect passes, with manual processing for selected gardens and independent processing-depth controls.
- Rationale: Weekly accumulation creates a meaningful delay while keeping early evaluation manageable.
- Revisit when: Diary evidence identifies a better cadence by use case.

## D-008: Slow Garden is an incubation layer, not an authority system

- Status: Accepted
- Date: 2026-08-25
- Decision: Slow Garden specializes in unfinished thought and reviewable interpretation. Kyle Knowledge remains authoritative for accepted durable meaning, Agent Ops for operational state, and Personal OS for command-center access.
- Rationale: Duplicating those systems would dilute the quiet foreground and create conflicting sources of truth.
- Revisit when: A validated integration cannot preserve the authority and promotion boundaries.

## D-009: Source and derived artifacts never silently merge

- Status: Accepted
- Date: 2026-08-25
- Decision: Store user source revisions separately from observations, inferences, external research, corrections, and accepted derived artifacts. Every bloom cites exact source revisions.
- Rationale: Interpretive agency, correction, reruns, and trustworthy exports require immutable lineage.
- Revisit when: Never for silent replacement; storage mechanics may change while the semantic boundary remains.

## D-010: Promotion creates a receipt and requires acceptance

- Status: Accepted
- Date: 2026-08-25
- Decision: A bloom may project into Kyle Knowledge only after explicit acceptance and destination preview. Promotion creates a new user-owned artifact and receipt; it does not convert the system bloom or alter sources.
- Rationale: The vault accepts curated meaning, not unattended model output.
- Revisit when: The vault contract changes or another destination establishes an equally explicit authority contract.

## D-011: Maximum three blooms and zero is valid

- Status: Provisional
- Date: 2026-08-25
- Decision: A garden pass returns zero to three blooms. It ranks for supported usefulness and withholds obvious, unsupported, or overreaching output.
- Rationale: Scarcity makes the return reviewable and gives no-output behavior product legitimacy.
- Revisit when: Density testing at one, three, and five-plus blooms produces better evidence.

## D-012: Managed backend with native-first clients

- Status: Accepted
- Date: 2026-08-25
- Decision: Use a native SwiftUI iOS client with an encrypted local mutation outbox as the primary application, a React/Vite web companion with its own IndexedDB outbox, and managed Supabase Postgres as the authoritative store. Share versioned HTTP, event, and schema contracts rather than UI code.
- Rationale: Offline capture and transactional provenance are required on both clients, while native iOS capabilities are part of the product thesis. Transport-neutral sync semantics keep the clients aligned without constraining either experience.
- Evidence: [ADR-001](architecture/ADR-001_ALPHA_SYSTEM.md).
- Revisit when: iOS offline/background behavior, companion-web reliability, or managed-operator privacy fails its documented gate.

## D-013: Product-owned asynchronous control plane

- Status: Accepted
- Date: 2026-08-25
- Decision: Separate the user-visible pass from Cron, queue delivery, job ledger, and provider batch state. Use IDs-only queue events and application idempotency.
- Rationale: Provider and queue completion semantics cannot protect quiet capture, provenance, cancellation, or duplicate prevention alone.
- Evidence: [ADR-002](architecture/ADR-002_ASYNC_CONTROL_PLANE.md) and passed job-ledger spike.
- Revisit when: Reconciliation cannot meet the documented SLO without excessive compensating logic.

## D-014: Pinned model and evidence-first release gate

- Status: Accepted
- Date: 2026-08-25
- Decision: Select a pinned model snapshot through the comparative evaluation corpus; require strict outputs, exact evidence validation, no tools in Tend/Connect, and hard database cost caps.
- Rationale: “Latest” and fluent prose are not measures of accumulation-dependent, trustworthy value.
- Evidence: [ADR-004](architecture/ADR-004_MODEL_AND_EVALUATION.md) and passed cost-model spike.
- Revisit when: A provider or workflow fails quality, privacy, cancellation, or cost thresholds.

## D-015: Meadow and Cabinet are two views of one garden

- Status: Accepted
- Date: 2026-08-25
- Decision: Use Windborne Meadow as the spacious exploration and capture view, and Pressed Botanical as an evidence-rich Cabinet review view. They share the same garden, bloom identity, provenance, controls, and visual tokens; switching views changes disclosure, not data or authority.
- Rationale: Kyle identified a real task distinction rather than a style compromise: Meadow supports flowing connection-making, while Cabinet supports deliberate inspection of clippings and evidence. Keeping both preserves the Flower-inspired experience without forcing provenance into the capture surface.
- Evidence: [Meadow and Cabinet visual system](design/MEADOW_AND_CABINET.md) and matched refinement frames.
- Revisit when: Mode-switch comprehension, density, mobile, or accessibility testing shows the two views fragment the experience or duplicate work.

## D-016: First native milestone is a local delayed-return vertical slice

- Status: Accepted and implemented; full-Xcode runtime validation pending
- Date: 2026-08-26
- Decision: Implement multiple text-only gardens with create, rename, archive, and restore; immutable seed revisions; a protected local mutation outbox; a manual pass that becomes eligible after five minutes; and one deterministic three-source fixture bloom reviewed through Meadow and Cabinet. Do not add Supabase, authentication, real AI, notifications, attachments, or background-task correctness to this milestone.
- Rationale: This proves the distinctive quiet-capture and delayed-return loop while isolating product learning from cloud privacy, provider quality, and iOS background scheduling risk.
- Evidence: Native source and portable checks under `applications/ios`, plus the versioned fixture under `packages/contracts/v1`.
- Revisit when: Full Xcode is installed and the simulator/device, protected-store, relaunch, UI-test, accessibility, and visual receipts are complete.

## D-017: Personal, secure multi-tenant product

- Status: Accepted; supersedes the single-owner product boundary in D-001 and the allowlisted identity assumption in D-012
- Date: 2026-09-02
- Decision: Build Slow Garden as a personal product in which every authenticated account is an isolated tenant on shared Supabase infrastructure. Keep all garden material private by default. Do not add anonymous reads, public profiles, shared gardens, team memberships, or publication workflows to the initial multi-tenant slice. Use native SwiftUI as the primary mobile client and a Next.js companion on Vercel. This supersedes single-owner and allowlist assumptions throughout earlier decisions without invalidating their local proof-of-concept evidence.
- Rationale: The local proof of concept validated the interaction model, not the intended reach. A personal multi-tenant service lets many people use the product without weakening the private character of their material or turning the product into a social network.
- Evidence: [ADR-005](architecture/ADR-005_PERSONAL_MULTI_TENANT.md).
- Revisit when: Research demonstrates a specific sharing or collaboration need with a separate consent, authorization, revocation, and audit model.

## D-018: Living thought ecology, with deliberate connection permissions

- Status: Historical product direction; delivery sequencing, entry model, and permission design superseded by D-019 / ADR-006
- Reconciliation (2026-09-07): Preserved from the earlier local concept work. The web-first decision below governs current delivery; seed-level overrides and native tending remain proposals, not active permission guarantees.
- Date: 2026-09-06
- Decision: Treat Slow Garden as a private, page-like place for uninterrupted human thought. An entry is a source revision; a **seed** is an evolving named thread; a **plot** is a user-defined living area containing related seeds; and the **garden** is the wider private ecology. A bloom signals a reviewable moment of coherence, connection, tension, change, or question—not that a thought is complete. A plot can grow richer over time after individual seeds bloom.
- Decision: AI may quietly tend in the background: preserve and structure context, surface source-linked observations, and ask bounded follow-up questions on return. It does not author the user's thought, earn growth on the user's behalf, force a turn-based exchange, or use activity/streak metrics as a proxy for growth. Growth should reflect user stewardship and increasing clarity, including return, development, connection, revision, or deliberate rest.
- Decision: Connection is permissioned. The user will be able to mark a plot or seed as isolated, available only within its plot, or eligible for wider garden cross-pollination. More specific seed settings override plot defaults. No automatic cross-garden synthesis is authorized by this decision.
- Decision: The next implementation slice is a private, native-first `plant -> leave -> return` loop: named seeds in one or more plots, explicit connection scope, one real delayed manual pass, and a small source-linked question/connection or intentional no-result. It is a product-learning slice, not a habit-tracker feature, a four-week dogfood launch, or authorization to expand processing scope.
- Rationale: The product's distinctive value is continuity of the person's own thinking: writing in a calm notebook-like foreground, returning later to a gently cared-for context, and deciding what to nurture next. The visual garden should make that continuity legible without implying completion, diagnosis, urgency, or engagement scoring.
- Evidence: 2026-09-06 owner concept session; [Project brief](PROJECT_BRIEF.md); [Meadow and Cabinet visual system](design/MEADOW_AND_CABINET.md).
- Revisit when: Native interaction testing shows that seed/plot/garden language or connection controls create cognitive burden, or the first real delayed pass fails to feel more useful than an ordinary private notebook.

## D-019: Web-first thinking garden

- Status: Accepted; implementation in progress
- Date: 2026-09-06
- Decision: Deliver the first complete loop at slowgarden.app. Preserve native work.
- Decision: Adopt garden → plot → named seed → dated entries and revisions. Plots have
  independent AI tending and cross-pollination opt-ins; cross-off isolates both source
  material and insights. Manual invitations precede scheduling; reveal when ready.
- Decision: A desirable no-AI writing garden is a valid product outcome independently
  of the asynchronous-AI hypothesis. Do not use frequency or streaks as growth scores.
- Evidence: Kyle approved implementation of the web-first plan in this session;
  [ADR-006](architecture/ADR-006_WEB_THINKING_GARDEN.md).

## D-020: Clear web hierarchy and persistent navigation

- Status: Accepted; functional implementation authorized 2026-09-09.
- Decision: Present Garden → Topics → Thoughts → Entries. Topic is the web label for
  the existing plot; thought is the existing seed. Preserve IDs, permissions,
  immutable revisions, source exports, and existing content placement.
- Decision: Use Archive / Restore instead of Rest for hiding and recovering writing.
  Saving an entry is a separate action. Show dated/timed entries, recent writing,
  parent breadcrumbs, and URL-backed topic/thought selection.
- Decision: Stay signed in on this browser by default using Supabase's persistent
  session/refresh mechanism. Do not fingerprint hardware or promise a fixed lifetime.
  Ordinary sign-out affects this device; all-device sign-out is a distinct action.
- Decision: Distinguish AI service availability from stored topic consent. Permission
  controls do not activate providers or schedule processing.
- Decision: Defer the realistic botanical scrapbook aesthetic to the
  [visual roadmap](design/BOTANICAL_SCRAPBOOK_ROADMAP.md). Functional spacing and
  stable decorative identity may improve now; photographic asset replacement waits.
- Evidence: Owner testing feedback, three explicit planning choices, and approval to
  implement the proposed functional plan. Personal example names are omitted.

## D-021: September 2026 initiative wave with parallel, evidence-gated delivery

- Status: Accepted; initiatives are Proposed until their evidence exists
- Date: 2026-09-10
- Decision: Run ten scoped initiatives in parallel, each as one reviewable pull request
  with its own record under `documents/initiatives/`. Prioritize protecting existing
  writing (durable drafts, tests) over new capability, then the no-AI garden's usefulness
  (chronology, search, import, first run, accessibility), then activation gates
  (evaluation corpus, worker receipts, return Cabinet, security review). No initiative
  activates AI, applies a migration, changes hosted configuration, or adds chat or
  autocomplete to capture.
- Decision: Shared files have owners. `globals.css` belongs to the accessibility
  initiative; other initiatives style through component-imported CSS. `ROADMAP.md` and
  this log are updated only by the wave owner during roll-up.
- Rationale: The writing release is deployed and the next question is voluntary return
  without AI. Parallel delivery is safe only with explicit file ownership and per-
  initiative evidence, so that speed does not erode the trust contract.
- Evidence: [Initiative wave plan](operations/INITIATIVE_WAVE_2026-09.md).
- Revisit when: Two or more initiatives conflict in review, or dogfood evidence
  reprioritizes the no-AI garden versus activation work.

## D-022: Living garden is the primary surface; tending is first-class

- Status: Accepted; implementation authorized 2026-10-09. Activation still follows the
  AI activation runbook.
- Date: 2026-10-09
- Decision: The web garden becomes a living, animated 2.5D garden. Gardens sit on a
  ring, topics are beds, thoughts are plants that grow from the person's own tending,
  and entries are slips that drift forward. This is the default `/garden` view. The
  September card/list workspace stays as `view=list`. This lifts D-020's deferral of
  the realistic botanical aesthetic, motion and spatial navigation. The layered 2.5D
  scene, the `motion` dependency, the assets and the budgets are recorded in
  [ADR-007](architecture/ADR-007_LIVING_GARDEN_SCENE.md). The design is in
  [LIVING_GARDEN.md](design/LIVING_GARDEN.md).
- Decision: AI knowledge tending is a central product capability, delivered in three
  tiers that unlock from accumulated evidence: catalogue, notice, resurface. See
  [ADR-008](architecture/ADR-008_TENDING_TIERS.md). Returns stay small and brief. A
  bloom is one sentence of at most 280 characters. The three-bloom cap applies per
  garden per tending cycle. Catalogue marks are bounded Observations, not blooms.
- Decision: Tending may run nightly, and only when writing in scope changed. It is
  opt-in per account and ships disabled. The work is built up to the activation gate.
  Hosted migrations, provider terms, worker deployment, canaries and enabling each
  need an explicit owner go/no-go through the runbook.
- Decision: Growth reflects stewardship and never frequency. It is monotonic, never
  wilts, is never driven by AI, and encodes no mood, confidence or importance. A
  well-tended thought flowers from the person's own writing. Tending output stays in
  its own vellum material (tags, threads, notes, resurfaced slips) and never adds
  botanical growth. Plant positions are stable and the garden is never automatically
  rearranged.
- Rationale: The writing release proved the foundation. What makes Slow Garden
  distinctive is the combination of a beautiful place that holds unfinished thought
  and a background gardener that returns, over time, with small grounded
  observations, echoes and questions.
- Evidence: Owner direction and five explicit planning choices in the 2026-10-09
  session. These were: layered 2.5D; hybrid procedural and photographic imagery;
  building in the web app; tending as first-class; build to the gate; and nightly
  cadence when writing changed.
- Revisit when: Frame-time or accessibility receipts fail their budgets, comprehension
  testing shows tending marks blur source and derived material, or evaluation shows a
  tier cannot meet its thresholds.

**Addendum (2026-10-11, owner-approved during A6 review).** To meet the phone frame
budget without relaxing it, beds render at most 14 plants when the scene is ≤ 480 px
wide (24 otherwise). The most recently tended thoughts are shown; the rest stay in
List and search, and the bed sign shows "+N more in List". Plants also hold their sway
while the camera turns.

## D-023: Field-journal level system and a promoted return

- Date: 2026-11-15
- Status: Proposed by product review; implemented on `claude/charming-mccarthy-1irh6k` for owner acceptance at PR review.
- Context: A product review found Garden, Topic, Thought and Entry visually
  indistinguishable, "Garden" used for both a container and a view, and the overnight
  return buried below the fold. See [market readiness plan](product/MARKET_READINESS_PLAN.md).
- Decision: Each level has its own name, glyph, header shape and scale, tied together
  by one depth trail that replaces other breadcrumbs. The two views are named Meadow
  and Pages; "Garden" only means the container. Topic AI state is one control:
  Tending off, Tending on, Tending on with cross-topic connection. Returns is a
  top-level destination, and unseen blooms are announced once at the top of a garden.
  Gold is reserved for AI-returned material so authorship stays distinguishable.
- Extends: D-020 (clear web hierarchy) and D-022 (tending is first-class). D-022's
  growth rule is unchanged: tending is shown with light and vellum material, never as
  botanical growth.
- Not decided here: model activation, pricing, external pilot, or any hosted change.
- Revisit when: comprehension testing shows people still cannot name their level from
  a screenshot, or the morning reveal reads as a nudge.

## D-024: Owner direction after wave 1

- Date: 2026-11-16
- Status: Accepted by Kyle in session (answers to the four open decisions from the
  wave 1 delivery record). PR #31 was merged by Kyle, which accepts D-023.
- Headline: "Write by day. Wake to a bloom." stays unchanged, with no softening line.
  Conditions (plan, tending switched on, nothing new to notice) belong in plain terms
  lower on the page or in terms of service, not in the headline.
- Privacy is the largest open concern. Research how comparable journaling and document
  products protect private writing while still running AI inference, what Supabase can
  offer (dedicated or private deployment), and the options for Slow Garden. Research
  only; no vendor or architecture is chosen by this entry.
- Deletion: build in-app deletion next.
- First run: two paths with no required onboarding, "seed packs" (suggested starting
  topics) and "plant your own" (a blank page). Optional background the person offers
  may later inform suggested topics; that later step is not decided here.
- Activation: run the AI activation runbook for Kyle's own garden under supervision,
  in parallel with continued product work. Each hosted step keeps its go/no-go.
- Platform: the product must be mobile-first, with a fast track to the App Store, even
  if that needs a refactor toward a codebase better aligned between phone and desktop.
  The approach requires its own architecture decision record before any framework is
  installed.

## D-025: Wave 2 choices made under the owner working agreement

- Date: 2026-11-16
- Status: Decided by product review under the working agreement in `AGENTS.md`;
  reversible by Kyle from use.
- Phone navigation: a bottom tab bar (Meadow, Pages, Write, Returns, More) with the
  depth trail pinned at the top; Write is one tap from anywhere. Desktop keeps the
  top bar. See `design/MOBILE_FIRST_AUDIT_2026-11-16.md`.
- App Store path: ADR-009's recommendation is adopted in stages. Stage 1, a
  client-side data layer on the hosted web app, starts now and needs no framework.
  Installing Capacitor waits for two inputs from Kyle: Apple Developer Program
  enrolment and a real-iPhone check of the meadow's smoothness.
- Deletion is immediate, with no 30-day tombstone window. This departs from the
  threat model's retention baseline and is chosen for the single-owner dogfood stage
  because export exists and recovery adds a second copy to protect. Revisit before
  any external account exists. Account deletion requires a sign-in from the last ten
  minutes.
- Deletion ships behind `GARDEN_DELETION_ENABLED` (off) until the migration
  `20261116010931_in_app_deletion.sql` is applied to the hosted project.
- Activation: not ready. Remaining before nightly tending on Kyle's garden: an
  evaluation receipt with a pinned model, an owner-only guard on pass creation, and a
  decision on moving the worker off the batch route, which the privacy research
  reports is not eligible for zero data retention.

## D-026: Database is the authority for rules and switches

- Date: 2026-11-16
- Status: Decided under the owner working agreement; reversible by Kyle. Implemented in
  migrations `20261116010931` through `20261116041903`, none yet applied to the hosted
  project.
- Rules live in the database. Input rules that were enforced only in server code
  (non-blank names, titles and bodies using the same definition as the client; bloom
  corrections require text; no new writing into archived topics or gardens; import
  caps of 500 entries and 1 MiB of text; `created_at` writable only through import)
  are enforced by constraints, triggers and RPCs, so the server path and the browser
  path of the client data layer cannot diverge. Writing into an archived garden,
  which the server used to allow, is now refused.
- Deletion needs two switches. `GARDEN_DELETION_ENABLED` in the web app and a
  database deployment switch (default off) must both allow it. The database switch is
  the authority; the web flag only hides controls. This supersedes D-025's description
  of deletion as gated by the environment flag alone.
- Tending needs three things: `private.ai_runtime.enabled`, the caller's tenant on
  `private.ai_tenants`, and `GARDEN_AI_ENABLED` for the web controls. An empty
  allowlist means nothing runs.
- Capabilities are read through `garden_capabilities()`, which reports only the
  caller's own availability.
- The worker secret never enters the database. Scheduled ticks carry single-use,
  two-minute tokens. Residual: the scheduling extension's own grants cannot be revoked
  from a migration, so a role with SQL access could read an unused tick token or a
  content-free response.
- Provider transport is selectable (`batch` default, `sync` available). The runbook
  recommends `sync` for retention reasons; that recommendation rests on
  search-summary evidence and should be re-read first-party before it is chosen.
- Deploy order: the web app is deployed before `20261116041903` is applied.
- Revisit when: any external account exists, the browser path becomes the default, or
  a hosted advisor flags the SECURITY DEFINER functions.

## D-027: Workspace runs on the data store; browser mode stays behind a flag

- Date: 2026-11-16
- Status: Decided under the owner working agreement; reversible by Kyle.
- Every data call in the web client goes through `GardenStore`. The default
  (`NEXT_PUBLIC_GARDEN_STORE` unset) is the server-action store and behaves as
  before. Browser mode loads and writes through Supabase from the browser under RLS
  and is not enabled anywhere.
- In browser mode, sessions use the same script-readable cookies server mode already
  uses, so token exposure to script is unchanged by the mode; hardening that is a
  separate decision (see `architecture/PRIVACY_ARCHITECTURE_OPTIONS.md`).
- Browser mode becomes the default only after the pending migrations are applied on
  the hosted project, two-user RLS has been exercised through the browser, and the
  static-export blockers recorded in
  `operations/CLIENT_DATA_LAYER_STAGE2_2026-11-16.md` are removed.

## D-028: Three blooms per garden per night, shared across topics

- Date: 2026-11-16
- Status: Decided under the owner working agreement; reversible by Kyle. Implemented
  in `20261116061751_tending_followups.sql`, not yet applied to the hosted project.
- Context: the pre-apply review found the three-bloom cap was enforced per pass. Two
  tended topics in one garden published six blooms in one night.
- Decision: a tending cycle is one garden on one night, by the account's local date.
  At most three blooms publish per cycle. Shares are fixed when the night's passes are
  created: one pass gets three; two get two and one, the scope with more new writing
  first; three or more get one each; unused shares are not handed on. Within a pass,
  blooms publish in a fixed order by kind (echo, pattern, change, tension, connection,
  question), then by how many revisions they cite. The model never chooses. A
  per-garden, per-night counter locked at publish is the backstop. Withheld counts are
  recorded without content.
- An invited (manual) pass is its own cycle with its own cap of three, because the
  person asked for it.
- Known limit: a scope of more than twenty cross-connected topics is skipped by
  nightly tending, with a note.
- Known limit: with four or more tended scopes in one garden, the fourth and later
  scopes get a share of zero. Each is still budgeted and sent to the provider, shows
  "No new reflection", and publishes its marks. Provider cost is spent on a pass that
  cannot publish a bloom.
- Revisit when: dogfooding shows the fixed sharing starves a topic that deserved a
  bloom, invited and nightly returns on the same day feel like too much, or a garden
  has four or more tended scopes (skip or rotate the zero-share passes rather than
  paying for them).

## D-029: The server confirms every session with the auth service

- Date: 2026-11-16
- Status: Decided under the owner working agreement; reversible by Kyle.
- Context: verification found that after "Sign out on all devices" a copied cookie
  still opened the garden until its access token expired (up to an hour), because
  the server trusted the token locally.
- Decision: server pages, actions and routes confirm the session with the auth
  service once per request. A globally signed-out session is refused on its next
  server request. Cost: one auth round trip per request.
- Known limit: the data API still honours a copied access token until it expires.
  Browser-store mode and direct API use are therefore not covered. Closing that
  needs a database rule that checks the session, or a shorter token lifetime; both
  are hosted changes. Settings copy states the limit per mode.
- Revisit when: the browser data path becomes the default (ADR-009 stage 3), or
  before any external person has an account.

## D-030: The resting meadow is painted once and animated only by the compositor

- Date: 2026-11-16
- Status: Decided under the owner working agreement; reversible by Kyle.
- Context: verification measured the still meadow keeping the main thread 85 to 96 %
  busy on a 4x-throttled phone profile. The app is mobile-first and headed for an
  App Store shell, where idle battery cost matters.
- Decision: the atmosphere layer draws once and on camera moves only. Ambient motion
  is transform and opacity in CSS, pauses when the scene is hidden or offscreen, and
  stops under reduced motion. This narrows ADR-007's "canvas atmosphere layer for
  grass, wind, pollen": mid-distance grass no longer ripples.
- Evidence: dev-server, 4x throttle, 390 wide: 82.9 % to 5.1 % (tended scene),
  90.2 % to 5.8 % (hundred thoughts). Drag budgets not re-measured on a production
  build.
- Revisit when: Kyle finds the meadow too still on his phone.

## D-031: Static export behind a build switch (ADR-009 stage 3)

- Date: 2026-11-16
- Status: Decided under the owner working agreement; reversible by Kyle. ADR-009
  itself remains proposed until Kyle accepts it.
- Decision: `GARDEN_STATIC_EXPORT=1` builds a static export with no Next server.
  Only files named `*.static.tsx` are routes in that build, and the hosted build
  never sees them. The export always uses the browser data store, keeps the session
  in browser storage, and carries its content security policy in the document.
  Unset, the hosted build is unchanged.
- Departures from ADR-009 as written: the landing page is included in the export;
  the in-document policy cannot carry `frame-ancestors`, so framing must be refused
  by the host or the shell.
- Known limits: D-029's gap (a copied access token works against the data API until
  it expires) applies to the whole static target. Headers a document cannot carry
  (HSTS, nosniff, permissions, cross-origin policies) depend on the host or shell.
  File download by blob will not work in an iOS web view and needs a native share
  path. Not run in WebKit, on iOS, or inside any shell.
- Revisit when: the Capacitor shell is started (needs Apple Developer enrolment and
  a bundle id), or before the static target is given to anyone but Kyle.

## D-032: Roadmap regroomed; PI-1 puts owner activation and a four-week verdict first

- Date: 2026-12-03
- Status: Decided by product review under the owner working agreement; reversible by
  Kyle. Nothing owner-only is decided here.
- Context: a grooming review found the roadmap stopped at November 4 and missed PRs
  #31 to #42; every September initiative still showed as unchecked although merged;
  three finished tracks (tending, deletion, the browser data path and static export)
  sat behind switches waiting on the owner; none of the twelve research questions was
  closed; and nightly tending had never run, so the product's central question
  (K-001) was untested. A read-only check of the hosted project found all 14
  migrations applied, where the repository's records say seven are pending. See the
  [hosted state receipt](operations/HOSTED_STATE_2026-12-03.md).
- Decision:
  - The roadmap is rewritten around current state, one program increment and a
    prioritised backlog. The previous roadmap is preserved at
    [archive/ROADMAP_THROUGH_2026-11.md](archive/ROADMAP_THROUGH_2026-11.md); its
    unchecked boxes were not re-evaluated one by one.
  - PI-1, "First light": an evaluation receipt, hosted activation for the owner's
    tenant, four weeks of nightly tending with a weekly record, and a verdict against
    the brief's success definition and the framing's stop conditions. Real phone
    checks and switching deletion on ride along.
  - A freeze on new surfaces, polish, growth lanes, pricing and pilot preparation
    until that verdict, apart from fixes found in daily use.
  - Real hosted tending on the owner's writing, with a blind weekly-summary baseline
    in weeks 2 and 4, substitutes for the Wizard-of-Oz batch study in the archived
    H1.3 and is run together with the archived H2.4 dogfood.
  - The September wave is closed as a wave. Each initiative's unproven residue is
    carried by a named backlog item. Initiative 10 is superseded by the November 4
    first-entry recovery and the seed-pack first run. Initiative 1 is accepted as
    closed with non-English locale rendering unverified.
  - The native SwiftUI client stays a preserved prototype and is not on the backlog.
    If there is an App Store app, it is the web build in a shell, and only once
    ADR-009 is accepted.
  - App Store submission, the private pilot, privacy architecture beyond the current
    hardened-plaintext option, and pricing are PI-2 candidates, conditional on the
    verdict.
- Not decided here: any activation go or no-go, provider spend, the ten runbook owner
  decisions, ADR-009, Apple Developer enrolment, repository visibility and licence.
  The roadmap's owner decision queue lists them in blocking order.
- Revisit when: the verdict is recorded; the evaluation receipt fails twice; or Kyle
  reorders the increment from use.
