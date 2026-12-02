
# C. Catatan Penyelesaian Folder UTS

## Ruang lingkup
Folder UTS berisi U1 sampai U7 untuk layanan repository institusi dan jurnal ilmiah UMI pada subsistem Student Learning Platform.

## Landasan yang digunakan
- `laporan/A1-konteks-arsitektur.md` sampai `laporan/A5-keputusan-arsitektur.md`
- `laporan/B1-karakteristik.md` sampai `laporan/B5-trade-off.md`
- `bukti-data/wawancara-01.md` sampai `bukti-data/wawancara-05.md`
- `adr/ADR-001.md` dan `adr/ADR-002.md`
- `diagram/A2-peta-power-interest.png` dan dokumen sumber diagramnya

## Pemetaan isi UTS
| Kode | Isi | Landasan utama |
|---|---|---|
| U1 | Konteks layanan, masalah utama, stakeholder, 3 ASR, 3 karakteristik pendorong | A1-A4, B1-B2, wawancara R1-R5 |
| U2 | Tiga skenario kualitas dengan enam komponen dan ukuran numerik | A4, B2, wawancara R1-R4 |
| U3 | Taktik, cara kerja, dan harga yang dibayar | ADR-001, ADR-002, ASR-01 sampai ASR-03 |
| U4 | Layered Architecture dan Event-Driven Architecture | B3, ADR-001, ADR-002 |
| U5 | Diagram konteks, arsitektur berpola, UML sequence, prinsip desain | A1-A5, B3, ADR-001, ADR-002 |
| U6 | Utility tree, trade-off berbobot, analisis ATAM | B5, U2-U5, wawancara R1-R5 |
| U7 | Dua ADR baru: CQRS/read model dan private Object Storage/signed URL | Wawancara R4-R5, ASR-02, kebutuhan pelaporan |

## Catatan validasi
1. Target numerik U2 dan skor U6 adalah target/penilaian rancangan, bukan hasil pengujian produksi.
2. Elasticsearch dan Message Queue dipertahankan dari ADR sebelumnya.
3. CQRS/read model dan private Object Storage/signed URL merupakan usulan tambahan yang perlu disetujui pengelola layanan.
4. Sebelum pengumpulan, kelompok perlu memeriksa kembali identitas anggota, format penamaan, ketentuan dosen, dan kesesuaian istilah dengan materi perkuliahan.
