# Aset Icon Web App DJ Jaya Motor (Siap Upload ke GitHub)

Folder ini berisi icon resmi aplikasi web **WA Blast 9 Cabang - DJ Jaya Motor** yang sudah di-crop presisi dan diekspor ke ukuran standar web & mobile:

- `icon-512.png` (512×512 px, sudut membulat transparan — icon utama resolusi tinggi)
- `icon-192.png` (192×192 px, sudut membulat transparan — logo Login, Sidebar & PWA)
- `apple-touch-icon.png` (180×180 px, bingkai penuh — untuk iPhone/iPad *Add to Home Screen*)
- `favicon-64.png` (64×64 px, sudut membulat transparan — icon tab browser & `setFaviconUrl`)
- `manifest.json` (manifest PWA standar jika ingin hosting frontend di GitHub Pages)

---

## Cara Pasang ke GitHub & Aktifkan di Web App (3 Menit)

### Opsi A: Upload Manual lewat GitHub.com
1. Login ke [github.com](https://github.com), klik **New repository** (contoh nama: `dj-jaya-icon`), pastikan pilih **Public**, lalu **Create repository**.
2. Klik **Add file → Upload files**, lalu seret seluruh file di dalam folder `assets/` ini (`icon-512.png`, `icon-192.png`, `apple-touch-icon.png`, `favicon-64.png`, `manifest.json`), lalu klik **Commit changes**.
3. Ambil URL publiknya (pakai CDN jsDelivr yang cepat atau `raw.githubusercontent.com`):
   - Format jsDelivr (disarankan):
     `https://cdn.jsdelivr.net/gh/<USERNAME_GITHUB>/<NAMA_REPO>@main`
   - Contoh jika di dalam folder `assets`:
     `https://cdn.jsdelivr.net/gh/<USERNAME_GITHUB>/<NAMA_REPO>@main/assets`
4. Buka Web App **DJ Jaya Motor** sebagai akun **Pusat** → buka menu **Pengaturan Gateway** → tempel URL tersebut ke kolom **URL Icon Web App via GitHub** → klik **Simpan Pengaturan Gateway & Cabang**.

### Opsi B: Push Otomatis via Antigravity (`github` plugin)
Jika Anda sudah **Sign In** akun GitHub di **Plugins Manager** Antigravity untuk plugin **GitHub**, cukup beri tahu saya di chat *"sudah login GitHub, tolong buatkan repo `dj-jaya-icon` dan upload"*, nanti saya buatkan repository Public-nya dan langsung mengisikan URL-nya ke kode aplikasi.
