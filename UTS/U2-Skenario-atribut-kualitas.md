# U2. Skenario Atribut Kualitas

Bagian ini menyusun tiga skenario kualitas. Setiap skenario mewakili satu karakteristik pendorong: Performance, Security, dan Scalability. Keenam komponen skenario ditulis eksplisit agar dapat diuji.

## U2.1 Skenario 1 — Performance: pencarian tetap cepat saat beban tinggi

| Komponen | Uraian |
|---|---|
| **Source (Sumber stimulus)** | Mahasiswa, dosen, peneliti, atau pengunjung repository. |
| **Stimulus** | Pengguna mengirim permintaan pencarian berdasarkan judul, penulis, abstrak, atau kata kunci. |
| **Environment (Lingkungan)** | Jam sibuk masa penyusunan skripsi/wisuda; hingga 1.000 pengguna melakukan pencarian bersamaan. |
| **Artifact (Artefak)** | API pencarian, Elasticsearch, cache, dan database metadata. |
| **Response (Respons)** | Sistem memproses kueri melalui indeks pencarian, mengambil metadata yang sesuai, lalu mengirim daftar hasil kepada pengguna. |
| **Response Measure (Ukuran respons)** | 95% permintaan pencarian selesai dalam **< 2 detik**; tingkat kegagalan permintaan **< 1%** selama uji beban yang ditentukan. |

**Kriteria lulus:** hasil uji beban menunjukkan persentil ke-95 waktu respons kurang dari 2 detik pada beban 1.000 pengguna virtual, dengan tingkat kegagalan di bawah 1%.

## U2.2 Skenario 2 — Security: dokumen embargo tidak dapat diunduh tanpa izin

| Komponen | Uraian |
|---|---|
| **Source (Sumber stimulus)** | Pengunjung publik yang tidak memiliki hak akses, atau pengguna yang mencoba membuka tautan dokumen embargo. |
| **Stimulus** | Pengguna mengirim permintaan unduh menggunakan URL dokumen atau tautan lama ketika dokumen masih berstatus embargo/belum dipublikasikan. |
| **Environment (Lingkungan)** | Sistem berjalan normal; dokumen berstatus embargo atau menunggu persetujuan; pengguna tidak memiliki peran editor/verifikator. |
| **Artifact (Artefak)** | Modul autentikasi dan otorisasi, API unduhan, metadata status dokumen, Object Storage, dan audit log. |
| **Response (Respons)** | Sistem memeriksa identitas, peran, status publikasi, dan masa embargo sebelum mengirim file. Jika tidak berwenang, sistem menolak permintaan dan mencatat percobaan akses. |
| **Response Measure (Ukuran respons)** | **100%** permintaan tidak sah terhadap dokumen embargo ditolak; **100%** percobaan akses ditolak tercatat pada audit log; pemeriksaan otorisasi selesai dalam **< 300 ms** di luar waktu transfer file. |

**Kriteria lulus:** seluruh kasus uji akses tanpa izin ditolak, tidak ada file yang terkirim, dan setiap penolakan memiliki catatan audit berisi waktu, identitas/sesi yang tersedia, dokumen, dan alasan penolakan.

## U2.3 Skenario 3 — Scalability: unggahan dan pertumbuhan penyimpanan

| Komponen | Uraian |
|---|---|
| **Source (Sumber stimulus)** | Mahasiswa atau dosen yang mengunggah karya ilmiah; sistem juga menerima pertambahan koleksi tahunan. |
| **Stimulus** | Pengguna mengunggah PDF hingga 20 MB dan beberapa pengguna melakukan unggah pada waktu berdekatan. |
| **Environment (Lingkungan)** | Periode puncak pengumpulan karya; penyimpanan bertumbuh hingga target 500 GB per tahun. |
| **Artifact (Artefak)** | API unggah, Object Storage, database metadata, Message Queue, dan background worker. |
| **Response (Respons)** | Sistem memvalidasi permintaan awal, menyimpan file ke Object Storage, mencatat metadata, memasukkan pekerjaan pemrosesan ke antrean, lalu memberi tanda terima dan status proses kepada pengguna. |
| **Response Measure (Ukuran respons)** | Tanda terima unggahan diberikan dalam **< 5 detik** untuk PDF maksimal 20 MB pada kondisi uji yang disepakati; sistem mampu menambah kapasitas Object Storage hingga **500 GB/tahun** tanpa migrasi file ke database transaksi; tidak ada file yang hilang pada uji pemulihan yang ditetapkan. |

**Kriteria lulus:** unggahan diterima sesuai target, pekerjaan pemrosesan masuk antrean, status dapat dipantau, dan kapasitas Object Storage dapat ditambah tanpa menghentikan layanan unggah.

## U2.4 Ringkasan keterlacakan

| Skenario | Karakteristik | Bukti/kebutuhan asal | Komponen utama yang akan digunakan |
|---|---|---|---|
| S1 | Performance | B2, ASR-01, wawancara R1 | Elasticsearch, cache, API pencarian |
| S2 | Security | ASR-02, wawancara R4 dan R5 | RBAC, pemeriksaan status/embargo, audit log |
| S3 | Scalability | B2, ASR-03, wawancara R1–R3 | Object Storage, Message Queue, worker |

**Catatan:** angka target adalah kriteria rancangan yang diusulkan dari target pada dokumen kelompok. Angka tersebut harus dibuktikan melalui pengujian; bukan klaim bahwa sistem UMI saat ini telah mencapainya.

