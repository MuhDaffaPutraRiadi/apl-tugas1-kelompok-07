# B1. Identifikasi dan Klasifikasi Karakteristik

Berikut adalah 8 kandidat karakteristik arsitektur beserta alasannya:

| Karakteristik | Kategori | Sifat | Alasan |
|---|---|---|---|
| **Kinerja** | Operasional | Eksplisit | Pencarian karya ilmiah di repository harus berlangsung cepat. |
| **Keamanan** | Lintas Sektor | Implisit | Dokumen karya ilmiah tidak boleh dimodifikasi oleh pihak tak berwenang. |
| **Skalabilitas** | Operasional | Eksplisit | Jumlah file (seperti PDF jurnal/tesis) yang terus bertambah banyak setiap tahun. |
| **Ketersediaan** | Operasional | Eksplisit | Layanan repository harus selalu bisa diakses kapan saja oleh mahasiswa dan dosen. |
| **Interoperabilitas** | Lintas Sektor | Implisit | Sistem harus mudah diintegrasikan dengan alat pengecekan plagiasi (Turnitin) atau pengindeks (Google Scholar/SINTA). |
| **Integritas Data** | Lintas Sektor | Implisit | File PDF yang diunggah tidak boleh rusak/korup hingga berhasil terpublikasi. |
| **Ketergunaan** | Operasional | Eksplisit | Antarmuka untuk mengunggah dan mencari karya tulis harus ramah bagi pengguna awam. |
| **Kemudahan Perawatan** | Struktural | Implisit | Sistem harus mudah diperbarui jika ada standar metadata jurnal yang berubah di masa depan. |

**3 Karakteristik Pendorong (Driving Characteristics) yang Dipilih:**
1. **Kinerja**: Karena ini adalah repository ilmiah, pencarian dokumen (search engine) adalah fungsi yang paling masif dan sering dipakai; kecepatan sangat diutamakan.
2. **Keamanan**: Repository institusi memuat aset hak cipta intelektual. Hal ini butuh perlindungan dari modifikasi yang tidak sah dan mewajibkan otentikasi ketat bagi pengulas.
3. **Skalabilitas**: Mengelola unggahan PDF membutuhkan penyimpanan yang sangat besar. Arsitektur harus bisa menampung beban penambahan file baru tanpa melumpuhkan infrastruktur yang sudah ada.

<!-- Penanggung jawab: [Muhammad Ishak_13020240180] -->
<!-- Yang diminta: Daftar 8-10 kandidat karakteristik, dengan kategori (operasional, struktural, lintas sektor) dan alasan. -->
<!-- Hapus komentar ini setelah bagian selesai. -->

