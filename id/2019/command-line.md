---
layout: lecture-id
title: "Command-line environment"
presenter: Jose
date: 2019-01-17
order: 1
video:
  aspect: 62.5
  id: i0rf1gpKL1E
lang: id
permalink: /id/2019/command-line/
---

## Alias & Fungsi

Seperti bisa Anda bayangkan, mengetik perintah panjang dengan banyak flag atau opsi panjang bisa melelahkan. Untungnya, sebagian besar shell mendukung **alias**. Misalnya, alias di bash punya struktur berikut (perhatikan bahwa tidak ada spasi di sekitar tanda `=`):

```bash
alias alias_name="command_to_alias"
```

<!-- We can alias common flags for our commands like `alias ll=ls -ltAh`. Alias can be composed  -->

Alias punya banyak kegunaan praktis

```bash
# Alias can summarize good default flags
alias ll="ls -lh"

# Save a lot of typing for common commands
alias gc="git commit"

# Alias can overwrite existing commands
alias mv="mv -i"
alias mkdir="mkdir -p"

# Alias can be composed
alias la="ls -A"
alias lla="la -l"

# To ignore an alias run it prepended with \
\ls
# Or can be disabled using unalias
unalias la

```
<!--
To get rid of an alias you can run `unalias alias_name` or to ignore alias when running a command you can prepend the command with a backward slash `\alias_name`. This is convenient when an alias is overwriting an existing name. -->


Namun, dalam banyak skenario alias bisa terlalu terbatas, terutama saat Anda ingin merangkai beberapa perintah yang menerima argumen yang sama. Alternatifnya adalah **fungsi**, yang berada di tengah-tengah antara alias dan skrip shell kustom.

Berikut contoh fungsi yang membuat direktori lalu masuk ke dalamnya.

```bash
mcd () {
    mkdir -p $1
    cd $1
}
```

Secara default, alias dan fungsi tidak bertahan antar-sesi shell. Supaya alias menetap, Anda perlu menuliskannya di salah satu berkas skrip startup shell seperti `.bashrc` atau `.zshrc`. Saran saya, tulis alias secara terpisah di `.alias`, lalu jalankan `source` untuk berkas itu dari berbagai berkas konfigurasi shell Anda.

<!-- Lastly, if you decide to alias any of these tools with the "improved" version, e.g. `alias bat=cat` it is useful to know that you can tell bash to ignore aliases by doing `\cat` and ignore both aliases and functions by doing `command cat` -->

## Shell dan Framework

Pada materi shell dan scripting, kita membahas shell `bash` karena sejauh ini paling luas tersebar dan menjadi opsi default di sebagian besar sistem. Meski begitu, bash bukan satu-satunya pilihan.

Misalnya, shell `zsh` adalah superset dari `bash` dan menyediakan banyak fitur praktis secara bawaan, seperti:

- Globbing yang lebih cerdas, `**`
- Inline globbing/wildcard expansion
- Koreksi ejaan
- Tab completion/pemilihan yang lebih baik
- Ekspansi path (`cd /u/lo/b` akan diekspansi menjadi `/usr/local/bin`)

