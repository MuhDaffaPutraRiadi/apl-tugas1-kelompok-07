# A2. Stakeholder dan Peta Power/Interest

<!-- Penanggung jawab: [Muhammad Ishak] -->
<!-- Yang diminta: Stakeholder register minimal 6 stakeholder dari lima kelompok, ditambah peta power/interest (gambar dari folder diagram/). -->
<!-- Hapus komentar ini setelah bagian selesai. -->


# A2. Stakeholder dan Peta Power/Interest

## 1. Stakeholder Register
Tabel berikut mendaftarkan 6 stakeholder dari lima kelompok stakeholder utama untuk Layanan Repository Institusi dan Jurnal Ilmiah UMI:

| Stakeholder | Kelompok | Kebutuhan Utama | Ekspektasi Kualitas | Prioritas | Power / Interest |
|---|---|---|---|---|---|
| **Pengelola Repository & LPPM UMI** | Manajer Bisnis | Memastikan karya ilmiah tervalidasi, sesuai standar publikasi, dan terbebas dari plagiasi. | Data akurat, alur verifikasi jelas, dan laporan publikasi terintegrasi. | Tinggi | High Power / High Interest |
| **Auditor Mutu Internal UMI** | Pihak Eksternal | Memastikan seluruh dokumen publikasi terdata rapi dan mematuhi regulasi akreditasi. | Akses log transparan, data konsisten, dan mudah diaudit. | Tinggi | High Power / Low Interest |
| **Mahasiswa & Dosen Penulis** | Pengguna Akhir | Mengunggah karya ilmiah, memantau status verifikasi, dan mencari referensi jurnal. | Antarmuka mudah digunakan (*Usability*) dan pencarian cepat (< 2 detik). | Tinggi | Low Power / High Interest |
| **Tim Pengembang (PDTI UMI)** | Tim Pengembang | Mengembangkan modul pencarian, form unggah, dan integrasi API sistem eksternal. | Kode modular, mudah dirawat (*Maintainability*), dan dokumentasi rapi. | Sedang | Low Power / Low Interest |
| **Tim Operasional Server (IT)** | Tim Operasional | Mengelola infrastruktur server, kapasitas penyimpanan PDF, dan keamanan jaringan. | Ketersediaan tinggi (*Availability 24/7*) dan sistem aman dari peretasan. | Tinggi | High Power / Low Interest |
| **Pihak Eksternal (SINTA / Google Scholar)** | Pihak Eksternal | Memanen (*harvesting*) metadata karya ilmiah secara otomatis untuk pengindeksan publikasi. | Standar metadata konsisten (*Interoperability*) dan akses OAI-PMH stabil. | Sedang | High Power / Low Interest |

---

## 2. Peta Power/Interest (Mendelow) dan Strategi

Posisi tiap stakeholder pada Peta *Power/Interest* digambarkan pada diagram `diagram/A2-peta-power-interest.png`. Berikut adalah pembagian kuadran dan strategi pengelolaannya:

![Peta Power Interest Stakeholder](diagram/A2-peta-power-interest.png)

---

### Penjelasan Strategi Pengelolaan Kuadran

* **KEEP SATISFIED (Puaskan & Pelihara) — High Power / Low Interest**
  * **Stakeholder:** Auditor Mutu Internal UMI, Tim Operasional Server (IT), Pihak Eksternal (SINTA / Google Scholar).
  * **Strategi Audit & Stabilitas:** Sediakan log transparan dan jaga ketersediaan server tanpa membebani urusan teknis harian.

* **MANAGE CLOSELY (Kelola dengan Erat) — High Power / High Interest**
  * **Stakeholder:** Pengelola Repository & LPPM UMI, Dosen Pengampu / Editor Jurnal.
  * **Strategi Kolaborasi Erat:** Libatkan langsung pada aturan bisnis repository, alur approval verifikasi, dan format data publikasi.

* **MONITOR (Pantau / Minimum Effort) — Low Power / Low Interest**
  * **Stakeholder:** Tim Pengembang (PDTI UMI).
  * **Strategi Pemantauan:** Pantau metrik kualitatif kode, review pull request, dan status performa sistem berkala.

* **KEEP INFORMED (Beri Informasi / Komunikasi) — Low Power / High Interest**
  * **Stakeholder:** Mahasiswa & Dosen Penulis.
  * **Strategi Komunikasi Rutin:** Berikan panduan alur unggah dokumen PDF, notifikasi status verifikasi karya ilmiah real-time, dan kemudahan pengaduan kendala.
