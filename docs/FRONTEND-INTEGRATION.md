# Frontend Integration

## Contract navigation and handover

Backend owns server validation, authorization and persisted state. Frontend owns
the consumer/service/UI mapping in its docs/03-API-CONSUMER-CONTRACT.md.
For a handover record both commits, changed endpoint/body/error/auth, matching
consumer/test, migration/deployment dependency and QA evidence. Never infer live
compatibility from source alone.

| Module | Detailed owner / schema |
| --- | --- |
| Identity | [CARD-EMAIL-IDENTITY](CARD-EMAIL-IDENTITY.md), [OpenAPI](STARTER-EMAIL-IDENTITY.openapi.json) |
| Recovery | [STARTER-RECOVERY](STARTER-RECOVERY.md), [OpenAPI](STARTER-RECOVERY.openapi.json) |
| Payment | [DUITKU-PAYMENTS](DUITKU-PAYMENTS.md), [OpenAPI](PAYMENTS.openapi.yaml) |
| Templates and mail | [EMAIL-TEMPLATES](EMAIL-TEMPLATES.md), [MAIL-QUEUE](MAIL-QUEUE.md) |
| Security and permissions | [SECURITY](../SECURITY.md), [ROLES](ROLES.md), [SUPER-ADMIN](SUPER-ADMIN.md) |

These schemas are module-level, not an entire-API specification.
Current rollout evidence lives in [STATUS](../STATUS.md).

## Frontend staging

The Dompet Digital release includes the landing preview, public pages, member
and staff workflows, and email-only customer support. Use the existing API
contract in backend revision `ce53f53` as the local reference. The release
introduces no API, role, database or payment capability change. The frontend
candidate SHA and Preview evidence belong in the frontend `STATUS.md`.

Confirm the actual Preview API origin. With the frontend's same-origin proxy,
requests to `/api/v1` use the upstream configured in the Vercel Preview
environment. Direct browser calls need the exact frontend origin to be allowed
for credentialed CORS. Record a health check, then validate approved account
workflows against the intended API. If that API shares production data, use the
agreed test account and scope before any mutation, OTP or payment test.

## One registration email per card (2026-10-17)

See CARD-EMAIL-IDENTITY.md / STARTER-EMAIL-IDENTITY.openapi.json (ADR-012, FE-D-046).
Anonymous first Starter remains immediately published, no Login/OTP gate.
Duplicate create: 409 STARTER_EMAIL_ALREADY_EXISTS, data:null, no management
cookies or existing IDs/URLs. Do not conflate registration EMAIL_ALREADY_EXISTS.
Keep guard/no POST replay and explicit recovery. Management token alone can no
longer edit; claim with matching verified email, then use PUT /cards/{publicId}.
Wrong legacy-claim email: 403 STARTER_EMAIL_MISMATCH. Pending legacy identity:
409 CARD_EMAIL_IDENTITY_REVIEW_REQUIRED -> support, never retry create/auto-claim.
The same review code can occur for a valid legacy management signup context whose
registration identity is unknown; do not treat it as proof of an invalid cookie.
Legacy email holds also return the exact duplicate 409 on create. Unrelated fresh
emails still publish instantly; existing owned legacy cards remain editable by
their active verified owners. Candidate discovery includes proven identities only;
an empty list does not prove that no legacy card exists. Preserve a support CTA.
Current rollout evidence is in ../STATUS.md, including owner-reported ce53f53
and migration 014/015 deployment. Do not repeat cutover/backfill from this contract.

## Starter verified-email recovery (2026-10-04)

See [Starter recovery contract](STARTER-RECOVERY.md) and
[OpenAPI](STARTER-RECOVERY.openapi.json). Discover via authenticated GET
/starter/claim-candidates, then explicit confirmation POST
/starter/claim-candidates/{publicId}/claim with {confirm:true} and session CSRF.
No automatic ownership on OTP/login; management-credential claim remains available.

## Restricted sandbox (2026-10-03)

