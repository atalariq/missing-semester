---
layout: lecture-id
title: "Gambaran Kursus + Pengantar Shell"
description: >
  Pelajari alasan kelas ini diadakan dan mulai memakai shell.
thumbnail: /static/assets/thumbnails/2026/lec1.png
date: 2026-01-12
ready: true
video:
  aspect: 56.25
  id: MSgoeuMqUmU
lang: id
permalink: /id/2026/course-shell/
---

# Siapa kami?

Kelas ini diajar bersama oleh [Anish](https://anish.io/), [Jon](https://thesquareplanet.com/), dan [Jose](http://josejg.com/). Kami semua alumni MIT yang memulai kelas IAP MIT ini ketika masih mahasiswa. Anda bisa menghubungi kami bertiga lewat [missing-semester@mit.edu](mailto:missing-semester@mit.edu).

Kami tidak dibayar untuk mengajar kelas ini dan sama sekali tidak mencari uang darinya. Semua [materi kursus](https://missing.csail.mit.edu/) dan [rekaman kuliah](https://www.youtube.com/@MissingSemester) kami sediakan gratis di internet. Jika ingin mendukung kami, cara terbaiknya adalah memberi tahu orang lain tentang kelas ini. Jika Anda mewakili perusahaan, universitas, atau organisasi lain yang memakai materi ini untuk kelompok yang lebih besar, silakan kirimkan cerita pengalaman/testimoni lewat email supaya kami ikut mengetahuinya :)

# Motivasi

Sebagai ilmuwan komputer, kita tahu bahwa komputer sangat cocok untuk membantu tugas yang berulang. Namun, kita terlalu sering lupa bahwa hal ini berlaku juga untuk cara kita _memakai_ komputer, bukan hanya untuk komputasi yang dijalankan program kita. Ada begitu banyak tool yang siap pakai untuk membuat kita lebih produktif dan mampu menyelesaikan masalah yang lebih kompleks dalam pekerjaan apa pun yang melibatkan komputer. Sayangnya, banyak dari kita hanya memanfaatkan sebagian kecilnya; kita hafal beberapa mantra secukupnya untuk bertahan, lalu asal menyalin-tempel perintah dari internet saat menemui jalan buntu.

Kelas ini adalah upaya untuk [mengatasi hal itu](/about/).

Kami ingin mengajarkan cara memaksimalkan tool yang sudah Anda kenal, menunjukkan tool baru untuk melengkapi perkakas Anda, dan semoga menumbuhkan semangat untuk menjelajahi (dan mungkin membuat) lebih banyak tool sendiri. Menurut kami, inilah semester yang hilang dari sebagian besar kurikulum Ilmu Komputer.

# Struktur kelas

Kelas tanpa kredit ini terdiri dari sembilan kuliah berdurasi 1 jam, masing-masing membahas [topik tertentu](/2026/). Sebagian besar kuliah berdiri sendiri, tetapi seiring berjalannya semester kami menganggap Anda sudah memahami isi kuliah sebelumnya. Catatan kuliah tersedia daring, tetapi mungkin ada materi di kelas (misalnya demo) yang tidak tercantum di catatan. Seperti tahun-tahun sebelumnya, kami akan merekam kuliah dan mengunggahnya [ke internet](https://www.youtube.com/@MissingSemester).

Kami berusaha membahas banyak hal hanya dalam beberapa kuliah 1 jam, jadi kuliahnya cukup padat. Supaya Anda sempat mendalami materinya dengan kecepatan sendiri, setiap kuliah disertai latihan yang memandu Anda melalui poin-poin utamanya. Kami tidak mengadakan office hours khusus, tetapi silakan bertanya di [OSSU Discord](https://ossu.dev/#community), di `#missing-semester-forum`, atau kirim email ke [missing-semester@mit.edu](mailto:missing-semester@mit.edu).

Karena waktunya terbatas, kami tidak bisa membahas semua tool sedalam kelas penuh. Jika memungkinkan, kami akan menunjukkan sumber untuk mendalami sebuah tool atau topik. Namun, jika ada yang sangat menarik minat Anda, jangan ragu menghubungi kami untuk meminta petunjuk!

Terakhir, jika Anda punya masukan tentang kelas ini, kirimkan lewat email ke [missing-semester@mit.edu](mailto:missing-semester@mit.edu).

# Topik 1: The Shell

{% comment %}
lecturer: Jon
{% endcomment %}

## Apa itu shell?

Saat ini komputer punya berbagai antarmuka untuk menerima perintah: antarmuka grafis yang menawan, antarmuka suara, AR/VR, dan yang terbaru: LLM. Semuanya bagus untuk 80% kebutuhan, tetapi sering kali pada dasarnya membatasi apa yang bisa Anda lakukan — Anda tidak bisa menekan tombol yang tidak ada atau memberi perintah suara yang belum diprogram. Untuk memanfaatkan sepenuhnya tool di komputer Anda, kita harus kembali ke cara lama dan turun ke antarmuka teks: Shell.

Hampir semua platform yang bisa Anda temui punya shell dalam suatu bentuk, dan banyak di antaranya menyediakan beberapa pilihan shell. Detailnya mungkin berbeda, tetapi intinya kurang lebih sama: shell memungkinkan Anda menjalankan program, memberinya input, dan memeriksa output-nya secara semi-terstruktur.

Untuk membuka _prompt_ shell (tempat mengetik perintah), Anda perlu _terminal_, yaitu antarmuka visual untuk shell. Perangkat Anda mungkin sudah dilengkapi terminal, dan jika belum, memasangnya cukup mudah:

- **Linux:** Tekan `Ctrl + Alt + T` (berfungsi di sebagian besar distribusi). Atau cari "Terminal" di menu aplikasi.
- **Windows:** Tekan `Win + R`, ketik `cmd` atau `powershell`, lalu tekan Enter. Atau cari "Terminal" atau "Command Prompt" di menu Start.
- **macOS:** Tekan `Cmd + Space` untuk membuka Spotlight, ketik "Terminal", lalu tekan Enter. Atau cari di Applications → Utilities → Terminal.

Di Linux dan macOS, langkah ini biasanya membuka Bourne Again SHell, atau disingkat "bash". Bash adalah salah satu shell yang paling banyak dipakai, dan sintaksnya mirip dengan banyak shell lain. Di Windows, Anda akan disambut shell "batch" atau "powershell", tergantung perintah yang Anda jalankan. Keduanya khusus Windows dan bukan fokus kelas ini, meskipun sebagian besar yang kami ajarkan punya padanannya di sana. Sebagai gantinya, gunakan [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/) atau mesin virtual Linux.

Ada juga shell lain, sering kali dengan banyak perbaikan kenyamanan dibandingkan bash (fish dan zsh termasuk yang paling umum). Meskipun sangat populer (semua pengajar memakai salah satunya), keberadaannya tidak seluas bash dan konsepnya banyak yang sama, jadi kita tidak akan berfokus pada shell-shell itu di kuliah ini.

## Mengapa Anda perlu peduli?

Shell tidak hanya (biasanya) jauh lebih cepat daripada mengklik ke sana kemari, tetapi juga punya daya ungkap yang sulit ditemukan di satu program grafis mana pun. Seperti yang akan kita lihat, shell memungkinkan Anda _menggabungkan_ program secara kreatif untuk mengotomatiskan hampir semua tugas.

Menguasai shell juga sangat berguna untuk menjelajahi dunia software open-source (yang petunjuk instalasinya sering memerlukan shell), membangun continuous integration untuk proyek Anda (seperti dijelaskan di [kuliah Code Quality](/2026/code-quality/)), dan men-debug error ketika program lain gagal.

## Bernavigasi di shell

Saat terminal dibuka, Anda akan melihat _prompt_ yang sering kali tampak seperti ini:

```console
missing:~$
```

Inilah antarmuka teks utama shell. Prompt ini memberi tahu bahwa Anda berada di mesin `missing` dan bahwa "current working directory", yaitu tempat Anda berada sekarang, adalah `~` (singkatan dari "home"). Tanda `$` berarti Anda bukan pengguna root (akan dibahas nanti). Di prompt ini Anda bisa mengetik _perintah_, yang kemudian ditafsirkan oleh shell. Perintah paling dasar adalah menjalankan sebuah program:

```console
missing:~$ date
Fri 10 Jan 2020 11:49:31 AM EST
missing:~$
```

Di sini kita menjalankan program `date` yang (tidak mengherankan) menampilkan tanggal dan waktu saat ini. Setelah itu, shell menunggu perintah berikutnya. Kita juga bisa menjalankan perintah dengan _argumen_:

```console
missing:~$ echo hello
hello
```

Dalam contoh ini, kita meminta shell menjalankan program `echo` dengan argumen `hello`. Program `echo` hanya menampilkan argumennya. Shell mem-parse perintah dengan memecahnya berdasarkan spasi, lalu menjalankan program yang disebut oleh kata pertama dan memberikan setiap kata berikutnya sebagai argumen yang bisa diakses program itu. Jika ingin memberikan argumen yang memuat spasi atau karakter khusus lain (misalnya direktori bernama "My Photos"), Anda bisa mengapit argumen dengan `'` atau `"` (`"My Photos"`), atau meng-escape karakter yang bersangkutan saja dengan `\` (`My\ Photos`).

Mungkin perintah terpenting bagi pemula adalah `man`, singkatan dari "manual". Program `man` antara lain memungkinkan Anda mencari informasi tentang perintah apa pun di sistem Anda. Misalnya, `man date` menjelaskan apa itu `date` dan semua argumen yang bisa mengubah perilakunya. Biasanya Anda juga bisa memperoleh bantuan versi singkat dengan memberikan argumen `--help` ke sebagian besar perintah.

> Pertimbangkan untuk memasang dan memakai [`tldr`](https://tldr.sh/) sebagai pelengkap `man`, karena tool ini langsung menampilkan contoh pemakaian yang umum di terminal. LLM juga biasanya sangat pandai menjelaskan cara kerja perintah dan cara memanggilnya untuk mencapai tujuan Anda.

Setelah `man`, perintah terpenting untuk dipelajari adalah `cd`, atau "change directory". Perintah ini sebenarnya bawaan shell dan bukan program terpisah (artinya, `which cd` akan menampilkan "no cd found"). Berikan sebuah path, dan path itu menjadi current working directory Anda. Working directory juga terlihat di prompt shell:

```console
missing:~$ cd /bin
missing:/bin$ cd /
missing:/$ cd ~
missing:~$
```

> Shell dilengkapi auto-completion, jadi Anda sering bisa melengkapi path lebih cepat dengan menekan `<TAB>`!

Banyak perintah bekerja pada current working directory jika tidak ada hal lain yang ditentukan. Kapan pun ragu sedang berada di mana, jalankan `pwd` atau tampilkan environment variable `$PWD` (dengan `echo $PWD`). Keduanya menghasilkan current working directory.

Current working directory juga berguna karena memungkinkan kita memakai path _relatif_. Semua path sejauh ini adalah path _absolut_ --- diawali `/` dan memuat semua direktori yang dilalui untuk mencapai suatu lokasi dari root sistem berkas (`/`). Dalam praktiknya, Anda lebih sering memakai path relatif; disebut begitu karena relatif terhadap current working directory. Pada path relatif (apa pun yang _tidak_ diawali `/`), komponen pertama dicari di current working directory, lalu komponen berikutnya ditelusuri seperti biasa. Contohnya:

```console
missing:~$ cd /
missing:/$ cd bin
missing:/bin$
```

Ada juga dua komponen "khusus" di setiap direktori: `.` dan `..`. `.` adalah "direktori ini" dan `..` adalah "direktori induk". Jadi:

```console
missing:~$ cd /
missing:/$ cd bin/../bin/../bin/././../bin/..
missing:/$
```

Path absolut dan relatif biasanya bisa dipertukarkan untuk argumen perintah apa pun. Saat memakai path relatif, ingat saja apa current working directory Anda!

> Pertimbangkan untuk memasang dan memakai [`zoxide`](https://github.com/ajeetdsouza/zoxide) untuk mempercepat `cd` Anda --- `z` mengingat path yang sering Anda kunjungi sehingga bisa diakses dengan lebih sedikit ketikan.

## Apa saja yang tersedia di shell?

Bagaimana shell bisa menemukan program seperti `date` atau `echo`? Ketika diminta menjalankan perintah, shell memeriksa _environment variable_ bernama `$PATH`, yang mencantumkan direktori mana saja yang harus dicari:

```console
missing:~$ echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
missing:~$ which echo
/bin/echo
missing:~$ /bin/echo $PATH
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Ketika kita menjalankan perintah `echo`, shell tahu bahwa ia harus menjalankan program `echo`, lalu mencari berkas dengan nama itu di daftar direktori yang dipisahkan `:` dalam `$PATH`. Jika ditemukan, berkas itu dijalankan (dengan asumsi berkasnya _executable_; akan dibahas nanti). Kita bisa mengetahui berkas mana yang dijalankan untuk suatu nama program dengan program `which`. Kita juga bisa menjalankan berkas tanpa memakai `$PATH` sama sekali dengan memberikan _path_ ke berkas yang ingin dijalankan.

Dari sini juga terlihat cara mengetahui _semua_ program yang bisa kita jalankan di shell: tampilkan isi semua direktori di `$PATH`. Caranya, berikan path sebuah direktori ke program `ls`, yang menampilkan daftar berkas:

```console
missing:~$ ls /bin
```

> Pertimbangkan untuk memasang dan memakai [`eza`](https://eza.rocks/) sebagai `ls` yang lebih ramah pengguna.

Di sebagian besar komputer, perintah ini menampilkan _banyak sekali_ program, tetapi di sini kita hanya berfokus pada beberapa yang terpenting. Pertama, yang sederhana:

- `cat file`, menampilkan isi `file`.
- `sort file`, menampilkan baris-baris `file` secara terurut.
- `uniq file`, menghilangkan baris duplikat yang berurutan dari `file`.
- `head file` dan `tail file`, masing-masing menampilkan beberapa baris pertama dan terakhir dari `file`.

> Pertimbangkan untuk memasang dan memakai [`bat`](https://github.com/sharkdp/bat) sebagai pengganti `cat` untuk mendapatkan syntax highlighting dan scrolling.

Ada juga `grep pattern file`, yang menemukan baris yang cocok dengan `pattern` di `file`. Yang satu ini perlu sedikit perhatian lebih karena _sangat_ berguna dan fiturnya lebih banyak dari yang mungkin Anda kira. `pattern` sebenarnya adalah _regular expression_ yang bisa menyatakan pola sangat kompleks --- kita akan [membahasnya](/2026/code-quality/#regular-expressions) di kuliah code quality. Anda juga bisa menyebutkan direktori sebagai pengganti berkas (atau tidak menyebutkannya untuk `.`) dan memberikan `-r` untuk mencari secara rekursif di semua berkas dalam direktori itu.

> Pertimbangkan untuk memasang dan memakai [`ripgrep`](https://github.com/BurntSushi/ripgrep) sebagai pengganti `grep`: lebih cepat dan lebih ramah pengguna (tetapi kurang portabel). Secara default, `ripgrep` juga mencari secara rekursif di current working directory!

Ada juga beberapa tool yang sangat berguna dengan antarmuka sedikit lebih rumit. Yang pertama adalah `sed`, editor berkas yang dikendalikan lewat program. Tool ini punya bahasa pemrograman sendiri untuk mengedit berkas secara otomatis, tetapi pemakaian yang paling umum adalah:

```console
missing:~$ sed -i 's/pattern/replacement/g' file
```

Perintah ini mengganti semua kemunculan `pattern` dengan `replacement` di `file`. `-i` menandakan bahwa penggantian dilakukan langsung di berkasnya (bukan membiarkan `file` tetap dan menampilkan hasil penggantiannya). `s/` adalah cara menyatakan dalam bahasa pemrograman sed bahwa kita ingin melakukan substitusi. Tanda `/` memisahkan pola dari penggantinya. Terakhir, `/g` berarti kita ingin mengganti _semua_ kemunculan di setiap baris, bukan hanya yang pertama. Seperti pada `grep`, `pattern` di sini adalah regular expression, sehingga daya ungkapnya sangat besar. Substitusi dengan regular expression juga memungkinkan `replacement` merujuk ke bagian pola yang cocok; contohnya akan segera kita lihat.

Berikutnya ada `find`, yang memungkinkan Anda mencari (secara rekursif) berkas yang memenuhi kondisi tertentu. Contohnya:

```console
missing:~$ find ~/Downloads -type f -name "*.zip" -mtime +30
```

Mencari berkas ZIP di direktori unduhan yang berumur lebih dari 30 hari.

```console
missing:~$ find ~ -type f -size +100M -exec ls -lh {} \;
```

Mencari berkas yang lebih besar dari 100M di direktori home Anda lalu menampilkan daftarnya. Perhatikan bahwa `-exec` menerima sebuah _perintah_ yang diakhiri `;` yang berdiri sendiri (dan perlu di-escape seperti spasi), dan `find` mengganti `{}` dengan path setiap berkas yang cocok.

```console
missing:~$ find . -name "*.py" -exec grep -l "TODO" {} \;
```

Mencari semua berkas `.py` yang memuat TODO.

Sintaks `find` bisa terasa agak menakutkan, tetapi semoga contoh ini memberi gambaran betapa bergunanya program ini!

> Pertimbangkan untuk memasang dan memakai [`fd`](https://github.com/sharkdp/fd) sebagai pengganti `find` yang lebih ramah pengguna (tetapi kurang portabel!).

Berikutnya ada `awk`, yang seperti `sed` juga punya bahasa pemrograman sendiri. Jika `sed` dibuat untuk mengedit berkas, `awk` dibuat untuk mem-parse-nya. Sejauh ini, pemakaian `awk` yang paling umum adalah untuk berkas data dengan sintaks teratur (seperti berkas CSV) ketika Anda hanya ingin mengambil bagian tertentu dari setiap record (yaitu setiap baris):

```console
missing:~$ awk '{print $2}' file
```

Menampilkan kolom kedua yang dipisahkan spasi dari setiap baris `file`. Jika ditambahkan `-F,`, yang ditampilkan adalah kolom kedua yang dipisahkan koma. `awk` bisa melakukan jauh lebih banyak --- memfilter baris, menghitung agregat, dan lainnya --- cicipi di bagian latihan.

Dengan menggabungkan tool-tool ini, kita bisa melakukan hal canggih seperti:

```console
missing:~$ ssh myserver 'journalctl -u sshd -b-1 | grep "Disconnected from"' \
  | sed -E 's/.*Disconnected from .* user (.*) [^ ]+ port.*/\1/' \
  | sort | uniq -c \
  | sort -nk1,1 | tail -n10 \
  | awk '{print $2}' | paste -sd,
postgres,mysql,oracle,dell,ubuntu,inspur,test,admin,user,root
```

Perintah ini mengambil log SSH dari server jarak jauh (`ssh` akan dibahas lebih lanjut di kuliah berikutnya), mencari pesan disconnect, mengambil username dari setiap pesan itu, lalu menampilkan 10 username teratas yang dipisahkan koma. Semuanya dalam satu perintah! Membedah tiap langkahnya kami serahkan sebagai latihan.

## Bahasa shell (bash)

Contoh tadi memperkenalkan konsep baru: pipe (`|`). Pipe merangkai output satu program dengan input program lain. Ini bisa dilakukan karena sebagian besar program command-line bekerja pada "standard input"-nya (biasanya berisi apa yang Anda ketik) jika tidak diberi argumen `file`. `|` mengambil "standard output" (yang biasanya ditampilkan di terminal) dari program sebelum `|` dan menjadikannya standard input program setelah `|`. Dengan begitu, Anda bisa _merangkai_ program shell, dan inilah salah satu alasan shell menjadi lingkungan kerja yang sangat produktif!

Bahkan, sebagian besar shell mengimplementasikan bahasa pemrograman lengkap (seperti bash), sama halnya dengan Python atau Ruby. Ada variabel, kondisional, loop, dan fungsi. Saat menjalankan perintah di shell, Anda sebenarnya sedang menulis sepotong kecil kode yang ditafsirkan shell. Kami tidak akan mengajarkan seluruh bash hari ini, tetapi beberapa bagiannya akan sangat berguna:

Pertama, redirect: `>file` memungkinkan Anda mengambil standard output sebuah program dan menulisnya ke `file`, bukan ke terminal. Hasilnya jadi lebih mudah dianalisis belakangan. `>>file` menambahkan ke akhir `file`, bukan menimpanya. Ada juga `<file`, yang meminta shell membaca dari `file`, bukan dari keyboard, sebagai standard input program.

> Ini saat yang tepat untuk menyebut program `tee`. `tee` menampilkan standard input ke standard output (sama seperti `cat`!), tetapi _juga_ menulisnya ke berkas. Jadi `verbose cmd | tee verbose.log | grep CRITICAL` menyimpan log verbose lengkap ke berkas sambil menjaga terminal Anda tetap bersih!

Berikutnya, kondisional: `if command1; then command2; command3; fi` menjalankan `command1`, dan jika tidak menghasilkan error, menjalankan `command2` dan `command3`. Anda juga bisa menambahkan cabang `else`. Perintah yang paling umum dipakai sebagai `command1` adalah `test`, sering disingkat menjadi `[`, yang memungkinkan Anda mengevaluasi kondisi seperti "apakah berkas ini ada" (`test -f file` / `[ -f file ]`) atau "apakah string ini sama dengan string itu" (`[ "$var" = "string" ]`). Di bash ada juga `[[ ]]`, versi bawaan `test` yang "lebih aman" karena perilaku anehnya terkait tanda kutip lebih sedikit.

Bash juga punya dua bentuk loop, `while` dan `for`. `while command1; do
command2; command3; done` bekerja seperti perintah `if` yang setara, tetapi mengulang semuanya terus-menerus selama `command1` tidak menghasilkan error. `for varname in a b c d; do
command; done` menjalankan `command` empat kali, masing-masing dengan `$varname` diisi `a`, `b`, `c`, dan `d`. Alih-alih menuliskan daftarnya satu per satu, Anda akan sering memakai "command substitution", misalnya:

```bash
for i in $(seq 1 10); do
```

Ini menjalankan perintah `seq 1 10` (yang menampilkan angka 1 sampai 10, termasuk 10), lalu mengganti seluruh `$()` dengan output perintah itu, sehingga Anda mendapat loop for dengan 10 iterasi. Di kode lama kadang Anda melihat backtick (seperti ``for i in `seq 1 10`; do``) sebagai pengganti `$()`, tetapi sebaiknya selalu utamakan bentuk `$()` karena bisa disarangkan.

Meskipun Anda _bisa_ menulis skrip shell panjang langsung di prompt, biasanya lebih baik menulisnya di berkas `.sh`. Misalnya, skrip berikut menjalankan sebuah program berulang kali sampai gagal dan hanya menampilkan output dari eksekusi yang gagal, sambil membebani CPU di latar belakang (berguna misalnya untuk mereproduksi flaky test):

```bash
#!/bin/bash
set -euo pipefail

# Start CPU stress in background
stress --cpu 8 &
STRESS_PID=$!

# Setup log file
LOGFILE="test_runs_$(date +%s).log"
echo "Logging to $LOGFILE"

# Run tests until one fails
RUN=1
while cargo test my_test > "$LOGFILE" 2>&1; do
    echo "Run $RUN passed"
    ((RUN++))
done

# Cleanup and report
kill $STRESS_PID
echo "Test failed on run $RUN"
echo "Last 20 lines of output:"
tail -n 20 "$LOGFILE"
echo "Full log: $LOGFILE"
```

Ada beberapa hal baru di sini yang saya sarankan untuk Anda dalami, karena sangat berguna untuk menyusun perintah shell: background job (`&`) untuk menjalankan program secara konkuren, [redirection shell](https://www.gnu.org/software/bash/manual/html_node/Redirections.html) yang lebih rumit, dan [arithmetic expansion](https://www.gnu.org/software/bash/manual/html_node/Arithmetic-Expansion.html).

Dua baris pertama program ini layak diperhatikan sejenak. Yang pertama adalah "shebang" -- Anda juga akan menemukannya di awal berkas selain skrip shell. Ketika berkas yang diawali mantra ajaib `#!/path` dieksekusi, shell memulai program di `/path` dan memberinya isi berkas itu sebagai input. Untuk skrip shell, artinya isi skrip diberikan ke `/bin/bash`, tetapi Anda juga bisa menulis skrip Python dengan baris shebang `/usr/bin/python`!

Baris kedua membuat bash "lebih ketat" dan mengurangi sejumlah jebakan saat menulis skrip shell. `set` menerima banyak sekali argumen, tetapi singkatnya: `-e` membuat skrip langsung keluar jika ada perintah yang gagal; `-u` membuat skrip crash ketika memakai variabel yang belum didefinisikan, bukan sekadar menganggapnya string kosong; dan `-o
pipefail` membuat skrip juga langsung keluar jika ada program dalam rangkaian `|` yang gagal.

> Pemrograman shell adalah topik yang dalam, seperti bahasa pemrograman mana pun, tetapi waspadalah: jebakan di bash luar biasa banyak, sampai ada [lebih dari satu](https://tldp.org/LDP/abs/html/gotchas.html) situs web khusus yang [mendaftarnya](https://mywiki.wooledge.org/BashPitfalls). Saya sangat menyarankan sering-sering memakai [shellcheck](https://www.shellcheck.net/) saat menulis skrip. LLM juga sangat baik dalam menulis dan men-debug skrip shell, serta menerjemahkannya ke bahasa pemrograman "sungguhan" (seperti Python) ketika skripnya sudah terlalu besar untuk bash (100+ baris).

# Langkah selanjutnya

Sampai di sini, Anda sudah cukup mengenal shell untuk menyelesaikan tugas dasar. Anda seharusnya bisa berpindah direktori untuk menemukan berkas yang dicari dan memakai fungsi dasar sebagian besar program. Di kuliah berikutnya, kita akan membahas cara melakukan dan mengotomatiskan tugas yang lebih kompleks dengan shell dan berbagai program command-line yang praktis.

# Latihan

Semua kuliah di kursus ini disertai serangkaian latihan. Ada yang memberi tugas spesifik, ada juga yang terbuka, seperti "coba pakai program X dan Y". Kami sangat menyarankan Anda mencobanya.

Kami tidak menulis solusi untuk latihan-latihan ini. Jika menemui jalan buntu, silakan bertanya di `#missing-semester-forum` di [Discord](https://ossu.dev/#community) atau kirim email yang menjelaskan apa saja yang sudah Anda coba, dan kami akan berusaha membantu. Latihan ini mungkin juga cocok sebagai prompt awal percakapan dengan LLM untuk mendalami topiknya secara interaktif. Nilai sebenarnya dari latihan ini ada pada proses menemukan jawabannya, bukan jawabannya. Kami mendorong Anda mengikuti rasa ingin tahu dan bertanya "mengapa" selama mengerjakannya, bukan sekadar mencari jalan tercepat menuju solusi.

1. Untuk kursus ini, Anda perlu memakai shell Unix seperti Bash atau ZSH. Jika Anda memakai Linux atau macOS, tidak ada hal khusus yang perlu dilakukan. Jika Anda memakai Windows, pastikan Anda tidak menjalankan cmd.exe atau PowerShell; Anda bisa memakai [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/) atau mesin virtual Linux untuk menjalankan tool command-line bergaya Unix. Untuk memastikan shell-nya sudah tepat, coba perintah `echo $SHELL`. Jika hasilnya seperti `/bin/bash` atau `/usr/bin/zsh`, berarti program yang Anda jalankan sudah benar.

1. Apa kegunaan flag `-l` pada `ls`? Jalankan `ls -l /` dan perhatikan output-nya. Apa arti 10 karakter pertama di setiap baris? (Petunjuk: `man ls`)

1. Pada perintah `find ~/Downloads -type f -name "*.zip" -mtime +30`, `*.zip` adalah sebuah "glob". Apa itu glob? Buat direktori percobaan berisi beberapa berkas dan bereksperimenlah dengan pola seperti `ls *.txt`, `ls file?.txt`, dan `ls {a,b,c}.txt`. Lihat [Pattern Matching](https://www.gnu.org/software/bash/manual/html_node/Pattern-Matching.html) di manual Bash.

1. Apa perbedaan antara `'single quotes'`, `"double quotes"`, dan `$'ANSI quotes'`? Tulis perintah yang meng-echo string berisi `$` literal, `!`, dan karakter newline. Lihat [Quoting](https://www.gnu.org/software/bash/manual/html_node/Quoting.html).

1. Shell punya tiga stream standar: stdin (0), stdout (1), dan stderr (2). Jalankan `ls /nonexistent /tmp`, lalu alihkan stdout ke satu berkas dan stderr ke berkas lain. Bagaimana cara mengalihkan keduanya ke berkas yang sama? Lihat [Redirections](https://www.gnu.org/software/bash/manual/html_node/Redirections.html).

1. `$?` menyimpan exit status perintah terakhir (0 = berhasil). `&&` menjalankan perintah berikutnya hanya jika perintah sebelumnya berhasil; `||` menjalankannya hanya jika perintah sebelumnya gagal. Tulis perintah satu baris yang membuat `/tmp/mydir` hanya jika direktori itu belum ada. Lihat [Exit Status](https://www.gnu.org/software/bash/manual/html_node/Exit-Status.html).

1. Mengapa `cd` harus menjadi bagian bawaan shell, bukan program tersendiri? (Petunjuk: pikirkan apa yang bisa dan tidak bisa dipengaruhi proses anak pada proses induknya.)

1. Tulis skrip yang menerima nama berkas sebagai argumen (`$1`) dan memeriksa apakah berkas itu ada dengan `test -f` atau `[ -f ... ]`. Skrip harus menampilkan pesan berbeda tergantung ada tidaknya berkas. Lihat [Bash Conditional Expressions](https://www.gnu.org/software/bash/manual/html_node/Bash-Conditional-Expressions.html).

1. Simpan skrip dari latihan sebelumnya ke sebuah berkas (misalnya `check.sh`). Coba jalankan dengan `./check.sh somefile`. Apa yang terjadi? Sekarang jalankan `chmod +x check.sh` dan coba lagi. Mengapa langkah ini diperlukan? (Petunjuk: lihat `ls -l check.sh` sebelum dan sesudah `chmod`.)

1. Apa yang terjadi jika Anda menambahkan `-x` ke flag `set` di sebuah skrip? Coba dengan skrip sederhana dan amati output-nya. Lihat [The Set Builtin](https://www.gnu.org/software/bash/manual/html_node/The-Set-Builtin.html).

1. Tulis perintah yang menyalin sebuah berkas menjadi backup dengan tanggal hari ini di namanya (misalnya `notes.txt` → `notes_2026-01-12.txt`). (Petunjuk: `$(date
    +%Y-%m-%d)`). Lihat [Command Substitution](https://www.gnu.org/software/bash/manual/html_node/Command-Substitution.html).

1. Ubah skrip flaky test dari kuliah supaya menerima perintah test sebagai argumen, bukan menuliskan `cargo test my_test` secara hardcode. (Petunjuk: `$1` atau `$@`). Lihat [Special Parameters](https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html).

1. Gunakan pipe untuk menemukan 5 ekstensi berkas yang paling banyak di direktori home Anda. (Petunjuk: gabungkan `find`, `grep` atau `sed` atau `awk`, `sort`, `uniq -c`, dan `head`.)

1. `xargs` mengubah baris dari stdin menjadi argumen perintah. Gunakan `find` bersama `xargs` (bukan `find -exec`) untuk menemukan semua berkas `.sh` di sebuah direktori dan menghitung jumlah baris masing-masing dengan `wc -l`. Bonus: buat supaya bisa menangani nama berkas yang memuat spasi. (Petunjuk: `-print0` dan `-0`). Lihat `man
    xargs`.

1. Gunakan `curl` untuk mengambil HTML situs kursus (`https://missing.csail.mit.edu/`), lalu pipe ke `grep` untuk menghitung jumlah kuliah yang tercantum. (Petunjuk: cari pola yang muncul sekali per kuliah; gunakan `curl -s` untuk menyembunyikan output progresnya.)

1. [`jq`](https://jqlang.github.io/jq/) adalah tool ampuh untuk memproses data JSON. Ambil data contoh di `https://microsoftedge.github.io/Demos/json-dummy-data/64KB.json` dengan `curl`, lalu gunakan `jq` untuk mengambil hanya nama orang yang version-nya lebih besar dari 6. (Petunjuk: pipe dulu ke `jq .` untuk melihat strukturnya; lalu coba `jq '.[] | select(...) | .name'`)

1. `awk` bisa memfilter baris berdasarkan nilai kolom dan mengolah output. Misalnya, `awk '$3 ~ /pattern/ {$4=""; print}'` hanya menampilkan baris yang kolom ketiganya cocok dengan `pattern`, tanpa kolom keempat. Tulis perintah `awk` yang hanya menampilkan baris dengan kolom kedua lebih besar dari 100 dan menukar kolom pertama dengan kolom ketiga. Uji dengan: `printf 'a 50 x\nb 150 y\nc 200 z\n'`

1. Bedah pipeline log SSH dari kuliah: apa yang dilakukan setiap langkahnya? Lalu buat sesuatu yang serupa untuk menemukan perintah shell yang paling sering Anda pakai dari `~/.bash_history` (atau `~/.zsh_history`).
