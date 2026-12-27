---
layout: lecture-id
title: "Metaprogramming"
description: >
  Pelajari build system, pengelolaan dependensi, testing, dan continuous integration.
thumbnail: /static/assets/thumbnails/2020/lec8.png
details: build systems, dependency management, testing, CI
date: 2020-01-27
ready: true
video:
  aspect: 56.25
  id: _Ms1Z4xfqv4
lang: id
permalink: /id/2020/metaprogramming/
---

Apa yang kami maksud dengan "metaprogramming"? Itu istilah payung terbaik yang bisa kami temukan untuk sekumpulan hal yang lebih berkaitan dengan _proses_ daripada menulis kode atau bekerja lebih efisien. Di kuliah ini, kita akan melihat sistem untuk mem-build dan menguji kode serta mengelola dependensi. Dalam keseharian sebagai mahasiswa, hal-hal ini mungkin terasa kurang penting, tetapi begitu Anda berinteraksi dengan code base yang lebih besar lewat magang atau memasuki "dunia nyata", Anda akan melihatnya di mana-mana. Perlu dicatat bahwa "metaprogramming" juga bisa berarti "[program yang beroperasi atas program](https://en.wikipedia.org/wiki/Metaprogramming)", tetapi bukan itu tepatnya definisi yang kami pakai di kuliah ini.

# Build systems

Jika Anda menulis paper dalam LaTeX, perintah apa yang perlu dijalankan untuk menghasilkan paper itu? Bagaimana dengan perintah untuk menjalankan benchmark, membuat plot-nya, lalu memasukkan plot itu ke paper? Atau untuk mengompilasi kode yang disediakan di kelas yang Anda ikuti lalu menjalankan test-nya?

Sebagian besar proyek, baik yang memuat kode maupun tidak, punya "proses build", yaitu serangkaian operasi untuk mengubah input menjadi output. Proses itu sering punya banyak langkah dan banyak cabang. Jalankan ini untuk membuat plot ini, itu untuk menghasilkan hasil itu, dan hal lain lagi untuk menghasilkan paper akhirnya. Seperti banyak hal lain yang sudah kita lihat di kelas ini, Anda bukan orang pertama yang menghadapi kerepotan ini, dan untungnya ada banyak tool yang bisa membantu!

Tool ini biasanya disebut "build system", dan ada _banyak sekali_. Pilihannya bergantung pada tugas yang dihadapi, bahasa yang Anda sukai, dan ukuran proyek. Namun, pada intinya semuanya sangat mirip. Anda mendefinisikan sejumlah _dependency_, sejumlah _target_, dan _rule_ untuk beralih dari yang satu ke yang lain. Anda memberi tahu build system target yang diinginkan, dan tugasnya adalah menemukan semua dependency transitif target itu, lalu menerapkan rule untuk menghasilkan target-target antara sampai target akhirnya jadi. Idealnya, build system melakukan ini tanpa menjalankan rule yang tidak perlu untuk target yang dependency-nya tidak berubah dan hasilnya sudah tersedia dari build sebelumnya.

`make` adalah salah satu build system yang paling umum, dan biasanya sudah terpasang di hampir semua komputer berbasis UNIX. Tool ini punya kekurangan, tetapi berfungsi cukup baik untuk proyek sederhana sampai menengah. Saat Anda menjalankan `make`, berkas bernama `Makefile` di direktori saat ini akan dibaca. Semua target, dependency-nya, dan rule didefinisikan di berkas itu. Mari lihat contohnya:

```make
paper.pdf: paper.tex plot-data.png
	pdflatex paper.tex

plot-%.png: %.dat plot.py
	./plot.py -i $*.dat -o $@
```

Setiap directive di berkas ini adalah rule tentang cara menghasilkan sisi kiri dengan memakai sisi kanan. Dengan kata lain, yang disebut di sisi kanan adalah dependency, dan sisi kiri adalah target. Blok yang diindentasi adalah urutan program untuk menghasilkan target dari dependency itu. Di `make`, directive pertama juga menentukan tujuan default. Jika Anda menjalankan `make` tanpa argumen, target inilah yang akan di-build. Anda juga bisa menjalankan sesuatu seperti `make plot-data.png`, dan target itulah yang akan di-build.

