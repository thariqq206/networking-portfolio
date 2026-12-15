# 03. Praktikum STP dan RSTP dengan Cisco Packet Tracer

Praktikum individu **Pertemuan 6**, mata kuliah **Integrasi Jaringan Mandiri / Mobile**. Mengamati cara kerja Spanning Tree Protocol (STP), menentukan root bridge, melihat port yang diblokir, lalu membandingkan waktu pemulihan STP dan RSTP, serta menguji PortFast.

![Topologi praktikum STP dan RSTP](Topologi.jpg)

## Latar Belakang

Jalur redundan antar switch di Layer 2 menimbulkan **switching loop**, karena frame Ethernet tidak punya TTL sehingga broadcast bisa berputar tanpa henti (broadcast storm). STP memblokir sebagian port secara logis agar topologi bebas loop namun tetap menyimpan jalur cadangan. Kelemahan STP klasik adalah konvergensi sekitar 30 sampai 50 detik, yang dipercepat oleh RSTP (IEEE 802.1w).

## Topologi dan Pengalamatan

3 switch Cisco 2960 terhubung full mesh (membentuk segitiga loop) dan 3 PC dalam jaringan `192.168.1.0/24`.

| PC | Terhubung ke | IP Address |
|----|--------------|------------|
| PC1 | Switch0 | 192.168.1.1/24 |
| PC2 | Switch1 | 192.168.1.2/24 |
| PC3 | Switch2 | 192.168.1.3/24 |

## Konfigurasi

```
! Root bridge dan cadangan
Switch0(config)# spanning-tree vlan 1 priority 4096
Switch1(config)# spanning-tree vlan 1 priority 8192

! Mengubah ke RSTP (Rapid PVST+) pada ketiga switch
SwitchX(config)# spanning-tree mode rapid-pvst

! PortFast pada port ke PC
Switch(config-if)# spanning-tree portfast
```

### Hasil Pemilihan Root Bridge dan Peran Port

| Switch | Bridge ID priority | Fa0/1 | Fa0/2 | Fa0/3 |
|--------|--------------------|-------|-------|-------|
| Switch0 (root bridge) | 4097 (4096) | Desg FWD | Desg FWD | Desg FWD |
| Switch1 | 8193 (8192) | Root FWD | Desg FWD | Desg FWD |
| Switch2 | 32769 (default) | **Altn BLK** | Root FWD | Desg FWD |

Hanya satu port yang diblokir, yaitu Fa0/1 pada Switch2, dan port itulah yang memutus loop pada segitiga switch.

## Hasil Perbandingan STP vs RSTP

Pengujian: `ping -t` dari PC2 ke PC3 saat link antar switch dimatikan.

| Parameter | STP (IEEE 802.1D) | RSTP (IEEE 802.1w) |
|-----------|-------------------|--------------------|
| Paket dikirim / diterima / hilang | 26 / 21 / 5 | 16 / 15 / 1 |
| Waktu konvergensi (praktikum) | **±25 detik** | **±1 detik** |
| Waktu konvergensi (teori) | 30 sampai 50 detik | 1 sampai 2 detik |
| Packet loss | 20% | 7% |

RSTP tidak bergantung pada timer listening dan learning. Ia memakai mekanisme proposal/agreement dan peran **Alternate Port** yang langsung menggantikan Root Port.

## Hasil Pengujian PortFast

Pengujian: port ke PC3 (Fa0/3) di-`shutdown` lalu `no shutdown`, kemudian langsung `ping -t` ke PC1.

| Parameter | Tanpa PortFast | Dengan PortFast |
|-----------|----------------|-----------------|
| Paket dikirim / diterima / hilang | 12 / 7 / 5 | 7 / 7 / 0 |
| Packet loss | 42% | **0%** |

Dengan PortFast, port akses langsung masuk ke forwarding tanpa tahap listening dan learning. Untuk keamanan, PortFast lazimnya dipasangkan dengan BPDU Guard.

## Isi Folder

| File | Keterangan |
|------|------------|
| `pertemuan_6.pkt` | File simulasi Cisco Packet Tracer |
| `Laporan_Praktikum_STP_RSTP.pdf` | Laporan lengkap |
| `topology.png` | Gambar topologi |

## Referensi Utama

IEEE 802.1D-2004; Perlman, R. (1985), algoritma spanning tree; Cisco Networking Academy (2020), CCNA v7: Modul STP.
