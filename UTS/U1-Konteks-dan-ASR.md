# U1. Konteks Layanan dan Architecturally Significant Requirements (ASR)

## 1.1 Ringkasan layanan

Objek kajian UTS ini adalah **layanan repository institusi dan jurnal ilmiah Universitas Muslim Indonesia (UMI)** pada subsistem *Student Learning Platform*. Layanan mendukung pengelolaan karya ilmiah sivitas akademika melalui empat proses inti: (1) pengunggahan karya oleh mahasiswa atau dosen, (2) verifikasi dan validasi oleh petugas repository/editor, (3) publikasi karya yang telah disetujui, serta (4) pencarian, penayangan metadata, dan pengunduhan oleh pengguna.

Dokumen tugas kelompok sebelumnya menjelaskan bahwa repository institusi UMI menggunakan platform E-Prints, sedangkan jurnal ilmiah dapat dikelola pada platform terpisah, misalnya Open Journal Systems (OJS). Karena layanan sudah berjalan, rancangan UTS diposisikan sebagai **penyempurnaan dan integrasi arsitektur**, bukan pembangunan ulang seluruh layanan dari nol. Data karya yang telah terbit, tautan permanen, dan riwayat verifikasi perlu dipertahankan.

## 1.2 Masalah utama layanan dan bukti

**Masalah utama yang diangkat:** layanan repository berisiko mengalami penurunan respons dan kemacetan ketika pencarian, unggah/pemrosesan dokumen, dan pengambilan laporan dilakukan bersamaan. Masalah ini diperberat oleh kebutuhan menjaga keamanan dokumen yang belum boleh dipublikasikan.

Bukti yang tersedia dari bahan tugas kelompok:

1. Wawancara R1 (24-10-2026) menyebutkan halaman pencarian melambat ketika banyak mahasiswa mengaksesnya bersamaan, serta unggah PDF berukuran besar dapat terputus atau *timeout*.
2. Wawancara R2 (25-10-2026) menyebutkan pemeriksaan plagiasi dan ekstraksi PDF membebani sistem jika dilakukan langsung, serta metadata perlu disediakan dengan standar yang dapat dipanen pihak eksternal.
3. Wawancara R3 (26-10-2026) menyebutkan kapasitas *storage* lokal cepat penuh dan beban I/O tinggi pada musim wisuda. Pemisahan penyimpanan file dan database dibutuhkan agar kapasitas dapat ditingkatkan secara mandiri.
4. Wawancara R4 (26-10-2026) menyebutkan pengaturan dokumen rahasia/embargo perlu diperketat agar dokumen tidak dapat diunduh publik sebelum waktunya. Editor juga membutuhkan notifikasi dan dashboard status.
5. Wawancara R5 (27-10-2026) menyebutkan pengambilan data agregasi untuk akreditasi dapat memperlambat database, sehingga auditor kadang meminta data secara manual kepada bagian IT.

Catatan: temuan di atas merupakan ringkasan wawancara yang disediakan dalam repository tugas. Target angka pada bagian berikut merupakan **target rancangan/evaluasi**, bukan hasil pengukuran produksi yang telah terbukti.

## 1.3 Stakeholder

| Kode | Stakeholder | Kebutuhan dan kepentingan terhadap arsitektur |
|---|---|---|
| S1 | Mahasiswa/penulis karya | Unggah PDF tidak gagal, status verifikasi jelas, karya dapat ditemukan setelah diterbitkan. |
| S2 | Dosen dan peneliti | Pencarian cepat, publikasi mudah dirujuk, dan proses editorial transparan. |
| S3 | Pengunjung/pembaca umum | Dapat mencari metadata dan mengunduh karya yang memang berstatus publik. |
| S4 | Petugas verifikasi dan editor jurnal | Memeriksa kelengkapan, mengatur embargo, memberi keputusan, dan melihat riwayat review. |
| S5 | Pengelola teknis platform/PDTI | Menjaga ketersediaan layanan, integrasi E-Prints/OJS, penyimpanan, pencadangan, dan pemantauan. |
| S6 | Pimpinan universitas/unit penerbit | Mendapatkan layanan yang andal, rekap publikasi, dan kepatuhan kebijakan penerbitan. |
| S7 | Portal agregator nasional (misalnya RAMA/Garuda/SINTA) | Mengambil metadata yang baku dan konsisten melalui mekanisme interoperabilitas. |
| S8 | Auditor Mutu Internal | Mengakses rekap publikasi dan bukti persetujuan/riwayat review secara transparan dan terkendali. |

