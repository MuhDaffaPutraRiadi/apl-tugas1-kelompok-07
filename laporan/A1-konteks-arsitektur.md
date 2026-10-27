# A1. Analisis Empat Konteks Arsitektur

<!-- Penanggung jawab: Muh. Daffa Putra Riadi -->

Layanan inti yang dianalisis adalah **layanan repository institusi dan jurnal ilmiah UMI**, yang mencakup unggah karya, verifikasi, publikasi, dan pencarian. Tabel berikut menjelaskan kondisi layanan pada empat konteks arsitektur beserta pengaruhnya pada rancangan.

| Konteks | Kondisi layanan | Pengaruh pada arsitektur |
|---|---|---|
| **Teknis** | Repository institusi UMI beralamat di repository.umi.ac.id dan tercatat memakai platform *E-Prints* pada portal RAMA [1]. Layanan jurnal berjalan pada [isi: platform jurnal, misalnya OJS], dan akun pengguna [isi: terhubung SSO kampus / terpisah]. | Arsitektur dibangun di atas platform yang sudah ada, sehingga rancangan berfokus pada konfigurasi, ekstensi, dan integrasi, bukan membangun dari nol. Repository dan jurnal perlu dihubungkan lewat metadata dan akun pengguna. |
| **Siklus hidup proyek** | Layanan sudah beroperasi dan melayani karya sivitas akademika [isi: sejak kapan / versi saat ini]. Tugas ini berupa analisis dan perbaikan arsitektur pada sistem yang berjalan, bukan pembangunan sistem baru. | Perubahan harus bertahap dan tidak boleh merusak karya yang sudah terbit. Data, tautan permanen, dan riwayat verifikasi lama harus tetap dapat diakses. |
| **Bisnis** | Layanan menyimpan dan menyebarkan karya ilmiah UMI sehingga mendukung visibilitas institusi, dan repository terdaftar pada portal agregator nasional [1]. Layanan dikelola oleh [isi: unit/pemilik layanan] dengan kebijakan unggah [isi: ringkas kebijakan jika ada]. | Karya harus memiliki metadata yang baku agar dapat dipanen portal eksternal, dan setiap karya harus melalui alur verifikasi yang tercatat sebelum dipublikasikan. |
| **Profesional** | Pengelolaan dan verifikasi karya dilakukan oleh [isi: pustakawan / staf / editor jurnal] dengan keahlian TI yang [isi: terbatas / memadai, sesuai hasil wawancara]. Pengelolaan mengikuti ketentuan hak cipta dan etika publikasi. | Alur verifikasi dan penyuntingan harus mudah dipakai oleh petugas non-teknis, dan perawatan sistem harus ringan agar tidak bergantung pada satu orang ahli. |

**Keterkaitan antarkonteks.** Karena layanan memakai platform yang sudah ada (konteks teknis) dan sudah beroperasi (siklus hidup), perubahan arsitektur harus berupa penyempurnaan bertahap. Kebutuhan bisnis akan metadata baku dan verifikasi tercatat memengaruhi desain alur kerja, sedangkan keterbatasan keahlian pengelola (konteks profesional) membatasi kerumitan yang dapat diterima pada rancangan tersebut.

**Referensi bagian ini:** [1] lihat `laporan/daftar-pustaka.md`.

<!--
CATATAN UNTUK PENANGGUNG JAWAB (hapus setelah selesai):
1. Ganti semua tanda [isi: ...] dengan temuan nyata dari pengalaman memakai layanan, informasi publik umi.ac.id, dan wawancara. Jangan dibiarkan.
2. Fakta yang sudah ada sumbernya: alamat repository, platform E-Prints, dan keterdaftaran di portal RAMA [1]. Hal lain (platform jurnal, SSO, unit pengelola, kebijakan unggah) belum diverifikasi.
3. Buang kalimat yang ternyata tidak sesuai dengan temuan Anda. Lebih baik pendek tetapi benar.
4. Tambahkan ke daftar-pustaka.md:
   [1] Kemdiktisaintek, "UMI Repository," RAMA Repository Aggregator. [Online]. Available: https://rama.kemdiktisaintek.go.id/repositories/repodoc/217/NIL/230. [Accessed: Oct. 27, 2026].
5. Pesan commit yang disarankan: [A1] tulis analisis empat konteks arsitektur
-->
