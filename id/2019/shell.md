---
layout: lecture-id
title: "Shell dan Scripting"
presenter: Jon
date: 2019-01-15
order: 3
video:
  aspect: 56.25
  id: dbDRfmH5uSI
lang: id
permalink: /id/2019/shell/
---

Shell adalah antarmuka tekstual yang efisien untuk komputer Anda.

Prompt shell: yang menyambut Anda saat membuka terminal. Di sini Anda bisa menjalankan program dan perintah; yang umum antara lain:

 - `cd` untuk berpindah direktori
 - `ls` untuk menampilkan daftar berkas dan direktori
 - `mv` dan `cp` untuk memindahkan dan menyalin berkas

Namun, shell memungkinkan Anda melakukan _jauh_ lebih banyak; Anda bisa memanggil program apa pun di komputer, dan ada tool command-line untuk hampir semua hal yang mungkin ingin Anda lakukan. Tool itu sering lebih efisien daripada padanan grafisnya. Kita akan membahas cukup banyak di antaranya di kelas ini.

Shell menyediakan bahasa pemrograman interaktif ("scripting").
Ada banyak shell:

 - Anda mungkin pernah memakai `sh` atau `bash`.
 - Ada juga shell yang mirip bahasa tertentu: `csh`.
 - Atau shell yang "lebih baik": `fish`, `zsh`, `ksh`.

Di kelas ini kita berfokus pada `sh` dan `bash` yang ada di mana-mana, tetapi silakan mencoba yang lain. Saya suka `fish`.

Pemrograman shell adalah tool yang *sangat* berguna. Program bisa ditulis langsung di prompt atau ke dalam berkas. `#!/bin/sh` + `chmod +x` untuk membuat shell bisa dieksekusi.

## Bekerja dengan shell

Menjalankan perintah beberapa kali:

```bash
for i in $(seq 1 5); do echo hello; done
```

Ada banyak hal yang perlu dibahas di sini:

 - `for x in list; do BODY; done`
   - `;` mengakhiri perintah -- setara dengan baris baru
   - memecah `list`, memasukkan setiap bagian ke `x`, lalu menjalankan body
   - pemecahannya adalah "whitespace splitting", yang akan kita bahas lagi nanti
   - tidak ada kurung kurawal di shell, jadi dipakai `do` + `done`
 - `$(seq 1 5)`
   - menjalankan program `seq` dengan argumen `1` dan `5`
   - mengganti seluruh `$()` dengan output program itu
   - setara dengan
     ```bash
     for i in 1 2 3 4 5
     ```
 - `echo hello`
   - semua yang ada di skrip shell adalah perintah
   - di sini, jalankan perintah `echo`, yang menampilkan argumennya, dengan argumen `hello`.
   - semua perintah dicari di `$PATH` (dipisahkan titik dua)

Ada variabel:
```bash
for f in $(ls); do echo $f; done
```

Ini menampilkan setiap nama berkas di direktori saat ini. Variabel juga bisa diisi dengan `=` (tanpa spasi!):

```bash
foo=bar
echo $foo
```

Ada juga sejumlah variabel "khusus":

 - `$1` sampai `$9`: argumen untuk skrip
 - `$0` nama skrip itu sendiri
 - `$#` jumlah argumen
 - `$$` process ID shell saat ini

Untuk menampilkan direktori saja

```bash
for f in $(ls); do if test -d $f; then echo dir $f; fi; done
```

Ada lebih banyak lagi yang perlu dibahas di sini:

 - `if CONDITION; then BODY; fi`
   - `CONDITION` adalah perintah; jika exit status-nya 0 (sukses), `BODY` dijalankan.
   - bisa juga ditambahi `else` atau `elif`
   - sekali lagi, tidak ada kurung kurawal, jadi dipakai `then` + `fi`
 - `test` adalah program lain yang menyediakan berbagai pemeriksaan dan perbandingan, dan keluar dengan 0 jika hasilnya benar (`$?`)
   - `man COMMAND` adalah sahabat Anda: `man test`
   - bisa juga dipanggil dengan `[` + `]`: `[ -d $f ]`
     - lihat `man test` dan `which "["`

Tunggu! Ini salah! Bagaimana jika ada berkas bernama "My Documents"?

 - `for f in $(ls)` diekspansi menjadi `for f in My Documents`
 - test dilakukan pada `My` dulu, lalu pada `Documents`
 - bukan itu yang kita inginkan!
 - sumber bug terbesar di skrip shell

## Argument splitting

