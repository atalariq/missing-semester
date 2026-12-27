---
layout: lecture-id
title: "Mesin Jarak Jauh"
presenter: Jose
date: 2019-01-29
order: 4
video:
  aspect: 62.5
  id: X5c2Y8BCowM
lang: id
permalink: /id/2019/remote-machines/
---

Programmer makin sering memakai server jarak jauh dalam pekerjaan sehari-hari. Jika Anda perlu memakai server jarak jauh untuk men-deploy software backend, atau memerlukan server dengan kemampuan komputasi lebih tinggi, Anda akan memakai Secure Shell (SSH). Seperti kebanyakan tool yang kita bahas, SSH sangat bisa dikonfigurasi, jadi layak dipelajari.


## Menjalankan perintah

Fitur `ssh` yang sering terlewatkan adalah kemampuannya menjalankan perintah secara langsung.

- `ssh foobar@server ls` akan menjalankan ls di folder home milik foobar
- Ini berfungsi dengan pipe, jadi `ssh foobar@server ls | grep PATTERN` akan menjalankan grep secara lokal pada output `ls` dari server, dan `ls | ssh foobar@server grep PATTERN` akan menjalankan grep di server pada output lokal `ls`.

## SSH Keys

Autentikasi berbasis kunci memanfaatkan kriptografi kunci publik untuk membuktikan kepada server bahwa klien memiliki kunci privat rahasia tanpa mengungkapkannya. Dengan begitu, Anda tidak perlu memasukkan password setiap kali. Meski begitu, kunci privat (misalnya `~/.ssh/id_rsa`) pada dasarnya adalah password Anda, jadi perlakukan seperti itu.

- Pembuatan kunci. Untuk membuat pasangan kunci, cukup jalankan `ssh-keygen -t rsa -b 4096`. Jika Anda tidak memilih passphrase, siapa pun yang memperoleh kunci privat Anda bisa mengakses server yang menerima kunci itu, jadi sebaiknya pilih passphrase dan gunakan `ssh-agent` untuk mengelola sesi shell.

