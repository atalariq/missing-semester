---
layout: lecture-id
title: "Introspeksi Mesin"
presenter: Jon
date: 2019-01-24
order: 4
video:
  aspect: 56.25
  id: eNYT2Oq3PF8
special: true
lang: id
permalink: /id/2019/machine-introspection/
---

Kadang komputer bermasalah, dan sangat sering Anda ingin tahu penyebabnya. Mari lihat beberapa tool yang membantu Anda melakukannya!

Namun pertama-tama, pastikan Anda bisa melakukan introspeksi. Introspeksi sistem sering mengharuskan Anda punya hak akses tertentu, seperti menjadi anggota sebuah grup (misalnya `power` untuk shutdown). Pengguna `root` punya hak akses tertinggi; pengguna ini bisa melakukan hampir apa saja. Anda bisa menjalankan perintah sebagai `root` (tetapi hati-hati!) dengan `sudo`.

## Apa yang terjadi?

Jika ada yang tidak beres, langkah pertama adalah melihat apa yang terjadi di sekitar waktu masalah itu muncul. Untuk itu, kita perlu melihat log.

Dahulu semua log disimpan di `/var/log`, dan banyak yang masih demikian. Biasanya ada satu berkas atau folder per program. Gunakan `grep` atau `less` untuk menelusurinya.

Ada juga log kernel yang bisa dilihat dengan perintah `dmesg`. Dulu log ini tersedia sebagai berkas teks biasa, tetapi sekarang Anda sering harus lewat `dmesg` untuk mengaksesnya.

Terakhir, ada "system log", yang makin sering menjadi tujuan semua pesan log Anda. Di _sebagian besar_ sistem Linux, meskipun tidak semuanya, log itu dikelola `systemd`, "system daemon" yang mengendalikan semua layanan yang berjalan di latar belakang (dan kini jauh lebih banyak lagi). Log itu bisa diakses lewat tool `journalctl` yang agak kurang praktis jika Anda adalah root atau anggota grup `admin` atau `wheel`.

Untuk `journalctl`, flag berikut khususnya perlu Anda ketahui:

 - `-u UNIT`: hanya menampilkan pesan yang terkait dengan layanan systemd tertentu
 - `--full`: tidak memotong baris panjang (fitur paling konyol)
 - `-b`: hanya menampilkan pesan dari boot terakhir (lihat juga `-b -2`)
 - `-n100`: hanya menampilkan 100 entri terakhir

## Apa yang sedang terjadi?

Jika memang _ada_ yang tidak beres, atau Anda hanya ingin tahu apa yang sedang terjadi di sistem, ada sejumlah tool untuk memeriksa sistem yang sedang berjalan:

Pertama, ada `top` dan versi yang lebih baik, `htop`, yang menampilkan berbagai statistik proses yang sedang berjalan di sistem: pemakaian CPU, pemakaian memori, pohon proses, dan sebagainya. Ada banyak shortcut, tetapi `t` sangat berguna untuk mengaktifkan tampilan pohon. Anda juga bisa melihat pohon proses dengan `pstree` (+ `-p` untuk menyertakan PID). Jika ingin tahu apa yang sedang dilakukan program-program itu, Anda sering perlu mengikuti berkas log-nya. `journalctl -f`, `dmesg -w`, dan `tail -f` adalah sahabat Anda di sini.

Kadang Anda ingin tahu lebih banyak tentang resource yang dipakai sistem secara keseluruhan. [`dool`](https://github.com/scottchiefbaker/dool) sangat bagus untuk itu. Tool ini memberi metrik resource secara real-time untuk banyak subsistem seperti I/O, jaringan, pemakaian CPU, context switch, dan semacamnya. Mulailah dari `man dool`.

Jika ruang disk hampir habis, ada dua utilitas utama yang perlu Anda ketahui: `df` dan `du`. Yang pertama menampilkan status semua partisi di sistem (coba dengan `-h`), sedangkan yang kedua mengukur ukuran semua folder yang Anda berikan, termasuk isinya (lihat juga `-h` dan `-s`).

Untuk mengetahui koneksi jaringan yang terbuka, gunakan `ss`. `ss -t` menampilkan semua koneksi TCP yang terbuka. `ss -tl` menampilkan semua port yang listening (yaitu port server) di sistem Anda. `-p` juga menyertakan proses yang memakai koneksi itu, dan `-n` memberi nomor port mentahnya.


## Konfigurasi sistem

Ada _banyak_ cara mengonfigurasi sistem, tetapi kita akan membahas dua yang sangat umum: jaringan dan layanan. Sebagian besar aplikasi di sistem Anda menjelaskan cara mengonfigurasinya di manpage, dan biasanya caranya adalah mengedit berkas di `/etc`, direktori konfigurasi sistem.

Untuk mengonfigurasi jaringan, gunakan perintah `ip`. Bentuk argumennya agak aneh, tetapi `ip help command` akan sangat membantu. `ip addr` menampilkan informasi tentang antarmuka jaringan dan konfigurasinya (alamat IP dan semacamnya), dan `ip route` menampilkan bagaimana lalu lintas jaringan dirutekan ke host yang berbeda. Masalah jaringan sering bisa diselesaikan hanya dengan tool `ip`. Ada juga `iw` untuk mengelola antarmuka jaringan nirkabel. `ping` adalah tool praktis untuk memeriksa seberapa parah kerusakannya. Coba ping sebuah hostname (google.com), alamat IP eksternal (1.1.1.1), dan alamat IP internal (192.168.1.1 atau default gw). Anda mungkin juga ingin mengutak-atik `/etc/resolv.conf` untuk memeriksa pengaturan DNS (cara hostname di-resolve menjadi alamat IP).

Untuk mengonfigurasi layanan, suka atau tidak, sekarang Anda hampir pasti harus berinteraksi dengan `systemd`. Sebagian besar layanan di sistem Anda punya berkas layanan systemd yang mendefinisikan sebuah _unit_ systemd. Berkas ini menentukan perintah yang dijalankan saat layanan dimulai, cara menghentikannya, tempat mencatat log, dan sebagainya. Biasanya berkas ini tidak terlalu sulit dibaca, dan sebagian besar ada di `/usr/lib/systemd/system/`. Anda juga bisa mendefinisikan unit sendiri di `/etc/systemd/system`.

Setelah tahu layanan systemd yang dimaksud, gunakan perintah `systemctl` untuk berinteraksi dengannya. `systemctl enable UNIT` membuat layanan berjalan saat boot (`disable` membatalkannya), sedangkan `start`, `stop`, dan `restart` bekerja sesuai namanya. Jika ada yang tidak beres, systemd akan memberi tahu, dan Anda bisa memakai `journalctl -u UNIT` untuk melihat log aplikasinya. Anda juga bisa memakai `systemctl status` untuk melihat keadaan semua layanan sistem. Jika boot terasa lambat, penyebabnya mungkin beberapa layanan yang lambat, dan Anda bisa memakai `systemd-analyze` (coba dengan `blame`) untuk mengetahui yang mana.
