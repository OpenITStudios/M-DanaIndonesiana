# Review Kesegaran Acuan Biaya — Ringkasan Publik (16 November 2026)

**Status:** SOURCE_REVIEWED / laporan proses terbatas.  
**Ruang kerja:** pemeriksaan terbimbing sumber Google Drive privat dan katalog publik; **bukan** laporan keuangan, RAB proyek, audit pemerintah, atau persetujuan anggaran.  
**Kebijakan data:** hanya metode dan kelas hasil yang aman dipublikasikan. Tidak menyertakan nilai keuangan, kode pos proyek, identitas penyedia terkait proyek, berkas penawaran, tautan/ID privat, atau dokumen perjanjian.

## Yang diperiksa dan diperbarui

1. **Struktur sumber privat:** revisi rencana biaya tetap berbentuk Google Sheets native dengan lembar rencana dan tahap terkait; judul Data Dukung dibuat ringkas dan seragam, satu bidang acuan per pos. Tautan bukti berada di ruang privat.
2. **Durasi rencana:** penyesuaian durasi kegiatan dan langganan yang relevan dicatat pada draf privat. Penyesuaian draf **bukan** perubahan pendanaan yang telah disetujui.
3. **Umur dokumen sumber:** metadata lampiran lama diperiksa; dokumen dengan tanggal lebih lama tetap arsip, bukan otomatis tidak sah. Berkas yang baru diunggah belum tentu memuat penawaran baru.
4. **Harga penyedia berulang:** katalog publik beberapa layanan digital yang sama dengan sumber privat diperiksa. Statusnya hanya **pembanding publik**, bukan penawaran individual, tarif bersih setelah pajak, bukti checkout, atau bukti transaksi.
5. **Jasa kreatif dan perjalanan:** beberapa penawaran khusus dan tarif berdasarkan tanggal kegiatan belum mempunyai pengganti yang sebanding. Satu contoh daftar sewa kendaraan hanya menunjukkan harga paket umum dan **tidak** membuktikan harga perjalanan antarkota.
6. **Pagu dan tarif pemerintah:** rujukan resmi berdasarkan tahun anggaran diklasifikasikan terpisah dari harga pasar. Nomor kategori/halaman merupakan navigasi sumber; penerapannya pada kegiatan nyata harus diuji terhadap kategori, waktu, dan perjanjian yang sah.

Hasil per kode, nominal, tautan lampiran, dan status dokumen riil **tetap hanya berada dalam ruang kerja Google Drive privat yang berwenang**. Tidak ada salinan data tersebut yang dibuat di GitHub.

## Status bukti

| Kelas bukti | Status internal | Batas klaim |
|---|---|---|
| Struktur/rumus Google Sheets | SOURCE_REVIEWED melalui pembacaan konektor | Bukan validasi cetak atau pengesahan auditor |
| Metadata lampiran lama | REVIEWED untuk berkas yang dapat diakses | Tanggal unggah atau modifikasi bukan tanggal tarif berlaku |
| Katalog layanan digital | PUBLIC_COMPARATOR_REVIEWED | Harga konfigurasi, pajak, kurs dan checkout belum tentu sama |
| Penawaran jasa khusus | NEW_QUOTE_NOT_VERIFIED | Tidak boleh diasumsikan telah diperbarui |
| Perjalanan dan akomodasi | ITINERARY/QUOTE_NOT_VERIFIED | Tanggal, rute, kelas, penyedia dan jenis perjalanan perlu dicocokkan |
| SBM/Juknis | REFERENCE_ONLY hingga cocok dengan konteks | Tidak otomatis merupakan tarif minimum atau persetujuan proyek |
| Persetujuan revisi | NOT_VERIFIED | Tidak boleh dinyatakan APPROVED/SUBMITTED/EXTERNAL_CONFIRMED |

## Aturan tindak lanjut yang dipertahankan

- Gunakan penyedia dan spesifikasi semula ketika membandingkan harga; jangan mengganti vendor karena hasil pencarian lebih murah.
- Simpan sumber lama dan sumber baru dengan tanggal serta jenis bukti yang berbeda. Perbandingan katalog tidak boleh menggantikan kontrak/penawaran yang belum diterima.
- Jangan mengubah harga satuan, pagu disetujui, komposisi, termin, atau realisasi hanya karena katalog berubah atau karena versi SBM terbaru ditemukan.
- Catat status **UNKNOWN/NEEDS_REVIEW** bila bukti tidak cukup. Keputusan pemakaian aturan tetap mengikuti [Source Authority](../foundation/02-source-authority.md), [finance-reporting](../../kits/dana-indonesiana/finance/CONTRACT.md), dan [Regulatory Source Register](../regulations/source-register.md).
- Perubahan/pelaporan proyek sebenarnya tetap memakai Drive privat; repo ini bukan penyimpanan RAB asli, proposal, kontrak, penawaran atau transaksi.

## Provenance dan batas eksekusi

**Metode:** ChatGPT dengan konektor Google Drive (inspeksi sumber privat yang diotorisasi) dan GitHub (laporan sumber publik).  
**Proof ceiling:** SOURCE_REVIEWED untuk pemeriksaan dokumen yang benar-benar dibaca, PUBLIC_COMPARATOR_REVIEWED untuk katalog yang benar-benar ditinjau.  
**NOT_EXECUTED:** tes lokal, GitHub Actions/CI, pemeriksaan native seluruh tampilan atau halaman cetak, audit resmi, validasi hukum dan persetujuan/submit pendanaan.

**Hasil:** ringkasan publik ini adalah handoff proses; isi RAB dan bukti keuangan proyek tidak dibawa ke repository. Status kegiatan privat tidak dapat disimpulkan atau direkonstruksi dari dokumen publik ini.
