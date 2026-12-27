---
layout: lecture-id
title: "Command-line Environment"
description: >
  Pelajari job control, terminal multiplexer, dotfile, dan mesin jarak jauh dengan SSH.
thumbnail: /static/assets/thumbnails/2020/lec5.png
date: 2020-01-21
ready: true
video:
  aspect: 56.25
  id: e8BO_dYxk5c
lang: id
permalink: /id/2020/command-line/
---

Di kuliah ini kita akan membahas beberapa cara memperbaiki alur kerja saat memakai shell. Kita sudah cukup lama bekerja dengan shell, tetapi sejauh ini lebih banyak berfokus menjalankan berbagai perintah. Sekarang kita akan melihat cara menjalankan beberapa proses sekaligus sambil tetap memantaunya, cara menghentikan atau menjeda proses tertentu, dan cara menjalankan proses di latar belakang.

Kita juga akan mempelajari berbagai cara menyempurnakan shell dan tool lain, dengan mendefinisikan alias dan mengonfigurasinya lewat dotfile. Keduanya bisa menghemat waktu, misalnya dengan memakai konfigurasi yang sama di semua mesin tanpa harus mengetik perintah panjang. Kita juga akan melihat cara bekerja dengan mesin jarak jauh memakai SSH.


# Job Control

Kadang Anda perlu menginterupsi job yang sedang berjalan, misalnya jika sebuah perintah terlalu lama selesai (seperti `find` yang harus menelusuri struktur direktori sangat besar). Biasanya Anda cukup menekan `Ctrl-C` dan perintahnya akan berhenti. Namun, bagaimana sebenarnya cara kerjanya, dan mengapa kadang prosesnya tidak berhenti?

## Mematikan proses

Shell memakai mekanisme komunikasi UNIX yang disebut _sinyal_ untuk menyampaikan informasi ke proses. Saat menerima sinyal, proses menghentikan eksekusinya, menangani sinyal itu, dan mungkin mengubah alur eksekusi berdasarkan informasi yang dibawanya. Karena itu, sinyal adalah _software interrupt_.

Dalam kasus kita, mengetik `Ctrl-C` membuat shell mengirim sinyal `SIGINT` ke proses.

Berikut contoh minimal program Python yang menangkap `SIGINT` dan mengabaikannya, sehingga tidak lagi berhenti. Untuk menghentikan program ini, kita bisa memakai sinyal `SIGQUIT` dengan mengetik `Ctrl-\`.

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

```
$ python sigint.py
24^C
I got a SIGINT, but I am not stopping
26^C
I got a SIGINT, but I am not stopping
30^\[1]    39913 quit       python sigint.py
```

`SIGINT` dan `SIGQUIT` biasanya terkait dengan permintaan dari terminal, sedangkan sinyal yang lebih umum untuk meminta proses keluar dengan rapi adalah `SIGTERM`. Untuk mengirim sinyal ini, kita bisa memakai perintah [`kill`](https://www.man7.org/linux/man-pages/man1/kill.1.html) dengan sintaks `kill -TERM <PID>`.

## Menjeda proses dan menjalankannya di latar belakang

Sinyal bisa melakukan hal lain selain menghentikan proses. Misalnya, `SIGSTOP` menjeda proses. Di terminal, mengetik `Ctrl-Z` membuat shell mengirim sinyal `SIGTSTP`, singkatan dari Terminal Stop (yaitu versi terminal dari `SIGSTOP`).

Setelah itu, kita bisa melanjutkan job yang dijeda di latar depan atau latar belakang, masing-masing dengan [`fg`](https://www.man7.org/linux/man-pages/man1/fg.1p.html) atau [`bg`](https://man7.org/linux/man-pages/man1/bg.1p.html).

Perintah [`jobs`](https://www.man7.org/linux/man-pages/man1/jobs.1p.html) menampilkan job yang belum selesai di sesi terminal saat ini. Anda bisa merujuk job itu dengan pid-nya (gunakan [`pgrep`](https://www.man7.org/linux/man-pages/man1/pgrep.1.html) untuk mencarinya). Cara yang lebih intuitif adalah merujuk proses dengan simbol persen diikuti nomor job-nya (yang ditampilkan oleh `jobs`). Untuk merujuk job terakhir yang dijalankan di latar belakang, Anda bisa memakai parameter khusus `$!`.

Satu hal lagi yang perlu diketahui: akhiran `&` pada perintah akan menjalankannya di latar belakang dan mengembalikan prompt kepada Anda, meskipun perintah itu tetap memakai STDOUT milik shell, yang bisa mengganggu (gunakan redirection shell untuk mengatasinya).

Untuk memindahkan program yang sudah berjalan ke latar belakang, tekan `Ctrl-Z` lalu jalankan `bg`. Perhatikan bahwa proses di latar belakang tetap merupakan proses anak dari terminal Anda dan akan mati jika terminal ditutup (yang akan mengirim sinyal lain lagi, `SIGHUP`). Untuk mencegahnya, Anda bisa menjalankan program dengan [`nohup`](https://www.man7.org/linux/man-pages/man1/nohup.1.html) (wrapper untuk mengabaikan `SIGHUP`), atau memakai `disown` jika prosesnya sudah berjalan. Alternatif lain adalah memakai terminal multiplexer, yang akan kita lihat di bagian berikutnya.

Berikut contoh sesi yang memperlihatkan beberapa konsep tadi.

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

$ bg %1
[1]  - 18653 continued  sleep 1000

$ jobs
[1]  - running    sleep 1000
[2]  + running    nohup sleep 2000

$ kill -STOP %1
[1]  + 18653 suspended (signal)  sleep 1000

$ jobs
[1]  + suspended (signal)  sleep 1000
[2]  - running    nohup sleep 2000

$ kill -SIGHUP %1
[1]  + 18653 hangup     sleep 1000

$ jobs
[2]  + running    nohup sleep 2000

$ kill -SIGHUP %2

$ jobs
[2]  + running    nohup sleep 2000

$ kill %2
[2]  + 18745 terminated  nohup sleep 2000

$ jobs

```

