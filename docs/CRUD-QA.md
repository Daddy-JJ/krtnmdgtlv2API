# CRUD, Schema, Collection, dan Dummy Seed QA

Operational runbook, NOT approval: generators write files and access DB; seed and
DB suites mutate/recreate their targets. Never run them for Markdown-only QA.

Dokumen ini menjelaskan kontrak CRUD administratif antara database MySQL,
backend Express, alat uji API, dan frontend. Seluruh perintah dijalankan dari
`C:\xampp\htdocs\krtnmdgtlv2API`.

## Cakupan

The generated baseline has 47 allowlisted administrative read-only resources,
not 47 total database tables. Actual resource coverage comes from
src/modules/admin-data/resources/admin-data-resources.ts and generated-contract tests. Mutasi memakai endpoint workflow
domain/Super Admin khusus, bukan penulisan tabel generik. Tabel
INTERNAL_DATABASE_TABLES excludes schema_migrations, card_email_identities and
card_email_legacy_holds. These internal tables must not be exposed as REST resources.

Resource generic menggunakan endpoint berikut:

```text
GET    /api/v1/admin/data/:resource
GET    /api/v1/admin/data/:resource/:id
```

GET memerlukan sesi aktif dan permission `data.read`. POST, PUT, DELETE generik
menghasilkan HTTP 405 `RESOURCE_READ_ONLY` setelah pemeriksaan izin, CSRF, dan
recent-auth (request tanpa otorisasi tetap 401/403). Repository juga menolak
mutasi secara langsung. Kolom credential/token/hash serta payload internal
tidak dikembalikan dan tidak dapat dipakai sebagai filter, pencarian atau sort.

## Source of truth yang dihasilkan

- `krtnmdgtlv2.sql` dan `database/schema-reference.sql` harus identik.
- `collection.json` dan `docs/collection.json` harus identik.
- Collection resources match the allowlist after INTERNAL_DATABASE_TABLES are
  excluded; schema can include private tables that are never administrative resources.

Jangan edit keempat file generated tersebut secara manual. Setelah migration
atau kontrak CRUD berubah, jalankan:

```powershell
npm run contracts:generate
```

Generator checks resource/schema parity after the explicit internal-table exclusion.
Do not expose private identity tables to make a parity check pass.

## QA otomatis

Pastikan `TEST_DB_*` di `.env` menunjuk database khusus yang berbeda dari database utama
dan namanya berakhiran `_test`, lalu jalankan:

```powershell
npm run qa:crud
```

Perintah tersebut:

1. membuat ulang schema reference dan collection;
2. menjalankan TypeScript typecheck;
3. menguji allowlist, metode CRUD/read-only policy, authorization, CSRF, dan sinkronisasi file;
4. menjalankan integration preflight terhadap database lokal;
5. membuat ulang database `_test`, menjalankan migration dan seed dua kali;
6. verifies fixture coverage for the allowlisted administrative resources.

`npm run test:db` bersifat destruktif hanya terhadap database `_test`. Guard
runner akan menolak nama database test yang sama dengan database utama atau
yang tidak berakhiran `_test`.

## Dummy seed lokal

Untuk mengisi database development yang dikonfigurasi dalam `.env`:

```powershell
npm run seed:dummy-all
```

Seeder menjalankan canonical seed terlebih dahulu, lalu
`database/development-seeds/902-all-tables-dummy.sql`. Data memakai identifier
tetap dan operasi upsert sehingga command aman dijalankan berulang kali. Script
menolak environment selain `local` atau `testing`, lalu memastikan tidak ada
allowlisted administrative resource table yang kosong.

Seeder ini mengubah database development. Backup dahulu bila database lokal
sudah berisi data manual yang penting.

## Pengujian Postman atau Hoppscotch

1. Jalankan backend dengan `npm run dev`.
2. Import `docs/collection.json`.
3. Pastikan variable `baseUrl` adalah `http://127.0.0.1:3000/api/v1`.
4. Jalankan request login untuk user yang memiliki permission administratif.
5. Simpan cookie session dan CSRF sesuai response login.
6. Jalankan folder resource: List dan Get. Untuk mutasi gunakan folder endpoint domain yang sesuai.

Nama folder `Administrative Data CRUD` dipertahankan untuk kompatibilitas import,
tetapi isinya hanya request read-only untuk resource allowlist, bukan semua tabel DB.

## Kriteria lulus integrasi frontend

- Health endpoint mengembalikan HTTP 200 dan `data.status=healthy`; detail database tidak dipublikasikan.
- Login mempertahankan cookie dengan `credentials: include` pada frontend.
- GET hanya tersedia untuk role dengan `data.read`.
- Mutasi tanpa CSRF ditolak; mutasi generik tetap dilarang meski admin valid.
- Response selalu JSON API, bukan HTML dari server frontend port 8080.
- `npm run qa:crud` selesai tanpa kegagalan sebelum perubahan schema atau API
  diberikan kepada frontend.
