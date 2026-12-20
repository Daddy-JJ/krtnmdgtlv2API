# Agent instructions — backend

## Read order and authority

Read [AI_CONTEXT](AI_CONTEXT.md) and [STATUS](STATUS.md), then use
[SOT-MANIFEST](SOT-MANIFEST.md) to select the active domain contract and runbook.
Inspect existing code/tests before editing. Root governance and listed domain docs
are canonical. docs/history/ is dated evidence, not active instruction.
Past approvals in logs do not authorize new operations.

## Scope and invariants

- This is the backend repository; frontend changes require a separate scoped task.
  The 2026-10-21 approved cross-repository cleanup is Markdown-only.
- No commit/push, deployment, hosting changes, live calls that mutate state,
  real email/payment, migration, seed, cleanup or rollback without task-local approval.
- Never print or store secrets, cookies, OTPs, merchant signatures, private payloads,
  user files or database dumps in logs, documentation or Git.
- One immutable registration email per card. First anonymous Starter publishes
  immediately, no Login/OTP prerequisite. Edit requires verified ownership and
  explicit claim; management credential alone does not permit editing.
- Preserve legacy identity holds and existing owners. No automatic backfill,
  duplicate winner, merge, delete, transfer or reopening an email reservation.
- Duitku POP redirect is the only active provider. Backend owns all payment/
  entitlement decisions. Sandbox shares the database and uses a backend allowlist;
  production is not restricted by the sandbox allowlist.
- Generic admin data is read-only; domain operational endpoints retain permission,
  ownership and state checks. WhatsApp is available across tiers; logo is separate.
- Auth requires active database session authority, cookie/CSRF, exact CORS and
  fail-closed errors. No weakening controls to make a test pass.

## Work protocol

Before changes: state phase/scope/file list/acceptance, check Git status, preserve
existing changes, and distinguish decisions from implementation and dated evidence.
Use existing services/repositories/ports; do not invent a parallel payment/auth system.
Update the domain authority, consumer handover and regression tests for API changes.
Preserve ADR IDs and mark partial supersession. If code conflicts with policy,
report it; documentation approval never authorizes a runtime repair.

Migrations are append-only. Applied 014/015 must not be rerun/reverted casually.
An operational runbook is not permission to execute it. Verify exact database/
environment and backup/approval before any authorized mutation.
DB suites may recreate only an explicitly isolated guarded *_test target.
qa:crud/contracts:generate read DB and write generated files; workers can send real
email. Never run them as incidental documentation QA.

After changes: run risk-appropriate checks, report PASS/FAIL/SKIPPED/NOT VERIFIED
with environment and counts, then update STATUS handover fields.
Documentation-only tasks must leave every tracked non-Markdown file unchanged.
Use focused documentation tests without loading production configuration or DB.
No release is implied by a successful local test.

## Cross-repository handover

docs/FRONTEND-INTEGRATION.md is the backend integration entrypoint. State backend
commit, endpoint/body/error/auth changes, matching frontend consumer, migration/
deployment dependency, QA evidence, next action and separate approvals required.
If frontend context is unavailable, request its versioned contract; do not guess.
