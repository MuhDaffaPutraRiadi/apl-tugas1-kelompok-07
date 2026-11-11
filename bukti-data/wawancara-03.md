## Ringkasan Wawancara [3]

- **Tanggal:** 26-10-2026
- **Responden (peran saja):** Tim Operasional Server / IT PDTI UMI (R3)
- **Pewawancara:** [Muh Daffa Putra Riadi]
- **Layanan yang dibahas:** Infrastruktur dan Penyimpanan Jurnal Ilmiah

### Pertanyaan dan ringkasan jawaban

| Pertanyaan | Ringkasan jawaban |
|---|---|
| Apakah ada kendala infrastruktur saat menangani file karya ilmiah dari seluruh mahasiswa? | Kapasitas *storage* lokal cepat penuh dan beban I/O sangat tinggi saat musim wisuda, sehingga mengganggu performa modul sistem akademik lainnya. |
| Apa fitur arsitektur yang paling dibutuhkan untuk menjaga stabilitas *server*? | Pemisahan penyimpanan khusus untuk *file* (dokumen fisik) dan database untuk teks, agar keduanya bisa di-*scale* secara mandiri. |

### Temuan yang dipakai pada laporan

- A4: Atribut skalabilitas (ASR-03) mengharuskan arsitektur memisahkan penyimpanan dokumen ke dalam *Object Storage* yang dapat diperluas.
- B2: Menargetkan ketersediaan sistem (*Availability*) sebesar 99.9% agar layanan utama kampus tidak ikut *down* saat beban repository tinggi.