Tanda `%` di sebuah rule adalah "pola" dan cocok dengan string yang sama di kiri dan kanan. Misalnya, jika target `plot-foo.png` diminta, `make` akan mencari dependency `foo.dat` dan `plot.py`. Sekarang mari lihat apa yang terjadi jika kita menjalankan `make` dengan direktori sumber kosong.

```console
$ make
make: *** No rule to make target 'paper.tex', needed by 'paper.pdf'.  Stop.
```

`make` dengan baik hati memberi tahu bahwa untuk mem-build `paper.pdf` diperlukan `paper.tex`, dan tidak ada rule yang menjelaskan cara membuat berkas itu. Mari coba membuatnya!

```console
$ touch paper.tex
$ make
make: *** No rule to make target 'plot-data.png', needed by 'paper.pdf'.  Stop.
```

Hmm, menarik. Rule untuk membuat `plot-data.png` _memang ada_, tetapi berupa pattern rule. Karena berkas sumbernya tidak ada (`data.dat`), `make` hanya menyatakan bahwa berkas itu tidak bisa dibuat. Mari coba buat semua berkasnya:

```console
$ cat paper.tex
\documentclass{article}
\usepackage{graphicx}
\begin{document}
\includegraphics[scale=0.65]{plot-data.png}
\end{document}
$ cat plot.py
#!/usr/bin/env python
import matplotlib
import matplotlib.pyplot as plt
import numpy as np
import argparse

parser = argparse.ArgumentParser()
parser.add_argument('-i', type=argparse.FileType('r'))
parser.add_argument('-o')
args = parser.parse_args()

data = np.loadtxt(args.i)
plt.plot(data[:, 0], data[:, 1])
plt.savefig(args.o)
$ cat data.dat
1 1
2 2
3 3
4 4
5 8
```

Sekarang, apa yang terjadi jika kita menjalankan `make`?

```console
$ make
./plot.py -i data.dat -o plot-data.png
pdflatex paper.tex
... lots of output ...
```

Dan lihat, kita dibuatkan sebuah PDF! Bagaimana jika kita menjalankan `make` lagi?

```console
$ make
make: 'paper.pdf' is up to date.
```

Tidak ada yang dilakukannya! Mengapa? Karena memang tidak perlu. Tool ini memeriksa bahwa semua target yang sudah di-build masih mutakhir terhadap dependency yang didaftarkan. Kita bisa mengujinya dengan mengubah `paper.tex` lalu menjalankan `make` lagi:

```console
$ vim paper.tex
$ make
pdflatex paper.tex
...
```

Perhatikan bahwa `make` _tidak_ menjalankan ulang `plot.py` karena tidak perlu; tidak ada dependency `plot-data.png` yang berubah!

# Dependency management

Di tingkat yang lebih makro, proyek software Anda kemungkinan punya dependensi yang juga berupa proyek. Anda mungkin bergantung pada program yang terpasang (seperti `python`), paket sistem (seperti `openssl`), atau library di bahasa pemrograman Anda (seperti `matplotlib`). Saat ini, sebagian besar dependensi tersedia lewat _repository_ yang menampung banyak dependensi di satu tempat dan menyediakan mekanisme praktis untuk memasangnya. Contohnya antara lain repository paket Ubuntu untuk paket sistem Ubuntu, yang diakses lewat tool `apt`, RubyGems untuk library Ruby, PyPI untuk library Python, atau Arch User Repository untuk paket kontribusi pengguna Arch Linux.

Karena mekanisme persisnya sangat berbeda antar-repository dan antar-tool, kita tidak akan membahas detail salah satunya di kuliah ini. Yang _akan_ kita bahas adalah beberapa istilah umum yang dipakai semuanya. Yang pertama adalah _versioning_. Sebagian besar proyek yang menjadi dependensi proyek lain menerbitkan _nomor versi_ di setiap rilis, biasanya seperti 8.1.3 atau 64.1.20192004. Nomor ini sering, tetapi tidak selalu, berupa angka. Nomor versi punya banyak kegunaan, dan salah satu yang terpenting adalah memastikan software tetap berfungsi. Bayangkan, misalnya, saya merilis versi baru library saya dan mengganti nama sebuah fungsi. Jika seseorang mencoba mem-build software yang bergantung pada library saya setelah pembaruan itu, build-nya mungkin gagal karena memanggil fungsi yang sudah tidak ada! Versioning berusaha menyelesaikan masalah ini dengan memungkinkan sebuah proyek menyatakan bahwa ia bergantung pada versi, atau rentang versi, tertentu dari proyek lain. Dengan begitu, meskipun library-nya berubah, software yang bergantung padanya tetap bisa di-build dengan versi library yang lebih lama.

