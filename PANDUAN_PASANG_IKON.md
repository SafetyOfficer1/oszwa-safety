# Memasang ikon OSZ & WA Safety di HP dan PC

Folder ini adalah "launcher": halaman kecil berisi ikon aplikasi yang membuka Web App Apps Script.
Halaman Apps Script sendiri (script.google.com) tidak bisa diberi ikon pemasangan, jadi folder ini perlu
di-hosting sekali di alamat web gratis. Setelah itu siapa pun bisa memasang ikon dari alamat tersebut.

## Langkah 1 — Isi URL Web App
Buka `index.html` dengan Notepad, cari baris:

    var APP_URL = 'TEMPEL_URL_WEB_APP_DI_SINI';

Ganti dengan URL Web App (Deploy → Manage deployments → salin Web app URL, berakhiran `/exec`). Simpan.

## Langkah 2 — Hosting gratis di GitHub Pages (± 5 menit, sekali saja)
1. Buat akun di https://github.com (bila belum ada) lalu klik **New repository**, nama misal `oszwa-safety`, pilih **Public**, **Create**.
2. Klik **uploading an existing file**, seret SEMUA isi folder ini (index.html, manifest.webmanifest, sw.js, semua ikon), klik **Commit changes**.
3. Buka **Settings → Pages**, pada *Branch* pilih `main` dan folder `/ (root)`, klik **Save**.
4. Tunggu 1–2 menit. Alamat launcher: `https://<nama-akun>.github.io/oszwa-safety/`

(Alternatif: Netlify — https://app.netlify.com/drop, seret folder ini.)

## Langkah 3 — Simpan alamat di aplikasi
Login sebagai Super Admin/Admin → **Pengaturan → Ikon & pemasangan aplikasi**:
- Alamat launcher: `https://<nama-akun>.github.io/oszwa-safety/`
- URL ikon tab browser: `https://<nama-akun>.github.io/oszwa-safety/icon-192.png`

Klik **Simpan pengaturan**. Semua user dapat melihat panduan ini di menu nama (kanan atas) → **Pasang aplikasi di HP / PC**.

## Langkah 4 — Pasang ikon
**HP Android (Chrome):** buka alamat launcher → menu ⋮ → **Instal aplikasi** / **Tambahkan ke layar utama**.

**iPhone / iPad (Safari):** buka alamat launcher → tombol Bagikan ⬆ → **Tambahkan ke Layar Utama** → **Tambah**.

**PC / Laptop (Chrome atau Edge):** buka alamat launcher → klik ikon **Instal** di ujung kanan kolom alamat
(Edge: menu … → **Aplikasi → Instal situs ini sebagai aplikasi**). Ikon muncul di desktop, menu Start dan taskbar.
Klik kanan ikon di taskbar → **Sematkan ke taskbar** agar selalu ada.

Aplikasi yang terpasang terbuka di jendela sendiri tanpa kolom alamat, seperti aplikasi biasa.
Tekan tahan ikon di HP (atau klik kanan di PC) untuk pintasan **Lapor HSE Cares**.

## Tanpa hosting (khusus PC Windows)
1. Salin `favicon.ico` ke `C:\OSZWA\favicon.ico`.
2. Buka `OSZWA Safety.url` dengan Notepad, ganti `TEMPEL_URL_WEB_APP_DI_SINI` dengan URL Web App, simpan.
3. Salin file `OSZWA Safety.url` ke Desktop. Ikon aplikasi muncul dan membuka aplikasi di browser.

## Catatan
- Launcher memerlukan Web App dengan akses **Anyone** (sesuai pengaturan awal). Bila akses dibatasi
  "Anyone within domain", ubah baris `"start_url": "./"` di `manifest.webmanifest` menjadi
  `"start_url": "./?buka=langsung"` agar aplikasi dibuka langsung, tidak di dalam bingkai.
- Mengubah ikon: ganti file-file ikon dengan nama yang sama, lalu unggah ulang ke GitHub.
