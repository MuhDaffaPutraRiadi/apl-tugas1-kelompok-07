# A4. Kebutuhan Signifikan (ASR)

<!-- Penanggung jawab: [Muhammad Ishak] -->
<!-- Yang diminta: Minimal 3 ASR beserta alasan kebutuhan itu signifikan secara arsitektural. -->
<!-- Hapus komentar ini setelah bagian selesai. -->
Berikut adalah 3 ASR (*Architecturally Significant Requirements*) utama untuk layanan repository institusi dan jurnal ilmiah UMI:

### 1. ASR-01: Kecepatan Pencarian Metadata Karya Ilmiah (Kinerja & Usability)
* **Pernyataan Kebutuhan:** Sistem harus mampu menampilkan hasil pencarian publikasi/jurnal dalam waktu kurang dari 2 detik saat diakses oleh 1.000 pengguna secara bersamaan pada puncak periode pencarian referensi/wisuda.
* **Alasan Memengaruhi Arsitektur:** Kebutuhan ini membuat arsitektur tidak bisa hanya mengandalkan pencarian query `LIKE` standar pada *Relational Database*. Arsitektur wajib menerapkan komponen *Search Engine* terpisah (seperti Elasticsearch/OpenSearch) dan *caching layer* (Redis) untuk indeks pencarian teks publikasi.

### 2. ASR-02: Keamanan dan Integritas Dokumen Terpublikasi (Keamanan)
* **Pernyataan Kebutuhan:** Karya ilmiah yang telah diverifikasi dan dipublikasikan tidak boleh diubah atau dihapus oleh pihak manapun tanpa otorisasi bertingkat, dan setiap perubahan wajib terekam dalam *audit log*.
* **Alasan Memengaruhi Arsitektur:** Arsitektur harus memisahkan hak akses secara tegas menggunakan *Role-Based Access Control* (RBAC), memisahkan direktori penyimpanan berkas publik (akses *read-only*) dari direktori *staging* unggahan, serta menerapkan penandatanganan digital (*digital watermark/checksum*) pada PDF.

### 3. ASR-03: Skalabilitas Penampungan Berkas PDF (Skalabilitas & Operasional)
* **Pernyataan Kebutuhan:** Sistem harus mampu menampung penambahan berkas karya ilmiah hingga 500 GB per tahun tanpa mengalami penurunan performa waktu tanggap (*response time*) layanan unggah.
* **Alasan Memengaruhi Arsitektur:** Memaksa arsitek menerapkan pendekatan *decoupled storage*. Berkas PDF tidak disimpan langsung di dalam basis data utama, melainkan dialokasikan pada *Object Storage* yang dapat di-*scale-out* secara independen dari server aplikasi utama.
