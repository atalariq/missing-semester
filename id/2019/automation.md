---
layout: lecture-id
title: "Otomatisasi"
presenter: Jose
date: 2019-01-24
order: 3
video:
  aspect: 56.25
  id: BaLlAaHz-1k
special: true
lang: id
permalink: /id/2019/automation/
---

Kadang Anda menulis skrip yang melakukan sesuatu, tetapi ingin menjalankannya secara berkala, misalnya tugas backup. Anda selalu bisa menulis solusi *ad hoc* yang berjalan di latar belakang dan aktif secara berkala. Namun, sebagian besar sistem UNIX dilengkapi daemon cron, yang bisa menjalankan tugas dengan frekuensi hingga satu menit sekali berdasarkan aturan sederhana.

Di sebagian besar sistem UNIX, daemon cron, `crond`, berjalan secara default, tetapi Anda selalu bisa memeriksanya dengan `ps aux | grep crond`.

## Crontab

Berkas konfigurasi cron bisa ditampilkan dengan `crontab -l` dan diedit dengan `crontab -e`. Format waktu yang dipakai cron terdiri dari lima field yang dipisahkan spasi, ditambah pengguna dan perintah

- **minute** - Menit ke berapa perintah akan dijalankan, antara '0' dan '59'
- **hour** - Jam berapa perintah akan dijalankan, dalam format 24 jam, dengan nilai antara 0 dan 23 (0 adalah tengah malam)
- **dom** - Day of Month, yaitu tanggal perintah dijalankan. Misalnya, untuk menjalankan perintah setiap tanggal 19, dom diisi 19.
- **month** - Bulan perintah dijalankan; bisa ditulis sebagai angka (0-12) atau nama bulan (misalnya May)
- **dow** - Day of Week, yaitu hari perintah dijalankan; bisa juga berupa angka (0-7) atau nama hari (misalnya sun).
- **user** - Pengguna yang menjalankan perintah.
- **command** - Perintah yang ingin dijalankan. Field ini boleh memuat beberapa kata atau spasi.

Perhatikan bahwa tanda bintang `*` berarti semua, dan tanda bintang diikuti garis miring dan angka berarti setiap nilai ke-n. Jadi, `*/5` berarti setiap lima. Beberapa contoh:

```shell
*/5   *    *   *   *       # Every five minutes
  0   *    *   *   *       # Every hour at o'clock
  0   9    *   *   *       # Every day at 9:00 am
  0   9-17 *   *   *       # Every hour between 9:00am and 5:00pm
  0   0    *   *   5       # Every Friday at 12:00 am
  0   0    1   */2 *       # Every other month, the first day, 12:00am
```
Lebih banyak contoh jadwal crontab yang umum ada di [crontab.guru](https://crontab.guru/examples.html)

## Lingkungan shell dan logging

Jebakan yang umum saat memakai cron adalah cron tidak memuat skrip lingkungan yang dimuat shell pada umumnya, seperti `.bashrc`, `.zshrc`, dan sebagainya, dan secara default tidak mencatat output ke mana pun. Ditambah dengan frekuensi maksimum satu menit sekali, men-debug cronscript awalnya bisa cukup menyusahkan.

Untuk mengatasi soal lingkungan, pastikan Anda memakai path absolut di semua skrip dan mengubah environment variable seperti `PATH` supaya skrip bisa berjalan dengan sukses. Untuk mempermudah logging, sebaiknya tulis crontab dengan format seperti ini


```shell
* * * * *   user  /path/to/cronscripts/every_minute.sh >> /tmp/cron_every_minute.log 2>&1
```

Lalu tulis skripnya di berkas terpisah. Ingat bahwa `>>` menambahkan ke akhir berkas dan `2>&1` mengalihkan `stderr` ke `stdout` (meskipun Anda mungkin ingin memisahkannya).

## Anacron

Satu keterbatasan cron: jika komputer mati atau dalam mode sleep ketika skrip cron seharusnya berjalan, skrip itu tidak dijalankan. Untuk tugas yang sering, ini mungkin tidak masalah, tetapi jika sebuah tugas lebih jarang berjalan, Anda mungkin ingin memastikan tugas itu dijalankan. [anacron](https://linux.die.net/man/8/anacron) bekerja mirip dengan `cron`, tetapi frekuensinya ditentukan dalam hari. Berbeda dengan cron, anacron tidak menganggap mesin berjalan terus-menerus. Karena itu, anacron bisa dipakai di mesin yang tidak menyala 24 jam sehari untuk mengendalikan job rutin harian, mingguan, dan bulanan.


## Latihan

1. Buat skrip yang setiap menit memeriksa folder unduhan Anda untuk mencari berkas gambar (Anda bisa mempelajari [tipe MIME](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types) atau memakai regular expression untuk mencocokkan ekstensi yang umum) dan memindahkannya ke folder Pictures.

1. Tulis skrip cron yang setiap minggu memeriksa paket usang di sistem Anda, lalu meminta Anda memperbaruinya atau memperbaruinya secara otomatis.



{% comment %}

- [fswatch](https://github.com/emcrisostomo/fswatch)
- GUI automation (pyautogui) [Automating the boring stuff Chapter 18](https://automatetheboringstuff.com/chapter18/)
- Ansible/puppet/chef

- https://xkcd.com/1205/
- https://xkcd.com/1319/

{% endcomment %}
