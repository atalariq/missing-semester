---
layout: lecture-id
title: "Editor (Vim)"
description: >
  Pelajari cara memakai Vim, text editor canggih yang dirancang untuk mengedit kode secara efisien.
thumbnail: /static/assets/thumbnails/2020/lec3.png
date: 2020-01-15
ready: true
video:
  aspect: 56.25
  id: a6Q8Na575qc
lang: id
permalink: /id/2020/editors/
---

Menulis teks biasa dan menulis kode adalah kegiatan yang sangat berbeda. Saat memprogram, Anda lebih banyak berpindah berkas, membaca, bernavigasi, dan mengedit kode daripada menulis teks panjang. Jadi, wajar jika ada jenis program yang berbeda untuk menulis teks biasa dan menulis kode (misalnya Microsoft Word dan Visual Studio Code).

Sebagai programmer, kita menghabiskan sebagian besar waktu untuk mengedit kode, jadi meluangkan waktu untuk menguasai editor yang sesuai dengan kebutuhan Anda layak dilakukan. Berikut cara mempelajari editor baru:

- Mulai dengan tutorial (yaitu kuliah ini, ditambah sumber yang kami tunjukkan)
- Tetap gunakan editor itu untuk semua kebutuhan pengeditan teks (meskipun awalnya memperlambat Anda)
- Cari tahu sambil jalan: jika rasanya ada cara yang lebih baik untuk melakukan sesuatu, kemungkinan memang ada

Jika Anda mengikuti cara di atas dan benar-benar berkomitmen memakai program baru itu untuk semua pengeditan teks, perkembangan belajar text editor yang canggih kira-kira seperti ini. Dalam satu atau dua jam, Anda akan mempelajari fungsi dasar editor seperti membuka dan mengedit berkas, menyimpan/keluar, dan berpindah antar-buffer. Setelah 20 jam, Anda seharusnya sudah secepat saat memakai editor lama. Setelah itu, manfaatnya mulai terasa: pengetahuan dan memori otot Anda sudah cukup sehingga editor baru itu menghemat waktu. Text editor modern adalah tool yang canggih dan ampuh, jadi proses belajarnya tidak pernah berhenti: Anda akan makin cepat seiring makin banyak yang dipelajari.

# Editor mana yang sebaiknya dipelajari?

