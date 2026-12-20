# krtnmdgtlv2API Backend

KartuNamaDigital REST API: Node.js 22/24 LTS, Express 5, strict TypeScript,
MySQL/MariaDB, modular monolith. PHP/Laravel and Endroid QR are superseded;
phpMyAdmin is an administration tool, not the application runtime.

Canonical workspace: C:\xampp\htdocs\krtnmdgtlv2API.
Hosting is a deployment copy, never a source to edit and sync back.

## Start here

- [AGENTS](AGENTS.md) → [AI_CONTEXT](AI_CONTEXT.md) + [STATUS](STATUS.md).
- [SOT-MANIFEST](SOT-MANIFEST.md): authority and domain navigation.
- [Development](docs/DEVELOPMENT.md): setup, scripts, DB safety and dependency policy.
- [Frontend integration and staging coordination](docs/FRONTEND-INTEGRATION.md#frontend-staging).
- [Hosting](docs/HOSTING.md): operations; [Startup recovery](docs/STARTUP-RECOVERY.md): incidents.

## Local topology and safe checks

Frontend http://127.0.0.1:8080 and API http://127.0.0.1:3000/api/v1 are separate.
Supported Node ranges come from package.json; actual hosting runtime is not inferred
from package support. See STATUS for the unresolved preflight/runtime evidence gap.

For installed dependencies, non-DB checks:
```powershell
npm.cmd run typecheck
node --test tests/Unit/source-of-truth.test.ts
```

Follow DEVELOPMENT for a newly authorized local setup. Do not run keys:generate,
migrate, seed, workers or generators merely to read docs. npm run test:db recreates
only an explicitly isolated guarded *_test database. qa:crud also generates files
and accesses DB. Mail workers send real mail; payment reconcile can change state.
Jangan commit .env, key, token, cookie, database dump atau file pengguna.

## Active behavior

First Starter publishes anonymously. One registration email per card is enforced
server-side; edit requires verified ownership and explicit claim. No automatic
claim on OTP/login, identity backfill, duplicate merge or legacy-hold removal.
Use [identity](docs/CARD-EMAIL-IDENTITY.md), [recovery](docs/STARTER-RECOVERY.md)
and [Starter email](docs/STARTER-EMAIL.md) for their distinct contracts.

Duitku POP redirect is the only active gateway. Default disabled settings are not
current-hosting evidence: activation and owner-reported production payment results
are recorded in STATUS. Sandbox shares DB and requires backend-only allowlisting.
[Payments](docs/DUITKU-PAYMENTS.md) owns idempotency, callback, return, status and refunds.
Callback: POST https://api.kartunamadigital.id/api/v1/payments/duitku/callback.
Browser GET does not test it; frontend /app/billing/result/ is not the callback.

Generic /api/v1/admin/data is read-only; authorized writes return 405
RESOURCE_READ_ONLY. Use permission-checked domain operations for admin actions.
Internal identity tables and credentials are not public/admin data resources.
WhatsApp is backend-derived for all tiers; QR contains canonical public URL.

## Other domains and evidence

- [Security](SECURITY.md), [Roles](docs/ROLES.md), [Super Admin](docs/SUPER-ADMIN.md).
- [Mail queue](docs/MAIL-QUEUE.md), [Email templates](docs/EMAIL-TEMPLATES.md),
  [runtime mail resources](resources/mail/README.md).
- [CRUD QA](docs/CRUD-QA.md): generated collection/schema workflow.
- [Decisions](docs/DECISION-LOG.md), [history](docs/history/README.md).

src/modules/ owns domain logic; src/shared/ owns transport/security/DB primitives.
database/ owns append-only migrations and seeds; resources/ owns templates;
scripts/ owns operational tools. app.js/passenger.cjs only load the server.
Runtime/schema changes need tests and a coordinated consumer contract. Applied
migrations must not be edited. No commit/push/deploy or production mutation without
task-local approval. Local QA is not certification of hosted behavior.
