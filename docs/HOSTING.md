# Hosting runbook and dated evidence

Updated: 2026-10-21. This runbook does not authorize deployment, runtime changes,
migration or restart. Current release evidence is in [STATUS](../STATUS.md).

## Stable location (owner-provided baseline)

| Item | Recorded value |
| --- | --- |
| Server name | sierra |
| Package | nimbus_plus |
| API domain | https://api.kartunamadigital.id |
| Application root | /home/karj9582/repositories/krtnmdgtlv2API-clean |
| Startup file | app.js (CommonJS Passenger bridge to src/server.ts) |

Hosting is a deployment copy, not a development source. Frontend remains a separate
Vercel application. Never move business logic into the startup bridge.

## Runtime evidence is not a single timeless value

| Kind / as-of evidence | Value | Meaning |
| --- | --- | --- |
| Source package.json, checked 2026-10-21 | >=22.18 <23 OR >=24.21 <25 | Supported package engines, not deployed runtime |
| Original 2026-09-19 hosting baseline | Node.js 24.21.0 | Historical baseline, not current verification |
| Later panel evidence recorded in 2026-10-18 STATUS | Node.js 22.23.3; MariaDB 11.4.13 | Owner screenshot, not agent CLI/Passenger/cron proof |
| Existing hosting:preflight source | ONLY Node.js >=24.21 <25 | Stricter than package.json; rejects Node 22 |
| Current hosting CLI/Passenger/cron | NOT VERIFIED in this task | Requires read-only operator verification |

Do not claim Node 22 passed the existing hosting preflight. Do not change runtime
or loosen preflight in a documentation task. Resolve this mismatch under a separately
approved backend task after checking effective versions for CLI, application and cron.
Old Node 24 activation commands must not be pasted into a Node 22 environment or
vice versa. Obtain the activation command from the current application panel.

Original IP/DNS/panel details and Node 24 command are preserved in
[historical hosting](history/2026-10-21-hosting-before-consolidation.md).
DNS and domains remain connection authority; a copied IP is not app configuration.

## Authorized release procedure

1. Obtain task-local release approval; identify exact source commit and target.
2. Check clean hosting branch/HEAD against the approved remote revision.
3. Use cPanel Git Update from Remote, not ad-hoc editing on hosting.
4. Install from reviewed lockfile if dependencies changed.
5. Inspect migration status read-only; migration/cutover requires separate target,
   backup and approval. Do not rerun 014/015 because old docs said NOT live.
6. Restart through Setup Node.js App only when approved.
7. Verify health and separately scoped authenticated workflows; record exact commit,
   environment and evidence without secret values.

Deploy HEAD Commit requires .cpanel.yml; the recorded setup runs directly from the
application root. Do not introduce a deployment-copy workflow or overwrite .env,
JWT keys, storage/uploads without a separately reviewed design.

## Preflight and incident coordination

After selecting the actual panel environment, read node -v and npm -v.
hosting:preflight checks runtime, key readability, writable storage, HTTPS,
secure cookies and configuration presence without showing values. Its current
Node-24 restriction must be reported rather than bypassed. Database status checks
and diagnostics require the intended approved target.

[Startup recovery](STARTUP-RECOVERY.md) owns bootloops.
[Mail queue](MAIL-QUEUE.md) owns worker locking/cron and real-send gates.
[Payments](DUITKU-PAYMENTS.md) owns activation/callback/return and rollback of new
orders without breaking existing invoice processing.
[Security](../SECURITY.md) owns scanner, proxy trust and coordinated client changes.

Never copy .env, passwords, merchant keys, JWT private keys, cookies or dumps into Git.
