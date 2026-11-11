## Ringkasan Wawancara [1]

- **Tanggal:** 24-10-2026
- **Responden (peran saja):** Mahasiswa Akhir / Penulis Tugas Akhir (R1)
- **Pewawancara:** [Muhammad Ishak]
- **Layanan yang dibahas:** Layanan Repository Institusi (Pencarian dan Unggah Dokumen)

### Pertanyaan dan ringkasan jawaban

| Pertanyaan | Ringkasan jawaban |
|---|---|
| Bagaimana pengalaman Anda saat mencari referensi karya ilmiah di sistem kampus saat ini? | Sering terjadi perlambatan pemuatan halaman pencarian (*loading* lama) saat diakses oleh banyak mahasiswa secara bersamaan di masa penyusunan skripsi. |
| Apa kendala utama yang dialami saat proses mengunggah dokumen tugas akhir? | Proses unggah sering terputus (*timeout*) atau gagal di tengah jalan apabila ukuran file PDF cukup besar. |

### Temuan yang dipakai pada laporan

- A4: Kebutuhan waktu tanggap pencarian yang cepat pada kondisi beban puncak menuntut penggunaan mesin pencari terpisah (Elasticsearch).
- A5: Keputusan penggunaan antrean pesan (*Message Queue*) pada ADR-002 untuk memproses unggahan file besar di latar belakang agar tidak *timeout*.


