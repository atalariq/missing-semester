---
layout: lecture-id
title: "Editor"
presenter: Anish
date: 2019-01-22
order: 1
video:
  aspect: 62.5
  id: 1vLcusYSrI4
lang: id
permalink: /id/2019/editors/
---

# Pentingnya Editor

Sebagai programmer, sebagian besar waktu kita habis untuk mengedit berkas teks biasa. Ada baiknya meluangkan waktu untuk mempelajari editor yang sesuai dengan kebutuhan Anda.

Bagaimana cara mempelajari editor baru? Paksa diri Anda memakainya untuk sementara waktu, meskipun produktivitas Anda sempat terhambat. Hasilnya akan segera terasa (dua minggu cukup untuk mempelajari dasarnya).

Kami akan mengajarkan Vim, tetapi kami menganjurkan Anda mencoba editor lain juga. Pilihannya sangat pribadi, dan orang punya [pendapat yang kuat](https://en.wikipedia.org/wiki/Editor_war) soal ini.

Kami tidak bisa mengajarkan cara memakai editor yang ampuh dalam 50 menit, jadi kami akan berfokus mengajarkan dasarnya, menunjukkan sebagian fungsi yang lebih lanjut, dan memberi Anda sumber belajar untuk menguasainya. Kami mengajarkannya dalam konteks Vim, tetapi sebagian besar gagasannya berlaku juga di editor ampuh lain yang Anda pakai (dan jika tidak, mungkin sebaiknya Anda tidak memakai editor itu!).

![Kurva belajar editor](/2019/files/editor-learning-curves.jpg)

<!-- source: https://blogs.msdn.microsoft.com/steverowe/2004/11/17/code-editor-learning-curves/ -->

Grafik kurva belajar editor itu mitos. Mempelajari dasar editor yang ampuh cukup mudah (meskipun mungkin perlu bertahun-tahun untuk menguasainya).

Editor apa yang populer saat ini? Lihat [survei Stack Overflow](https://insights.stackoverflow.com/survey/2018/#development-environments-and-tools) ini (mungkin ada bias karena pengguna Stack Overflow belum tentu mewakili programmer secara keseluruhan).

## Editor Command-line

Meskipun pada akhirnya Anda memilih editor GUI, ada baiknya mempelajari editor command-line supaya mudah mengedit berkas di mesin jarak jauh.

# Nano

Nano adalah editor command-line yang sederhana.

- Bergerak dengan tombol panah
- Semua shortcut lain (simpan, keluar) ditampilkan di bagian bawah

# Vim

Vi/Vim adalah editor teks yang ampuh. Vim adalah program command-line yang biasanya terpasang di mana-mana, sehingga praktis untuk mengedit berkas di mesin jarak jauh.

Vim juga punya versi grafis, seperti GVim dan [MacVim](https://macvim-dev.github.io/macvim/). Versi ini menyediakan fitur tambahan seperti warna 24-bit, menu, dan popup.

## Filosofi Vim

- Saat memprogram, sebagian besar waktu Anda habis untuk membaca/mengedit, bukan menulis
    - Vim adalah editor **modal**: ada mode berbeda untuk menyisipkan teks dan untuk memanipulasi teks
- Vim bisa diprogram (dengan Vimscript dan juga bahasa lain seperti Python)
- Antarmuka Vim itu sendiri seperti bahasa pemrograman
    - Penekanan tombol (dengan nama yang mudah diingat) adalah perintah
    - Perintah bisa digabungkan
- Jangan memakai mouse: terlalu lambat
- Editor sebaiknya bekerja secepat Anda berpikir

## Pengantar Vim

### Mode

Vim menampilkan mode saat ini di kiri bawah.

- Normal mode: untuk bergerak di dalam berkas dan melakukan pengeditan
    - Habiskan sebagian besar waktu Anda di sini
- Insert mode: untuk menyisipkan teks
- Visual mode (visual, line, atau block): untuk memilih blok teks

Anda berpindah mode dengan menekan `<ESC>` untuk kembali dari mode apa pun ke normal mode. Dari normal mode, masuk ke insert mode dengan `i`, visual mode dengan `v`, visual line mode dengan `V`, dan visual block mode dengan `<C-v>`.

Tombol `<ESC>` sangat sering dipakai di Vim: pertimbangkan memetakan ulang Caps Lock ke Escape.

### Dasar-dasar

Perintah ex Vim dijalankan lewat `:{command}` di normal mode.

- `:q` keluar (menutup window)
- `:w` save
- `:wq` menyimpan dan keluar
- `:e {name of file}` membuka berkas untuk diedit
- `:ls` menampilkan buffer yang terbuka
- `:help {topic}` membuka bantuan
    - `:help :w` membuka bantuan untuk perintah ex `:w`
    - `:help w` membuka bantuan untuk pergerakan `w`

### Berpindah Posisi

Vim mengutamakan pergerakan yang efisien. Jelajahi berkas dalam Normal mode.

- Nonaktifkan tombol panah untuk menghindari kebiasaan buruk
```vim
nnoremap <Left> :echoe "Use h"<CR>
nnoremap <Right> :echoe "Use l"<CR>
nnoremap <Up> :echoe "Use k"<CR>
nnoremap <Down> :echoe "Use j"<CR>
```
- Pergerakan dasar: `hjkl` (kiri, bawah, atas, kanan)
- Kata: `w` (kata berikutnya), `b` (awal kata), `e` (akhir kata)
- Baris: `0` (awal baris), `^` (karakter pertama yang bukan spasi), `$` (akhir baris)
- Layar: `H` (atas layar), `M` (tengah layar), `L` (bawah layar)
- Berkas: `gg` (awal berkas), `G` (akhir berkas)
- Nomor baris: `:{number}<CR>` atau `{number}G` (baris {number})
- Lain-lain: `%` (pasangan yang cocok)
- Find: `f{character}`, `t{character}`, `F{character}`, `T{character}`
    - find/to maju/mundur ke {character} di baris saat ini
- Mengulang N kali: `{number}{movement}`, misalnya `10j` bergerak 10 baris ke bawah
- Pencarian: `/{regex}`, `n` / `N` untuk berpindah antar-kecocokan

### Memilih Teks

Mode-mode visual:

- Visual
- Visual Line
- Visual Block

Gunakan tombol pergerakan untuk memilih teks.

### Memanipulasi teks

Semua yang dulu Anda lakukan dengan mouse kini dilakukan dengan keyboard (dan perintah ampuh yang bisa digabungkan).

- `i` masuk ke insert mode
    - tetapi untuk memanipulasi/menghapus teks, sebaiknya gunakan lebih dari sekadar backspace
- `o` / `O` menyisipkan baris di bawah / di atas
- `d{motion}` menghapus {motion}
    - misalnya `dw` menghapus kata, `d$` menghapus sampai akhir baris, `d0` menghapus sampai awal baris
- `c{motion}` mengubah {motion}
    - misalnya `cw` mengubah kata
    - seperti `d{motion}` diikuti `i`
- `x` menghapus karakter (sama dengan `dl`)
- `s` mengganti karakter (sama dengan `xi`)
- visual mode + manipulasi
    - pilih teks, lalu `d` untuk menghapus atau `c` untuk mengubahnya
- `u` untuk undo, `<C-r>` untuk redo
- Masih banyak lagi yang bisa dipelajari: misalnya, `~` membalik huruf besar/kecil sebuah karakter

### Sumber Belajar

- `vimtutor`, program command-line untuk mengajari Anda vim
- [Vim Adventures](https://vim-adventures.com/), game untuk mempelajari Vim

## Menyesuaikan Vim

Vim disesuaikan lewat berkas konfigurasi teks biasa di `~/.vimrc` (berisi perintah Vimscript). Mungkin ada banyak pengaturan dasar yang ingin Anda aktifkan.

Lihat dotfile orang lain di GitHub untuk mencari inspirasi, tetapi usahakan tidak menyalin-tempel konfigurasi mereka secara utuh. Baca, pahami, dan ambil yang Anda perlukan.

Beberapa kustomisasi yang bisa dipertimbangkan:

- Syntax highlighting: `syntax on`
- Skema warna
- Nomor baris: `set nu` / `set rnu`
- Backspace yang bisa menghapus apa saja: `set backspace=indent,eol,start`

## Vim tingkat lanjut

Berikut beberapa contoh yang menunjukkan keampuhan editor ini. Kami tidak bisa mengajarkan semuanya, tetapi Anda akan mempelajarinya sambil jalan. Pedoman yang baik: setiap kali memakai editor dan berpikir "pasti ada cara yang lebih baik", kemungkinan memang ada: cari di internet.

### Mencari dan Mengganti Teks

perintah `:s` (substitute) ([dokumentasi](https://vim.fandom.com/wiki/Search_and_replace)).

- `%s/foo/bar/g`
    - ganti foo dengan bar di seluruh berkas
- `%s/\[.*\](\(.*\))/\1/g`
    - ganti tautan Markdown bernama dengan URL biasa

### Beberapa window

- `sp` / `vsp` untuk membagi window
- Buffer yang sama bisa punya beberapa tampilan.

### Dukungan mouse

- `set mouse+=a`
    - bisa klik, scroll, dan memilih

### Macros

- `q{character}` untuk mulai merekam macro di register `{character}`
- `q` untuk berhenti merekam
- `@{character}` memutar ulang macro
- Eksekusi macro berhenti jika terjadi error
- `{number}@{character}` menjalankan macro sebanyak {number} kali
- Macro bisa bersifat rekursif
    - kosongkan dulu macro dengan `q{character}q`
    - rekam macro, dengan `@{character}` untuk memanggil macro itu secara rekursif (tidak melakukan apa-apa sampai perekaman selesai)
- Contoh: mengonversi xml ke json ([berkas](/2019/files/example-data.xml))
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

## Memperluas Vim

Ada banyak sekali plugin untuk memperluas vim.

Pertama, siapkan plugin manager seperti [vim-plug](https://github.com/junegunn/vim-plug), [Vundle](https://github.com/VundleVim/Vundle.vim), atau [pathogen.vim](https://github.com/tpope/vim-pathogen).

Beberapa plugin yang bisa dipertimbangkan:

- [ctrlp.vim](https://github.com/kien/ctrlp.vim): fuzzy file finder
- [vim-fugitive](https://github.com/tpope/vim-fugitive): integrasi git
- [vim-surround](https://github.com/tpope/vim-surround): memanipulasi "surrounding"
- [gundo.vim](https://github.com/sjl/gundo.vim): menelusuri pohon undo
- [nerdtree](https://github.com/scrooloose/nerdtree): file explorer
- [syntastic](https://github.com/vim-syntastic/syntastic): pemeriksaan sintaks
- [vim-easymotion](https://github.com/easymotion/vim-easymotion): magic motions
- [vim-over](https://github.com/osyo-manga/vim-over): pratinjau substitusi

Daftar plugin:

- [Vim Awesome](https://vimawesome.com/)

## Vim-mode di Program Lain

Untuk banyak editor populer (misalnya vim dan emacs), banyak tool lain mendukung emulasi
editor.

- Shell
    - bash: `set -o vi`
    - zsh: `bindkey -v`
    - `export EDITOR=vim` (environment variable yang dipakai program seperti `git`)
- `~/.inputrc`
    - `set editing-mode vi`

Bahkan ada ekstensi keybinding vim untuk [browser](https://vim.fandom.com/wiki/Vim_key_bindings_for_web_browsers) web. Beberapa yang populer adalah [Vimium](https://chrome.google.com/webstore/detail/vimium/dbepggeogbaibhgnhhndojpepiihcmeb?hl=en) untuk Google Chrome dan [Tridactyl](https://github.com/tridactyl/tridactyl) untuk Firefox.


## Sumber Belajar

- [Vim Tips Wiki](https://vim.fandom.com/wiki/Vim_Tips_Wiki)
- [Vim Advent Calendar](https://vimways.org/2018/): berbagai tip Vim
- [Neovim](https://neovim.io/) adalah implementasi ulang vim modern yang pengembangannya lebih aktif.
- [Vim Golf](https://www.vimgolf.com/): berbagai tantangan Vim

{% comment %}
# Resources

TODO resources for other editors?
{% endcomment %}

# Latihan

1. Cobalah beberapa editor. Coba setidaknya satu editor command-line (misalnya Vim) dan setidaknya satu editor GUI (misalnya Atom). Belajarlah lewat tutorial seperti `vimtutor` (atau padanannya untuk editor lain). Supaya benar-benar merasakan editor baru, berkomitmenlah untuk hanya memakai editor itu selama beberapa hari dalam pekerjaan Anda.

1. Sesuaikan editor Anda. Cari tip dan trik di internet, dan lihat konfigurasi orang lain (sering kali dokumentasinya bagus).

1. Coba plugin untuk editor Anda.

1. Berkomitmenlah memakai editor yang ampuh selama setidaknya beberapa minggu: pada saat itu manfaatnya mestinya mulai terasa. Pada suatu titik, Anda seharusnya bisa membuat editor bekerja secepat Anda berpikir.

1. Pasang linter (misalnya pyflakes untuk python), hubungkan ke editor Anda, dan uji bahwa linter itu berfungsi.
