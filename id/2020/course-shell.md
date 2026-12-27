---
layout: lecture-id
title: "Gambaran Kursus + Shell"
description: >
  Pelajari alasan adanya kelas ini dan mulai memakai shell.
thumbnail: /static/assets/thumbnails/2020/lec1.png
date: 2020-01-13
ready: true
video:
  aspect: 56.25
  id: Z56Jmr9Z34Q
lang: id
permalink: /id/2020/course-shell/
---

# Motivasi

Sebagai ilmuwan komputer, kita tahu bahwa komputer sangat membantu untuk tugas yang berulang. Namun, kita terlalu sering lupa bahwa hal ini juga berlaku untuk cara kita _memakai_ komputer, bukan hanya untuk komputasi yang ingin dijalankan program kita. Ada begitu banyak tool yang tersedia dan bisa membuat kita lebih produktif serta mampu menyelesaikan masalah yang lebih kompleks saat mengerjakan apa pun yang berkaitan dengan komputer. Namun, banyak dari kita hanya memakai sebagian kecil tool itu; kita hanya hafal cukup "mantra" untuk bertahan, lalu asal menyalin perintah dari internet saat buntu.

Kelas ini adalah upaya untuk mengatasinya.

Kami ingin mengajarkan cara memaksimalkan tool yang sudah Anda kenal, menunjukkan tool baru untuk ditambahkan ke perbekalan Anda, dan semoga menumbuhkan semangat untuk menjelajahi (dan mungkin membuat) lebih banyak tool sendiri. Kami percaya inilah semester yang hilang dari sebagian besar kurikulum Ilmu Komputer.

# Struktur kelas

Kelas ini terdiri dari 11 kuliah berdurasi 1 jam, masing-masing berpusat pada [topik tertentu](/2020/). Kuliah-kuliahnya sebagian besar berdiri sendiri, meskipun seiring berjalannya semester kami akan menganggap Anda sudah memahami isi kuliah sebelumnya. Catatan kuliah tersedia daring, tetapi banyak materi yang dibahas di kelas (misalnya dalam bentuk demo) mungkin tidak ada di catatan. Kami akan merekam kuliah dan mengunggah rekamannya.

Kami berusaha membahas banyak hal hanya dalam 11 kuliah berdurasi 1 jam, jadi kuliahnya cukup padat. Supaya Anda punya waktu untuk mendalami materi dengan tempo sendiri, setiap kuliah disertai serangkaian latihan yang memandu Anda melalui poin-poin utamanya. Setelah setiap kuliah, kami mengadakan jam konsultasi dan akan hadir untuk membantu menjawab pertanyaan Anda. Jika mengikuti kelas secara daring, Anda bisa mengirim pertanyaan ke [missing-semester@mit.edu](mailto:missing-semester@mit.edu).

Karena waktunya terbatas, kami tidak akan bisa membahas semua tool sedetail kelas yang lengkap. Jika memungkinkan, kami akan menunjukkan sumber untuk mendalami suatu tool atau topik, tetapi jika ada yang sangat menarik minat Anda, jangan ragu menghubungi kami dan meminta saran!

# Topik 1: Shell

## Apa itu shell?

Komputer saat ini punya beragam antarmuka untuk menerima perintah; antarmuka pengguna grafis yang memukau, antarmuka suara, bahkan AR/VR ada di mana-mana. Semuanya bagus untuk 80% kebutuhan, tetapi sering kali secara mendasar membatasi apa yang bisa Anda lakukan — Anda tidak bisa menekan tombol yang tidak ada atau memberi perintah suara yang belum diprogram. Untuk memanfaatkan sepenuhnya tool yang disediakan komputer, kita harus kembali ke cara lama dan turun ke antarmuka teks: Shell.

Hampir semua platform yang bisa Anda temui punya shell dalam suatu bentuk, dan banyak di antaranya menyediakan beberapa shell untuk dipilih. Detailnya mungkin berbeda, tetapi pada intinya semuanya kurang lebih sama: shell memungkinkan Anda menjalankan program, memberinya input, dan memeriksa output-nya secara semiterstruktur.

