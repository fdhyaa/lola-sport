# Deploy ke Vercel

Aplikasi berjalan di **Vercel Container Runtime** (Beta), memakai `Dockerfile`, `Caddyfile`, dan `vercel.json` di root repo.
Database: PostgreSQL di Neon (dipasang dari Vercel Marketplace). Deploy VPS (`deploy/vps/`) tidak terpengaruh.

## Yang berbeda dari VPS

| Hal | Di Vercel |
|---|---|
| Disk container | Tidak permanen dan tidak dibagi antar-instance. Karena itu bukti bayar disimpan di tabel `payment_proofs`. |
| Session dan cache | `SESSION_DRIVER=database`, `CACHE_STORE=database` (tabel `sessions` dan `cache` sudah ada di migrasi). |
| Log | `LOG_CHANNEL=stderr`, terbaca di tab Logs Vercel. |
| Database | `DATABASE_URL` dari integrasi Neon dipakai otomatis kalau `DB_URL` kosong. |
| Migrasi | Tidak jalan otomatis. Jalankan dari komputer sendiri (lihat di bawah). |

## Env yang diisi di project Vercel

`APP_KEY` (buat dengan `php artisan key:generate --show`), `APP_URL`, `APP_NAME`, `APP_TIMEZONE=Asia/Jakarta`, `APP_LOCALE=id`, `DB_SSLMODE=require`, `SESSION_SECURE_COOKIE=true`.
Nilai `APP_ENV`, `APP_DEBUG`, `LOG_CHANNEL`, `SESSION_DRIVER`, dan `CACHE_STORE` sudah diatur di `Dockerfile`.

## Perintah

```powershell
npx vercel@latest login
npx vercel@latest link
npx vercel@latest env pull .env.vercel --environment=production
npx vercel@latest deploy --prod
```

Migrasi dan seed ke database Neon dijalankan dari komputer sendiri memakai `DATABASE_URL_UNPOOLED` dari `.env.vercel`
(set sebagai `DB_URL`, lalu `php artisan migrate --force --seed`). Hapus `.env.vercel` setelah selesai karena berisi rahasia.
