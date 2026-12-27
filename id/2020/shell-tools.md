---
layout: lecture-id
title: "Shell Tool dan Scripting"
description: >
  Pelajari cara menulis skrip shell dan memakai tool command-line yang ampuh.
thumbnail: /static/assets/thumbnails/2020/lec2.png
date: 2020-01-14
ready: true
video:
  aspect: 56.25
  id: kgII-YWo3Zw
lang: id
permalink: /id/2020/shell-tools/
---

Di kuliah ini, kami akan menyajikan dasar-dasar pemakaian bash sebagai bahasa scripting beserta sejumlah shell tool untuk beberapa tugas paling umum yang akan terus-menerus Anda lakukan di command line.

# Shell Scripting

Sejauh ini kita sudah melihat cara menjalankan perintah di shell dan menghubungkannya dengan pipe. Namun, dalam banyak skenario Anda ingin menjalankan serangkaian perintah dan memakai ekspresi control flow seperti percabangan atau loop.

Skrip shell adalah tingkat kompleksitas berikutnya. Sebagian besar shell punya bahasa scripting sendiri dengan variabel, control flow, dan sintaksnya sendiri. Yang membedakan shell scripting dari bahasa scripting lain adalah optimasinya untuk tugas yang berkaitan dengan shell. Membuat pipeline perintah, menyimpan hasil ke berkas, dan membaca dari standard input adalah primitif di shell scripting, sehingga lebih mudah dipakai daripada bahasa scripting serbaguna. Di bagian ini kita akan berfokus pada bash scripting karena paling umum.

Untuk mengisi variabel di bash, gunakan sintaks `foo=bar`, dan akses nilainya dengan `$foo`. Perhatikan bahwa `foo = bar` tidak berfungsi karena ditafsirkan sebagai pemanggilan program `foo` dengan argumen `=` dan `bar`. Secara umum, di skrip shell karakter spasi memisahkan argumen. Perilaku ini awalnya bisa membingungkan, jadi selalu periksa hal itu.

String di bash bisa ditulis dengan pembatas `'` dan `"`, tetapi keduanya tidak setara. String dengan pembatas `'` adalah string literal dan tidak mengganti variabel dengan nilainya, sedangkan string dengan pembatas `"` menggantinya.

```bash
foo=bar
echo "$foo"
# prints bar
echo '$foo'
# prints $foo
```

Seperti kebanyakan bahasa pemrograman, bash mendukung control flow termasuk `if`, `case`, `while`, dan `for`. Demikian pula, `bash` punya fungsi yang menerima argumen dan bisa bekerja dengannya. Berikut contoh fungsi yang membuat direktori lalu masuk ke dalamnya dengan `cd`.


```bash
mcd () {
    mkdir -p "$1"
    cd "$1"
}
```

