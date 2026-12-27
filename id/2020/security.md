---
layout: lecture-id
title: "Keamanan dan Kriptografi"
description: >
  Pelajari primitif kriptografi seperti hash dan key derivation function, serta pahami cara tool seperti Git dan SSH memakainya.
thumbnail: /static/assets/thumbnails/2020/lec9.png
date: 2020-01-28
ready: true
video:
  aspect: 56.25
  id: tjwobAmnKTo
special: true
lang: id
permalink: /id/2020/security/
---

[Kuliah keamanan dan privasi](/2019/security/) tahun lalu berfokus pada cara menjadi _pengguna_ komputer yang lebih aman. Tahun ini, kita akan berfokus pada konsep keamanan dan kriptografi yang relevan untuk memahami tool yang sudah dibahas di kelas ini, seperti pemakaian hash function di Git atau key derivation function dan kriptosistem simetris/asimetris di SSH.

Kuliah ini bukan pengganti kursus yang lebih mendalam dan lengkap tentang keamanan sistem komputer ([6.858](https://css.csail.mit.edu/6.858/)) atau kriptografi ([6.857](https://courses.csail.mit.edu/6.857/) dan 6.875). Jangan mengerjakan urusan keamanan tanpa pelatihan formal di bidang keamanan. Kecuali Anda seorang ahli, jangan [membuat kriptografi sendiri](https://www.schneier.com/blog/archives/2015/05/amateurs_produc.html). Prinsip yang sama berlaku untuk keamanan sistem.

Kuliah ini membahas konsep dasar kriptografi secara sangat informal (tetapi menurut kami praktis). Kuliah ini tidak cukup untuk mengajarkan cara _merancang_ sistem atau protokol kriptografi yang aman, tetapi kami berharap cukup untuk memberi Anda pemahaman umum tentang program dan protokol yang sudah Anda pakai.

# Entropy

[Entropi](https://en.wikipedia.org/wiki/Entropy_(information_theory)) adalah ukuran keacakan. Ini berguna, misalnya, saat menentukan kekuatan password.

![XKCD 936: Password Strength](https://imgs.xkcd.com/comics/password_strength.png)

Seperti digambarkan [komik XKCD](https://xkcd.com/936/) di atas, password seperti "correcthorsebatterystaple" lebih aman daripada "Tr0ub4dor&3". Namun, bagaimana cara mengukurnya?

Entropi diukur dalam _bit_, dan saat memilih secara acak seragam dari sekumpulan kemungkinan hasil, entropinya sama dengan `log_2(# of possibilities)`. Pelemparan koin yang adil memberi entropi 1 bit. Lemparan dadu (bersisi 6) punya entropi \~2,58 bit.

Anggaplah penyerang mengetahui _model_ password, tetapi tidak mengetahui keacakan (misalnya dari [lemparan dadu](https://en.wikipedia.org/wiki/Diceware)) yang dipakai untuk memilih password tertentu.

Berapa bit entropi yang cukup? Itu tergantung model ancaman Anda. Untuk tebakan daring, seperti ditunjukkan komik XKCD, \~40 bit entropi sudah cukup bagus. Untuk tahan terhadap tebakan luring, diperlukan password yang lebih kuat (misalnya 80 bit atau lebih).

# Hash functions

[Hash function kriptografis](https://en.wikipedia.org/wiki/Cryptographic_hash_function) memetakan data berukuran sembarang ke ukuran tetap, dan punya beberapa sifat khusus. Spesifikasi kasarnya sebagai berikut:

```
hash(value: array<byte>) -> vector<byte, N>  (for some fixed N)
```

Contoh hash function adalah [SHA1](https://en.wikipedia.org/wiki/SHA-1), yang dipakai di Git. SHA1 memetakan input berukuran sembarang ke output 160 bit (yang bisa direpresentasikan sebagai 40 karakter heksadesimal). Kita bisa mencoba hash SHA1 pada suatu input dengan perintah `sha1sum`:

```console
$ printf 'hello' | sha1sum
aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d
$ printf 'hello' | sha1sum
aaf4c61ddcc5e8a2dabede0f3b482cd9aea9434d
$ printf 'Hello' | sha1sum
f7ff9e8b7bb2e09b70935a5d785e0cc5d9d0abf0
```

Secara garis besar, hash function bisa dianggap sebagai fungsi yang sulit dibalik dan tampak acak (tetapi deterministik) (dan inilah [model ideal hash function](https://en.wikipedia.org/wiki/Random_oracle)). Hash function punya sifat-sifat berikut:

- Deterministik: input yang sama selalu menghasilkan output yang sama.
- Tidak bisa dibalik: sulit menemukan input `m` yang memenuhi `hash(m) = h` untuk suatu output `h` yang diinginkan.
- Target collision resistant: jika diberi input `m_1`, sulit menemukan input berbeda `m_2` yang memenuhi `hash(m_1) = hash(m_2)`.
- Collision resistant: sulit menemukan dua input `m_1` dan `m_2` yang memenuhi `hash(m_1) = hash(m_2)` (perhatikan bahwa sifat ini lebih kuat daripada target collision resistance).

Catatan: meskipun mungkin masih cocok untuk keperluan tertentu, SHA-1 [tidak lagi](https://web.archive.org/web/20260207211148/https://shattered.io/) dianggap sebagai hash function kriptografis yang kuat. Tabel [masa hidup hash function kriptografis](https://valerieaurora.org/hash.html) ini mungkin menarik bagi Anda. Namun, perlu dicatat bahwa merekomendasikan hash function tertentu berada di luar cakupan kuliah ini. Jika Anda mengerjakan hal yang membuat ini penting, Anda perlu pelatihan formal di bidang keamanan/kriptografi.

## Penerapan

- Git, untuk penyimpanan content-addressed. Gagasan [hash function](https://en.wikipedia.org/wiki/Hash_function) adalah konsep yang lebih umum (ada hash function yang tidak kriptografis). Mengapa Git memakai hash function kriptografis?
- Ringkasan singkat isi sebuah berkas. Software sering bisa diunduh dari mirror (yang mungkin kurang tepercaya), misalnya ISO Linux, dan akan lebih baik jika kita tidak harus memercayainya. Situs resminya biasanya mencantumkan hash di samping tautan unduhan (yang mengarah ke mirror pihak ketiga), sehingga hash-nya bisa diperiksa setelah berkas diunduh.
- [Commitment scheme](https://en.wikipedia.org/wiki/Commitment_scheme). Misalkan Anda ingin berkomitmen pada nilai tertentu, tetapi baru mengungkapkan nilainya nanti. Contohnya, saya ingin melempar koin yang adil "di dalam kepala", tanpa koin bersama tepercaya yang bisa dilihat kedua pihak. Saya bisa memilih nilai `r =
  random()`, lalu membagikan `h = sha256(r)`. Setelah itu, Anda bisa menebak gambar atau angka (kita sepakati bahwa `r` genap berarti gambar dan `r` ganjil berarti angka). Setelah Anda menebak, saya bisa mengungkapkan nilai `r`, dan Anda bisa memastikan saya tidak curang dengan memeriksa bahwa `sha256(r)` cocok dengan hash yang saya bagikan sebelumnya.

# Key derivation functions

Konsep yang terkait dengan hash kriptografis, [key derivation function](https://en.wikipedia.org/wiki/Key_derivation_function) (KDF), dipakai untuk sejumlah keperluan, termasuk menghasilkan output dengan panjang tetap untuk dipakai sebagai kunci di algoritma kriptografi lain. Biasanya KDF sengaja dibuat lambat untuk memperlambat serangan brute-force luring.

## Penerapan

- Menghasilkan kunci dari passphrase untuk dipakai di algoritma kriptografi lain (misalnya kriptografi simetris, lihat di bawah).
- Menyimpan kredensial login. Menyimpan password sebagai plaintext itu buruk; cara yang benar adalah membuat dan menyimpan [salt](https://en.wikipedia.org/wiki/Salt_(cryptography)) acak `salt = random()` untuk setiap pengguna, menyimpan `KDF(password + salt)`, dan memverifikasi percobaan login dengan menghitung ulang KDF dari password yang dimasukkan dan salt yang tersimpan.

# Symmetric cryptography

Menyembunyikan isi pesan mungkin adalah hal pertama yang terpikir saat Anda mendengar kata kriptografi. Kriptografi simetris melakukannya dengan sekumpulan fungsi berikut:

```
keygen() -> key  (this function is randomized)

encrypt(plaintext: array<byte>, key) -> array<byte>  (the ciphertext)
decrypt(ciphertext: array<byte>, key) -> array<byte>  (the plaintext)
```

Fungsi encrypt punya sifat bahwa dengan mengetahui output-nya (ciphertext), sulit menentukan input-nya (plaintext) tanpa kunci. Fungsi decrypt punya sifat kebenaran yang jelas, yaitu `decrypt(encrypt(m, k), k) = m`.

Contoh kriptosistem simetris yang banyak dipakai saat ini adalah [AES](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard).

## Penerapan

- Mengenkripsi berkas untuk disimpan di layanan cloud yang tidak tepercaya. Ini bisa digabungkan dengan KDF, sehingga Anda bisa mengenkripsi berkas dengan passphrase. Buat `key
  = KDF(passphrase)`, lalu simpan `encrypt(file, key)`.

# Asymmetric cryptography

Istilah "asimetris" merujuk pada adanya dua kunci dengan dua peran berbeda. Kunci privat, sesuai namanya, harus dirahasiakan, sedangkan kunci publik bisa dibagikan secara terbuka tanpa memengaruhi keamanan (berbeda dengan membagikan kunci di kriptosistem simetris). Kriptosistem asimetris menyediakan sekumpulan fungsi berikut, untuk mengenkripsi/mendekripsi dan menandatangani/memverifikasi:

```
keygen() -> (public key, private key)  (this function is randomized)

encrypt(plaintext: array<byte>, public key) -> array<byte>  (the ciphertext)
decrypt(ciphertext: array<byte>, private key) -> array<byte>  (the plaintext)

sign(message: array<byte>, private key) -> array<byte>  (the signature)
verify(message: array<byte>, signature: array<byte>, public key) -> bool  (whether or not the signature is valid)
```

Fungsi encrypt/decrypt punya sifat yang mirip dengan padanannya di kriptosistem simetris. Pesan bisa dienkripsi dengan kunci _publik_. Dengan mengetahui output-nya (ciphertext), sulit menentukan input-nya (plaintext) tanpa kunci _privat_. Fungsi decrypt punya sifat kebenaran yang jelas, yaitu `decrypt(encrypt(m, public key), private key) = m`.

Enkripsi simetris dan asimetris bisa dibandingkan dengan kunci fisik. Kriptosistem simetris seperti kunci pintu: siapa pun yang memegang anak kuncinya bisa mengunci dan membukanya. Enkripsi asimetris seperti gembok dengan anak kunci. Anda bisa memberi seseorang gembok yang terbuka (kunci publik), orang itu bisa menaruh pesan di kotak lalu memasang gemboknya, dan setelah itu hanya Anda yang bisa membukanya karena Anda menyimpan anak kuncinya (kunci privat).

Fungsi sign/verify punya sifat yang kita harapkan dari tanda tangan fisik, yaitu sulit dipalsukan. Apa pun pesannya, tanpa kunci _privat_, sulit menghasilkan tanda tangan yang membuat `verify(message, signature, public key)` mengembalikan true. Tentu saja, fungsi verify punya sifat kebenaran yang jelas, yaitu `verify(message,
sign(message, private key), public key) = true`.

## Penerapan

- [Enkripsi email PGP](https://en.wikipedia.org/wiki/Pretty_Good_Privacy). Orang bisa menaruh kunci publiknya di internet (misalnya di keyserver PGP atau di [Keybase](https://keybase.io/)). Siapa pun bisa mengirimi mereka email terenkripsi.
- Perpesanan privat. Aplikasi seperti [Signal](https://signal.org/) dan [Keybase](https://keybase.io/) memakai kunci asimetris untuk membuat saluran komunikasi privat.
- Penandatanganan software. Git bisa punya commit dan tag yang ditandatangani dengan GPG. Dengan kunci publik yang dipublikasikan, siapa pun bisa memverifikasi keaslian software yang diunduh.

## Distribusi kunci

Kriptografi kunci asimetris itu luar biasa, tetapi punya tantangan besar: mendistribusikan kunci publik / memetakan kunci publik ke identitas di dunia nyata. Ada banyak solusi. Signal punya solusi sederhana: percaya saat pemakaian pertama (trust on first use), dan mendukung pertukaran kunci publik lewat jalur terpisah (Anda memverifikasi "safety number" teman secara langsung). Solusi PGP berbeda, yaitu [web of trust](https://en.wikipedia.org/wiki/Web_of_trust). Keybase punya solusi lain lagi berupa [social proof](https://keybase.io/blog/chat-apps-softer-than-tofu) (beserta gagasan menarik lainnya). Setiap model punya kelebihannya; kami (para pengajar) menyukai model Keybase.

# Studi kasus

## Password manager

Ini tool penting yang sebaiknya dicoba semua orang (misalnya [KeePassXC](https://keepassxc.org/), [pass](https://git.zx2c4.com/password-store/about/), dan [1Password](https://1password.com)). Password manager memudahkan Anda memakai password unik berentropi tinggi yang dibuat secara acak untuk semua login, dan menyimpan semuanya di satu tempat, dienkripsi dengan cipher simetris memakai kunci yang dihasilkan KDF dari sebuah passphrase.

Dengan password manager, Anda tidak perlu memakai ulang password (sehingga dampaknya lebih kecil saat situs web dibobol), bisa memakai password berentropi tinggi (sehingga lebih kecil kemungkinannya dibobol), dan hanya perlu mengingat satu password berentropi tinggi.

## Autentikasi dua faktor

[Autentikasi dua faktor](https://en.wikipedia.org/wiki/Multi-factor_authentication) (2FA) mengharuskan Anda memakai passphrase ("sesuatu yang Anda ketahui") bersama autentikator 2FA (seperti [YubiKey](https://www.yubico.com/), "sesuatu yang Anda miliki") untuk melindungi dari password yang dicuri dan serangan [phishing](https://en.wikipedia.org/wiki/Phishing).

## Enkripsi disk penuh

Mengenkripsi seluruh disk laptop adalah cara mudah untuk melindungi data jika laptop Anda dicuri. Anda bisa memakai [cryptsetup + LUKS](https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_a_non-root_file_system) di Linux, [BitLocker](https://fossbytes.com/enable-full-disk-encryption-windows-10/) di Windows, atau [FileVault](https://support.apple.com/en-us/HT204837) di macOS. Ini mengenkripsi seluruh disk dengan cipher simetris, dengan kunci yang dilindungi passphrase.

## Private messaging

Gunakan [Signal](https://signal.org/) atau [Keybase](https://keybase.io/). Keamanan end-to-end dibangun dari enkripsi kunci asimetris. Memperoleh kunci publik kontak Anda adalah langkah kritisnya. Jika menginginkan keamanan yang baik, Anda perlu mengautentikasi kunci publik lewat jalur terpisah (dengan Signal atau Keybase), atau memercayai social proof (dengan Keybase).

## SSH

Kita sudah membahas pemakaian SSH dan kunci SSH di [kuliah sebelumnya](/2020/command-line/#remote-machines). Mari lihat sisi kriptografinya.

Saat dijalankan, `ssh-keygen` membuat pasangan kunci asimetris, `public_key,
private_key`. Pasangan ini dibuat secara acak dengan entropi yang disediakan sistem operasi (dikumpulkan dari event hardware, dan sebagainya). Kunci publik disimpan apa adanya (sifatnya publik, jadi tidak perlu dirahasiakan), tetapi kunci privat yang tersimpan sebaiknya dienkripsi di disk. Program `ssh-keygen` meminta passphrase kepada pengguna, lalu memasukkannya ke key derivation function untuk menghasilkan kunci, yang kemudian dipakai untuk mengenkripsi kunci privat dengan cipher simetris.

Saat dipakai, setelah server mengetahui kunci publik klien (yang disimpan di berkas `.ssh/authorized_keys`), klien yang terhubung bisa membuktikan identitasnya dengan tanda tangan asimetris. Ini dilakukan lewat [challenge-response](https://en.wikipedia.org/wiki/Challenge%E2%80%93response_authentication). Secara garis besar, server memilih angka acak dan mengirimkannya ke klien. Klien lalu menandatangani pesan itu dan mengirim tanda tangannya kembali ke server, yang memeriksanya dengan kunci publik yang tercatat. Ini membuktikan bahwa klien memiliki kunci privat yang bersesuaian dengan kunci publik di berkas `.ssh/authorized_keys` milik server, sehingga server bisa mengizinkan klien login.

{% comment %}
extra topics, if there's time

security concepts, tips
- biometrics
- HTTPS
{% endcomment %}

# Sumber belajar

- [Catatan tahun lalu](/2019/security/): dari masa ketika kuliah ini lebih berfokus pada keamanan dan privasi sebagai pengguna komputer
- [Cryptographic Right Answers](https://latacora.micro.blog/2018/04/03/cryptographic-right-answers.html): menjawab "kriptografi apa yang sebaiknya saya pakai untuk X?" untuk banyak X yang umum.

# Latihan

1. **Entropy.**
    1. Misalkan sebuah password dipilih dengan menggabungkan empat kata kamus berhuruf kecil, dan setiap kata dipilih secara acak seragam dari kamus berisi 100.000 kata. Contohnya `correcthorsebatterystaple`. Berapa bit entropinya?
    1. Pertimbangkan skema lain, yaitu password dipilih sebagai urutan 8 karakter alfanumerik acak (termasuk huruf kecil dan huruf besar). Contohnya `rg8Ql34g`. Berapa bit entropinya?
    1. Password mana yang lebih kuat?
    1. Misalkan penyerang bisa menebak 10.000 password per detik. Rata-rata, berapa lama waktu yang diperlukan untuk membobol masing-masing password?
1. **Hash function kriptografis.** Unduh image Debian dari sebuah [mirror](https://www.debian.org/CD/http-ftp/) (misalnya [dari mirror Argentina ini](http://debian.xfree.com.ar/debian-cd/current/amd64/iso-cd/)). Cocokkan hash-nya (misalnya dengan perintah `sha256sum`) dengan hash dari situs resmi Debian (misalnya [berkas ini](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/SHA256SUMS) yang di-host di `debian.org`, jika Anda mengunduh berkas yang ditautkan dari mirror Argentina).
1. **Kriptografi simetris.** Enkripsi sebuah berkas dengan AES memakai [OpenSSL](https://www.openssl.org/): `openssl aes-256-cbc -salt -in {input
   filename} -out {output filename}`. Lihat isinya dengan `cat` atau `hexdump`. Dekripsi dengan `openssl aes-256-cbc -d -in {input filename} -out
   {output filename}` dan pastikan isinya sama dengan aslinya memakai `cmp`.
1. **Asymmetric cryptography.**
    1. Siapkan [kunci SSH](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2) di komputer yang bisa Anda akses (bukan Athena, karena interaksi Kerberos dengan kunci SSH agak aneh). Pastikan kunci privat Anda dienkripsi dengan passphrase, sehingga terlindungi saat tersimpan.
    1. [Siapkan GPG](https://www.digitalocean.com/community/tutorials/how-to-use-gpg-to-encrypt-and-sign-messages)
    1. Kirim email terenkripsi ke Anish ([kunci publik](https://keybase.io/anish)).
    1. Tandatangani sebuah Git commit dengan `git commit -S` atau buat Git tag yang ditandatangani dengan `git tag -s`. Verifikasi tanda tangan commit dengan `git show
       --show-signature` atau tag dengan `git tag -v`.
