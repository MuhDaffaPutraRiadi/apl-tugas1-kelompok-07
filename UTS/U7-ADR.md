# U7. Architecture Decision Records (ADR) Baru

Dua ADR berikut merupakan keputusan tambahan yang diturunkan dari kebutuhan yang ditemukan pada tugas kelompok sebelumnya. Keduanya **tidak menggantikan** ADR-001 (Elasticsearch) dan ADR-002 (Message Queue). Status masih *Proposed* karena memerlukan persetujuan pengelola layanan dan validasi teknis.

## ADR-003 — Pemisahan Beban Baca Pelaporan Auditor dengan CQRS / Read Model

- **Status:** Proposed
- **Tanggal:** 02-12-2026
- **Konteks:** Wawancara R5 menyebutkan penarikan data agregasi publikasi untuk akreditasi dapat membuat database lambat atau tidak responsif, sehingga auditor terkadang meminta data secara manual kepada bagian IT. Database transaksi juga harus melayani proses unggah, verifikasi, dan perubahan status dokumen. Jika query laporan berat dijalankan pada database yang sama, beban baca dapat mengganggu transaksi utama.
- **Keputusan:** Menerapkan pendekatan CQRS secara terbatas untuk kebutuhan pelaporan. Transaksi unggah, verifikasi, dan publikasi tetap menulis ke database utama. Data yang dibutuhkan untuk laporan disalin melalui event/proses sinkronisasi ke read model atau read replica yang khusus melayani query agregasi auditor. Dashboard auditor membaca dari read model, sedangkan perubahan data tetap dilakukan melalui layanan aplikasi utama.
- **Konsekuensi:**
  - **Positif:** Query laporan tidak langsung membebani database transaksi; dashboard auditor dapat dioptimalkan untuk agregasi; kapasitas baca dapat ditambah terpisah.
  - **Negatif:** Data pada read model dapat tertinggal beberapa saat; diperlukan sinkronisasi, pemantauan lag, penanganan event gagal, dan rekonsiliasi data.
  - **Konsekuensi operasional:** Hak akses auditor harus dibatasi pada data yang relevan, dan read model tidak boleh menjadi jalur untuk mengubah data utama.
- **Compliance (cara memastikan keputusan dipatuhi):**
  1. Uji beban query laporan pada read model sambil menjalankan simulasi transaksi unggah/verifikasi.
  2. Ukur replication/event lag dan tetapkan target awal, misalnya data laporan diperbarui maksimal 60 detik setelah transaksi berhasil.
  3. Pastikan endpoint dashboard auditor hanya membaca read model dan tidak memiliki hak tulis ke database transaksi.
  4. Rekonsiliasi jumlah publikasi pada read model dengan database utama secara berkala.

## ADR-004 — Pengendalian Akses Dokumen Embargo melalui Private Object Storage dan Signed URL

- **Status:** Proposed
- **Tanggal:** 02-12-2026
- **Konteks:** Wawancara R4 menyebutkan pengaturan dokumen rahasia atau embargo perlu diperketat agar dokumen tidak dapat diunduh publik sebelum waktu yang ditentukan. URL file yang dapat diakses langsung berisiko dibagikan atau dibuka tanpa melewati pemeriksaan peran dan status publikasi.
- **Keputusan:** Menyimpan PDF yang belum publik pada bucket/container Object Storage privat. Semua permintaan unduh harus melewati backend. Backend memeriksa autentikasi, peran RBAC, status verifikasi, dan rentang waktu embargo. Jika akses diizinkan, backend memberikan signed URL berumur pendek; jika tidak, permintaan ditolak. File publik juga hanya dipindahkan atau ditandai publik setelah keputusan publikasi yang sah.
- **Konsekuensi:**
  - **Positif:** URL file privat tidak dapat digunakan tanpa batas waktu; keputusan akses terpusat; dokumen embargo terlindungi meskipun URL sementara dibagikan setelah masa berlakunya.
  - **Negatif:** Unduhan menambah satu langkah pemeriksaan pada backend; signed URL perlu dikelola dengan masa berlaku yang tepat; jika layanan otorisasi tidak tersedia, unduhan privat harus ditolak.
  - **Konsekuensi operasional:** konfigurasi bucket, rotasi kredensial, pencatatan audit, dan pengujian akses perlu dilakukan secara rutin.
- **Compliance (cara memastikan keputusan dipatuhi):**
  1. Jalankan uji negatif untuk memastikan pengguna anonim dan pengguna tanpa peran yang sesuai tidak dapat mengunduh dokumen embargo.
  2. Pastikan bucket privat tidak mengizinkan akses publik langsung.
  3. Uji signed URL setelah kedaluwarsa dan pastikan akses ditolak.
  4. Catat setiap pemberian/penolakan akses dokumen pada audit log.
  5. Lakukan pemeriksaan konfigurasi akses sebelum rilis dan setelah perubahan infrastruktur.

## Hubungan dengan ADR sebelumnya

| ADR | Keputusan | Hubungan dengan UTS |
|---|---|---|
| ADR-001 (sudah ada) | Elasticsearch sebagai mesin pencari terpisah | Mendukung skenario Performance pada U2 dan taktik U3. |
| ADR-002 (sudah ada) | Message Queue untuk pemrosesan PDF asinkron | Mendukung skenario Scalability pada U2 dan pola Event-Driven pada U4. |
| ADR-003 (baru) | CQRS/read model untuk laporan auditor | Menanggapi temuan wawancara R5 dan risiko beban query agregasi. |
| ADR-004 (baru) | Private Object Storage dan signed URL untuk dokumen embargo | Menanggapi temuan wawancara R4 dan skenario Security pada U2. |

