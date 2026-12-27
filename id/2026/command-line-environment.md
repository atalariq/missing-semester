---
layout: lecture-id
title: "Command-line Environment"
description: >
  Pelajari cara kerja program command-line, termasuk stream input/output, environment variable, dan mesin jarak jauh lewat SSH.
thumbnail: /static/assets/thumbnails/2026/lec2.png
date: 2026-01-13
ready: true
video:
  aspect: 56.25
  id: ccBGsPedE9Q
lang: id
permalink: /id/2026/command-line-environment/
---

Seperti dibahas di kuliah sebelumnya, sebagian besar shell bukan sekadar peluncur program lain. Dalam praktiknya, shell menyediakan bahasa pemrograman lengkap dengan banyak pola dan abstraksi umum. Namun, berbeda dengan kebanyakan bahasa pemrograman, segala sesuatu dalam shell scripting dirancang untuk menjalankan program dan membuatnya saling berkomunikasi secara sederhana dan efisien.

Secara khusus, shell scripting sangat terikat pada _konvensi_. Supaya program command line interface (CLI) bisa bekerja dengan baik di lingkungan shell yang lebih luas, ada beberapa pola umum yang harus diikuti. Sekarang kita akan membahas banyak konsep yang diperlukan untuk memahami cara kerja program command-line, serta konvensi yang berlaku di mana-mana tentang cara memakai dan mengonfigurasinya.

# Command-line Interface

Di sebagian besar bahasa pemrograman, menulis fungsi kira-kira tampak seperti ini:

```
def add(x: int, y: int) -> int:
    return x + y
```

Di sini input dan output program terlihat secara eksplisit. Sebaliknya, skrip shell bisa tampak sangat berbeda pada pandangan pertama.

```shell
#!/usr/bin/env bash

if [[ -f $1 ]]; then
    echo "Target file already exists"
    exit 1
else
    if $DEBUG; then
        grep 'error' - | tee $1
    else
        grep 'error' - > $1
    fi
    exit 0
fi
```

Untuk benar-benar memahami apa yang terjadi dalam skrip seperti ini, kita perlu mengenal dulu beberapa konsep yang sering muncul ketika program shell berkomunikasi satu sama lain atau dengan lingkungan shell:

- Arguments
- Streams
- Environment variables
- Return codes
- Signals

## Arguments

Program shell menerima daftar argumen saat dijalankan. Di shell, argumen adalah string biasa, dan program itulah yang menentukan cara menafsirkannya. Misalnya, `ls -l folder/` menjalankan program `/bin/ls` dengan argumen `['-l', 'folder/']`.

Di dalam skrip shell, argumen diakses dengan sintaks khusus. Argumen pertama ada di variabel `$1`, argumen kedua di `$2`, dan seterusnya sampai `$9`. Untuk mengakses semua argumen sebagai daftar, gunakan `$@`, dan untuk mengetahui jumlah argumen, gunakan `$#`. Selain itu, nama program bisa diakses dengan `$0`.

Argumen untuk sebagian besar program terdiri dari campuran _flag_ dan string biasa. Flag bisa dikenali karena diawali satu tanda hubung (`-`) atau dua tanda hubung (`--`). Flag biasanya opsional dan berperan mengubah perilaku program. Misalnya, `ls -l` mengubah cara `ls` memformat output-nya.

Anda akan menjumpai flag bertanda hubung ganda dengan nama panjang seperti `--all`, dan flag bertanda hubung tunggal seperti `-a`, yang biasanya diikuti satu huruf. Opsi yang sama bisa ditulis dalam kedua format: `ls -a` dan `ls --all` setara. Flag bertanda hubung tunggal sering digabung, jadi `ls -l -a` dan `ls -la` juga setara. Urutan flag biasanya juga tidak penting: `ls -la` dan `ls -al` memberi hasil yang sama. Beberapa flag sangat umum, dan setelah makin terbiasa dengan shell Anda akan memakainya secara intuitif (misalnya `--help`, `--verbose`, `--version`).

> Flag adalah contoh pertama yang bagus dari konvensi shell. Bahasa shell tidak mewajibkan program kita memakai `-` atau `--` dengan cara khusus ini. Tidak ada yang mencegah kita menulis program dengan sintaks `myprogram +myoption myfile`, tetapi itu akan membingungkan karena orang mengharapkan tanda hubung.

> Dalam praktiknya, sebagian besar bahasa pemrograman menyediakan library untuk mem-parse flag CLI (misalnya `argparse` di python untuk mem-parse argumen dengan sintaks tanda hubung).

Konvensi umum lain dalam program CLI adalah menerima argumen bertipe sama dalam jumlah yang bervariasi. Jika diberi argumen seperti ini, perintah melakukan operasi yang sama pada setiap argumen.

```shell
mkdir src
mkdir docs
# is equivalent to
mkdir src docs
```

Kemudahan sintaks ini mungkin awalnya tampak tidak perlu, tetapi menjadi sangat berguna jika digabungkan dengan _globbing_. Glob adalah pola khusus yang diekspansi shell sebelum memanggil program.

Misalkan kita ingin menghapus semua berkas .py di folder saat ini secara nonrekursif. Berdasarkan kuliah sebelumnya, kita bisa menjalankan

```shell
for file in $(ls | grep -P '\.py$'); do
    rm "$file"
done
```

Tetapi semua itu bisa diganti dengan `rm *.py` saja!

Saat kita mengetik `rm *.py` di terminal, shell tidak memanggil program `/bin/rm` dengan argumen `['*.py']`. Shell justru mencari berkas di folder saat ini yang cocok dengan pola `*.py`, dengan `*` cocok dengan string apa pun yang terdiri dari nol atau lebih karakter jenis apa pun. Jadi, jika folder kita berisi `main.py` dan `utils.py`, program `rm` menerima argumen `['main.py', 'utils.py']`.

Glob yang paling sering ditemui adalah wildcard `*` (nol atau lebih karakter apa pun), `?` (tepat satu karakter apa pun), dan kurung kurawal. Kurung kurawal `{}` mengekspansi daftar pola yang dipisahkan koma menjadi beberapa argumen.

Dalam praktiknya, glob paling mudah dipahami lewat contoh yang menunjukkan kegunaannya.

```shell
touch folder/{a,b,c}.py
# Will expand to
touch folder/a.py folder/b.py folder/c.py

convert image.{png,jpg}
# Will expand to
convert image.png image.jpg

cp /path/to/project/{setup,build,deploy}.sh /newpath
# Will expand to
cp /path/to/project/setup.sh /path/to/project/build.sh /path/to/project/deploy.sh /newpath

# Globbing techniques can also be combined
mv *{.py,.sh} folder
# Will move all *.py and *.sh files
```

