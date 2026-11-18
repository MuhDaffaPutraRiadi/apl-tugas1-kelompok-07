# BAB IV. Penutup

<!-- Kesimpulan dan saran. -->
<!-- Penanggung jawab: Muhammad Ishak (revisi: Muh. Daffa Putra Riadi) -->

## 4.1 Kesimpulan

Berdasarkan analisis dan perancangan arsitektur pada subsistem *Student Learning Platform*, yaitu layanan repository institusi dan jurnal ilmiah UMI, diperoleh kesimpulan berikut.

1. **Konteks dan pemangku kepentingan.** Layanan berjalan di atas platform yang sudah ada dan berbeda, yaitu *E-Prints* untuk repository dan contohnya *Open Journal Systems* (OJS) untuk jurnal [1], [2]. Karena itu arsitektur berfokus pada penyempurnaan dan integrasi, bukan pembangunan dari nol. Stakeholder dari lima kelompok dipetakan pada peta power/interest. Petugas verifikasi, editor, dan pengelola teknis berada pada kuadran yang perlu dilibatkan paling dekat dalam keputusan arsitektur.
2. **Karakteristik pendorong.** Tiga karakteristik pendorong utama adalah *Performance* (kinerja), *Security* (keamanan), dan *Scalability* (skalabilitas). Ketiganya dirumuskan dengan ukuran yang terukur dan dipetakan ke ISO/IEC 25010, sehingga dapat menjadi dasar menilai apakah arsitektur memenuhi kebutuhan, khususnya saat pencarian ramai dan pengunggahan berkas terjadi bersamaan.
3. **Keputusan arsitektur.** Dua keputusan utama dicatat dalam bentuk ADR: pemisahan mesin pencari dari basis data utama, dan pemakaian antrean pesan asinkron untuk pemrosesan berat seperti ekstraksi berkas. Kedua keputusan ini direkomendasikan untuk menjawab kebutuhan pencarian yang cepat dan pengunggahan yang andal. Efektivitasnya masih berupa rancangan dan perlu dibuktikan melalui pengujian terhadap target pada Bagian B, serta ditimbang terhadap trade-off yang dibahas pada B5.

## 4.2 Saran

Untuk pengembangan dan penerapan selanjutnya, disarankan langkah berikut.

1. **Pemantauan otomatis.** Memasang pemantauan ketersediaan dan kinerja layanan (misalnya Prometheus dan Grafana) agar gangguan dan antrean pemrosesan yang menumpuk dapat terdeteksi dini.
2. **Penyimpanan berkas yang dapat diperluas.** Karena jumlah berkas karya terus bertambah, perlu dipertimbangkan penyimpanan objek (misalnya MinIO atau penyimpanan awan) agar kapasitas dapat ditambah tanpa mengganggu layanan. Kebutuhan kapasitas perlu diperkirakan dari data pertumbuhan dokumen yang sebenarnya.
3. **Pengamanan dan pengujian keamanan berkala.** Menjaga integritas dokumen yang terbit dan hak akses pengguna, dengan pengujian keamanan berkala yang dilakukan oleh pihak berwenang di lingkungan kampus, bukan oleh pengguna biasa.
4. **Validasi dengan data lapangan.** Melengkapi penilaian stakeholder dan batasan dengan wawancara kepada petugas, editor, dan pengelola teknis, serta menguji target kinerja dan skalabilitas dengan uji beban sebelum keputusan arsitektur diterapkan.
