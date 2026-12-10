# Take-Home-Assessment-AI-Assisted-IT-Support-Intern-Onero-Solutions

## 1. Tabel Triage & Prioritas Penanganan

### Tabel Triage Tiket (Snapshot 09:10 WIB)

| ID Tiket | Kelompok Insiden | Prioritas & Alasan | Owner Tujuan | Status | Aksi Berikutnya | Waktu Follow-up |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| APP-01 | INC-001 (Induk: Gangguan Portal Operasional) | P1 - Fungsi utama (`GET /api/work-items`) error untuk banyak user (14 terlapor) dan belum ada workaround yang terkonfirmasi (R01, R02). | Tim Aplikasi / Platform (koordinasi lewat Lead Support) | Eskalasi P1 | Kirim laporan eskalasi P1 beserta bukti A01-A06; minta pengecekan pool koneksi DB dan rilis v2.4. | Ack maks 5 menit (09:15 WIB); update klien maks 15 menit (09:17 WIB). |
| APP-02 | INC-001 (Anak: Ditautkan ke APP-01) | P1 - Gejala sama (`HTTP 503` pada daftar pekerjaan) dari koneksi remote; bukti gangguan lintas jaringan (A03, A05). Tetap disimpan dan ditautkan (R08). | Tim Aplikasi / Platform (ikut induk INC-001) | Tertaut ke INC-001 | Minta daftar 3 user unit B untuk deduplikasi data; pantau pemulihan bareng INC-001. | Ikut ritme INC-001 (maks 15 menit / 09:19 WIB). |
| IT-01 | INC-002 (Terpisah: Masalah DNS PC-A) | P2 - Satu komputer (PC-A) tidak bisa buka intranet/webmail internal, tapi PC-B di LAN yang sama aman (N01-N05). Tidak ada bukti gangguan massal (R02). | Tim IT Office / Network | Investigasi / Tunggu Izin | Minta user simpan file Word; minta izin PIC untuk cek setting DNS PC-A dan kembalikan ke `10.20.0.53`. | Update ke PIC/user maks 30 menit (09:36 WIB). |

### Penjelasan Tautan Insiden & Urutan Penanganan

APP-01 dan APP-02 tetap disimpan sebagai dua tiket terpisah, tapi ditautkan ke satu insiden induk yang sama (INC-001) sesuai aturan R08. Hasil probe di A05 menunjukkan endpoint `GET /api/work-items` gagal dengan `HTTP 503` baik dari jaringan kantor maupun remote pada pukul 09:05 WIB. Ini memastikan bahwa kedua laporan tersebut berasal dari satu masalah terpusat di sisi portal/database, bukan kendala koneksi lokal masing-masing pelapor.

Untuk urutan penanganannya, eskalasi P1 pada INC-001 (APP-01 & APP-02) jadi prioritas utama di 5 menit pertama. Saya akan menyusun ringkasan insiden dan mengirimkannya ke Lead Support serta on-call Tim Aplikasi/Platform sebagai satu owner utama. Sembari menunggu acknowledgment 5 menit dari tim aplikasi, tiket IT-01 (INC-002) bisa langsung dikerjakan secara paralel: saya catat tiketnya, kirim respons awal agar user PC-A menyimpan dokumen Word-nya dulu, lalu delegasikan eksekusi teknisnya ke Tim IT Office/Network sebagai owner P2. Dengan begitu, penanganan PC-A tidak menahan eskalasi P1.

## 2. Kasus 1: Analisis, Incident Report/Eskalasi & Update Klien

### Incident Report & Draft Eskalasi (INC-001)

- ID Insiden & Tiket Terkait: INC-001 (Tiket Induk: APP-01; Tiket Tertaut: APP-02).
- Prioritas & Owner Tujuan: P1 - Ditujukan ke On-Call Tim Aplikasi / Platform dengan koordinasi lewat Lead Support.
- Awal Gangguan Teramati: Error pertama tercatat di log pada pukul 09:01:08 WIB (`request_id=sim-a02`), setelah request terakhir sebelumnya masih sukses pada pukul 08:59:12 WIB (`request_id=sim-a01`, `duration_ms=180`).