> Beberapa shell (misalnya zsh) mendukung bentuk globbing yang lebih canggih seperti `**`, yang diekspansi sehingga mencakup path rekursif. Jadi, `rm **/*.py` menghapus semua berkas .py secara rekursif.


## Streams

Setiap kali menjalankan pipeline program seperti

```shell
cat myfile | grep -P '\d+' | uniq -c
```

kita melihat bahwa program `grep` berkomunikasi dengan program `cat` dan `uniq`.

Hal penting yang perlu diamati: ketiga program berjalan pada saat yang sama. Shell tidak memanggil cat dulu, lalu grep, lalu uniq. Ketiganya dijalankan sekaligus, lalu shell menghubungkan output cat ke input grep dan output grep ke input uniq. Saat memakai operator pipe `|`, shell bekerja pada stream data yang mengalir dari satu program ke program berikutnya dalam rangkaian.

Konkurensi ini bisa diperagakan; semua perintah dalam pipeline langsung dimulai:

```console
$ (sleep 15 && cat numbers.txt) | grep -P '^\d$' | sort | uniq  &
[1] 12345
$ ps | grep -P '(sleep|cat|grep|sort|uniq)'
  32930 pts/1    00:00:00 sleep
  32931 pts/1    00:00:00 grep
  32932 pts/1    00:00:00 sort
  32933 pts/1    00:00:00 uniq
  32948 pts/1    00:00:00 grep
```

Terlihat bahwa semua proses kecuali `cat` langsung berjalan. Shell menjalankan semua proses dan menghubungkan stream-nya sebelum satu pun selesai. `cat` baru dimulai setelah sleep selesai, lalu output `cat` dikirim ke grep, dan seterusnya.

Setiap program punya stream input yang disebut stdin (standard input). Dalam pipe, stdin dihubungkan secara otomatis. Di dalam skrip, banyak program menerima `-` sebagai nama berkas yang berarti "baca dari stdin":

```shell
# These are equivalent when data comes from a pipe
echo "hello" | grep "hello"
echo "hello" | grep "hello" -
```

Demikian pula, setiap program punya dua stream output: stdout dan stderr. Standard output adalah yang paling sering dijumpai dan dipakai untuk meneruskan output program ke perintah berikutnya dalam pipeline. Standard error adalah stream alternatif tempat program melaporkan peringatan dan masalah lain, tanpa ikut di-parse oleh perintah berikutnya dalam rangkaian.

```console
$ ls /nonexistent
ls: cannot access '/nonexistent': No such file or directory
$ ls /nonexistent | grep "pattern"
ls: cannot access '/nonexistent': No such file or directory
# The error message still appears because stderr is not piped
$ ls /nonexistent 2>/dev/null
# No output - stderr was redirected to /dev/null
```

Shell menyediakan sintaks untuk mengalihkan (redirect) stream ini. Berikut beberapa contohnya.

```shell
# Redirect stdout to a file (overwrite)
echo "hello" > output.txt

# Redirect stdout to a file (append)
echo "world" >> output.txt

# Redirect stderr to a file
ls foobar 2> errors.txt

# Redirect both stdout and stderr to the same file
ls foobar &> all_output.txt

# Redirect stdin from a file
grep "pattern" < input.txt

# Discard output by redirecting to /dev/null
cmd > /dev/null 2>&1
```

