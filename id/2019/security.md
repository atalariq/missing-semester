---
layout: lecture-id
title: "Keamanan dan Privasi"
presenter: Jon
date: 2019-01-31
order: 2
video:
  aspect: 56.25
  id: OBx_c-i-M8s
special: true
lang: id
permalink: /id/2019/security/
---

Dunia ini tempat yang menakutkan, dan semua orang mengincar Anda.

Oke, mungkin tidak, tetapi bukan berarti Anda ingin memamerkan semua rahasia Anda. Keamanan (dan privasi) umumnya adalah soal mempersulit penyerang. Tentukan model ancaman Anda, lalu rancang mekanisme keamanan berdasarkan itu! Jika model ancamannya NSA atau Mossad, _kemungkinan besar_ nasib Anda akan buruk.

Ada _banyak_ cara membuat persona teknis Anda lebih aman. Kita akan menyinggung banyak hal secara garis besar di sini, tetapi ini adalah proses, dan mengedukasi diri adalah salah satu hal terbaik yang bisa Anda lakukan. Jadi:

## Ikuti Orang yang Tepat

Salah satu cara terbaik untuk meningkatkan pengetahuan keamanan adalah mengikuti orang yang aktif membicarakan keamanan. Beberapa saran:

 - [@TroyHunt](https://twitter.com/TroyHunt)
 - [@SwiftOnSecurity](https://twitter.com/SwiftOnSecurity)
 - [@taviso](https://twitter.com/taviso)
 - [@thegrugq](https://twitter.com/thegrugq)
 - [@tqbf](https://twitter.com/tqbf)
 - [@mattblaze](https://twitter.com/mattblaze)
 - [@moxie](https://twitter.com/moxie)

Lihat juga [daftar ini](https://heimdalsecurity.com/blog/best-twitter-cybersec-accounts/) untuk saran lainnya.

## Saran Keamanan Umum

Tech Solidarity punya daftar [anjuran dan larangan untuk jurnalis](https://web.archive.org/web/20221123204419/https://techsolidarity.org/resources/basic_security.htm) yang cukup bagus, berisi banyak saran masuk akal dan lumayan mutakhir. [@thegrugq](https://medium.com/@thegrugq) juga punya tulisan blog yang bagus tentang [saran keamanan perjalanan](https://medium.com/@thegrugq/stop-fabricating-travel-security-advice-35259bf0e869) dan layak dibaca. Kami akan mengulang banyak saran dari sumber-sumber itu di sini, ditambah beberapa yang lain. Selain itu, belilah [USB data blocker](https://www.amazon.com/dp/B00QRRZ2QM/), karena [USB itu menakutkan](https://www.bleepingcomputer.com/news/security/heres-a-list-of-29-different-types-of-usb-attacks/).

## Autentikasi

Hal pertama yang sebaiknya Anda lakukan, jika belum, adalah mengunduh password manager. Beberapa yang bagus:

 - [1password](https://1password.com/)
 - [KeePass](https://keepass.info/)
 - [BitWarden](https://bitwarden.com/)
 - [`pass`](https://git.zx2c4.com/password-store/about/)

Jika Anda sangat paranoid, gunakan yang mengenkripsi password secara lokal di komputer Anda, bukan yang menyimpannya sebagai plain-text di server. Gunakan untuk membuat password bagi semua situs web yang penting bagi Anda sekarang juga. Lalu aktifkan autentikasi dua faktor, idealnya dengan dongle [FIDO/U2F](https://fidoalliance.org/) (misalnya [YubiKey](https://www.yubico.com/quiz/), yang memberi [diskon 20% untuk mahasiswa](https://www.yubico.com/why-yubico/for-education/)). TOTP (seperti Google Authenticator atau Duo) juga bisa dipakai jika terpaksa, tetapi [tidak melindungi dari phishing](https://twitter.com/taviso/status/1082015009348104192). SMS hampir tidak berguna kecuali model ancaman Anda hanya mencakup orang asing acak yang menyadap password Anda saat dikirim.

Satu catatan lagi tentang kunci kertas. Layanan sering memberi Anda "kunci cadangan" yang bisa dipakai sebagai faktor kedua jika Anda kehilangan faktor kedua yang sebenarnya (omong-omong, selalu simpan dongle cadangan di tempat aman!). Meskipun Anda _bisa_ menyimpannya di password manager, itu berarti jika seseorang memperoleh akses ke password manager Anda, tamatlah Anda (tetapi mungkin Anda bisa menerima model ancaman itu). Jika Anda benar-benar paranoid, cetak kunci kertas ini, jangan pernah menyimpannya secara digital, dan taruh di brankas di dunia nyata.

## Komunikasi Privat

Gunakan [Signal](https://www.signal.org/) ([petunjuk penyiapan](https://medium.com/@mshelton/signal-for-beginners-c6b44f76a1f0). [Wire](https://wire.com/en/) [juga bagus](https://www.securemessagingapps.com/); WhatsApp lumayan; [jangan pakai Telegram](https://twitter.com/bascule/status/897187286554628096)). Aplikasi perpesanan desktop cukup bermasalah (sebagian karena biasanya mengandalkan Electron, yang merupakan trust stack yang sangat besar).

Email sangat bermasalah, meskipun ditandatangani dengan PGP. Email umumnya tidak forward-secure, dan masalah distribusi kuncinya cukup parah. [keybase.io](https://keybase.io/) membantu, dan berguna karena sejumlah alasan lain. Selain itu, kunci PGP umumnya ditangani di komputer desktop, salah satu lingkungan komputasi yang paling tidak aman. Terkait hal itu, pertimbangkan membeli Chromebook, atau bekerja saja di tablet dengan keyboard.

## Keamanan Berkas

Keamanan berkas itu sulit dan bekerja di banyak tingkat. Anda ingin melindungi diri dari apa?

[![$5 wrench](https://imgs.xkcd.com/comics/security.png)](https://xkcd.com/538/)

 - Serangan offline (seseorang mencuri laptop Anda saat mati): aktifkan enkripsi disk penuh. ([cryptsetup + LUKS](https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_a_non-root_file_system) di Linux, [BitLocker](https://fossbytes.com/enable-full-disk-encryption-windows-10/) di Windows, [FileVault](https://support.apple.com/en-us/HT204837) di macOS. Perhatikan bahwa ini tidak akan membantu jika penyerang _juga_ menguasai Anda dan benar-benar menginginkan rahasia Anda.
 - Serangan online (seseorang menguasai laptop Anda dalam keadaan menyala): gunakan enkripsi berkas. Ada dua mekanisme utama untuk melakukannya
    - Filesystem terenkripsi: software enkripsi stacked filesystem mengenkripsi berkas satu per satu, bukan memakai block device terenkripsi. Anda bisa me-"mount" filesystem ini dengan memberikan kunci dekripsi, lalu menjelajahi berkas di dalamnya dengan bebas. Saat di-unmount, semua berkas itu tidak lagi tersedia. Solusi modernnya antara lain [gocryptfs](https://github.com/rfjakob/gocryptfs) dan [eCryptFS](https://www.ecryptfs.org/). Perbandingan yang lebih terperinci ada [di sini](https://nuetzlich.net/gocryptfs/comparison/) dan [di sini](https://wiki.archlinux.org/index.php/disk_encryption#Comparison_table)
    - Berkas terenkripsi: enkripsi berkas satu per satu dengan enkripsi simetris (lihat `gpg -c`) dan kunci rahasia. Atau, seperti `pass`, enkripsi juga kuncinya dengan kunci publik Anda, sehingga hanya Anda yang bisa membacanya nanti dengan kunci privat. Detail pengaturan enkripsinya sangat menentukan!
 - [Plausible deniability](https://en.wikipedia.org/wiki/Plausible_deniability) (ada masalah apa, Pak Polisi?): biasanya performanya lebih rendah dan data lebih mudah hilang. Sulit membuktikan bahwa ini benar-benar memberi [deniable encryption](https://en.wikipedia.org/wiki/Deniable_encryption)! Lihat [diskusi di sini](https://security.stackexchange.com/questions/135846/is-plausible-deniability-actually-feasible-for-encrypted-volumes-disks), lalu pertimbangkan apakah Anda ingin mencoba [VeraCrypt](https://www.veracrypt.fr/en/Home.html) (fork TrueCrypt lama yang masih dipelihara).
 - Backup terenkripsi: gunakan [Tarsnap](https://www.tarsnap.com/) atau [Borgbase](https://www.borgbase.com/)
    - Pikirkan apakah penyerang bisa menghapus backup Anda jika mereka menguasai laptop Anda!

## Keamanan & Privasi Internet

Internet adalah tempat yang _sangat_ menakutkan. Jaringan WiFi terbuka [itu](https://www.troyhunt.com/the-beginners-guide-to-breaking-website/) [menakutkan](https://www.troyhunt.com/talking-with-scott-hanselman-on/). Pastikan Anda menghapusnya setelah selesai, kalau tidak, ponsel Anda akan dengan senang hati mengumumkan dan menyambung kembali ke sesuatu dengan nama yang sama nanti!

Jika Anda berada di jaringan yang tidak Anda percayai, VPN _mungkin_ berguna, tetapi ingat bahwa Anda _sangat_ memercayai penyedia VPN-nya. Apakah Anda benar-benar lebih memercayai mereka daripada ISP Anda? Jika Anda memang menginginkan VPN, gunakan penyedia yang pasti Anda percayai, dan sebaiknya yang berbayar. Atau siapkan sendiri [WireGuard](https://www.wireguard.com/) -- ini [sangat bagus](https://web.archive.org/web/20210526211307/https://latacora.micro.blog/there-will-be/)!

Ada juga pengaturan konfigurasi aman untuk banyak aplikasi yang memakai internet di [cipherlist.eu](https://cipherlist.eu/). Jika Anda sangat mementingkan privasi, [privacytools.io](https://privacytools.io) juga sumber yang bagus.

Sebagian dari Anda mungkin bertanya-tanya tentang [Tor](https://www.torproject.org/). Ingat bahwa Tor _tidak_ terlalu tahan terhadap penyerang global yang kuat, dan lemah terhadap serangan analisis lalu lintas. Tor mungkin berguna untuk menyembunyikan lalu lintas dalam skala kecil, tetapi tidak memberi banyak tambahan privasi. Lebih baik sejak awal memakai layanan yang lebih aman (Signal, TLS + certificate pinning, dan sebagainya).

## Keamanan Web

Jadi, Anda ingin membuka Web juga? Astaga, Anda benar-benar menantang nasib.

Pasang [HTTPS Everywhere](https://www.eff.org/https-everywhere). SSL/TLS sangat [penting](https://www.troyhunt.com/ssl-is-not-about-encryption/), dan ini _bukan_ hanya soal enkripsi, tetapi juga soal bisa memverifikasi bahwa Anda memang berbicara dengan layanan yang benar! Jika Anda menjalankan server web sendiri, [ujilah](https://www.ssllabs.com/ssltest/index.html). Konfigurasi TLS [bisa rumit](https://wiki.mozilla.org/Security/Server_Side_TLS). HTTPS Everywhere akan berusaha sebaik mungkin untuk tidak pernah membawa Anda ke situs HTTP jika ada alternatifnya. Itu tidak menyelamatkan Anda, tetapi membantu. Jika Anda benar-benar paranoid, masukkan CA SSL/TLS yang tidak mutlak Anda perlukan ke blacklist.

Pasang [uBlock Origin](https://github.com/gorhill/uBlock). Ini adalah [pemblokir berspektrum luas](https://github.com/gorhill/uBlock/wiki/Blocking-mode) yang tidak hanya menghentikan iklan, tetapi juga segala macam komunikasi pihak ketiga yang mungkin dicoba sebuah halaman, termasuk skrip inline dan semacamnya. Jika Anda bersedia meluangkan waktu untuk konfigurasi supaya semuanya berfungsi, gunakan [medium mode](https://github.com/gorhill/uBlock/wiki/Blocking-mode:-medium-mode) atau bahkan [hard mode](https://github.com/gorhill/uBlock/wiki/Blocking-mode:-hard-mode). Keduanya _akan_ membuat beberapa situs tidak berfungsi sampai Anda cukup mengutak-atik pengaturannya, tetapi juga akan meningkatkan keamanan daring Anda secara signifikan.

Jika Anda memakai Firefox, aktifkan [Multi-Account Containers](https://support.mozilla.org/en-US/kb/containers). Buat container terpisah untuk media sosial, perbankan, belanja, dan sebagainya. Firefox akan memisahkan sepenuhnya cookie dan state lain dari setiap container, sehingga situs yang Anda kunjungi di satu container tidak bisa mengintip data sensitif dari container lain. Di Google Chrome, Anda bisa memakai [Chrome Profiles](https://support.google.com/chrome/answer/2364824) untuk hasil yang serupa.

## Latihan

1. Enkripsi sebuah berkas dengan PGP
1. Gunakan veracrypt untuk membuat volume terenkripsi sederhana
1. Aktifkan 2FA untuk akun Anda yang datanya paling sensitif, misalnya GMail, Dropbox, Github, dan sebagainya
