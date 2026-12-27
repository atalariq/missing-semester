---
layout: lecture-id
title: "Potpourri"
description: >
  Pelajari berbagai topik berguna, termasuk keyboard remapping, daemon, backup, API, dan lainnya.
thumbnail: /static/assets/thumbnails/2020/lec10.png
date: 2020-01-29
ready: true
video:
  aspect: 56.25
  id: JZDt-PRq0uo
special: true
lang: id
permalink: /id/2020/potpourri/
---

## Daftar isi

- [Pemetaan ulang keyboard](#keyboard-remapping)
- [Daemon](#daemons)
- [FUSE](#fuse)
- [Backup](#backups)
- [API](#apis)
- [Flag/pola command-line yang umum](#common-command-line-flagspatterns)
- [Window manager](#window-managers)
- [VPN](#vpns)
- [Markdown](#markdown)
- [Hammerspoon (otomasi desktop di macOS)](#hammerspoon-desktop-automation-on-macos)
- [Booting + Live USB](#booting--live-usbs)
- [Docker, Vagrant, VM, Cloud, OpenStack](#docker-vagrant-vms-cloud-openstack)
- [Pemrograman notebook](#notebook-programming)
- [GitHub](#github)

<a id="keyboard-remapping"></a>
## Pemetaan ulang keyboard

Bagi programmer, keyboard adalah metode input utama. Seperti hampir semua hal di komputer, keyboard bisa dikonfigurasi (dan layak dikonfigurasi).

Perubahan paling dasar adalah memetakan ulang (remap) tombol. Ini biasanya melibatkan software yang memantau penekanan tombol; setiap kali tombol tertentu ditekan, software itu mencegat event-nya dan menggantinya dengan event lain untuk tombol yang berbeda. Beberapa contoh:
- Memetakan Caps Lock ke Ctrl atau Escape. Kami (para pengajar) sangat menganjurkan pengaturan ini karena letak Caps Lock sangat nyaman tetapi jarang dipakai.
- Memetakan PrtSc ke Play/Pause musik. Sebagian besar OS punya tombol play/pause.
- Menukar Ctrl dengan tombol Meta (Windows atau Command).

Anda juga bisa memetakan tombol ke perintah apa pun yang Anda pilih. Ini berguna untuk tugas yang sering dilakukan. Dalam hal ini, sebuah software memantau kombinasi tombol tertentu dan menjalankan suatu skrip setiap kali event itu terdeteksi.
- Membuka jendela terminal atau browser baru.
- Menyisipkan teks tertentu, misalnya alamat email Anda yang panjang atau nomor ID MIT Anda.
- Membuat komputer atau layar masuk mode sleep.

Ada pula modifikasi yang lebih kompleks yang bisa Anda konfigurasi:
- Memetakan urutan tombol, misalnya menekan shift lima kali untuk mengaktifkan/menonaktifkan Caps Lock.
- Membedakan pemetaan saat tombol diketuk dan ditahan, misalnya tombol Caps Lock menjadi Esc jika diketuk cepat, tetapi menjadi Ctrl jika ditahan dan dipakai sebagai modifier.
- Membuat pemetaan yang khusus untuk keyboard atau software tertentu.

Beberapa software untuk memulai topik ini:
- macOS - [karabiner-elements](https://karabiner-elements.pqrs.org/), [skhd](https://github.com/koekeishiya/skhd), atau [BetterTouchTool](https://folivora.ai/)
- Linux - [xmodmap](https://wiki.archlinux.org/index.php/Xmodmap) atau [Autokey](https://github.com/autokey/autokey)
- Windows - Bawaan di Control Panel, [AutoHotkey](https://www.autohotkey.com/), atau [SharpKeys](https://www.randyrants.com/category/sharpkeys/)
- QMK - Jika keyboard Anda mendukung firmware kustom, Anda bisa memakai [QMK](https://docs.qmk.fm/) untuk mengonfigurasi perangkat kerasnya langsung, sehingga pemetaannya berfungsi di mesin mana pun yang memakai keyboard itu.

<a id="daemons"></a>
## Daemon

Anda mungkin sudah mengenal konsep daemon, meskipun katanya terasa baru. Sebagian besar komputer punya serangkaian proses yang selalu berjalan di latar belakang, tanpa menunggu pengguna meluncurkan dan berinteraksi dengannya. Proses ini disebut daemon, dan nama program yang berjalan sebagai daemon sering diakhiri `d` sebagai penandanya. Misalnya, `sshd`, daemon SSH, adalah program yang bertugas menerima permintaan SSH yang masuk dan memeriksa apakah pengguna jarak jauh punya kredensial yang diperlukan untuk login.

Di Linux, `systemd` (system daemon) adalah solusi paling umum untuk menjalankan dan menyiapkan proses daemon. Anda bisa menjalankan `systemctl status` untuk menampilkan daftar daemon yang sedang berjalan. Sebagian besar mungkin terdengar asing, tetapi bertanggung jawab atas bagian inti sistem seperti mengelola jaringan, menjawab query DNS, atau menampilkan antarmuka grafis sistem. Interaksi dengan systemd dilakukan lewat perintah `systemctl` untuk menjalankan `enable`, `disable`, `start`, `stop`, `restart`, atau memeriksa `status` layanan (itulah perintah-perintah `systemctl`).

Yang lebih menarik, `systemd` punya antarmuka yang cukup mudah untuk mengonfigurasi dan mengaktifkan daemon (atau layanan) baru. Berikut contoh daemon untuk menjalankan aplikasi Python sederhana. Kita tidak akan membahas detailnya, tetapi seperti terlihat, sebagian besar field-nya cukup jelas dengan sendirinya.

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Custom App
After=network.target

[Service]
User=foo
Group=foo
WorkingDirectory=/home/foo/projects/mydaemon
ExecStart=/usr/bin/local/python3.7 app.py
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Selain itu, jika Anda hanya ingin menjalankan suatu program secara berkala, Anda tidak perlu membuat daemon sendiri; Anda bisa memakai [`cron`](https://www.man7.org/linux/man-pages/man8/cron.8.html), daemon yang sudah dijalankan sistem untuk tugas terjadwal.

<a id="fuse"></a>
## FUSE

Sistem software modern biasanya tersusun dari blok-blok kecil yang dirangkai menjadi satu. Sistem operasi Anda mendukung berbagai backend filesystem karena ada bahasa bersama tentang operasi apa saja yang didukung sebuah filesystem. Misalnya, saat Anda menjalankan `touch` untuk membuat berkas, `touch` melakukan system call ke kernel untuk membuat berkas itu, lalu kernel melakukan panggilan filesystem yang sesuai. Batasannya, filesystem UNIX secara tradisional diimplementasikan sebagai module kernel, dan hanya kernel yang boleh melakukan panggilan filesystem.

[FUSE](https://en.wikipedia.org/wiki/Filesystem_in_Userspace) (Filesystem in User Space) memungkinkan filesystem diimplementasikan oleh program pengguna. FUSE memungkinkan pengguna menjalankan kode user space untuk panggilan filesystem, lalu menjembatani panggilan yang diperlukan ke antarmuka kernel. Dalam praktiknya, ini berarti pengguna bisa mengimplementasikan fungsi apa pun untuk panggilan filesystem.

Misalnya, FUSE bisa dipakai supaya setiap kali Anda melakukan operasi di filesystem virtual, operasi itu diteruskan lewat SSH ke mesin jarak jauh, dijalankan di sana, dan output-nya dikembalikan kepada Anda. Dengan begitu, program lokal melihat berkas itu seolah-olah ada di komputer Anda, padahal sebenarnya ada di server jarak jauh. Inilah pada dasarnya yang dilakukan `sshfs`.

Beberapa contoh menarik filesystem FUSE:
- [sshfs](https://github.com/libfuse/sshfs) - Membuka berkas/folder jarak jauh secara lokal lewat koneksi SSH.
- [rclone](https://rclone.org/commands/rclone_mount/) - Me-mount layanan penyimpanan cloud seperti Dropbox, GDrive, Amazon S3, atau Google Cloud Storage dan membuka datanya secara lokal.
- [gocryptfs](https://nuetzlich.net/gocryptfs/) - Sistem overlay terenkripsi. Berkas disimpan terenkripsi, tetapi setelah FS di-mount, isinya tampil sebagai plaintext di mountpoint.
- [kbfs](https://keybase.io/docs/kbfs) - Filesystem terdistribusi dengan enkripsi end-to-end. Anda bisa punya folder privat, bersama, dan publik.
- [borgbackup](https://borgbackup.readthedocs.io/en/stable/usage/mount.html) - Me-mount backup Anda yang sudah dideduplikasi, dikompresi, dan dienkripsi supaya mudah ditelusuri.

<a id="backups"></a>
## Backup

Data apa pun yang belum di-backup bisa hilang kapan saja, selamanya. Menyalin data itu mudah; mem-backup data secara andal itu sulit. Berikut beberapa dasar backup yang baik dan jebakan dari beberapa pendekatan.

Pertama, salinan data di disk yang sama bukanlah backup, karena disk itu menjadi titik kegagalan tunggal untuk semua data. Demikian pula, drive eksternal di rumah juga merupakan solusi backup yang lemah karena bisa hilang akibat kebakaran/perampokan/dan sebagainya. Praktik yang disarankan adalah punya backup di lokasi lain (off-site).

Solusi sinkronisasi bukanlah backup. Misalnya, Dropbox/GDrive memang praktis, tetapi ketika data terhapus atau rusak, perubahan itu ikut disebarkan. Karena alasan yang sama, solusi mirroring disk seperti RAID bukanlah backup. RAID tidak membantu jika data terhapus, rusak, atau dienkripsi ransomware.

Beberapa fitur inti solusi backup yang baik adalah versioning, deduplikasi, dan keamanan. Versioning memastikan Anda bisa mengakses riwayat perubahan dan memulihkan berkas secara efisien. Solusi backup yang efisien memakai deduplikasi data untuk hanya menyimpan perubahan inkremental dan mengurangi overhead penyimpanan. Soal keamanan, tanyakan apa yang harus diketahui/dimiliki seseorang untuk membaca data Anda dan, yang lebih penting, untuk menghapus semua data beserta backup-nya. Terakhir, memercayai backup secara membabi buta adalah ide buruk; periksa secara rutin bahwa backup itu benar-benar bisa dipakai untuk memulihkan data.

Backup tidak hanya soal berkas lokal di komputer. Dengan pesatnya pertumbuhan aplikasi web, banyak data Anda hanya tersimpan di cloud. Misalnya, webmail, foto media sosial, playlist musik di layanan streaming, atau dokumen daring akan hilang jika Anda kehilangan akses ke akunnya. Sebaiknya simpan salinan offline informasi ini, dan Anda bisa menemukan tool daring yang dibuat orang untuk mengambil dan menyimpan datanya.

Untuk penjelasan lebih terperinci, lihat catatan kuliah 2019 tentang [Backup](/2019/backups).


<a id="apis"></a>
## API

Di kelas ini kita banyak membahas cara memakai komputer lebih efisien untuk tugas _lokal_, tetapi banyak dari pelajaran ini juga berlaku untuk internet yang lebih luas. Sebagian besar layanan daring punya "API" yang memungkinkan Anda mengakses datanya secara terprogram. Misalnya, pemerintah AS punya API untuk prakiraan cuaca, yang bisa Anda pakai untuk memperoleh prakiraan cuaca di shell dengan mudah.

Sebagian besar API ini punya format serupa: URL terstruktur, sering kali berpangkal di `api.service.com`, dengan path dan parameter query yang menunjukkan data apa yang ingin Anda baca atau aksi apa yang ingin dilakukan. Untuk data cuaca AS, misalnya, prakiraan lokasi tertentu diperoleh dengan mengirim GET request (misalnya dengan `curl`) ke https://api.weather.gov/points/42.3604,-71.094. Responsnya sendiri memuat banyak URL lain untuk memperoleh prakiraan khusus wilayah itu. Biasanya respons diformat sebagai JSON, yang lalu bisa dialirkan ke tool seperti [`jq`](https://stedolan.github.io/jq/) untuk diolah menjadi informasi yang Anda perlukan.

Beberapa API memerlukan autentikasi, biasanya berupa suatu _token_ rahasia yang harus disertakan dalam request. Baca dokumentasi API untuk mengetahui apa yang dipakai layanan yang Anda tuju, tetapi "[OAuth](https://www.oauth.com/)" adalah protokol yang akan sering Anda lihat. Pada intinya, OAuth adalah cara memberi Anda token yang bisa "bertindak sebagai Anda" di suatu layanan dan hanya bisa dipakai untuk tujuan tertentu. Ingat bahwa token ini bersifat _rahasia_, dan siapa pun yang memperoleh token Anda bisa melakukan apa saja yang diizinkan token itu atas nama akun _Anda_!

[IFTTT](https://ifttt.com/) adalah situs web dan layanan yang berpusat pada gagasan API — IFTTT menyediakan integrasi dengan sangat banyak layanan dan memungkinkan Anda merangkai event darinya dengan cara hampir apa pun. Silakan dilihat!

<a id="common-command-line-flagspatterns"></a>
## Flag/pola command-line yang umum

Tool command-line sangat beragam, dan sering kali Anda perlu melihat halaman `man`-nya sebelum memakainya. Namun, ada beberapa fitur umum yang baik untuk diketahui:

 - Sebagian besar tool mendukung semacam flag `--help` untuk menampilkan petunjuk pemakaian singkat.
 - Banyak tool yang bisa menyebabkan perubahan permanen mendukung konsep "dry run", yaitu hanya menampilkan apa yang _akan dilakukan_ tanpa benar-benar melakukannya. Demikian pula, tool seperti ini sering punya flag "interactive" yang meminta konfirmasi untuk setiap aksi destruktif.
 - Biasanya Anda bisa memakai `--version` atau `-V` supaya program menampilkan versinya (praktis untuk melaporkan bug!).
 - Hampir semua tool punya flag `--verbose` atau `-v` untuk menghasilkan output yang lebih terperinci. Biasanya flag ini bisa diulang (`-vvv`) supaya output-nya _makin_ terperinci, yang praktis untuk debugging. Demikian pula, banyak tool punya flag `--quiet` supaya hanya menampilkan sesuatu jika terjadi error.
 - Di banyak tool, `-` sebagai pengganti nama berkas berarti "standard input" atau "standard output", tergantung argumennya.
 - Tool yang mungkin destruktif umumnya tidak rekursif secara default, tetapi mendukung flag "recursive" (sering kali `-r`) supaya bekerja secara rekursif.
 - Kadang Anda ingin memberikan sesuatu yang _tampak_ seperti flag sebagai argumen biasa. Misalnya, bayangkan Anda ingin menghapus berkas bernama `-r`. Atau Anda ingin menjalankan suatu program "lewat" program lain, seperti `ssh machine foo`, dan ingin memberikan flag ke program yang "di dalam" (`foo`). Argumen khusus `--` membuat program _berhenti_ memproses flag dan opsi (yang diawali `-`) setelahnya, sehingga Anda bisa memberikan hal yang tampak seperti flag tanpa ditafsirkan sebagai flag: `rm -- -r` atau `ssh machine --for-ssh -- foo --for-foo`.

<a id="window-managers"></a>
## Window manager

Sebagian besar dari Anda terbiasa memakai window manager "drag and drop", seperti bawaan Windows, macOS, dan Ubuntu. Jendela-jendelanya seolah menggantung di layar, dan Anda bisa menyeretnya, mengubah ukurannya, serta menumpuknya. Namun, ini hanya satu _jenis_ window manager, yang sering disebut window manager "floating". Ada banyak jenis lain, terutama di Linux. Alternatif yang sangat umum adalah window manager "tiling". Di window manager tiling, jendela tidak pernah bertumpuk, tetapi disusun seperti ubin di layar, mirip pane di tmux. Layar selalu terisi oleh jendela yang terbuka, disusun menurut suatu _layout_. Jika hanya ada satu jendela, jendela itu memenuhi layar. Jika Anda membuka yang lain, jendela semula mengecil untuk memberi tempat (sering kali sekitar 2/3 dan 1/3). Jika Anda membuka yang ketiga, jendela lain mengecil lagi. Seperti pane tmux, Anda bisa berpindah antar-jendela, mengubah ukurannya, dan memindahkannya dengan keyboard, semuanya tanpa menyentuh mouse. Layak dicoba!


<a id="vpns"></a>
## VPN

VPN sedang ramai dibicarakan, tetapi tidak jelas apakah [alasannya memang bagus](https://web.archive.org/web/20230710155258/https://gist.github.com/joepie91/5a9909939e6ce7d09e29). Anda perlu tahu apa yang diberikan dan tidak diberikan VPN. Dalam kasus terbaik, VPN _sebenarnya_ hanyalah cara mengganti penyedia layanan internet Anda dari sudut pandang internet. Semua lalu lintas Anda akan tampak berasal dari penyedia VPN, bukan lokasi "asli" Anda, dan jaringan yang Anda pakai hanya akan melihat lalu lintas terenkripsi.

Meskipun tampak menarik, ingatlah bahwa saat memakai VPN, yang sebenarnya Anda lakukan hanyalah memindahkan kepercayaan dari ISP saat ini ke perusahaan penyedia VPN. Apa pun yang _bisa_ dilihat ISP, _kini_ dilihat penyedia VPN. Jika Anda _lebih_ memercayai mereka daripada ISP, itu keuntungan, tetapi jika tidak, tidak jelas apakah Anda memperoleh banyak manfaat. Jika Anda sedang memakai Wi-Fi publik meragukan yang tidak terenkripsi di bandara, mungkin Anda memang kurang memercayai koneksinya, tetapi di rumah, pertimbangannya tidak sejelas itu.

Perlu Anda ketahui juga bahwa saat ini sebagian besar lalu lintas Anda, setidaknya yang bersifat sensitif, _sudah_ terenkripsi lewat HTTPS atau TLS secara umum. Dalam hal itu, biasanya tidak banyak bedanya apakah Anda berada di jaringan "buruk" atau tidak -- operator jaringan hanya mengetahui server mana yang Anda hubungi, tetapi tidak mengetahui data yang dipertukarkan.

Perhatikan bahwa saya menulis "dalam kasus terbaik" di atas. Bukan hal aneh jika penyedia VPN tidak sengaja salah mengonfigurasi software-nya sehingga enkripsinya lemah atau bahkan nonaktif sama sekali. Beberapa penyedia VPN berniat jahat (atau setidaknya oportunis), dan akan mencatat semua lalu lintas Anda serta mungkin menjual informasinya ke pihak ketiga. Memilih penyedia VPN yang buruk sering kali lebih parah daripada tidak memakai VPN sama sekali.

Jika terdesak, MIT [menjalankan VPN](https://ist.mit.edu/vpn) untuk mahasiswanya, jadi mungkin layak dilihat. Selain itu, jika ingin membuat VPN sendiri, lihat [WireGuard](https://www.wireguard.com/).

<a id="markdown"></a>
## Markdown

Kemungkinan besar Anda akan menulis teks sepanjang karier Anda, dan sering kali Anda ingin memberi markup sederhana pada teks itu. Anda ingin sebagian teks tebal atau miring, atau ingin menambahkan judul, tautan, dan potongan kode. Daripada mengeluarkan tool berat seperti Word atau LaTeX, pertimbangkan memakai bahasa markup ringan [Markdown](https://commonmark.org/help/).

Anda mungkin pernah melihat Markdown, atau setidaknya salah satu variannya. Sebagian fiturnya dipakai dan didukung hampir di mana-mana, meskipun tidak dengan nama Markdown. Pada intinya, Markdown adalah upaya membakukan cara yang memang sudah sering dipakai orang untuk memberi markup pada dokumen teks biasa. Penekanan (*miring*) dibuat dengan mengapit kata dengan `*`. Penekanan kuat (**tebal**) dibuat dengan `**`. Baris yang diawali `#` adalah judul (dan jumlah `#` menunjukkan tingkat subjudulnya). Baris yang diawali `-` adalah butir daftar, dan baris yang diawali angka + `.` adalah butir daftar bernomor. Backtick dipakai untuk menampilkan kata dalam `code font`, dan blok kode bisa dibuat dengan mengindentasi baris sebanyak empat spasi atau mengapitnya dengan tiga backtick:

    ```
    code goes here
    ```

Untuk menambahkan tautan, letakkan _teks_ tautan di dalam kurung siku, dan URL-nya tepat setelah itu di dalam tanda kurung: `[name](url)`. Markdown mudah dipelajari, dan Anda bisa memakainya hampir di mana saja. Bahkan, catatan kuliah ini, dan semua yang lain, ditulis dalam Markdown, dan Anda bisa melihat Markdown mentahnya [di sini](https://raw.githubusercontent.com/missing-semester/missing-semester/master/_2020/potpourri.md).



<a id="hammerspoon-desktop-automation-on-macos"></a>
## Hammerspoon (otomatisasi desktop di macOS)

[Hammerspoon](https://www.hammerspoon.org/) adalah framework otomatisasi desktop untuk macOS. Hammerspoon memungkinkan Anda menulis skrip Lua yang terhubung ke fungsi sistem operasi, sehingga Anda bisa berinteraksi dengan keyboard/mouse, jendela, layar, filesystem, dan banyak lagi.

Beberapa contoh yang bisa dilakukan dengan Hammerspoon:

- Memasang hotkey untuk memindahkan jendela ke lokasi tertentu
- Membuat tombol menu bar yang otomatis menata jendela dalam layout tertentu
- Mematikan suara speaker saat Anda tiba di lab (dengan mendeteksi jaringan Wi-Fi)
- Menampilkan peringatan jika Anda tidak sengaja membawa power supply teman

Secara garis besar, Hammerspoon memungkinkan Anda menjalankan kode Lua apa pun yang dikaitkan dengan tombol menu, penekanan tombol, atau event, dan menyediakan library yang luas untuk berinteraksi dengan sistem, jadi pada dasarnya tidak ada batas untuk apa yang bisa dilakukan. Banyak orang membuka konfigurasi Hammerspoon mereka untuk umum, jadi biasanya Anda bisa menemukan yang diperlukan dengan mencari di internet, tetapi Anda selalu bisa menulis kode sendiri dari nol.

### Sumber belajar

- [Getting Started with Hammerspoon](https://www.hammerspoon.org/go/)
- [Contoh konfigurasi](https://github.com/Hammerspoon/hammerspoon/wiki/Sample-Configurations)
- [Konfigurasi Hammerspoon milik Anish](https://github.com/anishathalye/dotfiles-local/tree/mac/hammerspoon)

<a id="booting--live-usbs"></a>
## Booting + Live USB

Saat mesin Anda mulai menyala, sebelum sistem operasi dimuat, [BIOS](https://en.wikipedia.org/wiki/BIOS)/[UEFI](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface) menginisialisasi sistem. Selama proses ini, Anda bisa menekan kombinasi tombol tertentu untuk mengonfigurasi lapisan software ini. Misalnya, komputer Anda mungkin menampilkan pesan seperti "Press F9 to configure BIOS. Press F12 to enter boot menu." saat boot. Anda bisa mengonfigurasi berbagai pengaturan terkait hardware di menu BIOS. Anda juga bisa masuk ke boot menu untuk melakukan boot dari perangkat lain, bukan dari hard drive.

[Live USB](https://en.wikipedia.org/wiki/Live_USB) adalah USB flash drive yang memuat sistem operasi. Anda bisa membuatnya dengan mengunduh sistem operasi (misalnya sebuah distribusi Linux) lalu menuliskannya ke flash drive. Proses ini sedikit lebih rumit daripada sekadar menyalin berkas `.iso` ke disk. Ada tool seperti [UNetbootin](https://unetbootin.github.io/) yang membantu Anda membuat live USB.

Live USB berguna untuk berbagai keperluan. Salah satunya, jika instalasi sistem operasi Anda rusak sehingga tidak bisa boot, Anda bisa memakai live USB untuk memulihkan data atau memperbaiki sistem operasinya.

<a id="docker-vagrant-vms-cloud-openstack"></a>
## Docker, Vagrant, VM, Cloud, OpenStack

[Mesin virtual](https://en.wikipedia.org/wiki/Virtual_machine) dan tool serupa seperti container memungkinkan Anda mengemulasi seluruh sistem komputer, termasuk sistem operasinya. Ini berguna untuk membuat lingkungan terisolasi untuk pengujian, pengembangan, atau eksplorasi (misalnya menjalankan kode yang mungkin berbahaya).

[Vagrant](https://www.vagrantup.com/) adalah tool yang memungkinkan Anda mendeskripsikan konfigurasi mesin (sistem operasi, layanan, paket, dan sebagainya) dalam kode, lalu membuat instance VM cukup dengan `vagrant up`. [Docker](https://www.docker.com/) secara konsep serupa, tetapi memakai container.

Anda juga bisa menyewa mesin virtual di cloud, dan ini cara yang bagus untuk langsung memperoleh:

- Mesin murah yang selalu menyala dengan alamat IP publik, untuk meng-host layanan
- Mesin dengan banyak CPU, disk, RAM, dan/atau GPU
- Jauh lebih banyak mesin daripada yang Anda miliki secara fisik (tagihannya sering dihitung per detik, jadi jika memerlukan banyak komputasi dalam waktu singkat, menyewa 1000 komputer selama beberapa menit bisa dilakukan)

Layanan populer antara lain [Amazon AWS](https://aws.amazon.com/), [Google Cloud](https://cloud.google.com/),[ Microsoft Azure](https://azure.microsoft.com/), [DigitalOcean](https://www.digitalocean.com/).

Jika Anda anggota MIT CSAIL, Anda bisa memperoleh VM gratis untuk riset lewat [instance OpenStack CSAIL](https://tig.csail.mit.edu/shared-computing/open-stack/).

<a id="notebook-programming"></a>
## Pemrograman notebook

[Lingkungan pemrograman notebook](https://en.wikipedia.org/wiki/Notebook_interface) bisa sangat praktis untuk jenis pengembangan interaktif atau eksploratif tertentu. Mungkin yang paling populer saat ini adalah [Jupyter](https://jupyter.org/), untuk Python (dan beberapa bahasa lain). [Wolfram Mathematica](https://www.wolfram.com/mathematica/) adalah lingkungan pemrograman notebook lain yang sangat bagus untuk pemrograman berorientasi matematika.

<a id="github"></a>
## GitHub

[GitHub](https://github.com/) adalah salah satu platform paling populer untuk pengembangan software open-source. Banyak tool yang kita bahas di kelas ini, dari [vim](https://github.com/vim/vim) sampai [Hammerspoon](https://github.com/Hammerspoon/hammerspoon), di-host di GitHub. Mulai berkontribusi ke open-source untuk membantu menyempurnakan tool yang Anda pakai sehari-hari itu mudah.

Ada dua cara utama orang berkontribusi ke proyek di GitHub:

- Membuat [issue](https://help.github.com/en/github/managing-your-work-on-github/creating-an-issue). Ini bisa dipakai untuk melaporkan bug atau meminta fitur baru. Keduanya tidak mengharuskan membaca atau menulis kode, jadi bisa cukup ringan. Laporan bug yang berkualitas tinggi sangat berharga bagi developer. Mengomentari diskusi yang sudah ada juga bisa membantu.
- Menyumbangkan kode lewat [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests). Ini umumnya lebih rumit daripada membuat issue. Anda bisa mem-[fork](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) repository di GitHub, meng-clone fork itu, membuat branch baru, membuat perubahan (misalnya memperbaiki bug atau mengimplementasikan fitur), melakukan push branch itu, lalu [membuat pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request). Setelah itu, umumnya ada diskusi bolak-balik dengan maintainer proyek, yang akan memberi masukan atas patch Anda. Akhirnya, jika semua lancar, patch Anda akan di-merge ke repository upstream. Proyek yang lebih besar sering punya panduan kontribusi, menandai issue yang ramah pemula, dan beberapa bahkan punya program mentorship untuk membantu kontributor baru mengenal proyeknya.
