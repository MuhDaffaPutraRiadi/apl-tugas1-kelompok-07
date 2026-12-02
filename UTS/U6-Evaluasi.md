# U6. Evaluasi Arsitektur

Evaluasi menggunakan pohon utilitas mini, perbandingan trade-off dua alternatif, dan analisis bergaya ATAM. Penilaian bersifat rancangan awal berdasarkan skenario U2; hasilnya perlu divalidasi dengan prototipe dan pengujian.

## U6.1 Pohon utilitas mini

Tujuan bisnis utama: **layanan repository tetap responsif, aman, dan mampu tumbuh tanpa mengganggu proses akademik**.

| Prioritas | Karakteristik / skenario | Tingkat kepentingan | Target kualitas |
|---|---|---|---|
| **H / H** | Performance — pencarian pada 1.000 pengguna bersamaan | Tinggi / Risiko tinggi | 95% hasil pencarian < 2 detik; kegagalan < 1% |
| **H / H** | Security — penolakan akses dokumen embargo | Tinggi / Risiko tinggi | 100% akses tanpa izin ditolak dan tercatat |
| **H / M** | Scalability — unggah dan pertumbuhan Object Storage | Tinggi / Risiko sedang | Tanda terima unggah < 5 detik untuk PDF ≤ 20 MB; kapasitas 500 GB/tahun |

Keterangan: pasangan nilai ditulis sebagai *Business Importance / Technical Risk*. H = High (tinggi), M = Medium (sedang). Performance dan Security mendapat perhatian paling tinggi karena berdampak langsung pada akses layanan dan perlindungan karya. Skalabilitas tetap penting, tetapi dapat ditingkatkan bertahap melalui kapasitas storage dan worker.

## U6.2 Trade-off berbobot dua alternatif

Dua alternatif dibandingkan untuk menangani pencarian, unggah, keamanan, dan pelaporan.

- **Alternatif A — Arsitektur terpisah dan asinkron:** Elasticsearch + cache, Object Storage + Message Queue/worker, pemeriksaan RBAC/embargo di backend, dan read model untuk laporan.
- **Alternatif B — Arsitektur terpusat/sederhana:** database relasional menjadi pusat pencarian dan laporan, file disimpan pada storage yang terikat server aplikasi, dan proses unggah/verifikasi lebih banyak dilakukan dalam satu alur sinkron.

Skala skor: 1 = sangat buruk, 2 = buruk, 3 = cukup, 4 = baik, 5 = sangat baik. Bobot berjumlah 100%.

| Kriteria | Bobot | A: skor | A: nilai berbobot | B: skor | B: nilai berbobot |
|---|---:|---:|---:|---:|---:|
| Kinerja pencarian | 30% | 5 | 1,50 | 2 | 0,60 |
| Keamanan dan kontrol akses | 30% | 4 | 1,20 | 3 | 0,90 |
| Skalabilitas penyimpanan/pemrosesan | 25% | 5 | 1,25 | 2 | 0,50 |
| Kesederhanaan operasional | 15% | 2 | 0,30 | 4 | 0,60 |
| **Total** | **100%** |  | **4,25 / 5** |  | **2,60 / 5** |

**Hasil:** Alternatif A memperoleh nilai 4,25, lebih tinggi daripada Alternatif B sebesar 2,60. Alternatif A dipilih sebagai arah rancangan karena lebih kuat memenuhi tiga karakteristik pendorong. Konsekuensinya, kompleksitas operasional lebih tinggi sehingga perlu dokumentasi, monitoring, backup, dan kemampuan pengelolaan komponen tambahan.

**Catatan penilaian:** bobot dan skor merupakan penilaian analitis kelompok untuk membandingkan alternatif, bukan hasil benchmark sistem produksi.

## U6.3 Analisis ATAM

### A. Dua risiko (Risk)

**R1 — Sinkronisasi database, Elasticsearch, dan cache tidak konsisten.**
- **Skenario:** metadata atau status publikasi berubah di database, tetapi event pembaruan indeks gagal diproses.
- **Dampak:** hasil pencarian dapat menampilkan metadata lama atau dokumen yang seharusnya tidak lagi muncul.
- **Mitigasi:** gunakan event dengan ID unik, transactional outbox, retry terkontrol, dead-letter queue, proses rekonsiliasi indeks berkala, serta invalidasi cache ketika status berubah.
- **Prioritas:** tinggi, karena berkaitan dengan ketepatan hasil pencarian dan status publikasi.

