---
layout: lecture-id
title: "Data Wrangling"
presenter: Jon
date: 2019-01-17
order: 2
video:
  aspect: 56.25
  id: VW2jn9Okjhw
lang: id
permalink: /id/2019/data-wrangling/
---

Pernahkah Anda punya sekumpulan teks dan ingin melakukan sesuatu dengannya? Bagus. Itulah data wrangling! Lebih khusus lagi: menyesuaikan data dari satu format ke format lain sampai hasilnya persis seperti yang Anda inginkan.

Kita sudah melihat data wrangling dasar: `journalctl | grep -i intel`.
 - mencari semua entri log sistem yang menyebut Intel (tanpa membedakan huruf besar/kecil)
 - sebenarnya, data wrangling sebagian besar adalah soal mengetahui tool apa saja yang tersedia dan cara menggabungkannya.

Mari mulai dari awal: kita perlu sumber data, dan sesuatu yang ingin dilakukan dengannya. Log sering menjadi contoh yang bagus, karena Anda sering ingin menyelidiki sesuatu di dalamnya, sedangkan membaca semuanya tidak memungkinkan. Mari cari tahu siapa yang mencoba login ke server saya dengan melihat log server itu:

```bash
ssh myserver journalctl
```

Terlalu banyak. Mari batasi ke hal yang terkait ssh:

```bash
ssh myserver journalctl | grep sshd
```

Perhatikan bahwa kita memakai pipe untuk mengalirkan berkas _remote_ lewat `grep` di komputer lokal! `ssh` memang ajaib. Namun, hasilnya masih jauh lebih banyak dari yang kita inginkan, dan cukup sulit dibaca. Mari perbaiki:

```bash
ssh myserver journalctl | grep sshd | grep "Disconnected from"
```

Masih ada banyak derau di sini. Ada _banyak sekali_ cara untuk menyingkirkannya, tetapi mari lihat salah satu tool paling ampuh: `sed`.

`sed` adalah "stream editor" yang dikembangkan dari editor lama `ed`. Dengannya, Anda pada dasarnya memberi perintah singkat tentang cara mengubah berkas, bukan memanipulasi isinya secara langsung (meskipun itu juga bisa). Ada banyak sekali perintahnya, tetapi salah satu yang paling umum adalah `s`: substitusi. Misalnya, kita bisa menulis:

```bash
ssh myserver journalctl
 | grep sshd
 | grep "Disconnected from"
 | sed 's/.*Disconnected from //'
```

Yang baru saja kita tulis adalah _regular expression_ sederhana; konstruksi ampuh untuk mencocokkan teks dengan pola. Perintah `s` ditulis dalam bentuk `s/REGEX/SUBSTITUTION/`, dengan `REGEX` sebagai regular expression yang ingin dicari dan `SUBSTITUTION` sebagai teks pengganti untuk teks yang cocok.

## Regular expressions

Regular expression cukup umum dan berguna, sehingga layak meluangkan waktu untuk memahami cara kerjanya. Mari mulai dari yang kita pakai di atas: `/.*Disconnected from /`. Regular expression biasanya (meskipun tidak selalu) diapit oleh `/`. Sebagian besar karakter ASCII punya makna biasa, tetapi beberapa karakter punya perilaku pencocokan "khusus". Karakter mana yang melakukan apa agak berbeda antar-implementasi regular expression, dan ini sangat menjengkelkan. Pola yang sangat umum adalah:

 - `.` berarti "satu karakter apa pun" kecuali newline
 - `*` nol atau lebih dari kecocokan sebelumnya
 - `+` satu atau lebih dari kecocokan sebelumnya
 - `[abc]` salah satu karakter dari `a`, `b`, dan `c`
 - `(RX1|RX2)` sesuatu yang cocok dengan `RX1` atau `RX2`
 - `^` awal baris
 - `$` akhir baris

