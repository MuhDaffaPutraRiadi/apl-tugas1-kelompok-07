# A2. Stakeholder dan Peta Power/Interest

<!-- Penanggung jawab: [Muhammad Ishak] -->
<!-- Yang diminta: Stakeholder register minimal 6 stakeholder dari lima kelompok, ditambah peta power/interest (gambar dari folder diagram/). -->
<!-- Hapus komentar ini setelah bagian selesai. -->

## 1. Stakeholder Register
Tabel berikut mendaftarkan 6 stakeholder dari lima kelompok stakeholder utama untuk Layanan Repository Institusi dan Jurnal Ilmiah UMI:

| Stakeholder | Kelompok | Kebutuhan Utama | Ekspektasi Kualitas | Prioritas | Power / Interest |
|---|---|---|---|---|---|
| **Mahasiswa / Dosen Penulis** | Pengguna Akhir | Mengunggah karya ilmiah, mengecek status verifikasi, dan mencari referensi jurnal. | Proses unggah mudah (*Usability*) dan waktu pencarian cepat (< 2 detik). | Tinggi | Rendah / Tinggi |
| **Pengelola Repository & Editor Jurnal** | Pengguna Akhir | Memeriksa kelengkapan berkas, verifikasi plagiasi, dan menerbitkan/publikasi karya ilmiah. | Antarmuka verifikasi yang efisien dan log perubahan yang jelas. | Tinggi | Tinggi / Tinggi |
| **Tim Pengembang Aplikasi (Dev)** | Tim Pengembang | Mengembangkan fitur pencarian, modul unggah, dan integrasi dengan sistem eksternal. | Kode modular (*Maintainability*) dan dokumentasi API yang rapi. | Sedang | Rendah / Tinggi |
| **Tim IT PDTI UMI (Sysadmin)** | Tim Operasional | Mengelola infrastruktur server, penyimpanan *file* PDF, dan pemantauan sistem. | *Availability* tinggi (24/7) dan keamanan server dari serangan. | Tinggi | Tinggi / Tinggi |
| **Pengelola Perpustakaan / LPPM UMI** | Manajer Bisnis | Memastikan seluruh karya akademik terindeks dan standar publikasi institusi terpenuhi. | Data laporan publikasi akurat dan terintegrasi ke pengindeks nasional. | Tinggi | Tinggi / Tinggi |
| **Pihak Eksternal (Google Scholar / SINTA)** | Pihak Eksternal | Memanen (*harvesting*) metadata jurnal dan karya ilmiah melalui protokol OAI-PMH. | Standar metadata sesuai (*Interoperability*) dan akses metadata stabil. | Sedang | Tinggi / Rendah |

---

## 2. Peta Power/Interest (Mendelow Framework)

 visualisasi peta Power/Interest untuk stakeholder Repository UMI:

 PENGARUH (POWER) →
      Tinggi                       Rendah
 +--------------------------------+--------------------------------+
 | **Keep Satisfied (Puaskan)**   | **Manage Closely (Kelola)**    |
T | - Pihak Eksternal              | - Pengelola Repository/LPPM    |
I |   (Google Scholar/SINTA)       | - Tim IT PDTI UMI             |
N |                                |                                |
G |                                |                                |
G |--------------------------------+--------------------------------|
I | Monitor (Pantau)           | Keep Informed (Beri Info)  |
| - Tim Pengembang (Dev)         | - Mahasiswa / Dosen Penulis    |
i |                                |                                |
n |                                |                                |
t |                                |                                |
+--------------------------------+--------------------------------+

### Strategi Pengelolaan Kuadran:
1. **Manage Closely (Power Tinggi / Interest Tinggi):** *Pengelola Repository/LPPM* dan *Tim IT PDTI UMI*. Dilibatkan langsung dalam pengambilan keputusan arsitektur, penetapan standar metadata, dan alokasi kapasitas server.
2. **Keep Satisfied (Power Tinggi / Interest Rendah):** *Pihak Eksternal (Pengindeks SINTA/Google Scholar)*. Memastikan standar interoperabilitas (OAI-PMH) terpenuhi agar tidak ada pembatasan/pemblokiran pengindeksan institusi.
3. **Keep Informed (Power Rendah / Interest Tinggi):** *Mahasiswa & Dosen Penulis*. Memberikan panduan penggunaan yang jelas, status alur verifikasi karya ilmiah secara transparan, dan pengumuman jika terjadi pemeliharaan sistem.
4. **Monitor (Power Rendah / Interest Rendah):** *Tim Pengembang (Dev)*. Dipantau kinerjanya melalui *code review* dan pelaporan tugas secara berkala tanpa perlu pelibatan rapat manajemen berlebihan.