**R2 — Pemeriksaan akses embargo tidak diterapkan pada seluruh jalur unduh.**
- **Skenario:** API utama memeriksa RBAC, tetapi tautan Object Storage atau endpoint lama masih dapat diakses langsung.
- **Dampak:** dokumen yang belum boleh dipublikasikan berpotensi bocor.
- **Mitigasi:** bucket privat, larangan akses publik langsung, pemeriksaan otorisasi terpusat sebelum menghasilkan signed URL berumur pendek, uji negatif untuk setiap endpoint unduh, serta audit log.
- **Prioritas:** sangat tinggi, karena menyangkut kerahasiaan dan hak akses dokumen.

### B. Satu non-risk (Non-Risk)

**NR1 — Penambahan worker untuk mengurangi antrean.**
- **Skenario:** ketika antrean pemrosesan PDF bertambah, operator menambah jumlah worker.
- **Analisis:** desain worker yang stateless memungkinkan kapasitas pemrosesan ditambah tanpa mengubah alur pengguna secara besar.
- **Alasan dikategorikan non-risk:** penambahan worker merupakan mekanisme penskalaan yang telah direncanakan dan tidak mengubah aturan bisnis, selama kapasitas broker dan Object Storage turut dipantau.
- **Kondisi:** tetap perlu batas konkurensi agar worker tidak membebani storage atau layanan eksternal secara berlebihan.

### C. Satu sensitivity point

**SP1 — Durasi cache dan strategi invalidasi hasil pencarian.**
- **Parameter sensitif:** TTL cache hasil pencarian.
- **Pengaruh:** TTL terlalu panjang meningkatkan hit rate, tetapi hasil dapat tertinggal setelah metadata atau status publikasi berubah. TTL terlalu pendek menjaga kesegaran data, tetapi mengurangi manfaat cache dan meningkatkan beban Elasticsearch.
- **Tindakan:** mulai dengan TTL pendek yang dapat dikonfigurasi, misalnya 60 detik untuk hasil pencarian umum, dan lakukan invalidasi berbasis event untuk perubahan status penting. Nilai final ditentukan melalui uji beban dan uji konsistensi.

### D. Satu trade-off point

**TP1 — Respons unggah cepat versus hasil verifikasi langsung.**
- **Keuntungan:** Message Queue memungkinkan pengguna menerima tanda terima lebih cepat dan mengurangi risiko timeout.
- **Konsekuensi:** hasil ekstraksi, pemeriksaan, dan verifikasi tidak tersedia seketika; pengguna harus memantau status proses.
- **Keputusan:** memilih respons unggah yang cepat, dengan syarat status pekerjaan ditampilkan dengan jelas, notifikasi diberikan saat proses berubah, dan pekerjaan gagal dapat dicoba ulang.

## U6.4 Apakah masalah utama teratasi?

**Secara rancangan, masalah utama teratasi pada tingkat arsitektur, tetapi belum terbukti pada sistem nyata.**

- **Pencarian lambat:** Elasticsearch dan cache mengurangi beban pencarian pada database transaksi. Keberhasilan tetap harus diuji pada 1.000 pengguna dan target persentil ke-95 kurang dari 2 detik.
- **Unggah timeout dan beban pemrosesan:** Object Storage serta Message Queue memisahkan penerimaan file dari pemrosesan berat. Keberhasilan perlu dibuktikan melalui uji unggah serentak, retry, dan pemulihan worker.
- **Risiko dokumen embargo:** pemeriksaan backend, bucket privat, dan signed URL sementara memberi kontrol yang lebih kuat. Pengujian negatif harus memastikan tidak ada jalur unduh yang melewati pemeriksaan.
- **Laporan auditor membebani database:** read model/read replica mengisolasi query agregasi dari transaksi utama. Perlu diuji dengan query laporan nyata dan pemantauan dampaknya.

**Kesimpulan evaluasi:** Alternatif A direkomendasikan karena paling sesuai dengan Performance, Security, dan Scalability. Risiko terpenting yang harus ditangani sebelum implementasi adalah konsistensi indeks pencarian dan tidak adanya jalur akses langsung yang melewati pemeriksaan embargo.