Programmer punya [pendapat yang kuat](https://en.wikipedia.org/wiki/Editor_war) tentang text editor mereka.

Editor mana yang populer saat ini? Lihat [survei Stack Overflow](https://insights.stackoverflow.com/survey/2019/#development-environments-and-tools) ini (mungkin ada bias karena pengguna Stack Overflow belum tentu mewakili programmer secara keseluruhan). [Visual Studio Code](https://code.visualstudio.com/) adalah editor paling populer. [Vim](https://www.vim.org/) adalah editor berbasis command-line yang paling populer.

## Vim

Semua pengajar kelas ini memakai Vim sebagai editor. Vim punya sejarah panjang; berawal dari editor Vi (1976) dan masih terus dikembangkan sampai sekarang. Vim dibangun di atas beberapa gagasan yang sangat menarik, dan karena itu banyak tool mendukung mode emulasi Vim (misalnya, 1,4 juta orang sudah memasang [emulasi Vim untuk VS code](https://github.com/VSCodeVim/Vim)). Vim mungkin layak dipelajari meskipun pada akhirnya Anda beralih ke text editor lain.

Mengajarkan semua fungsi Vim dalam 50 menit tidak mungkin, jadi kita akan berfokus menjelaskan filosofi Vim, mengajarkan dasarnya, menunjukkan beberapa fungsi yang lebih lanjut, dan memberi Anda sumber untuk menguasainya.

# Filosofi Vim

Saat memprogram, sebagian besar waktu Anda dihabiskan untuk membaca/mengedit, bukan menulis. Karena itu, Vim adalah editor _modal_: Vim punya mode yang berbeda untuk menyisipkan teks dan memanipulasi teks. Vim bisa diprogram (dengan Vimscript dan juga bahasa lain seperti Python), dan antarmuka Vim sendiri adalah bahasa pemrograman: penekanan tombol (dengan nama yang mudah diingat) adalah perintah, dan perintah-perintah ini bisa dirangkai. Vim menghindari mouse karena terlalu lambat; tombol panah pun dihindari karena menuntut terlalu banyak gerakan.

Hasilnya adalah editor yang bisa mengimbangi kecepatan berpikir Anda.

# Modal editing

Desain Vim didasarkan pada gagasan bahwa waktu programmer banyak dihabiskan untuk membaca, bernavigasi, dan melakukan pengeditan kecil, bukan menulis teks panjang. Karena itu, Vim punya beberapa mode operasi.

- **Normal**: untuk berpindah-pindah di dalam berkas dan melakukan pengeditan
- **Insert**: untuk menyisipkan teks
- **Replace**: untuk mengganti teks
- **Visual** (biasa, baris, atau blok): untuk memilih blok teks
- **Command-line**: untuk menjalankan perintah

Arti penekanan tombol berbeda di setiap mode operasi. Misalnya, huruf `x` di Insert mode menyisipkan karakter 'x', di Normal mode menghapus karakter di bawah kursor, dan di Visual mode menghapus teks yang dipilih.

Dalam konfigurasi default-nya, Vim menampilkan mode saat ini di kiri bawah. Mode awal/default adalah Normal mode. Umumnya Anda akan lebih sering berada di Normal mode dan Insert mode.

Tekan `<ESC>` (tombol escape) untuk kembali ke Normal mode dari mode mana pun. Dari Normal mode, masuk ke Insert mode dengan `i`, Replace mode dengan `R`, Visual mode dengan `v`, Visual Line mode dengan `V`, Visual Block mode dengan `<C-v>` (Ctrl-V, kadang ditulis `^V`), dan Command-line mode dengan `:`.

Tombol `<ESC>` sangat sering dipakai di Vim: pertimbangkan untuk memetakan Caps Lock ke Escape ([petunjuk macOS](https://vim.fandom.com/wiki/Map_caps_lock_to_escape_in_macOS)) atau membuat [pemetaan alternatif](https://vim.fandom.com/wiki/Avoid_the_escape_key#Mappings) untuk `<ESC>` dengan urutan tombol yang sederhana.

# Dasar-dasar

## Menyisipkan teks

Dari Normal mode, tekan `i` untuk masuk ke Insert mode. Sekarang Vim berperilaku seperti text editor lain sampai Anda menekan `<ESC>` untuk kembali ke Normal mode. Ini, ditambah dasar-dasar tadi, sudah cukup untuk mulai mengedit berkas dengan Vim (meskipun tidak terlalu efisien jika Anda selalu mengedit dari Insert mode).

## Buffer, tab, dan window

Vim mengelola sekumpulan berkas yang terbuka, disebut "buffer". Sebuah sesi Vim punya sejumlah tab, yang masing-masing punya sejumlah window (split pane). Setiap window menampilkan satu buffer. Berbeda dengan program lain yang Anda kenal, seperti browser web, buffer dan window tidak berpasangan satu lawan satu; window hanyalah tampilan. Sebuah buffer bisa terbuka di _beberapa_ window, bahkan di tab yang sama. Ini cukup praktis, misalnya, untuk melihat dua bagian berbeda dari sebuah berkas sekaligus.

Secara default, Vim terbuka dengan satu tab yang berisi satu window.

## Command-line

Command mode bisa dimasuki dengan mengetik `:` di Normal mode. Setelah Anda menekan `:`, kursor akan melompat ke command line di bagian bawah layar. Mode ini punya banyak fungsi, termasuk membuka, menyimpan, dan menutup berkas, serta [keluar dari Vim](https://twitter.com/iamdevloper/status/435555976687923200).

- `:q` keluar (menutup window)
- `:w` save ("write")
- `:wq` menyimpan dan keluar
- `:e {name of file}` membuka berkas untuk diedit
- `:ls` menampilkan buffer yang terbuka
- `:help {topic}` membuka bantuan
    - `:help :w` membuka bantuan untuk perintah `:w`
    - `:help w` membuka bantuan untuk pergerakan `w`

# Antarmuka Vim adalah sebuah bahasa pemrograman

Gagasan terpenting di Vim adalah bahwa antarmukanya sendiri adalah bahasa pemrograman. Penekanan tombol (dengan nama yang mudah diingat) adalah perintah, dan perintah-perintah ini bisa _dirangkai_. Ini membuat perpindahan dan pengeditan menjadi efisien, terutama setelah perintahnya menjadi memori otot.

## Berpindah Posisi

Sebaiknya Anda lebih banyak berada di Normal mode dan memakai perintah pergerakan untuk menelusuri buffer. Pergerakan di Vim juga disebut "noun" (kata benda), karena merujuk ke potongan teks.

- Pergerakan dasar: `hjkl` (kiri, bawah, atas, kanan)
- Kata: `w` (kata berikutnya), `b` (awal kata), `e` (akhir kata)
- Baris: `0` (awal baris), `^` (karakter pertama yang bukan spasi), `$` (akhir baris)
- Layar: `H` (atas layar), `M` (tengah layar), `L` (bawah layar)
- Scroll: `Ctrl-u` (ke atas), `Ctrl-d` (ke bawah)
- Berkas: `gg` (awal berkas), `G` (akhir berkas)
- Nomor baris: `:{number}<CR>` atau `{number}G` (baris {number})
- Lain-lain: `%` (pasangan yang cocok)
- Find: `f{character}`, `t{character}`, `F{character}`, `T{character}`
    - find/to maju/mundur ke {character} di baris saat ini
    - `,` / `;` untuk berpindah antar-kecocokan
- Pencarian: `/{regex}`, `n` / `N` untuk berpindah antar-kecocokan

## Memilih Teks

Mode-mode visual:

- Visual: `v`
- Visual Line: `V`
- Visual Block: `Ctrl-v`

Tombol pergerakan bisa dipakai untuk memilih teks.

## Pengeditan

Semua yang biasa Anda lakukan dengan mouse kini dilakukan dengan keyboard, memakai perintah pengeditan yang dirangkai dengan perintah pergerakan. Di sinilah antarmuka Vim mulai tampak seperti bahasa pemrograman. Perintah pengeditan Vim juga disebut "verb" (kata kerja), karena kata kerja bekerja pada kata benda.

- `i` masuk ke Insert mode
    - tetapi untuk memanipulasi/menghapus teks, sebaiknya gunakan lebih dari sekadar backspace
- `o` / `O` menyisipkan baris di bawah / di atas
- `d{motion}` menghapus {motion}
    - misalnya `dw` menghapus kata, `d$` menghapus sampai akhir baris, `d0` menghapus sampai awal baris
- `c{motion}` mengubah {motion}
    - misalnya `cw` mengubah kata
    - seperti `d{motion}` diikuti `i`
- `x` menghapus karakter (setara dengan `dl`)
- `s` mengganti karakter (setara dengan `cl`)
- Visual mode + manipulasi
    - pilih teks, lalu `d` untuk menghapus atau `c` untuk mengubahnya
- `u` untuk undo, `<C-r>` untuk redo
- `y` untuk menyalin / "yank" (beberapa perintah lain seperti `d` juga menyalin)
- `p` untuk menempel
- Masih banyak lagi yang bisa dipelajari: misalnya, `~` membalik huruf besar/kecil sebuah karakter

## Jumlah Pengulangan (Count)

Anda bisa menggabungkan kata benda dan kata kerja dengan sebuah angka, yang membuat suatu aksi dilakukan sebanyak angka itu.

- `3w` maju 3 kata
- `5j` turun 5 baris
- `7dw` menghapus 7 kata

## Modifiers

Anda bisa memakai modifier untuk mengubah makna kata benda. Contohnya `i`, yang berarti "inner" atau "inside" (bagian dalam), dan `a`, yang berarti "around" (termasuk pembatasnya).

- `ci(` mengubah isi di dalam pasangan tanda kurung saat ini
- `ci[` mengubah isi di dalam pasangan kurung siku saat ini
- `da'` menghapus string berkutip tunggal, termasuk tanda kutipnya

<a id="demo"></a>
# Demo

Berikut implementasi [fizz buzz](https://en.wikipedia.org/wiki/Fizz_buzz) yang salah:

```python
def fizz_buzz(limit):
    for i in range(limit):
        if i % 3 == 0:
            print('fizz')
        if i % 5 == 0:
            print('fizz')
        if i % 3 and i % 5:
            print(i)

def main():
    fizz_buzz(10)
```

Kita akan memperbaiki masalah berikut:

- main tidak pernah dipanggil
- Dimulai dari 0, bukan 1
- Menampilkan "fizz" dan "buzz" di baris terpisah untuk kelipatan 15
- Menampilkan "fizz" untuk kelipatan 5
- Memakai argumen 10 yang di-hard-code, bukan menerima argumen command-line

{% comment %}
- main is never called
  - `G` akhir berkas
  - `o` open new line below
  - type in "if __name__ ..." thing
- starts at 0 instead of 1
  - search for `/range`
  - `ww` to move forward 2 words
  - `i` to insert text, "1, "
  - `ea` to insert after limit, "+1"
- newline for "fizzbuzz"
  - `jj$i` untuk menyisipkan teks di akhir baris
  - add ", end=''"
  - `jj.` to repeat for second print
  - `jjo` to open line below if
  - add "else: print()"
- fizz fizz
  - `ci'` to change fizz
- command-line argument
  - `ggO` to open above
  - "import sys"
  - `/10`
  - `ci(` to "int(sys.argv[1])"
{% endcomment %}

Lihat video kuliah untuk peragaannya. Bandingkan cara perubahan di atas dilakukan dengan Vim dan cara Anda mungkin melakukannya dengan program lain. Perhatikan betapa sedikit penekanan tombol yang diperlukan di Vim, sehingga Anda bisa mengedit secepat Anda berpikir.

# Menyesuaikan Vim

Vim disesuaikan lewat berkas konfigurasi teks biasa di `~/.vimrc` (berisi perintah Vimscript). Mungkin ada banyak pengaturan dasar yang ingin Anda aktifkan.

Kami menyediakan konfigurasi dasar yang terdokumentasi dengan baik sebagai titik awal. Kami menyarankan memakainya karena konfigurasi ini memperbaiki beberapa perilaku default Vim yang aneh. **Unduh konfigurasi kami [di sini](/2020/files/vimrc) dan simpan ke `~/.vimrc`.**

Vim sangat bisa disesuaikan, dan layak meluangkan waktu untuk menjelajahi pilihannya. Anda bisa melihat dotfile orang lain di GitHub untuk inspirasi, misalnya konfigurasi Vim para pengajar ([Anish](https://github.com/anishathalye/dotfiles/blob/master/vimrc), [Jon](https://github.com/jonhoo/configs/blob/master/editor/.config/nvim/init.lua) (memakai [neovim](https://neovim.io/)), [Jose](https://github.com/JJGO/dotfiles/blob/master/vim/.vimrc)). Ada juga banyak tulisan blog bagus tentang topik ini. Usahakan tidak menyalin seluruh konfigurasi orang lain mentah-mentah; bacalah, pahami, dan ambil yang Anda perlukan.

# Memperluas Vim

Ada banyak sekali plugin untuk memperluas Vim. Berbeda dengan saran usang yang mungkin Anda temukan di internet, Anda _tidak_ perlu memakai plugin manager untuk Vim (sejak Vim 8.0). Sebagai gantinya, Anda bisa memakai sistem pengelolaan paket bawaan. Cukup buat direktori `~/.vim/pack/vendor/start/` dan taruh plugin di sana (misalnya lewat `git clone`).

Berikut beberapa plugin favorit kami:

- [ctrlp.vim](https://github.com/ctrlpvim/ctrlp.vim): fuzzy file finder
- [ack.vim](https://github.com/mileszs/ack.vim): code search
- [nerdtree](https://github.com/scrooloose/nerdtree): file explorer
- [vim-easymotion](https://github.com/easymotion/vim-easymotion): magic motions

Kami berusaha tidak memberi daftar plugin yang terlalu panjang di sini. Anda bisa melihat dotfile para pengajar ([Anish](https://github.com/anishathalye/dotfiles), [Jon](https://github.com/jonhoo/configs), [Jose](https://github.com/JJGO/dotfiles)) untuk mengetahui plugin lain yang kami pakai. Lihat [Vim Awesome](https://vimawesome.com/) untuk plugin Vim keren lainnya. Ada juga banyak sekali tulisan blog tentang topik ini: cukup cari "best Vim plugins".

# Vim-mode di program lain

Banyak tool mendukung emulasi Vim. Kualitasnya bervariasi dari bagus hingga sangat bagus; tergantung tool-nya, fitur Vim yang lebih canggih mungkin tidak didukung, tetapi sebagian besar mencakup dasarnya dengan cukup baik.

## Shell

Jika Anda pengguna Bash, gunakan `set -o vi`. Untuk Zsh, `bindkey -v`. Untuk Fish, `fish_vi_key_bindings`. Selain itu, apa pun shell-nya, Anda bisa menjalankan `export EDITOR=vim`. Environment variable ini dipakai untuk menentukan editor mana yang dijalankan ketika sebuah program ingin membuka editor. Misalnya, `git` akan memakai editor ini untuk pesan commit.

## Readline

Banyak program memakai library [GNU Readline](https://tiswww.case.edu/php/chet/readline/rltop.html) untuk antarmuka command-line-nya. Readline juga mendukung emulasi Vim (dasar), yang bisa diaktifkan dengan menambahkan baris berikut ke berkas `~/.inputrc`:

```
set editing-mode vi
```

Dengan pengaturan ini, misalnya, REPL Python akan mendukung binding Vim.

## Lainnya

Bahkan ada ekstensi keybinding vim untuk [browser](https://vim.fandom.com/wiki/Vim_key_bindings_for_web_browsers) web - beberapa yang populer adalah [Vimium](https://chrome.google.com/webstore/detail/vimium/dbepggeogbaibhgnhhndojpepiihcmeb?hl=en) untuk Google Chrome dan [Tridactyl](https://github.com/tridactyl/tridactyl) untuk Firefox. Anda bahkan bisa memperoleh binding Vim di [Jupyter notebook](https://github.com/jupyterlab-contrib/jupyterlab-vim). Ini [daftar panjang](https://reversed.top/2016-08-13/big-list-of-vim-like-software) software dengan keybinding mirip vim.

<a id="advanced-vim"></a>
# Vim tingkat lanjut

Berikut beberapa contoh yang menunjukkan keampuhan editor ini. Kami tidak bisa mengajarkan semuanya, tetapi Anda akan mempelajarinya sambil jalan. Pedoman yang baik: setiap kali memakai editor dan berpikir "pasti ada cara yang lebih baik", kemungkinan memang ada: cari di internet.

## Mencari dan Mengganti Teks

perintah `:s` (substitute) ([dokumentasi](https://vim.fandom.com/wiki/Search_and_replace)).

- `%s/foo/bar/g`
    - ganti foo dengan bar di seluruh berkas
- `%s/\[.*\](\(.*\))/\1/g`
    - ganti tautan Markdown bernama dengan URL biasa

## Beberapa window

- `:sp` / `:vsp` untuk membagi window
- Buffer yang sama bisa punya beberapa tampilan.

<a id="macros"></a>
## Macros

- `q{character}` untuk mulai merekam macro di register `{character}`
- `q` untuk berhenti merekam
- `@{character}` memutar ulang macro
- Eksekusi macro berhenti jika terjadi error
- `{number}@{character}` menjalankan macro sebanyak {number} kali
- Macro bisa bersifat rekursif
    - kosongkan dulu macro dengan `q{character}q`
    - rekam macro, dengan `@{character}` untuk memanggil macro itu secara rekursif (tidak melakukan apa-apa sampai perekaman selesai)
- Contoh: ubah xml menjadi json ([berkas](/2020/files/example-data.xml))
    - Array berisi objek dengan key "name" / "email"
    - Pakai program Python?
    - Pakai sed / regex
        - `g/people/d`
        - `%s/<person>/{/g`
        - `%s/<name>\(.*\)<\/name>/"name": "\1",/g`
        - ...
    - Perintah / macro Vim
        - `Gdd`, `ggdd` menghapus baris terakhir dan pertama
        - Macro untuk memformat satu elemen (register `e`)
            - Pergi ke baris dengan `<name>`
            - `qe^r"f>s": "<ESC>f<C"<ESC>q`
        - Macro untuk memformat satu orang
            - Pergi ke baris dengan `<person>`
            - `qpS{<ESC>j@eA,<ESC>j@ejS},<ESC>q`
        - Macro untuk memformat satu orang lalu pergi ke orang berikutnya
            - Pergi ke baris dengan `<person>`
            - `qq@pjq`
        - Jalankan macro sampai akhir berkas
            - `999@q`
        - Hapus `,` terakhir secara manual dan tambahkan pembatas `[` dan `]`

# Sumber belajar

- `vimtutor` adalah tutorial yang terpasang bersama Vim - jika Vim sudah terpasang, Anda seharusnya bisa menjalankan `vimtutor` dari shell
- [Vim Adventures](https://vim-adventures.com/) adalah game untuk mempelajari Vim
- [Vim Tips Wiki](https://vim.fandom.com/wiki/Vim_Tips_Wiki)
- [Vim Advent Calendar](https://vimways.org/2019/) berisi berbagai tips Vim
- [Vim Golf](https://www.vimgolf.com/) adalah [code golf](https://en.wikipedia.org/wiki/Code_golf) dengan UI Vim sebagai bahasa pemrogramannya
- [Vi/Vim Stack Exchange](https://vi.stackexchange.com/)
- [Vim Screencasts](http://vimcasts.org/)
- [Practical Vim](https://pragprog.com/titles/dnvim2/) (buku)

# Latihan

1. Selesaikan `vimtutor`. Catatan: tampilannya paling baik di jendela terminal [80x24](https://en.wikipedia.org/wiki/VT100) (80 kolom kali 24 baris).
1. Unduh [vimrc dasar](/2020/files/vimrc) kami dan simpan ke `~/.vimrc`. Baca berkas yang diberi komentar lengkap ini (dengan Vim!), lalu amati bagaimana tampilan dan perilaku Vim sedikit berbeda dengan konfigurasi baru.
1. Pasang dan konfigurasikan sebuah plugin:
   [ctrlp.vim](https://github.com/ctrlpvim/ctrlp.vim).
   1. Buat direktori plugin dengan `mkdir -p ~/.vim/pack/vendor/start`
   1. Unduh plugin-nya: `cd ~/.vim/pack/vendor/start; git clone
      https://github.com/ctrlpvim/ctrlp.vim`
   1. Baca [dokumentasi](https://github.com/ctrlpvim/ctrlp.vim/blob/master/readme.md) plugin itu. Coba gunakan CtrlP untuk menemukan berkas dengan masuk ke direktori proyek, membuka Vim, dan memakai command-line Vim untuk menjalankan `:CtrlP`.
    1. Sesuaikan CtrlP dengan menambahkan [konfigurasi](https://github.com/ctrlpvim/ctrlp.vim/blob/master/readme.md#basic-options) ke `~/.vimrc` supaya CtrlP terbuka saat Anda menekan Ctrl-P.
1. Untuk berlatih memakai Vim, ulangi [Demo](#demo) dari kuliah di mesin Anda sendiri.
1. Gunakan Vim untuk _semua_ pengeditan teks selama sebulan ke depan. Setiap kali sesuatu terasa tidak efisien, atau Anda berpikir "pasti ada cara yang lebih baik", coba cari di Google; kemungkinan memang ada. Jika buntu, datanglah ke jam konsultasi atau kirim email kepada kami.
1. Konfigurasikan tool lain supaya memakai binding Vim (lihat petunjuk di atas).
1. Sesuaikan `~/.vimrc` Anda lebih jauh dan pasang lebih banyak plugin.
1. (Lanjutan) Ubah XML menjadi JSON ([berkas contoh](/2020/files/example-data.xml)) dengan macro Vim. Coba lakukan sendiri, tetapi Anda bisa melihat bagian [macro](#macros) di atas jika buntu.