Regular expression di `sed` agak aneh, dan mengharuskan Anda menaruh `\` sebelum sebagian besar karakter ini supaya bermakna khusus. Alternatifnya, berikan `-E`.

Jadi, kembali ke `/.*Disconnected from /`, pola ini cocok dengan teks apa pun yang diawali berapa pun karakter, diikuti string literal "Disconnected from ". Itulah yang kita inginkan. Namun hati-hati, regular expression penuh jebakan. Bagaimana jika seseorang mencoba login dengan username "Disconnected from"? Kita akan memperoleh:

```
Jan 17 03:13:00 thesquareplanet.com sshd[2631]: Disconnected from invalid user Disconnected from 46.97.239.16 port 55920 [preauth]
```

Apa hasilnya? Secara default, `*` dan `+` bersifat "greedy": keduanya mencocokkan teks sebanyak mungkin. Jadi, dalam contoh di atas, yang tersisa hanya

```
46.97.239.16 port 55920 [preauth]
```

Hasil ini mungkin bukan yang kita inginkan. Di beberapa implementasi regular expression, Anda cukup menambahkan `?` setelah `*` atau `+` supaya tidak greedy, tetapi sayangnya `sed` tidak mendukungnya. Kita _bisa saja_ beralih ke mode command-line perl, yang _memang_ mendukung konstruksi itu:

```bash
perl -pe 's/.*?Disconnected from //'
```

Selanjutnya kita tetap memakai `sed`, karena jauh lebih umum dipakai untuk pekerjaan semacam ini. `sed` juga bisa melakukan hal praktis lain seperti menampilkan baris setelah kecocokan tertentu, melakukan beberapa substitusi sekaligus, mencari sesuatu, dan sebagainya. Namun, kita tidak akan banyak membahasnya di sini. `sed` pada dasarnya adalah satu topik tersendiri, tetapi sering kali ada tool yang lebih baik.

Oke, jadi ada juga akhiran yang ingin kita hilangkan. Bagaimana caranya? Agak sulit mencocokkan hanya teks setelah username, terutama jika username bisa memuat spasi dan semacamnya! Yang perlu kita lakukan adalah mencocokkan _seluruh_ baris:

```bash
 | sed -E 's/.*Disconnected from (invalid |authenticating )?user .* [^ ]+ port [0-9]+( \[preauth\])?$//'
```

Mari lihat apa yang terjadi dengan [regex debugger](https://regex101.com/r/qqbZqh/2). Bagian awalnya masih sama seperti sebelumnya. Lalu kita mencocokkan salah satu varian "user" (ada dua awalan di log). Lalu kita mencocokkan string karakter apa pun di posisi username. Lalu kita mencocokkan satu kata apa pun (`[^ ]+`; urutan karakter bukan spasi yang tidak kosong). Lalu kata "port" diikuti urutan digit. Lalu mungkin akhiran ` [preauth]`, dan terakhir akhir baris.

Perhatikan bahwa dengan teknik ini, username "Disconnected from" tidak akan membingungkan kita lagi. Tahukah Anda alasannya?

Namun, ada satu masalah: seluruh log menjadi kosong. Padahal kita ingin _mempertahankan_ username-nya. Untuk itu, kita bisa memakai "capture group". Teks apa pun yang cocok dengan regex di dalam tanda kurung disimpan di capture group bernomor. Group ini bisa dipakai dalam substitusi (dan di beberapa mesin, bahkan di pola itu sendiri!) sebagai `\1`, `\2`, `\3`, dan seterusnya. Jadi:

```bash
 | sed -E 's/.*Disconnected from (invalid |authenticating )?user (.*) [^ ]+ port [0-9]+( \[preauth\])?$/\2/'
