---
layout: page
title: "Mengapa kami mengajar kelas ini"
lang: id
permalink: /id/about/
---

Dalam pendidikan Ilmu Komputer pada umumnya, kemungkinan besar Anda mengambil banyak kelas tentang topik lanjutan dalam CS, dari Sistem Operasi, Bahasa Pemrograman, hingga Machine Learning. Namun, di banyak institusi ada satu topik esensial yang jarang dibahas dan dibiarkan dipelajari sendiri oleh mahasiswa: literasi ekosistem komputasi.

Selama bertahun-tahun, kami ikut mengajar beberapa kelas di MIT dan berulang kali melihat bahwa pengetahuan banyak mahasiswa tentang tool yang tersedia bagi mereka masih terbatas. Komputer dibuat untuk mengotomatiskan pekerjaan manual, tetapi mahasiswa sering mengerjakan tugas berulang dengan tangan atau tidak memanfaatkan sepenuhnya tool ampuh seperti version control dan text editor. Paling ringan, akibatnya adalah pekerjaan yang tidak efisien dan waktu terbuang; paling parah, data hilang atau tugas tertentu tidak bisa diselesaikan.

Topik ini tidak diajarkan dalam kurikulum universitas: mahasiswa tidak pernah ditunjukkan cara memakai tool ini, atau setidaknya cara memakainya secara efisien, sehingga membuang waktu dan tenaga untuk tugas yang _seharusnya_ sederhana. Kurikulum CS standar melewatkan topik penting tentang ekosistem komputasi yang bisa sangat mempermudah hidup mahasiswa.

# Semester yang hilang dari pendidikan CS Anda

Untuk ikut mengatasinya, kami membuat kelas yang mencakup semua topik yang menurut kami krusial untuk menjadi ilmuwan komputer dan programmer yang efektif. Kelas ini pragmatis dan praktis, serta memperkenalkan secara langsung berbagai tool dan teknik yang bisa segera Anda terapkan dalam beragam situasi. Edisi terbarunya, dengan materi yang banyak direvisi, diadakan selama "Independent Activities Period" MIT pada Januari 2026 — semester satu bulan yang berisi kelas-kelas pendek yang dikelola mahasiswa. Kuliahnya sendiri hanya tersedia bagi komunitas MIT, tetapi semua materi beserta rekaman videonya akan kami sediakan untuk umum.

Jika kelas ini terdengar cocok untuk Anda, berikut beberapa contoh konkret materi yang akan diajarkan:

## Command shell

Cara mengotomatiskan tugas umum dan berulang dengan alias, skrip, dan build system. Tidak ada lagi salin-tempel perintah dari dokumen teks. Tidak ada lagi "jalankan 15 perintah ini satu per satu". Tidak ada lagi "Anda lupa menjalankan ini" atau "Anda lupa memberikan argumen ini".

Misalnya, mencari dengan cepat di riwayat perintah bisa sangat menghemat waktu. Contoh di bawah menunjukkan beberapa trik menelusuri riwayat shell untuk perintah `convert`.

<video autoplay="autoplay" loop="loop" controls muted playsinline  oncontextmenu="return false;"  preload="auto"  class="demo">
  <source src="/static/media/demos/history.mp4" type="video/mp4">
</video>

## Version control

Cara memakai version control dengan _benar_ dan memanfaatkannya untuk menyelamatkan Anda dari bencana, berkolaborasi dengan orang lain, serta menemukan dan mengisolasi perubahan bermasalah dengan cepat. Tidak ada lagi `rm -rf; git clone`. Tidak ada lagi merge conflict (yah, setidaknya jadi lebih jarang). Tidak ada lagi blok kode besar yang dijadikan komentar. Tidak ada lagi pusing mencari penyebab kode Anda rusak. Tidak ada lagi "waduh, kode yang tadi jalan terhapus?!". Kami bahkan akan mengajarkan cara berkontribusi ke proyek orang lain dengan pull request!