Capabilities checkoutEnabled now reflects current-user sandbox allowlist membership.
403 PAYMENT_SANDBOX_FORBIDDEN: disable checkout, do not retry/supply another identity.
Payload remains {planCode}; no frontend allowlist/credentials. Admin reports add
paymentTotals and productionRevenue; use only the latter for gross revenue.
See DUITKU-PAYMENTS.md for shared-database limitations.

## Payment transition (2026-10-01)

Use [Duitku POP handover](DUITKU-PAYMENTS.md) and [payment OpenAPI](PAYMENTS.openapi.yaml).
New checkout needs a UUID Idempotency-Key, supports HTTP 202, and returns a neutral
redirectUrl/provider contract, not snapToken. Read authenticated capabilities;
backend default disabled is a safe default, not a claim about hosting. Read actual
account-scoped capabilities; current owner-reported activation/UAT is in STATUS.
Frontend price, browser resultCode and provider reference are never payment evidence.
Retired historical providers return 410 PAYMENT_PROVIDER_RETIRED on reconcile:
show manual support review, never create a replacement order automatically.

## Local endpoints

```text
Frontend origin : http://127.0.0.1:8080
API base URL    : http://127.0.0.1:3000/api/v1
Health endpoint : http://127.0.0.1:3000/api/v1/health
```

Port 8080 is the frontend. A configured same-origin frontend proxy may legitimately
forward /api/v1 to Express on port 3000. An HTML 404 requires inspecting effective
routing; port 8080 alone does not prove a configuration error.

Frontend kanonis bukan Vite. Konfigurasi berada di
`config/runtime-config.js` dan `config/app-config.js`; configured development base
for `localhost` and `127.0.0.1` can be
`http://127.0.0.1:3000/api/v1`; uninjected frontend placeholders fall back to /api/v1. Hindari base URL berulang di setiap halaman.

## Fetch client minimum (illustrative contract, not a second frontend client)

Existing frontend services/api-client.js owns transport. Reuse it; the minimal
example below omits production timeout, CSRF/recovery and error details and must
not replace it. The frontend consumer contract documents actual retry boundaries.

## Transport example

Backend memakai cookie untuk access dan refresh token. Semua request session
dari frontend harus memakai `credentials: 'include'`.

```ts
const API_BASE_URL = 'http://127.0.0.1:3000/api/v1';

export async function apiRequest<T>(
  path: string,
  init: RequestInit = {},
): Promise<T> {
  const response = await fetch(`${API_BASE_URL}${path}`, {
    ...init,
    credentials: 'include',
    headers: {
      Accept: 'application/json',
      ...init.headers,
    },
  });

  const payload = await response.json();
  if (!response.ok) throw payload;
  return payload as T;
}
```

Tambahkan `Content-Type: application/json` hanya untuk JSON. Jangan menetapkan
header tersebut secara manual ketika body berupa `FormData`, karena browser
harus membuat multipart boundary.

## Authentication dan CSRF

Urutan session:

1. `POST /auth/login` dengan email dan password.
2. Browser menerima cookie `access_token`, `refresh_token`, dan `csrf_token`.
3. `GET /auth/csrf` untuk mendapatkan token CSRF session saat ini.
4. Simpan `data.csrfToken` hanya di memory aplikasi.
5. Kirim `X-CSRF-Token` pada setiap POST, PUT, PATCH, dan DELETE authenticated.
6. Jika access token kedaluwarsa, panggil `POST /auth/refresh` dengan CSRF.
7. Setelah refresh, gunakan CSRF baru karena session credential dirotasi.
8. `POST /auth/logout` juga memerlukan CSRF.

Contoh mutation:

```ts
await apiRequest('/me', {
  method: 'PUT',
  headers: {
    'Content-Type': 'application/json',
    'X-CSRF-Token': csrfToken,
  },
  body: JSON.stringify({ email: 'user@example.com' }),
});
```

Jangan menyimpan access token atau refresh token ke localStorage. Keduanya
HttpOnly dan dikelola cookie jar browser.

## CORS

Konfigurasi backend lokal harus memuat exact frontend origin:

