# A3. Batasan Sistem

<!-- Penanggung jawab: [Muhammad Ishak] -->
<!-- Yang diminta: Minimal 2 batasan untuk tiap kategori (teknologi, bisnis, operasional), disertai dampaknya. -->
<!-- Hapus komentar ini setelah bagian selesai. -->

Berikut adalah batasan-batasan yang memengaruhi rancangan arsitektur Layanan Repository Institusi dan Jurnal Ilmiah UMI:

| Kategori Batasan | Deskripsi Batasan | Dampak pada Arsitektur |
|---|---|---|
| **Teknologi 1** | Harus terintegrasi dengan basis data Civitas/SIAKAD UMI yang sudah ada untuk autentikasi penulisan. | Arsitektur wajib menyediakan *connector* atau API khusus ke database utama UMI tanpa merubah skema DB internal SIAKAD. |
| **Teknologi 2** | Penggunaan format berkas dokumen dibatasi khusus pada format PDF yang terkompresi. | Arsitektur harus memiliki modul *file validator* di server untuk memeriksa tipe MIME dan mengompres dokumen PDF sebelum disimpan. |
| **Bisnis 1** | Anggaran penyimpanan server terbatas untuk penyewaan *cloud storage* komersial. | Arsitektur harus menerapkan pemisahan penyimpanan (*hybrid storage*): metadata di database server kampus, sedangkan file PDF di *Object Storage* internal. |
| **Bisnis 2** | Karya ilmiah harus dapat diindeks oleh pihak luar (Google Scholar, Garuda, SINTA) sesuai regulasi DIKTI. | Arsitektur wajib menyediakan *endpoint* protokol OAI-PMH (*Open Archives Initiative Protocol for Metadata Harvesting*). |
| **Operasional 1** | Tim operasional IT PDTI UMI memiliki sumber daya terbatas untuk pemantauan manual 24/7. | Arsitektur harus dilengkapi sistem *automated logging*, *health check*, dan pemulihan otomatis (*auto-restart*) jika terjadi kegagalan layanan. |
| **Operasional 2** | Proses verifikasi dan cek plagiasi harus selesai sebelum periode wisuda tanpa menyebabkan kemacetan sistem. | Arsitektur harus menggunakan sistem *asynchronous queue* (antrean pesan) agar pemrosesan berkas PDF tidak memblokir antarmuka pengguna. |
