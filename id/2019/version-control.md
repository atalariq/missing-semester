---
layout: lecture-id
title: "Version Control"
presenter: Jon
date: 2019-01-22
order: 2
video:
  aspect: 56.25
  id: 3fig2Vz8QXs
lang: id
permalink: /id/2019/version-control/
---

Saat Anda mengerjakan sesuatu yang berubah seiring waktu, bisa _melacak_ perubahannya itu berguna. Alasannya bisa bermacam-macam: Anda punya catatan tentang apa yang berubah, cara membatalkannya, siapa yang mengubahnya, dan mungkin bahkan alasannya. Version control system (VCS) memberi Anda kemampuan itu. Anda bisa melakukan _commit_ perubahan atas sekumpulan berkas, beserta pesan yang menjelaskan perubahannya, serta melihat dan membatalkan perubahan yang pernah dibuat.

Sebagian besar VCS mendukung berbagi riwayat commit di antara banyak pengguna. Ini memudahkan kolaborasi: Anda bisa melihat perubahan yang saya buat, dan saya bisa melihat perubahan yang Anda buat. Dan karena VCS melacak _perubahan_, VCS sering (meskipun tidak selalu) bisa mencari cara menggabungkan perubahan kita, selama yang disentuh relatif terpisah.

Ada [_banyak_](https://en.wikipedia.org/wiki/Comparison_of_version-control_software) VCS yang sangat berbeda dalam hal yang didukung, cara kerja, dan cara berinteraksinya. Di sini kita akan berfokus pada [git](https://git-scm.com/), salah satu yang paling umum dipakai, tetapi saya sarankan Anda juga melihat [Mercurial](https://www.mercurial-scm.org/).

Setelah semua itu -- mari ke ringkasannya!

## Apakah git itu ilmu hitam?

Tidak juga.. Anda perlu memahami model datanya. Kita akan melewatkan sebagian detail, tetapi secara garis besar, "benda" _inti_ di git adalah commit.

 - setiap commit punya nama unik, "revision hash", yaitu hash panjang seperti `998622294a6c520db718867354bf98348ae3c7e2` yang sering dipersingkat menjadi awalan pendek (yang cukup unik): `9986222`
 - commit punya author + pesan commit
 - juga punya hash dari _commit leluhur_ mana pun, biasanya hanya hash commit sebelumnya
 - commit juga merepresentasikan sebuah _diff_, yaitu cara beralih dari leluhur commit ke commit itu (misalnya hapus baris ini di berkas ini, tambahkan baris-baris ini ke berkas ini, ganti nama berkas itu, dan sebagainya)
   - kenyataannya, git menyimpan keadaan sebelum dan sesudah secara lengkap
   - sebaiknya jangan menyimpan berkas besar yang berubah-ubah!

Awalnya, _repository_ (kira-kira: folder yang dikelola git) tidak punya isi dan tidak punya commit. Mari siapkan:

```console
$ git init hackers
$ cd hackers
$ git status
```

Output-nya sebenarnya memberi titik awal yang bagus. Mari telusuri dan pastikan kita memahami semuanya.

Pertama, "On branch master".

 - kita tidak ingin selalu memakai hash.
 - branch adalah nama yang menunjuk ke hash.
 - master secara tradisi adalah nama untuk commit "terbaru". Setiap kali commit baru dibuat, nama master akan diarahkan ke hash commit baru itu.
 - nama khusus `HEAD` merujuk ke nama "saat ini"
 - Anda juga bisa membuat nama sendiri dengan `git branch` (atau `git tag`); nanti kita bahas lagi

Mari lewati "No commits yet" karena artinya memang hanya itu.

Lalu, "nothing to commit".

 - setiap commit memuat diff dengan semua perubahan yang Anda buat. Namun, bagaimana diff itu disusun?
 - _bisa saja_ selalu melakukan commit atas _semua_ perubahan sejak commit terakhir
   - kadang Anda hanya ingin melakukan commit sebagian (misalnya, tanpa `TODO`)
   - kadang Anda ingin memecah perubahan menjadi beberapa commit supaya masing-masing punya pesan commit sendiri
 - git memungkinkan Anda melakukan _staging_ perubahan untuk menyusun commit
   - tambahkan perubahan sebuah atau beberapa berkas ke staging dengan `git add`
     - tambahkan hanya sebagian perubahan di sebuah berkas dengan `git add -p`
     - tanpa argumen, `git add` bekerja pada "semua berkas yang dikenal"
   - hapus sebuah berkas dan masukkan penghapusannya ke staging dengan `git rm`
   - kosongkan staging dengan `git reset`
     - perhatikan bahwa ini *tidak* mengubah berkas Anda sama sekali! Ini *hanya* berarti tidak ada perubahan yang akan disertakan dalam commit
     - untuk mengeluarkan hanya sebagian perubahan dari staging: `git reset FILE` atau `git reset -p`
   - periksa perubahan di staging dengan `git diff --staged`
   - lihat perubahan yang tersisa dengan `git diff`
   - setelah puas dengan isi staging, buat commit dengan `git commit`
     - jika hanya ingin melakukan commit *semua* perubahan: `git commit -a`
     - `git help add` punya banyak info lain yang berguna

Sambil mencoba hal di atas, jalankan `git status` untuk melihat apa yang menurut git sedang Anda lakukan -- ternyata sangat membantu!

## Commit, ya...

Oke, kita punya commit. Lalu apa?

 - kita bisa melihat perubahan terbaru: `git log` (atau `git log --oneline`)
 - kita bisa melihat perubahan lengkapnya: `git log -p`
 - kita bisa menampilkan commit tertentu: `git show master`
   - atau dengan `-p` untuk diff/patch lengkap
 - kita bisa kembali ke keadaan pada sebuah commit dengan `git checkout NAME`
   - jika `NAME` adalah hash commit, git mengatakan kita "detached". Artinya, tidak ada `NAME` yang merujuk ke commit ini, jadi jika kita membuat commit, tidak ada yang mengetahuinya.
 - kita bisa membalikkan sebuah perubahan dengan `git revert NAME`
   - menerapkan diff commit pada `NAME` secara terbalik.
 - kita bisa membandingkan versi lama dengan versi ini memakai `git diff NAME..`
   - `a..b` adalah _rentang_ commit. Jika salah satunya dikosongkan, artinya `HEAD`.
 - kita bisa menampilkan semua commit di antaranya dengan `git log NAME..`
   - `-p` juga berfungsi di sini
 - kita bisa mengubah `master` supaya menunjuk ke commit tertentu (yang pada dasarnya membatalkan semua yang terjadi setelahnya) dengan `git reset NAME`:
   - lho, mengapa? bukankah `reset` untuk mengubah staging? reset punya bentuk "kedua" (lihat `git help reset`) yang mengarahkan `HEAD` ke commit yang ditunjuk nama yang diberikan.
   - perhatikan bahwa ini tidak mengubah berkas apa pun -- `git diff` sekarang pada dasarnya menampilkan `git diff NAME..`.

## Apalah arti sebuah nama?

Jelas, nama itu penting di git, dan merupakan kunci untuk memahami *banyak* hal yang terjadi di git. Sejauh ini, kita sudah membahas hash commit, master, dan `HEAD`. Namun, masih ada lagi!

 - Anda bisa membuat branch sendiri (seperti master) dengan `git branch b`
   - membuat nama baru, `b`, yang menunjuk ke commit di `HEAD`
   - namun, Anda masih "berada di" master, jadi jika Anda membuat commit baru, master akan menunjuk ke commit baru itu, sedangkan `b` tidak.
   - pindah ke sebuah branch dengan `git checkout b`
     - commit apa pun yang Anda buat sekarang akan memperbarui nama `b`
     - kembali ke master dengan `git checkout master`
       - semua perubahan Anda di `b` disembunyikan
     - cara yang sangat praktis untuk menguji perubahan dengan mudah
 - tag adalah nama lain yang tidak pernah berubah dan punya pesannya sendiri. Sering dipakai untuk menandai rilis + changelog.
 - `NAME^` berarti "commit sebelum `NAME`
   - bisa diterapkan secara rekursif: `NAME^^^`
   - _kemungkinan besar_ yang Anda maksud adalah `~` ketika Anda memakai `~`
     - `~` bersifat "temporal", sedangkan `^` mengikuti leluhur
     - `~~` sama dengan `^^`
     - dengan `~`, Anda juga bisa menulis `X~3` untuk "3 commit lebih lama daripada `X`
     - Anda tidak menginginkan `^3`
   - `git diff HEAD^`
 - `-` berarti "nama sebelumnya"
 - sebagian besar perintah bekerja pada `HEAD` kecuali Anda memberi argumen lain

## Bereskan kekacauan Anda

Riwayat commit Anda _sangat_ sering berakhir seperti ini:

 - `add feature x` -- mungkin bahkan dengan pesan commit tentang `x`!
 - `forgot to add file`
 - `fix bug`
 - `typo`
 - `typo2`
 - `actually fix`
 - `actually actually fix`
 - `tests pass`
 - `fix example code`
 - `typo`
 - `x`
 - `x`
 - `x`
 - `x`

Bagi git, itu _tidak masalah_, tetapi tidak banyak membantu diri Anda di masa depan atau orang lain yang ingin tahu apa yang berubah. git memungkinkan Anda merapikannya:

 - `git commit --amend`: menggabungkan perubahan di staging ke commit sebelumnya
   - perhatikan bahwa ini _mengubah_ commit sebelumnya dan memberinya hash baru!
 - `git rebase -i HEAD~13` itu _ajaib_. Untuk setiap commit dari 13 terakhir, pilih apa yang akan dilakukan:
   - default-nya `pick`; tidak melakukan apa-apa
   - `r`: mengubah pesan commit
   - `e`: mengubah commit (menambah atau menghapus berkas)
   - `s`: menggabungkan commit dengan yang sebelumnya dan mengedit pesan commit
   - `f`: "fixup" -- menggabungkan commit dengan yang sebelumnya; membuang pesan commit
   - di akhir, `HEAD` diarahkan ke commit yang sekarang menjadi commit terakhir
   - sering disebut _squashing_ commit
   - yang sebenarnya dilakukan: memundurkan `HEAD` ke titik awal rebase, lalu menerapkan ulang commit secara berurutan sesuai arahan.
 - `git reset --hard NAME`: mengembalikan keadaan semua berkas ke keadaan `NAME` (atau `HEAD` jika tidak ada nama yang diberikan). Praktis untuk membatalkan perubahan.

## Bermain dengan orang lain

Kegunaan umum version control adalah memungkinkan beberapa orang membuat perubahan pada sekumpulan berkas tanpa saling mengganggu. Atau lebih tepatnya, memastikan bahwa _jika_ mereka saling mengganggu, perubahan orang lain tidak ditimpa diam-diam.

git adalah VCS _terdistribusi_: setiap orang punya salinan lokal seluruh repository (tepatnya, semua yang dipilih orang lain untuk dipublikasikan). Beberapa VCS bersifat _terpusat_ (misalnya subversion): server punya semua commit, klien hanya punya berkas yang mereka "checkout". Pada dasarnya, klien hanya punya berkas _saat ini_, dan perlu meminta ke server jika menginginkan yang lain.

Setiap salinan repository git bisa didaftarkan sebagai "remote". Anda bisa menyalin repository git yang ada dengan `git clone ADDRESS` (sebagai ganti `git
init`). Ini membuat remote bernama _origin_ yang menunjuk ke `ADDRESS`. Anda bisa mengambil nama beserta commit yang ditunjuknya dari sebuah remote dengan `git fetch REMOTE`. Semua nama di sebuah remote tersedia bagi Anda sebagai `REMOTE/NAME`, dan bisa dipakai seperti nama lokal.

Jika punya akses tulis ke sebuah remote, Anda bisa mengubah nama di remote supaya menunjuk ke commit yang Anda buat dengan `git push`. Misalnya, mari arahkan nama (branch) master di remote `origin` ke commit yang saat ini ditunjuk branch master kita:

   - `git push origin master:master`
   - supaya praktis, Anda bisa menetapkan `origin/master` sebagai target default saat melakukan `git push` dari branch saat ini dengan `-u`
   - pikirkan: apa yang dilakukan ini? `git push origin master:HEAD^`

Anda akan sering memakai GitHub, GitLab, BitBucket, atau yang lain sebagai remote. Bagi git, tidak ada yang "istimewa" dari itu. Semuanya hanya nama dan commit. Jika seseorang membuat perubahan di master dan memperbarui `github/master` supaya menunjuk ke commit mereka (sebentar lagi kita bahas), saat Anda melakukan `git fetch github`, Anda bisa melihat perubahan mereka dengan `git log github/master`.

## Bekerja dengan orang lain

Sejauh ini, branch tampak tidak berguna: Anda bisa membuatnya, bekerja di sana, lalu apa? Pada akhirnya master akan Anda arahkan ke sana juga, bukan?

 - bagaimana jika Anda harus memperbaiki sesuatu saat mengerjakan fitur besar?
 - bagaimana jika sementara itu orang lain membuat perubahan di master?

Cepat atau lambat, Anda harus melakukan _merge_ perubahan di satu branch dengan perubahan di branch lain, baik perubahan itu dibuat oleh Anda maupun orang lain. git memungkinkannya dengan, tentu saja, `git merge NAME`. `merge` akan:

 - mencari titik terakhir saat `HEAD` dan `NAME` punya leluhur commit yang sama (yaitu titik tempat keduanya bercabang)
 - (mencoba) menerapkan semua perubahan itu ke `HEAD` saat ini
 - menghasilkan commit yang memuat semua perubahan itu, dan mencantumkan `HEAD` dan `NAME` sebagai leluhurnya
 - mengarahkan `HEAD` ke hash commit itu

Setelah fitur besar Anda selesai, Anda bisa melakukan merge branch-nya ke master, dan git akan memastikan tidak ada perubahan yang hilang dari kedua branch!

Jika pernah memakai git, Anda mungkin mengenal `merge` dengan nama lain: `pull`. Saat Anda menjalankan `git pull REMOTE BRANCH`, artinya:

 - `git fetch REMOTE`
 - `git merge REMOTE/BRANCH`
 - seperti pada `push`, `REMOTE` dan `BRANCH` sering dihilangkan dan dipakai branch remote yang "dilacak" (ingat `-u`?)

Ini biasanya bekerja _sangat baik_, selama perubahan di branch yang digabungkan saling terpisah. Jika tidak, Anda memperoleh _merge conflict_. Kedengarannya menakutkan...

 - merge conflict hanyalah cara git memberi tahu bahwa ia tidak tahu seperti apa seharusnya diff akhirnya
 - git berhenti sejenak dan meminta Anda menyelesaikan staging untuk "merge commit"
 - buka berkas yang konflik di editor dan cari deretan kurung sudut (`<<<<<<<`). Bagian di atas `=======` adalah perubahan yang dibuat di `HEAD` sejak commit leluhur bersama. Bagian di bawahnya adalah perubahan yang dibuat di `NAME` sejak commit bersama itu.
 - `git mergetool` cukup praktis -- membuka editor diff
 - setelah konflik _diselesaikan_ dengan menentukan seperti apa berkas itu seharusnya, masukkan perubahannya ke staging dengan `git add`.
 - setelah semua konflik selesai, akhiri dengan `git commit`
   - Anda bisa menyerah dengan `git merge --abort`

Anda baru saja menyelesaikan merge conflict git pertama Anda! \o/ Sekarang Anda bisa memublikasikan perubahan yang sudah selesai dengan `git push`

## Saat dua dunia bertabrakan

Saat Anda melakukan `push`, git memeriksa bahwa tidak ada pekerjaan orang lain yang hilang jika nama remote yang dituju diperbarui. Caranya adalah memeriksa bahwa commit saat ini dari nama remote itu merupakan leluhur commit yang Anda push. Jika ya, git bisa dengan aman memperbarui namanya; ini disebut _fast-forwarding_. Jika tidak, git akan menolak memperbarui nama remote dan memberi tahu bahwa ada perubahan.

Jika push Anda ditolak, apa yang harus dilakukan?

 - lakukan merge perubahan remote dengan `git pull` (yaitu `fetch` + `merge`)
 - paksa push dengan `--force`: ini akan menghilangkan perubahan orang lain!
   - ada juga `--force-with-lease`, yang hanya memaksakan perubahan jika nama remote belum berubah sejak terakhir kali Anda melakukan fetch dari remote itu. Jauh lebih aman!
   - jika Anda melakukan rebase commit lokal yang sebelumnya sudah di-push ("history rewriting"; sebaiknya jangan dilakukan), Anda harus melakukan force push. Pikirkan alasannya!
 - coba terapkan ulang perubahan Anda "di atas" perubahan yang dibuat di remote
   - inilah `rebase`!
     - mundurkan semua commit lokal sejak leluhur bersama
     - fast-forward `HEAD` ke commit di nama remote
     - terapkan commit lokal secara berurutan
       - mungkin ada konflik yang harus diselesaikan secara manual
       - `git rebase --continue` atau `--abort`
     - lebih banyak lagi [di sini](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
   - `git pull --rebase` akan memulai proses ini untuk Anda
   - memilih merge atau rebase adalah topik yang ramai diperdebatkan! beberapa bacaan bagus:
     - [ini](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
     - [ini](https://web.archive.org/web/20210106220723/https://derekgourlay.com/blog/git-when-to-merge-vs-when-to-rebase/)
     - [ini](https://stackoverflow.com/questions/804115/when-do-you-use-git-rebase-instead-of-git-merge)

# Bacaan lanjutan

[![XKCD tentang git](https://imgs.xkcd.com/comics/git.png)](https://xkcd.com/1597/)

 - [Learn git branching](https://learngitbranching.js.org/)
 - [How to explain git in simple words](https://smusamashah.github.io/blog/2017/10/14/explain-git-in-simple-words)
 - [Git from the bottom up](https://jwiegley.github.io/git-from-the-bottom-up/)
 - [Git for computer scientists](https://eagain.net/articles/git-for-computer-scientists/)
 - [Oh shit, git!](https://ohshitgit.com/)
 - [Buku Pro Git](https://git-scm.com/book/en/v2)

# Latihan

1. Di sebuah repo, coba ubah berkas yang sudah ada. Apa yang terjadi saat Anda menjalankan `git stash`? Apa yang Anda lihat saat menjalankan `git log --all --oneline`? Jalankan `git stash pop` untuk membatalkan apa yang Anda lakukan dengan `git stash`. Dalam skenario apa ini berguna?

1. Kesalahan yang umum saat mempelajari git adalah melakukan commit berkas besar yang seharusnya tidak dikelola git atau menambahkan informasi sensitif. Coba tambahkan sebuah berkas ke repository, buat beberapa commit, lalu hapus berkas itu dari riwayat (Anda mungkin ingin melihat [ini](https://help.github.com/articles/removing-sensitive-data-from-a-repository/)). Jika Anda memang ingin git mengelola berkas besar, pelajari [Git-LFS](https://git-lfs.github.com/)

1. Git sangat praktis untuk membatalkan perubahan, tetapi kita perlu mengenal bahkan perubahan yang paling jarang terjadi
   1. Jika sebuah berkas keliru diubah di suatu commit, perubahannya bisa dibalikkan dengan `git revert`. Namun, jika sebuah commit mencakup beberapa perubahan, `revert` mungkin bukan pilihan terbaik. Bagaimana cara memakai `git checkout` untuk memulihkan versi berkas dari commit tertentu?
   1. Buat branch, buat commit di branch itu, lalu hapus branch-nya. Masih bisakah Anda memulihkan commit itu? Coba pelajari `git reflog`. (Catatan: segera pulihkan hal yang dangling, karena git secara berkala membersihkan commit yang tidak ditunjuk apa pun.)
   1. Jika terlalu cepat memakai `git reset --hard` alih-alih `git reset`, perubahan bisa mudah hilang. Namun, karena perubahan itu sudah masuk staging, kita bisa memulihkannya. (pelajari `git fsck --lost-found` dan `.git/lost-found`)

1. Di repo git mana pun, lihat folder `.git/hooks`; Anda akan menemukan sejumlah skrip berakhiran `.sample`. Jika namanya diganti tanpa `.sample`, skrip itu akan berjalan sesuai namanya. Misalnya, `pre-commit` akan dijalankan sebelum commit dilakukan. Bereksperimenlah dengannya

1. Seperti banyak tool command line, `git` menyediakan berkas konfigurasi (atau dotfile) bernama `~/.gitconfig`. Buat alias di `~/.gitconfig` sehingga saat menjalankan `git graph`, Anda memperoleh output `git log --oneline --decorate --all --graph` (ini perintah yang bagus untuk cepat memvisualisasikan graf commit)

1. Git juga memungkinkan Anda mendefinisikan pola ignore global di `~/.gitignore_global`; ini berguna untuk mencegah kesalahan umum seperti menambahkan kunci RSA. Buat berkas `~/.gitignore_global` dan tambahkan pola `*rsa`, lalu uji bahwa pola itu berfungsi di sebuah repo.

1. Setelah makin terbiasa dengan `git`, Anda akan sering menemui tugas yang umum, seperti mengedit `.gitignore`. [git extras](https://github.com/tj/git-extras/blob/master/Commands.md) menyediakan sejumlah utilitas kecil yang terintegrasi dengan `git`. Misalnya, `git ignore PATTERN` akan menambahkan pola yang ditentukan ke berkas `.gitignore` di repo Anda, dan `git ignore-io LANGUAGE` akan mengambil pola ignore yang umum untuk bahasa itu dari [gitignore.io](https://www.gitignore.io). Pasang `git extras` dan coba beberapa tool seperti `git alias` atau `git ignore`.

1. Program GUI Git kadang sangat membantu. Coba jalankan [gitk](https://git-scm.com/docs/gitk) di sebuah repo git dan jelajahi berbagai bagian antarmukanya. Lalu jalankan `gitk --all`. Apa perbedaannya?

1. Setelah terbiasa dengan aplikasi command line, tool GUI bisa terasa merepotkan/berat. Jalan tengah yang bagus adalah tool berbasis ncurses, yang bisa dinavigasi dari command line dan tetap menyediakan antarmuka interaktif. Untuk Git ada [tig](https://github.com/jonas/tig); coba pasang dan jalankan di sebuah repo. Beberapa contoh pemakaiannya ada [di sini](https://www.atlassian.com/blog/git/git-tig).


{% comment %}

 - forced push + `--force-with-lease`
 - git merge/rebase --abort
 - git blame
 - exercise about why rebasing public commits is bad

{% endcomment %}
