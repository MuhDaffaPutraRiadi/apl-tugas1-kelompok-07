# U5. Desain dan Diagram Arsitektur

Bagian ini menyajikan tiga diagram: diagram konteks, diagram arsitektur yang menerapkan pola pada U4, dan diagram UML. Ketiganya menggunakan layanan repository institusi dan jurnal ilmiah UMI sebagai batas sistem.

## U5.1 Diagram konteks

Diagram konteks menunjukkan aktor eksternal dan pertukaran informasi dengan layanan repository. Aktor eksternal tidak mengakses database atau Object Storage secara langsung.

```mermaid
flowchart LR
    M[Mahasiswa / Penulis]
    D[Dosen / Peneliti]
    P[Pengunjung Publik]
    E[Editor / Petugas Verifikasi]
    A[Auditor Mutu Internal]
    T[Pengelola Teknis PDTI]
    X[Portal Agregator Nasional<br/>RAMA / Garuda / SINTA]
    R((Layanan Repository Institusi<br/>dan Jurnal Ilmiah UMI))

    M -->|Unggah karya, metadata,<br/>lihat status| R
    R -->|Tanda terima, status,<br/>catatan revisi| M
    D -->|Unggah/cari karya| R
    R -->|Hasil pencarian,<br/>status publikasi| D
    P -->|Cari dan unduh karya publik| R
    R -->|Metadata dan file publik| P
    E -->|Review, keputusan,<br/>pengaturan embargo| R
    R -->|Daftar antrean,<br/>dokumen, riwayat review| E
    A -->|Permintaan rekap dan audit| R
    R -->|Rekap publikasi,<br/>audit trail| A
    T <-->|Konfigurasi, monitoring,<br/>backup dan pemulihan| R
    X <-->|Harvest metadata<br/>melalui OAI-PMH| R
```

**Keterangan:** layanan repository menjadi pusat pengelolaan metadata, status publikasi, akses dokumen, dan alur verifikasi. Portal eksternal hanya mengambil metadata sesuai protokol yang disediakan. Pengunjung publik hanya memperoleh dokumen yang telah diizinkan untuk publikasi.

## U5.2 Diagram arsitektur yang menerapkan pola

Diagram ini menerapkan Layered Architecture pada aplikasi dan Event-Driven Architecture pada proses unggah, verifikasi, indeksasi, notifikasi, serta pembaruan laporan.

```mermaid
flowchart TB
  subgraph L1["Presentation Layer"]
    UI1[Portal Publik dan Pencarian]
    UI2[Portal Penulis / Unggah]
    UI3[Dashboard Editor dan Verifikator]
    UI4[Dashboard Auditor]
  end

  subgraph L2["Application / Business Layer"]
    API[API Gateway / Backend Application]
    AUTH[Authentication dan RBAC]
    DOC[Document dan Metadata Service]
    VERIFY[Verification dan Embargo Service]
    SEARCH[Search Service]
    REPORT[Reporting Service]
    OAI[OAI-PMH Endpoint]
  end

  subgraph L3["Data / Infrastructure Layer"]
    DB[(Database Transaksi)]
    OBJ[(Object Storage PDF)]
    ES[(Elasticsearch)]
    CACHE[(Redis Cache)]
    BROKER[[Message Queue]]
    WORKER[Background Workers]
    READ[(Read Model / Read Replica)]
    AUDIT[(Audit Log)]
  end

  UI1 --> API
  UI2 --> API
  UI3 --> API
  UI4 --> API
  API --> AUTH
  API --> DOC
  API --> VERIFY
  API --> SEARCH
  API --> REPORT
  API --> OAI

  DOC --> DB
  DOC --> OBJ
  VERIFY --> DB
  VERIFY --> AUDIT
  SEARCH --> ES
  SEARCH --> CACHE
  REPORT --> READ
  OAI --> DB

  DOC -->|DocumentUploaded| BROKER
  VERIFY -->|DocumentVerified / Published| BROKER
  BROKER --> WORKER
  WORKER --> OBJ
  WORKER --> DB
  WORKER -->|Index update event| ES
  WORKER -->|Report projection event| READ
  WORKER -->|Notification event| API
  DB -->|Perubahan data terpilih| READ
```

