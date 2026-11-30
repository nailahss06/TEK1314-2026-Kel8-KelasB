# Logbook PBL Keamanan Siber — Kelompok 8

**TEK1314 Keamanan Siber** · Kelas B · Simulated SOC Engagement — Infrastruktur Backend Sistem IoT SASSY (Smart Automatic Steaming System)  
Target Node replika `192.168.8.10` (`SRV-SASSY-KEL08`) · Monitoring `192.168.8.50` (Security Onion) · Attacker `192.168.8.100` (Kali Linux)[cite: 22, 25, 26]

> **Lingkup:** seluruh pengujian dilakukan terhadap **replika** infrastruktur backend sistem monitoring dan kontrol otomatis proses pengukusan ecoprint berbasis IoT (SASSY) di jaringan lab terisolasi `"sassynet"` (`192.168.8.0/24`), bukan sistem produksi milik Mitra[cite: 22, 24, 25].

---

## Anggota & Peran

| Nama | NIM | Peran |
| :--- | :--- | :--- |
| Nailah Syarifah Sagala | J0404241082 | Lead |
| Fachryreza Andaris A. | J0404241004 | Blue Team |
| M. Faza Munsya'ari | J0404241169 | Blue Team |
| Zahra Ridha Febyanti | J0404241105 | Red Team |

[cite: 23]

---

## Ringkasan Akhir Proyek

Tiga node pada Virtual Switch `"sassynet"` (`192.168.8.0/24`) membentuk rantai simulasi SOC: **Target Node** Ubuntu Server 22.04 LTS (`192.168.8.10` — Nginx, Python Flask API, Eclipse Mosquitto v2.0, MySQL Server 8.0 / PostgreSQL Lokal, Fail2Ban, UFW), **Attacker Node** Kali Linux (`192.168.8.100`), dan **Monitoring Node** Security Onion (`192.168.8.50`, `Span/eth0` dengan capture `eth1`)[cite: 25, 26, 27]. Yang direplikasi dari arsitektur asli SASSY (Supabase Cloud, Vercel, Render) adalah komponen layanan, protokol komunikasi, serta titik pertemuan jalur data pada VM CyberOps Lab[cite: 25].

Tiga skenario serangan dijalankan terhadap Target Node dalam kondisi **Baseline (Hardened)** yang telah menerapkan kontrol hardening pada lapisan *Access & Authentication*, *Service & Attack Surface*, serta *Data & Application*:

| # | Skenario | Hasil | Status |
| :- | :--- | :--- | :--- |
| 1 | Reconnaissance (`nmap -sV -p-`) | Port `1883/tcp` (MQTT) & `2222/tcp` (OpenSSH 8.9p1) terbuka; `3306/tcp` *closed*; `65.532` port lainnya *filtered* | Tertahan |
| 2 | SSH Brute-Force (Hydra) | Hydra gagal menembus dengan pesan `does not support password authentication (method reply 4)` | Tertahan |
| 3 | MQTT (`mosquitto_sub` & `mosquitto_pub`) | Seluruh percobaan subscribe dan publish ditolak dengan `Connection Refused: not authorised` | Tertahan |

[cite: 26, 27, 28, 29]

**Temuan Utama & Evaluasi Keamanan:**

1. **Efektivitas Hardening Lapisan Perimeter & Autentikasi.** Seluruh skenario serangan (Reconnaissance, SSH Brute-Force, dan akses MQTT tidak terotorisasi) berhasil ditahan sejak awal oleh konfigurasi hardening: kebijakan firewall UFW *default deny incoming* yang hanya membuka port `1883/tcp` dan `2222/tcp`, pengikatan database MySQL (`3306/tcp`) ke `127.0.0.1`, penonaktifan *root login* serta autentikasi berbasis password pada SSH, serta kewajiban autentikasi pada broker Mosquitto (`allow_anonymous false`)[cite: 26, 27, 28, 29].
2. **Kelemahan Enkripsi Transport MQTT.** Meskipun broker Mosquitto menolak seluruh upaya koneksi tanpa otorisasi, hasil analisis paket jaringan pada Wireshark (`eth1`) di Security Onion menunjukkan bahwa MQTT berjalan tanpa enkripsi TLS, sehingga username dan password pada paket `Connect Command` tampak jelas secara *cleartext* di *packet bytes*[cite: 29].

**Kesimpulan:** Postur hardening pada lapisan sistem operasi, jaringan, dan broker berhasil menutup celah akses tidak sah pada ketiga skenario uji[cite: 26, 27, 28, 29]. Rekomendasi penguatan lanjutan difokuskan pada penerapan enkripsi TLS pada protokol MQTT untuk mencegah kebocoran kredensial secara *cleartext* saat melintasi jaringan[cite: 29].

---

## Struktur Repositori