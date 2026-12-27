---
layout: lecture-id
title: "Q&A"
description: >
  Jawaban atas pertanyaan mahasiswa tentang topik seperti sistem operasi, shell scripting, rekomendasi tool, dan lainnya.
thumbnail: /static/assets/thumbnails/2020/lec11.png
date: 2020-01-30
ready: true
video:
  aspect: 56.25
  id: Wz50FvGG6xU
special: true
lang: id
permalink: /id/2020/qa/
---

Di kuliah terakhir, kami menjawab pertanyaan yang dikirim mahasiswa:

- [Ada saran untuk mempelajari topik Sistem Operasi seperti proses, virtual memory, interrupt, memory management, dan sebagainya?](#any-recommendations-on-learning-operating-systems-related-topics-like-processes-virtual-memory-interrupts-memory-management-etc)
- [Tool apa yang sebaiknya diprioritaskan untuk dipelajari lebih dulu?](#what-are-some-of-the-tools-youd-prioritize-learning-first)
- [Kapan memakai Python, skrip Bash, atau bahasa lain?](#when-do-i-use-python-versus-a-bash-scripts-versus-some-other-language)
- [Apa perbedaan antara `source script.sh` dan `./script.sh`?](#what-is-the-difference-between-source-scriptsh-and-scriptsh)
- [Di mana berbagai paket dan tool disimpan, dan bagaimana cara merujuknya? Apa sebenarnya `/bin` atau `/lib`?](#what-are-the-places-where-various-packages-and-tools-are-stored-and-how-does-referencing-them-work-what-even-is-bin-or-lib)
- [Sebaiknya saya memakai `apt-get install` untuk python-apa-pun, atau `pip install` untuk paket itu?](#should-i-apt-get-install-a-python-whatever-or-pip-install-whatever-package)
- [Apa tool profiling yang paling mudah dan paling baik untuk meningkatkan performa kode saya?](#whats-the-easiest-and-best-profiling-tools-to-use-to-improve-performance-of-my-code)
- [Plugin browser apa yang Anda pakai?](#what-browser-plugins-do-you-use)
- [Apa tool data wrangling lain yang berguna?](#what-are-other-useful-data-wrangling-tools)
- [Apa perbedaan antara Docker dan mesin virtual?](#what-is-the-difference-between-docker-and-a-virtual-machine)
- [Apa kelebihan dan kekurangan setiap OS, dan bagaimana memilihnya (misalnya memilih distribusi Linux terbaik untuk kebutuhan kita)?](#what-are-the-advantages-and-disadvantages-of-each-os-and-how-can-we-choose-between-them-eg-choosing-the-best-linux-distribution-for-our-purposes)
- [Vim vs Emacs?](#vim-vs-emacs)
- [Ada tips atau trik untuk aplikasi Machine Learning?](#any-tips-or-tricks-for-machine-learning-applications)
- [Ada tips Vim lainnya?](#any-more-vim-tips)
- [Apa itu 2FA dan mengapa saya perlu memakainya?](#what-is-2fa-and-why-should-i-use-it)
- [Ada komentar tentang perbedaan antar-browser web?](#any-comments-on-differences-between-web-browsers)

<a id="any-recommendations-on-learning-operating-systems-related-topics-like-processes-virtual-memory-interrupts-memory-management-etc"></a>
## Ada saran untuk mempelajari topik Sistem Operasi seperti proses, virtual memory, interrupt, memory management, dan sebagainya?

Pertama, belum tentu Anda benar-benar perlu menguasai semua topik ini, karena semuanya sangat low level. Topik ini menjadi penting ketika Anda mulai menulis kode yang lebih low level, seperti mengimplementasikan atau memodifikasi kernel. Jika tidak, sebagian besar topik ini tidak relevan, kecuali proses dan sinyal yang sudah dibahas singkat di kuliah lain.

Beberapa sumber bagus untuk mempelajari topik ini:

- [Kelas 6.828 di MIT](https://pdos.csail.mit.edu/6.828/) - Kelas tingkat pascasarjana tentang Operating System Engineering. Materi kelasnya tersedia untuk umum.
- Modern Operating Systems (4th ed) - karya Andrew S. Tanenbaum, memberi gambaran umum yang bagus tentang banyak konsep yang disebut di atas.
- The Design and Implementation of the FreeBSD Operating System - Sumber yang bagus tentang OS FreeBSD (perhatikan bahwa ini bukan Linux).
- Panduan lain seperti [Writing an OS in Rust](https://os.phil-opp.com/), yaitu orang-orang mengimplementasikan kernel langkah demi langkah dalam berbagai bahasa, terutama untuk tujuan pengajaran.


<a id="what-are-some-of-the-tools-youd-prioritize-learning-first"></a>
## Tool apa yang sebaiknya diprioritaskan untuk dipelajari lebih dulu?

Beberapa topik yang layak diprioritaskan:

- Belajar lebih banyak memakai keyboard dan lebih sedikit memakai mouse. Caranya bisa lewat shortcut keyboard, mengganti antarmuka, dan sebagainya.
- Mempelajari editor Anda dengan baik. Sebagai programmer, sebagian besar waktu Anda dihabiskan untuk mengedit berkas, jadi menguasai keterampilan ini benar-benar terbayar.
- Mempelajari cara mengotomatiskan dan/atau menyederhanakan tugas berulang dalam alur kerja Anda, karena waktu yang dihemat akan sangat besar...
- Mempelajari tool version control seperti Git dan cara memakainya bersama GitHub untuk berkolaborasi di proyek software modern.

<a id="when-do-i-use-python-versus-a-bash-scripts-versus-some-other-language"></a>
## Kapan memakai Python, skrip Bash, atau bahasa lain?

Secara umum, skrip bash berguna untuk skrip sekali pakai yang pendek dan sederhana, ketika Anda hanya ingin menjalankan serangkaian perintah tertentu. bash punya sejumlah keanehan yang membuatnya sulit dipakai untuk program atau skrip yang lebih besar:

- bash mudah ditulis dengan benar untuk kasus sederhana, tetapi bisa sangat sulit ditulis dengan benar untuk semua kemungkinan input. Misalnya, spasi dalam argumen skrip sudah menyebabkan bug yang tak terhitung jumlahnya di skrip bash.
- bash kurang mendukung code reuse, jadi komponen dari program yang pernah Anda tulis bisa sulit dipakai ulang. Secara lebih umum, tidak ada konsep library software di bash.
- bash mengandalkan banyak string ajaib seperti `$?` atau `$@` untuk merujuk nilai tertentu, sedangkan bahasa lain merujuknya secara eksplisit, masing-masing seperti `exitCode` atau `sys.args`.

Karena itu, untuk skrip yang lebih besar dan/atau lebih kompleks, kami menyarankan bahasa scripting yang lebih matang seperti Python atau Ruby. Di internet ada tak terhitung library yang sudah ditulis orang untuk menyelesaikan masalah umum di bahasa-bahasa ini. Jika Anda menemukan library yang mengimplementasikan fungsi yang Anda perlukan di suatu bahasa, biasanya yang terbaik adalah memakai bahasa itu saja.

<a id="what-is-the-difference-between-source-scriptsh-and-scriptsh"></a>
## Apa perbedaan antara `source script.sh` dan `./script.sh`?

Dalam kedua kasus, `script.sh` akan dibaca dan dijalankan di sebuah sesi bash; bedanya terletak pada sesi mana yang menjalankan perintahnya. Dengan `source`, perintah dijalankan di sesi bash Anda saat ini, sehingga perubahan apa pun pada lingkungan saat ini, seperti berpindah direktori atau mendefinisikan fungsi, akan menetap di sesi itu setelah perintah `source` selesai. Saat skrip dijalankan secara terpisah seperti `./script.sh`, sesi bash saat ini memulai instance bash baru yang menjalankan perintah di `script.sh`. Jadi, jika `script.sh` berpindah direktori, instance bash yang baru akan berpindah, tetapi setelah instance itu keluar dan mengembalikan kendali ke sesi bash induk, sesi induk tetap di tempat yang sama. Demikian pula, jika `script.sh` mendefinisikan fungsi yang ingin Anda akses di terminal, Anda perlu menjalankannya dengan `source` supaya fungsi itu terdefinisi di sesi bash saat ini. Jika tidak, yang memproses definisi fungsi itu adalah proses bash yang baru, bukan shell Anda saat ini.

<a id="what-are-the-places-where-various-packages-and-tools-are-stored-and-how-does-referencing-them-work-what-even-is-bin-or-lib"></a>
## Di mana berbagai paket dan tool disimpan, dan bagaimana cara merujuknya? Apa sebenarnya `/bin` atau `/lib`?

Program yang Anda jalankan di terminal semuanya ditemukan di direktori yang tercantum di environment variable `PATH`, dan Anda bisa memakai perintah `which` (atau perintah `type`) untuk memeriksa di mana shell menemukan program tertentu. Umumnya, ada konvensi tentang tempat jenis berkas tertentu berada. Berikut beberapa yang sudah kita bicarakan; lihat [Filesystem, Hierarchy Standard](https://en.wikipedia.org/wiki/Filesystem_Hierarchy_Standard) untuk daftar yang lebih lengkap.

- `/bin` - Binary perintah yang esensial
- `/sbin` - Binary sistem yang esensial, biasanya dijalankan oleh root
- `/dev` - Berkas device, yaitu berkas khusus yang sering menjadi antarmuka ke perangkat keras
- `/etc` - Berkas konfigurasi seluruh sistem yang khusus untuk host itu
- `/home` - Direktori home untuk pengguna di sistem
- `/lib` - Library umum untuk program sistem
- `/opt` - Software aplikasi opsional
- `/sys` - Memuat informasi dan konfigurasi sistem (dibahas di [kuliah pertama](/2020/course-shell/))
- `/tmp` - Berkas sementara (juga `/var/tmp`). Biasanya dihapus di antara reboot.
- `/usr/` - Data pengguna yang hanya bisa dibaca
  + `/usr/bin` - Binary perintah yang tidak esensial
  + `/usr/sbin` - Binary sistem yang tidak esensial, biasanya dijalankan oleh root
  + `/usr/local/bin` - Binary untuk program yang dikompilasi pengguna
- `/var` - Berkas yang berubah-ubah seperti log atau cache

<a id="should-i-apt-get-install-a-python-whatever-or-pip-install-whatever-package"></a>
## Sebaiknya saya memakai `apt-get install` untuk python-apa-pun, atau `pip install` untuk paket itu?

Tidak ada jawaban universal untuk pertanyaan ini. Ini berkaitan dengan pertanyaan yang lebih umum: apakah Anda sebaiknya memakai package manager sistem atau package manager khusus bahasa untuk memasang software. Beberapa hal yang perlu dipertimbangkan:

- Paket yang umum tersedia lewat keduanya, tetapi paket yang kurang populer atau lebih baru mungkin tidak tersedia di package manager sistem. Dalam hal ini, tool khusus bahasa adalah pilihan yang lebih baik.
- Demikian pula, package manager khusus bahasa biasanya punya versi paket yang lebih mutakhir daripada package manager sistem.
- Saat memakai package manager sistem, library dipasang untuk seluruh sistem. Artinya, jika Anda memerlukan beberapa versi library untuk pengembangan, package manager sistem mungkin tidak cukup. Untuk skenario ini, sebagian besar bahasa pemrograman menyediakan semacam environment terisolasi atau virtual supaya Anda bisa memasang versi library yang berbeda tanpa konflik. Untuk Python ada virtualenv, dan untuk Ruby ada RVM.
- Tergantung sistem operasi dan arsitektur hardware-nya, beberapa paket mungkin tersedia dalam bentuk binary atau mungkin perlu dikompilasi. Misalnya, di komputer ARM seperti Raspberry Pi, package manager sistem bisa lebih baik daripada yang khusus bahasa jika yang pertama menyediakan binary dan yang kedua harus dikompilasi. Ini sangat bergantung pada pengaturan Anda.

Sebaiknya gunakan salah satu saja, jangan keduanya, karena bisa menimbulkan konflik yang sulit di-debug. Saran kami adalah memakai package manager khusus bahasa kapan pun memungkinkan, dan memakai environment terisolasi (seperti virtualenv Python) supaya environment global tidak tercemar.

<a id="whats-the-easiest-and-best-profiling-tools-to-use-to-improve-performance-of-my-code"></a>
## Apa tool profiling yang paling mudah dan paling baik untuk meningkatkan performa kode saya?

Cara termudah yang cukup berguna untuk profiling adalah [menampilkan waktu](/2020/debugging-profiling/#timing). Anda cukup menghitung secara manual waktu yang dihabiskan di antara bagian-bagian kode. Dengan mengulanginya, pada dasarnya Anda melakukan binary search pada kode dan menemukan bagian yang memakan waktu paling lama.

Untuk tool yang lebih canggih, [Callgrind](https://valgrind.org/docs/manual/cl-manual.html) milik Valgrind memungkinkan Anda menjalankan program dan mengukur lama setiap bagian serta semua call stack, yaitu fungsi mana memanggil fungsi mana. Setelah itu, Callgrind menghasilkan kode sumber program yang sudah dianotasi dengan waktu per baris. Namun, Callgrind memperlambat program sampai satu orde besaran dan tidak mendukung thread. Untuk kasus lain, tool [`perf`](https://www.brendangregg.com/perf.html) dan sampling profiler khusus bahasa bisa menghasilkan data yang berguna dengan cukup cepat. [Flamegraph](https://www.brendangregg.com/flamegraphs.html) adalah tool visualisasi yang bagus untuk output sampling profiler tersebut. Coba juga tool khusus untuk bahasa pemrograman atau tugas yang sedang Anda kerjakan. Misalnya, untuk pengembangan web, dev tools bawaan Chrome dan Firefox punya profiler yang sangat bagus.

Kadang bagian kode yang lambat disebabkan sistem menunggu event seperti pembacaan disk atau paket jaringan. Dalam kasus itu, ada baiknya memeriksa bahwa perhitungan kasar tentang kecepatan teoretis menurut kemampuan hardware tidak menyimpang dari hasil pengukuran. Ada juga tool khusus untuk menganalisis waktu tunggu di system call, termasuk tool seperti [eBPF](https://www.brendangregg.com/blog/2019-01-01/learn-ebpf-tracing.html) yang melakukan kernel tracing atas program pengguna. Khususnya, [`bpftrace`](https://github.com/iovisor/bpftrace) layak dilihat jika Anda perlu melakukan profiling low level semacam ini.


<a id="what-browser-plugins-do-you-use"></a>
## Plugin browser apa yang Anda pakai?

Beberapa favorit kami, kebanyakan terkait keamanan dan kemudahan pemakaian:

- [uBlock Origin](https://github.com/gorhill/uBlock) - Ini adalah pemblokir [berspektrum luas](https://github.com/gorhill/uBlock/wiki/Blocking-mode) yang tidak hanya menghentikan iklan, tetapi juga berbagai komunikasi pihak ketiga yang mungkin dicoba sebuah halaman, termasuk skrip inline dan jenis pemuatan sumber daya lain. Jika Anda bersedia meluangkan waktu untuk konfigurasi supaya semuanya berfungsi, gunakan [medium mode](https://github.com/gorhill/uBlock/wiki/Blocking-mode:-medium-mode) atau bahkan [hard mode](https://github.com/gorhill/uBlock/wiki/Blocking-mode:-hard-mode). Mode ini membuat beberapa situs tidak berfungsi sampai Anda cukup mengutak-atik pengaturannya, tetapi juga meningkatkan keamanan daring Anda secara signifikan. Jika tidak, [easy mode](https://github.com/gorhill/uBlock/wiki/Blocking-mode:-easy-mode) sudah merupakan default yang bagus dan memblokir sebagian besar iklan dan pelacakan. Anda juga bisa mendefinisikan aturan sendiri tentang objek situs web yang diblokir.
- [Stylus](https://github.com/openstyles/stylus/) - fork dari Stylish (jangan pakai Stylish; terbukti [mencuri riwayat penelusuran pengguna](https://www.theregister.co.uk/2018/07/05/browsers_pull_stylish_but_invasive_browser_extension/)), memungkinkan Anda memuat stylesheet CSS sendiri ke situs web. Dengan Stylus, Anda bisa dengan mudah menyesuaikan dan mengubah tampilan situs web, misalnya menghapus sidebar, mengganti warna latar, atau bahkan mengubah ukuran teks atau pilihan font. Ini sangat bagus untuk membuat situs yang sering Anda kunjungi lebih mudah dibaca. Selain itu, Stylus bisa menemukan gaya yang ditulis pengguna lain dan dipublikasikan di [userstyles.org](https://userstyles.org/). Sebagian besar situs yang umum, misalnya, punya satu atau beberapa stylesheet tema gelap.
- Full Page Screen Capture - [Bawaan Firefox](https://screenshots.firefox.com/) dan [ekstensi Chrome](https://chrome.google.com/webstore/detail/full-page-screen-capture/fdpohaocaechififmbbbbbknoalclacl?hl=en). Memungkinkan Anda mengambil screenshot seluruh situs web, sering kali jauh lebih baik daripada mencetaknya sebagai referensi.
- [Multi Account Containers](https://addons.mozilla.org/en-US/firefox/addon/multi-account-containers/) - memungkinkan Anda memisahkan cookie ke dalam "container", sehingga Anda bisa menjelajahi web dengan identitas berbeda dan/atau memastikan situs web tidak bisa saling berbagi informasi.
- Integrasi Password Manager - Sebagian besar password manager punya ekstensi browser yang membuat pengisian kredensial ke situs web tidak hanya lebih praktis, tetapi juga lebih aman. Dibandingkan sekadar menyalin dan menempel nama pengguna serta password, tool ini lebih dulu memeriksa bahwa domain situs web cocok dengan yang tercantum di entri, sehingga mencegah serangan phishing yang menyamar sebagai situs populer untuk mencuri kredensial.
- [Vimium](https://github.com/philc/vimium) - Ekstensi browser yang menyediakan navigasi dan kendali web berbasis keyboard bergaya editor Vim.

<a id="what-are-other-useful-data-wrangling-tools"></a>
## Apa tool data wrangling lain yang berguna?

Beberapa tool data wrangling yang tidak sempat kami bahas di kuliah data wrangling antara lain `jq` atau `pup`, masing-masing parser khusus untuk data JSON dan HTML. Bahasa pemrograman Perl juga bagus untuk pipeline data wrangling yang lebih lanjut. Trik lainnya adalah perintah `column -t`, yang bisa mengubah teks berpemisah whitespace (yang belum tentu rata) menjadi teks yang kolomnya rata.

Secara lebih umum, dua tool data wrangling yang kurang lazim adalah vim dan Python. Untuk beberapa transformasi yang kompleks dan mencakup banyak baris, macro vim bisa menjadi tool yang sangat berharga. Anda cukup merekam serangkaian aksi dan mengulanginya sebanyak yang diinginkan. Misalnya, di [catatan kuliah](/2020/editors/#macros) editor (dan [video](/2019/editors/) tahun lalu) ada contoh mengubah berkas berformat XML menjadi JSON hanya dengan macro vim.

Untuk data tabular, yang sering disajikan dalam CSV, library Python [pandas](https://pandas.pydata.org/) adalah tool yang sangat bagus. Bukan hanya karena memudahkan pendefinisian operasi kompleks seperti group by, join, atau filter, tetapi juga karena memudahkan pembuatan plot berbagai sifat data Anda. pandas juga mendukung ekspor ke banyak format tabel, termasuk XLS, HTML, atau LaTeX. Alternatifnya, bahasa pemrograman R (yang bisa dibilang bahasa pemrograman yang [buruk](https://arrgh.tim-smith.us/)) punya banyak fungsi untuk menghitung statistik data dan bisa sangat berguna sebagai langkah terakhir pipeline Anda. [ggplot2](https://ggplot2.tidyverse.org/) adalah library plotting yang sangat bagus di R.

<a id="what-is-the-difference-between-docker-and-a-virtual-machine"></a>
## Apa perbedaan antara Docker dan mesin virtual?

Docker didasarkan pada konsep yang lebih umum bernama container. Perbedaan utama antara container dan mesin virtual adalah mesin virtual menjalankan seluruh stack OS, termasuk kernel, meskipun kernelnya sama dengan milik mesin host. Berbeda dengan VM, container tidak menjalankan instance kernel lain, tetapi berbagi kernel dengan host. Di Linux, ini dicapai lewat mekanisme bernama LXC, yang memanfaatkan serangkaian mekanisme isolasi untuk menjalankan program yang mengira dirinya berjalan di hardware sendiri, padahal sebenarnya berbagi hardware dan kernel dengan host. Karena itu, overhead container lebih rendah daripada VM penuh. Di sisi lain, container punya isolasi yang lebih lemah dan hanya berfungsi jika host menjalankan kernel yang sama. Misalnya, jika Anda menjalankan Docker di macOS, Docker perlu menjalankan mesin virtual Linux untuk memperoleh kernel Linux, sehingga overhead-nya tetap signifikan. Terakhir, Docker adalah implementasi container tertentu yang dirancang untuk deployment software. Karena itu, Docker punya beberapa keanehan: misalnya, secara default container Docker tidak mempertahankan bentuk penyimpanan apa pun antar-reboot.

<a id="what-are-the-advantages-and-disadvantages-of-each-os-and-how-can-we-choose-between-them-eg-choosing-the-best-linux-distribution-for-our-purposes"></a>
## Apa kelebihan dan kekurangan setiap OS, dan bagaimana memilihnya (misalnya memilih distribusi Linux terbaik untuk kebutuhan kita)?

Soal distro Linux, meskipun jumlahnya sangat banyak, sebagian besar akan berperilaku hampir sama untuk sebagian besar kebutuhan. Sebagian besar fitur dan cara kerja Linux dan UNIX bisa dipelajari di distro mana pun. Perbedaan mendasar antar-distro adalah cara menangani pembaruan paket. Beberapa distro, seperti Arch Linux, memakai kebijakan rolling update, sehingga semuanya paling mutakhir tetapi sesekali mungkin ada yang rusak. Di sisi lain, distro seperti Debian, CentOS, atau rilis Ubuntu LTS jauh lebih konservatif dalam merilis pembaruan di repository-nya, sehingga biasanya lebih stabil dengan mengorbankan fitur yang lebih baru. Untuk pengalaman yang mudah dan stabil di desktop maupun server, kami menyarankan Debian atau Ubuntu.

Mac OS adalah titik tengah yang baik antara Windows dan Linux, dengan antarmuka yang rapi. Namun, Mac OS berbasis BSD, bukan Linux, sehingga beberapa bagian sistem dan perintahnya berbeda. Alternatif yang layak dilihat adalah FreeBSD. Meskipun beberapa program tidak bisa berjalan di FreeBSD, ekosistem BSD jauh lebih seragam dan dokumentasinya lebih baik daripada Linux. Kami tidak menyarankan Windows kecuali untuk mengembangkan aplikasi Windows atau jika ada fitur yang mutlak Anda perlukan, seperti dukungan driver yang baik untuk game.

Untuk sistem dual boot, menurut kami implementasi yang paling berfungsi adalah bootcamp di macOS, dan kombinasi lain bisa bermasalah dalam jangka panjang, terutama jika digabungkan dengan fitur lain seperti enkripsi disk.

<a id="vim-vs-emacs"></a>
## Vim atau Emacs?

Kami bertiga memakai vim sebagai editor utama, tetapi Emacs juga alternatif yang bagus, dan ada baiknya mencoba keduanya untuk melihat mana yang lebih cocok bagi Anda. Emacs tidak mengikuti pengeditan modal seperti vim, tetapi ini bisa diaktifkan lewat plugin Emacs seperti [Evil](https://github.com/emacs-evil/evil) atau [Doom Emacs](https://github.com/hlissner/doom-emacs). Keuntungan Emacs adalah ekstensinya bisa diimplementasikan dalam Lisp, bahasa scripting yang lebih baik daripada vimscript, bahasa scripting default Vim.

<a id="any-tips-or-tricks-for-machine-learning-applications"></a>
## Ada tips atau trik untuk aplikasi Machine Learning?

Beberapa pelajaran dari kelas ini bisa langsung diterapkan pada aplikasi ML. Seperti di banyak bidang sains, dalam ML Anda sering melakukan serangkaian eksperimen dan ingin memeriksa apa yang berhasil dan tidak. Anda bisa memakai shell tool untuk menelusuri eksperimen ini dengan mudah dan cepat, lalu menggabungkan hasilnya dengan cara yang masuk akal. Misalnya, memilih semua eksperimen dalam rentang waktu tertentu atau yang memakai dataset tertentu. Dengan mencatat semua parameter eksperimen yang relevan di berkas JSON sederhana, ini bisa menjadi sangat mudah dengan tool yang kita bahas di kelas ini. Terakhir, jika Anda tidak bekerja dengan semacam cluster tempat mengirim job GPU, cari tahu cara mengotomatiskan proses ini, karena bisa cukup menyita waktu dan juga menguras energi mental Anda.

<a id="any-more-vim-tips"></a>
## Ada tips Vim lainnya?

Beberapa tips lagi:

- Plugin - Luangkan waktu untuk menjelajahi dunia plugin. Ada banyak plugin bagus yang mengatasi beberapa kekurangan vim atau menambahkan fungsi baru yang menyatu dengan baik dengan alur kerja vim yang ada. Sumber yang bagus untuk ini adalah [VimAwesome](https://vimawesome.com/) dan dotfile programmer lain.
- Mark - Di vim, Anda bisa memasang mark dengan `m<X>` untuk suatu huruf `X`. Setelah itu, Anda bisa kembali ke mark itu dengan `'<X>`. Ini memungkinkan Anda berpindah cepat ke lokasi tertentu di dalam berkas atau bahkan antar-berkas.
- Navigasi - `Ctrl+O` dan `Ctrl+I` masing-masing membawa Anda mundur dan maju melalui lokasi yang baru saja dikunjungi.
- Undo Tree - Vim punya mekanisme yang cukup canggih untuk melacak perubahan. Berbeda dengan editor lain, vim menyimpan pohon perubahan, jadi meskipun Anda melakukan undo lalu membuat perubahan lain, Anda tetap bisa kembali ke keadaan semula dengan menelusuri undo tree. Beberapa plugin seperti [gundo.vim](https://github.com/sjl/gundo.vim) dan [undotree](https://github.com/mbbill/undotree) menampilkan pohon ini secara grafis.
- Undo berdasarkan waktu - Perintah `:earlier` dan `:later` memungkinkan Anda menelusuri berkas berdasarkan waktu, bukan satu perubahan demi satu perubahan.
- [Persistent undo](https://vim.fandom.com/wiki/Using_undo_branches#Persistent_undo) adalah fitur bawaan vim yang luar biasa tetapi nonaktif secara default. Fitur ini mempertahankan riwayat undo antar-pemanggilan vim. Dengan mengatur `undofile` dan `undodir` di `.vimrc`, vim akan menyimpan riwayat perubahan per berkas.
- Leader Key - Leader key adalah tombol khusus yang sering diserahkan kepada pengguna untuk dikonfigurasi bagi perintah sendiri. Polanya biasanya menekan dan melepas tombol ini (sering kali tombol spasi), lalu menekan tombol lain untuk menjalankan perintah tertentu. Plugin sering memakai tombol ini untuk menambahkan fungsinya sendiri; misalnya, plugin UndoTree memakai `<Leader> U` untuk membuka undo tree.
- Text Object Lanjutan - Text object seperti pencarian juga bisa dirangkai dengan perintah vim. Misalnya, `d/<pattern>` akan menghapus sampai kecocokan berikutnya dari pola itu, atau `cgn` akan mengubah kemunculan berikutnya dari string yang terakhir dicari.

<a id="what-is-2fa-and-why-should-i-use-it"></a>
## Apa itu 2FA dan mengapa saya perlu memakainya?

Two Factor Authentication (2FA) menambahkan lapisan perlindungan ekstra pada akun Anda selain password. Untuk login, Anda tidak hanya harus mengetahui password, tetapi juga harus "membuktikan" dengan suatu cara bahwa Anda punya akses ke perangkat keras tertentu. Dalam bentuk paling sederhana, ini bisa dilakukan dengan menerima SMS di ponsel, meskipun ada [masalah yang sudah diketahui](https://www.kaspersky.com/blog/2fa-practical-guide/24219/) pada 2FA lewat SMS. Alternatif lebih baik yang kami dukung adalah solusi [U2F](https://en.wikipedia.org/wiki/Universal_2nd_Factor) seperti [YubiKey](https://www.yubico.com/).

<a id="any-comments-on-differences-between-web-browsers"></a>
## Ada komentar tentang perbedaan antar-browser web?

Pada 2020, sebagian besar browser mirip dengan Chrome karena memakai engine yang sama (Blink). Artinya, Microsoft Edge yang juga berbasis Blink, dan Safari yang berbasis WebKit, engine yang mirip dengan Blink, hanyalah versi Chrome yang lebih buruk. Chrome adalah browser yang cukup bagus dari segi performa maupun kemudahan pemakaian. Jika Anda menginginkan alternatif, kami menyarankan Firefox. Firefox setara dengan Chrome dalam hampir segala hal dan unggul dari sisi privasi. Browser lain bernama [Flow](https://www.ekioh.com/flow-browser/) belum siap dipakai pengguna, tetapi mengimplementasikan rendering engine baru yang menjanjikan lebih cepat daripada yang ada sekarang.
