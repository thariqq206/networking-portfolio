Networking Portfolio

Kumpulan praktikum dan proyek jaringan komputer yang saya kerjakan di mata kuliah Integrasi Jaringan Mandiri / Mobile dan Jaringan Komputer / IoT, Program Studi Sistem dan Teknologi Informasi, Fakultas Teknik, Universitas Negeri Jakarta (2026).

Setiap proyek berisi laporan lengkap (PDF), file simulasi Cisco Packet Tracer (.pkt, jika ada), gambar topologi, dan README yang merangkum skenario, konfigurasi, serta hasil pengujian.

Daftar Proyek
#	Proyek	Topik	Tools	Jenis	File
01	HSRP pada Jaringan PT. Quantum Jakarta	Redundansi gateway (Layer 3), failover, OSPF	Cisco Packet Tracer	Kelompok	Laporan + .pkt
02	Praktikum HSRP (Pertemuan 13)	Konfigurasi HSRP 2 router, uji failover	Cisco Packet Tracer	Individu	Laporan + .pkt
03	Praktikum STP dan RSTP (Pertemuan 6)	Root bridge, port blocking, PortFast, perbandingan konvergensi	Cisco Packet Tracer	Individu	Laporan + .pkt
04	STP dan RSTP pada Topologi Star-Extended Redundan	STP/RSTP pada 1 core + 8 switch distribusi	Cisco Packet Tracer	Kelompok	Laporan
05	Keamanan Telnet dan SSH pada VM Linux	Analisis paket Wireshark, hardening SSH	VMware, Ubuntu Server, Wireshark	Individu	Laporan
Ringkasan Hasil
Proyek	Hasil utama
01 HSRP PT. Quantum	Failover berhasil (5 percobaan), convergence time rata-rata 12,99 detik, packet loss 5,50%
02 HSRP Pertemuan 13	Failover berhasil (3 percobaan), convergence time rata-rata 9,12 detik, packet loss 6,73%
03 STP/RSTP Pertemuan 6	STP pulih ±25 detik, RSTP ±1 detik; PortFast menurunkan packet loss dari 42% ke 0%
04 STP/RSTP Star-Extended	STP pulih 27 sampai 30 detik (5 paket hilang), RSTP ±1 detik (0 paket hilang)
05 Telnet vs SSH	Kredensial Telnet terbaca plaintext di Wireshark, sedangkan SSH terenkripsi penuh
Cara Membuka File .pkt
Install Cisco Packet Tracer (gratis lewat Cisco Networking Academy).
Buka file .pkt dari folder proyek (File > Open).
Perangkat dapat dikonfigurasi dan diuji ulang langsung dari tab CLI dan Desktop masing-masing perangkat.
Struktur Repositori
networking-portfolio/
├── README.md
├── 01-hsrp-pt-quantum/
├── 02-hsrp-pertemuan-13/
├── 03-stp-rstp-pertemuan-6/
├── 04-stp-rstp-star-extended/
└── 05-telnet-ssh-hardening/

Setiap folder proyek memuat README.md, gambar topologi atau tangkapan layar, laporan PDF, dan file .pkt (jika ada).

Catatan

Seluruh pengukuran pada proyek Packet Tracer dilakukan di simulator yang tidak berjalan tepat real-time, sehingga angka waktu (convergence, recovery) bersifat indikatif dan dapat berbeda pada perangkat sungguhan.
