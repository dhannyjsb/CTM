<div align="center">

<img src="https://ctm.banuacode.id/ctm-icon.png" alt="Cloudflare Tunnel Manager" width="92" height="92" />

# Cloudflare Tunnel Manager (CTM)

**Akses server & aplikasi lokal lewat HTTPS — tanpa IP publik, tanpa port forwarding router.**  
Desktop client native berbasis **Rust & Tauri v2** untuk mengelola Cloudflare Tunnel, multi-domain, DNS CNAME otomatis, dan Windows Service auto-heal dalam satu antarmuka ringkas.

<p>
  <a href="https://github.com/dhannyjsb/CTM/releases/latest">
    <img src="https://img.shields.io/github/v/release/dhannyjsb/CTM?style=for-the-badge&logo=github&color=f97316&label=Latest%20Release" alt="Latest Release" />
  </a>
  <a href="https://github.com/dhannyjsb/CTM/releases">
    <img src="https://img.shields.io/github/downloads/dhannyjsb/CTM/total?style=for-the-badge&color=10b981&label=Downloads" alt="Total Downloads" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6?style=for-the-badge&logo=windows" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Built%20With-Rust%20%2B%20Tauri%20v2-18181b?style=for-the-badge&logo=rust&logoColor=f97316" alt="Rust + Tauri v2" />
</p>

<p>
  <a href="https://github.com/dhannyjsb/CTM/releases/latest"><strong>⬇️ Download Installer Windows</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://ctm.banuacode.id"><strong>🌐 Website Resmi</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://ctm.banuacode.id/landing.php?page=changelog"><strong>📋 Changelog</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/dhannyjsb/CTM/issues"><strong>🐛 Laporkan Bug</strong></a>
</p>

</div>

---

## Pratinjau Aplikasi

<table>
  <tr>
    <td align="center" width="33%">
      <img src="https://ctm.banuacode.id/guide-step1-token.png" alt="Setup Token & Tunnel" width="100%" />
      <br /><sub><b>1. Hubungkan Token & Pilih Tunnel</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="https://ctm.banuacode.id/guide-step2-mapping.png" alt="Multi-Domain Port Mapping" width="100%" />
      <br /><sub><b>2. Port Mapping & Auto-DNS</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="https://ctm.banuacode.id/guide-step3-dashboard.png" alt="Dashboard & Live Monitoring" width="100%" />
      <br /><sub><b>3. Dashboard & Service Control</b></sub>
    </td>
  </tr>
</table>

---

## Kenapa Memakai CTM?

| Fitur | Keterangan |
| :--- | :--- |
| **⚡ Native Rust & Tauri v2** | Ukuran installer ringan (~4.5 MB), startup cepat, dan konsumsi RAM jauh lebih hemat dibanding aplikasi Electron. |
| **🌐 Multi-Domain & Multi-Tunnel** | Kelola beberapa domain sekaligus (`domainA.com`, `domainB.com`) dengan banyak subdomain di satu server Windows. DNS CNAME otomatis dibuat/dihapus di zone masing-masing. |
| **🔄 Zero-Downtime Hot-Reload** | Tambah, edit, atau hapus port mapping pada tunnel remote-managed tanpa memutus koneksi subdomain lain yang sedang aktif. |
| **🛡️ Windows Service & Auto-Heal** | Install, Start, Stop, Restart, Switch Tunnel, dan pemulihan otomatis layanan `cloudflared` langsung dari dashboard. |
| **🔍 Auto-Scan Port & Cek HTTPS** | Deteksi otomatis layanan web lokal aktif (e-Rapor, Dapodik, XAMPP, Laragon, Laravel, Node.js) dan uji langsung akses HTTPS publiknya. |
| **📊 Live Metrics & Service Logs** | Pantau status koneksi, uptime service, trafik per domain, dan log real-time tanpa perlu membuka CMD/PowerShell. |
| **🚀 Fast Auto-Updater** | Update aplikasi otomatis via Fast Update ZIP & pembaruan binary `cloudflared` resmi langsung dari aplikasi. |

---

## Cara Kerja Singkat

