## Ringkasan Wawancara [5]

- **Tanggal:** 27-10-2026
- **Responden (peran saja):** Auditor Mutu Internal UMI (R5)
- **Pewawancara:** Muh Fathul Mubbarak]
- **Layanan yang dibahas:** Pelaporan, Audit, dan Penjaminan Mutu

### Pertanyaan dan ringkasan jawaban

| Pertanyaan | Ringkasan jawaban |
|---|---|
| Data apa yang paling sering Anda butuhkan dari sistem repository untuk keperluan akreditasi? | Rekapitulasi jumlah publikasi dosen dan mahasiswa per program studi, serta bukti persetujuan (riwayat *review*) dokumen secara transparan. |
| Bagaimana dampak pengambilan data laporan yang besar tersebut terhadap sistem saat ini? | Penarikan data agregasi dalam jumlah besar sering membuat *database* lambat atau nge-*hang*, sehingga kami terpaksa meminta data secara manual ke bagian IT. |

### Temuan yang dipakai pada laporan

- A2: Auditor Mutu Internal ditempatkan pada kuadran *Keep Satisfied* dengan strategi penyediaan *log* yang transparan dan aman.
- A5: Mendorong arsitektur yang menggunakan replikasi database (CQRS/Database terpisah untuk *read* dan *write*) agar kueri pelaporan auditor tidak mengganggu performa transaksi utama.