Bash memecah argumen berdasarkan whitespace; ini tidak selalu sesuai keinginan Anda!

 - argumen yang memuat spasi perlu diapit tanda kutip; `for f in "My Documents"` akan bekerja dengan benar
 - masalah yang sama ada di tempat lain -- tahukah Anda di mana? `test -d $f`: jika `$f` memuat whitespace, `test` akan error!
 - `echo` kebetulan baik-baik saja karena argumen dipecah lalu digabung dengan spasi, tetapi bagaimana jika nama berkas memuat baris baru?! Baris itu berubah menjadi spasi!
 - apit dengan tanda kutip semua pemakaian variabel yang tidak ingin dipecah
 - lalu, bagaimana memperbaiki skrip kita tadi? Menurut Anda, apa yang dilakukan `for f in "$(ls)"`?

Globbing adalah jawabannya!

 - bash tahu cara mencari berkas dengan pola:
   - `*` string karakter apa pun
   - `?` satu karakter apa pun
   - `{a,b,c}` salah satu dari karakter ini
 - `for f in *`: semua berkas di direktori ini
 - saat globbing, setiap berkas yang cocok menjadi argumen tersendiri
   - tetap pastikan memakai tanda kutip saat _memakainya_: `test -d "$f"`
 - Anda bisa membuat pola yang lebih rumit:
   - `for f in a*`: semua berkas berawalan `a` di direktori saat ini
   - `for f in foo/*.txt`: semua berkas `.txt` di `foo`
   - `for f in foo/*/p??.txt` semua berkas teks tiga huruf berawalan p di subdirektori `foo`

Masalah whitespace tidak berhenti di situ:

 - `if [ $foo = "bar" ]; then` -- terlihat masalahnya?
 - bagaimana jika `$foo` kosong? argumen untuk `[` menjadi `=` dan `bar`...
 - ini _bisa_ diakali dengan `[ x$foo = "xbar" ]`, tetapi jelek
 - sebagai gantinya, gunakan `[[`: pembanding bawaan bash dengan parsing khusus
   - ini juga memungkinkan `&&` sebagai ganti `-a`, `||` sebagai ganti `-o`, dan sebagainya.

<!-- TODO: arrays? $@. ${array[@]} vs "${array[@]}". -->

## Composability

Shell ampuh sebagian karena composability. Anda bisa merangkai beberapa program daripada punya satu program yang melakukan semuanya.

Karakter kuncinya adalah `|` (pipe).

 - `a | b` berarti menjalankan `a` dan `b`, mengirim semua output `a` sebagai input ke `b`, lalu menampilkan output `b`

Semua program yang Anda jalankan ("proses") punya tiga "stream":

 - `STDIN`: saat program membaca input, asalnya dari sini
 - `STDOUT`: saat program menampilkan sesuatu, tujuannya ke sini
 - `STDERR`: output ke-2 yang bisa dipakai program
 - secara default, `STDIN` adalah keyboard Anda, sedangkan `STDOUT` dan `STDERR` adalah terminal Anda. Namun, Anda bisa mengubahnya!
   - `a | b` menjadikan `STDOUT` dari `a` sebagai `STDIN` untuk `b`.
   - ada juga:
     - `a > foo` (`STDOUT` dari `a` masuk ke berkas `foo`)
     - `a 2> foo` (`STDERR` dari `a` masuk ke berkas `foo`)
     - `a < foo` (`STDIN` untuk `a` dibaca dari berkas `foo`)
     - petunjuk: `tail -f` menampilkan berkas selagi berkas itu ditulis
 - mengapa ini berguna? Anda bisa memanipulasi output program!
   - `ls | grep foo`: semua berkas yang memuat kata `foo`
   - `ps | grep foo`: semua proses yang memuat kata `foo`
   - `journalctl | grep -i intel | tail -n5`: 5 pesan log sistem terakhir yang memuat kata intel (tanpa membedakan huruf besar/kecil)
   - `who | sendmail -t me@example.com` mengirim daftar pengguna yang sedang login ke `me@example.com`
   - menjadi dasar banyak data wrangling, seperti yang akan kita bahas nanti

Bash juga menyediakan sejumlah cara lain untuk menggabungkan program.

Anda bisa mengelompokkan perintah dengan `(a; b) | tac`: jalankan `a`, lalu `b`, dan kirim semua output-nya ke `tac`, yang menampilkan input-nya dalam urutan terbalik.

Cara yang kurang dikenal tetapi sangat berguna adalah _process substitution_. `b <(a)` akan menjalankan `a`, membuat nama berkas sementara untuk output stream-nya, dan meneruskan nama berkas itu ke `b`. Misalnya:

```bash
diff <(journalctl -b -1 | head -n20) <(journalctl -b -2 | head -n20)
```
akan menunjukkan perbedaan antara 20 baris pertama log boot terakhir dan log boot sebelumnya.