Di kuliah ini, kita akan berfokus pada Bourne Again SHell, atau disingkat "bash". Ini salah satu shell yang paling banyak dipakai, dan sintaksnya mirip dengan yang akan Anda lihat di banyak shell lain. Untuk membuka _prompt_ shell (tempat mengetik perintah), Anda perlu _terminal_ terlebih dahulu. Perangkat Anda mungkin sudah dilengkapi terminal, atau Anda bisa memasangnya dengan cukup mudah.

## Memakai shell

Saat meluncurkan terminal, Anda akan melihat _prompt_ yang biasanya kira-kira seperti ini:

```console
missing:~$
```

Inilah antarmuka teks utama shell. Prompt ini memberi tahu bahwa Anda berada di mesin `missing` dan bahwa "direktori kerja saat ini", yaitu tempat Anda berada sekarang, adalah `~` (singkatan dari "home"). Tanda `$` menunjukkan bahwa Anda bukan pengguna root (dibahas nanti). Di prompt ini Anda bisa mengetik _perintah_, yang kemudian ditafsirkan oleh shell. Perintah paling dasar adalah menjalankan program:

```console
missing:~$ date
Fri 10 Jan 2020 11:49:31 AM EST
missing:~$
```

Di sini, kita menjalankan program `date`, yang (tidak mengejutkan) menampilkan tanggal dan waktu saat ini. Setelah itu, shell meminta perintah berikutnya. Kita juga bisa menjalankan perintah dengan _argumen_:

```console
missing:~$ echo hello
hello
```

Dalam contoh ini, kita meminta shell menjalankan program `echo` dengan argumen `hello`. Program `echo` hanya menampilkan argumennya. Shell mem-parse perintah dengan memecahnya berdasarkan whitespace, lalu menjalankan program yang ditunjukkan kata pertama, dan memberikan setiap kata berikutnya sebagai argumen yang bisa diakses program. Jika ingin memberikan argumen yang memuat spasi atau karakter khusus lain (misalnya direktori bernama "My Photos"), Anda bisa mengapit argumen dengan `'` atau `"` (`"My Photos"`), atau meng-escape karakter yang bersangkutan saja dengan `\` (`My\ Photos`).

Namun, bagaimana shell tahu cara menemukan program `date` atau `echo`? Shell adalah lingkungan pemrograman, sama seperti Python atau Ruby, jadi shell punya variabel, percabangan, loop, dan fungsi (dibahas di kuliah berikutnya!). Saat menjalankan perintah di shell, sebenarnya Anda menulis sedikit kode yang ditafsirkan shell. Jika shell diminta menjalankan perintah yang tidak cocok dengan salah satu kata kunci pemrogramannya, shell melihat sebuah _environment variable_ bernama `$PATH` yang memuat daftar direktori tempat mencari program:


```console
missing:~$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
missing:~$ which echo
/bin/echo
missing:~$ /bin/echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Saat kita menjalankan perintah `echo`, shell melihat bahwa program `echo` harus dijalankan, lalu mencari berkas dengan nama itu di daftar direktori yang dipisahkan `:` di `$PATH`. Jika ditemukan, berkas itu dijalankan (dengan asumsi berkasnya _executable_; dibahas nanti). Kita bisa mengetahui berkas mana yang dijalankan untuk suatu nama program dengan program `which`. Kita juga bisa sama sekali tidak memakai `$PATH` dengan memberikan _path_ ke berkas yang ingin dijalankan.

## Navigasi di shell

