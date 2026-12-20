# Backend Security Policy

Policy consolidated: 2026-10-21; no runtime changes.

Current policy is below. [Remediation history](docs/SECURITY-REMEDIATION.md)
retains the dated audit; it is not production penetration-test certification.

- Never commit or print `.env`, credentials, JWT keys, cookies, OTPs, payment
  tokens, Starter management tokens, database dumps, or user files.
- Authentication secrets stay in Secure HttpOnly cookies; unsafe
  cookie-authenticated requests require session-bound CSRF.
- CORS is an exact origin allowlist with credentials; wildcard origins are
  forbidden.
- Browser plan, role, payment state, slug ownership, file path, and WhatsApp URL
  are never authoritative.
- Starter slugs contain only seven random ASCII letters and no personal data.
- QR contains only the canonical public URL and errors expose no internal path,
  stack, SQL, or private record.
- Database tests may target only a separately guarded `*_test` database.
- Private API requests validate the active database session, not only the JWT.
- Generic table administration is read-only; sensitive columns cannot be
  returned, searched, filtered, sorted or mutated through that surface.
- Email change requires current password and recent authentication; changing it
  revokes sessions, reset tokens and OTPs. Reset email links use fragments.
- Document signature checks are not malware scans. Resume files require a
  completed antivirus scan before use; unavailable scanners fail closed.
- Migration requires verified target identity and a successful local backup;
  destructive migration or seed is prohibited without explicit approval.

## Active client/security contracts

- Missing/invalid/revoked session: 401 `AUTH_REQUIRED`; authenticated invalid
  CSRF: 403 `CSRF_INVALID`. Standard 422 validation envelope unchanged.
- Valid authorized generic admin writes: 405 `RESOURCE_READ_ONLY`. Checks before
  that may produce 401/403. Catalog columns advertise no writable fields.
- Public health retains 200/503 and standard envelope, but data contains only
  `{ status: 'healthy' }` or `{ status: 'unhealthy' }`.
- `PUT /api/v1/me`: `{ email, currentPassword }`. Requires CSRF and login within
  15 minutes. Wrong current password: 401 `INVALID_CREDENTIALS`; absent field:
  422. Email change invalidates all sessions and existing reset/OTP credentials;
  success remains 200 with user DTO (no hash/password). Re-verify and sign in.
- Reset mail URL: `/reset-password/#token=<opaque>`. API reset JSON unchanged.
  Obsolete-recipient jobs terminate with `RECIPIENT_CHANGED`, without SMTP send
  or a false successful-delivery log; existing stale-job recovery is preserved.
- Resume upload: 503 `RESUME_SCANNER_UNAVAILABLE` if no configured scanner,
  503 `RESUME_SCANNER_BUSY` if scan capacity occupied, 422 `RESUME_FILE_UNSAFE`
  for rejected documents. Quarantined temporary files are removed on failure;
  no clean DB record/submission is made until scanning succeeds.
- Auth overload: 503 `AUTH_BUSY`; limits: 429 `RATE_LIMITED`. No automatic
  retry of create, payment, email change, or other non-idempotent mutations.


## Coordinated operational gates

- Client reset fragment handling must be compatible before a changed mail worker
  is released; tokens stay in memory/body, never query/log/storage.
- TRUST_PROXY_HOPS needs verified proxy topology, no trust-all or blind value 1.
- Resume upload/release/download require CLEAN_ANTIVIRUS; CLEAN_SIGNATURE_ONLY is
  not safe. No scanner means unavailable, not success. Legacy files need controlled
  re-upload/scan, never automatic clean-status backfill.
- Verify hosting resource constraints, ClamAV executable/signatures and per-process
  password-hash concurrency under separately approved staging/operator checks.
- Cookie/CORS/CSRF, revocation, ownership and role behavior require browser/server
  evidence; mocks are not live certification. Public health exposes status only.
- Refund/entitlement rules are owned by [payments](docs/DUITKU-PAYMENTS.md#refund-policy-and-limits).
- Identity/recovery invariants are owned by [card email identity](docs/CARD-EMAIL-IDENTITY.md).
- Operational steps and current version mismatch are in [hosting](docs/HOSTING.md).