Dampak Dilaporkan vs. Terverifikasi:
- Dilaporkan: 14 user dari Unit A (APP-01) dan 3 user remote dari Unit B (APP-02) gagal membuka halaman daftar pekerjaan (total 17 laporan mentah).
- Terverifikasi: Kegagalan fungsi `GET /api/work-items` (`HTTP 503`) sudah terkonfirmasi secara teknis dari probe kantor maupun remote pada pukul 09:05 WIB (A05). Jumlah user unik yang terdampak belum bisa dipastikan karena daftar nama user dari kedua unit belum diterima.
Bukti Utama:
- A01 (08:58 WIB): Catatan rilis aplikasi v2.4 selesai dilakukan tim aplikasi.
- A03 (09:01:08-09:04:15 WIB): Tiga request `GET /api/work-items` (`sim-a02`, `sim-a03`, `sim-a04`) gagal dengan `status=503` setelah mencapai timeout `3000ms`, diikuti error `code=DB_POOL_ACQUIRE_TIMEOUT` (No database connection acquired within 3000ms).
- A04 (09:03:00 WIB): `GET /healthz` merespons `status=200 body=alive`, tapi endpoint ini cuma mengecek proses aplikasi hidup, bukan koneksi database (R01).
- A05 (09:05 WIB): Probe dari jaringan kantor dan remote sama-sama menghasilkan `GET /api/work-items status=503`.
- A06 (09:05 WIB): Snapshot aplikasi menunjukkan pool koneksi penuh: `app_db_pool_in_use=30` dari `app_db_pool_max=30`, dengan `app_db_pool_waiters=12`.

Hipotesis & Batas Kesimpulan:
- Hipotesis Utama: Terjadi kehabisan koneksi pada database connection pool aplikasi (30 dari 30 koneksi terpakai penuh dengan 12 antrean) yang dipicu setelah rilis v2.4 pukul 08:58 WIB, misalnya karena connection leak atau perubahan konfigurasi pool.
- Hipotesis Alternatif: Terjadi hambatan atau lonjakan beban pada server database eksternal (seperti query lock atau latensi tinggi) yang kebetulan muncul berdekatan dengan waktu rilis v2.4.
- Data Tambahan yang Diperlukan: Status kesehatan server database, log slow query atau lock pada database, perbandingan (diff) konfigurasi sebelum dan sesudah rilis v2.4, hasil uji regresi rilis, serta daftar nama user unik dari Unit A dan Unit B.
- Permintaan Tindakan Spesifik: Meminta Tim Aplikasi/Platform mengecek penyebab tertahannya 30 koneksi aktif di connection pool, meninjau perubahan pada rilis v2.4, serta menyiapkan opsi mitigasi atau rollback sesuai kewenangan tim aplikasi.
- Tindakan Awal Aman (Intern): Mengumpulkan dan mencocokkan log A01-A06, menautkan APP-02 ke APP-01 tanpa mengubah setting server atau database (R05), dan meminta daftar user unik ke koordinator Unit A serta Unit B.
- Penanggung Jawab & Langkah Follow-up: Lead Support mengawal eskalasi ini. Jika on-call tim aplikasi belum membalas acknowledgment dalam 5 menit (pukul 09:15 WIB), Lead Support langsung melakukan follow-up lewat jalur eskalasi cadangan sesuai aturan R03.
- Syarat Menyatakan Pulih / Selesai: Insiden baru boleh dinyatakan pulih jika: (1) metrik `app_db_pool_in_use` turun ke batas normal dan `app_db_pool_waiters=0`, (2) `GET /api/work-items` kembali merespons `HTTP 200` dari lokasi kantor maupun remote (bukan cuma `/healthz`), dan (3) PIC klien dari Unit A dan Unit B mengonfirmasi pekerjaan sudah bisa diproses kembali (R01, R04, R08).

### Draft Update Klien (INC-001)

> Halo Tim Unit A dan Unit B, kami mengonfirmasi adanya gangguan pada Portal Operasional sejak pukul 09.01 WIB yang menyebabkan halaman daftar pekerjaan menampilkan pesan Service Unavailable (503) bagi pengguna kantor maupun remote. Saat ini insiden telah kami eskalasikan dengan prioritas tertinggi kepada tim aplikasi untuk menangani kendala antrean koneksi database. Karena investigasi teknis masih berlangsung, kami belum dapat memberikan estimasi waktu pemulihan (ETA) yang pasti. Kami akan menyampaikan pembaruan status berikutnya paling lambat 15 menit lagi pada pukul 09.25 WIB. Terima kasih atas kesabaran Anda.


## 3. Kasus 2: Analisis, Langkah Pemeriksaan & Respons Pengguna

### Analisis & Hipotesis (IT-01 / INC-002)

Hipotesis 1 (Utama): Alamat DNS Server pada PC-A salah arah.
- Bukti Pendukung: Output `ipconfig /all` (N01) menunjukkan DNS PC-A mengarah ke `10.20.0.99`, padahal kebijakan DNS internal kantor adalah `10.20.0.53` (R07) seperti yang terpasang di PC-B (N04). Saat dites dengan `nslookup` default ke `10.20.0.99`, hasilnya request timed out, sedangkan saat diarahkan langsung ke `10.20.0.53` domain `intranet.example.test` berhasil diterjemahkan ke `192.0.2.40` (N03). Konektivitas dasar ke gateway (`ping 10.20.0.1`) dan port web (`Test-NetConnection 192.0.2.40 -Port 443`) juga normal (N02).
- Batas Kesimpulan: Hasil `ipconfig` tidak menjelaskan siapa atau mekanisme apa yang mengubah DNS PC-A jadi `10.20.0.99`. Selain itu, port 443 yang terbuka belum menjamin webmail internal langsung bisa login setelah DNS diperbaiki (R08).