Namun, itu juga belum ideal! Bagaimana jika saya menerbitkan pembaruan keamanan yang _tidak_ mengubah antarmuka publik library saya ("API"-nya), dan yang seharusnya segera dipakai oleh semua proyek yang bergantung pada versi lama? Di sinilah kelompok-kelompok angka dalam nomor versi berperan. Makna persisnya berbeda antar-proyek, tetapi salah satu standar yang relatif umum adalah [_semantic versioning_](https://semver.org/). Dengan semantic versioning, setiap nomor versi berbentuk: major.minor.patch. Aturannya:

 - Jika rilis baru tidak mengubah API, naikkan versi patch.
 - Jika Anda _menambah_ API dengan cara yang kompatibel mundur, naikkan versi minor.
 - Jika Anda mengubah API dengan cara yang tidak kompatibel mundur, naikkan versi major.

Ini saja sudah memberi beberapa keuntungan besar. Sekarang, jika proyek saya bergantung pada proyek Anda, _seharusnya_ aman memakai rilis terbaru dengan versi major yang sama dengan yang saya pakai saat mengembangkannya, selama versi minor-nya setidaknya sama dengan waktu itu. Dengan kata lain, jika saya bergantung pada library Anda versi `1.3.7`, _seharusnya_ tidak masalah mem-build dengan `1.3.8`, `1.6.1`, atau bahkan `1.3.0`. Versi `2.2.4` mungkin tidak cocok, karena versi major-nya naik. Contoh semantic versioning bisa kita lihat pada nomor versi Python. Banyak dari Anda mungkin tahu bahwa kode Python 2 dan Python 3 tidak mudah dicampur, dan itulah sebabnya versi _major_-nya dinaikkan. Demikian pula, kode yang ditulis untuk Python 3.5 mungkin berjalan baik di Python 3.7, tetapi mungkin tidak di 3.4.

Saat bekerja dengan sistem pengelolaan dependensi, Anda mungkin juga menjumpai konsep _lock file_. Lock file adalah berkas yang mencantumkan versi persis setiap dependensi yang Anda pakai _saat ini_. Biasanya, Anda perlu menjalankan program pembaruan secara eksplisit untuk beralih ke versi dependensi yang lebih baru. Alasannya banyak, misalnya menghindari kompilasi ulang yang tidak perlu, memperoleh build yang reproducible, atau tidak otomatis memperbarui ke versi terbaru (yang mungkin rusak). Bentuk ekstrem penguncian dependensi seperti ini adalah _vendoring_, yaitu menyalin semua kode dependensi ke proyek Anda sendiri. Cara ini memberi Anda kendali penuh atas setiap perubahannya dan memungkinkan Anda menambahkan perubahan sendiri, tetapi juga berarti Anda harus mengambil pembaruan dari maintainer upstream secara eksplisit dari waktu ke waktu.

# Continuous integration systems

Ketika mengerjakan proyek yang makin besar, Anda akan mendapati bahwa sering ada tugas tambahan setiap kali Anda membuat perubahan. Anda mungkin harus mengunggah versi baru dokumentasi, mengunggah versi terkompilasi ke suatu tempat, merilis kode ke pypi, menjalankan test suite, dan berbagai hal lain. Mungkin setiap kali seseorang mengirim pull request di GitHub, Anda ingin gaya kodenya diperiksa dan beberapa benchmark dijalankan? Ketika kebutuhan seperti ini muncul, saatnya melihat continuous integration.

Continuous integration, atau CI, adalah istilah payung untuk "hal-hal yang berjalan setiap kali kode Anda berubah", dan ada banyak perusahaan yang menyediakan berbagai jenis CI, sering kali gratis untuk proyek open-source. Beberapa yang besar adalah Travis CI, Azure Pipelines, dan GitHub Actions. Semuanya bekerja kurang lebih dengan cara yang sama: Anda menambahkan berkas ke repository yang menjelaskan apa yang harus terjadi ketika berbagai hal terjadi pada repository itu. Yang paling umum adalah aturan seperti "ketika seseorang melakukan push, jalankan test suite". Ketika event itu terjadi, penyedia CI menyiapkan satu (atau lebih) mesin virtual, menjalankan perintah di "resep" Anda, lalu biasanya mencatat hasilnya di suatu tempat. Anda bisa mengaturnya supaya mendapat notifikasi jika test suite tidak lagi lulus, atau supaya muncul badge kecil di repository selama test-nya lulus.

Sebagai contoh sistem CI, situs web kelas ini disiapkan dengan GitHub Pages. Pages adalah aksi CI yang menjalankan software blog Jekyll pada setiap push ke `master` dan menyajikan situs hasil build di domain GitHub tertentu. Memperbarui situs web pun menjadi sangat mudah bagi kami! Kami cukup membuat perubahan secara lokal, melakukan commit dengan git, lalu push. CI mengurus sisanya.

## Sekilas tentang testing

Sebagian besar proyek software besar punya "test suite". Anda mungkin sudah mengenal konsep umum testing, tetapi kami ingin menyebutkan sekilas beberapa pendekatan dan istilah testing yang mungkin Anda temui dalam praktik:

 - Test suite: istilah kolektif untuk semua test
 - Unit test: "mikro-test" yang menguji satu fitur tertentu secara terisolasi
 - Integration test: "makro-test" yang menjalankan bagian sistem yang lebih besar untuk memeriksa bahwa berbagai fitur atau komponen berfungsi _bersama-sama_.
 - Regression test: test yang menerapkan pola tertentu yang _sebelumnya_ menyebabkan bug, untuk memastikan bug itu tidak muncul lagi.
 - Mocking: mengganti fungsi, module, atau tipe dengan implementasi palsu supaya tidak menguji fungsi yang tidak terkait. Misalnya, Anda bisa "me-mock jaringan" atau "me-mock disk".

# Latihan

 1. Sebagian besar makefile menyediakan target bernama `clean`. Tujuannya bukan membuat berkas bernama `clean`, melainkan membersihkan berkas apa pun yang bisa di-build ulang oleh make. Anggap saja sebagai cara untuk "membatalkan" semua langkah build. Implementasikan target `clean` untuk `Makefile` `paper.pdf` di atas. Target itu perlu Anda jadikan [phony](https://www.gnu.org/software/make/manual/html_node/Phony-Targets.html). Subperintah [`git
    ls-files`](https://git-scm.com/docs/git-ls-files) mungkin berguna. Beberapa target make lain yang sangat umum tercantum [di sini](https://www.gnu.org/software/make/manual/html_node/Standard-Targets.html#Standard-Targets).
 2. Lihat berbagai cara menentukan persyaratan versi untuk dependensi di [build system Rust](https://doc.rust-lang.org/cargo/reference/specifying-dependencies.html). Sebagian besar repository paket mendukung sintaks serupa. Untuk masing-masing (caret, tilde, wildcard, perbandingan, dan multiple), coba temukan contoh kasus ketika jenis persyaratan itu masuk akal.
 3. Git sendiri bisa berperan sebagai sistem CI sederhana. Di `.git/hooks` di dalam repository git mana pun, Anda akan menemukan berkas (yang saat ini tidak aktif) yang dijalankan sebagai skrip ketika aksi tertentu terjadi. Tulis hook [`pre-commit`](https://git-scm.com/docs/githooks#_pre_commit) yang menjalankan `make paper.pdf` dan menolak commit jika perintah `make` gagal. Ini seharusnya mencegah commit mana pun memuat versi paper yang tidak bisa di-build.
 4. Siapkan halaman sederhana yang terpublikasi otomatis dengan [GitHub Pages](https://pages.github.com/). Tambahkan [GitHub Action](https://github.com/features/actions) ke repository untuk menjalankan `shellcheck` pada semua berkas shell di repository itu (ini [salah satu caranya](https://github.com/marketplace/actions/shellcheck)). Periksa bahwa semuanya berfungsi!
 5. [Buat sendiri](https://help.github.com/en/actions/automating-your-workflow-with-github-actions/building-actions) GitHub action untuk menjalankan [`proselint`](https://github.com/amperser/proselint) atau [`write-good`](https://github.com/btford/write-good) pada semua berkas `.md` di repository. Aktifkan di repository Anda, lalu periksa bahwa action itu berfungsi dengan membuat pull request yang memuat salah ketik.
