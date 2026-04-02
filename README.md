# PI System Troubleshooting Guide

> Panduan diagnosa dan solusi masalah PI System di lapangan — interaktif, searchable, dan siap dipakai.

![PI System](https://img.shields.io/badge/AVEVA-PI%20System-0078D4?style=flat-square)
![PI DA](https://img.shields.io/badge/Data%20Archive-2018%20SP2-red?style=flat-square)
![SETPOINT](https://img.shields.io/badge/SETPOINT%20CMS-8.6-orange?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

---

## 📋 Deskripsi

Single-file HTML interaktif berisi panduan troubleshooting PI System yang dikategorikan berdasarkan **frekuensi kejadian di lapangan**. Dilengkapi fitur pencarian, decision tree, dan referensi tools.

---

## ✨ Fitur

- 🔍 **Search** — cari masalah, gejala, atau solusi secara real-time
- 📊 **Decision Tree** — alur diagnosa universal step by step
- 🛠️ **Tools Reference** — semua command penting dalam satu halaman
- 📱 **Responsive** — bisa dibuka di laptop maupun tablet
- ⚡ **No dependency** — tidak perlu install apapun, buka langsung di browser

---

## 🚀 Cara Pakai

```bash
git clone https://github.com/username/pi-troubleshooting-guide.git
open pi_troubleshooting_guide.html
```

---

## 📂 Kategori Masalah

### 🔴 Kategori 1 — Sering Terjadi (Harus Hafal)

| # | Masalah | Tools Utama |
|---|---|---|
| 1.1 | Tags tidak menerima data | Health Points, Message Logs, Network Manager |
| 1.2 | PI Vision tidak bisa dibuka | IIS Manager, iisreset, browser F12 |
| 1.3 | Koneksi ke PI Server gagal | PowerShell port test, Firewall, PI Mappings |

### 🟡 Kategori 2 — Cukup Sering (Harus Paham)

| # | Masalah | Tools Utama |
|---|---|---|
| 2.1 | Data hilang / gap di trend | Archive Editor, PI Buffer, piartool |
| 2.2 | PI Analysis tidak jalan | PSE Analyses, PI Analysis Service |
| 2.3 | Disk space hampir penuh | SMT Archives, Tuning Parameters |
| 2.4 | SETPOINT Connector tidak record | Connector UI, Connector Logs, VC-8000 |

### 🟣 Kategori 3 — Jarang tapi Kritis (Harus Tahu)

| # | Masalah | Tools Utama |
|---|---|---|
| 3.1 | Data Archive tidak bisa start | Event Viewer, pisrvstart.bat, pilicense.dat |
| 3.2 | Archive corruption | piartool -as, Archiving Flag, AVEVA Support |
| 3.3 | Akses ditolak tiba-tiba | Network Manager, PI Mappings, Security Settings |

---

## 🛠️ Quick Reference — Tools Wajib

```
TOOL                        LOKASI                          FUNGSI
─────────────────────────────────────────────────────────────────────
SMT Message Logs            SMT → Operation → Message Logs  Log semua error PI System
Network Manager Stats       SMT → Operation → NetMgr Stats  Cek koneksi aktif
piartool -ss                cd %piserver%\adm               Snapshot statistics
piartool -qs                cd %piserver%\adm               Event queue statistics
piartool -as                cd %piserver%\adm               Archive statistics (Archiving Flag)
pibufss -qs                 cd %pihome%\bin                 Buffer queue statistics
pigetmsg -f                 cd %piserver%\adm               Live message log
iisreset /restart           CMD as Admin                    Restart IIS / PI Vision
pisrvstart.bat              C:\Program Files\PI\adm\        Start Data Archive (benar)
pisrvstop.bat               C:\Program Files\PI\adm\        Stop Data Archive (benar)
```

---

## 📊 Universal Troubleshooting Flow

```
Ada Masalah?
     │
     ▼
1. CEK MESSAGE LOG ──────────────→ Ada error? → Google → techsupport.osisoft.com
     │ tidak ada error
     ▼
2. CEK NETWORK MANAGER ──────────→ Koneksi putus? → Cek firewall → test port 5450/5457
     │ koneksi OK
     ▼
3. CEK PI SERVICES ──────────────→ Ada yang Stop? → Start service → cek Event Log
     │ semua running
     ▼
4. CEK KONFIGURASI SPESIFIK ─────→ Sesuai kategori masalah
     │
     ├── Terselesaikan? → ✅ Dokumentasikan solusi
     │
     └── Tidak? → 📞 Hubungi AVEVA Support
                   Siapkan: log files + versi software + Serial Number DA
```

---

## 🔌 Port PI System

| Port | Service | Cara Test |
|---|---|---|
| **5450** | PI Data Archive | `(new-object net.sockets.tcpclient 'SERVER',5450).connected` |
| **5457** | PI Asset Framework | `(new-object net.sockets.tcpclient 'SERVER',5457).connected` |
| **5459** | PI SQL for AF | - |
| **80/443** | PI Vision (HTTP/HTTPS) | Browser langsung |
| **8001** | VC-8000 SAM (SETPOINT) | Ping + port check |

---

## ⚠️ Hal yang Sering Dilupakan di Lapangan

```
1. CEK LOG DULU sebelum ubah konfigurasi apapun
   → 80% masalah bisa didiagnosa dari message log

2. BACKUP sebelum apapun yang destructive
   → unregister archive, hapus file, restore

3. JANGAN stop DA dengan kill process
   → selalu pakai pisrvstop.bat

4. JANGAN hapus .arc tanpa .ann (atau sebaliknya)
   → annotation file harus selalu berpasangan

5. TEST port sebelum blame konfigurasi PI
   → seringkali masalah ada di firewall/network
   → bukan di PI System itu sendiri
```

---

## 📚 Referensi

- [PI System Tech Support — AVEVA](https://techsupport.osisoft.com)
- [PI Live Library — Dokumentasi Resmi](https://livelibrary.osisoft.com)
- [PI Square Community Forum](https://pisquare.osisoft.com)
- [SETPOINT CMS Instructions v18 — Brüel & Kjær Vibro](https://www.bkvibro.com)

---

## 📁 Struktur File

```
pi-troubleshooting-guide/
│
├── pi_troubleshooting_guide.html   # Panduan interaktif (single file)
└── README.md                       # Dokumentasi ini
```

---

## 🤝 Kontribusi

Pull request dan issue sangat welcome — terutama untuk menambah skenario troubleshoot baru dari pengalaman lapangan.

---

## 📄 License

MIT License

---

> Dibuat berdasarkan pengalaman lapangan PI System Administration  
> Environment: PI Data Archive 2018 SP2 · PI AF 2018 SP2 · SETPOINT CMS 8.6 · PI Vision 2025