Tool ampuh lain yang mencerminkan filosofi Unix adalah [`fzf`](https://github.com/junegunn/fzf), sebuah fuzzy finder. Program ini membaca baris dari stdin dan menyediakan antarmuka interaktif untuk memfilter dan memilih:

```console
$ ls | fzf
$ cat ~/.bash_history | fzf
```

`fzf` bisa diintegrasikan dengan banyak operasi shell. Kita akan melihat kegunaan lainnya saat membahas kustomisasi shell.


## Environment variables

Untuk mengisi variabel di bash, gunakan sintaks `foo=bar`, lalu akses nilainya dengan sintaks `$foo`. Perhatikan bahwa `foo = bar` adalah sintaks yang tidak valid, karena shell mem-parse-nya sebagai pemanggilan program `foo` dengan argumen `['=', 'bar']`. Dalam shell scripting, karakter spasi berperan memisahkan argumen. Perilaku ini bisa membingungkan dan perlu waktu untuk terbiasa, jadi ingatlah baik-baik.

Variabel shell tidak punya tipe; semuanya string. Saat menulis string di shell, tanda kutip tunggal dan ganda tidak bisa dipertukarkan. String yang diapit `'` adalah string literal: variabel tidak diekspansi, command substitution tidak dilakukan, dan escape sequence tidak diproses. String yang diapit `"` melakukan semua itu.

```shell
foo=bar
echo "$foo"
# prints bar
echo '$foo'
# prints $foo
```

Untuk menangkap output perintah ke dalam variabel, gunakan _command substitution_. Saat kita menjalankan
```shell
files=$(ls)
echo "$files" | grep README
echo "$files" | grep ".py"
```
output (tepatnya stdout) dari ls disimpan ke variabel `$files` yang bisa diakses kemudian. Isi variabel `$files` mencakup karakter newline dari output ls, dan dengan cara itulah program seperti `grep` tahu bahwa setiap item harus diproses secara terpisah.

Fitur serupa yang kurang dikenal adalah _process substitution_: `<( CMD )` menjalankan `CMD`, menyimpan output-nya ke berkas sementara, lalu mengganti `<()` dengan nama berkas itu. Ini berguna ketika sebuah perintah mengharapkan nilai diberikan lewat berkas, bukan lewat STDIN. Misalnya, `diff <(ls src) <(ls docs)` menampilkan perbedaan antara berkas di direktori `src` dan `docs`.

Setiap kali memanggil program lain, sebuah program shell meneruskan sekumpulan variabel yang sering disebut _environment variable_. Dari dalam shell, environment variable saat ini bisa dilihat dengan menjalankan `printenv`. Untuk meneruskan environment variable secara eksplisit, awali perintah dengan pengisian variabel

> Menurut konvensi, environment variable ditulis dengan HURUF_KAPITAL (misalnya `HOME`, `PATH`, `DEBUG`). Ini hanya konvensi, bukan keharusan teknis, tetapi mengikutinya membantu membedakan environment variable dari variabel shell lokal yang biasanya huruf kecil.

```shell
TZ=Asia/Tokyo date  # prints the current time in Tokyo
echo $TZ  # this will be empty, since TZ was only set for the child command
```

Cara lain adalah memakai fungsi bawaan `export`, yang mengubah environment kita saat ini sehingga semua proses anak mewarisi variabel itu:

```shell
export DEBUG=1
# All programs from this point onwards will have DEBUG=1 in their environment
bash -c 'echo $DEBUG'
# prints 1
```

Untuk menghapus variabel, gunakan perintah bawaan `unset`, misalnya `unset DEBUG`.

> Environment variable adalah konvensi shell yang lain. Kegunaannya adalah mengubah perilaku banyak program secara implisit, bukan eksplisit. Misalnya, shell mengisi environment variable `$HOME` dengan path folder home pengguna saat ini. Program lalu bisa membaca variabel ini tanpa perlu meminta `--home /home/alice` secara eksplisit. Contoh umum lain adalah `$TZ`, yang dipakai banyak program untuk memformat tanggal dan waktu sesuai zona waktu yang ditentukan.

## Return codes

Seperti yang sudah kita lihat, output utama program shell disampaikan lewat stream stdout/stderr dan efek samping pada sistem berkas.

Secara default, skrip shell mengembalikan exit code nol. Menurut konvensi, nol berarti semuanya berjalan lancar, sedangkan bukan nol berarti ada masalah. Untuk mengembalikan exit code selain nol, gunakan perintah bawaan shell `exit NUM`. Return code dari perintah yang terakhir dijalankan bisa diakses lewat variabel khusus `$?`.

Shell punya operator boolean `&&` dan `||` untuk operasi AND dan OR. Berbeda dengan operator di bahasa pemrograman biasa, operator di shell bekerja pada return code program. Keduanya adalah operator [short-circuiting](https://en.wikipedia.org/wiki/Short-circuit_evaluation). Artinya, keduanya bisa dipakai untuk menjalankan perintah secara kondisional berdasarkan berhasil atau gagalnya perintah sebelumnya, dengan keberhasilan ditentukan dari apakah return code-nya nol. Beberapa contoh:

```shell
# echo will only run if grep succeeds (finds a match)
grep -q "pattern" file.txt && echo "Pattern found"

# echo will only run if grep fails (no match)
grep -q "pattern" file.txt || echo "Pattern not found"

# true is a shell program that always succeeds
true && echo "This will always print"

# and false is a shell program that always fails
false || echo "This will always print"
```

Prinsip yang sama berlaku untuk statement `if` dan `while`; keduanya mengambil keputusan berdasarkan return code:

```shell
# if uses the return code of the condition command (0 = true, nonzero = false)
if grep -q "pattern" file.txt; then
    echo "Found"
fi

# while loops continue as long as the command returns 0
while read line; do
    echo "$line"
done < file.txt
```

## Signals

Kadang Anda perlu menginterupsi program yang sedang berjalan, misalnya karena sebuah perintah terlalu lama selesai. Cara paling sederhana adalah menekan `Ctrl-C`, dan perintah itu mungkin akan berhenti. Namun, bagaimana sebenarnya cara kerjanya, dan mengapa kadang prosesnya tidak berhenti?

```console
$ sleep 100
^C
$
```

> Catatan: `^C` di sini adalah cara terminal menampilkan `Ctrl-C` saat diketik.

Di balik layar, inilah yang terjadi:

1. Kita menekan `Ctrl-C`
2. Shell mengenali kombinasi karakter khusus itu
3. Proses shell mengirim sinyal SIGINT ke proses `sleep`
4. Sinyal itu menginterupsi eksekusi proses `sleep`

Sinyal adalah mekanisme komunikasi khusus. Saat menerima sinyal, proses menghentikan eksekusinya, menangani sinyal itu, dan mungkin mengubah alur eksekusi berdasarkan informasi yang dibawa sinyal. Karena itu, sinyal merupakan _software interrupt_.


Dalam contoh kita, mengetik `Ctrl-C` membuat shell mengirim sinyal `SIGINT` ke proses. Berikut contoh minimal program Python yang menangkap `SIGINT` dan mengabaikannya, sehingga tidak lagi berhenti. Untuk mematikan program ini, kita bisa memakai sinyal `SIGQUIT` dengan mengetik `Ctrl-\`.

```python
#!/usr/bin/env python
import signal, time

def handler(signum, time):
    print("\nI got a SIGINT, but I am not stopping")

signal.signal(signal.SIGINT, handler)
i = 0
while True:
    time.sleep(.1)
    print("\r{}".format(i), end="")
    i += 1
```

Inilah yang terjadi jika kita mengirim `SIGINT` dua kali ke program ini, lalu `SIGQUIT`. Perhatikan bahwa `^` adalah cara terminal menampilkan `Ctrl`.

```console
$ python sigint.py
24^C
I got a SIGINT, but I am not stopping
26^C
I got a SIGINT, but I am not stopping
30^\[1]    39913 quit       python sigint.py
```

`SIGINT` dan `SIGQUIT` biasanya terkait dengan permintaan dari terminal. Sinyal yang lebih umum untuk meminta proses keluar dengan rapi adalah `SIGTERM`. Untuk mengirimnya, gunakan perintah [`kill`](https://www.man7.org/linux/man-pages/man1/kill.1.html) dengan sintaks `kill -TERM <PID>`.

Sinyal bisa melakukan hal lain selain mematikan proses. Misalnya, `SIGSTOP` menjeda proses. Di terminal, mengetik `Ctrl-Z` membuat shell mengirim sinyal `SIGTSTP`, singkatan dari Terminal Stop (yaitu `SIGSTOP` versi terminal).

Job yang dijeda bisa dilanjutkan di foreground dengan [`fg`](https://www.man7.org/linux/man-pages/man1/fg.1p.html) atau di background dengan [`bg`](https://man7.org/linux/man-pages/man1/bg.1p.html).

Perintah [`jobs`](https://www.man7.org/linux/man-pages/man1/jobs.1p.html) menampilkan job yang belum selesai di sesi terminal saat ini. Job itu bisa dirujuk dengan pid-nya (gunakan [`pgrep`](https://www.man7.org/linux/man-pages/man1/pgrep.1.html) untuk mengetahuinya). Cara yang lebih intuitif: rujuk proses dengan tanda persen diikuti nomor job-nya (yang ditampilkan `jobs`). Untuk merujuk job terakhir yang dijalankan di background, gunakan parameter khusus `$!`.

Satu hal lagi: akhiran `&` pada perintah menjalankan perintah itu di background sehingga Anda langsung mendapatkan prompt kembali. Namun, perintah itu tetap memakai STDOUT milik shell, yang bisa mengganggu (gunakan redirection shell dalam kasus ini). Untuk memindahkan program yang sudah berjalan ke background, tekan `Ctrl-Z` lalu jalankan `bg`.


Perlu diingat bahwa proses di background tetap merupakan proses anak dari terminal Anda dan akan mati jika terminal ditutup (yang mengirim satu sinyal lain lagi, `SIGHUP`). Untuk mencegahnya, jalankan program dengan [`nohup`](https://www.man7.org/linux/man-pages/man1/nohup.1.html) (wrapper untuk mengabaikan `SIGHUP`), atau gunakan `disown` jika prosesnya sudah telanjur berjalan. Alternatifnya, gunakan terminal multiplexer seperti yang akan kita lihat di bagian berikutnya.

Berikut contoh sesi yang menunjukkan beberapa konsep ini.

```
$ sleep 1000
^Z
[1]  + 18653 suspended  sleep 1000

$ nohup sleep 2000 &
[2] 18745
appending output to nohup.out

$ jobs
[1]  + suspended  sleep 1000
[2]  - running    nohup sleep 2000

$ kill -SIGHUP %1
[1]  + 18653 hangup     sleep 1000

$ kill -SIGHUP %2   # nohup protects from SIGHUP

$ jobs
[2]  + running    nohup sleep 2000

$ kill %2
[2]  + 18745 terminated  nohup sleep 2000
```

Salah satu sinyal khusus adalah `SIGKILL`, karena tidak bisa ditangkap oleh proses dan selalu langsung mematikannya. Namun, efek sampingnya bisa buruk, misalnya meninggalkan proses anak yang yatim (orphan).

Anda bisa mempelajari sinyal ini dan sinyal lain lebih lanjut [di sini](https://en.wikipedia.org/wiki/Signal_(IPC)), atau dengan mengetik [`man signal`](https://www.man7.org/linux/man-pages/man7/signal.7.html) atau `kill -l`.

Di dalam skrip shell, Anda bisa memakai perintah bawaan `trap` untuk menjalankan perintah saat sinyal diterima. Ini berguna untuk operasi pembersihan:

```shell
#!/usr/bin/env bash
cleanup() {
    echo "Cleaning up temporary files..."
    rm -f /tmp/mytemp.*
}
trap cleanup EXIT  # Run cleanup when script exits
trap cleanup SIGINT SIGTERM  # Also on Ctrl-C or kill
```
{% comment %}
### Users, Files and Permissions

Lastly, another way programs have to indirectly communicate with each other is using files.
For a program to be able to correctly read/write/delete files and folders, the file permissions must allow the operation.

Listing a specific file will give the following output

```console
$ ls -l notes.txt
-rw-r--r--  1 alice  users  12693 Jan 11 23:05 notes.txt
```

Here `ls` is listing what is the owner of the file, user `alice`, and the group `users`. Then the `rw-r--r--` are a shorthand notation for the permissions.
In this case, the file `notes.txt` has read/write permissions for the user alice `rw-`, and only read permissions for the group and the rest of users in the file system.

```console
$ ./script.sh
# permission denied
$ chmod +x script.sh
$ ls -l script.sh
-rwxr-xr-x  1 alice  users  3125 Jan 11 23:07 script.sh
$ ./script.sh
```

For a script to be executable, the executable rights must be set, hence why we had to use the `chmod` (change mode) program.
`chmod` syntax, while intuitive, is not obvious when first encountered.
If you, like me, prefer to learn by example, this is a good usecase of the `tldr` tool (note that you need to install it first).

```console
❯ tldr chmod
  Change the access permissions of a file or directory.
  More information: <https://www.gnu.org/software/coreutils/chmod>.

  Give the [u]ser who owns a file the right to e[x]ecute it:

      chmod u+x path/to/file

  Give the [u]ser rights to [r]ead and [w]rite to a file/directory:

      chmod u+rw path/to/file_or_directory

  Give [a]ll users rights to [r]ead and e[x]ecute:

      chmod a+rx path/to/file
```

Run `tldr chmod` to see more examples, including recursive operations and group permissions.

> Your shell might show you something like `command not found: tldr`. That is because it is a more modern tool and it is not pre-installed in most systems. A good reference for how to install tools is the [https://command-not-found.com](https://command-not-found.com) website. It contains instructions for a huge collection of CLI tools for popular OS distributions.

Each program is run as a specific user in the system. We can use the `whoami` command to find our user name and `id -u` to find our UID (user id) which is the integer value that the OS associates with the user.

When running `sudo command`, the `command` is run as the root user which can bypass most permissions in the system.
Try running `sudo whoami` and `sudo id -u` to see how the output changes (you might be prompted for your password).
To change the owner of a file or folder, we use the `chown` command.

You can learn more about UNIX file permissions [here](https://en.wikipedia.org/wiki/File-system_permissions#Traditional_Unix_permissions)

So far we've focused on your local machine, but many of these skills become even more valuable when working with remote servers.

{% endcomment %}

# Mesin Jarak Jauh

Bekerja dengan server jarak jauh makin umum dalam keseharian programmer. Tool yang paling umum untuk itu adalah SSH (Secure Shell), yang menghubungkan kita ke server jarak jauh dan menyediakan antarmuka shell yang sudah kita kenal. Kita terhubung ke server dengan perintah seperti:

```bash
ssh alice@server.mit.edu
```

Di sini kita mencoba ssh sebagai pengguna `alice` ke server `server.mit.edu`.

Fitur `ssh` yang sering terlewat adalah kemampuan menjalankan perintah secara noninteraktif. `ssh` menangani dengan benar pengiriman stdin dan penerimaan stdout perintah, sehingga bisa digabungkan dengan perintah lain

```shell
# here ls runs in the remote, and wc runs locally
ssh alice@server ls | wc -l

# here both ls and wc run in the server
ssh alice@server 'ls | wc -l'

```

> Coba pasang [Mosh](https://mosh.org/) sebagai pengganti SSH yang mampu menangani koneksi terputus, komputer yang masuk/keluar mode sleep, perpindahan jaringan, dan koneksi berlatensi tinggi.

Supaya `ssh` mengizinkan kita menjalankan perintah di server jarak jauh, kita harus membuktikan bahwa kita berhak melakukannya. Caranya bisa dengan password atau ssh key. Autentikasi berbasis key memakai kriptografi public-key untuk membuktikan kepada server bahwa klien memiliki private key yang rahasia, tanpa mengungkapkan key itu. Autentikasi berbasis key lebih praktis sekaligus lebih aman, jadi sebaiknya itu yang dipakai. Perhatikan bahwa private key (sering kali `~/.ssh/id_rsa`, dan belakangan `~/.ssh/id_ed25519`) pada dasarnya adalah password Anda, jadi perlakukan seperti password dan jangan pernah membagikan isinya.

Untuk membuat pasangan key, jalankan [`ssh-keygen`](https://www.man7.org/linux/man-pages/man1/ssh-keygen.1.html).
```bash
ssh-keygen -a 100 -t ed25519 -f ~/.ssh/id_ed25519
```

Jika pernah mengatur push ke GitHub dengan SSH key, Anda mungkin sudah melakukan langkah-langkah [di sini](https://help.github.com/articles/connecting-to-github-with-ssh/) dan sudah punya pasangan key yang valid. Untuk memeriksa apakah key Anda punya passphrase dan memvalidasinya, jalankan `ssh-keygen -y -f /path/to/key`.

Di sisi server, `ssh` memeriksa `.ssh/authorized_keys` untuk menentukan klien mana yang boleh masuk. Untuk menyalin public key ke server, gunakan:

```bash
cat .ssh/id_ed25519.pub | ssh alice@remote 'cat >> ~/.ssh/authorized_keys'

# or more simply (if ssh-copy-id is available)

ssh-copy-id -i .ssh/id_ed25519 alice@remote
```

Selain untuk menjalankan perintah, koneksi ssh bisa dipakai untuk mentransfer berkas dari dan ke server secara aman. [`scp`](https://www.man7.org/linux/man-pages/man1/scp.1.html) adalah tool paling tradisional, dengan sintaks `scp path/to/local_file remote_host:path/to/remote_file`. [`rsync`](https://www.man7.org/linux/man-pages/man1/rsync.1.html) lebih baik daripada `scp` karena mendeteksi berkas yang identik di lokal dan remote serta tidak menyalinnya lagi. Tool ini juga memberi kendali lebih rinci atas symlink dan permission, serta punya fitur tambahan seperti flag `--partial` yang bisa melanjutkan penyalinan yang sempat terputus. Sintaks `rsync` mirip dengan `scp`.

Konfigurasi klien SSH ada di `~/.ssh/config`, tempat kita bisa mendeklarasikan host dan menetapkan pengaturan default-nya. Berkas konfigurasi ini tidak hanya dibaca oleh `ssh`, tetapi juga oleh program lain seperti `scp`, `rsync`, `mosh`, dan sebagainya.

```bash
Host vm
    User alice
    HostName 172.16.174.141
    Port 2222
    IdentityFile ~/.ssh/id_ed25519

# Configs can also take wildcards
Host *.mit.edu
    User alice
```




# Terminal Multiplexers

Saat memakai command-line interface, Anda sering ingin menjalankan lebih dari satu hal sekaligus. Misalnya, menjalankan editor dan program Anda berdampingan. Meskipun bisa dilakukan dengan membuka jendela terminal baru, terminal multiplexer adalah solusi yang lebih serbaguna.

Terminal multiplexer seperti [`tmux`](https://www.man7.org/linux/man-pages/man1/tmux.1.html) memungkinkan Anda membagi jendela terminal menjadi pane dan tab sehingga bisa berinteraksi dengan beberapa sesi shell secara efisien. Selain itu, Anda bisa melepaskan (detach) sesi terminal saat ini dan menyambungkannya kembali (attach) di lain waktu. Karena itu, terminal multiplexer sangat praktis saat bekerja dengan mesin jarak jauh, sebab Anda tidak perlu memakai `nohup` dan trik serupa.

Terminal multiplexer paling populer saat ini adalah [`tmux`](https://www.man7.org/linux/man-pages/man1/tmux.1.html). `tmux` sangat bisa dikonfigurasi, dan dengan keybinding-nya Anda bisa membuat banyak tab dan pane serta berpindah di antaranya dengan cepat.

`tmux` mengharuskan Anda mengetahui keybinding-nya. Semuanya berbentuk `<C-b> x`, yang berarti (1) tekan `Ctrl+b`, (2) lepaskan `Ctrl+b`, lalu (3) tekan `x`. `tmux` punya hierarki objek berikut:
- **Session** - ruang kerja independen dengan satu atau beberapa window
    + `tmux` memulai session baru.
    + `tmux new -s NAME` memulai session baru dengan nama itu.
    + `tmux ls` menampilkan daftar session saat ini
    + Di dalam `tmux`, mengetik `<C-b> d`  melepaskan (detach) session saat ini
    + `tmux a` menyambungkan ke session terakhir. Gunakan flag `-t` untuk menentukan session tertentu

- **Window** - Setara dengan tab di editor atau browser; bagian yang terpisah secara visual dari session yang sama
    + `<C-b> c` Membuat window baru. Untuk menutupnya, cukup akhiri shell-nya dengan `<C-d>`
    + `<C-b> N` Pergi ke window ke-_N_. Perhatikan bahwa window diberi nomor
    + `<C-b> p` Pergi ke window sebelumnya
    + `<C-b> n` Pergi ke window berikutnya
    + `<C-b> ,` Mengganti nama window saat ini
    + `<C-b> w` Menampilkan daftar window saat ini

- **Pane** - Seperti split di vim, pane memungkinkan Anda membuka beberapa shell dalam satu tampilan yang sama.
    + `<C-b> "` Membagi pane saat ini secara horizontal
    + `<C-b> %` Membagi pane saat ini secara vertikal
    + `<C-b> <direction>` Pindah ke pane di _arah_ yang ditentukan. Arah di sini berarti tombol panah.
    + `<C-b> z` Mengaktifkan/menonaktifkan zoom untuk pane saat ini
    + `<C-b> [` Memulai scrollback. Setelah itu, tekan `<space>` untuk memulai seleksi dan `<enter>` untuk menyalinnya.
    + `<C-b> <space>` Berganti-ganti susunan pane.

> Untuk mempelajari tmux lebih lanjut, baca tutorial singkat [ini](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/) dan penjelasan lebih rinci [ini](https://linuxcommand.org/lc3_adv_termmux.php).

Dengan tmux dan SSH di tangan, Anda tentu ingin lingkungan di mesin mana pun terasa seperti di rumah sendiri. Di sinilah kustomisasi shell berperan.

# Menyesuaikan Shell

Banyak program command-line dikonfigurasi dengan berkas teks biasa yang disebut _dotfile_ (karena nama berkasnya diawali `.`, misalnya `~/.vimrc`, sehingga secara default tersembunyi dari daftar direktori `ls`).

> Dotfile juga merupakan konvensi shell. Titik di depannya berfungsi "menyembunyikan" berkas saat ditampilkan dalam daftar (ya, konvensi lagi).

Shell adalah salah satu contoh program yang dikonfigurasi dengan berkas seperti ini. Saat dimulai, shell membaca banyak berkas untuk memuat konfigurasinya. Tergantung shell-nya serta apakah Anda memulai sesi login dan/atau interaktif, seluruh prosesnya bisa cukup rumit. [Ini](https://web.archive.org/web/20260329133158/https://blog.flowblok.id.au/2013-02/shell-startup-scripts.html) sumber yang sangat bagus tentang topik tersebut.

Untuk `bash`, mengedit `.bashrc` atau `.bash_profile` akan berfungsi di sebagian besar sistem. Contoh tool lain yang bisa dikonfigurasi lewat dotfile:

- `bash` - `~/.bashrc`, `~/.bash_profile`
- `git` - `~/.gitconfig`
- `vim` - `~/.vimrc` dan folder `~/.vim`
- `ssh` - `~/.ssh/config`
- `tmux` - `~/.tmux.conf`

Perubahan konfigurasi yang umum adalah menambahkan lokasi baru tempat shell mencari program. Anda akan menemui pola ini saat memasang software:

```shell
export PATH="$PATH:path/to/append"
```

Di sini kita meminta shell mengisi variabel $PATH dengan nilainya saat ini ditambah sebuah path baru, dan membuat semua proses anak mewarisi nilai PATH yang baru ini. Dengan begitu, proses anak bisa menemukan program yang berada di `path/to/append`.


Mengustomisasi shell sering berarti memasang tool command-line baru. Package manager mempermudahnya dengan mengurus pengunduhan, pemasangan, dan pembaruan software. Setiap sistem operasi punya package manager berbeda: macOS memakai [Homebrew](https://brew.sh/), Ubuntu/Debian memakai `apt`, Fedora memakai `dnf`, dan Arch memakai `pacman`. Package manager akan dibahas lebih mendalam di kuliah shipping code.

Berikut cara memasang dua tool yang berguna dengan Homebrew di macOS:

```shell
# ripgrep: a faster grep with better defaults
brew install ripgrep

# fd: a faster, user-friendly find
brew install fd
```

Setelah terpasang, Anda bisa memakai `rg` sebagai pengganti `grep` dan `fd` sebagai pengganti `find`.

> **Peringatan tentang `curl | bash`**: Anda akan sering melihat petunjuk pemasangan seperti `curl -fsSL https://example.com/install.sh | bash`. Pola ini mengunduh sebuah skrip dan langsung menjalankannya. Praktis, tetapi berisiko: Anda menjalankan kode yang belum diperiksa. Cara yang lebih aman adalah mengunduh dulu, memeriksanya, baru menjalankannya:
> ```shell
> curl -fsSL https://example.com/install.sh -o install.sh
> less install.sh  # review the script
> bash install.sh
> ```
> Beberapa installer memakai varian yang sedikit lebih aman: `/bin/bash -c "$(curl -fsSL https://url)"`, yang setidaknya memastikan bahwa bash-lah yang menafsirkan skripnya, bukan shell yang sedang Anda pakai.

Jika Anda mencoba menjalankan perintah yang belum terpasang, shell menampilkan `command not found`. Situs [command-not-found.com](https://command-not-found.com) membantu Anda mencari perintah apa pun untuk mengetahui cara memasangnya di berbagai package manager dan distribusi.

Tool berguna lain adalah [`tldr`](https://tldr.sh/), yang menyediakan man page yang disederhanakan dan berfokus pada contoh. Tanpa harus membaca dokumentasi panjang, Anda bisa cepat melihat pola pemakaian yang umum:

```console
$ tldr fd
  An alternative to find.
  Aims to be faster and easier to use than find.

  Recursively find files matching a pattern in the current directory:
      fd "pattern"

  Find files that begin with "foo":
      fd "^foo"

  Find files with a specific extension:
      fd --extension txt
```

Kadang Anda tidak memerlukan program baru, hanya jalan pintas untuk perintah yang sudah ada dengan flag tertentu. Di sinilah alias berguna.

Kita juga bisa membuat alias perintah sendiri dengan perintah bawaan shell `alias`. Alias shell adalah bentuk singkat dari perintah lain, yang otomatis diganti oleh shell sebelum ekspresinya dievaluasi. Misalnya, alias di bash punya struktur berikut:

```bash
alias alias_name="command_to_alias arg1 arg2"
```

> Perhatikan bahwa tidak ada spasi di sekitar tanda sama dengan `=`, karena [`alias`](https://www.man7.org/linux/man-pages/man1/alias.1p.html) adalah perintah shell yang menerima satu argumen.

Alias punya banyak fitur praktis:

```bash
# Make shorthands for common flags
alias ll="ls -lh"

# Save a lot of typing for common commands
alias gs="git status"
alias gc="git commit"

# Save you from mistyping
alias sl=ls

# Overwrite existing commands for better defaults
alias mv="mv -i"           # -i prompts before overwrite
alias mkdir="mkdir -p"     # -p make parent dirs as needed
alias df="df -h"           # -h prints human readable format

# Alias can be composed
alias la="ls -A"
alias lla="la -l"

# To ignore an alias run it prepended with \
\ls
# Or disable an alias altogether with unalias
unalias la

# To get an alias definition just call it with alias
alias ll
# Will print ll='ls -lh'
```

Alias punya keterbatasan: tidak bisa menerima argumen di tengah perintah. Untuk perilaku yang lebih kompleks, gunakan fungsi shell.

Sebagian besar shell mendukung `Ctrl-R` untuk mencari mundur di riwayat. Tekan `Ctrl-R` lalu mulai mengetik untuk mencari perintah sebelumnya. Tadi kita sudah mengenal `fzf` sebagai fuzzy finder; dengan integrasi shell fzf, `Ctrl-R` menjadi pencarian fuzzy interaktif di seluruh riwayat Anda, jauh lebih ampuh daripada bawaannya.

Bagaimana sebaiknya dotfile ditata? Simpan di folder tersendiri, dengan version control, dan buat **symlink** ke tempat yang seharusnya memakai skrip. Keuntungannya:

- **Mudah dipasang**: jika Anda login ke mesin baru, menerapkan kustomisasi hanya perlu semenit.
- **Portabilitas**: tool Anda bekerja dengan cara yang sama di mana pun.
- **Sinkronisasi**: Anda bisa memperbarui dotfile dari mana saja dan menjaga semuanya tetap sinkron.
- **Pelacakan perubahan**: Anda mungkin akan memelihara dotfile sepanjang karier pemrograman Anda, dan riwayat versi berguna untuk proyek berumur panjang.

Apa yang sebaiknya dimasukkan ke dotfile? Anda bisa mempelajari pengaturan sebuah tool dari dokumentasi daring atau [man page](https://en.wikipedia.org/wiki/Man_page). Cara lain yang bagus adalah mencari tulisan blog tentang program tertentu, tempat penulisnya menceritakan kustomisasi favorit mereka. Cara lainnya lagi adalah melihat dotfile milik orang lain: ada banyak sekali [repository dotfile](https://github.com/search?o=desc&q=dotfiles&s=stars&type=Repositories) di GitHub --- lihat yang paling populer [di sini](https://github.com/mathiasbynens/dotfiles) (tetapi kami sarankan untuk tidak asal menyalin konfigurasi). [Ini](https://dotfiles.github.io/) sumber bagus lain tentang topik ini.

Semua pengajar kelas ini memublikasikan dotfile mereka di GitHub: [Anish](https://github.com/anishathalye/dotfiles), [Jon](https://github.com/jonhoo/configs), [Jose](https://github.com/jjgo/dotfiles).

**Framework dan plugin** juga bisa meningkatkan shell Anda. Framework umum yang populer antara lain [prezto](https://github.com/sorin-ionescu/prezto) dan [oh-my-zsh](https://ohmyz.sh/), sedangkan plugin yang lebih kecil berfokus pada fitur tertentu:

- [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) - mewarnai perintah yang valid/tidak valid saat Anda mengetik
- [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) - menyarankan perintah dari riwayat saat Anda mengetik
- [zsh-completions](https://github.com/zsh-users/zsh-completions) - definisi completion tambahan
- [zsh-history-substring-search](https://github.com/zsh-users/zsh-history-substring-search) - pencarian riwayat seperti di fish
- [powerlevel10k](https://github.com/romkatv/powerlevel10k) - tema prompt yang cepat dan bisa dikustomisasi

Shell seperti [fish](https://fishshell.com/) sudah menyertakan banyak fitur ini secara default.

> Anda tidak memerlukan framework besar seperti oh-my-zsh untuk mendapatkan fitur-fitur ini. Memasang plugin satu per satu sering kali lebih cepat dan memberi Anda kendali lebih besar. Framework besar bisa sangat memperlambat waktu mulai shell, jadi pertimbangkan untuk memasang hanya yang benar-benar Anda pakai.


# AI di Shell

Ada banyak cara memasukkan tool AI ke shell. Berikut beberapa contoh dengan tingkat integrasi berbeda:

**Membuat perintah**: Tool seperti [`simonw/llm`](https://github.com/simonw/llm) bisa membantu membuat perintah shell dari deskripsi bahasa alami:

```console
$ llm cmd "find all python files modified in the last week"
find . -name "*.py" -mtime -7
```

**Integrasi pipeline**: LLM bisa diintegrasikan ke pipeline shell untuk memproses dan mengubah data. LLM sangat berguna ketika Anda perlu mengambil informasi dari format yang tidak konsisten, yang akan merepotkan jika memakai regex:

```console
$ cat users.txt
Contact: john.doe@example.com
User 'alice_smith' logged in at 3pm
Posted by: @bob_jones on Twitter
Author: Jane Doe (jdoe)
Message from mike_wilson yesterday
Submitted by user: sarah.connor
$ INSTRUCTIONS="Extract just the username from each line, one per line, nothing else"
$ llm "$INSTRUCTIONS" < users.txt
john.doe
alice_smith
bob_jones
jdoe
mike_wilson
sarah.connor
```

Perhatikan bahwa kita memakai `"$INSTRUCTIONS"` (dengan tanda kutip) karena variabelnya memuat spasi, dan `< users.txt` untuk mengalihkan isi berkas ke stdin.

**Shell AI**: Tool seperti [Claude Code](https://docs.anthropic.com/en/docs/claude-code) berperan sebagai meta-shell yang menerima perintah dalam bahasa Inggris dan menerjemahkannya menjadi operasi shell, pengeditan berkas, dan tugas multilangkah yang lebih kompleks.

# Terminal Emulators

Selain mengustomisasi shell, ada baiknya meluangkan waktu untuk memilih **terminal emulator** beserta pengaturannya. Terminal emulator adalah program GUI yang menyediakan antarmuka berbasis teks tempat shell berjalan. Pilihannya banyak.

Karena Anda mungkin menghabiskan ratusan hingga ribuan jam di terminal, mempelajari pengaturannya tidak akan sia-sia. Beberapa aspek terminal yang mungkin ingin Anda ubah:

- Pilihan font
- Skema warna
- Shortcut keyboard
- Dukungan tab/pane
- Konfigurasi scrollback
- Performa (beberapa terminal yang lebih baru seperti [Alacritty](https://github.com/alacritty/alacritty) atau [Ghostty](https://ghostty.org/) menawarkan akselerasi GPU).



# Latihan

## Argumen dan Glob

1. Anda mungkin pernah melihat perintah seperti `cmd --flag -- --notaflag`. `--` adalah argumen khusus yang meminta program berhenti mem-parse flag. Semua yang ada setelah `--` diperlakukan sebagai argumen posisional. Mengapa ini mungkin berguna? Coba jalankan `touch -- -myfile`, lalu hapus berkas itu tanpa memakai `--`.

1. Baca [`man ls`](https://www.man7.org/linux/man-pages/man1/ls.1.html), lalu tulis perintah `ls` yang menampilkan daftar berkas dengan ketentuan berikut:
    - Mencakup semua berkas, termasuk berkas tersembunyi
    - Ukuran ditampilkan dalam format yang mudah dibaca manusia (misalnya 454M, bukan 454279954)
    - Berkas diurutkan dari yang terbaru
    - Output-nya berwarna

    Contoh output-nya:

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

1. Process substitution `<(command)` memungkinkan Anda memakai output sebuah perintah seolah-olah output itu sebuah berkas. Gunakan `diff` dengan process substitution untuk membandingkan output `printenv` dan `export`. Mengapa berbeda? (Petunjuk: coba `diff <(printenv | sort) <(export | sort)`).

## Environment Variables

1. Tulis fungsi bash `marco` dan `polo` yang bekerja sebagai berikut: setiap kali Anda menjalankan `marco`, current working directory disimpan dengan suatu cara; lalu ketika Anda menjalankan `polo`, dari direktori mana pun, `polo` harus melakukan `cd` kembali ke direktori tempat Anda menjalankan `marco`. Supaya mudah di-debug, Anda bisa menulis kodenya di berkas `marco.sh` dan memuat (ulang) definisinya ke shell dengan `source marco.sh`.

{% comment %}
marco() {
    export MARCO=$(pwd)
}

polo() {
    cd "$MARCO"
}
{% endcomment %}

## Return Codes

1. Misalkan Anda punya perintah yang jarang gagal. Untuk men-debug-nya, Anda perlu menangkap output-nya, tetapi menunggu sampai gagal bisa makan waktu. Tulis skrip bash yang menjalankan skrip berikut sampai gagal, menyimpan stream standard output dan error ke berkas, lalu menampilkan semuanya di akhir. Nilai plus jika Anda juga bisa melaporkan berapa kali skrip dijalankan sampai gagal.

    ```bash
    #!/usr/bin/env bash

    n=$(( RANDOM % 100 ))

    if [[ $n -eq 42 ]]; then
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

## Sinyal dan Job Control

1. Mulai job `sleep 10000` di terminal, pindahkan ke background dengan `Ctrl-Z`, lalu lanjutkan eksekusinya dengan `bg`. Sekarang gunakan [`pgrep`](https://www.man7.org/linux/man-pages/man1/pgrep.1.html) untuk menemukan pid-nya dan [`pkill`](https://man7.org/linux/man-pages/man1/pgrep.1.html) untuk mematikannya tanpa pernah mengetik pid itu sendiri. (Petunjuk: gunakan flag `-lf`).

1. Misalkan Anda tidak ingin memulai sebuah proses sebelum proses lain selesai. Bagaimana caranya? Dalam latihan ini, proses yang ditunggu selalu `sleep 60 &`. Salah satu caranya adalah perintah [`wait`](https://www.man7.org/linux/man-pages/man1/wait.1p.html). Coba jalankan perintah sleep itu dan buat sebuah `ls` menunggu sampai proses background selesai.

    Namun, cara ini gagal jika kita memulainya dari sesi bash yang berbeda, karena `wait` hanya berfungsi untuk proses anak. Satu hal yang tidak dibahas di catatan: exit status perintah `kill` adalah nol jika berhasil dan bukan nol jika gagal. `kill -0` tidak mengirim sinyal, tetapi memberi exit status bukan nol jika prosesnya tidak ada. Tulis fungsi bash bernama `pidwait` yang menerima sebuah pid dan menunggu sampai proses itu selesai. Gunakan `sleep` supaya CPU tidak terbuang percuma.

## Berkas dan Permission

1. (Lanjutan) Tulis perintah atau skrip untuk mencari secara rekursif berkas yang terakhir diubah di sebuah direktori. Lebih umum lagi, bisakah Anda menampilkan semua berkas terurut dari yang terbaru?

## Terminal Multiplexers

1. Ikuti [tutorial](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/) `tmux` ini, lalu pelajari cara melakukan kustomisasi dasar dengan [langkah-langkah ini](https://www.hamvocke.com/blog/a-guide-to-customizing-your-tmux-conf/).

## Alias dan Dotfile

1. Buat alias `dc` yang mengarah ke `cd` untuk saat Anda salah ketik.

1. Jalankan `history | awk '{$1="";print substr($0,2)}' | sort | uniq -c | sort -n | tail -n 10` untuk melihat 10 perintah yang paling sering Anda pakai, dan pertimbangkan membuat alias yang lebih pendek untuknya. Catatan: ini berlaku untuk Bash; jika memakai ZSH, gunakan `history 1`, bukan hanya `history`.

1. Buat folder untuk dotfile Anda dan siapkan version control-nya.

1. Tambahkan konfigurasi untuk setidaknya satu program, misalnya shell Anda, dengan suatu kustomisasi (untuk permulaan, bisa sesederhana mengustomisasi prompt shell dengan mengatur `$PS1`).

1. Siapkan cara untuk memasang dotfile Anda dengan cepat (dan tanpa kerja manual) di mesin baru. Bisa sesederhana skrip shell yang memanggil `ln -s` untuk setiap berkas, atau gunakan [utilitas khusus](https://dotfiles.github.io/utilities/).

1. Uji skrip pemasangan Anda di mesin virtual yang masih bersih.

1. Pindahkan semua konfigurasi tool Anda saat ini ke repository dotfile.

1. Publikasikan dotfile Anda di GitHub.

## Mesin Jarak Jauh (SSH)

Pasang mesin virtual Linux (atau pakai yang sudah ada) untuk latihan ini. Jika belum mengenal mesin virtual, lihat tutorial [ini](https://hibbard.eu/install-ubuntu-virtual-box/) untuk memasangnya.

1. Buka `~/.ssh/` dan periksa apakah Anda punya pasangan SSH key di sana. Jika belum, buat dengan `ssh-keygen -a 100 -t ed25519`. Sebaiknya gunakan password dan `ssh-agent`; info lebih lanjut [di sini](https://www.ssh.com/ssh/agent).

1. Edit `.ssh/config` supaya memuat entri berikut:

    ```bash
    Host vm
        User username_goes_here
        HostName ip_goes_here
        IdentityFile ~/.ssh/id_ed25519
        LocalForward 9999 localhost:8888
    ```

1. Gunakan `ssh-copy-id vm` untuk menyalin ssh key Anda ke server.

1. Jalankan webserver di VM dengan `python -m http.server 8888`. Akses webserver itu dengan membuka `http://localhost:9999` di mesin Anda.

1. Edit konfigurasi server SSH dengan `sudo vim /etc/ssh/sshd_config`, lalu nonaktifkan autentikasi password dengan mengubah nilai `PasswordAuthentication`. Nonaktifkan login root dengan mengubah nilai `PermitRootLogin`. Restart layanan `ssh` dengan `sudo service sshd restart`. Coba ssh lagi.

1. (Tantangan) Pasang [`mosh`](https://mosh.org/) di VM dan buat koneksi. Lalu putuskan network adapter server/VM. Bisakah mosh pulih dengan baik?

1. (Tantangan) Cari tahu kegunaan flag `-N` dan `-f` di `ssh`, lalu temukan perintah untuk melakukan port forwarding di background.
