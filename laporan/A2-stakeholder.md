# A2. Stakeholder dan Peta Power/Interest

<!-- Penanggung jawab: [Muhammad Ishak] -->
<!-- Yang diminta: Stakeholder register minimal 6 stakeholder dari lima kelompok, ditambah peta power/interest (gambar dari folder diagram/). -->
<!-- Hapus komentar ini setelah bagian selesai. -->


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

PETA POWER / INTEREST STAKEHOLDER (MENDELOW)

        KEEP SATISFIED                               MANAGE CLOSELY
     (Puaskan & Pelihara)                         (Kelola dengan Erat)
   High Power / Low Interest                     High Power / High Interest
• Auditor Mutu Internal UMI                  • Pengelola Repository & LPPM UMI
• Tim Operasional Server (IT)                • Dosen Pengampu / Editor Jurnal
• Pihak Eksternal (SINTA / Google Scholar)

              ▲                                            ▲
              │                                            │
Pengaruh Tinggi (Power ▲)                   Pengaruh Tinggi (Power ▲)
│                                            │
Kepentingan Rendah                          Kepentingan Tinggi
│                                            │
Pengaruh Rendah (Power ▼)                   Pengaruh Rendah (Power ▼)
│                                            │
▼                                            ▼

          MONITOR                                    KEEP INFORMED
 (Pantau / Minimum Effort)                    (Beri Informasi / Komunikasi)
  Low Power / Low Interest                     Low Power / High Interest
• Tim Pengembang (PDTI UMI)                  • Mahasiswa & Dosen Penulis


---

### Penjelasan Strategi Pengelolaan Kuadran

1. **MANAGE CLOSELY (Kelola dengan Erat) — High Power / High Interest**
   * **Stakeholder:** Pengelola Repository & LPPM UMI, Dosen Pengampu / Editor Jurnal.
   * **Strategi Kolaborasi Erat:** Dilibatkan langsung dalam perumusan aturan bisnis unggahan karya ilmiah, alur persetujuan verifikasi plagiasi, format metadata, dan syarat publikasi jurnal.

2. **KEEP SATISFIED (Puaskan & Pelihara) — High Power / Low Interest**
   * **Stakeholder:** Auditor Mutu Internal UMI, Tim Operasional Server (IT), Pihak Eksternal (SINTA / Google Scholar).
   * **Strategi Audit & Stabilitas:** Sediakan log aktivitas sistem yang transparan untuk kebutuhan audit mutu, jaga ketersediaan server penyimpanan PDF tanpa membebani urusan teknis harian, dan jamin standar protokol OAI-PMH tetap stabil agar pengindeksan eksternal tidak terputus.

3. **KEEP INFORMED (Beri Informasi / Komunikasi) — Low Power / High Interest**
   * **Stakeholder:** Mahasiswa & Dosen Penulis.
   * **Strategi Komunikasi Rutin:** Sediakan panduan langkah demi langkah pengunggahan dokumen PDF, berikan notifikasi status verifikasi karya ilmiah secara *real-time*, serta sediakan kanal bantuan jika terjadi kendala saat mengunggah.

4. **MONITOR (Pantau / Minimum Effort) — Low Power / Low Interest**
   * **Stakeholder:** Tim Pengembang (PDTI UMI).
   * **Strategi Pemantauan:** Pantau metrik kualitas kode, lakukan *review pull request* sebelum penggabungan fitur baru, dan evaluasi status performa mesin pencari secara berkala.