<!-- TODO: exit codes? -->

## Kontrol job dan proses

Bagaimana jika Anda ingin menjalankan sesuatu yang lama di latar belakang?

 - akhiran `&` menjalankan program "di latar belakang"
   - prompt akan langsung kembali kepada Anda
   - praktis jika Anda ingin menjalankan dua program sekaligus, seperti server dan klien: `server & client`
   - perhatikan bahwa program yang berjalan masih memakai terminal Anda sebagai `STDOUT`! coba: `server > server.log & client`
 - lihat semua proses seperti itu dengan `jobs`
   - perhatikan bahwa statusnya "Running"
 - bawa ke latar depan dengan `fg %JOB` (tanpa argumen berarti yang terakhir)
 - jika ingin memindahkan program saat ini ke latar belakang: `^Z` + `bg` (Di sini `^Z` berarti menekan `Ctrl+Z`)
   - `^Z` menghentikan sementara proses saat ini dan menjadikannya "job"
   - `bg` menjalankan job terakhir di latar belakang (seolah-olah Anda memakai `&`)
 - job latar belakang masih terikat ke sesi Anda saat ini, dan berakhir jika Anda logout. `disown` memungkinkan Anda memutus ikatan itu. Atau gunakan `nohup`.
 - `$!` adalah pid proses latar belakang terakhir

<!-- TODO: process output control (^S and ^Q)? -->

Bagaimana dengan hal lain yang berjalan di komputer Anda?

 - `ps` adalah sahabat Anda: menampilkan daftar proses yang berjalan
   - `ps -A`: menampilkan proses dari semua pengguna (juga `ps ax`)
   - `ps` punya *banyak* argumen: lihat `man ps`
 - `pgrep`: menemukan proses dengan pencarian (seperti `ps -A | grep`)
   - `pgrep -af`: mencari dan menampilkan beserta argumennya
 - `kill`: mengirim _sinyal_ ke sebuah proses berdasarkan ID (`pkill` berdasarkan pencarian + `-f`)
   - sinyal memberi tahu proses untuk "melakukan sesuatu"
   - yang paling umum: `SIGKILL` (`-9` atau `-KILL`): memintanya keluar *sekarang*, setara dengan `^\`
   - juga `SIGTERM` (`-15` atau `-TERM`): memintanya keluar dengan baik, setara dengan `^C`


## Flag

Sebagian besar utilitas command line menerima parameter lewat **flag**. Flag biasanya punya bentuk pendek (`-h`) dan bentuk panjang (`--help`). Biasanya, menjalankan `CMD -h` atau `man CMD` akan memberi Anda daftar flag yang diterima program itu. Flag pendek biasanya bisa digabung; menjalankan `rm -r -f` setara dengan `rm -rf` atau `rm -fr`. Beberapa flag umum sudah menjadi standar de facto dan akan Anda temui di banyak aplikasi:

* `-a` umumnya merujuk ke semua berkas (termasuk yang diawali titik)
* `-f` biasanya berarti memaksakan sesuatu, seperti `rm -f`
* `-h` menampilkan bantuan untuk sebagian besar perintah
* `-v` biasanya mengaktifkan output yang verbose
* `-V` biasanya menampilkan versi perintah

Selain itu, tanda hubung ganda `--` dipakai di perintah bawaan dan banyak perintah lain untuk menandai akhir opsi perintah; setelahnya hanya parameter posisional yang diterima. Jadi, jika Anda punya berkas bernama `-v` (ini memang bisa) dan ingin mencari di dalamnya dengan grep, `grep pattern -- -v` akan berfungsi, sedangkan `grep pattern -v` tidak. Salah satu cara membuat berkas seperti itu adalah `touch -- -v`.

## Latihan

1. Jika Anda benar-benar baru mengenal shell, Anda mungkin ingin membaca panduan yang lebih lengkap seperti [BashGuide](https://mywiki.wooledge.org/BashGuide). Untuk pengantar yang lebih mendalam, [The Linux Command Line](https://linuxcommand.org/tlcl.php) adalah sumber yang bagus.

1. **PATH, which, type**

    Kita sempat membahas bahwa environment variable `PATH` dipakai untuk menemukan program yang Anda jalankan lewat command line. Mari jelajahi lebih lanjut
    - Jalankan `echo $PATH` (atau `echo $PATH | tr -s ':' '\n'` supaya lebih mudah dibaca) dan periksa isinya. Lokasi apa saja yang tercantum?
    - Perintah `which` menemukan letak program di PATH pengguna. Coba jalankan `which` untuk perintah umum seperti `echo`, `ls`, atau `mv`. Perhatikan bahwa `which` agak terbatas karena tidak memahami alias shell. Coba jalankan `type` dan `command -v` untuk perintah yang sama. Apa perbedaan output-nya?
    - Jalankan `PATH=` lalu coba jalankan lagi perintah-perintah tadi. Ada yang berfungsi dan ada yang tidak; bisakah Anda mencari tahu alasannya?

1. **Variabel Khusus**
    - Variabel `~` diekspansi menjadi apa? Bagaimana dengan `.`? Dan `..`?
    - Apa fungsi variabel `$?`?
    - Apa fungsi variabel `$_`?
    - Variabel `!!` diekspansi menjadi apa? Bagaimana dengan `!!*`? Dan `!l`?
    - Cari dokumentasi untuk opsi-opsi ini dan biasakan diri dengannya

1. **xargs**

    Kadang piping tidak langsung berfungsi karena perintah yang menerima pipe tidak mengharapkan format yang dipisahkan baris baru. Misalnya, perintah `file` memberi tahu properti sebuah berkas.

    Coba jalankan `ls | file` dan `ls | xargs file`. Apa fungsi `xargs`?


1. **Shebang**

    Saat menulis skrip, Anda bisa menentukan interpreter mana yang dipakai shell untuk menafsirkan skrip itu dengan baris [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)). Tulis skrip bernama `hello` dengan isi berikut dan buat bisa dieksekusi dengan `chmod +x hello`. Lalu jalankan dengan `./hello`. Setelah itu, hapus baris pertamanya dan jalankan lagi. Bagaimana shell memakai baris pertama itu?


    ```bash
      #! /usr/bin/python

      print("Hello World!")
    ```

    Anda akan sering melihat program dengan shebang seperti `#! usr/bin/env bash`. Solusi ini lebih portabel dan punya [kelebihan dan kekurangannya](https://unix.stackexchange.com/questions/29608/why-is-it-better-to-use-usr-bin-env-name-instead-of-path-to-name-as-my) sendiri. Apa perbedaan `env` dan `which`? Environment variable apa yang dipakai `env` untuk menentukan program mana yang dijalankan?


