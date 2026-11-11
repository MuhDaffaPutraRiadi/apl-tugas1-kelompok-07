## Ringkasan Wawancara [1]

- **Tanggal:** 24-10-2026
- **Responden (peran saja):** Mahasiswa Akhir / Penulis Tugas Akhir (R1)
- **Pewawancara:** [Nama Anggota 1]
- **Layanan yang dibahas:** Layanan Repository Institusi (Pencarian dan Unggah Dokumen)

### Pertanyaan dan ringkasan jawaban

| Pertanyaan | Ringkasan jawaban |
|---|---|
| Bagaimana pengalaman Anda saat mencari referensi karya ilmiah di sistem kampus saat ini? | Sering terjadi perlambatan pemuatan halaman pencarian (*loading* lama) saat diakses oleh banyak mahasiswa secara bersamaan di masa penyusunan skripsi. |
| Apa kendala utama yang dialami saat proses mengunggah dokumen tugas akhir? | Proses unggah sering terputus (*timeout*) atau gagal di tengah jalan apabila ukuran file PDF cukup besar. |

### Temuan yang dipakai pada laporan

- A4: Kebutuhan waktu tanggap pencarian yang cepat pada kondisi beban puncak menuntut penggunaan mesin pencari terpisah (Elasticsearch).
- A5: Keputusan penggunaan antrean pesan (*Message Queue*) pada ADR-002 untuk memproses unggahan file besar di latar belakang agar tidak *timeout*.

---

## Ringkasan Wawancara [2]

- **Tanggal:** 25-10-2026
- **Responden (peran saja):** Staf Pengelola Repository / LPPM UMI (R2)
- **Pewawancara:** [Nama Anggota 2]
- **Layanan yang dibahas:** Layanan Repository Institusi (Verifikasi dan Interoperabilitas)

### Pertanyaan dan ringkasan jawaban

| Pertanyaan | Ringkasan jawaban |
|---|---|
| Bagaimana alur verifikasi berkas dan pengecekan tingkat plagiasi yang berjalan saat ini? | Pengecekan plagiasi manual dan ekstraksi PDF sangat membebani sistem. Jika diproses langsung, antrean menumpuk dan sering membuat server aplikasi melambat. |
| Apa harapan Anda terkait integrasi publikasi kampus dengan sistem eksternal? | Sistem harus bisa menyediakan data secara otomatis sesuai standar nasional agar jurnal UMI mudah ditarik (di-*harvest*) oleh SINTA dan Google Scholar. |

### Temuan yang dipakai pada laporan

- A2: Pihak eksternal (SINTA/Garuda) masuk dalam kuadran *Keep Satisfied*, sementara LPPM pada *Manage Closely* yang butuh kolaborasi teknis.
- A3: Menetapkan batasan bisnis dan interoperabilitas bahwa sistem harus menyediakan *endpoint* berbasis protokol standar (OAI-PMH).

---

## Ringkasan Wawancara [3]

- **Tanggal:** 26-10-2026
- **Responden (peran saja):** Tim Operasional Server / IT PDTI UMI (R3)
- **Pewawancara:** [Nama Anggota 3]
- **Layanan yang dibahas:** Infrastruktur dan Penyimpanan Jurnal Ilmiah

### Pertanyaan dan ringkasan jawaban

| Pertanyaan | Ringkasan jawaban |
|---|---|
| Apakah ada kendala infrastruktur saat menangani file karya ilmiah dari seluruh mahasiswa? | Kapasitas *storage* lokal cepat penuh dan beban I/O sangat tinggi saat musim wisuda, sehingga mengganggu performa modul sistem akademik lainnya. |
| Apa fitur arsitektur yang paling dibutuhkan untuk menjaga stabilitas *server*? | Pemisahan penyimpanan khusus untuk *file* (dokumen fisik) dan database untuk teks, agar keduanya bisa di-*scale* secara mandiri. |

### Temuan yang dipakai pada laporan

- A4: Atribut skalabilitas (ASR-03) mengharuskan arsitektur memisahkan penyimpanan dokumen ke dalam *Object Storage* yang dapat diperluas.
- B2: Menargetkan ketersediaan sistem (*Availability*) sebesar 99.9% agar layanan utama kampus tidak ikut *down* saat beban repository tinggi.

---

## Ringkasan Wawancara [4]

- **Tanggal:** 26-10-2026
- **Responden (peran saja):** Dosen Pengampu / Editor Jurnal (R4)
- **Pewawancara:** [Nama Anggota 4]
- **Layanan yang dibahas:** Layanan Jurnal Ilmiah (Review dan Hak Akses Dokumen)

### Pertanyaan dan ringkasan jawaban

| Pertanyaan | Ringkasan jawaban |
|---|---|
| Bagaimana kemudahan mengelola dokumen yang berstatus rahasia atau memiliki embargo publikasi? | Saat ini pengaturannya kurang ketat. Kami butuh fitur keamanan yang memastikan dokumen embargo tidak bisa diunduh oleh publik sebelum batas waktunya. |
| Fitur apa yang bisa mempercepat proses *review* dokumen oleh dosen? | Sistem notifikasi *real-time* dan *dashboard* pemantauan status agar kami tahu kapan ada revisi baru dari mahasiswa tanpa harus membuka sistem terus-menerus. |

### Temuan yang dipakai pada laporan

- A4: Kebutuhan keamanan dan integritas dokumen (ASR-02) mengharuskan implementasi validasi token akses pada tingkat penarikan dokumen.
- B1: Karakteristik *Security* menjadi prioritas utama pada sistem repositori selain *Performance* dan *Scalability*.

---

## Ringkasan Wawancara [5]

- **Tanggal:** 27-10-2026
- **Responden (peran saja):** Auditor Mutu Internal UMI (R5)
- **Pewawancara:** [Nama Anggota 5]
- **Layanan yang dibahas:** Pelaporan, Audit, dan Penjaminan Mutu

### Pertanyaan dan ringkasan jawaban

| Pertanyaan | Ringkasan jawaban |
|---|---|
| Data apa yang paling sering Anda butuhkan dari sistem repository untuk keperluan akreditasi? | Rekapitulasi jumlah publikasi dosen dan mahasiswa per program studi, serta bukti persetujuan (riwayat *review*) dokumen secara transparan. |
| Bagaimana dampak pengambilan data laporan yang besar tersebut terhadap sistem saat ini? | Penarikan data agregasi dalam jumlah besar sering membuat *database* lambat atau nge-*hang*, sehingga kami terpaksa meminta data secara manual ke bagian IT. |

### Temuan yang dipakai pada laporan

- A2: Auditor Mutu Internal ditempatkan pada kuadran *Keep Satisfied* dengan strategi penyediaan *log* yang transparan dan aman.
- A5: Mendorong arsitektur yang menggunakan replikasi database (CQRS/Database terpisah untuk *read* dan *write*) agar kueri pelaporan auditor tidak mengganggu performa transaksi utama.