Path di shell adalah daftar direktori dengan pemisah: `/` di Linux dan macOS, dan `\` di Windows. Di Linux dan macOS, path `/` adalah "root" filesystem, yang menaungi semua direktori dan berkas, sedangkan di Windows ada satu root untuk setiap partisi disk (misalnya `C:\`). Di kelas ini, kami umumnya menganggap Anda memakai filesystem Linux. Path yang diawali `/` disebut path _absolut_. Path lainnya adalah path _relatif_. Path relatif bergantung pada direktori kerja saat ini, yang bisa kita lihat dengan perintah `pwd` dan ubah dengan perintah `cd`. Di dalam path, `.` merujuk ke direktori saat ini, dan `..` ke direktori induknya:

```console
missing:~$ pwd
/home/missing
missing:~$ cd /home
missing:/home$ pwd
/home
missing:/home$ cd ..
missing:/$ pwd
/
missing:/$ cd ./home
missing:/home$ pwd
/home
missing:/home$ cd missing
missing:~$ pwd
/home/missing
missing:~$ ../../bin/echo hello
hello
```

Perhatikan bahwa prompt shell terus memberi tahu kita direktori kerja saat ini. Anda bisa mengonfigurasi prompt supaya menampilkan berbagai informasi berguna, yang akan kita bahas di kuliah selanjutnya.

Umumnya, saat kita menjalankan program, program itu bekerja di direktori saat ini kecuali kita menentukan lain. Misalnya, program biasanya mencari berkas di sana dan, jika perlu, membuat berkas baru di sana.

Untuk melihat isi suatu direktori, kita memakai perintah `ls`:

```console
missing:~$ ls
missing:~$ cd ..
missing:/home$ ls
missing
missing:/home$ cd ..
missing:/$ ls
bin
boot
dev
etc
home
...
```

Kecuali ada direktori yang diberikan sebagai argumen pertama, `ls` menampilkan isi direktori saat ini. Sebagian besar perintah menerima flag dan opsi (flag dengan nilai) yang diawali `-` untuk mengubah perilakunya. Biasanya, menjalankan program dengan flag `-h` atau `--help` akan menampilkan teks bantuan yang menjelaskan flag dan opsi yang tersedia. Misalnya, `ls --help` memberi tahu kita:

```
  -l                         use a long listing format