Sinyal khusus lainnya adalah `SIGKILL`, karena tidak bisa ditangkap oleh proses dan selalu langsung menghentikannya. Namun, efek sampingnya bisa buruk, misalnya meninggalkan proses anak yang yatim (orphan).

Anda bisa mempelajari sinyal ini dan sinyal lainnya lebih lanjut [di sini](https://en.wikipedia.org/wiki/Signal_(IPC)) atau dengan mengetik [`man signal`](https://www.man7.org/linux/man-pages/man7/signal.7.html) atau `kill -l`.


# Terminal Multiplexers

Saat memakai antarmuka command-line, Anda sering ingin menjalankan lebih dari satu hal sekaligus. Misalnya, editor dan program Anda berdampingan. Ini memang bisa dilakukan dengan membuka jendela terminal baru, tetapi terminal multiplexer adalah solusi yang lebih serbaguna.

Terminal multiplexer seperti [`tmux`](https://www.man7.org/linux/man-pages/man1/tmux.1.html) memungkinkan Anda membagi jendela terminal dengan pane dan tab sehingga bisa berinteraksi dengan beberapa sesi shell. Selain itu, sesi terminal bisa dilepas (detach) dan disambungkan kembali (reattach) di lain waktu. Ini sangat memudahkan saat bekerja dengan mesin jarak jauh karena Anda tidak perlu memakai `nohup` dan trik serupa.

Terminal multiplexer paling populer saat ini adalah [`tmux`](https://www.man7.org/linux/man-pages/man1/tmux.1.html). `tmux` sangat bisa dikonfigurasi, dan dengan keybinding-nya Anda bisa membuat banyak tab dan pane serta berpindah di antaranya dengan cepat.

`tmux` mengharuskan Anda mengetahui keybinding-nya, yang semuanya berbentuk `<C-b> x`, artinya: (1) tekan `Ctrl+b`, (2) lepaskan `Ctrl+b`, lalu (3) tekan `x`. `tmux` punya hierarki objek berikut:
- **Session** - session adalah ruang kerja independen dengan satu atau beberapa window
    + `tmux` memulai session baru.
    + `tmux new -s NAME` memulainya dengan nama itu.
    + `tmux ls` menampilkan daftar session saat ini
    + Di dalam `tmux`, mengetik `<C-b> d` melepaskan session saat ini
    + `tmux a` menyambungkan ke session terakhir. Anda bisa memakai flag `-t` untuk menentukan session yang mana

- **Window** - setara dengan tab di editor atau browser, yaitu bagian yang terpisah secara visual dari session yang sama
    + `<C-b> c` membuat window baru. Untuk menutupnya, cukup akhiri shell-nya dengan `<C-d>`
    + `<C-b> N` pergi ke window ke-_N_. Perhatikan bahwa window diberi nomor
    + `<C-b> p` pergi ke window sebelumnya
    + `<C-b> n` pergi ke window berikutnya
    + `<C-b> ,` mengganti nama window saat ini
    + `<C-b> w` menampilkan daftar window saat ini

- **Pane** - seperti split di vim, pane memungkinkan beberapa shell berada di tampilan yang sama.
    + `<C-b> "` membagi pane saat ini secara horizontal
    + `<C-b> %` membagi pane saat ini secara vertikal
    + `<C-b> <direction>` pindah ke pane di _arah_ yang ditentukan. Arah di sini berarti tombol panah.
    + `<C-b> z` mengaktifkan/menonaktifkan zoom untuk pane saat ini
    + `<C-b> [` memulai scrollback. Setelah itu, Anda bisa menekan `<space>` untuk mulai memilih dan `<enter>` untuk menyalin pilihan itu.
    + `<C-b> <space>` berganti-ganti susunan pane.

Untuk bacaan lebih lanjut, [di sini](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/) ada tutorial singkat tentang `tmux`, dan [ini](https://linuxcommand.org/lc3_adv_termmux.php) memuat penjelasan lebih terperinci yang mencakup perintah `screen` aslinya. Anda mungkin juga ingin mengenal [`screen`](https://www.man7.org/linux/man-pages/man1/screen.1.html), karena sudah terpasang di sebagian besar sistem UNIX.

# Aliases

Mengetik perintah panjang dengan banyak flag atau opsi panjang bisa melelahkan. Karena itu, sebagian besar shell mendukung _alias_. Alias shell adalah bentuk singkat dari perintah lain yang otomatis digantikan oleh shell. Misalnya, alias di bash punya struktur berikut:

```bash
alias alias_name="command_to_alias arg1 arg2"
```

Perhatikan bahwa tidak ada spasi di sekitar tanda sama dengan `=`, karena [`alias`](https://www.man7.org/linux/man-pages/man1/alias.1p.html) adalah perintah shell yang menerima satu argumen.

Alias punya banyak kegunaan praktis:

```bash
# Make shorthands for common flags
alias ll="ls -lh"

# Save a lot of typing for common commands
alias gs="git status"
alias gc="git commit"
alias v="vim"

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

Perhatikan bahwa secara default alias tidak bertahan antar-sesi shell. Supaya menetap, alias perlu ditulis di berkas startup shell seperti `.bashrc` atau `.zshrc`, yang akan kita bahas di bagian berikutnya.


# Dotfiles

Banyak program dikonfigurasi dengan berkas teks biasa yang disebut _dotfile_ (karena nama berkasnya diawali `.`, misalnya `~/.vimrc`, sehingga secara default tersembunyi dari daftar direktori `ls`).

Shell adalah salah satu contoh program yang dikonfigurasi dengan berkas seperti ini. Saat dimulai, shell membaca banyak berkas untuk memuat konfigurasinya. Tergantung shell-nya dan apakah sesinya login dan/atau interaktif, keseluruhan prosesnya bisa cukup rumit. [Di sini](https://web.archive.org/web/20260329133158/https://blog.flowblok.id.au/2013-02/shell-startup-scripts.html) ada sumber yang sangat bagus tentang topik ini.

Untuk `bash`, mengedit `.bashrc` atau `.bash_profile` akan berfungsi di sebagian besar sistem. Di sini Anda bisa menuliskan perintah yang ingin dijalankan saat startup, seperti alias yang baru kita bahas atau perubahan pada environment variable `PATH`. Bahkan, banyak program akan meminta Anda menambahkan baris seperti `export PATH="$PATH:/path/to/program/bin"` ke berkas konfigurasi shell supaya binary-nya bisa ditemukan.

Beberapa contoh tool lain yang bisa dikonfigurasi lewat dotfile:

- `bash` - `~/.bashrc`, `~/.bash_profile`
- `git` - `~/.gitconfig`
- `vim` - `~/.vimrc` dan folder `~/.vim`
- `ssh` - `~/.ssh/config`
- `tmux` - `~/.tmux.conf`

Bagaimana sebaiknya Anda menata dotfile? Dotfile sebaiknya berada di foldernya sendiri, di bawah version control, dan di-**symlink** ke tempatnya memakai skrip. Keuntungannya:

- **Mudah dipasang**: jika Anda login ke mesin baru, menerapkan kustomisasi hanya perlu waktu semenit.
- **Portabilitas**: tool Anda akan bekerja dengan cara yang sama di mana saja.
- **Sinkronisasi**: Anda bisa memperbarui dotfile di mana saja dan menjaga semuanya tetap sinkron.
- **Pelacakan perubahan**: Anda mungkin akan memelihara dotfile sepanjang karier pemrograman Anda, dan riwayat versi berguna untuk proyek yang berumur panjang.

Apa yang sebaiknya dimasukkan ke dotfile? Anda bisa mempelajari pengaturan sebuah tool dengan membaca dokumentasi daring atau [man page](https://en.wikipedia.org/wiki/Man_page). Cara lain yang bagus adalah mencari tulisan blog tentang program tertentu, tempat penulisnya menceritakan kustomisasi favorit mereka. Cara lainnya lagi adalah melihat dotfile milik orang lain: ada banyak sekali [repository dotfile](https://github.com/search?o=desc&q=dotfiles&s=stars&type=Repositories) di GitHub --- lihat yang paling populer [di sini](https://github.com/mathiasbynens/dotfiles) (tetapi kami menyarankan Anda tidak menyalin konfigurasi secara membabi buta). [Di sini](https://dotfiles.github.io/) ada sumber bagus lainnya tentang topik ini.

Dotfile semua pengajar kelas ini tersedia untuk umum di GitHub: [Anish](https://github.com/anishathalye/dotfiles), [Jon](https://github.com/jonhoo/configs), [Jose](https://github.com/jjgo/dotfiles).


## Portabilitas

Masalah yang umum pada dotfile adalah konfigurasinya mungkin tidak berfungsi jika Anda bekerja dengan beberapa mesin, misalnya karena sistem operasi atau shell-nya berbeda. Kadang Anda juga ingin suatu konfigurasi hanya berlaku di mesin tertentu.

Ada beberapa trik untuk mempermudahnya. Jika berkas konfigurasinya mendukung, gunakan padanan if-statement untuk menerapkan kustomisasi khusus mesin. Misalnya, shell Anda bisa memuat sesuatu seperti:

```bash
if [[ "$(uname)" == "Linux" ]]; then {do_something}; fi

# Check before using shell-specific features
if [[ "$SHELL" == "zsh" ]]; then {do_something}; fi

# You can also make it machine-specific
if [[ "$(hostname)" == "myServer" ]]; then {do_something}; fi
```

Jika berkas konfigurasinya mendukung, manfaatkan include. Misalnya, `~/.gitconfig` bisa punya pengaturan:

```
[include]
    path = ~/.gitconfig_local
```

Lalu, di setiap mesin, `~/.gitconfig_local` bisa memuat pengaturan khusus mesin itu. Anda bahkan bisa melacaknya di repository terpisah untuk pengaturan khusus mesin.

Gagasan ini juga berguna jika Anda ingin beberapa program berbagi sebagian konfigurasi. Misalnya, jika ingin `bash` dan `zsh` berbagi kumpulan alias yang sama, Anda bisa menulisnya di `.aliases` dan menambahkan blok berikut di keduanya:

```bash
# Test if ~/.aliases exists and source it
if [ -f ~/.aliases ]; then
    source ~/.aliases
fi
```

# Mesin Jarak Jauh

Programmer makin sering memakai server jarak jauh dalam pekerjaan sehari-hari. Jika Anda perlu server jarak jauh untuk men-deploy software backend atau memerlukan server dengan kemampuan komputasi lebih tinggi, Anda akan memakai Secure Shell (SSH). Seperti kebanyakan tool yang sudah dibahas, SSH sangat bisa dikonfigurasi, jadi layak dipelajari.

Untuk masuk ke server dengan `ssh`, jalankan perintah seperti berikut

```bash
ssh foo@bar.mit.edu
```

Di sini kita mencoba ssh sebagai pengguna `foo` ke server `bar.mit.edu`. Server bisa ditentukan dengan URL (seperti `bar.mit.edu`) atau IP (seperti `foobar@192.168.1.42`). Nanti kita akan melihat bahwa dengan mengubah berkas konfigurasi ssh, Anda bisa mengaksesnya cukup dengan sesuatu seperti `ssh bar`.

## Menjalankan perintah

Fitur `ssh` yang sering luput dari perhatian adalah kemampuan menjalankan perintah secara langsung. `ssh foobar@server ls` akan menjalankan `ls` di folder home milik foobar. Ini juga berfungsi dengan pipe, jadi `ssh foobar@server ls | grep PATTERN` akan menjalankan grep secara lokal atas output `ls` dari remote, sedangkan `ls | ssh foobar@server grep PATTERN` akan menjalankan grep di remote atas output lokal `ls`.


## SSH Keys

Autentikasi berbasis kunci memanfaatkan kriptografi kunci publik untuk membuktikan kepada server bahwa klien memiliki kunci privat rahasianya tanpa mengungkapkan kunci itu. Dengan begitu, Anda tidak perlu memasukkan password berulang kali. Meski begitu, kunci privat (sering kali `~/.ssh/id_rsa`, dan belakangan `~/.ssh/id_ed25519`) pada praktiknya adalah password Anda, jadi perlakukan seperti itu.

### Pembuatan kunci

Untuk membuat sepasang kunci, Anda bisa menjalankan [`ssh-keygen`](https://www.man7.org/linux/man-pages/man1/ssh-keygen.1.html).
```bash
ssh-keygen -a 100 -t ed25519 -f ~/.ssh/id_ed25519
```
Sebaiknya pilih passphrase, supaya orang yang memperoleh kunci privat Anda tidak bisa mengakses server yang menerima kunci itu. Gunakan [`ssh-agent`](https://www.man7.org/linux/man-pages/man1/ssh-agent.1.html) atau [`gpg-agent`](https://linux.die.net/man/1/gpg-agent) supaya Anda tidak perlu mengetik passphrase setiap kali.

Jika pernah mengonfigurasi push ke GitHub dengan kunci SSH, Anda mungkin sudah melakukan langkah yang dijelaskan [di sini](https://help.github.com/articles/connecting-to-github-with-ssh/) dan sudah punya pasangan kunci yang valid. Untuk memeriksa apakah kunci Anda punya passphrase dan memvalidasinya, jalankan `ssh-keygen -y -f /path/to/key`.

### Autentikasi berbasis kunci

`ssh` akan melihat `.ssh/authorized_keys` untuk menentukan klien mana yang boleh masuk. Untuk menyalin kunci publik ke sana, Anda bisa memakai:

```bash
cat .ssh/id_ed25519.pub | ssh foobar@remote 'cat >> ~/.ssh/authorized_keys'
```

Cara yang lebih sederhana adalah memakai `ssh-copy-id` jika tersedia:

```bash
ssh-copy-id -i .ssh/id_ed25519 foobar@remote
```

## Menyalin berkas lewat SSH

Ada banyak cara menyalin berkas lewat ssh:

- `ssh+tee`, yang paling sederhana, adalah memakai eksekusi perintah `ssh` dan input STDIN dengan menjalankan `cat localfile | ssh remote_server tee serverfile`. Ingat bahwa [`tee`](https://www.man7.org/linux/man-pages/man1/tee.1.html) menulis output dari STDIN ke berkas.
- [`scp`](https://www.man7.org/linux/man-pages/man1/scp.1.html) lebih praktis saat menyalin berkas/direktori dalam jumlah besar, karena perintah secure copy `scp` bisa dengan mudah menelusuri path secara rekursif. Sintaksnya `scp path/to/local_file remote_host:path/to/remote_file`
- [`rsync`](https://www.man7.org/linux/man-pages/man1/rsync.1.html) lebih baik daripada `scp` karena mendeteksi berkas yang identik di lokal dan remote serta tidak menyalinnya lagi. Tool ini juga memberi kendali lebih rinci atas symlink dan permission, serta punya fitur tambahan seperti flag `--partial` yang bisa melanjutkan penyalinan yang sempat terputus. Sintaks `rsync` mirip dengan `scp`.

## Port Forwarding

Dalam banyak skenario, Anda akan menjumpai software yang listen di port tertentu. Jika ini terjadi di mesin lokal, Anda bisa mengetik `localhost:PORT` atau `127.0.0.1:PORT`. Namun, bagaimana dengan server jarak jauh yang port-nya tidak tersedia langsung lewat jaringan/internet?

Ini disebut _port forwarding_, dan ada dua jenis: Local Port Forwarding dan Remote Port Forwarding (lihat gambar untuk detailnya; gambar diambil dari [posting StackOverflow ini](https://unix.stackexchange.com/questions/115897/whats-ssh-port-forwarding-and-whats-the-difference-between-ssh-local-and-remot)).

**Local Port Forwarding**
![Local Port Forwarding](/static/media/images/local-port-forwarding.png)

**Remote Port Forwarding**
![Remote Port Forwarding](/static/media/images/remote-port-forwarding.png)

Skenario yang paling umum adalah local port forwarding, yaitu ketika layanan di mesin jarak jauh listen di suatu port dan Anda ingin menghubungkan port di mesin lokal supaya meneruskan ke port remote itu. Misalnya, kita menjalankan `jupyter notebook` di server jarak jauh yang listen di port `8888`. Untuk meneruskannya ke port lokal `9999`, kita menjalankan `ssh -L 9999:localhost:8888 foobar@remote_server`, lalu membuka `localhost:9999` di mesin lokal.


## Konfigurasi SSH

Kita sudah membahas banyak argumen yang bisa diberikan. Alternatif yang menggoda adalah membuat alias shell seperti
```bash
alias my_server="ssh -i ~/.ssh/id_ed25519 --port 2222 -L 9999:localhost:8888 foobar@remote_server"
```

Namun, ada alternatif yang lebih baik, yaitu memakai `~/.ssh/config`.

```bash
Host vm
    User foobar
    HostName 172.16.174.141
    Port 2222
    IdentityFile ~/.ssh/id_ed25519
    LocalForward 9999 localhost:8888

# Configs can also take wildcards
Host *.mit.edu
    User foobaz
```

Keuntungan lain memakai berkas `~/.ssh/config` dibandingkan alias adalah program lain seperti `scp`, `rsync`, `mosh`, dan sebagainya juga bisa membacanya dan mengubah pengaturannya menjadi flag yang bersesuaian.


Perhatikan bahwa berkas `~/.ssh/config` bisa dianggap dotfile, dan umumnya tidak masalah jika disertakan bersama dotfile Anda yang lain. Namun, jika Anda membukanya untuk umum, pikirkan informasi yang mungkin Anda berikan kepada orang asing di internet: alamat server, pengguna, port yang terbuka, dan sebagainya. Informasi ini bisa mempermudah beberapa jenis serangan, jadi pertimbangkan baik-baik sebelum membagikan konfigurasi SSH Anda.

Konfigurasi sisi server biasanya ditentukan di `/etc/ssh/sshd_config`. Di sini Anda bisa melakukan perubahan seperti menonaktifkan autentikasi password, mengganti port ssh, mengaktifkan X11 forwarding, dan sebagainya. Pengaturan bisa ditentukan per pengguna.

## Lain-lain

Masalah yang umum saat terhubung ke server jarak jauh adalah koneksi terputus karena komputer dimatikan, masuk mode sleep, atau berganti jaringan. Selain itu, memakai ssh pada koneksi dengan lag besar bisa sangat menjengkelkan. [Mosh](https://mosh.org/), mobile shell, menyempurnakan ssh dengan mendukung koneksi roaming dan konektivitas yang putus-nyambung serta menyediakan local echo yang cerdas.

Kadang lebih praktis untuk me-mount folder jarak jauh. [sshfs](https://github.com/libfuse/sshfs) bisa me-mount folder di server jarak jauh secara lokal, sehingga Anda bisa memakai editor lokal.


# Shell dan Framework

Pada materi shell tool dan scripting, kita membahas shell `bash` karena sejauh ini paling luas tersebar dan menjadi opsi default di sebagian besar sistem. Meski begitu, bash bukan satu-satunya pilihan.

Misalnya, shell `zsh` adalah superset dari `bash` dan langsung menyediakan banyak fitur praktis seperti:

- Globbing yang lebih cerdas, `**`
- Inline globbing/wildcard expansion
- Koreksi ejaan
- Tab completion/pemilihan yang lebih baik
- Ekspansi path (`cd /u/lo/b` akan diekspansi menjadi `/usr/local/bin`)

**Framework** juga bisa menyempurnakan shell Anda. Beberapa framework umum yang populer adalah [prezto](https://github.com/sorin-ionescu/prezto) atau [oh-my-zsh](https://ohmyz.sh/), dan ada juga yang lebih kecil dan berfokus pada fitur tertentu seperti [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) atau [zsh-history-substring-search](https://github.com/zsh-users/zsh-history-substring-search). Shell seperti [fish](https://fishshell.com/) sudah menyertakan banyak fitur ramah pengguna ini secara default. Beberapa fiturnya antara lain:

- Prompt di sisi kanan
- Syntax highlighting untuk perintah
- Pencarian riwayat dengan sebagian teks perintah
- Pelengkapan flag berdasarkan manpage
- Autocompletion yang lebih cerdas
- Tema prompt

Yang perlu diperhatikan saat memakai framework ini: shell Anda mungkin melambat, terutama jika kode yang dijalankannya kurang optimal atau terlalu banyak. Anda selalu bisa melakukan profiling dan menonaktifkan fitur yang jarang dipakai atau tidak Anda anggap lebih penting daripada kecepatan.

# Terminal Emulators

Selain menyesuaikan shell, ada baiknya meluangkan waktu untuk menentukan pilihan **terminal emulator** dan pengaturannya. Ada banyak terminal emulator (lihat [perbandingan ini](https://anarc.at/blog/2018-04-12-terminal-emulators-1/)).

Karena Anda mungkin akan menghabiskan ratusan hingga ribuan jam di terminal, mempelajari pengaturannya akan terbayar. Beberapa aspek yang mungkin ingin Anda ubah di terminal:

- Pilihan font
- Skema warna
- Shortcut keyboard
- Dukungan tab/pane
- Konfigurasi scrollback
- Performa (beberapa terminal yang lebih baru seperti [Alacritty](https://github.com/jwilm/alacritty) atau [kitty](https://sw.kovidgoyal.net/kitty/) menawarkan akselerasi GPU).

# Latihan

## Kontrol job

1. Dari yang sudah kita lihat, perintah seperti `ps aux | grep` bisa dipakai untuk memperoleh pid job lalu menghentikannya, tetapi ada cara yang lebih baik. Mulai job `sleep 10000` di terminal, pindahkan ke latar belakang dengan `Ctrl-Z`, dan lanjutkan eksekusinya dengan `bg`. Sekarang gunakan [`pgrep`](https://www.man7.org/linux/man-pages/man1/pgrep.1.html) untuk menemukan pid-nya dan [`pkill`](https://man7.org/linux/man-pages/man1/pgrep.1.html) untuk menghentikannya tanpa pernah mengetik pid itu sendiri. (Petunjuk: gunakan flag `-af`).

1. Misalkan Anda tidak ingin memulai sebuah proses sebelum proses lain selesai. Bagaimana caranya? Dalam latihan ini, proses pembatasnya selalu `sleep 60 &`. Salah satu caranya adalah memakai perintah [`wait`](https://www.man7.org/linux/man-pages/man1/wait.1p.html). Coba jalankan perintah sleep itu dan buat `ls` menunggu sampai proses di latar belakang selesai.

    Namun, strategi ini gagal jika kita memulainya di sesi bash yang berbeda, karena `wait` hanya berfungsi untuk proses anak. Satu fitur yang belum dibahas di catatan: exit status perintah `kill` bernilai nol jika berhasil dan bukan nol jika gagal. `kill -0` tidak mengirim sinyal, tetapi memberi exit status bukan nol jika prosesnya tidak ada. Tulis fungsi bash bernama `pidwait` yang menerima pid dan menunggu sampai proses itu selesai. Gunakan `sleep` supaya CPU tidak terbuang percuma.

## Terminal multiplexer

1. Ikuti [tutorial](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/) `tmux` ini, lalu pelajari cara melakukan beberapa kustomisasi dasar dengan mengikuti [langkah-langkah ini](https://www.hamvocke.com/blog/a-guide-to-customizing-your-tmux-conf/).

## Aliases

1. Buat alias `dc` yang mengarah ke `cd` untuk berjaga-jaga saat Anda salah ketik.

1.  Jalankan `history | awk '{$1="";print substr($0,2)}' | sort | uniq -c | sort -n | tail -n 10` untuk memperoleh 10 perintah yang paling sering Anda pakai, dan pertimbangkan menulis alias yang lebih pendek untuknya. Catatan: ini berfungsi untuk Bash; jika Anda memakai ZSH, gunakan `history 1`, bukan hanya `history`.


## Dotfiles

Mari membiasakan diri dengan dotfile.
1. Buat folder untuk dotfile Anda dan siapkan version control.
1. Tambahkan konfigurasi untuk setidaknya satu program, misalnya shell Anda, dengan suatu kustomisasi (untuk permulaan, bisa sesederhana menyesuaikan prompt shell dengan mengatur `$PS1`).
1. Siapkan cara untuk memasang dotfile Anda dengan cepat (dan tanpa upaya manual) di mesin baru. Bisa sesederhana skrip shell yang memanggil `ln -s` untuk setiap berkas, atau Anda bisa memakai [utilitas khusus](https://dotfiles.github.io/utilities/).
1. Uji skrip pemasangan Anda di mesin virtual yang masih baru.
1. Pindahkan semua konfigurasi tool Anda saat ini ke repository dotfile.
1. Publikasikan dotfile Anda di GitHub.

## Mesin Jarak Jauh

Pasang mesin virtual Linux (atau gunakan yang sudah ada) untuk latihan ini. Jika belum mengenal mesin virtual, lihat tutorial [ini](https://hibbard.eu/install-ubuntu-virtual-box/) untuk memasangnya.

1. Buka `~/.ssh/` dan periksa apakah Anda sudah punya pasangan kunci SSH di sana. Jika belum, buat dengan `ssh-keygen -a 100 -t ed25519`. Disarankan memakai password dan `ssh-agent`; info lebih lanjut [di sini](https://www.ssh.com/ssh/agent).
1. Edit `.ssh/config` supaya punya entri seperti berikut

    ```bash
    Host vm
        User username_goes_here
        HostName ip_goes_here
        IdentityFile ~/.ssh/id_ed25519
        LocalForward 9999 localhost:8888
    ```
1. Gunakan `ssh-copy-id vm` untuk menyalin kunci ssh Anda ke server.
1. Mulai webserver di VM Anda dengan menjalankan `python -m http.server 8888`. Akses webserver VM itu dengan membuka `http://localhost:9999` di mesin Anda.
1. Edit konfigurasi server SSH dengan `sudo vim /etc/ssh/sshd_config`, lalu nonaktifkan autentikasi password dengan mengubah nilai `PasswordAuthentication`. Nonaktifkan login root dengan mengubah nilai `PermitRootLogin`. Restart layanan `ssh` dengan `sudo service sshd restart`. Coba masuk lewat ssh lagi.
1. (Tantangan) Pasang [`mosh`](https://mosh.org/) di VM dan buat koneksi. Lalu putuskan network adapter server/VM. Bisakah mosh pulih dengan baik?
1. (Tantangan) Cari tahu fungsi flag `-N` dan `-f` di `ssh`, lalu temukan perintah untuk melakukan port forwarding di latar belakang.
