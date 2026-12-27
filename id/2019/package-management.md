---
layout: lecture-id
title: "Pengelolaan Paket dan Dependensi"
presenter: Anish
date: 2019-01-29
order: 2
video:
  aspect: 56.25
  id: tgvt473T8xA
lang: id
permalink: /id/2019/package-management/
---

Software biasanya dibangun di atas (sekumpulan) software lain, sehingga diperlukan pengelolaan dependensi.

Program pengelola paket/dependensi bersifat khusus untuk tiap bahasa, tetapi banyak di antaranya berbagi gagasan yang sama.

# Repository paket

Paket di-host di _repository paket_. Ada repository yang berbeda untuk bahasa yang berbeda (dan kadang beberapa untuk satu bahasa), seperti [PyPI](https://pypi.org/) untuk Python, [RubyGems](https://rubygems.org/) untuk Ruby, dan [crates.io](https://crates.io/) untuk Rust. Repository ini umumnya menyimpan software (kode sumber dan kadang binary yang sudah dikompilasi untuk platform tertentu) untuk semua versi sebuah paket.

# Semantic versioning

Software berkembang seiring waktu, dan kita memerlukan cara untuk merujuk versinya. Cara sederhananya bisa berupa nomor urut atau hash commit, tetapi ada cara yang lebih baik untuk menyampaikan lebih banyak informasi: nomor versi.

Ada banyak pendekatan; salah satu yang populer adalah [Semantic
Versioning](https://semver.org/):

```
x.y.z
^ ^ ^
| | +- patch
| +--- minor
+----- major
```

Naikkan versi **major** saat Anda membuat perubahan API yang tidak kompatibel.

Naikkan versi **minor** saat Anda menambahkan fungsi dengan cara yang backward-compatible.

Naikkan **patch** saat Anda membuat perbaikan bug yang backward-compatible.

Misalnya, jika Anda bergantung pada fitur yang diperkenalkan di `v1.2.0` sebuah software, Anda bisa memasang `v1.x.y` untuk versi minor `x >= 2` mana pun dan versi patch `y` mana pun. Anda perlu memasang versi major `1` (karena `2` bisa memperkenalkan perubahan yang tidak backward-compatible), dan perlu versi minor `>= 2` (karena Anda bergantung pada fitur yang diperkenalkan di versi minor itu). Anda bisa memakai versi minor atau patch mana pun yang lebih baru karena versi itu seharusnya tidak memperkenalkan perubahan yang tidak backward-compatible.

# Lock file

Selain menentukan versi, ada baiknya memastikan bahwa _isi_ dependensi tidak berubah untuk mencegah manipulasi. Beberapa tool memakai _lock file_ untuk mencantumkan hash kriptografis dependensi (beserta versinya) yang diperiksa saat paket dipasang.

# Menentukan versi

Tool sering memungkinkan Anda menentukan versi dengan beberapa cara, seperti:

- versi persis, misalnya `2.3.12`
- versi major minimum, misalnya `>= 2`
- versi major tertentu dan versi patch minimum, misalnya `>= 2.3, <3.0`

Menentukan versi persis bisa menguntungkan untuk menghindari perilaku yang berbeda akibat dependensi yang terpasang (ini seharusnya tidak terjadi jika semua dependensi mengikuti semver dengan patuh, tetapi kadang orang membuat kesalahan). Menentukan persyaratan minimum punya keuntungan: perbaikan bug bisa ikut terpasang (misalnya upgrade patch).

# Dependency resolution

Package manager memakai berbagai algoritma dependency resolution untuk memenuhi persyaratan dependensi. Ini sering menjadi sulit jika dependensinya kompleks (misalnya sebuah paket bisa menjadi dependensi tidak langsung dari beberapa dependensi tingkat atas, dan versi yang diperlukan bisa berbeda). Tingkat kecanggihan dependency resolution berbeda-beda antar-package manager, tetapi ini perlu diketahui: Anda mungkin perlu memahaminya saat men-debug dependensi.

# Virtual environment

Jika Anda mengembangkan beberapa proyek software, masing-masing mungkin bergantung pada versi yang berbeda dari software tertentu. Kadang build tool Anda menanganinya secara alami (misalnya dengan mem-build binary statis).

Untuk build tool dan bahasa pemrograman lain, salah satu pendekatannya adalah virtual environment (misalnya dengan tool [virtualenv](https://docs.python-guide.org/dev/virtualenvs/) untuk Python). Daripada memasang dependensi di seluruh sistem, Anda bisa memasangnya per proyek di sebuah virtual environment, lalu _mengaktifkan_ virtual environment yang ingin dipakai saat mengerjakan proyek tertentu.

# Vendoring

Pendekatan lain yang sangat berbeda untuk mengelola dependensi adalah _vendoring_. Daripada memakai dependency manager atau build tool untuk mengambil software, Anda menyalin seluruh kode sumber dependensi ke repository software Anda. Keuntungannya, Anda selalu mem-build dengan versi dependensi yang sama dan tidak perlu mengandalkan repository paket, tetapi meng-upgrade dependensi memerlukan usaha lebih.
