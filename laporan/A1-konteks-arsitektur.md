# A1. Analisis Empat Konteks Arsitektur

<!-- Penanggung jawab: Muh. Daffa Putra Riadi -->

Layanan inti yang dianalisis adalah **layanan repository institusi dan jurnal ilmiah UMI**, yang mencakup unggah karya, verifikasi, publikasi, dan pencarian. Tabel berikut menjelaskan kondisi layanan pada empat konteks arsitektur beserta pengaruhnya pada rancangan.

| Konteks | Kondisi layanan | Pengaruh pada arsitektur |
|---|---|---|
| **Teknis** | Repository institusi UMI beralamat di repository.umi.ac.id, memakai platform *E-Prints*, dan tercatat pada portal RAMA [1]. Jurnal ilmiah diterbitkan pada situs terpisah. Sebagai contoh, jurnal KIMA milik Fakultas Sastra berjalan pada *Open Journal Systems* (OJS) di jurnal.fs.umi.ac.id dan menyediakan pendaftaran serta login sendiri [2]. Layanan ini terdiri atas platform berbeda yang berdiri masing-masing. | Arsitektur dibangun di atas platform yang sudah ada dan berbeda (E-Prints dan OJS), sehingga rancangan berfokus pada konfigurasi, ekstensi, dan integrasi, terutama pertukaran metadata dan pengelolaan akun, bukan membangun dari nol. |
| **Siklus hidup proyek** | Repository dan situs jurnal sudah beroperasi dan dapat diakses publik [1], [2]. Tugas ini berupa analisis dan perbaikan arsitektur pada sistem yang berjalan, bukan pembangunan sistem baru. | Perubahan harus bertahap dan tidak boleh merusak karya yang sudah terbit. Data, tautan permanen, dan riwayat verifikasi lama harus tetap dapat diakses. |
| **Bisnis** | Layanan menyimpan dan menyebarkan karya ilmiah sivitas akademika UMI sehingga mendukung visibilitas institusi, dan repository terdaftar pada portal agregator nasional [1]. Pada sisi jurnal, penerbitan dikelola unit penerbit di tingkat fakultas (KIMA diterbitkan oleh P3I Fakultas Sastra) dan memakai lisensi Creative Commons Atribusi-BerbagiSerupa 4.0 [2]. | Karya harus memiliki metadata yang baku agar dapat dipanen portal eksternal, dan setiap karya harus melalui alur verifikasi yang tercatat sebelum dipublikasikan. Pengelolaan jurnal yang tersebar di tingkat fakultas menuntut standar bersama agar repository dan jurnal tetap konsisten. |
| **Profesional** | Jurnal memiliki tim editorial, proses peninjauan sejawat, dan ketentuan etika publikasi [2]. Verifikasi dan penyuntingan karya dilakukan oleh editor atau petugas, bukan oleh pengembang sistem. | Alur verifikasi dan penyuntingan harus mudah dipakai oleh editor dan petugas yang tidak harus berlatar teknis, dan perawatan sistem harus ringan agar tidak bergantung pada satu orang ahli. |

**Keterkaitan antarkonteks.** Karena repository dan jurnal berjalan pada platform berbeda yang sudah ada (konteks teknis) dan sudah beroperasi (siklus hidup), perubahan arsitektur harus berupa penyempurnaan bertahap, bukan penggantian total. Kebutuhan bisnis akan metadata baku dan verifikasi tercatat, ditambah pengelolaan jurnal yang tersebar di tingkat fakultas, memengaruhi desain integrasi antarplatform. Sementara itu, para pengelola yang berperan sebagai editor dan petugas (konteks profesional) membatasi kerumitan alur kerja yang dapat diterima pada rancangan tersebut.

**Referensi bagian ini:** [1], [2] (lihat `laporan/daftar-pustaka.md`).