1. **Pipe, process substitution, subshell**

    Buat skrip bernama `slow_seq.sh` dengan isi berikut dan jalankan `chmod +x slow_seq.sh` supaya bisa dieksekusi.

    ```bash
      #! /usr/bin/env bash

      for i in $(seq 1 10); do
              echo $i;
              sleep 1;
      done
    ```

    Dalam satu hal, pipe (dan process substitution) berbeda dari eksekusi subshell, yaitu `$()`. Jalankan perintah berikut dan amati perbedaannya:

    - `./slow_seq.sh | grep -P "[3-6]"`
    - `grep -P "[3-6]" <(./slow_seq.sh)`
    - `echo $(./slow_seq.sh) | grep -P "[3-6]"`


1. **Lain-lain**
    - Coba jalankan `touch {a,b}{a,b}` lalu `ls`. Apa yang muncul?
    - Kadang Anda ingin mempertahankan STDIN dan tetap mengalirkannya ke berkas. Coba jalankan `echo HELLO | tee hello.txt`
    - Coba jalankan `cat hello.txt > hello.txt `. Menurut Anda, apa yang akan terjadi? Apa yang benar-benar terjadi?
    - Jalankan `echo HELLO > hello.txt`, lalu jalankan `echo WORLD >> hello.txt`. Apa isi `hello.txt`? Apa perbedaan `>` dan `>>`?
    - Jalankan `printf "\e[38;5;81mfoo\e[0m\n"`. Apa yang berbeda dari output-nya? Jika ingin tahu lebih banyak, cari tentang ANSI color escape sequence.
    - Jalankan `touch a.txt`, lalu jalankan `^txt^log`. Apa yang dilakukan bash untuk Anda? Masih serupa, jalankan juga `fc`. Apa fungsinya?

{% comment %}

TODO

1. **parallel**
- set -e, set -x
- traps

{% endcomment %}

1. **Shortcut keyboard**

    Seperti aplikasi lain yang sering dipakai, ada baiknya Anda mengenal shortcut keyboard-nya. Ketik shortcut berikut dan coba cari tahu fungsinya serta dalam skenario apa shortcut itu berguna. Untuk sebagian di antaranya, mungkin lebih mudah mencari fungsinya di internet. (ingat bahwa `^X` berarti menekan `Ctrl+X`)

    - `^A`, `^E`
    - `^R`
    - `^L`
    - `^C`, `^\` dan `^D`
    - `^U` dan `^Y`