```

Seperti yang mungkin bisa Anda bayangkan, regular expression bisa dibuat _sangat_ rumit. Misalnya, ini artikel tentang cara mencocokkan [alamat email](https://www.regular-expressions.info/email.html). Itu [tidak mudah](https://web.archive.org/web/20221223174323/http://emailregex.com/). Ada juga [banyak diskusi](https://stackoverflow.com/questions/201323/how-to-validate-an-email-address-using-a-regular-expression/1917982) tentangnya. Orang bahkan sudah [menulis test](https://fightingforalostcause.net/content/misc/2006/compare-email-regex.php), dan juga [matriks test](https://mathiasbynens.be/demo/url-regex). Anda bahkan bisa menulis regex untuk menentukan apakah suatu bilangan [adalah bilangan prima](https://www.noulakaz.net/2007/03/18/a-regular-expression-to-check-for-prime-numbers/).

Regular expression terkenal sulit ditulis dengan benar, tetapi juga sangat praktis untuk dikuasai!

## Kembali ke data wrangling

Oke, sekarang kita punya

```bash
ssh myserver journalctl
 | grep sshd
 | grep "Disconnected from"
 | sed -E 's/.*Disconnected from (invalid |authenticating )?user (.*) [^ ]+ port [0-9]+( \[preauth\])?$/\2/'
```

Kita bisa melakukannya hanya dengan `sed`, tetapi untuk apa? Untuk bersenang-senang.

```bash
ssh myserver journalctl
 | sed -E
   -e '/Disconnected from/!d'
   -e 's/.*Disconnected from (invalid |authenticating )?user (.*) [^ ]+ port [0-9]+( \[preauth\])?$/\2/'
```

Ini memperlihatkan sebagian kemampuan `sed`. `sed` juga bisa menyisipkan teks (dengan perintah `i`), menampilkan baris secara eksplisit (dengan perintah `p`), memilih baris berdasarkan indeks, dan banyak lagi. Lihat `man sed`!

Bagaimanapun, yang kita punya sekarang adalah daftar semua username yang mencoba login. Namun, itu kurang membantu. Mari cari yang paling umum:

```bash
ssh myserver journalctl
 | grep sshd
 | grep "Disconnected from"
 | sed -E 's/.*Disconnected from (invalid |authenticating )?user (.*) [^ ]+ port [0-9]+( \[preauth\])?$/\2/'
 | sort | uniq -c
```

`sort`, sesuai namanya, mengurutkan input-nya. `uniq
-c` menggabungkan baris-baris berurutan yang sama menjadi satu baris, diawali jumlah kemunculannya. Kita mungkin ingin mengurutkannya juga dan hanya menyimpan login yang paling umum:

```bash
ssh myserver journalctl
 | grep sshd
 | grep "Disconnected from"
 | sed -E 's/.*Disconnected from (invalid |authenticating )?user (.*) [^ ]+ port [0-9]+( \[preauth\])?$/\2/'
 | sort | uniq -c
 | sort -nk1,1 | tail -n10
```

`sort -n` mengurutkan secara numerik (bukan leksikografis). `-k1,1` berarti "urutkan hanya berdasarkan kolom pertama yang dipisahkan whitespace". Bagian `,n` berarti "urutkan sampai field ke-`n`", dengan default akhir baris. Dalam contoh _khusus_ ini, mengurutkan berdasarkan seluruh baris tidak akan berbeda, tetapi kita di sini untuk belajar!

Jika ingin yang _paling jarang_, kita bisa memakai `head`, bukan `tail`. Ada juga `sort -r`, yang mengurutkan secara terbalik.

Oke, itu cukup keren. Namun, bagaimana jika kita hanya ingin username-nya saja, dan mungkin tidak satu per baris?

```bash
ssh myserver journalctl
 | grep sshd
 | grep "Disconnected from"
 | sed -E 's/.*Disconnected from (invalid |authenticating )?user (.*) [^ ]+ port [0-9]+( \[preauth\])?$/\2/'
 | sort | uniq -c
 | sort -nk1,1 | tail -n10
 | awk '{print $2}' | paste -sd,
