# Hosted state receipt — December 3, 2026

Read-only check of the hosted Supabase project through the scoped connector, made
while grooming the roadmap (D-032). Catalog, configuration and count reads only: no
note bodies, bloom prose, email addresses or other tenant content were read. Nothing
was changed. Read at 2026-12-04 07:17 UTC (the evening of December 3, US time).

## What the hosted project shows

| Item | Hosted state | What the repository records said |
|---|---|---|
| Migrations | All 14 committed migrations are applied, through `20261116080454_tending_lock_and_cycle_fixes`. | "Seven migrations now apply together… None is applied" ([delivery record](DELIVERY_2026-11-16.md), addendum); "No hosted Supabase changes" ([PR 42 remediation](PR42_REMEDIATION_2026-11-18.md)). |
| Extensions | `pg_cron` 1.6.4 and `pg_net` 0.20.4 installed; `supabase_vault` installed. | Not installed as of November 1. |
| Scheduled jobs | `slow-garden-worker` (every 5 minutes), `slow-garden-nightly` (hourly at :07), `slow-garden-cron-prune` (daily). All active; every run in the last seven days succeeded (2,016, 168 and 7 runs). | Scheduling "not live". |
| `private.ai_runtime` | `enabled` false, `nightly_enabled` false, `model` null, `workflow_version` `connect-v2-unapproved`, `transport` `batch`, `reasoning_effort` null, soft cap 1,000 cents, hard cap 1,500 cents, `approved_at` null. | Matches: runtime off. |
| `private.ai_tenants` | Empty. | Matches: nothing can run. |
| `private.deployment_switches` | `deletion_enabled` false; row stamped 2026-11-16 08:02 UTC. | Matches: deletion off. |
| Vault | No secrets stored. | Worker URL not yet stored (runbook 2.6 not done). |
| Passes | Two on record, both complete: one `nightly` (latest November 2) and one `manual` (latest November 16). One tenant has passes. | One supervised run on November 2. |

So the schema is at the head of `main`, the scheduler is ticking, and every switch
that would let tending or deletion do anything is off. The ticks are inert.

## What this does and does not establish

- The seven November 16 migrations were applied at some point on or after
  2026-11-16 08:02 UTC (the switch row's timestamp; the seventh migration's own
  filename is two minutes later, so there were at least two sittings). **No receipt
  for that apply exists in the repository.** The pre-checks in the
  [hosted apply checklist](HOSTED_APPLY_CHECKLIST.md) (backup or point-in-time
  recovery point, advisors, rollback-only canary) have no recorded outcome. Kyle
  should confirm who applied them and whether a recovery point was taken.
- Not checked: whether the `garden-worker` Edge Function is deployed (the scoped
  connector has no function listing; the empty Vault suggests the worker URL step was
  never done), the deployed value of `GARDEN_AI_ENABLED` and
  `GARDEN_DELETION_ENABLED` in Vercel, provider key location, RLS behaviour as
  deployed, and anything through a browser.
- The `manual` pass dated November 16 was not investigated. It may be an older pass
  re-stamped by the cycle backfill in the seventh migration.

## Security advisors (hosted, same read)

| Finding | Level | Disposition |
|---|---|---|
| `private.run_nightly_enqueue` has a role-mutable `search_path` ([lint 0011](https://supabase.com/docs/guides/database/database-linter?lint=0011_function_search_path_mutable)) | Warn | Fix in a migration before nightly tending is enabled. Roadmap B-05. |
| Eight `SECURITY DEFINER` functions callable by signed-in users: `delete_account`, `delete_entry`, `delete_garden`, `delete_plot`, `delete_seed`, `deletion_preview`, `garden_capabilities`, `import_thought` ([lint 0029](https://supabase.com/docs/guides/database/database-linter?lint=0029_authenticated_security_definer_function_executable)) | Warn | By design (D-026), and D-026 names "a hosted advisor flags the SECURITY DEFINER functions" as a revisit trigger. That trigger has now fired; record an accept or change per function. Roadmap B-05. |
| Leaked-password protection disabled ([guide](https://supabase.com/docs/guides/auth/password-security#password-strength-and-leaked-password-protection)) | Warn | Sign-in is by emailed code; confirm no password path is enabled, then accept or enable. Roadmap B-05. |

Performance and health advisors were not read.

## Also verified outside Supabase

- `main` and `origin/main` are both at `9aa7c75`. CI passed on that commit
  (2026-11-19). GitHub records a production deployment of the same commit.
- The repository is public and has no licence file. The archived roadmap's open task
  "Decide license and repository visibility before any remote is created" was never
  closed. Owner decision; see the roadmap's decision queue.
- No analytics, error-reporting or tracking dependency exists in `applications/web`.
