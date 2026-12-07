# Belajar Svelte + Cloudflare

Latihan kalkulator sederhana yang di-deploy ke Cloudflare Workers.

## 1. Konfigurasi `wrangler.jsonc`

Buat file `wrangler.jsonc` di root proyek dengan isi berikut:

```jsonc
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "belajar-svelte-cloudflare",
  "compatibility_date": "2026-12-07",
  "assets": {
    "directory": "./dist",
    "not_found_handling": "single-page-application"
  }
}
```

Keterangan:
- `name`: Nama Worker di Cloudflare.
- `compatibility_date`: Tanggal kompatibilitas runtime Cloudflare Workers.
- `assets.directory`: Folder hasil build Vite (`./dist`).
- `assets.not_found_handling`: Diisi `"single-page-application"` agar routing SPA diarahkan ke `index.html`.

> Catatan: Selain `wrangler.jsonc`, Wrangler juga mendukung format `wrangler.json` atau `wrangler.toml`.

## 2. Pengaturan Build & Deploy di Cloudflare

Saat menghubungkan repository ke **Cloudflare Workers (Workers Builds)** di dashboard Cloudflare, isi bagian **Build configuration** sebagai berikut:

- **Build command**:
  ```bash
  bun run build
  ```
  *(atau `npm run build`)*

- **Deploy command**:
  ```bash
  bunx wrangler deploy
  ```
  *(atau `npx wrangler deploy`)*

Pastikan `wrangler.jsonc` sudah di-commit dan di-push ke repository Git agar terbaca saat proses deploy di Cloudflare.

## 3. Kenapa `wrangler` Tidak Perlu Ada di `package.json`?

- **`bunx` / `npx` menjalankan secara otomatis saat deploy**: Ketika Cloudflare menjalankan `bunx wrangler deploy` (atau `npx wrangler deploy`), CLI `wrangler` akan otomatis diunduh sementara di environment build Cloudflare meskipun tidak terpasang di `package.json`.
- **Tidak berjalan di production**: `wrangler` hanya berfungsi sebagai alat CLI untuk mengunggah hasil build (`./dist`). Saat aplikasi diakses pengguna di production, Cloudflare langsung melayani file statis tersebut tanpa `wrangler`.
- **Opsional untuk lokal**: Memasang `wrangler` di `devDependencies` (`bun add -d wrangler`) hanya diperlukan jika ingin menjalankan `wrangler` secara lokal atau mengaktifkan autocomplete `$schema` di editor.
