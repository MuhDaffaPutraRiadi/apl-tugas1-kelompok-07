# A2. Stakeholder dan Peta Power/Interest

<!-- Penanggung jawab: Muh. Daffa Putra Riadi -->

Bagian ini mengidentifikasi pihak-pihak yang berkepentingan pada layanan repository institusi dan jurnal ilmiah UMI, lalu memetakannya menurut *power* (pengaruh terhadap keputusan dan keberhasilan layanan) dan *interest* (kepentingan terhadap layanan). Penilaian ini berupa rekomendasi awal yang disusun dari informasi publik [1], [2] dan analisis alur layanan, dan akan disesuaikan bila hasil wawancara menunjukkan hal yang berbeda.

## A2.1 Register stakeholder

| Kode | Stakeholder | Kelompok | Kebutuhan utama | Ekspektasi kualitas | Prioritas | Power / Interest |
|---|---|---|---|---|---|---|
| S1 | Mahasiswa (penulis karya) | Pengguna akhir | Mengunggah karya, memantau status verifikasi, dan memastikan karya dapat ditemukan. | Mudah dipakai, status jelas, tidak gagal saat mendekati batas pengumpulan. | Tinggi | Rendah / Tinggi |
| S2 | Dosen dan peneliti | Pengguna akhir | Menerbitkan artikel dan karya, serta menelusuri karya sebagai rujukan. | Karya terindeks dan mudah dirujuk, proses penerbitan transparan. | Sedang | Rendah / Tinggi |
| S3 | Pengunjung dan pembaca umum | Pengguna akhir | Mencari, membaca, dan mengunduh karya tanpa akun. | Pencarian cepat dan tepat, halaman selalu dapat dibuka. | Rendah | Rendah / Rendah |
| S4 | Petugas verifikasi dan editor jurnal | Tim operasional | Memeriksa, menyunting, dan menyetujui karya; mencatat jejak keputusan. | Alur kerja sederhana bagi non-teknis, riwayat verifikasi tercatat, beban kerja wajar. | Tinggi | Tinggi / Tinggi |
| S5 | Pengelola teknis platform | Tim pengembang | Menjaga platform (E-Prints, OJS) berjalan, menerapkan perubahan, dan integrasi. | Perawatan mudah, perubahan aman, serta pencadangan dan pemulihan jelas. | Tinggi | Tinggi / Tinggi |
| S6 | Pimpinan universitas dan unit penerbit (misalnya P3I fakultas [2]) | Manajer bisnis | Visibilitas karya institusi, kepatuhan kebijakan, dan laporan keluaran ilmiah. | Layanan andal, karya terpublikasi dan terdata, serta sesuai kebijakan. | Sedang | Tinggi / Rendah |
| S7 | Portal agregator nasional (misalnya RAMA Kemdiktisaintek [1]) | Pihak eksternal | Mengambil metadata karya repository secara berkala. | Metadata baku dan konsisten, layanan dapat dijangkau saat pengambilan data. | Sedang | Tinggi / Rendah |

Ketujuh stakeholder berasal dari lima kelompok yang diminta: pengguna akhir (S1–S3), tim operasional (S4), tim pengembang (S5), manajer bisnis (S6), dan pihak eksternal (S7).

## A2.2 Peta power/interest

![Peta power/interest (Mendelow)](../diagram/A2-peta-power-interest.png)

*Gambar A2.1. Peta power/interest stakeholder layanan repository dan jurnal ilmiah UMI. Berkas sumber: `diagram/A2-peta-power-interest.drawio`.*

Dasar penempatan: *power* dinilai dari kemampuan memengaruhi keputusan penerbitan karya, kelangsungan layanan, dan arah perubahan. Mahasiswa dan dosen berjumlah banyak dan berkepentingan tinggi, tetapi tidak menentukan keputusan penerbitan, sehingga *power*-nya rendah. Petugas verifikasi, editor, dan pengelola teknis menentukan apakah sebuah karya terbit dan apakah layanan berjalan, sehingga keduanya berada di kuadran *manage closely*.

## A2.3 Strategi tiap kuadran

| Kuadran | Stakeholder | Strategi | Bentuk tindakan |
|---|---|---|---|
| **Manage closely** (power tinggi, interest tinggi) | S4, S5 | Libatkan langsung dalam keputusan arsitektur. | Meminta masukan sebelum ADR ditetapkan, meninjau alur verifikasi bersama petugas, dan menyepakati rencana perubahan teknis dengan pengelola platform. |
| **Keep satisfied** (power tinggi, interest rendah) | S6, S7 | Penuhi harapan pokok tanpa membebani mereka. | Menyampaikan ringkasan berkala kepada pimpinan dan unit penerbit, serta menjaga metadata dan ketersediaan layanan agar sesuai kebutuhan portal nasional. |
| **Keep informed** (power rendah, interest tinggi) | S1, S2 | Beri informasi yang jelas dan terbuka. | Menampilkan status verifikasi yang jelas, menyediakan panduan unggah, dan mengumumkan perubahan layanan atau jadwal perawatan. |
| **Monitor** (power rendah, interest rendah) | S3 | Pantau dengan usaha minimal. | Memperhatikan keluhan dan pola pencarian umum, tanpa pendekatan khusus. |

## A2.4 Keterbatasan

Penilaian *power* dan *interest* pada S4–S7 belum diuji langsung dengan wawancara kepada petugas, pengelola, atau pimpinan. Penempatan keempatnya disusun dari informasi publik dan analisis alur layanan, sehingga dapat bergeser setelah data wawancara tersedia.
