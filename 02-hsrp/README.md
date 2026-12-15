# 02. Praktikum HSRP (Hot Standby Router Protocol) dengan Cisco Packet Tracer

Praktikum individu **Pertemuan 13**, mata kuliah **Integrasi Jaringan Mandiri / Mobile**. Mengonfigurasi HSRP pada dua router, memverifikasi peran Active dan Standby, lalu menguji failover.

![Topologi praktikum HSRP](topology.png)

## Latar Belakang

Pada LAN biasa, semua host hanya memiliki satu default gateway. Jika router itu mati, seluruh host kehilangan akses keluar walaupun ada router lain (**single point of failure**). HSRP, protokol FHRP milik Cisco, menggabungkan beberapa router menjadi satu router virtual dengan satu IP dan satu MAC virtual, sehingga router cadangan dapat mengambil alih tanpa mengubah konfigurasi host.

## Topologi dan Pengalamatan

2 router Cisco 1841, 1 switch Cisco 2960, dan 2 PC dalam satu segmen `192.168.10.0/24`, dihubungkan dengan kabel straight-through.

| Perangkat | Interface | IP Address | Gateway / IP Virtual | Peran |
|-----------|-----------|------------|----------------------|-------|
| R1 | Fa0/0 | 192.168.10.1/24 | 192.168.10.254 | HSRP Active (priority 110, preempt) |
| R2 | Fa0/0 | 192.168.10.2/24 | 192.168.10.254 | HSRP Standby (priority 100) |
| PC0 | NIC | 192.168.10.10/24 | 192.168.10.254 | Client 1 |
| PC1 | NIC | 192.168.10.11/24 | 192.168.10.254 | Client 2 |

## Konfigurasi HSRP

```
! R1 (Active)
interface fa0/0
 standby 1 ip 192.168.10.254
 standby 1 priority 110
 standby 1 preempt

! R2 (Standby)
interface fa0/0
 standby 1 ip 192.168.10.254
 standby 1 priority 100
```

Verifikasi dengan `show standby brief` (R1 berstatus Active, Standby `192.168.10.2`, Virtual IP `192.168.10.254`) dan `show ip arp` (MAC virtual HSRP grup 1: `0000.0C07.AC01`).

## Metode Pengujian

Dari PC dijalankan `ping -t 192.168.10.254`, lalu interface Fa0/0 pada R1 dimatikan (`shutdown`) sehingga R2 mengambil alih. Pengujian diulang **3 kali**.

## Hasil

| Percobaan | Convergence (detik) | Paket dikirim | Hilang | Loss |
|-----------|---------------------|---------------|--------|------|
| 1 | 8,84 | 29 | 2 | 6,90% |
| 2 | 8,76 | 34 | 2 | 5,88% |
| 3 | 9,75 | 27 | 2 | 7,41% |
| **Rata-rata** | **9,12** | | | **6,73%** |

| Metrik | Nilai | Keterangan |
|--------|-------|------------|
| Convergence time | 9,12 detik | Sesuai teori: hello 3 detik, holdtime 10 detik |
| Packet loss | 6,73% | Packet Tracer menampilkan 6% sampai 8% karena pembulatan |
| Throughput | 256 Kbps | Berdasarkan asumsi latency 1 ms per paket 32 byte |
| Failover | TRUE | R2 menggantikan R1 tanpa ubah konfigurasi PC |
| Availability | 79,51% | Dari percobaan dengan nilai tertinggi (34 detik aktif dari total 42,76 detik) |

### Analisis Singkat

Waktu sekitar 9 detik terjadi karena R2 harus menunggu holdtime habis tanpa menerima hello dari R1, lalu berpindah dari Standby ke Active dan mengambil alih IP serta MAC virtual. Hasil konsisten pada ketiga percobaan (selalu 2 paket hilang). Waktu ini dapat dipercepat dengan memperkecil timer (`standby 1 timers`).

## Isi Folder

| File | Keterangan |
|------|------------|
| `praktikum_14.pkt` | File simulasi Cisco Packet Tracer |
| `Laporan_Praktikum_HSRP.pdf` | Laporan lengkap |
| `topology.png` | Gambar topologi |

## Referensi Utama

Li dkk. (1998), RFC 2281 (HSRP); Nadas (2010), RFC 5798 (VRRP); Cisco Networking Academy (2020), CCNA v7: First Hop Redundancy Protocols.
