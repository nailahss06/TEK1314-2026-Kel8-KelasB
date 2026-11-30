# Purple Team Log — SASSY (Kelompok 8)

Target Node: `SRV-SASSY-KEL08` (Ubuntu Server 22.04 LTS — CyberOps Lab VM) — `192.168.8.10`
Attacker Node: Kali Linux (Red Team) — `192.168.8.100`
Monitoring Node: Security Onion (Blue Team) — `192.168.8.50` (`Span/eth0`, interface monitoring `eth1`)
Virtual Switch: `"sassynet"` (`192.168.8.0/24`)
Tim Pelaksana: Nailah Syarifah Sagala (Lead), Fachryreza Andaris A. (Blue Team), M. Faza Munsya'ari (Blue Team), Zahra Ridha Febyanti (Red Team).

Catatan kondisi awal: Pengujian dibagi ke dalam dua kelompok yaitu **Skenario Baseline (Hardened)** terhadap Target Node yang telah menerapkan hardening (Access \& Authentication, Service \& Attack Surface, Data \& Application) dan **Skenario DEMO (Unmitigated / Layanan Cleartext Dibuka Sementara)** untuk menguji efektivitas deteksi serta respons mitigasi. *(Catatan: Tanggal/jam spesifik seluruh eksekusi serta rincian angka jumlah alert Squert tidak tercantum di dalam PPT sehingga dikosongkan/di-skip).*

\---

## Ringkasan Skenario \& Hasil

|Skenario|Kondisi Target|Hasil Utama|
|-|-|-|
|1 Reconnaissance (Nmap)|Hardened|Port `1883/tcp` (MQTT) \& `2222/tcp` (OpenSSH 8.9p1) terbuka; `3306/tcp` closed; 65.532 port lainnya filtered|
|2 SSH Brute-Force (Hydra)|Hardened|Hydra berhenti (`does not support password authentication`, method reply 4); jalur password tertutup sejak awal|
|3 MQTT (`mosquitto\_sub` / `mosquitto\_pub`)|Hardened|Seluruh percobaan ditolak (`Connection Refused: not authorised`); paket MQTT cleartext terekam di Wireshark|
|4 DEMO — Reconnaissance (Nmap Port 21, 23)|Port 21 \& 23 dibuka|`21/tcp` (`vsftpd 2.0.8 or later`) \& `23/tcp` (`Linux telnetd`) terbuka; setelah mitigasi berubah menjadi `filtered`|
|5 DEMO — FTP Brute-Force (Hydra)|Port 21 dibuka|Kredensial `cisco` / `password` ditemukan dalam \~8 detik (`08:53:32–08:53:40`); setelah mitigasi gagal|

\---

## Skenario 1 — Reconnaissance (Nmap) \[Baseline Hardened]

**Serang** — Menjalankan `nmap -sV -p- 192.168.8.10` dari Kali (`192.168.8.100`) untuk memindai seluruh port dan versi layanan.
Hasil: Port `1883/tcp` (`open - mqtt`) dan `2222/tcp` (`open - OpenSSH 8.9p1`) terdeteksi terbuka; `3306/tcp` berstatus `closed`; serta `65.532` port lainnya berstatus `filtered`.

**Deteksi** — Memantau capture Wireshark pada `eth1` di Security Onion (`192.168.8.50`) dan memeriksa alert di Squert saat pemindaian berlangsung.
Hasil: Paket TCP (`SYN`) ke berbagai port pada `192.168.8.10` terekam di Wireshark (`eth1`); status alert di Squert dicatat.

**Analisis** — Menelaah keluaran `nmap -sV -p-` dan paket jaringan di Wireshark serta membandingkannya dengan listening port (`ss -tlnp`) dan aturan UFW. Hanya layanan yang diizinkan di UFW (`1883` \& `2222`) yang terbuka dari luar, sedangkan MySQL (`3306`) di-bind ke `127.0.0.1` sehingga tidak terekspos ke jaringan luar.

**Respons** — Mempertahankan hardening yang sudah aktif: kebijakan UFW `default deny incoming`, hanya mengizinkan port esensial (`1883/tcp` dan `2222/tcp` di-allow), serta mengikat layanan MySQL (`3306`) ke `127.0.0.1`.
Hasil: Permukaan serangan (*attack surface*) dari luar tetap terbatas pada port yang memang diperlukan.

