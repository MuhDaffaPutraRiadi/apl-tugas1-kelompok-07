# U3. Taktik Arsitektur

Taktik adalah keputusan desain yang membantu arsitektur menghasilkan respons sesuai skenario kualitas pada U2. Setiap skenario memiliki taktik yang menjelaskan cara kerja dan harga/konsekuensi yang dibayar.

## U3.1 Taktik untuk Skenario Performance

**Skenario terkait:** pencarian 95% selesai kurang dari 2 detik pada 1.000 pengguna bersamaan.

### Taktik yang dipilih: Pisahkan indeks pencarian dan gunakan caching

**Cara kerja:**
1. Metadata karya yang sudah disimpan pada database utama dikirim ke proses sinkronisasi indeks.
2. Elasticsearch menyimpan indeks teks untuk judul, abstrak, penulis, dan kata kunci.
3. API pencarian mengirim kueri ke Elasticsearch, bukan menjalankan pencarian teks berat pada database transaksi.
4. Cache (misalnya Redis) menyimpan hasil pencarian populer dalam waktu terbatas.
5. Ketika metadata berubah atau karya ditarik, proses sinkronisasi memperbarui atau menghapus entri indeks dan cache.

**Harga yang dibayar (trade-off):**
- Infrastruktur bertambah: Elasticsearch dan cache perlu dipantau, dicadangkan, serta diperbarui.
- Indeks pencarian dapat sedikit tertinggal dari database utama karena sinkronisasi bersifat asinkron/eventual consistency.
- Cache membutuhkan kebijakan invalidasi agar hasil lama tidak terus ditampilkan.
- Kapasitas RAM dan penyimpanan indeks menambah biaya operasional.

**Alasan pemilihan:** taktik ini langsung mengurangi beban pencarian teks pada database transaksi dan sesuai dengan ADR Elasticsearch yang sudah ada.

## U3.2 Taktik untuk Skenario Security

**Skenario terkait:** 100% permintaan tidak sah terhadap dokumen embargo ditolak dan dicatat.

### Taktik yang dipilih: Otorisasi di sisi server dengan deny-by-default dan audit logging

**Cara kerja:**
1. Setiap permintaan unduh diperiksa oleh API, bukan hanya oleh antarmuka pengguna.
2. API memvalidasi sesi/token pengguna dan perannya melalui RBAC.
3. API membaca status dokumen, tanggal mulai/akhir embargo, dan keputusan verifikasi.
4. Akses hanya diberikan jika dokumen berstatus publik atau pengguna memiliki izin khusus yang sah.
5. Untuk file privat, API menghasilkan tautan sementara berumur pendek setelah pemeriksaan izin berhasil; URL Object Storage tidak dipublikasikan secara permanen.
6. Permintaan ditolak dan perubahan status dicatat ke audit log yang hanya dapat diakses oleh peran berwenang.

**Harga yang dibayar (trade-off):**
- Setiap permintaan unduh menambah langkah pemeriksaan dan beban pada layanan otorisasi.
- Pengelolaan peran, token, waktu kedaluwarsa tautan, dan sinkronisasi status dokumen menjadi lebih kompleks.
- Jika layanan otorisasi atau metadata tidak tersedia, akses privat harus ditolak demi keamanan (*fail closed*), sehingga ketersediaan unduhan dapat berkurang.
- Audit log memerlukan ruang penyimpanan dan kebijakan retensi.

**Alasan pemilihan:** pemeriksaan pada server melindungi file meskipun pengguna mengetahui atau membagikan URL lama. Taktik ini menanggapi kebutuhan embargo yang disampaikan R4.

## U3.3 Taktik untuk Skenario Scalability

**Skenario terkait:** tanda terima unggahan kurang dari 5 detik dan kapasitas tumbuh hingga 500 GB/tahun.

### Taktik yang dipilih: Pisahkan penyimpanan file dan pemrosesan asinkron

**Cara kerja:**
1. API memeriksa autentikasi, ukuran, dan tipe file awal.
2. File PDF disimpan ke Object Storage, sedangkan metadata dan lokasi objek dicatat di database.
3. API mengirim pesan pekerjaan ke Message Queue.
4. Background worker mengambil pesan untuk ekstraksi teks, pembuatan thumbnail, pemeriksaan format, dan proses verifikasi yang diperlukan.
5. Status pekerjaan disimpan agar pengguna dan petugas dapat memantau proses.
6. Kapasitas Object Storage dan jumlah worker dapat ditambah secara terpisah sesuai pertumbuhan data dan antrean.

**Harga yang dibayar (trade-off):**
- Pengguna tidak langsung memperoleh hasil pemeriksaan lengkap; status dokumen menjadi “menunggu diproses” sampai worker selesai.
- Sistem harus menangani pesan gagal, percobaan ulang, pesan duplikat, dan antrean yang menumpuk.
- Object Storage, Message Queue, dan worker menambah komponen yang harus dioperasikan.
- Sinkronisasi status antara database, antrean, dan penyimpanan perlu dirancang agar tidak ada metadata yang menunjuk ke file yang belum tersimpan.

**Alasan pemilihan:** taktik ini mengurangi pekerjaan berat pada permintaan unggah dan memungkinkan file tumbuh tanpa membebani database transaksi.

## U3.4 Ringkasan taktik dan biaya

| Skenario | Taktik | Manfaat utama | Harga yang dibayar |
|---|---|---|---|
| Performance | Search engine terpisah + cache | Waktu pencarian lebih stabil dan beban database berkurang | Infrastruktur tambahan, sinkronisasi indeks, invalidasi cache |
| Security | RBAC + pemeriksaan status/embargo di server + audit log | Dokumen privat tidak diberikan tanpa izin dan akses dapat ditelusuri | Latensi pemeriksaan, pengelolaan peran/token, biaya log |
| Scalability | Object Storage + Message Queue + worker | Kapasitas file dan pemrosesan dapat ditambah terpisah | Konsistensi asinkron, retry, monitoring antrean, status menunggu |


