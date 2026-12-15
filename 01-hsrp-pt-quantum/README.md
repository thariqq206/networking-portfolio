# 01. Implementasi HSRP untuk High Availability Jaringan (Studi Kasus PT. Quantum Jakarta)

Proyek kelompok mata kuliah **Integrasi Jaringan Mandiri / Mobile**. Merancang ulang jaringan PT. Quantum Jakarta dari satu jalur menjadi dua jalur berbasis **Hot Standby Router Protocol (HSRP)** di Cisco Packet Tracer, lalu mengukur kinerja failover-nya.

![Topologi 2: jaringan dengan HSRP](topology-after.png)

## Latar Belakang

Pada studi kasus PT. Quantum Jakarta (Suhanda dkk., 2022), jaringan hanya memiliki satu jalur komunikasi. Bila router gateway gagal, seluruh pengiriman data dari setiap divisi ikut lumpuh (**single point of failure**). Proyek ini mereplikasi rancangan pada jurnal tersebut, menambahkan router cadangan, lalu mengukur failover berdasarkan lima metrik: convergence time, packet loss, throughput, failover, dan availability.

## Rancangan Jaringan

| | Topologi 1 (sebelum) | Topologi 2 (sesudah HSRP) |
|---|---|---|
| Jalur | Tunggal: Router Utama, Router Active, Switch0 | Ganda (belah ketupat): ditambah Router Backup paralel |
| Redundansi gateway | Tidak ada | HSRP grup 1 |
| Default gateway klien | IP router | IP virtual `192.168.1.100` |

Perangkat: 3 router Cisco 2911 (Router Utama, Router Active, Router Backup), 8 switch Cisco 2960-24TT (Switch0 + 7 access switch divisi), 1 Hub-PT, 21 PC, dan 7 printer. Tujuh divisi (DOSM, DHUK, Pemasaran, IT, Logistik, Manajemen, DRKH) masing-masing memiliki 3 PC dan 1 printer. Jumlah PC dikurangi dari 56 (jurnal) menjadi 21 agar simulasi OSPF, hello HSRP, dan continuous ping tetap ringan.

### Pengalamatan

| Perangkat | Interface | IP Address | Keterangan |
|-----------|-----------|------------|------------|
| Router Utama | Gi0/0 | 172.16.1.2/24 | WAN ke Router Active |
| Router Utama | Gi0/1 | 172.22.1.2/24 | WAN ke Router Backup |
| Router Active | Gi0/0 | 172.16.1.4/24 | WAN ke Router Utama |
| Router Active | Gi0/1 | 192.168.1.1/24 | LAN, HSRP priority 200 |
| Router Backup | Gi0/0 | 172.22.1.4/24 | WAN ke Router Utama |
| Router Backup | Gi0/1 | 192.168.1.3/24 | LAN, HSRP priority 150 |
| HSRP grup 1 | Virtual | 192.168.1.100/24 | Default gateway klien |

PC dan printer memakai IP statis `192.168.1.10` sampai `192.168.1.79` dengan gateway `192.168.1.100`.

## Konfigurasi Utama

- **HSRP grup 1** pada Gi0/1: Router Active priority **200**, Router Backup priority **150**, IP virtual `192.168.1.100`
- **Preempt** aktif, sehingga Router Active merebut kembali peran setelah pulih
- **Interface tracking** (`standby 1 track`) pada Gi0/0
- **Routing dinamis OSPF** (process ID 100, area 0) pada ketiga router

Verifikasi dengan `show standby brief` (status Active dan Standby) dan tabel ARP yang menunjukkan MAC virtual HSRP `0000.0C07.AC01`.

## Metode Pengujian

Continuous ping (`ping -t`) dari PC ke IP virtual, lalu interface Gi0/1 Router Active dimatikan (`shutdown`) sehingga Router Backup mengambil alih. Pengujian diulang **5 kali**.

## Hasil

| Metrik | Hasil rata-rata | Keterangan |
|--------|-----------------|------------|
| Convergence time | **12,99 detik** | Rentang 12,51 sampai 13,65 detik |
| Packet loss | **5,50%** | 2 paket hilang pada setiap percobaan |
| Availability | **73,83%** | Pada jendela uji sekitar 50 detik |
| Throughput | **177,3 bps** | Hanya menghitung payload ICMP 32 byte, bukan kapasitas link |
| Failover | **TRUE** | Router Backup menggantikan Router Active tanpa ubah konfigurasi PC |

### Analisis Singkat

- Convergence time sekitar 13 detik sejalan dengan timer bawaan HSRP (hello 3 detik, holdtime 10 detik). Sisa 2 sampai 3 detik diduga berasal dari ARP, perhitungan ulang OSPF, dan timeout ICMP di simulator.
- Availability 73,83% menggambarkan dampak satu kali failover pada jendela uji yang pendek, bukan ketersediaan jangka panjang.
- Pada konfigurasi, tracking dengan decrement bawaan 10 menurunkan priority Router Active dari 200 ke 190 (masih di atas 150), sehingga tracking saja belum memicu perpindahan peran. Failover pada pengujian terjadi karena interface LAN yang menjalankan HSRP dimatikan.

### Pengembangan Selanjutnya

Memperpendek timer (`standby 1 timers 1 3`), mengatur decrement tracking (misalnya 60), menerapkan VLAN dan ACL antar-divisi, serta membandingkan HSRP dengan VRRP dan GLBP.

## Isi Folder

| File | Keterangan |
|------|------------|
| `Praktikum_HSRP_Kelompok_2.pkt` | File simulasi Cisco Packet Tracer |
| `Laporan_HSRP_PT_Quantum.pdf` | Laporan lengkap |
| `topology-before.png` | Topologi 1 (sebelum HSRP) |
| `topology-after.png` | Topologi 2 (sesudah HSRP) |


## Referensi Utama

Suhanda, Y., dkk. (2022), studi kasus PT. Quantum Jakarta; Li dkk. (1998), RFC 2281 (HSRP); Moy (1998), RFC 2328 (OSPF).