Pada contoh di bawah, kami memakai `git bisect` untuk menemukan commit yang merusak sebuah unit test, lalu memperbaikinya dengan `git revert`. <video autoplay="autoplay" loop="loop" controls muted playsinline  oncontextmenu="return false;"  preload="auto"  class="demo"> <source src="/static/media/demos/git.mp4" type="video/mp4"> </video>

## Pengeditan Teks

Cara mengedit berkas secara efisien dari command-line, baik lokal maupun jarak jauh, dan memanfaatkan fitur editor tingkat lanjut. Tidak ada lagi menyalin berkas bolak-balik. Tidak ada lagi pengeditan berkas yang berulang-ulang.

Macro adalah salah satu fitur terbaik Vim. Pada contoh di bawah, kami dengan cepat mengonversi tabel html ke format csv memakai macro vim bersarang. <video autoplay="autoplay" loop="loop" controls muted playsinline  oncontextmenu="return false;"  preload="auto"  class="demo"> <source src="/static/media/demos/vim.mp4" type="video/mp4"> </video>

## Mesin Jarak Jauh

Cara tetap waras saat bekerja dengan mesin jarak jauh memakai SSH key dan terminal multiplexing. Tidak ada lagi banyak terminal terbuka hanya untuk menjalankan dua perintah sekaligus. Tidak ada lagi mengetik password setiap kali terhubung. Tidak ada lagi kehilangan segalanya hanya karena Internet terputus atau laptop harus di-reboot.

Pada contoh di bawah, kami memakai `tmux` supaya sesi di server jarak jauh tetap hidup dan `mosh` untuk mendukung perpindahan jaringan serta koneksi yang terputus.

<video autoplay="autoplay" loop="loop" controls muted playsinline  oncontextmenu="return false;"  preload="auto"  class="demo">
  <source src="/static/media/demos/ssh.mp4" type="video/mp4">
</video>

## Menemukan berkas

Cara menemukan berkas yang Anda cari dengan cepat. Tidak ada lagi mengklik berkas satu per satu di proyek sampai menemukan yang memuat kode yang Anda inginkan.

Pada contoh di bawah, kami dengan cepat mencari berkas dengan `fd` dan potongan kode dengan `rg`. Kami juga dengan cepat menjalankan `cd` dan `vim` pada berkas/folder yang baru atau sering dipakai lewat `fasd`.

<video autoplay="autoplay" loop="loop" controls muted playsinline  oncontextmenu="return false;"  preload="auto"  class="demo">
  <source src="/static/media/demos/find.mp4" type="video/mp4">
</video>

## Data wrangling

Cara cepat dan mudah untuk mengubah, melihat, mem-parse, membuat plot, dan melakukan perhitungan atas data dan berkas langsung dari command-line. Tidak ada lagi salin-tempel dari berkas log. Tidak ada lagi menghitung statistik data secara manual. Tidak ada lagi membuat plot di spreadsheet.

## Kualitas kode dan continuous integration

Cara memakai tool autoformatting, linting, testing, dan code coverage untuk meningkatkan kualitas kode. Tidak ada lagi kode jelek. Tidak ada lagi regresi. Tidak ada lagi kode yang berjalan di komputer Anda tetapi crash di komputer semua orang lain.

## Di Luar Kode

Cara menulis dokumentasi yang bagus, berkomunikasi dengan jelas dengan maintainer open-source, mengirim issue yang bisa ditindaklanjuti, dan menyumbangkan pull request yang di-merge. Tidak ada lagi pengguna yang bingung dan tidak bisa mulai memakai software Anda. Tidak ada lagi maintainer yang mendiamkan Anda.

# Kesimpulan

Semua ini, dan lebih banyak lagi, akan dibahas dalam 9 kuliah. Setiap kuliah dilengkapi latihan supaya Anda bisa lebih mengenal tool-nya secara mandiri. Jika tidak sabar menunggu Januari 2026, Anda juga bisa melihat kuliah dari [edisi sebelumnya](/2020/), yang membahas banyak topik yang sama.

Sampai jumpa di bulan Januari, baik secara virtual maupun langsung!

Happy hacking,<br>
[Anish](https://anish.io/), [Jon](https://thesquareplanet.com/), dan [Jose](https://josejg.com/)
