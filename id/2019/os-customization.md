---
layout: lecture-id
title: "Kustomisasi OS"
presenter: Anish
date: 2019-01-29
order: 3
video:
  aspect: 62.5
  id: epSRVqQzeDo
special: true
lang: id
permalink: /id/2019/os-customization/
---

Ada banyak hal yang bisa Anda lakukan untuk menyesuaikan sistem operasi, melebihi apa yang tersedia di menu pengaturan.

# Memetakan ulang keyboard

Keyboard Anda mungkin punya tombol yang jarang dipakai. Daripada membiarkan tombol yang tidak berguna, Anda bisa memetakannya ulang untuk hal yang berguna.

## Memetakan ulang ke tombol lain

Yang paling sederhana adalah memetakan ulang tombol ke tombol lain. Misalnya, jika jarang memakai tombol caps lock, Anda bisa memetakannya ke sesuatu yang lebih berguna. Pengguna Vim, contohnya, mungkin ingin memetakan caps lock ke escape.

Di macOS, beberapa pemetaan ulang bisa dilakukan lewat pengaturan Keyboard di System Preferences; untuk pemetaan yang lebih rumit, Anda memerlukan software khusus.

## Memetakan ulang ke perintah apa pun

Anda tidak hanya bisa memetakan tombol ke tombol lain: ada tool yang memungkinkan Anda memetakan tombol (atau kombinasi tombol) ke perintah apa pun. Misalnya, Anda bisa membuat command-shift-t membuka window terminal baru.

# Menyesuaikan pengaturan OS yang tersembunyi

## macOS

macOS menyediakan banyak pengaturan berguna lewat perintah `defaults`. Misalnya, Anda bisa membuat ikon Dock dari aplikasi yang disembunyikan menjadi tembus pandang:

```shell
defaults write com.apple.dock showhidden -bool true
```

Tidak ada satu daftar yang memuat semua pengaturan yang mungkin, tetapi daftar kustomisasi tertentu bisa ditemukan di internet, seperti [.macos](https://github.com/mathiasbynens/dotfiles/blob/master/.macos) milik Mathias Bynens.

# Pengelolaan window

## Tiling window management

[Tiling window management](https://en.wikipedia.org/wiki/Tiling_window_manager) adalah salah satu pendekatan pengelolaan window, yaitu menata window ke dalam frame yang tidak saling menutupi. Di sistem operasi berbasis Linux, Anda bisa memasang tiling window manager; di Windows atau macOS, Anda bisa memasang aplikasi yang memberi perilaku mendekati itu.

## Pengelolaan layar

Anda bisa menyiapkan shortcut keyboard untuk membantu memanipulasi window di beberapa layar.

## Tata letak

Jika ada cara tertentu Anda menata window di layar, daripada "menjalankan" tata letak itu secara manual, Anda bisa membuat skripnya, sehingga menerapkan tata letak itu menjadi sangat mudah.

# Sumber belajar

- [Hammerspoon](https://www.hammerspoon.org/) - otomatisasi desktop macOS
- [Rectangle](https://rectangleapp.com/) - window manager macOS
- [Karabiner](https://karabiner-elements.pqrs.org/) - pemetaan ulang keyboard macOS yang canggih
- [r/unixporn](https://www.reddit.com/r/unixporn/) - screenshot dan dokumentasi konfigurasi keren milik orang lain

# Latihan

1. Cari tahu cara memetakan ulang tombol Caps Lock ke sesuatu yang lebih sering Anda pakai (seperti Escape, Ctrl, atau Backspace).

1. Buat shortcut keyboard global kustom untuk membuka window terminal baru atau window browser baru.

{% comment %}

TODO

- Bitbar / Polybar
- Clipboard Manager (stack/searchable history)

{% endcomment %}