```

Mari mulai dari `paste`: tool ini menggabungkan baris (`-s`) dengan pemisah satu karakter tertentu (`-d`). Lalu, apa itu `awk`?

## awk -- editor lainnya

`awk` adalah bahasa pemrograman yang kebetulan sangat bagus untuk memproses text stream. Ada _banyak sekali_ yang bisa dibahas tentang `awk` jika Anda ingin benar-benar mempelajarinya, tetapi seperti banyak hal lain di sini, kita hanya akan membahas dasarnya.

Pertama, apa yang dilakukan `{print $2}`? Program `awk` terdiri dari pola opsional ditambah blok yang menyatakan apa yang harus dilakukan jika pola itu cocok dengan suatu baris. Pola default (yang kita pakai di atas) cocok dengan semua baris. Di dalam blok, `$0` berisi seluruh isi baris, dan `$1` sampai `$n` berisi _field_ ke-`n` dari baris itu, yang dipisahkan oleh field separator `awk` (secara default whitespace, ubah dengan `-F`). Dalam hal ini, untuk setiap baris, kita menampilkan isi field kedua, yang kebetulan adalah username!

Mari coba sesuatu yang lebih canggih. Mari hitung jumlah username yang hanya muncul sekali, diawali `c`, dan diakhiri `e`:

```bash
 | awk '$1 == 1 && $2 ~ /^c[^ ]*e$/ { print $2 }' | wc -l
```

Banyak hal terjadi di sini. Pertama, perhatikan bahwa sekarang ada pola (bagian sebelum `{...}`). Pola ini menyatakan bahwa field pertama harus sama dengan 1 (jumlah dari `uniq -c`), dan field kedua harus cocok dengan regular expression yang diberikan. Bloknya hanya menyatakan untuk menampilkan username. Setelah itu, kita menghitung jumlah baris output dengan `wc -l`.

Namun, ingat bahwa `awk` adalah bahasa pemrograman?

```awk
BEGIN { rows = 0 }
$1 == 1 && $2 ~ /^c[^ ]*e$/ { rows += $1 }
END { print rows }
```

`BEGIN` adalah pola yang cocok dengan awal input (dan `END` cocok dengan akhirnya). Sekarang, blok per baris hanya menambahkan jumlah dari field pertama (meskipun di sini nilainya selalu 1), lalu kita menampilkannya di akhir. Sebenarnya, kita _bisa saja_ membuang `grep` dan `sed` sama sekali, karena `awk` [bisa melakukan semuanya](https://web.archive.org/web/20251210045942/https://backreference.org/2010/02/10/idiomatic-awk/), tetapi itu kami serahkan sebagai latihan bagi pembaca.

## Menganalisis data

Anda bisa berhitung!

```bash
 | paste -sd+ | bc -l
```

```bash
echo "2*($(data | paste -sd+))" | bc -l
```

Anda bisa memperoleh statistik dengan berbagai cara. [`st`](https://github.com/nferraz/st) cukup bagus, tetapi jika Anda sudah punya R:

```bash
ssh myserver journalctl
 | grep sshd
 | grep "Disconnected from"
 | sed -E 's/.*Disconnected from (invalid |authenticating )?user (.*) [^ ]+ port [0-9]+( \[preauth\])?$/\2/'
 | sort | uniq -c
 | awk '{print $1}' | R --slave -e 'x <- scan(file="stdin", quiet=TRUE); summary(x)'
```

R adalah bahasa pemrograman (aneh) lain yang sangat bagus untuk analisis data dan [pembuatan plot](https://ggplot2.tidyverse.org/). Kita tidak akan membahasnya secara detail, tetapi cukup diketahui bahwa `summary` menampilkan statistik ringkasan sebuah matriks, dan kita menghitung matriks dari stream angka di input, sehingga R memberi statistik yang kita inginkan!

Jika hanya ingin plot sederhana, `gnuplot` adalah sahabat Anda:

```bash
ssh myserver journalctl
 | grep sshd
 | grep "Disconnected from"
 | sed -E 's/.*Disconnected from (invalid |authenticating )?user (.*) [^ ]+ port [0-9]+( \[preauth\])?$/\2/'
 | sort | uniq -c
 | sort -nk1,1 | tail -n10
 | gnuplot -p -e 'set boxwidth 0.5; plot "-" using 1:xtic(2) with boxes'
