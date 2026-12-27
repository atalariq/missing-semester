---
layout: lecture-id
title: "Dotfiles"
presenter: Anish
date: 2019-01-24
order: 1
video:
  aspect: 62.5
  id: YSZBWWJw3mI
lang: id
permalink: /id/2019/dotfiles/
---

Banyak program dikonfigurasi dengan berkas teks biasa yang disebut "dotfile" (karena nama berkasnya diawali `.`, misalnya `~/.gitconfig`, sehingga secara default tersembunyi dari daftar direktori `ls`).

Banyak tool yang Anda pakai mungkin punya banyak pengaturan yang bisa disetel dengan cukup rinci. Sering kali tool disesuaikan dengan bahasa khusus, misalnya Vimscript untuk Vim atau bahasa shell itu sendiri untuk shell.

Menyesuaikan tool dengan alur kerja yang Anda sukai akan membuat Anda lebih produktif. Kami menyarankan Anda meluangkan waktu untuk menyesuaikan tool sendiri daripada meng-clone dotfile orang lain dari GitHub.

Anda mungkin sudah punya beberapa dotfile. Beberapa tempat yang bisa dilihat:

- `~/.bashrc`
- `~/.emacs`
- `~/.vim`
- `~/.gitconfig`

Beberapa program tidak menaruh berkasnya langsung di folder home, tetapi di sebuah folder di bawah `~/.config`.

Dotfile tidak hanya untuk aplikasi command line; misalnya, pemutar video [MPV](https://mpv.io/) bisa dikonfigurasi dengan mengedit berkas di bawah `~/.config/mpv`

# Belajar menyesuaikan tool

Anda bisa mempelajari pengaturan sebuah tool dengan membaca dokumentasi daring atau [man page](https://en.wikipedia.org/wiki/Man_page). Cara lain yang bagus adalah mencari tulisan blog tentang program tertentu, tempat penulisnya menceritakan kustomisasi favorit mereka. Cara lainnya lagi adalah melihat dotfile milik orang lain: ada banyak sekali [repository dotfile](https://github.com/search?o=desc&q=dotfiles&s=stars&type=Repositories) di GitHub --- lihat yang paling populer [di sini](https://github.com/mathiasbynens/dotfiles) (tetapi kami menyarankan Anda tidak menyalin konfigurasi secara membabi buta).

# Penataan

Bagaimana sebaiknya Anda menata dotfile? Dotfile sebaiknya berada di foldernya sendiri, di bawah version control, dan di-**symlink** ke tempatnya memakai skrip. Keuntungannya:

- **Mudah dipasang**: jika Anda login ke mesin baru, menerapkan kustomisasi hanya perlu waktu semenit
- **Portabilitas**: tool Anda akan bekerja dengan cara yang sama di mana saja
- **Sinkronisasi**: Anda bisa memperbarui dotfile di mana saja dan menjaga semuanya tetap sinkron
- **Pelacakan perubahan**: Anda mungkin akan memelihara dotfile sepanjang karier pemrograman Anda, dan riwayat versi berguna untuk proyek yang berumur panjang

```shell
cd ~/src
mkdir dotfiles
cd dotfiles
git init
touch bashrc
# create a bashrc with some settings, e.g.:
#     PS1='\w > '
touch install
chmod +x install
# insert the following into the install script:
#     #!/usr/bin/env bash
#     BASEDIR=$(dirname $0)
#     cd $BASEDIR
#
#     ln -s ${PWD}/bashrc ~/.bashrc
git add bashrc install
git commit -m 'Initial commit'
```

# Topik lanjutan

## Kustomisasi khusus mesin

Umumnya Anda ingin konfigurasi yang sama di semua mesin, tetapi kadang Anda ingin sedikit perbedaan di mesin tertentu. Berikut beberapa cara untuk menanganinya:

### Satu branch per mesin

Gunakan version control untuk memelihara satu branch per mesin. Pendekatan ini secara logika sederhana, tetapi bisa cukup merepotkan.

### If statement

Jika berkas konfigurasinya mendukung, gunakan padanan if-statement untuk menerapkan kustomisasi khusus mesin. Misalnya, shell Anda bisa memuat sesuatu seperti:

```shell
if [[ "$(uname)" == "Linux" ]]; then {do_something else}; fi

# Darwin is the architecture name for macOS systems
if [[ "$(uname)" == "Darwin" ]]; then {do_something}; fi

# You can also make it machine specific
if [[ "$(hostname)" == "myServer" ]]; then {do_something}; fi
```

### Include

Jika berkas konfigurasinya mendukung, manfaatkan include. Misalnya, `~/.gitconfig` bisa punya pengaturan:

```
[include]
    path = ~/.gitconfig_local
```

Lalu, di setiap mesin, `~/.gitconfig_local` bisa memuat pengaturan khusus mesin itu. Anda bahkan bisa melacaknya di repository terpisah untuk pengaturan khusus mesin.

Gagasan ini juga berguna jika Anda ingin beberapa program berbagi sebagian konfigurasi. Misalnya, jika ingin `bash` dan `zsh` berbagi kumpulan alias yang sama, Anda bisa menulisnya di `.aliases` dan menambahkan blok berikut di keduanya.

```bash
# Test if ~/.aliases exists and source it
if [ -f ~/.aliases ]; then
    source ~/.aliases
fi
```

# Sumber belajar

- Dotfile para pengajar: [Anish](https://github.com/anishathalye/dotfiles), [Jon](https://github.com/jonhoo/configs), [Jose](https://github.com/jjgo/dotfiles)
- [GitHub does dotfiles](https://dotfiles.github.io/): framework, utilitas, contoh, dan tutorial dotfile
- [Shell startup scripts](https://web.archive.org/web/20260329133158/https://blog.flowblok.id.au/2013-02/shell-startup-scripts.html): penjelasan tentang berbagai berkas konfigurasi yang dipakai shell Anda

# Latihan

1. Buat folder untuk dotfile Anda dan siapkan [version control](/2019/version-control/).

1. Tambahkan konfigurasi untuk setidaknya satu program, misalnya shell Anda, dengan suatu kustomisasi (untuk permulaan, bisa sesederhana menyesuaikan prompt shell dengan mengatur `$PS1`).

1. Siapkan cara untuk memasang dotfile Anda dengan cepat (dan tanpa upaya manual) di mesin baru. Bisa sesederhana skrip shell yang memanggil `ln -s` untuk setiap berkas, atau Anda bisa memakai [utilitas khusus](https://dotfiles.github.io/utilities/).

1. Uji skrip pemasangan Anda di mesin virtual yang masih baru.

1. Pindahkan semua konfigurasi tool Anda saat ini ke repository dotfile.

1. Publikasikan dotfile Anda di GitHub.
