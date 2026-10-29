# B5. Analisis Trade-off

<!-- Penanggung jawab: Muhammad Ishak_13020240180] -->
<!-- Yang diminta: Minimal 2 pasang karakteristik yang saling memengaruhi, dengan penjelasan dan keputusan yang diambil. -->
<!-- Hapus komentar ini setelah bagian selesai. -->

### B5. Analisis Trade-off

1. **Kinerja vs Keamanan**
   * **Dampak:** Memindai file PDF untuk mencari virus, malware, dan plagiasi secara langsung saat pengguna mengunggah (meningkatkan keamanan) akan membuat proses unggah memakan waktu lebih lama (menurunkan kinerja waktu respons).
   * **Keputusan:** Kinerja didahulukan pada saat pengguna mengunggah agar respons tetap cepat. Sistem akan langsung menerima file, sementara proses pemindaian keamanan dan verifikasi berjalan secara otomatis di latar belakang (*asynchronous*).

2. **Kinerja vs Skalabilitas (Kapasitas Penyimpanan)**
   * **Dampak:** Menyimpan seluruh indeks pencarian metadata di dalam memori/RAM (*cache*) akan mendongkrak pencarian menjadi sangat cepat (kinerja maksimal). Namun, jika volume jurnal terus bertambah (skalabilitas), RAM akan segera penuh dan biaya server menjadi mahal.
   * **Keputusan:** Kinerja didahulukan khusus untuk *metadata* (teks dan abstrak) agar cepat dicari melalui *cache*. Sedangkan *file aktual* (PDF) diposisikan ke penyimpanan objek (*Object Storage*) yang lebih terukur dan berskala raksasa, meskipun kecepatan bacanya lebih standar.
3. **Konsistensi Data vs Ketersediaan Sistem (Availability)**
   * **Dampak:** Menjamin konsistensi data secara instan (strong consistency) di seluruh server saat ada transaksi unggah jurnal baru akan memperlambat waktu respons dan berisiko membuat sistem tidak dapat diakses (downtime) jika salah satu node server bermasalah.
   *  **Keputusan:**Menerapkan konsep eventual consistency, di mana data jurnal yang baru diunggah langsung tersedia untuk pengunggah, sementara pembaruan indeks pencarian global disinkronkan secara berkala dalam hitungan detik.
