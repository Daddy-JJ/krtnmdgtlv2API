# Backend AI Context

KartuNamaDigital backend: Node.js 22/24 LTS + Express 5, TypeScript and MySQL/MariaDB.
Canonical workspace: C:\xampp\htdocs\krtnmdgtlv2API.
Frontend is a separate static application in C:\xampp\htdocs\krtnmddgtlv2FE-SOT.

Start with [STATUS](STATUS.md) and [SOT-MANIFEST](SOT-MANIFEST.md). Runtime support
comes from package.json, actual hosting evidence from docs/HOSTING.md. Do not
assume a supported version equals the deployed Passenger/cron version.

## Stable boundaries

- Tier rules are backend-enforced: Starter/Basic/Pro. Frontend displays, never grants.
- First Starter publication is anonymous/immediate. Creation identity is immutable
  registration email, not mutable card contact email. One email/one card.
- Verified account + explicit claim is required for editing; use PUT /cards/{publicId}.
  No automatic claim after registration/OTP/login. Legacy review routes to support.
- Migrations 014/015 preserve legacy rows/holds; no automatic identity backfill,
  owner reassignment, merge, deletion or email-slot reuse.
- Duitku POP redirect only. Checkout uses server prices, session/CSRF, UUID
  idempotency, owned payment reads and bounded manual reconcile. Browser return
  query does not activate benefits. Paid state is backend-authoritative.
- Restricted sandbox shares production database by owner decision; allowlist stays
  backend-only. Sandbox benefits affect dummy cards/subscriptions.
- Generic admin data is read-only; operational domain permissions still apply.
- WhatsApp spans all tiers; Resume source DOCX/10 MB needs authorized antivirus scan.
- Email templates and queue are separate responsibilities. Workers send real mail;
  mock/unit results are not inbox or provider certification.

## Navigation

src/modules/ holds domain services/routes/repositories; src/shared/ holds transport,
security and DB primitives. database/migrations/ is append-only. app.js and
passenger.cjs are startup adapters, not alternative applications. PHP/Laravel and
Endroid QR are historical, superseded technologies.
Use [frontend integration](docs/FRONTEND-INTEGRATION.md) for consumer coordination,
[development](docs/DEVELOPMENT.md) for local commands, and
[hosting](docs/HOSTING.md) for separately approved operations.
