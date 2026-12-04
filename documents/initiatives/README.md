# Initiative records

One record per initiative from an [initiative wave](../operations/INITIATIVE_WAVE_2026-09.md).
Each file follows the [feature brief template](../templates/FEATURE_BRIEF_TEMPLATE.md) and
adds two sections:

- **Implementation receipt:** what was built, how it was verified, and what was not verified.
- **Follow-ups:** gaps, proposed decisions, and any migration or hosted change proposed but not applied.

Naming: `<NN>-<slug>.md`, matching the wave table. Status language follows
[documents/README.md](../README.md). A merged pull request is intermediate state; an
initiative is complete only when its acceptance evidence exists.

## November 4, 2026 growth wave

[Delivery plan and release evidence](../operations/GROWTH_DELIVERY_2026-11-04.md).
Five parallel lanes target trustworthy activation and voluntary return without
adding tracking or treating implementation as measured commercial impact.

- [G1: Positioning](growth-20261104/G1-positioning.md)
- [G2: First-entry recovery](growth-20261104/G2-onboarding.md)
- [G3: Import reliability](growth-20261104/G3-import.md)
- [G4: Tending transparency](growth-20261104/G4-tending-transparency.md)
- [G5: Resume recent writing](growth-20261104/G5-resume.md)

## September 2026 wave

Closed as a wave on 2026-12-03 (D-032): what each initiative left unproven is carried
by a named backlog item in the [roadmap](../ROADMAP.md), and initiative 10 is superseded.
The table below is the September 27 status, kept as history.

Status as of September 27: all listed PRs merged. Main CI passed on
`db83d5a`; [reconciliation and next priorities](../operations/RECONCILIATION_2026-09-27.md)
separate that result from remaining acceptance gates.

| # | Record | PR | Status |
|---|---|---|---|
| 1 | [`01-test-foundation.md`](01-test-foundation.md) | [#14](https://github.com/kyle-matthies/slow-garden/pull/14) | In progress; merged September 11; acceptance gates tracked in record |
| 2 | [`02-durable-writing.md`](02-durable-writing.md) | [#13](https://github.com/kyle-matthies/slow-garden/pull/13) | In progress; merged September 11; acceptance gates tracked in record |
| 3 | [`03-return-cabinet.md`](03-return-cabinet.md) | [#15](https://github.com/kyle-matthies/slow-garden/pull/15) | In progress; merged September 11; acceptance gates tracked in record |
| 4 | [`04-evaluation-corpus.md`](04-evaluation-corpus.md) | [#8](https://github.com/kyle-matthies/slow-garden/pull/8) | In progress; merged September 11; acceptance gates tracked in record |
| 5 | [`05-activation-readiness.md`](05-activation-readiness.md) | [#10](https://github.com/kyle-matthies/slow-garden/pull/10) | In progress; merged September 11; acceptance gates tracked in record |
| 6 | [`06-import-portability.md`](06-import-portability.md) | [#9](https://github.com/kyle-matthies/slow-garden/pull/9) | In progress; merged September 11; acceptance gates tracked in record |
| 7 | [`07-chronology-search.md`](07-chronology-search.md) | [#12](https://github.com/kyle-matthies/slow-garden/pull/12) | In progress; merged September 11; acceptance gates tracked in record |
| 8 | [`08-accessibility-mobile.md`](08-accessibility-mobile.md) | [#16](https://github.com/kyle-matthies/slow-garden/pull/16) | In progress; merged September 11; acceptance gates tracked in record |
| 9 | [`09-security-hardening.md`](09-security-hardening.md) | [#11](https://github.com/kyle-matthies/slow-garden/pull/11) | In progress; merged September 11; acceptance gates tracked in record |
| 10 | [`10-first-run-onboarding.md`](10-first-run-onboarding.md) | [#7](https://github.com/kyle-matthies/slow-garden/pull/7) | In progress; merged September 11; acceptance gates tracked in record |

Record files landed with their initiative PRs. Original implementation receipts below
the current status in each record remain dated pre-merge history.