```ini
CORS_ALLOWED_ORIGINS=http://127.0.0.1:8080,http://localhost:8080
```

Origin harus cocok pada scheme, hostname, dan port. `localhost` berbeda dengan
`127.0.0.1`. Backend tidak menggunakan wildcard karena request membawa cookie.

Origin yang diizinkan menerima credentials dan
`Access-Control-Expose-Headers: Retry-After, X-Request-ID`, termasuk pada respons
error 429. Browser dapat membaca header lewat `response.headers.get(...)`.
Origin yang tidak diizinkan atau request tanpa Origin tidak menerima expose header.
`Idempotency-Key` tetap diizinkan pada preflight. Semua respons memuat
`Vary: Origin`, dengan nilai Vary lain tetap dipertahankan.

Untuk cooldown, tangani Retry-After berupa jumlah detik maupun HTTP-date;
nilai tanggal dihitung sebagai selisih waktu dan dibatasi minimum nol. Jika header
hilang/tidak valid, gunakan cooldown dari capabilities (reconcile saat ini 30 detik).
Expose header menyediakan akses browser terhadap header yang dikirim endpoint;
middleware CORS tidak menghasilkan nilai Retry-After sendiri. Jangan retry
checkout/reconcile otomatis. X-Request-ID dapat dicatat untuk pelacakan error
tanpa mencatat URL pembayaran atau kredensial.

## Response contract

Response sukses menggunakan envelope:

```json
{
  "success": true,
  "message": "Records retrieved.",
  "data": {}
}
```

List dapat memiliki metadata pagination:

```json
{
  "success": true,
  "message": "Records retrieved.",
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 0,
    "pages": 0
  }
}
```

Response error umum:

```json
{
  "success": false,
  "message": "Authentication is required.",
  "code": "AUTH_REQUIRED",
  "data": null
}
```

Validation error menggunakan `errors` sebagai pengganti `data`. Frontend harus
bercabang berdasarkan HTTP status dan `code`, bukan membandingkan teks message.

Status penting:

- `401`: session tidak ada atau tidak valid; arahkan login/refresh.
- `403`: CSRF atau permission gagal; jangan retry mutation secara otomatis.
- `404`: resource tidak ada atau sengaja disembunyikan oleh ownership check.
- `409`: unique, foreign key, state, atau business conflict.
- `422`: input tidak memenuhi kontrak.
- `429`: rate limit.
- `500/503`: server atau dependency gagal; tampilkan retry-safe error.

## IDs, waktu, dan URL

- Endpoint domain umumnya memakai UUID `publicId`, bukan internal numeric ID.
- CRUD admin dapat memakai numeric ID; composite primary key digabung dengan `~`.
- Database menyimpan waktu pada UTC. Format ke zona pengguna hanya di UI.
- Public card, payment, dan asset URL harus berasal dari response backend.

## Endpoint domain vs CRUD admin

Frontend pengguna harus memakai endpoint domain seperti `/auth`, `/me`,
`/cards`, `/plans`, `/themes`, `/payments`, `/subscriptions`, `/feedback`, dan
`/public/cards`.

`/admin/data` adalah alat super-admin read-only untuk inspeksi tabel. Jangan
memakai generic CRUD sebagai shortcut untuk fitur end-user karena endpoint
domain menerapkan ownership dan aturan bisnis yang lebih kuat.

### Security contract update — 2026-09-21

- `PUT /me`: kirim `{ email, currentPassword }`, CSRF, dan cookie sesi yang baru
  diautentikasi (maksimal 15 menit). Setelah email benar-benar berubah, seluruh
  sesi dicabut dan email menjadi unverified. Lanjutkan OTP lalu login ulang;
  jangan melakukan retry otomatis terhadap mutasi ini.
- Email reset memakai `/reset-password/#token=...`. Baca fragment ke memori,
  segera hapus fragment memakai `history.replaceState`, lalu kirim token hanya
  dalam JSON body POST reset. Jangan simpan token/password di Web Storage.
  Deploy dukungan fragment frontend sebelum backend/mail worker ini dirilis.
