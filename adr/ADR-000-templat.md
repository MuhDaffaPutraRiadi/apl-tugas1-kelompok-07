

<!-- Salin berkas ini menjadi ADR-001-judul-singkat.md, ADR-002-... dan seterusnya. -->
# ADR-[001]: [Implementasi Elasticsearch sebagai Mesin Pencari Terpisah]
- **Status:** Diusulkan 
- **Tanggal:** [15-10-2026]
- **Pengambil keputusan:** [Muhammad Ishak]




Context

Pencarian metadata dan abstrak publikasi ilmiah oleh mahasiswa maupun peneliti memerlukan waktu tanggap yang sangat cepat. Penggunaan pencarian query LIKE langsung pada basis data relasional utama (Civitas/SIAKAD UMI) menimbulkan performance bottleneck hebat ketika diakses serentak oleh banyak pengguna pada masa pencarian referensi dan puncak periode wisuda. Masalah ini berhubungan langsung dengan ASR-01 (Kecepatan Pencarian Metadata Karya Ilmiah) yang menuntut waktu tanggap di bawah 2 detik untuk 1.000 pengguna secara bersamaan.

Decision

Kami akan menerapkan Elasticsearch sebagai mesin pencari terpisah (dedicated search engine) yang dihubungkan melalui synchronization pipeline dengan basis data utama.

Consequences

Dampak Positif: Pencarian kata kunci, judul, dan abstrak karya ilmiah menjadi sangat cepat (< 1 detik) serta mendukung fitur pencarian teks tingkat lanjut (full-text search dan fuzzy search).

Dampak Negatif / Trade-off: Menambah kompleksitas pada manajemen infrastruktur operasional serta memerlukan mekanisme khusus untuk menangani sinkronisasi data (eventual consistency) antara basis data utama dan indeks Elasticsearch.

Compliance

Memastikan keputusan dipatuhi melalui pengujian beban (load testing) pencarian otomatis menggunakan JMeter sebelum penggelapan sistem (release), serta melakukan pemantauan latensi kueri secara real-time melalui dasbor pemantauan Grafana.

ADR-002: 
# ADR-[002]: [Pemrosesan Berkas PDF dan Uji Plagiasi Secara Asinkron Menggunakan Message Queue]
- **Status:** Diusulkan 
- **Tanggal:** [15-10-2026]
- **Pengambil keputusan:** [Muhammad Ishak]
  
Context

Proses pengunggahan karya ilmiah membutuhkan operasi berbeban berat seperti ekstraksi teks PDF, pembuatan thumbnail dokumen, penandaan digital watermark, serta pengecekan tingkat kemiripan plagiasi ke layanan eksternal. Jika seluruh proses ini dijalankan secara langsung (synchronous), koneksi browser pengguna berisiko mengalami timeout dan menguras konsumsi memori server aplikasi. Permasalahan ini terhubung langsung dengan ASR-03 (Skalabilitas Penampungan Berkas PDF) dan ASR-02 (Keamanan dan Integritas Dokumen Terpublikasi).

Decision

Kami akan mengimplementasikan antrean pesan (Message Queue) berbasis Redis Queue/RabbitMQ untuk mengolah seluruh pemrosesan berkas PDF dan verifikasi plagiasi secara asinkron (asynchronous background worker).

Consequences

Dampak Positif: Antarmuka pengguna tetap responsif dan bebas dari kendala timeout saat pengunggahan, serta melindungi server utama dari risiko crash sewaktu lonjakan pengunggahan dokumen terjadi.

Dampak Negatif / Trade-off: Pengguna tidak dapat melihat hasil verifikasi dokumen secara instan, melainkan harus menunggu antrean pemrosesan di latar belakang selesai diproses oleh worker.

Compliance

Memastikan keputusan dipatuhi melalui pemeriksaan log aktivitas background worker, pengujian ambang batas queue latency (< 30 detik per dokumen), dan pelaksanaan peninjauan kode (code review) wajib pada setiap Pull Request yang berkaitan dengan modul pengunggahan berkas.
