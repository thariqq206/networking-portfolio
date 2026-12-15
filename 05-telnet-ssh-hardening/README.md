# 05. Konfigurasi dan Analisis Keamanan Telnet dan SSH pada Virtual Machine Linux

Praktikum individu mata kuliah **Jaringan Komputer / IoT**. Membandingkan Telnet dan SSH melalui instalasi, pengujian koneksi, dan analisis paket menggunakan Wireshark, lalu menerapkan hardening dasar pada SSH server.

| Telnet (plaintext) | SSH (terenkripsi) |
|---|---|
| ![Wireshark Telnet](wireshark-telnet.png) | ![Wireshark SSH](wireshark-ssh.png) |

## Latar Belakang

Telnet mengirim seluruh data, termasuk username dan password, dalam bentuk **plaintext** sehingga rentan disadap. SSH hadir sebagai pengganti dengan enkripsi pada seluruh sesi. Praktikum ini membuktikan perbedaannya secara langsung dan menunjukkan langkah penguatan keamanan SSH.

## Lingkungan

- **VMware Workstation/Player** sebagai platform virtualisasi
- **Ubuntu Server** (VM) sebagai target Telnet dan SSH server
- **PuTTY / terminal bawaan** sebagai client
- **Wireshark** untuk capture dan analisis paket

## Langkah Pengerjaan

1. **Telnet server**: instal paket `telnetd` (berjalan lewat super-server `inetutils-inetd`), aktifkan entri telnet di `/etc/inetd.conf`, restart `inetutils-inetd`, dan verifikasi port 23.
2. **SSH server**: instal `openssh-server`, aktifkan dengan `systemctl enable ssh`, dan verifikasi port 22.
3. **Pengujian koneksi** dari client (`telnet <IP>` dan `ssh <user>@<IP>`) setelah konektivitas dasar dipastikan dengan `ping`.
4. **Capture Wireshark** selama login kedua protokol, dianalisis dengan **Follow TCP Stream**.
5. **Hardening SSH** lewat `/etc/ssh/sshd_config`.

## Hasil Analisis Wireshark

| Aspek | Telnet | SSH |
|-------|--------|-----|
| Isi Follow TCP Stream | Terbaca penuh: username, password, prompt shell, perintah, dan output | Data biner acak (ciphertext) |
| Echo karakter | Tiap karakter yang diketik terlihat dikirim satu per satu | Tidak terbaca |
| Yang terlihat jelas | Seluruh sesi | Hanya versi protokol dan daftar algoritma di awal (negosiasi key exchange) |

Telnet tidak memberikan perlindungan kerahasiaan sama sekali, sedangkan SSH menjamin kerahasiaan lewat enkripsi simetris yang disepakati saat key exchange.

## Risiko Telnet di Lingkungan Produksi

- **Sniffing kredensial**: username dan password dapat ditangkap dengan Wireshark atau tcpdump
- **Man-in-the-Middle**: tidak ada verifikasi identitas server (tidak ada host key)
- **Session hijacking**: tidak ada enkripsi maupun autentikasi kuat pada level sesi
- **Tidak ada integritas data**: perintah dan output berpotensi dimodifikasi tanpa terdeteksi

## Hardening SSH

Konfigurasi pada `/etc/ssh/sshd_config`, lalu `sudo systemctl restart ssh`:

```
Port 2222
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
```

| Konfigurasi | Manfaat |
|-------------|---------|
| `Port 2222` | Mengurangi serangan otomatis yang menargetkan port 22 |
| `PermitRootLogin no` | Mengurangi dampak jika kredensial bocor, karena harus login akun biasa lalu `sudo` |
| `PubkeyAuthentication yes` + `PasswordAuthentication no` | Tahan brute-force dan dictionary attack, private key tidak pernah dikirim lewat jaringan |

Konfigurasi tambahan yang dibahas di laporan: `MaxAuthTries`, `AllowUsers`, `ClientAliveInterval` / `ClientAliveCountMax`, dan `Protocol 2`.

## Kesimpulan

SSH sangat direkomendasikan sebagai pengganti Telnet, terutama di lingkungan produksi dan jaringan publik. Telnet sebaiknya hanya dipakai pada kondisi yang benar-benar terisolasi (misalnya jaringan lab tertutup atau perangkat legacy), atau sekadar untuk mengecek ketersediaan port (`telnet <host> <port>`).

## Isi Folder

| File | Keterangan |
|------|------------|
| `Laporan_Telnet_SSH.pdf` | Laporan lengkap |
| `wireshark-telnet.png` | Follow TCP Stream sesi Telnet |
| `wireshark-ssh.png` | Follow TCP Stream sesi SSH |

Proyek ini berbasis VM Linux, jadi tidak ada file Packet Tracer (`.pkt`).

## Referensi Utama

Postel & Reynolds (1983), RFC 854 (Telnet); Ylonen & Lonvick (2006), RFC 4251 (SSH Architecture); OpenSSH Project, manual pages; Canonical, Ubuntu Server Documentation.
