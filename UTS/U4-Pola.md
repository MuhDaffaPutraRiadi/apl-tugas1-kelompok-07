# U4. Pola Arsitektur

Dua pola dari kategori berbeda dipilih untuk mendukung kebutuhan layanan repository UMI: **Layered Architecture** dari kategori pola struktur modul, dan **Event-Driven Architecture** dari kategori pola interaksi komponen/konektor.

## U4.1 Pola 1 — Layered Architecture (kategori: struktur modul)

### Alasan pemilihan

Layanan memiliki tanggung jawab yang berbeda: antarmuka pengguna, aturan proses repository, dan akses penyimpanan/data. Pemisahan berlapis membuat perubahan antarmuka tidak harus mengubah aturan verifikasi atau mekanisme penyimpanan. Pola ini juga membantu pengelola teknis merawat platform secara bertahap, sesuai konteks bahwa layanan telah berjalan.

### Penerapan pada layanan

1. **Presentation Layer:** halaman pencarian publik, halaman unggah penulis, dashboard verifikator/editor, dan dashboard auditor.
2. **Application/Business Layer:** autentikasi dan otorisasi, pengelolaan metadata, alur verifikasi, aturan embargo, publikasi, pencarian, dan pelaporan.
3. **Data/Infrastructure Layer:** database relasional, Elasticsearch, Object Storage, cache, Message Queue, dan integrasi eksternal OAI-PMH.

Permintaan dari pengguna melewati lapisan presentasi dan aplikasi. Lapisan aplikasi menggunakan layanan data/infrastruktur melalui antarmuka yang ditentukan; antarmuka tidak boleh mengakses database atau Object Storage secara langsung.

### Kelebihan

- Tanggung jawab komponen lebih jelas dan lebih mudah diuji.
- Perubahan UI dapat dilakukan tanpa mengubah aturan bisnis.
- Memudahkan pembatasan akses karena pemeriksaan otorisasi ditempatkan pada lapisan aplikasi.
- Cocok untuk penyempurnaan bertahap pada sistem yang sudah berjalan.

### Kekurangan

- Permintaan dapat melewati beberapa lapisan sehingga menambah overhead.
- Jika batas antarlapisan tidak dijaga, lapisan aplikasi dapat menjadi terlalu besar.
- Perubahan lintas lapisan tetap membutuhkan koordinasi kontrak API dan data.

## U4.2 Pola 2 — Event-Driven Architecture (kategori: interaksi komponen/konektor)

### Alasan pemilihan

Wawancara R1 dan R2 menyebutkan unggah, ekstraksi PDF, dan pemeriksaan plagiasi dapat menyebabkan timeout jika dilakukan secara langsung. Event-driven memungkinkan permintaan awal diselesaikan lebih cepat, sedangkan pekerjaan berat diproses oleh worker. Pola ini juga dapat digunakan untuk memperbarui indeks pencarian dan model baca laporan.

### Penerapan pada layanan

1. Setelah file disimpan dan metadata awal dicatat, layanan unggah menerbitkan event `DocumentUploaded`.
2. Message broker menyimpan event tersebut pada antrean.
3. Worker memproses ekstraksi teks, pemeriksaan file, thumbnail, dan tahapan verifikasi otomatis.
4. Setelah verifikasi atau publikasi berubah, layanan menerbitkan event seperti `DocumentVerified` atau `DocumentPublished`.
5. Consumer yang berlangganan event memperbarui indeks Elasticsearch, mengirim notifikasi, atau memperbarui model baca laporan.

Event harus memiliki ID unik dan consumer dibuat idempotent agar pesan yang terkirim ulang tidak membuat pemrosesan ganda.

### Kelebihan

- Pekerjaan berat tidak menahan respons HTTP unggah.
- Worker dapat ditambah sesuai panjang antrean.
- Komponen dapat berkembang secara relatif mandiri.
- Event yang sama dapat digunakan beberapa consumer, misalnya indeks pencarian dan notifikasi.

### Kekurangan

- Konsistensi data tidak selalu langsung; indeks atau laporan dapat terlambat diperbarui.
- Debugging lebih rumit karena alur tersebar pada beberapa consumer.
- Perlu mekanisme retry, dead-letter queue, idempotensi, dan pemantauan antrean.
- Kegagalan broker dapat menahan pemrosesan sampai layanan pulih.

## U4.3 Perbedaan gaya kedua pola

| Aspek | Layered Architecture | Event-Driven Architecture |
|---|---|---|
| Kategori | Struktur modul | Interaksi komponen/konektor |
| Cara komunikasi | Pemanggilan layanan antarlapisan secara terarah | Publikasi dan konsumsi event melalui broker |
| Fokus utama | Pemisahan tanggung jawab dan dependensi | Pelepasan ketergantungan waktu antarproses |
| Respons | Umumnya sinkron dalam satu alur permintaan | Dapat asinkron dan berjalan di latar belakang |
| Konsistensi | Lebih mudah dibuat langsung pada satu transaksi | Umumnya eventual consistency antarconsumer |
| Contoh penggunaan | API memanggil layanan verifikasi lalu repository | `DocumentUploaded` memicu worker ekstraksi PDF |

## U4.4 Batas penggunaan pola

Kedua pola tidak saling menggantikan. Layered Architecture menjadi struktur dasar pembagian modul aplikasi, sedangkan Event-Driven Architecture digunakan pada komunikasi proses yang tidak harus selesai dalam satu permintaan pengguna. Pencarian tetap menggunakan Elasticsearch sebagai komponen khusus sesuai ADR-001, dan pemrosesan unggah tetap memakai Message Queue sesuai ADR-002.
