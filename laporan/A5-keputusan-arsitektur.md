# A5. Keputusan Arsitektur dan ADR

<!-- Penanggung jawab: [Muhammad Ishak] -->
<!-- Yang diminta: Minimal 2 ADR (Title, Status, Context, Decision, Consequences, Compliance). Ringkasan di sini, ADR lengkap di folder adr/. -->
<!-- Hapus komentar ini setelah bagian selesai. -->


## 1. Architecture Decision Records (ADR)

### ADR-001: Penggunaan Mesin Pencari Terpisah (Elasticsearch) untuk Indeks Jurnal
* **Status:** Accepted
* **Context:** Mahasiswa dan peneliti membutuhkan fitur pencarian karya ilmiah berdasarkan judul, abstrak, dan penulis yang cepat. Penggunaan query SQL standar pada basis data relasional memicu *bottleneck* saat jumlah dokumen mencapai puluhan ribu.
* **Decision:** Kami memutuskan untuk menerapkan *Elasticsearch* sebagai komponen *Search Engine* terpisah untuk menangani seluruh indeksasi dan pencarian teks karya ilmiah.
* **Consequences:** 
  * *Keuntungan:* Pencarian kata kunci dan abstrak menjadi sangat cepat (< 1 detik) dan mendukung pencarian *fuzzy search*.
  * *Kerugian:* Menambah kompleksitas infrastruktur karena harus melakukan sinkronisasi data antara database utama dan *Elasticsearch*.
* **Compliance:** Diuji melalui *load testing* pencarian otomatis pada periode pengujian sistem sebelum rilis.

---

### ADR-002: Pemrosesan Berkas PDF dan Cek Plagiasi Secara Asinkron (Message Queue)
* **Status:** Accepted
* **Context:** Pengunggahan berkas karya ilmiah membutuhkan pemrosesan berat seperti validasi *format*, ekstraksi halaman, pembentukan *thumbnail*, dan validasi plagiasi. Jika dilakukan secara langsung (*synchronous*), koneksi *browser* pengguna sering *timeout*.
* **Decision:** Kami memutuskan menggunakan antrean pesan (*RabbitMQ / Redis Queue*) untuk memproses berkas PDF secara *asynchronous* di latar belakang melalui *background worker*.
* **Consequences:**
  * *Keuntungan:* Respons halaman unggah tetap instan bagi pengguna, dan server tidak *crash* saat ada lonjakan pengunggahan berkas secara bersamaan.
  * *Kerugian:* Pengguna harus menunggu beberapa saat hingga status verifikasi berkas berubah menjadi "Selesai Diproses".
* **Compliance:** Melakukan verifikasi *log worker* dan memastikan pengujian *queue latency* di bawah 30 detik per berkas.

---

## 2. Rencana Komunikasi dan Anti-Pattern Management

* **Tempat Penyimpanan ADR:** Seluruh berkas ADR disimpan di dalam repositori proyek pada folder `/adr` dengan format Markdown yang dapat diakses oleh seluruh tim.
* **Mekanisme Pemberitahuan:** Setiap ada ADR baru atau perubahan status, tim diberi tahu melalui tautan *Pull Request* (PR) di GitHub yang wajib ditinjau oleh minimal 1 orang *peer*.

### Strategi Menghindari Anti-Pattern:
1. **Covering Your Assets (CYA):** Menghindari pembuatan keputusan untuk sekadar "aman dari kesalahan" dengan cara mewajibkan pencatatan konsekuensi untung dan rugi secara eksplisit dan jujur pada setiap ADR.
2. **Groundhog Day:** Menghindari perdebatan berulang atas keputusan yang sama dengan menjadikan berkas ADR di repositori sebagai acuan tunggal (*single source of truth*). Keputusan lama hanya bisa diubah jika dibuatkan ADR baru yang me-`supersede` ADR lama.
3. **Email-Driven Architecture:** Menghindari diskusi dan penetapan keputusan arsitektur melalui email/pesan pribadi yang terisolasi. Seluruh diskusi teknis wajib dilakukan pada kolom komentar *Issue* atau *Pull Request* GitHub repositori.
