# Backend Status

Updated: 2026-12-20. Earlier chronological evidence is archived.

## Frontend production coordination (2026-12-20)

The owner authorized the frontend candidate for production. Frontend runtime
revision `bebfc92b15d828253a35ddfae27810692459ea33` was pushed to GitHub
`main`; Vercel reported completed deployment `7DUURSVNucP1fbWDNShmX7L4sA8i`.
Public routes and direct/proxied API health passed. Backend `main` first
received the documentation commit
`6400853c2bd4f0f3fa0d4a08463191bc15328b08` and then this Markdown-only
payment setup review. Use `git rev-parse HEAD` for the latest documentation
commit. Backend runtime source is unchanged from `ce53f53`; hosted backend SHA
is unverified. No backend release or migration was required for the frontend
source promotion.

Local API health on port 3000 and through the frontend proxy on port 8080
returned HTTP 200. The four backend documentation tests passed on Node 26.13.0.
That CLI version identifies the documentation test runner. The API runtime
and the hosted Passenger, CLI and cron versions are separate evidence.
Authenticated frontend acceptance, effective browser API origin, gateway callback,
real mail and payment outcomes remain unverified in this promotion. See
[integration](docs/FRONTEND-INTEGRATION.md#frontend-staging) and the frontend
`STATUS.md` for release evidence. A read-only payment setup review found the
gateway source uses Duitku's current HMAC-SHA256 create, callback and status
signatures; 12 local gateway tests passed. Hosted merchant settings and callback
delivery have not been inspected or changed.


## Source and evidence

| Evidence class | Observation |
| --- | --- |
| LOCAL SOURCE | Runtime parent `ce53f53`; documentation release began at `6400853` and includes this follow-up on `main` |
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