Hipotesis 2 (Alternatif): Host `10.20.0.99` tidak menjalankan layanan DNS atau tidak punya zona internal.
- Bukti Pendukung: Query `nslookup` ke `10.20.0.99` berakhir dengan DNS request timed out (N03), menandakan IP tersebut memang berada di segmen LAN yang sama tapi tidak melayani resolusi nama internal.
- Batas Kesimpulan: Fungsi sebenarnya dari alamat IP `10.20.0.99` di jaringan kantor belum diketahui tanpa mengecek dokumentasi aset jaringan IT Office.

### Usulan Langkah Pemeriksaan & Tindak Lanjut

1. Meminta user menyimpan dokumen Word (Keselamatan Kerja): Minta user menyimpan file Word offline yang sedang terbuka ke penyimpanan lokal sebelum pemeriksaan dilakukan. Tujuannya agar pekerjaan user tidak hilang (R06). Prediksi hasil: dokumen tersimpan aman. Izin: konfirmasi langsung dari user. Risiko: sangat rendah.
2. Mengecek sumber konfigurasi IPv4/DNS pada PC-A (Read-Only): Periksa setting adaptor jaringan Windows untuk melihat apakah DNS `10.20.0.99` diisi secara statis atau didapat dari DHCP, serta lakukan renew DHCP jika disetujui. Tujuannya mencari penyebab DNS PC-A berbeda meski `DHCP Enabled: Yes` (N01). Prediksi hasil: jika ditemukan isian statis `10.20.0.99`, hipotesis 1 terbukti; jika berasal dari DHCP, masalahnya ada di distribusi DHCP. Izin: persetujuan PIC klien untuk memeriksa perangkat (R05). Risiko: rendah karena cuma membaca setting.
3. Menguji akses webmail internal dari PC-B: Cek alamat URL dan akses webmail internal menggunakan PC-B (yang memakai DNS `10.20.0.53`). Tujuannya memastikan layanan webmail internal memang aktif dan bergantung pada DNS internal yang sama. Prediksi hasil: jika webmail terbuka normal di PC-B, kendala di PC-A murni karena resolusi DNS. Izin: izin user PC-B dan PIC klien. Risiko: sangat rendah.
4. Memeriksa status IP `10.20.0.99` oleh Tim IT Office/Network: Minta tim jaringan mengecek kepemilikan IP `10.20.0.99` di daftar IP LAN kantor. Tujuannya memastikan tidak ada server DNS tidak resmi atau salah setting di subnet `10.20.0.0/24`. Prediksi hasil: peran host `10.20.0.99` teridentifikasi. Izin: otoritas Tim IT Office/Network. Risiko: sangat rendah.

### Opsi Pemulihan Bersyarat (PC-A)

- Persetujuan: Penyesuaian DNS PC-A hanya dijalankan setelah file Word user disimpan (R06) dan mendapat persetujuan dari PIC Klien serta Tim IT Office/Network (R04, R05). Router kantor tidak direstart karena gateway dan PC-B berfungsi normal.
- Pencatatan Baseline: Sebelum melakukan perubahan, catat dan simpan screenshot keluaran lengkap `ipconfig /all` serta setting IPv4 adaptor Ethernet PC-A (`IPv4: 10.20.0.27`, `DNS: 10.20.0.99`).
- Langkah Pemulihan & Rollback: Ubah setting DNS adaptor Ethernet PC-A agar memperoleh DNS otomatis dari DHCP (`10.20.0.53`) atau arahkan ke DNS internal resmi `10.20.0.53` sesuai SOP IT Office, lalu jalankan flush DNS cache. Jika muncul kendala koneksi baru, kembalikan setting DNS adaptor ke nilai baseline awal (`10.20.0.99`) dan eskalasikan ke Tim IT Office/Network.
- Validasi Bersama User: Minta user membuka kembali `https://intranet.example.test` dan webmail internal di browser untuk memastikan halaman terbuka normal dan proses login berjalan lancar.
- Perbedaan Pemulihan PC vs. Portal: Pemulihan PC-A (IT-01) hanya mengubah setting lokal pada satu komputer setelah mendapat izin PIC, sedangkan pemulihan Portal (INC-001) menyangkut infrastruktur aplikasi/database terpusat yang ditangani Tim Aplikasi/Platform karena berdampak ke banyak user lintas lokasi.

