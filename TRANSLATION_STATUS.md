# Status terjemahan Indonesia

Sumber dipatok pada commit `1d695c94ccafdce3f06d6b9dfe3e6f106097693a` dari The Missing Semester of Your CS Education. Terjemahan komunitas ini tidak merupakan edisi resmi MIT dan tidak menyiratkan dukungan penulis asli.

Seluruh 40 berkas Markdown materi edisi 2019, 2020, dan 2026, lima dokumen pendukung, catatan pengajar Vim, serta empat subtitle SBV tersedia dalam bahasa Indonesia. Empat subtitle memuat 3.080 cue; timestamp dan urutannya sama dengan sumber. Audio video tetap berbahasa Inggris. Materi eksternal yang ditautkan mengikuti bahasa penerbitnya.

Terjemahan dibuat dengan OpenCode dan Hermes, lalu seluruh pasangan teks ditinjau secara independen dengan Codex. Review manusia dan pemeriksaan audio menyeluruh belum dilakukan. Istilah teknis, command, kode, komentar kode, serta output program dipertahankan. Kekeliruan transkrip yang diketahui dijelaskan di halaman subtitle.

## Revisi bahasa 2026-12-27

Sumber masih sama dengan upstream (`1d695c9`). Seluruh halaman ditulis ulang atau dirapikan dengan Claude Code dari teks sumbernya supaya lebih wajar dibaca, dengan istilah yang seragam: mahasiswa, berkas, direktori, mesin jarak jauh, mesin virtual. "Kita" dipakai jika pembaca ikut serta dan "kami" hanya untuk pengajar. Judul di daftar kuliah kini mengikuti judul halamannya. Tanggalnya ditulis lengkap (12 Januari 2026) karena format AS `1/12/26` terbaca 1 Desember.

Agen Claude terpisah membaca semua pasangan halaman dan 3.080 cue subtitle. Hasilnya 81 temuan halaman dan 232 temuan subtitle, tidak ada yang berat; koreksinya sudah diterapkan. Ini review AI, bukan manusia, dan videonya tidak ditonton.

Kekeliruan sumber yang dibiarkan mengikuti aslinya:

* `2026/shipping-code`: `~=` disebut setara dengan operator `^` di npm dan cargo. Untuk `~=2.1.0`, padanannya adalah `~`.
* `2026/debugging-profiling`: `iftop` disebut memantau per proses, padahal per koneksi.
* `2019/shell`: `SIGKILL` dan `SIGTERM` disamakan dengan `^\` dan `^C`. Keduanya mengirim `SIGQUIT` dan `SIGINT`.
* `2019/version-control`: kalimat tentang `~` dan `^` menyebut `~` dua kali.
* `2019/automation`: bulan pada cron ditulis 0-12; yang sah 1-12.

## Validasi dan pemeliharaan

Validasi lokal memakai Jekyll dari Nix dan membandingkan hasil render dengan build Jekyll dari commit sumber yang dipatok. Sebanyak 45 pasangan halaman, 287 blok preformatted, dan seluruh literal code cocok; seluruh tautan lokal, anchor, serta aset halaman Indonesia diperiksa. Ini bukan klaim bahwa semua contoh program telah dieksekusi atau semua URL eksternal masih tersedia.

Lisensi materi dan adaptasi: CC BY-NC-SA 4.0. Penulis sumber: Anish Athalye, Jon Gjengset, Jose Javier Gonzalez, dan para kontributor. Kredit dan konteks setiap halaman tetap disertakan.

Model branch: `master` mencerminkan upstream tanpa perubahan. Terjemahan, workflow publikasi, dan perbaikan hanya masuk ke branch `indonesian`. Pembaruan upstream masuk melalui merge `upstream/master` ke `indonesian`.

Untuk memperbarui sumber, pilih commit baru secara eksplisit, cocokkan inventaris dan perubahan isi, terjemahkan bagian yang berubah, lakukan review pasangan teks, lalu jalankan pemeriksaan source serta render sebelum menerbitkan. Jadwalkan pemeriksaan pembaruan sekurang-kurangnya setiap tiga bulan. Jangan menandai materi baru sebagai sudah diterjemahkan berdasarkan keberadaan berkas saja.