```mermaid
flowchart LR
    U["🌐 Pengguna (HTTPS)"] --> CF["☁️ Cloudflare Edge\n(SSL/TLS Otomatis)"]
    CF <-->|Encrypted Tunnel| SVC["⚙️ cloudflared Service\n(Dikelola oleh CTM)"]
    SVC --> A["💻 localhost:8239\nerapor.domainA.com"]
    SVC --> B["💻 localhost:5774\ndapodik.domainA.com"]
    SVC --> C["💻 localhost:3000\napp.domainB.com"]
```

---

## Mulai Cepat (5 Langkah)

1. **Download** installer terbaru dari **[GitHub Releases](https://github.com/dhannyjsb/CTM/releases/latest)** atau **[ctm.banuacode.id](https://ctm.banuacode.id)**.
2. **Install & Jalankan** `Cloudflare_Tunnel_Manager_x.x.x_x64-setup.exe` sebagai **Administrator**.
3. **Masukkan API Token Cloudflare** *(atau gunakan Free Plan bawaan yang tersedia)*.
4. **Pilih Tunnel & Domain (Zone)**, lalu tambahkan **Port Mapping** (contoh: `localhost:8080` → `app.domainanda.com`).
5. Klik **Install & Start Service** — domain HTTPS Anda langsung aktif dalam hitungan detik.

> [!TIP]
> **Ingin pakai beberapa domain sekaligus di 1 server?**  
> Gunakan **1 Tunnel yang sama**, tambah subdomain untuk `domainA.com`, lalu ganti pilihan **Select Domain** ke `domainB.com` dan tambahkan subdomain-nya. Semua mapping dari kedua domain tetap aktif bersamaan.

### Persyaratan Sistem
- **OS:** Windows 10 / Windows 11 (64-bit)
- **Akses:** Administrator (diperlukan untuk install/kontrol Windows Service `cloudflared`)
- **Izin Cloudflare API Token** *(jika memakai akun Cloudflare sendiri)*:
  - `Account` → `Cloudflare Tunnel` → **Edit**
  - `Zone` → `Zone` → **Read**
  - `Zone` → `DNS` → **Edit** *(All zones / domain yang digunakan)*

---

## Verifikasi Integritas (SHA-256) & Windows SmartScreen

Setiap rilis menyertakan checksum **SHA-256** resmi dan tautan **[VirusTotal Scan Report](https://www.virustotal.com/gui/file/4be37ff0a6704bd8310730484caee89dee1a4e04baa99fa7276d8c1a80598cd1)** di halaman **[Releases](https://github.com/dhannyjsb/CTM/releases/latest)** dan **[ctm.banuacode.id](https://ctm.banuacode.id)**. Verifikasi file installer via PowerShell:

```powershell
Get-FileHash .\Cloudflare_Tunnel_Manager_1.0.13_x64-setup.exe -Algorithm SHA256
```

<details>
<summary><strong>ℹ️ Muncul peringatan "Suspicious download" atau "Windows protected your PC"?</strong></summary>

<br />

Peringatan ini normal muncul pada aplikasi Windows independen yang belum menggunakan sertifikat EV Code Signing berbayar (installer telah diverifikasi bersih oleh Microsoft Security Intelligence):

1. **Google Chrome / Microsoft Edge:** klik ikon panah/titik tiga pada item download → pilih **Keep (Tetap simpan)** → **Keep anyway**.
2. **Windows Defender SmartScreen:** klik **More info (Info selengkapnya)** → klik **Run anyway (Tetap jalankan)**.

</details>

---

## Tautan Resmi

- 🌐 **Website & Dokumentasi:** https://ctm.banuacode.id
- 📦 **Semua Rilis & Arsip Installer:** https://github.com/dhannyjsb/CTM/releases
- 📋 **Changelog Lengkap:** https://ctm.banuacode.id/landing.php?page=changelog
- 📜 **Syarat & Ketentuan (ToS):** https://ctm.banuacode.id/landing.php?page=tos
- 🔒 **Kebijakan Privasi & Disclaimer:** https://ctm.banuacode.id/landing.php?page=privacy
- 🐛 **Laporkan Bug / Request Fitur:** https://github.com/dhannyjsb/CTM/issues

---

<div align="center">
  <sub>Proprietary &copy; 2026 <strong>BanuaCode</strong> (<a href="https://github.com/dhannyjsb">@dhannyjsb</a>). All rights reserved.</sub>
</div>