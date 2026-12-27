---
layout: lecture-id
title: "Backup"
presenter: Jose
date: 2019-01-24
order: 2
video:
  aspect: 56.25
  id: lrpqYF8tcYQ
special: true
lang: id
permalink: /id/2019/backups/
---

Ada dua jenis orang:

- Orang yang melakukan backup
- Orang yang nantinya akan melakukan backup

Data apa pun milik Anda yang belum di-backup bisa hilang kapan saja, selamanya. Di sini kita akan membahas beberapa dasar backup yang baik dan jebakan dari beberapa pendekatan.

## Aturan 3-2-1

[Aturan 3-2-1](https://www.us-cert.gov/sites/default/files/publications/data_backup_options.pdf) adalah strategi umum yang disarankan untuk mem-backup data. Menurut aturan ini, sebaiknya Anda punya:

- setidaknya **3 salinan** data
- **2** salinan di **media yang berbeda**
- **1** salinan disimpan **di lokasi lain (offsite)**

Gagasan utama di balik saran ini adalah tidak menaruh semua telur di satu keranjang. Dengan 2 perangkat/disk yang berbeda, satu kegagalan hardware tidak menghilangkan semua data Anda. Demikian pula, jika satu-satunya backup disimpan di rumah lalu rumah itu terbakar atau dirampok, Anda kehilangan semuanya! Untuk itulah salinan offsite ada. Backup onsite memberi Anda ketersediaan dan kecepatan; backup offsite memberi ketahanan jika terjadi bencana.

## Menguji backup Anda

Jebakan yang umum saat melakukan backup adalah memercayai begitu saja apa yang dikatakan sistem dan tidak memverifikasi bahwa datanya bisa dipulihkan dengan benar. Toy Story 2 nyaris hilang karena backup-nya tidak berfungsi, dan [keberuntungan](https://www.youtube.com/watch?v=8dhp_20j0Ys) akhirnya menyelamatkannya.

## Versioning

Perlu Anda pahami bahwa [RAID](https://en.wikipedia.org/wiki/RAID) bukanlah backup, dan secara umum **mirroring bukan solusi backup**. Sekadar menyinkronkan berkas ke suatu tempat tidak akan membantu dalam beberapa skenario, seperti:

- Kerusakan data
- Software berbahaya
- Berkas terhapus karena keliru

Jika perubahan pada data ikut menyebar ke backup, Anda tidak akan bisa memulihkannya dalam skenario ini. Perhatikan bahwa ini berlaku untuk banyak solusi penyimpanan cloud seperti Dropbox, Google Drive, One Drive, dan sebagainya. Beberapa di antaranya memang menyimpan data yang dihapus untuk waktu singkat, tetapi biasanya antarmuka pemulihannya bukan sesuatu yang ingin Anda pakai untuk memulihkan banyak berkas.

Sistem backup yang layak sebaiknya punya versioning untuk mencegah kegagalan seperti ini. Dengan menyediakan snapshot dari waktu yang berbeda, Anda bisa dengan mudah menelusurinya untuk memulihkan apa pun yang hilang. Software jenis ini yang paling dikenal adalah macOS Time Machine.

## Deduplication

Namun, membuat beberapa salinan data bisa sangat boros ruang disk. Meski begitu, dari satu versi ke versi berikutnya, sebagian besar data akan identik dan tidak perlu ditransfer lagi. Di sinilah [deduplikasi data](https://en.wikipedia.org/wiki/Data_deduplication) berperan: dengan mencatat apa yang sudah disimpan, Anda bisa melakukan **backup inkremental**, yaitu hanya menyimpan perubahan dari satu versi ke versi berikutnya. Ini sangat mengurangi ruang yang diperlukan untuk backup setelah salinan pertama.

## Enkripsi

Karena kita mungkin mem-backup ke pihak ketiga yang tidak tepercaya seperti penyedia cloud, perlu dipertimbangkan bahwa jika data disalin *apa adanya*, data itu mungkin dilihat oleh pihak yang tidak diinginkan. Dokumen seperti laporan pajak adalah informasi sensitif yang sebaiknya tidak di-backup dalam bentuk polos. Untuk mencegahnya, banyak solusi backup menawarkan **enkripsi sisi klien**, yaitu data dienkripsi sebelum dikirim ke server. Dengan begitu, server tidak bisa membaca data yang disimpannya, tetapi Anda bisa mendekripsinya dengan kunci rahasia Anda.

Sebagai catatan tambahan, jika disk (atau partisi home) Anda tidak dienkripsi, siapa pun yang memperoleh komputer Anda bisa menembus kontrol akses pengguna dan membaca data Anda. Hardware modern mendukung baca-tulis data terenkripsi yang cepat dan efisien, jadi pertimbangkan mengaktifkan **enkripsi disk penuh**.


## Append only

Sifat-sifat yang dibahas sejauh ini berfokus pada kegagalan hardware atau kesalahan pengguna, tetapi tidak mengatasi apa yang terjadi jika pihak jahat ingin menghapus data Anda. Misalnya, jika seseorang meretas sistem Anda, bisakah mereka menghapus semua salinan data yang penting bagi Anda? Jika Anda mengkhawatirkan skenario itu, Anda memerlukan semacam solusi backup append only. Umumnya, ini berarti punya server yang mengizinkan Anda mengirim data baru tetapi menolak menghapus data yang ada. Biasanya pengguna punya dua kunci: kunci append only yang mendukung pembuatan backup baru, dan kunci akses penuh yang juga mengizinkan penghapusan backup lama yang tidak lagi diperlukan. Kunci yang kedua disimpan secara offline.

Perhatikan bahwa skenario ini cukup menantang, karena Anda perlu bisa membuat perubahan sambil tetap mencegah pengguna jahat menghapus data Anda. Solusi komersial yang ada antara lain [Tarsnap](https://www.tarsnap.com/) dan [Borgbase](https://www.borgbase.com/).


## Pertimbangan tambahan

Beberapa hal lain yang mungkin ingin Anda pelajari:

- **Backup berkala**: backup yang usang bisa menjadi hampir tidak berguna. Membuat backup secara rutin perlu dipertimbangkan untuk sistem Anda
- **Backup bootable**: beberapa program memungkinkan Anda mengkloning seluruh disk. Dengan begitu, Anda punya image yang memuat salinan lengkap sistem dan bisa langsung di-boot.
- **Strategi backup diferensial**, mungkin tidak semua data sama pentingnya bagi Anda. Anda bisa menentukan kebijakan backup yang berbeda untuk jenis data yang berbeda.
- **Backup append only**, pertimbangan tambahannya adalah memaksakan operasi append only pada repository backup untuk mencegah pihak jahat menghapusnya jika mereka menguasai mesin Anda.


## Layanan Web

Tidak semua data yang Anda pakai berada di hard disk. Jika Anda memakai **layanan web**, mungkin sebagian data yang penting bagi Anda, seperti presentasi Google Docs atau playlist Spotify, tersimpan secara daring. Contoh lain yang mudah terlupakan adalah akun email dengan akses web, seperti Gmail. Mencari solusi backup untuk kasus ini agak lebih sulit. Namun, banyak layanan memungkinkan Anda mengunduh data, baik secara langsung maupun lewat API. Tool seperti [gmvault](https://github.com/gaubert/gmvault) untuk Gmail tersedia untuk mengunduh berkas email ke komputer Anda.


## Halaman Web

Demikian pula, ada konten berkualitas tinggi di internet dalam bentuk halaman web. Jika kontennya statis, Anda bisa mem-backup-nya dengan mudah, cukup dengan menyimpan situs web itu beserta semua lampirannya. Alternatif lain adalah [Wayback Machine](https://archive.org/web/), arsip digital raksasa World Wide Web yang dikelola [Internet Archive](https://archive.org/), organisasi nirlaba yang berfokus melestarikan berbagai jenis media. Wayback Machine memungkinkan Anda menangkap dan mengarsipkan halaman web, lalu mengambil semua snapshot yang pernah diarsipkan untuk situs itu. Jika menurut Anda berguna, pertimbangkan [berdonasi](https://archive.org/donate/) untuk proyek ini.


## Sumber belajar

Beberapa program dan layanan backup bagus yang sudah kami pakai dan dengan jujur bisa kami sarankan:

- [Tarsnap](https://www.tarsnap.com/) - layanan backup daring yang dideduplikasi dan dienkripsi, untuk Anda yang benar-benar paranoid.
- [Borg Backup](https://borgbackup.readthedocs.io) - program backup dengan deduplikasi yang mendukung kompresi dan enkripsi terautentikasi. Jika memerlukan penyedia cloud, [BorgBase](https://www.borgbase.com/) adalah salah satu pilihan populer.
- [rsync](https://rsync.samba.org/) adalah utilitas untuk transfer berkas inkremental yang cepat. rsync bukan solusi backup lengkap.
- [rclone](https://rclone.org/) seperti rsync, tetapi untuk penyedia penyimpanan cloud seperti Amazon S3, Dropbox, Google Drive, rsync.net, dan sebagainya. Mendukung enkripsi sisi klien untuk folder jarak jauh.

## Latihan

1. Pertimbangkan bagaimana Anda (tidak) mem-backup data selama ini, lalu perbaiki/tingkatkan.

1. Cari tahu cara mem-backup akun email Anda

1. Pilih layanan web yang sering Anda pakai (Spotify, Google Music, dan sebagainya) dan cari tahu pilihan untuk mem-backup data Anda. Sering kali orang sudah membuat tool (seperti [youtube-dl](https://ytdl-org.github.io/youtube-dl/)) berdasarkan API yang tersedia.

1. Pikirkan situs web yang sering Anda kunjungi selama bertahun-tahun dan cari di [archive.org](https://archive.org/web/); ada berapa versinya?

1. Salah satu cara mengimplementasikan deduplikasi secara efisien adalah memakai hardlink. Symbolic link (disebut juga soft link atau symlink) adalah berkas yang menunjuk ke berkas atau folder lain, sedangkan hardlink adalah salinan persis dari pointer-nya (memakai inode yang sama dan menunjuk ke tempat yang sama di disk). Jadi, jika berkas aslinya dihapus, symlink berhenti berfungsi, sedangkan hard link tidak. Namun, hardlink hanya berfungsi untuk berkas. Coba gunakan perintah `ln` untuk membuat hard link dan bandingkan dengan symlink yang dibuat dengan `ln -s`. (Di macOS, Anda perlu memasang gnu coreutils atau paket hln).