Di sini, `$1` adalah argumen pertama untuk skrip/fungsi. Berbeda dengan bahasa scripting lain, bash memakai beragam variabel khusus untuk merujuk argumen, kode error, dan variabel relevan lainnya. Berikut daftar sebagian di antaranya. Daftar yang lebih lengkap ada [di sini](https://tldp.org/LDP/abs/html/special-chars.html).
- `$0` - Nama skrip
- `$1` sampai `$9` - Argumen untuk skrip. `$1` adalah argumen pertama, dan seterusnya.
- `$@` - Semua argumen
- `$#` - Jumlah argumen
- `$?` - Return code perintah sebelumnya
- `$$` - Nomor identifikasi proses (PID) skrip saat ini
- `!!` - Seluruh perintah terakhir, termasuk argumennya. Pola yang umum: Anda menjalankan perintah, lalu gagal karena kurang permission; Anda bisa cepat menjalankannya lagi dengan sudo memakai `sudo !!`
- `$_` - Argumen terakhir dari perintah terakhir. Jika berada di shell interaktif, Anda juga bisa cepat memperoleh nilai ini dengan mengetik `Esc` diikuti `.` atau `Alt+.`

Perintah sering mengembalikan output lewat `STDOUT`, error lewat `STDERR`, dan sebuah Return Code untuk melaporkan error dengan cara yang lebih mudah dipakai skrip. Return code atau exit status adalah cara skrip/perintah menyampaikan bagaimana eksekusinya berjalan. Nilai 0 biasanya berarti semuanya baik-baik saja; nilai selain 0 berarti terjadi error.

Exit code bisa dipakai untuk menjalankan perintah secara kondisional dengan `&&` (operator and) dan `||` (operator or), yang keduanya merupakan operator [short-circuiting](https://en.wikipedia.org/wiki/Short-circuit_evaluation). Perintah juga bisa dipisahkan di baris yang sama dengan titik koma `;`. Program `true` selalu punya return code 0, dan perintah `false` selalu punya return code 1. Mari lihat beberapa contoh

```bash
false || echo "Oops, fail"
# Oops, fail

true || echo "Will not be printed"
#

true && echo "Things went well"
# Things went well

false && echo "Will not be printed"
#

true ; echo "This will always run"
# This will always run

false ; echo "This will always run"
# This will always run
```

Pola umum lainnya adalah mengambil output sebuah perintah sebagai variabel. Ini bisa dilakukan dengan _command substitution_. Setiap kali Anda menulis `$( CMD )`, shell akan menjalankan `CMD`, mengambil output-nya, dan menaruhnya di tempat itu. Misalnya, jika Anda menulis `for file in $(ls)`, shell pertama-tama memanggil `ls` lalu mengiterasi nilai-nilainya. Fitur serupa yang kurang dikenal adalah _process substitution_: `<( CMD )` akan menjalankan `CMD`, menaruh output-nya di berkas sementara, dan mengganti `<()` dengan nama berkas itu. Ini berguna ketika perintah mengharapkan nilai lewat berkas, bukan STDIN. Misalnya, `diff <(ls foo) <(ls bar)` akan menunjukkan perbedaan antara berkas di direktori `foo` dan `bar`.


Karena informasi tadi cukup banyak, mari lihat contoh yang memperagakan beberapa fitur ini. Skrip ini mengiterasi argumen yang kita berikan, mencari string `foobar` dengan `grep`, dan menambahkannya ke berkas sebagai komentar jika tidak ditemukan.

```bash
#!/bin/bash

echo "Starting program at $(date)" # Date will be substituted

echo "Running program $0 with $# arguments with pid $$"

for file in "$@"; do
    grep foobar "$file" > /dev/null 2> /dev/null
    # When pattern is not found, grep has exit status 1
    # We redirect STDOUT and STDERR to a null register since we do not care about them
    if [[ $? -ne 0 ]]; then
        echo "File $file does not have any foobar, adding one"
        echo "# foobar" >> "$file"
    fi
done
```

Dalam perbandingan itu, kita menguji apakah `$?` tidak sama dengan 0. Bash mengimplementasikan banyak perbandingan seperti ini - daftar terperincinya ada di manpage [`test`](https://www.man7.org/linux/man-pages/man1/test.1.html). Saat melakukan perbandingan di bash, usahakan memakai kurung siku ganda `[[ ]]` daripada kurung siku tunggal `[ ]`. Peluang membuat kesalahan lebih kecil, meskipun tidak portabel ke `sh`. Penjelasan lebih terperinci ada [di sini](https://mywiki.wooledge.org/BashFAQ/031).

Saat menjalankan skrip, Anda sering ingin memberikan argumen yang mirip. Bash punya cara untuk mempermudahnya, yaitu mengekspansi ekspresi lewat ekspansi nama berkas. Teknik ini sering disebut shell _globbing_.
- Wildcard - Setiap kali ingin melakukan pencocokan wildcard, Anda bisa memakai `?` dan `*` untuk mencocokkan masing-masing satu atau berapa pun karakter. Misalnya, dengan berkas `foo`, `foo1`, `foo2`, `foo10`, dan `bar`, perintah `rm foo?` akan menghapus `foo1` dan `foo2`, sedangkan `rm foo*` akan menghapus semuanya kecuali `bar`.
- Kurung kurawal `{}` - Jika ada substring yang sama dalam serangkaian perintah, Anda bisa memakai kurung kurawal supaya bash mengekspansinya secara otomatis. Ini sangat praktis saat memindahkan atau mengonversi berkas.

```bash
convert image.{png,jpg}
# Will expand to
convert image.png image.jpg

cp /path/to/project/{foo,bar,baz}.sh /newpath
# Will expand to
cp /path/to/project/foo.sh /path/to/project/bar.sh /path/to/project/baz.sh /newpath

# Globbing techniques can also be combined
mv *{.py,.sh} folder
# Will move all *.py and *.sh files


mkdir foo bar
# This creates files foo/a, foo/b, ... foo/h, bar/a, bar/b, ... bar/h
touch {foo,bar}/{a..h}
touch foo/x bar/y
# Show differences between files in foo and bar
diff <(ls foo) <(ls bar)
# Outputs
# < x
# ---
# > y
```

<!-- Lastly, pipes `|` are a core feature of scripting. Pipes connect one program's output to the next program's input. We will cover them more in detail in the data wrangling lecture. -->

Menulis skrip `bash` bisa rumit dan tidak intuitif. Ada tool seperti [shellcheck](https://github.com/koalaman/shellcheck) yang membantu menemukan kesalahan di skrip sh/bash Anda.

Perhatikan bahwa skrip tidak harus ditulis dalam bash untuk bisa dipanggil dari terminal. Misalnya, berikut skrip Python sederhana yang mengeluarkan argumennya dalam urutan terbalik:

```python
#!/usr/local/bin/python
import sys
for arg in reversed(sys.argv[1:]):
    print(arg)
```

Kernel tahu bahwa skrip ini harus dijalankan dengan interpreter python, bukan sebagai perintah shell, karena kita menyertakan baris [shebang](https://en.wikipedia.org/wiki/Shebang_(Unix)) di bagian atas skrip. Praktik yang baik adalah menulis baris shebang dengan perintah [`env`](https://www.man7.org/linux/man-pages/man1/env.1.html), yang akan menemukan letak perintah itu di sistem, sehingga skrip Anda lebih portabel. Untuk menemukan lokasinya, `env` memakai environment variable `PATH` yang diperkenalkan di kuliah pertama. Untuk contoh ini, baris shebang-nya menjadi `#!/usr/bin/env python`.

Beberapa perbedaan antara fungsi shell dan skrip yang perlu diingat:
- Fungsi harus ditulis dalam bahasa yang sama dengan shell, sedangkan skrip bisa ditulis dalam bahasa apa pun. Karena itu, menyertakan shebang di skrip itu penting.
- Fungsi dimuat sekali saat definisinya dibaca. Skrip dimuat setiap kali dijalankan. Akibatnya, fungsi sedikit lebih cepat dimuat, tetapi setiap kali mengubahnya, Anda harus memuat ulang definisinya.
- Fungsi dijalankan di lingkungan shell saat ini, sedangkan skrip berjalan di prosesnya sendiri. Jadi, fungsi bisa mengubah environment variable, misalnya direktori saat ini, sedangkan skrip tidak. Environment variable yang sudah diekspor dengan [`export`](https://www.man7.org/linux/man-pages/man1/export.1p.html) diteruskan ke skrip berdasarkan nilai.
- Seperti di bahasa pemrograman mana pun, fungsi adalah konstruksi ampuh untuk mencapai modularitas, pemakaian ulang, dan kejelasan kode shell. Skrip shell sering menyertakan definisi fungsinya sendiri.

# Shell Tools

## Mencari tahu cara memakai perintah

Pada titik ini, Anda mungkin bertanya-tanya bagaimana cara menemukan flag untuk perintah di bagian alias seperti `ls -l`, `mv -i`, dan `mkdir -p`. Secara lebih umum, bagaimana cara mengetahui fungsi sebuah perintah dan berbagai opsinya? Anda selalu bisa mulai mencari di Google, tetapi karena UNIX lebih tua daripada StackOverflow, ada cara bawaan untuk memperoleh informasi ini.

Seperti yang kita lihat di kuliah shell, pendekatan pertama adalah memanggil perintah itu dengan flag `-h` atau `--help`. Pendekatan yang lebih terperinci adalah memakai perintah `man`. [`man`](https://www.man7.org/linux/man-pages/man1/man.1.html), singkatan dari manual, menyediakan halaman manual (disebut manpage) untuk perintah yang Anda tentukan. Misalnya, `man rm` menampilkan perilaku perintah `rm` beserta flag yang diterimanya, termasuk flag `-i` yang kita tunjukkan tadi. Sebenarnya, tautan yang saya berikan untuk setiap perintah sejauh ini adalah versi daring dari manpage Linux perintah tersebut. Bahkan perintah tidak bawaan yang Anda pasang akan punya entri manpage jika developernya menulis dan menyertakannya dalam proses pemasangan. Untuk tool interaktif seperti yang berbasis ncurses, bantuan untuk perintahnya sering bisa diakses di dalam program dengan perintah `:help` atau dengan mengetik `?`.

Kadang manpage memberi penjelasan yang terlalu terperinci sehingga sulit menemukan flag/sintaks untuk kebutuhan umum. [Halaman TLDR](https://tldr.sh/) adalah pelengkap praktis yang berfokus memberi contoh pemakaian sebuah perintah, sehingga Anda bisa cepat mengetahui opsi mana yang dipakai. Misalnya, saya jauh lebih sering membuka halaman tldr untuk [`tar`](https://tldr.inbrowser.app/pages/common/tar) dan [`ffmpeg`](https://tldr.inbrowser.app/pages/common/ffmpeg) daripada manpage-nya.


## Mencari berkas

Salah satu tugas berulang yang paling umum bagi setiap programmer adalah mencari berkas atau direktori. Semua sistem mirip UNIX dilengkapi [`find`](https://www.man7.org/linux/man-pages/man1/find.1.html), shell tool yang sangat bagus untuk mencari berkas. `find` mencari secara rekursif berkas yang cocok dengan suatu kriteria. Beberapa contoh:

```bash
# Find all directories named src
find . -name src -type d
# Find all python files that have a folder named test in their path
find . -path '*/test/*.py' -type f
# Find all files modified in the last day
find . -mtime -1
# Find all zip files with size in range 500k to 10M
find . -size +500k -size -10M -name '*.tar.gz'
```
Selain menampilkan daftar berkas, find juga bisa melakukan aksi atas berkas yang cocok dengan pencarian Anda. Kemampuan ini bisa sangat membantu menyederhanakan tugas yang cukup monoton.
```bash
# Delete all files with .tmp extension
find . -name '*.tmp' -exec rm {} \;

# Find all PNG files and convert them to JPG
find . -name '*.png' -exec magick {} {}.jpg \;
```

Meskipun `find` ada di mana-mana, sintaksnya kadang sulit diingat. Misalnya, untuk sekadar mencari berkas yang cocok dengan pola `PATTERN`, Anda harus menjalankan `find -name '*PATTERN*'` (atau `-iname` jika pencocokannya tidak membedakan huruf besar/kecil). Anda bisa membuat alias untuk skenario seperti itu, tetapi sebagian dari filosofi shell adalah bahwa menjelajahi alternatif itu baik. Ingat, salah satu sifat terbaik shell adalah Anda hanya memanggil program, jadi Anda bisa menemukan (atau bahkan menulis sendiri) penggantinya. Misalnya, [`fd`](https://github.com/sharkdp/fd) adalah alternatif `find` yang sederhana, cepat, dan mudah dipakai. Tool ini menawarkan beberapa default yang bagus seperti output berwarna, pencocokan regex secara default, dan dukungan Unicode. Menurut saya, sintaksnya juga lebih intuitif. Misalnya, sintaks untuk mencari pola `PATTERN` adalah `fd PATTERN`.

Kebanyakan orang setuju bahwa `find` dan `fd` itu bagus, tetapi sebagian dari Anda mungkin bertanya-tanya soal efisiensi mencari berkas setiap kali dibandingkan menyusun semacam indeks atau database untuk pencarian cepat. Untuk itulah [`locate`](https://www.man7.org/linux/man-pages/man1/locate.1.html) ada. `locate` memakai database yang diperbarui dengan [`updatedb`](https://www.man7.org/linux/man-pages/man1/updatedb.1.html). Di sebagian besar sistem, `updatedb` dijalankan setiap hari lewat [`cron`](https://www.man7.org/linux/man-pages/man8/cron.8.html). Karena itu, salah satu trade-off di antara keduanya adalah kecepatan vs kemutakhiran. Selain itu, `find` dan tool serupa juga bisa mencari berkas berdasarkan atribut seperti ukuran, waktu modifikasi, atau permission, sedangkan `locate` hanya memakai nama berkas. Perbandingan lebih mendalam ada [di sini](https://unix.stackexchange.com/questions/60205/locate-vs-find-usage-pros-and-cons-of-each-other).

## Mencari kode

Mencari berkas berdasarkan nama itu berguna, tetapi sering kali Anda ingin mencari berdasarkan *isi* berkas. Skenario yang umum adalah mencari semua berkas yang memuat suatu pola, beserta letak pola itu di dalam berkasnya. Untuk ini, sebagian besar sistem mirip UNIX menyediakan [`grep`](https://www.man7.org/linux/man-pages/man1/grep.1.html), tool generik untuk mencocokkan pola dari teks input. `grep` adalah shell tool yang sangat berharga dan akan dibahas lebih terperinci di kuliah data wrangling.

Untuk saat ini, ketahuilah bahwa `grep` punya banyak flag yang membuatnya sangat serbaguna. Beberapa yang sering saya pakai adalah `-C` untuk memperoleh konteks (**C**ontext) di sekitar baris yang cocok dan `-v` untuk membalik (in**v**ert) pencocokan, yaitu menampilkan semua baris yang **tidak** cocok dengan pola. Misalnya, `grep -C 5` akan menampilkan 5 baris sebelum dan sesudah kecocokan. Untuk mencari dengan cepat di banyak berkas, gunakan `-R` karena akan masuk ke direktori secara **R**ekursif dan mencari berkas yang memuat string itu.

Namun, `grep -R` bisa disempurnakan dengan banyak cara, seperti mengabaikan folder `.git`, memakai banyak CPU, dan sebagainya. Banyak alternatif `grep` sudah dikembangkan, termasuk [ack](https://github.com/beyondgrep/ack3), [ag](https://github.com/ggreer/the_silver_searcher), dan [rg](https://github.com/BurntSushi/ripgrep). Semuanya sangat bagus dan fungsinya kurang lebih sama. Untuk saat ini saya memakai ripgrep (`rg`) karena cepat dan intuitif. Beberapa contoh:
```bash
# Find all python files where I used the requests library
rg -t py 'import requests'
# Find all files (including hidden files) without a shebang line
rg -u --files-without-match "^#\!"
# Find all matches of foo and print the following 5 lines
rg foo -A 5
# Print statistics of matches (# of matched lines and files )
rg --stats PATTERN
```

Perhatikan bahwa seperti `find`/`fd`, yang penting adalah Anda tahu masalah ini bisa cepat diselesaikan dengan salah satu tool tadi; tool mana yang dipakai tidak begitu penting.

## Mencari perintah shell

Sejauh ini kita sudah melihat cara mencari berkas dan kode, tetapi seiring makin sering memakai shell, Anda mungkin ingin mencari perintah tertentu yang pernah diketik. Hal pertama yang perlu diketahui: menekan panah atas akan menampilkan kembali perintah terakhir, dan jika terus ditekan, Anda akan menelusuri riwayat shell perlahan-lahan.

Perintah `history` memungkinkan Anda mengakses riwayat shell secara terprogram. Perintah ini menampilkan riwayat shell ke standard output. Jika ingin mencari di sana, kita bisa mengalirkan output itu ke `grep` dan mencari pola. `history | grep find` akan menampilkan perintah yang memuat substring "find".

Di sebagian besar shell, Anda bisa memakai `Ctrl+R` untuk mencari mundur di riwayat. Setelah menekan `Ctrl+R`, Anda bisa mengetik substring yang ingin dicocokkan dengan perintah di riwayat. Jika terus ditekan, Anda akan berpindah dari satu kecocokan ke kecocokan lain. Ini juga bisa diaktifkan dengan panah ATAS/BAWAH di [zsh](https://github.com/zsh-users/zsh-history-substring-search). Tambahan bagus untuk `Ctrl+R` adalah binding [fzf](https://github.com/junegunn/fzf/wiki/Configuring-shell-key-bindings#ctrl-r). `fzf` adalah fuzzy finder serbaguna yang bisa dipakai dengan banyak perintah. Di sini, tool itu dipakai untuk mencocokkan riwayat secara fuzzy dan menyajikan hasilnya dengan praktis dan enak dilihat.

Trik keren lain terkait riwayat yang sangat saya sukai adalah **autosuggestion berbasis riwayat**. Fitur ini, yang pertama kali diperkenalkan oleh shell [fish](https://fishshell.com/), secara dinamis melengkapi perintah shell saat ini dengan perintah terakhir yang pernah Anda ketik dan punya awalan yang sama. Fitur ini bisa diaktifkan di [zsh](https://github.com/zsh-users/zsh-autosuggestions) dan membuat shell Anda jauh lebih nyaman dipakai.

Anda bisa mengubah perilaku riwayat shell, misalnya supaya perintah yang diawali spasi tidak dicatat. Ini praktis saat Anda mengetik perintah yang memuat password atau informasi sensitif lain. Caranya, tambahkan `HISTCONTROL=ignorespace` ke `.bashrc` atau `setopt HIST_IGNORE_SPACE` ke `.zshrc`. Jika lupa menambahkan spasi di awal, Anda selalu bisa menghapus entrinya secara manual dengan mengedit `.bash_history` atau `.zsh_history`.

## Navigasi Direktori

Sejauh ini, kita menganggap Anda sudah berada di tempat yang tepat untuk melakukan semua ini. Namun, bagaimana cara berpindah direktori dengan cepat? Ada banyak cara sederhana, seperti menulis alias shell atau membuat symlink dengan [ln -s](https://www.man7.org/linux/man-pages/man1/ln.1.html), tetapi kenyataannya developer sudah menemukan solusi yang cukup cerdas dan canggih.

Sesuai tema kursus ini, Anda sering ingin mengoptimalkan untuk kasus yang umum. Berkas dan direktori yang sering dan/atau baru saja dipakai bisa ditemukan lewat tool seperti [`fasd`](https://github.com/clvv/fasd) dan [`autojump`](https://github.com/wting/autojump). Fasd memeringkat berkas dan direktori berdasarkan [_frecency_](https://web.archive.org/web/20210421120120/https://developer.mozilla.org/en-US/docs/Mozilla/Tech/Places/Frecency_algorithm), yaitu gabungan _frequency_ (seberapa sering) dan _recency_ (seberapa baru). Secara default, `fasd` menambahkan perintah `z` yang bisa dipakai untuk cepat melakukan `cd` dengan substring dari direktori yang _frecent_. Misalnya, jika Anda sering membuka `/home/user/files/cool_project`, cukup gunakan `z cool` untuk melompat ke sana. Dengan autojump, perpindahan yang sama bisa dilakukan dengan `j cool`.

Ada tool yang lebih kompleks untuk cepat memperoleh gambaran struktur direktori: [`tree`](https://linux.die.net/man/1/tree), [`broot`](https://github.com/Canop/broot), atau bahkan file manager lengkap seperti [`nnn`](https://github.com/jarun/nnn) atau [`ranger`](https://github.com/ranger/ranger).

<a id="exercises"></a>
# Latihan

1. Baca [`man ls`](https://www.man7.org/linux/man-pages/man1/ls.1.html) dan tulis perintah `ls` yang menampilkan daftar berkas dengan ketentuan berikut

    - Menyertakan semua berkas, termasuk yang tersembunyi
    - Ukuran ditampilkan dalam format yang mudah dibaca manusia (misalnya 454M, bukan 454279954)
    - Berkas diurutkan dari yang terbaru
    - Output berwarna

    Contoh output-nya seperti ini

    ```
    -rw-r--r--   1 user group 1.1M Jan 14 09:53 baz
    drwxr-xr-x   5 user group  160 Jan 14 09:53 .
    -rw-r--r--   1 user group  514 Jan 14 06:42 bar
    -rw-r--r--   1 user group 106M Jan 13 12:12 foo
    drwx------+ 47 user group 1.5K Jan 12 18:08 ..
    ```

{% comment %}
ls -lath --color=auto
{% endcomment %}

1. Tulis fungsi bash `marco` dan `polo` yang melakukan hal berikut. Setiap kali Anda menjalankan `marco`, direktori kerja saat ini harus disimpan dengan suatu cara; lalu saat Anda menjalankan `polo`, di direktori mana pun Anda berada, `polo` harus membawa Anda dengan `cd` kembali ke direktori tempat `marco` dijalankan. Supaya mudah di-debug, Anda bisa menulis kodenya di berkas `marco.sh` dan memuat (ulang) definisinya ke shell dengan menjalankan `source marco.sh`.

{% comment %}
marco() {
    export MARCO=$(pwd)
}

polo() {
    cd "$MARCO"
}
{% endcomment %}

1. Misalkan Anda punya perintah yang jarang gagal. Untuk men-debug-nya, Anda perlu menangkap output-nya, tetapi menunggu sampai gagal bisa memakan waktu. Tulis skrip bash yang menjalankan skrip berikut sampai gagal, menangkap stream standard output dan error-nya ke berkas, lalu menampilkan semuanya di akhir. Nilai tambahan jika Anda juga bisa melaporkan berapa kali skrip itu dijalankan sampai gagal.

    ```bash
    #!/usr/bin/env bash

    n=$(( RANDOM % 100 ))

    if [[ n -eq 42 ]]; then
       echo "Something went wrong"
       >&2 echo "The error was using magic numbers"
       exit 1
    fi

    echo "Everything went according to plan"
    ```

{% comment %}
#!/usr/bin/env bash

count=0
until [[ "$?" -ne 0 ]];
do
  count=$((count+1))
  ./random.sh &> out.txt
done

echo "found error after $count runs"
cat out.txt
{% endcomment %}

1. Seperti dibahas di kuliah, `-exec` milik `find` bisa sangat ampuh untuk melakukan operasi atas berkas yang dicari. Namun, bagaimana jika kita ingin melakukan sesuatu dengan **semua** berkas, misalnya membuat berkas zip? Seperti yang sudah Anda lihat, perintah menerima input dari argumen maupun STDIN. Saat menghubungkan perintah dengan pipe, kita menghubungkan STDOUT ke STDIN, tetapi beberapa perintah seperti `tar` menerima input dari argumen. Untuk menjembataninya, ada perintah [`xargs`](https://www.man7.org/linux/man-pages/man1/xargs.1.html), yang menjalankan sebuah perintah dengan STDIN sebagai argumennya. Misalnya, `ls | xargs rm` akan menghapus berkas di direktori saat ini.

    Tugas Anda adalah menulis perintah yang secara rekursif mencari semua berkas HTML di folder dan membuat zip darinya. Perhatikan bahwa perintah Anda harus tetap berfungsi meskipun nama berkasnya memuat spasi (petunjuk: periksa flag `-d` untuk `xargs`).
    {% comment %}
    find . -type f -name "*.html" | xargs -d '\n'  tar -cvzf archive.tar.gz
    {% endcomment %}

    Jika Anda memakai macOS, perhatikan bahwa `find` BSD bawaan berbeda dengan yang ada di [GNU coreutils](https://en.wikipedia.org/wiki/List_of_GNU_Core_Utilities_commands). Anda bisa memakai `-print0` pada `find` dan flag `-0` pada `xargs`. Sebagai pengguna macOS, ketahuilah bahwa utilitas command-line bawaan macOS mungkin berbeda dengan padanan GNU-nya; jika mau, Anda bisa memasang versi GNU dengan [memakai brew](https://formulae.brew.sh/formula/coreutils).

1. (Lanjutan) Tulis perintah atau skrip untuk mencari secara rekursif berkas yang paling baru diubah di sebuah direktori. Secara lebih umum, bisakah Anda menampilkan semua berkas berdasarkan yang terbaru?