**Keterangan pola:**
- Pembagian tiga lapisan menunjukkan Layered Architecture.
- `Message Queue` dan background worker menunjukkan Event-Driven Architecture.
- Elasticsearch melayani pencarian metadata, bukan menyimpan file PDF utama.
- Object Storage menyimpan file PDF; database menyimpan metadata dan status.
- Read Model/Read Replica disediakan untuk query laporan auditor agar beban baca agregasi tidak mengganggu transaksi utama. Rancangan ini merupakan pengembangan dari kebutuhan R5, bukan komponen yang dinyatakan sudah berjalan.

## U5.3 Diagram UML — Sequence Diagram proses unggah sampai publikasi

```mermaid
sequenceDiagram
    actor Penulis
    participant UI as Portal Penulis
    participant API as Backend/API
    participant Auth as Authentication & RBAC
    participant DB as Database
    participant Obj as Object Storage
    participant MQ as Message Queue
    participant W as Background Worker
    participant Editor as Dashboard Editor
    participant ES as Elasticsearch

    Penulis->>UI: Mengisi metadata dan memilih PDF
    UI->>API: POST unggah + token
    API->>Auth: Validasi identitas dan peran
    Auth-->>API: Valid
    API->>API: Validasi ukuran dan tipe awal
    API->>Obj: Simpan PDF
    Obj-->>API: object_id
    API->>DB: Simpan metadata dan status Menunggu Proses
    API->>MQ: Publish DocumentUploaded
    API-->>UI: 202 Accepted + ID dokumen
    UI-->>Penulis: Tampilkan status Menunggu Proses

    MQ->>W: Ambil pekerjaan
    W->>Obj: Ambil PDF
    W->>W: Ekstraksi teks dan validasi lanjutan
    W->>DB: Simpan hasil pemrosesan
    W-->>Editor: Dokumen siap ditinjau

    Editor->>API: Beri keputusan verifikasi
    API->>Auth: Periksa peran editor
    Auth-->>API: Diizinkan
    API->>DB: Simpan keputusan dan status
    API->>MQ: Publish DocumentPublished
    MQ->>W: Ambil event publikasi
    W->>ES: Perbarui indeks pencarian
    W->>DB: Perbarui status proyeksi
    API-->>Editor: Keputusan tersimpan
```

**Keterangan:** sequence diagram memperlihatkan bahwa permintaan unggah tidak menunggu ekstraksi PDF selesai. Pengguna menerima tanda terima setelah file dan metadata awal tersimpan serta pekerjaan masuk antrean. Keputusan publikasi tetap berada pada editor/petugas yang berwenang. Indeks pencarian diperbarui setelah event publikasi diproses.

## U5.4 Tiga prinsip desain yang diterapkan

1. **Separation of Concerns:** antarmuka, aturan bisnis, dan infrastruktur dipisahkan. File PDF, metadata, indeks pencarian, dan model laporan juga mempunyai tanggung jawab penyimpanan masing-masing.
2. **Secure by Default:** akses dokumen ditolak secara default. Pemeriksaan peran, status publikasi, dan masa embargo dilakukan pada backend sebelum file diberikan. URL penyimpanan privat tidak ditampilkan sebagai tautan permanen publik.
3. **Asynchronous Processing with Traceability:** pekerjaan berat diproses melalui antrean, tetapi setiap pekerjaan memiliki ID, status, retry, dan log agar dapat ditelusuri ketika gagal atau tertunda.

## U5.5 Catatan batas rancangan

Diagram merupakan rancangan konseptual untuk tugas UTS. Diagram tidak menyatakan bahwa Elasticsearch, Redis, Message Queue, Object Storage, atau read replica telah diterapkan pada sistem produksi UMI. Komponen tersebut adalah usulan arsitektur berdasarkan ASR dan bukti wawancara pada repository tugas.