```

```console
missing:~$ ls -l /home
drwxr-xr-x 1 missing  users  4096 Jun 15  2019 missing
```

Ini memberi kita jauh lebih banyak informasi tentang setiap berkas atau direktori yang ada. Pertama, `d` di awal baris menunjukkan bahwa `missing` adalah direktori. Lalu ada tiga kelompok yang masing-masing terdiri dari tiga karakter (`rwx`). Kelompok ini berturut-turut menunjukkan permission yang dimiliki pemilik berkas (`missing`), grup pemilik (`users`), dan semua orang lain atas item itu. Tanda `-` menunjukkan bahwa pihak tersebut tidak punya permission itu. Di atas, hanya pemilik yang boleh mengubah (`w`) direktori `missing` (yaitu menambah/menghapus berkas di dalamnya). Untuk masuk ke direktori, pengguna harus punya permission "search" (diwakili oleh "execute": `x`) pada direktori itu (dan induk-induknya). Untuk melihat daftar isinya, pengguna harus punya permission baca (`r`) pada direktori itu. Untuk berkas, permission-nya sesuai dugaan Anda. Perhatikan bahwa hampir semua berkas di `/bin` punya permission `x` untuk kelompok terakhir, "semua orang lain", sehingga siapa pun bisa menjalankan program itu.

Beberapa program praktis lain yang perlu diketahui saat ini adalah `mv` (mengganti nama/memindahkan berkas), `cp` (menyalin berkas), dan `mkdir` (membuat direktori baru).

Jika ingin informasi _lebih banyak_ tentang argumen, input, output, atau cara kerja suatu program secara umum, coba program `man`. Program ini menerima nama program sebagai argumen dan menampilkan _halaman manual_-nya. Tekan `q` untuk keluar.

```console
missing:~$ man ls
```

## Menghubungkan program

Di shell, program punya dua "stream" utama: stream input dan stream output. Saat program membaca input, program membacanya dari stream input, dan saat menampilkan sesuatu, program menulisnya ke stream output. Biasanya, input dan output program sama-sama terminal Anda, yaitu keyboard sebagai input dan layar sebagai output. Namun, kita juga bisa mengalihkan stream itu!

Bentuk redirection paling sederhana adalah `< file` dan `> file`. Keduanya masing-masing mengalihkan stream input dan output program ke berkas:

```console
missing:~$ echo hello > hello.txt
missing:~$ cat hello.txt
hello
missing:~$ cat < hello.txt
hello
missing:~$ cat < hello.txt > hello2.txt
missing:~$ cat hello2.txt
hello
```

Seperti ditunjukkan contoh di atas, `cat` adalah program yang menggabungkan berkas (con`cat`enate). Jika diberi nama berkas sebagai argumen, program ini menampilkan isi setiap berkas secara berurutan ke stream output-nya. Namun, jika `cat` tidak diberi argumen, yang ditampilkan ke stream output adalah isi stream input-nya (seperti di contoh ketiga di atas).

Anda juga bisa memakai `>>` untuk menambahkan ke akhir berkas. Redirection input/output seperti ini benar-benar bersinar saat dipakai bersama _pipe_. Operator `|` memungkinkan Anda "merangkai" program sehingga output program yang satu menjadi input program yang lain:

```console
missing:~$ ls -l / | tail -n1
drwxr-xr-x 1 root  root  4096 Jun 20  2019 var
missing:~$ curl --head --silent google.com | grep --ignore-case content-length | cut --delimiter=' ' -f2
219
```

Kita akan membahas jauh lebih terperinci cara memanfaatkan pipe di kuliah tentang data wrangling.

## Tool yang serbaguna dan ampuh

Di sebagian besar sistem mirip Unix, ada satu pengguna istimewa: pengguna "root". Anda mungkin sudah melihatnya di daftar berkas di atas. Pengguna root berada di atas (hampir) semua pembatasan akses, dan bisa membuat, membaca, memperbarui, dan menghapus berkas apa pun di sistem. Namun, biasanya Anda tidak login sebagai root, karena terlalu mudah merusak sesuatu tanpa sengaja. Sebagai gantinya, Anda akan memakai perintah `sudo`. Sesuai namanya, perintah ini memungkinkan Anda melakukan ("do") sesuatu sebagai su ("as su", singkatan dari "super user" atau "root"). Error permission denied biasanya muncul karena sesuatu perlu dilakukan sebagai root. Namun, pastikan dulu bahwa Anda memang ingin melakukannya dengan cara itu!

Salah satu hal yang mengharuskan Anda menjadi root adalah menulis ke filesystem `sysfs` yang di-mount di `/sys`. `sysfs` mengekspos sejumlah parameter kernel sebagai berkas, sehingga Anda bisa mengubah konfigurasi kernel secara langsung tanpa tool khusus. **Perhatikan bahwa sysfs tidak ada di Windows atau macOS.**

Misalnya, kecerahan layar laptop Anda diekspos lewat berkas bernama `brightness` di

```
/sys/class/backlight
```

Dengan menulis sebuah nilai ke berkas itu, kita bisa mengubah kecerahan layar. Insting pertama Anda mungkin melakukan sesuatu seperti:

```console
$ sudo find -L /sys/class/backlight -maxdepth 2 -name '*brightness*'
/sys/class/backlight/thinkpad_screen/brightness
$ cd /sys/class/backlight/thinkpad_screen
$ sudo echo 3 > brightness
An error occurred while redirecting file 'brightness'
open: Permission denied
```

Error ini mungkin mengejutkan. Bukankah kita menjalankan perintahnya dengan `sudo`? Ini hal penting yang perlu diketahui tentang shell. Operasi seperti `|`, `>`, dan `<` dilakukan _oleh shell_, bukan oleh masing-masing program. `echo` dan kawan-kawannya tidak "tahu" tentang `|`. Program-program itu hanya membaca dari input dan menulis ke output, apa pun wujudnya. Dalam kasus di atas, _shell_ (yang berjalan sebagai pengguna Anda) mencoba membuka berkas brightness untuk ditulis sebelum menjadikannya output `sudo
echo`, tetapi ditolak karena shell tidak berjalan sebagai root. Dengan pengetahuan ini, kita bisa menyiasatinya:

```console
$ echo 3 | sudo tee brightness
```

Karena program `tee`-lah yang membuka berkas `/sys` untuk ditulis, dan _program itu_ berjalan sebagai `root`, permission-nya beres. Anda bisa mengendalikan berbagai hal menyenangkan dan berguna lewat `/sys`, seperti keadaan berbagai LED sistem (path-nya mungkin berbeda di mesin Anda):

```console
$ echo 1 | sudo tee /sys/class/leds/input6::scrolllock/brightness
```

# Langkah berikutnya

Sampai di sini, Anda sudah cukup mengenal shell untuk menyelesaikan tugas dasar. Anda seharusnya bisa bernavigasi untuk menemukan berkas yang dicari dan memakai fungsi dasar sebagian besar program. Di kuliah berikutnya, kita akan membahas cara melakukan dan mengotomatiskan tugas yang lebih kompleks dengan shell dan banyak program command-line praktis lainnya.

# Latihan

Semua kelas di kursus ini disertai serangkaian latihan. Sebagian memberi tugas tertentu, sedangkan yang lain terbuka, seperti "coba gunakan program X dan Y". Kami sangat menganjurkan Anda mencobanya.

Kami tidak menulis solusi untuk latihan-latihan ini. Jika Anda buntu, silakan kirim email yang menjelaskan apa yang sudah Anda coba, dan kami akan berusaha membantu.

 1. Untuk kursus ini, Anda perlu memakai shell Unix seperti Bash atau ZSH. Jika memakai Linux atau macOS, Anda tidak perlu melakukan apa pun. Jika memakai Windows, pastikan Anda tidak menjalankan cmd.exe atau PowerShell; Anda bisa memakai [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/) atau mesin virtual Linux untuk memakai tool command-line bergaya Unix. Untuk memastikan shell yang Anda jalankan sesuai, coba perintah `echo $SHELL`. Jika hasilnya sesuatu seperti `/bin/bash` atau `/usr/bin/zsh`, berarti program yang Anda jalankan sudah benar.
 1. Buat direktori baru bernama `missing` di bawah `/tmp`.
 1. Cari tahu tentang program `touch`. Program `man` adalah sahabat Anda.
 1. Gunakan `touch` untuk membuat berkas baru bernama `semester` di `missing`.
 1. Tulis isi berikut ke berkas itu, satu baris demi satu baris:
    ```
    #!/bin/sh
    curl --head --silent https://missing.csail.mit.edu
    ```
    Baris pertama mungkin agak sulit dibuat berhasil. Ada baiknya mengetahui bahwa `#` memulai komentar di Bash, dan `!` punya makna khusus bahkan di dalam string berkutip ganda (`"`). Bash memperlakukan string berkutip tunggal (`'`) secara berbeda: itulah yang bisa dipakai di sini. Lihat halaman manual Bash tentang [quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html) untuk informasi lebih lanjut.
 1. Coba jalankan berkas itu, yaitu ketik path ke skripnya (`./semester`) di shell dan tekan enter. Pahami mengapa tidak berhasil dengan memeriksa output `ls` (petunjuk: lihat bit permission berkasnya).
 1. Jalankan perintah itu dengan memulai interpreter `sh` secara eksplisit dan memberinya berkas `semester` sebagai argumen pertama, yaitu `sh semester`. Mengapa ini berhasil, sedangkan `./semester` tidak?
 1. Cari tahu tentang program `chmod` (misalnya gunakan `man chmod`).
 1. Gunakan `chmod` supaya perintah `./semester` bisa dijalankan tanpa harus mengetik `sh semester`. Bagaimana shell tahu bahwa berkas itu harus ditafsirkan dengan `sh`? Lihat halaman tentang baris [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)) ini untuk informasi lebih lanjut.
 1. Gunakan `|` dan `>` untuk menulis tanggal "last modified" yang dikeluarkan `semester` ke berkas bernama `last-modified.txt` di direktori home Anda.
 1. Tulis perintah yang membaca tingkat daya baterai laptop atau suhu CPU desktop Anda dari `/sys`. Catatan: jika Anda pengguna macOS, OS Anda tidak punya sysfs, jadi latihan ini boleh dilewati.
