# 04. Praktikum STP dan RSTP pada Topologi Star-Extended Redundan

Praktikum kelompok mata kuliah **Integrasi Jaringan Mandiri / Mobile**. Mengimplementasikan STP dan RSTP pada topologi star-extended yang mencerminkan jaringan gedung atau kampus, lalu membandingkan waktu pemulihan keduanya saat jalur aktif terputus.

![Topologi star-extended pada Packet Tracer](topology.png)

## Latar Belakang

Pada jaringan gedung atau kampus, tiap switch distribusi lazim memiliki dua jalur uplink ke core. Redundansi ini membuka risiko switching loop dan broadcast storm di Layer 2. Praktikum ini membuktikan lewat pengukuran, bukan hanya teori, bagaimana STP mencegah loop dan seberapa jauh RSTP lebih cepat memulihkan jaringan.

## Topologi dan Pengalamatan

| Komponen | Jumlah | Keterangan |
|----------|--------|------------|
| Switch core (S-Core) | 1 | Berada di tengah, dijadikan root bridge |
| Switch distribusi (SD1 sampai SD8) | 8 | Cisco 2960-24TT |
| PC (PC1 sampai PC8) | 8 | Satu PC per switch distribusi |

Setiap switch distribusi terhubung ke S-Core dengan **dua link redundan** (Fa0/1 dan Fa0/2) dan ke PC lewat Fa0/3. Seluruh perangkat berada di `192.168.1.0/24` dan VLAN 1 (PC1 sampai PC8 memakai `192.168.1.1` sampai `192.168.1.8`).

## Konfigurasi

```
! S-Core dijadikan root bridge
S-Core(config)# spanning-tree vlan 1 priority 4096

! Mengubah ke RSTP (Rapid PVST+) pada seluruh switch
Switch(config)# spanning-tree mode rapid-pvst
```

Verifikasi dengan `show spanning-tree` dan `show spanning-tree summary`.

### Hasil Pemilihan Root Bridge dan Peran Port (STP)

- **S-Core** terpilih sebagai root bridge (priority 4097 = 4096 + VLAN 1), seluruh port berstatus Designated dan Forwarding.
- Pada **setiap switch distribusi**: Fa0/1 = Root Port, Fa0/3 = Designated Port, dan **Fa0/2 = Alternate (Blocking)**, dengan cost 19 ke root bridge.
- Pada kondisi normal, seluruh PC saling terhubung dengan **0% loss** meskipun sebagian port diblokir.

## Hasil Perbandingan Waktu Recovery

Pengujian: `ping -t` antar PC, lalu link aktif (jalur primer) diputus.

**PC1 ke PC8**

| | STP | RSTP |
|---|-----|------|
| Waktu pemulihan | 27 detik | **1 detik** |
| Paket dikirim / diterima | 18 / 13 | 37 / 37 |
| Paket hilang | 5 (28%) | **0 (0%)** |

**PC8 ke PC1**

| | STP | RSTP |
|---|-----|------|
| Waktu pemulihan | 30 detik | **1 detik** |
| Paket dikirim / diterima | 19 / 14 | 27 / 27 |
| Paket hilang | 5 (27%) | **0 (0%)** |

### Analisis Singkat

Pemulihan STP sekitar 27 sampai 30 detik sesuai teori (listening 15 detik + learning 15 detik), sedangkan RSTP sekitar 1 detik tanpa paket hilang. Jumlah paket terkirim berbeda tiap pengujian karena `ping -t` dihentikan manual, sehingga yang dibandingkan adalah waktu pemulihan dan paket hilang. RSTP lebih sesuai untuk jaringan yang membutuhkan ketersediaan tinggi.

## Isi Folder

| File | Keterangan |
|------|------------|
| `Laporan_STP_RSTP_Star_Extended.pdf` | Laporan lengkap |
| `topology.png` | Topologi pada Packet Tracer |
| `topology-concept.png` | Ilustrasi konsep star-extended dan jalur yang diblokir STP |

File `.pkt` untuk proyek ini tidak tersedia, jadi dokumentasi lengkap (konfigurasi, tangkapan layar, hasil) ada di laporan.


## Referensi Utama

IEEE 802.1D-2004; Perlman, R. (1985), algoritma spanning tree; Cisco Networking Academy (2020), CCNA v7: Modul STP.
