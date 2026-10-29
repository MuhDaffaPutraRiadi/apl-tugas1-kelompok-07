# B3. Tiga Struktur Desain

<!-- Penanggung jawab: [Muhammad Ishak_13020240180] -->
<!-- Yang diminta: Struktur modul, struktur komponen dan konektor (C&C), dan struktur alokasi untuk subsistem yang sama (gambar dari folder diagram/). -->
<!-- Hapus komentar ini setelah bagian selesai. -->

1. **Struktur Modul:** Terdiri dari tiga lapisan utama. Lapisan Tampilan (Halaman Pencarian dan Unggah Jurnal), Lapisan Logika (Pengelola Verifikasi, Mesin Pencari, Validasi Berkas), dan Lapisan Data (Repositori Metadata Jurnal dan File PDF). Keterangan: Pembagian lapisan ini dibuat agar modul pencarian terisolasi dari proses administrasi/verifikasi yang lebih kompleks.
2. **Struktur Komponen dan Konektor (C&C):** Browser mahasiswa berkomunikasi via protokol HTTPS dengan Web Server, yang kemudian meneruskan data unggahan ke Application Server, lalu dipecah penyimpanannya: PDF ke Object Storage dan Metadata ke Database. Keterangan: Sistem juga menggunakan komponen Mesin Pencari (seperti Elasticsearch) terpisah agar fungsi pencarian metadata tidak membebani database operasional kampus.
3. **Struktur Alokasi:** Web Server dan Application Server ditempatkan pada Server Cloud Kampus, sedangkan Database serta Storage ditugaskan pada Server Data Kampus yang lebih luas. Keterangan: Pekerjaan pengembangan dibagi dua tim paralel; Tim A (mengerjakan pencarian & indeksing) dan Tim B (mengerjakan fungsi unggah & verifikasi) .