### Draft Respons Pengguna (PC-A)

> Halo, terima kasih atas laporannya. Kami memahami kendala Anda dalam mengakses intranet dan webmail internal sejak pukul 08.55 WIB. Berdasarkan pemeriksaan awal, koneksi jaringan PC Anda ke gateway sebenarnya normal, namun alamat server DNS pada PC Anda tercatat mengarah ke 10.20.0.99, bukan server DNS internal kantor (10.20.0.53). Anda tidak perlu me-restart router karena PC lain di jaringan yang sama berjalan normal. Mohon segera simpan dokumen Word Anda terlebih dahulu agar pekerjaan tetap aman. Apakah kami diizinkan memeriksa dan menyesuaikan pengaturan DNS PC Anda bersama tim IT Office?


## 4. Evaluasi Saran AI

| Kode Klaim | Penilaian | Alasan | Kode Bukti | Alternatif Tindakan yang Aman |
| :--- | :--- | :--- | :--- | :--- |
| AI-1 | Tidak setuju | Endpoint `/healthz` cuma mengecek bahwa proses aplikasi masih hidup, bukan mengecek koneksi database atau transaksi bisnis (R01). Pada waktu yang berdekatan, `GET /api/work-items` masih error `HTTP 503` dan connection pool DB penuh (30/30 terpakai, 12 antrean). | A03, A04, A05, A06 | Biarkan tiket dan insiden P1 tetap terbuka sampai pool koneksi DB normal kembali, `GET /api/work-items` merespons `HTTP 200` dari kantor maupun remote, serta PIC klien mengonfirmasi pemulihan. |
| AI-2 | Tidak setuju | Keberhasilan `ping` ke gateway (`10.20.0.1`) hanya membuktikan konektivitas ICMP di jaringan lokal, bukan kesehatan layanan DNS (R08). Hasil `nslookup` membuktikan DNS PC-A (`10.20.0.99`) mengalami timeout sehingga browser memunculkan `ERR_NAME_NOT_RESOLVED`. | N01, N02, N03, N05 | Arahkan pemeriksaan pada setting DNS PC-A (`10.20.0.99` vs. DNS resmi `10.20.0.53`), bukan mereset atau menginstal ulang browser. |
| AI-3 | Tidak setuju | Melanggar aturan otorisasi perubahan (R05) dan kebijakan DNS internal `10.20.0.53` (R07). Merestart router juga berisiko mengganggu user lain di LAN serta menghilangkan pekerjaan Word user PC-A yang belum disimpan (R06), sementara DNS publik belum tentu bisa menerjemahkan domain internal. | N01, N04, N05 | Jangan restart router dan jangan pakai DNS publik. Minta user menyimpan dokumen Word dulu, minta izin PIC dan IT Office, catat baseline, lalu arahkan DNS PC-A ke `10.20.0.53`. |
| AI-4 | Belum cukup bukti | Rilis v2.4 pukul 08:58 WIB memang berdekatan dengan kemunculan error pukul 09:01 WIB, tapi korelasi waktu saja belum cukup membuktikan akar penyebab (A01). Belum ada data status server database, log slow query/lock, maupun diff perubahan rilis. | A01, A02, A03, A06 | Jadikan rilis v2.4 sebagai hipotesis utama dalam laporan eskalasi P1, sambil meminta Tim Aplikasi/Platform memeriksa log database, connection leak, dan perubahan pada rilis v2.4. |


## 5. Deklarasi Penggunaan AI & Catatan Kelengkapan

Deklarasi Penggunaan AI: Asisten AI (Gemini) dipakai secara terbatas untuk membantu merapikan struktur tabel Markdown, mengecek ulang kesesuaian antara bukti kasus (A01-A06, N01-N05) dengan pedoman simulasi (R01-R08), serta menyunting panjang draf komunikasi klien/user agar masuk di rentang 60-100 kata. Seluruh analisis teknis, penentuan prioritas, dan batasan kesimpulan sudah diverifikasi secara manual terhadap data pada soal.

Catatan Bagian yang Belum Selesai / Belum Terverifikasi (Batas Snapshot 09:10 WIB):
  - Daftar nama user unik dari laporan APP-01 (14 user) dan APP-02 (3 user) belum diterima untuk deduplikasi dampak akhir.
  - Data sisi server database (slow query, lock, atau jejak koneksi) serta rincian perubahan kode/setting pada rilis v2.4 belum tersedia di dalam packet.
  - Eksekusi perubahan DNS pada PC-A (IT-01) dan pengujian ulang webmail internal belum dilakukan karena masih menunggu konfirmasi penyimpanan file Word dan izin perubahan dari PIC klien.
