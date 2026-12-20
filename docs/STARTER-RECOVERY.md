# Starter recovery by verified email

2026-10-17 security update: ADR-012 / CARD-EMAIL-IDENTITY.md supersedes matching
against mutable contact.email. Recovery now uses immutable registration identity;
unreviewed legacy rows are not auto-backfilled or auto-claimed. Publication remains
anonymous and instant. See the separate migration/deployment gates before rollout.
Migration 015 excludes snapshot legacy emails from new creation without assigning
ownership. Valid legacy signup-context/management claim with unknown identity
returns CARD_EMAIL_IDENTITY_REVIEW_REQUIRED; verified recovery does not silently
fall back to editable contact email. Empty candidates can require support review.
This does not restrict another email's first publication or revoke existing owners.

## Historical local QA evidence (2026-10-04; not current deployment state)

Focused Starter HTTP/service/email/OpenAPI: 17/17 passed. npm run qa: typecheck
passed, 245 tests total, 244 passed, 0 failed, 1 DB suite skipped; npm audit 0
vulnerabilities. npm run test:db separately: 3 tests/subtests passed on explicit
local krtnmdgtlv2_test, including recovery concurrency and OTP/login without auto
ownership. git diff --check clean. No production changes, real mail or deployment.
Payment integration fixtures were updated to respect the pre-existing sandbox
allowlist; runtime payment rules unchanged. This snapshot does not describe current hosting; see ../STATUS.md for later owner reports.

Local implementation, 2026-10-04. Not deployment evidence. No automatic claim on
registration, OTP, login, listing, or dashboard navigation. Existing management
credential claim remains a separate explicit path, subject to ADR-012 verified
identity and legacy-review checks; publicId alone is never authorization.

## Endpoints (base /api/v1)

- GET /starter/claim-candidates?limit=20&offset=0: active session, active account,
  verified email. No request body/email/userId. Limit 1..20, offset 0..1000, strict
  query keys. Rate limit 30/minute per user. Cache-Control: no-store.
- POST /starter/claim-candidates/{publicId}/claim: active session + normal session
  X-CSRF-Token (not starter CSRF), strict JSON {"confirm":true}, UUID path.
  Rate limit 10/minute per user. Cache-Control: no-store. HTTP 200 on first claim
  and same-owner replay. Requires explicit user action; never automatically POST.

Listing data: {items:[{publicId,displayName,slug,createdAt}],limit,offset,hasMore}.
Claim data: {card:{publicId,displayName,slug,createdAt},alreadyOwned:false}.
Same-owner retry returns alreadyOwned:true without another ownership/audit write.
Responses use {success:true,message,data}. Dates are ISO timestamps in HTTP.
No contact email/details, numeric IDs, management credentials/hashes are returned.

Eligibility: proven immutable registration email matches the active verified
account email after trim and lowercase only. Mutable contact email is NOT a
recovery identity. Unknown/held legacy identities require support review, not fallback. Dots/plus-tags are preserved. Card is Starter, unowned,
non-deleted, status draft/published. User/card rows are rechecked under transaction
locks. Existing one non-deleted card per account rule is preserved. Unique active
owner constraint also guards concurrent card creation. Ownership update, credential
revocation and minimal audit commit or rollback together.

Errors: 401 AUTH_REQUIRED (missing/expired/revoked session or inactive user);
403 EMAIL_VERIFICATION_REQUIRED; 403 CSRF_INVALID;
404 STARTER_NOT_ELIGIBLE (missing card, wrong email/plan or unavailable status);
409 STARTER_ALREADY_OWNED (matching-email card owned by another user);
409 PLAN_LIMIT_REACHED; 422 VALIDATION_ERROR; 429 RATE_LIMITED.
Error responses do not disclose owner identity/email or database details.

## Frontend handover

After verified login, explicitly fetch candidates. Show names, slug and date for
selection and confirmation. Multiple candidates are possible; never auto-select
and claim. Empty list is possible and does not prove no legacy card exists; always retain support. Follow hasMore/offset, never cache across accounts.
On user confirmation POST confirm:true with credentials:include and session CSRF.
After HTTP 200 reload /cards and dashboard; same-owner replay is success.
On ownership/plan 409 reload cards/candidates and explain the conflict; never delete
cards automatically. CARD_EMAIL_IDENTITY_REVIEW_REQUIRED goes to support, not
cookie reset, create retry or automatic claim. On 403 email verification required offer verification. No automatic
mutation retry. Management link remains an alternative. Do not weaken existing
/starter/cards/{publicId}/claim to publicId-only.
Clear stale management state on success. Backend clears starter_manage and
starter_csrf_token cookies, preserving normal authentication/CSRF cookies.

The original ADR-011 recovery addition required no migration; active ADR-012 identity
behavior depends on migrations 014/015 and its controlled cutover. Do not rerun these
from a recovery task. See [identity](CARD-EMAIL-IDENTITY.md) and [current status](../STATUS.md).
[OpenAPI](STARTER-RECOVERY.openapi.json) covers the module. Query-performance review
must use the current immutable-identity lookup, not the retired contact-email scan.
