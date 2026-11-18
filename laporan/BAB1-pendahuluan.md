# BAB I. Pendahuluan

<!-- Gambaran subsistem dan layanan inti yang ditugaskan, ruang lingkup, dan sumber data. -->
<!-- Penanggung jawab: Muhammad Ishak (revisi: Muh. Daffa Putra Riadi) -->

## 1.1 Gambaran Layanan Inti

Laporan ini membahas arsitektur layanan inti yang ditugaskan kepada Kelompok I-7, yaitu **layanan repository institusi dan jurnal ilmiah Universitas Muslim Indonesia (UMI)**. Layanan ini termasuk subsistem *Student Learning Platform* pada ekosistem Smart Campus UMI dan berfungsi mengelola, menyimpan, dan mempublikasikan karya ilmiah sivitas akademika.

Layanan mencakup empat kegiatan utama: **unggah karya** oleh mahasiswa atau dosen, **verifikasi** oleh petugas atau editor, **publikasi** secara daring, dan **pencarian** oleh pengguna. Repository institusi UMI beralamat di repository.umi.ac.id, memakai platform *E-Prints*, dan tercatat pada portal agregator RAMA Kemdiktisaintek dengan 2.332 dokumen pada saat diakses [1]. Jurnal ilmiah diterbitkan pada situs terpisah. Sebagai contoh, jurnal KIMA milik Fakultas Sastra berjalan pada *Open Journal Systems* (OJS) [2].

Karena karya repository ditampilkan pada portal nasional [1], rancangan arsitektur dalam laporan ini memperhatikan interoperabilitas, yaitu kemampuan metadata karya diambil oleh pihak eksternal.

## 1.2 Ruang Lingkup (Kasus Penggunaan)

Ruang lingkup laporan difokuskan pada empat kasus penggunaan (*use case*) berikut.

| No | Kasus penggunaan | Pelaku | Uraian |
|---|---|---|---|
| 1 | Pengunggahan karya ilmiah | Mahasiswa atau dosen (penulis) | Masuk ke sistem, lalu mengunggah berkas karya (misalnya PDF) beserta metadata seperti judul, abstrak, kata kunci, dan program studi. |
| 2 | Verifikasi dan validasi karya | Petugas repository atau editor jurnal | Meninjau karya yang masuk, memeriksa kelengkapan dan kelayakannya, lalu menerima untuk dipublikasikan atau mengembalikannya dengan catatan revisi. |
| 3 | Publikasi karya dan penyediaan metadata | Petugas atau editor; portal agregator (misalnya RAMA) | Karya yang disetujui ditampilkan kepada publik dengan tautan yang tetap. Metadatanya disediakan agar dapat diambil portal eksternal [1]. |
| 4 | Pencarian dan pengunduhan | Pengguna umum (peneliti, mahasiswa, masyarakat) | Mencari karya dengan kata kunci, melihat detail metadata, dan mengunduh karya yang tersedia. |

**Di luar ruang lingkup:** layanan lain pada Smart Campus UMI (misalnya SIAKAD dan SPADA UMI-Kalam), pembangunan atau pengkodean sistem, serta pengujian keamanan sistem kampus. Target kinerja yang terukur dibahas pada Bab III (Bagian B).

## 1.3 Sumber Data

Data laporan ini dikumpulkan dari empat sumber berikut. Seluruhnya tanpa data pribadi, dan responden ditulis sebagai R1, R2, dan seterusnya.

1. **Informasi publik.** Portal RAMA Kemdiktisaintek untuk data repository UMI [1] dan situs jurnal KIMA untuk contoh platform dan kebijakan jurnal [2].
2. **Pengalaman sebagai pengguna.** [isi: ringkas alur yang benar-benar dicoba kelompok pada repository dan jurnal UMI, serta kendala yang ditemui, termasuk kendala akses ke repository.umi.ac.id bila terjadi (tanggal, jaringan, pesan kesalahan)]. Tangkapan layar tersimpan di folder `bukti-data/`.
3. **Wawancara atau survei singkat.** [isi: jumlah responden dan perannya, misalnya "5 responden (R1-R5), mahasiswa semester ..."]. Ringkasan setiap wawancara tersimpan di folder `bukti-data/`.
4. **Pengamatan langsung.** [isi: ringkas pengamatan di lingkungan kampus, atau hapus butir ini bila tidak ada].