```

## Data wrangling untuk membuat argumen

Kadang Anda ingin melakukan data wrangling untuk menemukan hal yang akan dipasang atau dihapus berdasarkan suatu daftar yang lebih panjang. Data wrangling yang sudah kita bahas sejauh ini + `xargs` bisa menjadi kombinasi yang ampuh:

```bash
rustup toolchain list | grep nightly | grep -vE "nightly-x86|01-17" | sed 's/-x86.*//' | xargs rustup toolchain uninstall
```

# Latihan

1. Jika Anda belum mengenal Regular Expression, [di sini](https://regexone.com/) ada tutorial interaktif singkat yang membahas sebagian besar dasarnya
1. Apa perbedaan `sed s/REGEX/SUBSTITUTION/g` dan sed biasa? Bagaimana dengan `/I` atau `/m`?
1. Untuk melakukan substitusi langsung di berkasnya (in-place), rasanya menggoda untuk menulis sesuatu seperti `sed s/REGEX/SUBSTITUTION/ input.txt > input.txt`. Namun, ini ide buruk. Mengapa? Apakah ini khusus untuk `sed`?
1. Implementasikan tool sederhana setara grep dalam bahasa yang Anda kuasai dengan memakai regex. Jika ingin output-nya diberi warna seperti grep, cari tentang ANSI color escape sequence.
1. Kadang operasi seperti mengganti nama berkas bisa sulit dilakukan dengan perintah mentah seperti `mv`. `rename` adalah tool praktis untuk ini, dengan sintaks mirip sed. Coba buat beberapa berkas dengan spasi di namanya, lalu gunakan `rename` untuk menggantinya dengan garis bawah.
1. Cari pesan boot yang _tidak_ sama-sama muncul di tiga reboot terakhir (lihat flag `-b` milik `journalctl`). Mungkin lebih mudah jika semua log boot digabungkan ke satu berkas.
1. Buat beberapa statistik waktu boot sistem Anda selama sepuluh boot terakhir dengan memakai timestamp log dari pesan
   ```
   Logs begin at ...
   ```
   dan
   ```
   systemd[577]: Startup finished in ...
   ```
1. Temukan jumlah kata (di `/usr/share/dict/words`) yang memuat setidaknya tiga huruf `a` dan tidak berakhiran `'s`. Apa tiga pasangan dua huruf terakhir yang paling umum dari kata-kata itu? Perintah `y` milik `sed` atau program `tr` mungkin membantu supaya huruf besar/kecil tidak dibedakan. Ada berapa kombinasi dua huruf seperti itu? Dan sebagai tantangan: kombinasi mana yang tidak muncul?
1. Temukan dataset daring seperti [yang ini](https://commons.wikimedia.org/wiki/Data:Wikipedia_statistics/data.tab) atau [yang ini](https://ucr.fbi.gov/crime-in-the-u.s/2016/crime-in-the-u.s.-2016/topic-pages/tables/table-1). Atau mungkin yang lain [dari sini](https://www.springboard.com/blog/data-science/free-public-data-sets-data-science-project/). Ambil dengan `curl` dan ekstrak hanya dua kolom data numerik. Jika Anda mengambil data HTML, [`pup`](https://github.com/EricChiang/pup) mungkin membantu. Untuk data JSON, coba [`jq`](https://stedolan.github.io/jq/). Temukan nilai minimum dan maksimum satu kolom dengan satu perintah, dan jumlah selisih antara kedua kolom dengan perintah lain.
