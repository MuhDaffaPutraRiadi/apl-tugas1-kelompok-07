# BAB IV. Penutup

<!-- Kesimpulan dan saran. Penanggung jawab: [Muhammad Ishak] -->

## 4.1 Kesimpulan
Berdasarkan hasil analisis dan perancangan arsitektur perangkat lunak pada subsistem **Student Learning Platform (Layanan Repository Institusi dan Jurnal Ilmiah UMI)**, dapat ditarik beberapa kesimpulan utama sebagai berikut:

1. **Penerapan Karakteristik Arsitektur & ISO/IEC 25010:** Tiga karakteristik pendorong utama yang diidentifikasi meliputi *Performance* (Kinerja), *Security* (Keamanan), dan *Scalability* (Skalabilitas). Ketiganya telah dipetakan secara terukur sesuai standar ISO/IEC 25010 guna menjamin sistem mampu menangani beban puncak saat masa pencarian referensi dan wisuda tanpa mengorbankan integritas data karya ilmiah.
2. **Keputusan Arsitektur Signifikan (ADR):** 
   - Penggunaan mesin pencari terpisah (**Elasticsearch**) berhasil mengatasi masalah *bottleneck* pada database relasional, sehingga pencarian karya ilmiah dapat diselesaikan dalam waktu kurang dari 2 detik.
   - Penerapan antrean pesan asinkron (**Message Queue**) memisahkan pemrosesan berat (ekstraksi PDF dan cek plagiasi) dari antarmuka pengguna, menjaga keterandalan (*reliability*) sistem saat pengunggahan berkas terjadi secara bersamaan.
3. **Penyelarasan Stakeholder & Batasan:** Melalui pemetaan Peta *Power/Interest* Mendelow, kebutuhan utama dari seluruh stakeholder (LPPM, IT PDTI, Penulis, hingga Pihak Eksternal seperti SINTA/Google Scholar) dapat dipenuhi secara berimbang dengan memperhitungkan batasan teknologi, bisnis, dan operasional kampus UMI.

## 4.2 Saran
Untuk pengembangan dan implementasi sistem Layanan Repository Institusi dan Jurnal Ilmiah UMI selanjutnya, disarankan beberapa langkah strategis berikut:

1. **Penerapan Observabilitas & Monitoring Otomatis:** Perlu diimplementasikan sistem pemantauan ketersediaan dan kinerja server (seperti Prometheus dan Grafana) secara *real-time* untuk mendeteksi potensi *down-time* atau antrean pemrosesan PDF yang menumpuk.
2. **Skalabilitas Penyimpanan (Object Storage):** Mengingat estimasi pertumbuhan berkas PDF yang dapat mencapai 500 GB per tahun, disarankan untuk segera mentransisikan penyimpanan lokal ke *Object Storage* (seperti MinIO internal atau *Cloud Storage*) agar kapasitas penyimpanan dapat di-scale-out secara independen.
3. **Pengujian Keamanan Berkala:** Menerapkan penandatanganan digital (*digital watermark*) pada setiap PDF yang terbit serta melakukan pengujian penetrasi (*penetration testing*) secara berkala untuk mencegah manipulasi dokumen dan peretasan hak akses.
4. **Otomatisasi Pipa CI/CD:** Membangun antrean *Continuous Integration/Continuous Deployment* (CI/CD) yang dilengkapi pengujian performa otomatis untuk memastikan setiap pembaruan kode mematuhi batas toleransi atribut kualitas yang telah ditetapkan dalam ADR.