- Health hanya `data: { status: 'healthy' }`; jangan mensyaratkan `database`
  atau `environment` pada response publik.
- Sesi dicabut/suspended menghasilkan 401 `AUTH_REQUIRED`; lakukan refresh-once
  sesuai kontrak existing, lalu login bila refresh gagal. CSRF invalid tetap 403.
- 429 berarti pembatasan request; 503 `AUTH_BUSY`/`RESUME_SCANNER_BUSY` perlu
  pesan coba lagi, bukan loop retry otomatis.
- Generic admin POST/PUT/DELETE tidak didukung lagi. Gunakan endpoint domain.

Detail rollout dan sisa validasi hosting: [Security remediation](SECURITY-REMEDIATION.md).

Untuk workspace Super Admin gunakan endpoint domain operasional:

```text
GET   /admin/feedback?page=1&limit=25&status=new
PATCH /admin/feedback/{publicId}/status
GET   /admin/cards?q={search}
GET   /admin/cards/{publicId}
POST  /admin/cards/{publicId}/interventions
GET   /admin/reports?days=30
GET   /admin/system
GET   /admin/security
```

Jangan membuat atau menghapus feedback melalui `/admin/data/user_feedback`.
Generic resource tersebut read-only; perubahan workflow hanya melalui PATCH
status dengan CSRF, recent authentication, konfirmasi, dan alasan. Kontrak menu
lengkap tersedia di `docs/SUPER-ADMIN.md`.

## Starter signup handoff

Setelah `POST /starter/access` berhasil, panggil:

```text
GET /starter/cards/{publicId}/signup-context
credentials: include
```

Gunakan email response sebagai nilai readonly pada Signup dan simpan hanya di
memory aplikasi, bukan URL atau Web Storage. Response memakai `no-store` dan
tidak memuat token maupun detail kartu lain. HTTP 401
`STARTER_TOKEN_INVALID` berarti management context tidak lagi valid. HTTP 409
`EMAIL_ALREADY_EXISTS` dari `/auth/register` mengaktifkan recovery Login;
setelah Login, pertahankan `publicId` pada navigation state saat ini lalu panggil
claim endpoint existing dengan cookie management, autentikasi, dan CSRF terbaru.

`contact.websiteUrl` boleh berupa `""`; frontend jangan menghapus property ini.
Nilai non-empty harus tetap HTTP(S). `whatsappUrl` pada public-card diturunkan
backend untuk Starter, Basic, dan Pro dari `contact.mobilePhone` Indonesia yang
valid; browser tidak boleh mengirim URL WhatsApp. Contoh nomor
`081328219697` menjadi
`https://wa.me/6281328219697`.

Referensi request:

- `collection.json`: CRUD administratif generated.
- `qa/postman/KartuNamaDigital-API.postman_collection.json`: kontrak domain.
- `qa/postman/KartuNamaDigital-Local.postman_environment.json`: environment lokal.

## Integration checklist

Password-reset queue changes retain the existing generic HTTP 200 response.
Frontend must implement the separate 360-second UX cooldown; see the copyable
[frontend handoff and error behavior](MAIL-QUEUE.md#frontend-integration-ownership).
SMTP acceptance or inbox delivery cannot be inferred from the forgot-password
response. Admin reset retry may return existing 409 `MAIL_RETRY_NOT_ALLOWED` when
another reset is pending or the recipient is no longer eligible.

1. XAMPP MySQL aktif pada port `3306`.
2. Backend health mengembalikan JSON HTTP 200 pada port `3000`.
3. Frontend berjalan pada port `8080`.
4. Browser request memakai `credentials: 'include'`.
5. Origin frontend tercantum persis pada CORS allowlist.
6. Login menghasilkan cookie pada host yang sama.
7. Mutation mengirim CSRF token session terbaru.
8. Frontend menangani 401, 403, 409, 422, dan 503 secara berbeda.
9. `npm run integration:preflight` lulus sebelum debugging UI.
10. Gunakan request ID dari response/log saat melaporkan kegagalan API.
