# Cloudflare Tunnel Manager (CTM)

Desktop client native berbasis **Rust & Tauri v2** untuk mengelola **Cloudflare Tunnel**, routing multi-domain & multi-subdomain, DNS CNAME otomatis, monitoring trafik, dan Windows Service auto-heal dalam satu antarmuka ringkas.

> **Website Resmi:** [ctm.banuacode.id](https://ctm.banuacode.id)  
> **Download Terbaru:** [GitHub Releases (Latest)](https://github.com/dhannyjsb/CTM/releases/latest)  
> **Changelog Lengkap:** [ctm.banuacode.id/changelog](https://ctm.banuacode.id/landing.php?page=changelog)

---

## Fitur Utama

- **Native Rust & Tauri v2** — Ringan, cepat, dan hemat RAM dibanding aplikasi Electron.
- **Multi-Domain & Multi-Tunnel** — Kelola banyak domain (`domainA.com`, `domainB.com`) dan banyak subdomain dalam satu server/tunnel dengan resolusi DNS CNAME otomatis per zone.
- **Zero-Downtime Hot-Reload** — Tambah/edit/hapus port mapping pada tunnel remote-managed tanpa memutus koneksi subdomain lain yang sedang aktif.
- **Windows Service Manager** — Install, Start, Stop, Restart, Switch Tunnel, dan Auto-Heal Watchdog langsung dari aplikasi.
- **Diagnosa & Live Monitoring** — Cek port lokal otomatis (auto-scan), uji koneksi HTTPS publik, pantau trafik domain, dan lihat live log service.
- **Auto-Updater (Fast Update ZIP)** — Pembaruan aplikasi otomatis beserta update binary `cloudflared` resmi.

---

## Cara Instalasi

1. Unduh installer `.exe` terbaru dari halaman **[Releases](https://github.com/dhannyjsb/CTM/releases/latest)** atau [ctm.banuacode.id](https://ctm.banuacode.id).
2. Jalankan installer (`Cloudflare_Tunnel_Manager_x.x.x_x64-setup.exe`) sebagai **Administrator**.
3. Masukkan **Cloudflare API Token** (atau gunakan Free Plan bawaan).
4. Pilih/buat **Tunnel**, pilih **Domain (Zone)**, lalu tambahkan **Port Mapping** (`localhost:port` -> `subdomain.domain.com`).
5. Klik **Install & Start Service**.

### Persyaratan Sistem
- **OS:** Windows 10 / Windows 11 (64-bit)
- **Hak Akses:** Administrator (untuk mengelola Windows Service `cloudflared`)
- **Cloudflare API Token** *(opsional untuk mode akun sendiri)*:
  - `Account -> Cloudflare Tunnel -> Edit`
  - `Zone -> Zone -> Read`
  - `Zone -> DNS -> Edit` (All zones / domain yang digunakan)

---

## Verifikasi Integritas & Windows SmartScreen

Setiap rilis menyertakan checksum **SHA-256** pada catatan rilis dan website resmi. Anda dapat memverifikasi file installer via PowerShell:

```powershell
Get-FileHash .\Cloudflare_Tunnel_Manager_1.0.13_x64-setup.exe -Algorithm SHA256
```

Jika Windows SmartScreen atau browser menampilkan peringatan *"Unknown Publisher"* / *"Suspicious download"* (normal untuk aplikasi independen tanpa sertifikat EV Code Signing berbayar):
1. **Chrome / Edge:** klik ikon panah/titik tiga pada download -> **Keep / Tetap simpan** -> **Keep anyway**.
2. **Windows SmartScreen:** klik **More info (Info selengkapnya)** -> **Run anyway (Tetap jalankan)**.

---

## Tautan & Bantuan

- **Website:** [https://ctm.banuacode.id](https://ctm.banuacode.id)
- **Syarat & Ketentuan (ToS):** [ctm.banuacode.id/tos](https://ctm.banuacode.id/landing.php?page=tos)
- **Kebijakan Privasi:** [ctm.banuacode.id/privacy](https://ctm.banuacode.id/landing.php?page=privacy)
- **Laporkan Bug / Saran:** [GitHub Issues](https://github.com/dhannyjsb/CTM/issues)

---

## Lisensi

Proprietary - Copyright © 2026 **BanuaCode** ([@dhannyjsb](https://github.com/dhannyjsb)). All rights reserved.