Selain itu, banyak shell bisa disempurnakan dengan **framework**. Ada framework umum yang populer seperti [prezto](https://github.com/sorin-ionescu/prezto) atau [oh-my-zsh](https://github.com/robbyrussell/oh-my-zsh), dan ada yang lebih kecil dan berfokus pada fitur tertentu, misalnya [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) atau [zsh-history-substring-search](https://github.com/zsh-users/zsh-history-substring-search). Shell lain seperti [fish](https://fishshell.com/) sudah menyertakan banyak fitur ramah pengguna ini secara default. Beberapa fiturnya antara lain:

- Right prompt
- Command syntax highlighting
- History substring search
- manpage based flag completions
- Autocompletion yang lebih cerdas
- Tema prompt

Yang perlu diperhatikan saat memakai framework ini: jika kode yang dijalankannya kurang optimal atau terlalu banyak, shell Anda bisa mulai melambat. Anda selalu bisa melakukan profiling dan menonaktifkan fitur yang jarang dipakai atau tidak Anda anggap lebih penting daripada kecepatan.

## Terminal Emulator & Multiplexer

Selain menyesuaikan shell, ada baiknya meluangkan waktu untuk menentukan pilihan **terminal emulator** dan pengaturannya. Ada banyak terminal emulator (lihat [perbandingan ini](https://anarc.at/blog/2018-04-12-terminal-emulators-1/)).

Karena Anda mungkin akan menghabiskan ratusan hingga ribuan jam di terminal, mempelajari pengaturannya akan terbayar. Beberapa aspek yang mungkin ingin Anda ubah di terminal:

- Pilihan font
- Skema warna
- Shortcut keyboard
- Dukungan tab/pane
- Konfigurasi scrollback
- Performa (beberapa terminal yang lebih baru seperti [Alacritty](https://github.com/jwilm/alacritty) menawarkan akselerasi GPU)

**Terminal multiplexer** seperti [tmux](https://github.com/tmux/tmux) juga layak disebut. `tmux` memungkinkan Anda membagi beberapa sesi shell dalam pane dan tab. Tool ini juga mendukung attach dan detach, yang sangat umum dipakai ketika Anda bekerja di server jarak jauh dan ingin shell tetap berjalan tanpa harus menjalankan disown pada proses saat ini (secara default, proses Anda dihentikan saat logout). Dengan `tmux`, Anda bisa keluar-masuk tata letak terminal yang kompleks. Seperti terminal emulator, `tmux` bisa disesuaikan secara ekstensif dengan mengedit berkas `~/.tmux.conf`.


## Utilitas command-line

Utilitas command line yang secara default ada di sebagian besar sistem operasi berbasis UNIX sudah lebih dari cukup untuk 99% hal yang biasanya perlu Anda lakukan.


Di beberapa subbagian berikut, saya akan membahas tool alternatif yang lebih nyaman dipakai untuk operasi shell yang sangat umum. Beberapa menambahkan fungsi baru yang lebih baik, sedangkan yang lain hanya berfokus menyediakan antarmuka yang lebih sederhana dan intuitif dengan default yang lebih baik.

### `fasd` vs `cd`

Meskipun ekspansi path dan tab autocomplete sudah lebih baik, berpindah direktori bisa terasa berulang. [Fasd](https://github.com/clvv/fasd) (atau [autojump](https://github.com/wting/autojump)) mengatasinya dengan mencatat folder yang baru saja dan sering Anda kunjungi, lalu melakukan fuzzy matching.

Jadi, jika saya pernah mengunjungi path `/home/user/awesome_project/code`, menjalankan `z code` akan melakukan `cd` ke sana. Jika ada beberapa folder bernama code, saya bisa memperjelas dengan `z awe code`, yang kecocokannya lebih dekat. Berbeda dengan autojump, fasd juga menyediakan perintah yang tidak melakukan `cd`, tetapi hanya mengekspansi berkas, folder, atau keduanya yang sering dan/atau baru dipakai.


### `bat` vs `cat`

Meskipun `cat` melakukan tugasnya dengan sempurna, [bat](https://github.com/sharkdp/bat) menyempurnakannya dengan syntax highlighting, paging, nomor baris, dan integrasi git.


### `exa`/`ranger` vs `ls`

`ls` adalah perintah yang bagus, tetapi beberapa default-nya bisa menjengkelkan, seperti menampilkan ukuran dalam byte mentah. [exa](https://github.com/ogham/exa) menyediakan default yang lebih baik

Jika Anda perlu menelusuri banyak folder dan/atau melihat pratinjau banyak berkas, [ranger](https://github.com/ranger/ranger) bisa jauh lebih efisien daripada `cd` dan `cat` berkat antarmukanya yang luar biasa. ranger cukup bisa disesuaikan, dan dengan pengaturan yang tepat Anda bahkan bisa [melihat pratinjau gambar](https://github.com/ranger/ranger/wiki/Image-Previews) di terminal

### `fd` vs `find`

[fd](https://github.com/sharkdp/fd) adalah alternatif `find` yang sederhana, cepat, dan mudah dipakai. Default `find`, seperti keharusan memakai flag `--name` (padahal itu yang Anda inginkan 99% waktu), membuat fd lebih mudah dipakai sehari-hari. fd juga mengenali `git` dan secara default melewati berkas di `.gitignore` dan folder `.git`. Pewarnaan default-nya juga bagus.

### `rg/fzf` vs `grep`

`grep` adalah tool yang bagus, tetapi jika ingin mencari di banyak berkas sekaligus, ada tool yang lebih baik untuk itu. [ack](https://github.com/beyondgrep/ack3), [ag](https://github.com/ggreer/the_silver_searcher), dan [rg](https://github.com/BurntSushi/ripgrep) mencari pola regex secara rekursif di direktori saat ini dengan mematuhi aturan gitignore Anda. Cara kerjanya mirip, tetapi saya memilih `rg` karena sangat cepat mencari di seluruh direktori home saya.

Demikian pula, Anda mungkin mendapati diri berulang kali menjalankan `CMD | grep PATTERN`. [fzf](https://github.com/junegunn/fzf) adalah fuzzy finder command line yang memungkinkan Anda memfilter output hampir semua perintah secara interaktif.

### `rsync` vs `cp/scp`

`mv` dan `scp` sempurna untuk sebagian besar skenario, tetapi saat menyalin/memindahkan banyak berkas, berkas besar, atau ketika sebagian data sudah ada di tujuan, `rsync` jauh lebih baik. `rsync` melewati berkas yang sudah ditransfer, dan dengan flag `--partial`, penyalinan yang sempat terputus bisa dilanjutkan.

### `trash` vs `rm`

`rm` adalah perintah berbahaya, dalam arti berkas yang sudah dihapus tidak bisa dikembalikan. Namun, OS modern tidak berperilaku seperti itu saat Anda menghapus sesuatu di file explorer; berkasnya hanya dipindahkan ke folder Trash, yang dikosongkan secara berkala.

Karena pengelolaan trash berbeda antar-OS, tidak ada satu utilitas CLI yang berlaku umum. Di macOS ada [trash](https://hasseg.org/trash/), dan di linux ada [trash-cli](https://github.com/andreafrancia/trash-cli/), antara lain.

### `mosh` vs `ssh`

`ssh ` adalah tool yang sangat praktis, tetapi jika koneksi Anda lambat, lag-nya bisa mengganggu, dan jika koneksi terputus Anda harus menyambung ulang. [mosh](https://mosh.org/) adalah tool praktis yang memungkinkan roaming, mendukung konektivitas yang putus-nyambung, dan menyediakan local echo yang cerdas.

### `tldr` vs `man`

Sering kali Anda bisa mengetahui fungsi dan opsi sebuah perintah dengan `man` dan flag `-h`/'--help'. Namun, kadang menelusurinya bisa terasa berat jika isinya terperinci

Perintah [tldr](https://github.com/tldr-pages/tldr) adalah sistem dokumentasi yang digerakkan komunitas, tersedia dari command line, dan memberi beberapa contoh sederhana tentang fungsi perintah serta opsi argumen yang paling umum.


### `aunpack` vs `tar/unzip/unrar`

Seperti disinggung [xkcd ini](https://xkcd.com/1168/), opsi `tar` cukup sulit diingat, dan kadang Anda memerlukan tool yang sama sekali berbeda, seperti `unrar` untuk berkas .rar. Paket [atool](https://www.nongnu.org/atool/) menyediakan perintah `aunpack`, yang akan menentukan opsi yang tepat dan selalu menaruh hasil ekstraksi arsip di folder baru.


## Latihan

1. Jalankan `cat .bash_history | sort | uniq -c | sort -rn | head -n 10` (atau `cat .zhistory | sort | uniq -c | sort -rn | head -n 10` untuk zsh) untuk memperoleh 10 perintah yang paling sering dipakai, dan pertimbangkan menulis alias yang lebih pendek untuknya
1. Pilih sebuah terminal emulator dan cari tahu cara mengubah properti berikut:
    - Pilihan font
    - Skema warna. Berapa banyak warna dalam skema standar? Mengapa?
    - Ukuran riwayat scrollback

1. Pasang `fasd` atau software serupa dan tulis fungsi bash/zsh bernama `v` yang melakukan fuzzy matching pada argumen yang diberikan lalu membuka hasil teratas di editor pilihan Anda. Lalu ubah supaya jika ada beberapa kecocokan, Anda bisa memilihnya dengan `fzf`.
1. Karena `fzf` cukup praktis untuk pencarian fuzzy dan riwayat shell sering dicari dengan cara seperti itu, selidiki cara mengaitkan `fzf` ke `^R`. Infonya ada [di sini](https://github.com/junegunn/fzf/wiki/Configuring-shell-key-bindings)
1. Apa fungsi opsi `--bar` di `ack`?