**Verifikasi** — Meninjau ulang hasil pemindaian `nmap -sV -p-` serta memeriksa status `ufw status verbose` dan `ss -tlnp`. Terkonfirmasi tidak ada port tak terduga yang terbuka ke jaringan luar (`filtered` / `closed` / `127.0.0.1`).

\---

## Skenario 2 — SSH Brute-Force (Hydra) \[Baseline Hardened]

**Serang** — Menjalankan `hydra -l cisco -P /usr/share/wordlists/rockyou.txt -s 2222 ssh://192.168.8.10 -t 4` dari Kali (`192.168.8.100`) ke port SSH kustom `2222`.
Hasil: Serangan gagal menembus dengan pesan `\[ERROR] target ssh://192.168.8.10:2222/ does not support password authentication (method reply 4)`.

**Deteksi** — Memantau trafik jaringan pada `eth1` di Wireshark serta memeriksa log/alert di Security Onion (Squert) dan jurnal `sshd` / Fail2Ban.
Hasil: Upaya koneksi/autentikasi ke port `2222` terekam di jaringan dan berada dalam pengawasan kontrol akses / Fail2Ban (jail `sshd` aktif di port `2222` dengan `maxretry = 3`, `bantime = 600s`).

**Analisis** — Menelaah pesan error Hydra dan konfigurasi `sshd` (`PasswordAuthentication no`, `PermitRootLogin no`, `PubkeyAuthentication yes`, wajib kunci RSA 2048-bit). Server menolak autentikasi berbasis password sehingga serangan *password brute-force* menggunakan `rockyou.txt` tidak dapat dijalankan.

**Respons** — Mempertahankan layanan SSH pada port kustom `2222`, menonaktifkan `PasswordAuthentication` dan `PermitRootLogin`, mewajibkan autentikasi berbasis kunci (*key-based authentication*), serta mengaktifkan proteksi Fail2Ban (jail `sshd`).
Hasil: Jalur *password brute-force* ke SSH tertutup sejak awal (*baseline hardening*).

**Verifikasi** — Mengevaluasi ulang hasil eksekusi Hydra ke `ssh://192.168.8.10:2222` dan memverifikasi konfigurasi melalui `sshd -T`. Terkonfirmasi `passwordauthentication no` dan `permitrootlogin no` aktif, sehingga serangan *password brute-force* tetap gagal tanpa kredensial key.

\---

## Skenario 3 — MQTT (`mosquitto\_sub` \& `mosquitto\_pub`) \[Baseline Hardened]

**Serang** — Menjalankan `mosquitto\_sub -h 192.168.8.10 -t '#' -v` (tanpa kredensial/polos, serta menggunakan kredensial `sassy/sassy123` dan `admin/admin`) dan `mosquitto\_pub -h 192.168.8.10 -t 'sassy/suhuAktual' -m '999'` dari Kali (`192.168.8.100`).
Hasil: Seluruh percobaan subscribe dan publish ditolak dengan pesan `Connection error: Connection Refused: not authorised`.

**Deteksi** — Memantau paket MQTT (`Connect Command`, port `1883`) pada capture Wireshark (`eth1`) di Security Onion (`192.168.8.50`).
Hasil: Paket koneksi/autentikasi MQTT antara `192.168.8.100` dan `192.168.8.10` (port `1883`) terekam di Wireshark.

**Analisis** — Menelaah respons broker Mosquitto dan isi paket MQTT di Wireshark. Broker menolak akses yang tidak terotorisasi (`not authorised` melalui `allow\_anonymous false`), namun karena MQTT berjalan tanpa enkripsi TLS, username dan password pada paket `Connect` tampak jelas (*cleartext*) di *packet bytes*.

**Respons** — Mempertahankan autentikasi dan otorisasi pada broker Mosquitto (`allow\_anonymous false` / ACL \& kredensial valid `sassy\_client`) serta membatasi akses jaringan bila diperlukan.
Hasil: Akses baca/tulis topik MQTT (termasuk `sassy/suhuAktual`) terblokir bagi klien yang tidak berhak.

**Verifikasi** — Mengulangi perintah `mosquitto\_sub` dan `mosquitto\_pub` dari Kali serta memeriksa tangkapan Wireshark pada port `1883`. Koneksi tetap ditolak (`not authorised`); sebagai catatan lanjutan, enkripsi TLS disarankan agar kredensial MQTT tidak terlihat *cleartext* di Wireshark.

