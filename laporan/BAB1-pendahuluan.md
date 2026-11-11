# BAB I. Pendahuluan

<!-- Gambaran subsistem dan layanan inti yang ditugaskan, ruang lingkup, dan sumber data. -->
<!-- Penanggung jawab: [Muhammad Ishak] -->


## 1.1 Gambaran Layanan Inti
Layanan Repository Institusi dan Jurnal Ilmiah Universitas Muslim Indonesia (UMI) yang merupakan bagian dari subsistem *Student Learning Platform* adalah sebuah platform digital terpusat yang dirancang untuk mengelola, menyimpan, melestarikan, dan mempublikasikan karya intelektual sivitas akademika. 

Layanan inti dari sistem ini mencakup siklus hidup dokumen akademik secara menyeluruh, mulai dari proses **pengunggahan karya ilmiah** oleh mahasiswa dan dosen, **verifikasi administrasi dan cek plagiasi** oleh pengelola/editor, **publikasi daring** secara terbuka (Open Access), hingga penyediaan mesin **pencarian** berkinerja tinggi bagi publik. Sistem ini tidak hanya berfungsi sebagai arsip digital kampus, tetapi juga dirancang untuk memiliki interoperabilitas tinggi agar metadata publikasi dapat dipanen (*harvested*) oleh mesin pengindeks nasional dan internasional seperti SINTA, Garuda, dan Google Scholar.

## 1.2 Ruang Lingkup (Kasus Penggunaan)
Batasan ruang lingkup fungsional dari arsitektur layanan repository dan jurnal ilmiah ini difokuskan pada empat kasus penggunaan (*use case*) utama berikut:

1. **Kasus Penggunaan 1: Pengunggahan Karya Ilmiah (Submission)**
   Mahasiswa tingkat akhir atau dosen penulis melakukan autentikasi melalui sistem identitas kampus, lalu mengunggah berkas karya ilmiah (berformat PDF) beserta kelengkapan metadata (judul, abstrak, kata kunci, dan program studi) ke dalam sistem *staging*.
2. **Kasus Penggunaan 2: Verifikasi dan Validasi Dokumen (Review)**
   Pengelola repository atau editor jurnal meninjau karya ilmiah yang baru masuk, melakukan pengecekan keaslian (uji plagiasi) menggunakan layanan pihak ketiga, serta memberikan status *Approve* (terima untuk publikasi) atau *Reject* (kembalikan dengan catatan revisi).
3. **Kasus Penggunaan 3: Publikasi dan Integrasi Metadata (Publishing)**
   Sistem secara otomatis memindahkan dokumen yang telah disetujui ke dalam penyimpanan publik, menghasilkan tautan permanen/URI, dan mengekspos metadata dokumen tersebut melalui protokol standar (seperti OAI-PMH) agar dapat disinkronisasi oleh pihak eksternal.
4. **Kasus Penggunaan 4: Pencarian dan Pengunduhan (Search & Retrieval)**
   Pengguna akhir (peneliti, mahasiswa, atau masyarakat umum) melakukan pencarian karya ilmiah berdasarkan kata kunci tertentu pada antarmuka mesin pencari, melihat detail metadata, dan mengunduh berkas PDF publikasi secara langsung dengan waktu tanggap layanan yang cepat.

## 1.3 Sumber Data
Sistem repository dan jurnal ilmiah ini mengelola dan bergantung pada beberapa sumber data utama untuk mendukung operasionalnya, yaitu:

* **Data Profil Pengguna:** Bersumber dari integrasi *database* kepegawaian atau Sistem Informasi Akademik (SIAKAD) UMI untuk memvalidasi status keaktifan mahasiswa (NIM) dan dosen (NIDN/NIP) yang akan mengunggah karya.
* **Data Metadata Dokumen:** Bersumber dari input (*form entry*) pengguna saat mengunggah karya, yang berisi atribut relasional seperti judul, penulis (kreator), abstrak, tahun terbit, jenis koleksi (skripsi/tesis/jurnal), dan hak akses.
* **Data Objek Fisik (Berkas):** Bersumber dari *file* digital (umumnya dokumen berformat `.pdf`) yang diunggah oleh sivitas akademika. Data ini membutuhkan manajemen penyimpanan khusus (*Object Storage*) karena ukurannya yang besar.
* **Data Log dan Audit:** Bersumber dari sistem internal yang merekam riwayat aktivitas (tanggal unggah, riwayat persetujuan editor, log unduhan), serta laporan persentase kemiripan teks dari sistem deteksi plagiasi (*Plagiarism Checker*).
