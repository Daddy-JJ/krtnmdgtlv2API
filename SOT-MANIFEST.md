# Backend SOT Manifest

Updated: 2026-12-20. Scope: backend only; frontend is a separate repository.

## Authority and conflict resolution

Accepted decisions define policy; domain documents express the active contract.
Code, validators, migrations and tests prove implementation, not authorization to
change policy. STATUS records evidence, not business rules. If they disagree,
record the mismatch and obtain a decision before changing runtime.
Root governance and the domain documents below are canonical. Historical snapshots
are non-authoritative; ADR-013 explains consolidation and preservation.

| Concern | Authority |
| --- | --- |
| Agent workflow / permissions | [AGENTS](AGENTS.md) |
| Current evidence, blockers, handover | [STATUS](STATUS.md) |
| Accepted decisions and supersession | [Decision log](docs/DECISION-LOG.md) |
| Architecture / local workflow | [Architecture](docs/ARCHITECTURE.md), [Development](docs/DEVELOPMENT.md) |
| Identity uniqueness and legacy review | [Card email identity](docs/CARD-EMAIL-IDENTITY.md) |
| Confirmed recovery / email access | [Starter recovery](docs/STARTER-RECOVERY.md), [Starter email](docs/STARTER-EMAIL.md) |
| Payment / refund / gateway | [Duitku payments](docs/DUITKU-PAYMENTS.md) |
| Consumer entrypoint | [Frontend integration](docs/FRONTEND-INTEGRATION.md) |
| Security / roles / admin workflows | [SECURITY](SECURITY.md), [Roles](docs/ROLES.md), [Super Admin](docs/SUPER-ADMIN.md) |
| Mail worker / editor | [Mail queue](docs/MAIL-QUEUE.md), [Email templates](docs/EMAIL-TEMPLATES.md) |
| Hosting / incident recovery | [Hosting](docs/HOSTING.md), [Startup recovery](docs/STARTUP-RECOVERY.md) |
| Generated collection and DB QA workflow | [CRUD QA](docs/CRUD-QA.md) |
| Historical evidence only | [History](docs/history/README.md) |

Node.js 22/24 LTS + Express 5 + MySQL/MariaDB is the official backend.
PHP/Laravel and Endroid QR are superseded; phpMyAdmin is an administration tool.

## Machine-readable sources and coverage

- Runtime support/dependencies: package.json and package-lock.json.
- Environment schema: .env.example and src/config/ (never publish actual .env).
- Composition/validation: src/app.ts, src/server.ts, domain routes/DTOs/services.
- Schema: append-only database/migrations/; schema-reference is generated evidence.
- Plan capability defaults: database/seeders/001_plans_and_features.sql.
- Payment module: [PAYMENTS.openapi.yaml](docs/PAYMENTS.openapi.yaml).
- Recovery module: [STARTER-RECOVERY.openapi.json](docs/STARTER-RECOVERY.openapi.json).
- Identity module: [STARTER-EMAIL-IDENTITY.openapi.json](docs/STARTER-EMAIL-IDENTITY.openapi.json).
- Generated API examples: collection.json, docs/collection.json; domain qa/postman/.

Module OpenAPI files do not describe the entire application. Do not regenerate
collections/schema in a docs-only task. State backend commit and frontend consumer
version on each handover; local source is not proof of the deployed contract.

## Payment and identity decisions

ADR-008/009 replace only the old provider direction in ADR-005. Financial history
is preserved; retired-provider reconciliation returns 410, never a new order.
ADR-010 restricts shared-database sandbox. Activation requires separate approval;
default disabled configuration is not a claim about current hosting settings.
ADR-012 supersedes contact-email matching in ADR-011 with immutable identity.
Owner-reported deployment and payment success are recorded in STATUS, not assumed
from old local QA or docs. Never rerun cutover because an archived note says NOT live.