Stakeholder S1–S7 berasal dari register stakeholder A2 pada tugas sebelumnya. S8 ditambahkan untuk menegaskan kebutuhan yang muncul pada wawancara R5.

## 1.4 Tiga ASR utama

### ASR-01 — Kinerja pencarian metadata

- **Pernyataan:** Sistem menampilkan 95% hasil pencarian metadata karya ilmiah dalam waktu kurang dari 2 detik pada beban rancangan 1.000 pengguna bersamaan.
- **Alasan signifikan secara arsitektural:** pencarian merupakan fungsi utama bagi mahasiswa, dosen, dan masyarakat. Query pencarian yang berat pada database transaksi dapat mengganggu proses unggah dan verifikasi. Karena itu rancangan memisahkan indeks pencarian menggunakan Elasticsearch dan menyediakan cache untuk permintaan yang sering digunakan.
- **Sumber kebutuhan:** B2 dan A4 pada tugas sebelumnya; wawancara R1.

### ASR-02 — Keamanan dan integritas dokumen

- **Pernyataan:** 100% permintaan unduh terhadap dokumen berstatus embargo atau belum dipublikasikan harus ditolak untuk pengguna yang tidak memiliki otorisasi; setiap perubahan status dan dokumen harus tercatat pada audit log.
- **Alasan signifikan secara arsitektural:** akses file tidak boleh hanya bergantung pada apakah URL file diketahui. Sistem membutuhkan pemeriksaan hak akses di sisi server sebelum file diberikan, pemisahan peran, dan pencatatan aktivitas. Dokumen publik, dokumen internal, dan dokumen embargo harus memiliki aturan akses yang berbeda.
- **Sumber kebutuhan:** A4 ASR-02 pada tugas sebelumnya; wawancara R4; kebutuhan jejak review dari R5.

### ASR-03 — Skalabilitas unggah dan penyimpanan

- **Pernyataan:** Sistem dirancang untuk menampung pertumbuhan berkas hingga 500 GB per tahun, dengan penerimaan unggahan file PDF berukuran maksimal 20 MB dalam waktu respons penerimaan kurang dari 5 detik pada kondisi normal.
- **Alasan signifikan secara arsitektural:** menyimpan file PDF di database transaksi akan meningkatkan beban I/O dan menyulitkan penambahan kapasitas. File perlu ditempatkan pada *Object Storage*, sedangkan metadata disimpan pada database. Validasi, ekstraksi, dan pemeriksaan plagiasi diproses melalui antrean asinkron.
- **Sumber kebutuhan:** B2 dan A4 ASR-03 pada tugas sebelumnya; wawancara R1, R2, dan R3.

## 1.5 Tiga karakteristik pendorong

| Karakteristik pendorong | Prioritas | Alasan |
|---|---|---|
| **Performance (Kinerja)** | Sangat tinggi | Pencarian merupakan layanan yang sering digunakan; wawancara R1 melaporkan perlambatan ketika akses bersamaan meningkat. |
| **Security (Keamanan)** | Sangat tinggi | Dokumen embargo dan dokumen yang belum disetujui harus terlindungi; perubahan dan persetujuan perlu dapat diaudit. |
| **Scalability (Skalabilitas)** | Tinggi | Jumlah dan ukuran PDF terus bertambah; wawancara R3 mengungkapkan keterbatasan storage dan beban I/O. |

## 1.6 Hubungan masalah dengan arah solusi

| Masalah | Arah solusi arsitektur |
|---|---|
| Pencarian melambat saat akses bersamaan | Elasticsearch sebagai mesin indeks/pencarian terpisah; cache untuk hasil yang sering diminta. |
| Unggah dan ekstraksi PDF menyebabkan timeout | Penerimaan unggahan dipisahkan dari proses berat melalui Message Queue dan background worker. |
| Dokumen embargo berisiko terunduh publik | Pemeriksaan otorisasi di API sebelum file diambil dari Object Storage; URL unduhan sementara hanya diberikan setelah izin valid. |
| Storage dan beban I/O meningkat | Metadata di database relasional, file PDF di Object Storage; kapasitas dapat ditambah terpisah. |
| Laporan auditor membebani transaksi utama | Model baca/laporan terpisah (CQRS/read replica) agar query agregasi tidak mengganggu transaksi unggah dan verifikasi. |

**Kesimpulan U1:** masalah utama yang perlu diatasi adalah menjaga respons layanan ketika beban pencarian, pemrosesan unggahan, dan pelaporan meningkat, tanpa mengorbankan keamanan dokumen. Performance, Security, dan Scalability menjadi dasar skenario kualitas, taktik, pola, evaluasi, serta ADR pada U2–U7.
