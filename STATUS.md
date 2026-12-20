# Backend Status

Updated: 2026-12-20. Earlier chronological evidence is archived.

## Frontend staging coordination (2026-12-20)

The owner confirmed readiness to stage the frontend release. The frontend
candidate is being prepared on `codex/staging-candidate`; its exact pushed HEAD
SHA and Preview deployment must be recorded. The backend runtime source for
contract review is `ce53f53`. This frontend release uses the existing API and
does not require a backend release or migration. Backend documentation is being
prepared in a separate `codex/staging-candidate` branch.

Local API health on port 3000 and through the frontend proxy on port 8080
returned HTTP 200. The four backend documentation tests passed on Node 26.13.0.
That CLI version identifies the documentation test runner. The API runtime
and the hosted Passenger, CLI and cron versions are separate evidence.
For Preview, record the effective API origin and use the agreed environment
for authenticated acceptance. See [integration](docs/FRONTEND-INTEGRATION.md#frontend-staging)
and the frontend `STATUS.md` for the candidate and Preview evidence.


## Source and evidence

| Evidence class | Observation |
| --- | --- |
| LOCAL SOURCE | main ce53f53 at documentation audit start; local origin/main tracking matches; no remote fetch performed |
| OWNER-REPORTED | ce53f53 deployed, migrations 014/015 and preflight cutover completed; health, login, dashboard and old public cards normal |
| OWNER-REPORTED | Confirmed Starter recovery worked; real Duitku production Starter→Basic payment succeeded |
| HISTORICAL LOCAL QA | Last identity entry: 262 total, 261 passed, 0 failed, 1 gated DB suite skipped; focused 35/35; isolated DB compatibility 22/22; details in history |
| NOT VERIFIED THIS TASK | Current hosted HEAD, runtime/cron parity, database, authenticated browser, mail delivery, callback and external gateway |

The owner's later deployment confirmation supersedes the older NOT live snapshot
as reported status, not as independent agent verification. Do not rerun migrations,
cutover or legacy review based on that old snapshot. No new runtime/payment change
is approved by this documentation task.

## Open coordination issue: hosting runtime evidence

package.json supports >=22.18 <23 OR >=24.21 <25. The existing
scripts/hosting-preflight.ts accepts ONLY Node 24 >=24.21.
Older hosting baseline says 24.21.0; later owner panel evidence says 22.23.3.
This is a source/evidence mismatch, not proof of the current hosted runtime.
No code/test was changed to conceal it. Next backend operations task must verify
CLI/Passenger/cron versions read-only, then propose a separately approved decision
on runtime or preflight policy. Do not switch hosting versions from documentation alone.

## Documentation consolidation (ADR-013)

Markdown only in both repositories, preserving code/config/tests and deployment.
Entry points now route to domain authorities. Old status, migration/provider
adoption notes and completed prompts retain dates in non-authoritative history.
[Documentation QA](docs/DOCUMENTATION-QA.md) records this task's checks.

## Next safe handover

- Frontend STATUS owns the current staging handover. The historical FE-D-047
  browser run was followed by passing local mock coverage. Preview acceptance
  remains a separate check against the release candidate.
- Keep identity legacy holds and migration 014/015 evidence; review any individual
  legacy identity only through the authorized runbook and explicit approval.
- No production DB/email/payment/hosting operations were run for documentation QA.
- Current browser/provider/scanner/SMTP certification is not inferred from mocks.

## Handover fields

Task/date/approved scope; active ADR and API contract; FE/BE commit pair; local,
remote and deployed evidence separately; migration dependencies (not execution
permission); endpoints/error codes/auth changes; QA commands/environment/counts;
open risk, next safe action, and permissions required. Never include credentials.

## History

[Full previous STATUS](docs/history/2026-10-21-status-before-consolidation.md)
preserves dated commands, local DB evidence, old deployment gates and earlier
hosting observations. [History index](docs/history/README.md).