Jika pernah menyiapkan push ke Github dengan kunci SSH, Anda mungkin sudah melakukan langkah yang dijelaskan [di sini](https://help.github.com/articles/connecting-to-github-with-ssh/) dan sudah punya pasangan kunci yang valid. Untuk memeriksa apakah Anda punya passphrase dan memvalidasinya, jalankan `ssh-keygen -y -f /path/to/key`.

- Autentikasi berbasis kunci. `ssh` akan melihat `.ssh/authorized_keys` untuk menentukan klien mana yang boleh masuk. Untuk menyalin kunci publik, kita bisa memakai

```bash
cat .ssh/id_dsa.pub | ssh foobar@remote 'cat >> ~/.ssh/authorized_keys'
```

Solusi yang lebih sederhana adalah `ssh-copy-id`, jika tersedia.

```bash
ssh-copy-id -i .ssh/id_dsa.pub foobar@remote
```

## Menyalin berkas lewat ssh

Ada banyak cara menyalin berkas lewat ssh

- `ssh+tee`, yang paling sederhana adalah memakai eksekusi perintah `ssh` dan input stdin dengan `cat localfile | ssh remote_server tee serverfile`
- `scp`, saat menyalin banyak berkas/direktori, perintah secure copy `scp` lebih praktis karena bisa dengan mudah menelusuri path secara rekursif. Sintaksnya `scp path/to/local_file remote_host:path/to/remote_file`
- `rsync` menyempurnakan `scp` dengan mendeteksi berkas yang identik di mesin lokal dan jarak jauh, lalu mencegahnya disalin lagi. rsync juga memberi kontrol yang lebih rinci atas symlink dan permission, serta punya fitur tambahan seperti flag `--partial` yang bisa melanjutkan penyalinan yang sempat terputus. Sintaks `rsync` mirip dengan `scp`.


## Menjalankan proses di latar belakang

Secara default, saat koneksi ssh terputus, proses anak dari shell induk ikut dihentikan. Ada beberapa alternatif

- `nohup` - tool `nohup` memungkinkan sebuah proses tetap hidup saat terminalnya dimatikan. Meskipun ini kadang bisa dicapai dengan `&` dan `disown`, nohup adalah default yang lebih baik. Penjelasan lebih terperinci ada [di sini](https://unix.stackexchange.com/questions/3886/difference-between-nohup-disown-and).

- `tmux`, `screen` - `nohup` memang efektif menjalankan proses di latar belakang, tetapi tidak praktis untuk sesi shell interaktif. Untuk itu, terminal multiplexer seperti `screen` atau `tmux` adalah pilihan yang nyaman karena Anda bisa dengan mudah melakukan detach dan attach lagi ke shell-nya.

Terakhir, jika Anda menjalankan disown pada sebuah program dan ingin menghubungkannya lagi ke terminal saat ini, Anda bisa mempelajari [reptyr](https://github.com/nelhage/reptyr). `reptyr PID` akan mengambil proses dengan id PID dan menghubungkannya ke terminal Anda saat ini.

## Port Forwarding

Dalam banyak skenario, Anda akan menemui software yang bekerja dengan melakukan listen pada port di mesin. Jika ini terjadi di mesin lokal, cukup gunakan `localhost:PORT` atau `127.0.0.1:PORT`, tetapi bagaimana dengan server jarak jauh yang port-nya tidak tersedia langsung lewat jaringan/internet? Ini disebut port forwarding dan ada dua jenis: Local Port Forwarding dan Remote Port Forwarding (lihat gambar untuk penjelasan lebih lanjut; gambar berasal dari [post SO ini](https://unix.stackexchange.com/questions/115897/whats-ssh-port-forwarding-and-whats-the-difference-between-ssh-local-and-remot)).


**Local Port Forwarding**
![Local Port Forwarding](https://i.stack.imgur.com/a28N8.png)

**Remote Port Forwarding**
![Remote Port Forwarding](https://i.stack.imgur.com/4iK3b.png)


Skenario yang paling umum adalah local port forwarding: sebuah layanan di mesin jarak jauh melakukan listen pada suatu port, dan Anda ingin meneruskan port di mesin lokal ke port jarak jauh itu. Misalnya, kita menjalankan `jupyter notebook` di server jarak jauh yang melakukan listen pada port `8888`. Untuk meneruskannya ke port lokal `9999`, kita menjalankan `ssh -L 9999:localhost:8888 foobar@remote_server`, lalu membuka `localhost:9999` di mesin lokal.

## Graphics Forwarding

Kadang meneruskan port tidak cukup karena kita ingin menjalankan program berbasis GUI di server. Anda selalu bisa memakai Remote Desktop Software yang mengirim seluruh Desktop Environment (misalnya RealVNC, Teamviewer, dan sebagainya). Namun, untuk satu tool GUI, SSH menyediakan alternatif yang bagus: Graphics Forwarding.

Flag `-X` memberi tahu SSH untuk melakukan forwarding

 Untuk trusted X11 forwarding, gunakan flag `-Y`.

Catatan terakhir: supaya ini berfungsi, `sshd_config` di server harus memuat opsi berikut

```bash
X11Forwarding yes
X11DisplayOffset 10
```

## Roaming

Gangguan yang umum saat terhubung ke server jarak jauh adalah koneksi terputus karena komputer dimatikan, masuk mode sleep, atau berpindah jaringan. Selain itu, memakai ssh lewat koneksi dengan lag tinggi bisa cukup membuat frustrasi. [Mosh](https://mosh.org/), mobile shell, menyempurnakan ssh dengan mendukung koneksi roaming dan konektivitas yang putus-nyambung, serta menyediakan local echo yang cerdas.

Mosh tersedia di semua distribusi dan package manager yang umum. Mosh memerlukan server ssh yang berfungsi di server. Anda tidak perlu menjadi superuser untuk memasang mosh, tetapi port 60000 sampai 60010 harus terbuka di server (biasanya memang terbuka karena tidak termasuk rentang port istimewa).

Kekurangan `mosh` adalah tidak mendukung port/graphics forwarding saat roaming, jadi jika Anda sering memakainya, `mosh` tidak akan banyak membantu.

## Konfigurasi SSH

### Klien

Kita sudah membahas banyak argumen yang bisa diberikan. Alternatif yang menggoda adalah membuat alias shell seperti `alias my_server="ssh -X -i ~/.ssh/id_rsa -L 9999:localhost:8888 foobar@remote_server"`, tetapi ada alternatif yang lebih baik, yaitu memakai `~/.ssh/config`.

```bash
Host vm
    User foobar
    HostName 172.16.174.141
    Port 22
    IdentityFile ~/.ssh/id_rsa
    RemoteForward 9999 localhost:8888

# Configs can also take wildcards
Host *.mit.edu
    User foobaz
```


Keuntungan lain memakai berkas `~/.ssh/config` daripada alias adalah program lain seperti `scp`, `rsync`, `mosh`, dan sebagainya juga bisa membacanya dan mengubah pengaturan itu menjadi flag yang sesuai.


Perhatikan bahwa berkas `~/.ssh/config` bisa dianggap sebagai dotfile, dan umumnya tidak masalah menyertakannya bersama dotfile Anda yang lain. Namun, jika Anda membuatnya publik, pikirkan informasi yang mungkin Anda berikan kepada orang asing di internet: alamat server, pengguna yang dipakai, port yang terbuka, dan sebagainya. Ini bisa mempermudah beberapa jenis serangan, jadi berhati-hatilah saat membagikan konfigurasi SSH Anda.

Peringatan: Jangan pernah menyertakan kunci RSA Anda ( `~/.ssh/id_rsa*` ) di repository publik!

### Sisi server

Konfigurasi sisi server biasanya ditentukan di `/etc/ssh/sshd_config`. Di sini Anda bisa membuat perubahan seperti menonaktifkan autentikasi password, mengubah port ssh, mengaktifkan X11 forwarding, dan sebagainya. Pengaturan bisa ditentukan per pengguna.

## Filesystem Jarak Jauh

Kadang praktis jika folder jarak jauh bisa di-mount. [sshfs](https://github.com/libfuse/sshfs) bisa me-mount folder di server jarak jauh secara lokal, sehingga Anda bisa memakai editor lokal.

## Latihan

1. Supaya SSH berfungsi, host perlu menjalankan server SSH. Pasang server SSH (seperti OpenSSH) di mesin virtual supaya Anda bisa mengerjakan latihan berikutnya. Untuk mengetahui ip mesin itu, jalankan perintah `ip addr` dan cari field inet (abaikan entri `127.0.0.1`, yang merupakan antarmuka loopback).

1. Buka `~/.ssh/` dan periksa apakah ada pasangan kunci SSH di sana. Jika tidak ada, buat dengan `ssh-keygen -t rsa -b 4096`. Sebaiknya gunakan password dan `ssh-agent`, info selengkapnya [di sini](https://www.ssh.com/ssh/agent).

1. Gunakan `ssh-copy-id` untuk menyalin kunci ke mesin virtual Anda. Uji bahwa Anda bisa melakukan ssh tanpa password. Lalu edit `sshd_config` di server untuk menonaktifkan autentikasi password dengan mengubah nilai `PasswordAuthentication`. Nonaktifkan login root dengan mengubah nilai `PermitRootLogin`.

1. Edit `sshd_config` di server untuk mengubah port ssh, dan periksa bahwa Anda masih bisa melakukan ssh. Jika suatu saat Anda punya server yang terbuka ke publik, port non-default dan login yang hanya memakai kunci akan menahan cukup banyak serangan jahat.

1. Pasang mosh di server/VM Anda, buat koneksi, lalu putuskan adaptor jaringan server/VM itu. Bisakah mosh pulih dengan benar?

1. Kegunaan lain local port forwarding adalah membuat tunnel ke host tertentu lewat server. Jika jaringan Anda memblokir situs web seperti `reddit.com`, Anda bisa membuat tunnel lewat server sebagai berikut:

    - Jalankan `ssh remote_server -L 80:reddit.com:80`
    - Atur `reddit.com` dan `www.reddit.com` ke `127.0.0.1` di `/etc/hosts`
    - Periksa bahwa Anda mengakses situs web itu lewat server
    - Jika tidak jelas terlihat, gunakan situs web seperti [ipinfo.io](https://ipinfo.io/) yang hasilnya berubah sesuai ip publik host Anda.


1. Port forwarding di latar belakang bisa dilakukan dengan mudah memakai beberapa flag tambahan. Pelajari fungsi flag `-N` dan `-f` di `ssh`, lalu cari tahu apa yang dilakukan perintah seperti `ssh -N -f -L 9999:localhost:8888 foobar@remote_server`.


## Rujukan

- [SSH Hacks](https://matt.might.net/articles/ssh-hacks/)
- [Secure Secure Shell](https://stribika.github.io/2015/01/04/secure-secure-shell.html)

{% comment %}
Lecture notes will be available by the start of lecture.
{% endcomment %}
