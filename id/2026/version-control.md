---
layout: lecture-id
title: "Version Control dan Git"
description: >
  Pelajari data model Git serta cara memakai Git untuk version control dan kolaborasi.
thumbnail: /static/assets/thumbnails/2026/lec5.png
date: 2026-01-16
ready: true
video:
  aspect: 56.25
  id: 9K8lB61dl3Y
lang: id
permalink: /id/2026/version-control/
---

Version control system (VCS) adalah tool untuk melacak perubahan pada source code (atau kumpulan berkas dan folder lain). Sesuai namanya, tool ini membantu menyimpan riwayat perubahan; selain itu, tool ini mempermudah kolaborasi. Secara logis, VCS melacak perubahan sebuah folder beserta isinya sebagai rangkaian _snapshot_. Setiap snapshot merangkum seluruh keadaan berkas/folder di dalam satu direktori tingkat atas. VCS juga menyimpan metadata seperti pembuat setiap snapshot, pesan yang menyertainya, dan sebagainya.

Mengapa version control berguna? Bahkan saat bekerja sendirian, Anda bisa melihat snapshot lama sebuah proyek, menyimpan catatan alasan di balik perubahan tertentu, mengerjakan beberapa branch pengembangan secara paralel, dan banyak lagi. Saat bekerja dengan orang lain, version control sangat berharga untuk melihat apa yang diubah orang lain dan menyelesaikan konflik saat pengembangan berlangsung bersamaan.

VCS modern juga memungkinkan Anda menjawab dengan mudah (dan sering kali otomatis) pertanyaan seperti:

- Siapa yang menulis module ini?
- Kapan baris tertentu di berkas tertentu ini diedit? Oleh siapa? Mengapa diedit?
- Dalam 1000 revisi terakhir, kapan/mengapa sebuah unit test berhenti berfungsi?

Ada VCS lain, tetapi **Git** adalah standar de facto untuk version control. [Komik XKCD](https://xkcd.com/1597/) ini menggambarkan reputasi Git:

![xkcd 1597](https://imgs.xkcd.com/comics/git.png)

Karena antarmuka Git merupakan abstraksi yang bocor (leaky abstraction), mempelajari Git dari atas ke bawah (mulai dari antarmukanya / command-line interface) bisa sangat membingungkan. Anda bisa saja menghafal beberapa perintah, menganggapnya mantra ajaib, dan mengikuti cara di komik tadi setiap kali terjadi masalah.

Antarmuka Git memang jelek, tetapi desain dan gagasan di baliknya indah. Antarmuka yang jelek harus _dihafal_, sedangkan desain yang indah bisa _dipahami_. Karena itu, kami menjelaskan Git dari bawah ke atas, mulai dari data model, lalu command-line interface-nya. Setelah data model dipahami, perintah-perintahnya lebih mudah dimengerti sebagai cara memanipulasi data model itu.

# Data Model Git

Kecerdikan Git terletak pada data model-nya yang dirancang matang, yang memungkinkan semua fitur bagus version control seperti menyimpan riwayat, mendukung branch, dan memungkinkan kolaborasi.

## Snapshots

Git memodelkan riwayat kumpulan berkas dan folder dalam sebuah direktori tingkat atas sebagai rangkaian snapshot. Dalam terminologi Git, berkas disebut "blob", yang tidak lain hanya sekumpulan byte. Direktori disebut "tree", yang memetakan nama ke blob atau tree (sehingga direktori bisa berisi direktori lain). Snapshot adalah tree tingkat atas yang sedang dilacak. Misalnya, kita bisa punya tree seperti ini:

```
<root> (tree)
|
+- foo (tree)
|  |
|  + bar.txt (blob, contents = "hello world")
|
+- baz.txt (blob, contents = "git is wonderful")
```

Tree tingkat atas berisi dua elemen: tree "foo" (yang berisi satu elemen, blob "bar.txt") dan blob "baz.txt".

## Memodelkan Riwayat: Menghubungkan Snapshot

Bagaimana sebaiknya version control system menghubungkan snapshot? Salah satu model sederhana adalah riwayat linear, yaitu daftar snapshot yang terurut menurut waktu. Karena berbagai alasan, Git tidak memakai model sesederhana ini.

Di Git, riwayat adalah directed acyclic graph (DAG) dari snapshot. Istilah matematikanya mungkin terdengar rumit, tetapi jangan gentar. Artinya hanya bahwa setiap snapshot di Git merujuk ke sekumpulan "parent", yaitu snapshot yang mendahuluinya. Disebut sekumpulan parent, bukan satu parent (seperti pada riwayat linear), karena sebuah snapshot bisa berasal dari beberapa parent, misalnya akibat penggabungan (merge) dua branch pengembangan yang paralel.

Git menyebut snapshot ini "commit". Jika divisualisasikan, riwayat commit bisa tampak seperti ini:

```
o <-- o <-- o <-- o
            ^
             \
              --- o <-- o
```

Pada gambar ASCII di atas, setiap `o` mewakili satu commit (snapshot). Panah menunjuk ke parent setiap commit (hubungannya "didahului oleh", bukan "diikuti oleh"). Setelah commit ketiga, riwayat bercabang menjadi dua branch terpisah. Ini bisa berarti, misalnya, dua fitur berbeda sedang dikembangkan secara paralel dan independen. Kelak, kedua branch bisa di-merge untuk membuat snapshot baru yang memuat kedua fitur, sehingga riwayatnya menjadi seperti ini, dengan merge commit yang baru dibuat dicetak tebal:

<pre class="highlight">
<code>
o <-- o <-- o <-- o <---- <strong>o</strong>
            ^            /
             \          v
              --- o <-- o
</code>
</pre>

Commit di Git bersifat immutable. Bukan berarti kesalahan tidak bisa diperbaiki; hanya saja "edit" pada riwayat commit sebenarnya membuat commit yang sama sekali baru, lalu reference (lihat di bawah) diperbarui supaya menunjuk ke commit baru itu.

## Data model, sebagai pseudocode

Melihat data model Git dalam bentuk pseudocode bisa membantu pemahaman:

```
// a file is a bunch of bytes
type blob = array<byte>

// a directory contains named files and directories
type tree = map<string, tree | blob>

// a commit has parents, metadata, and the top-level tree
type commit = struct {
    parents: array<commit>
    author: string
    message: string
    snapshot: tree
}
```

Model riwayat yang bersih dan sederhana.

## Object dan Content-addressing

Sebuah "object" adalah blob, tree, atau commit:

```
type object = blob | tree | commit
```

Di penyimpanan data Git, semua object dialamatkan berdasarkan isinya (content-addressed) dengan [hash SHA-1](https://en.wikipedia.org/wiki/SHA-1)-nya.

```
objects = map<string, object>

def store(object):
    id = sha1(object)
    objects[id] = object

def load(id):
    return objects[id]
```

Dengan cara ini, blob, tree, dan commit disatukan: semuanya adalah object. Ketika merujuk ke object lain, representasinya di disk tidak benar-benar _memuat_ object itu, tetapi menyimpan reference berupa hash-nya.

Misalnya, tree untuk contoh struktur direktori [di atas](#snapshots) (divisualisasikan dengan `git cat-file -p 698281bc680d1995c5f4caaf3359721a5a58d48d`) tampak seperti ini:

```
100644 blob 4448adbf7ecd394f42ae135bbeed9676e894af85    baz.txt
040000 tree c68d233a33c5c06e0340e4c224f0afca87c8ce87    foo
```

Tree itu sendiri berisi pointer ke isinya, `baz.txt` (blob) dan `foo` (tree). Jika kita melihat isi yang dialamatkan oleh hash milik baz.txt dengan `git cat-file -p 4448adbf7ecd394f42ae135bbeed9676e894af85`, hasilnya:

```
git is wonderful
```

## Reference

Sekarang, semua snapshot bisa diidentifikasi dengan hash SHA-1-nya. Ini merepotkan, karena manusia tidak pandai mengingat string berisi 40 karakter heksadesimal.

Solusi Git untuk masalah ini adalah nama yang mudah dibaca manusia untuk hash SHA-1, yang disebut "reference". Reference adalah pointer ke commit. Berbeda dengan object yang immutable, reference bersifat mutable (bisa diperbarui supaya menunjuk ke commit baru). Misalnya, reference `master` biasanya menunjuk ke commit terbaru di branch pengembangan utama.

```
references = map<string, string>

def update_reference(name, id):
    references[name] = id

def read_reference(name):
    return references[name]

def load_reference(name_or_id):
    if name_or_id in references:
        return load(references[name_or_id])
    else:
        return load(name_or_id)
```

Dengan ini, Git bisa memakai nama yang mudah dibaca seperti "master" untuk merujuk ke snapshot tertentu dalam riwayat, bukan string heksadesimal yang panjang.

Satu detail lagi: kita sering memerlukan konsep "posisi kita saat ini" dalam riwayat, supaya saat membuat snapshot baru kita tahu snapshot itu relatif terhadap apa (bagaimana field `parents` pada commit diisi). Di Git, "posisi kita saat ini" adalah reference khusus bernama "HEAD".

## Repositories

Akhirnya, kita bisa mendefinisikan apa itu _repository_ Git (kurang lebih): data `objects` dan `references`.

Di disk, yang disimpan Git hanyalah object dan reference: itulah seluruh data model Git. Semua perintah `git` berpadanan dengan suatu manipulasi pada DAG commit, yaitu menambah object dan menambah/memperbarui reference.

Setiap kali mengetik perintah, pikirkan manipulasi apa yang dilakukannya pada struktur data graph di baliknya. Sebaliknya, jika Anda ingin melakukan perubahan tertentu pada DAG commit, misalnya "buang perubahan yang belum di-commit dan arahkan ref 'master' ke commit `5d83f9e`", kemungkinan ada perintah untuk itu (dalam contoh ini, `git checkout master; git reset
--hard 5d83f9e`).

# Staging area

Ini konsep lain yang tidak bergantung pada data model, tetapi merupakan bagian dari antarmuka untuk membuat commit.

Salah satu cara yang terbayang untuk mengimplementasikan snapshot seperti di atas adalah menyediakan perintah "buat snapshot" yang membuat snapshot baru dari _keadaan saat ini_ di working directory. Beberapa tool version control bekerja seperti ini, tetapi Git tidak. Kita menginginkan snapshot yang bersih, dan membuat snapshot dari keadaan saat ini tidak selalu ideal. Bayangkan Anda sudah mengimplementasikan dua fitur terpisah dan ingin membuat dua commit terpisah: yang pertama memperkenalkan fitur pertama, yang berikutnya fitur kedua. Atau bayangkan Anda menambahkan print statement untuk debugging di seluruh kode, bersama sebuah perbaikan bug; Anda ingin meng-commit perbaikan bug-nya dan membuang semua print statement itu.

Git mengakomodasi skenario seperti itu dengan membiarkan Anda menentukan perubahan mana yang masuk ke snapshot berikutnya, lewat mekanisme yang disebut "staging area".

# Command-line Interface Git

Supaya informasinya tidak ditulis dua kali, perintah-perintah di bawah tidak kami jelaskan secara rinci di catatan kuliah ini. Untuk informasi lebih lanjut, lihat [Pro Git](https://git-scm.com/book/en/v2) yang sangat kami rekomendasikan, atau tonton video kuliahnya.

## Dasar-dasar

- `git help <command>`: menampilkan bantuan untuk sebuah perintah git
- `git init`: membuat repo git baru, dengan data tersimpan di direktori `.git`
- `git status`: memberi tahu apa yang sedang terjadi
- `git add <filename>`: menambahkan berkas ke staging area
- `git commit`: membuat commit baru
    - Tulislah [pesan commit yang baik](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)!
    - Lebih banyak lagi alasan untuk menulis [pesan commit yang baik](https://chris.beams.io/posts/git-commit/)!
- `git log`: menampilkan log riwayat yang diratakan (linear)
- `git log --all --graph --decorate`: memvisualisasikan riwayat sebagai DAG
- `git diff <filename>`: menampilkan perubahan Anda relatif terhadap staging area
- `git diff <revision> <filename>`: menampilkan perbedaan sebuah berkas antar-snapshot
- `git checkout <revision>`: memperbarui HEAD (dan branch saat ini jika yang di-checkout adalah branch)

## Branching dan Merging

- `git branch`: menampilkan branch
- `git branch <name>`: membuat branch
- `git switch <name>`: beralih ke branch
- `git checkout -b <name>`: membuat branch dan beralih ke branch tersebut
    - sama dengan `git branch <name>; git switch <name>`
- `git merge <revision>`: melakukan merge ke branch saat ini
- `git mergetool`: memakai tool canggih untuk membantu menyelesaikan merge conflict
- `git rebase`: me-rebase sekumpulan patch ke base yang baru

## Remotes

- `git remote`: mencantumkan remote
- `git remote add <name> <url>`: menambahkan remote
- `git push <remote> <local branch>:<remote branch>`: mengirim object ke remote dan memperbarui reference di remote
- `git branch --set-upstream-to=<remote>/<remote branch>`: mengatur hubungan antara branch lokal dan branch remote
- `git fetch`: mengambil object/reference dari remote
- `git pull`: sama dengan `git fetch; git merge`
- `git clone`: mengunduh repository dari remote

## Membatalkan Perubahan

- `git commit --amend`: mengedit isi/pesan sebuah commit
- `git reset <file>`: mengeluarkan berkas dari staging area
- `git restore`: membuang perubahan

# Git Tingkat Lanjut

- `git config`: Git [sangat bisa dikustomisasi](https://git-scm.com/docs/git-config)
- `git clone --depth=1`: shallow clone, tanpa riwayat versi yang lengkap
- `git add -p`: staging interaktif
- `git rebase -i`: rebase interaktif
- `git blame`: menampilkan siapa yang terakhir mengedit setiap baris
- `git stash`: menyingkirkan sementara perubahan di working directory
- `git bisect`: binary search pada riwayat (misalnya untuk mencari regresi)
- `git revert`: membuat commit baru yang membalikkan efek commit sebelumnya
- `git worktree`: men-checkout beberapa branch pada saat yang sama
- `.gitignore`: [menentukan](https://git-scm.com/docs/gitignore) berkas yang sengaja tidak dilacak dan harus diabaikan

# Lain-lain

- **GUI**: ada banyak [klien GUI](https://git-scm.com/downloads/guis) untuk Git. Kami sendiri tidak memakainya dan lebih memilih command-line interface.
- **Integrasi shell**: sangat praktis jika status Git tampil di prompt shell ([zsh](https://github.com/olivierverdier/zsh-git-prompt), [bash](https://github.com/magicmonty/bash-git-prompt)). Sering sudah disertakan dalam framework seperti [Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh).
- **Integrasi editor**: serupa dengan yang di atas, integrasi praktis dengan banyak fitur. [fugitive.vim](https://github.com/tpope/vim-fugitive) adalah yang standar untuk Vim.
- **Alur kerja**: kami sudah mengajarkan data model dan beberapa perintah dasar; kami belum membahas praktik apa yang sebaiknya diikuti dalam proyek besar (dan ada [banyak](https://nvie.com/posts/a-successful-git-branching-model/) [pendekatan](https://www.endoflineblog.com/gitflow-considered-harmful) [berbeda](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)).
- **GitHub**: Git bukan GitHub. GitHub punya cara khusus untuk menyumbangkan kode ke proyek lain, yang disebut [pull request](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests).
- **Penyedia Git lain**: GitHub bukan satu-satunya: ada banyak layanan hosting repository Git, seperti [GitLab](https://about.gitlab.com/) dan [BitBucket](https://bitbucket.org/).

# Sumber Belajar

- [Pro Git](https://git-scm.com/book/en/v2) **sangat kami rekomendasikan untuk dibaca**. Karena Anda sudah memahami data model-nya, Bab 1--5 seharusnya mengajarkan sebagian besar yang diperlukan untuk mahir memakai Git. Bab-bab selanjutnya memuat materi lanjutan yang menarik.
- [Oh Shit, Git!?!](https://ohshitgit.com/) adalah panduan singkat untuk memulihkan diri dari beberapa kesalahan Git yang umum.
- [Git for Computer
Scientists](https://eagain.net/articles/git-for-computer-scientists/) adalah
penjelasan singkat tentang data model Git, dengan lebih sedikit pseudocode dan lebih banyak diagram
menarik daripada catatan kuliah ini.
- [Git from the Bottom Up](https://jwiegley.github.io/git-from-the-bottom-up/) menjelaskan secara rinci implementasi Git, tidak hanya data model-nya, bagi yang ingin tahu.
- [How to explain git in simple
words](https://smusamashah.github.io/blog/2017/10/14/explain-git-in-simple-words)
- [Learn Git Branching](https://learngitbranching.js.org/) adalah game berbasis browser yang mengajarkan Git.

# Latihan

1. Jika belum pernah memakai Git, bacalah beberapa bab awal [Pro Git](https://git-scm.com/book/en/v2) atau ikuti tutorial seperti [Learn Git Branching](https://learngitbranching.js.org/). Selama mengerjakannya, hubungkan perintah Git dengan data model-nya.
1. Clone [repository untuk
situs kelas](https://github.com/missing-semester/missing-semester).
    1. Jelajahi riwayat versi dengan memvisualisasikannya sebagai graph.
    1. Siapa orang terakhir yang mengubah `README.md`? (Petunjuk: gunakan `git log` dengan sebuah argumen).
    1. Apa pesan commit untuk perubahan terakhir pada baris `collections:` di `_config.yml`? (Petunjuk: gunakan `git blame` dan `git
       show`).
1. Salah satu kesalahan umum saat belajar Git adalah meng-commit berkas besar yang seharusnya tidak dikelola Git atau memasukkan informasi sensitif. Coba tambahkan sebuah berkas ke repository, buat beberapa commit, lalu hapus berkas itu dari _riwayat_ (bukan hanya dari commit terbaru). [Halaman ini](https://help.github.com/articles/removing-sensitive-data-from-a-repository/) mungkin membantu.
1. Clone salah satu repository dari GitHub, lalu ubah salah satu berkasnya. Apa yang terjadi saat Anda menjalankan `git stash`? Apa yang terlihat saat menjalankan `git log
   --all --oneline`? Jalankan `git stash pop` untuk membatalkan apa yang Anda lakukan dengan `git stash`. Dalam skenario apa ini berguna?
1. Seperti banyak tool command-line, Git menyediakan berkas konfigurasi (atau dotfile) bernama `~/.gitconfig`. Buat alias di `~/.gitconfig` supaya `git graph` menghasilkan output `git log --all --graph --decorate
   --oneline`. Anda bisa [mengedit](https://git-scm.com/docs/git-config#Documentation/git-config.txt-alias) berkas `~/.gitconfig` secara langsung atau memakai perintah `git config` untuk menambahkan alias itu. Informasi tentang alias git ada [di sini](https://git-scm.com/book/en/v2/Git-Basics-Git-Aliases).
1. Anda bisa menentukan pola ignore global di `~/.gitignore_global` setelah menjalankan `git config --global core.excludesfile ~/.gitignore_global`. Perintah ini menetapkan lokasi berkas ignore global yang dipakai Git, tetapi Anda tetap harus membuat berkasnya sendiri di path itu. Siapkan berkas gitignore global untuk mengabaikan berkas sementara khusus OS atau editor, seperti `.DS_Store`.
1. Fork [repository situs web kelas ini](https://github.com/missing-semester/missing-semester), temukan salah ketik atau perbaikan lain yang bisa Anda buat, dan kirimkan pull request di GitHub ([halaman ini](https://github.com/firstcontributions/first-contributions) mungkin membantu). Kirimkan hanya PR yang berguna (tolong jangan spam kami!). Jika tidak menemukan perbaikan, Anda boleh melewati latihan ini.
1. Latih penyelesaian merge conflict dengan menyimulasikan skenario kolaborasi:
    1. Buat repository baru dengan `git init`, lalu buat berkas `recipe.txt` berisi beberapa baris (misalnya resep sederhana).
    1. Commit berkas itu, lalu buat dua branch: `git branch salty` dan `git branch
       sweet`.
    1. Di branch `salty`, ubah satu baris (misalnya "1 cup sugar" menjadi "1 cup salt"), lalu commit.
    1. Di branch `sweet`, ubah baris yang sama secara berbeda (misalnya "1 cup sugar" menjadi "2 cups sugar"), lalu commit.
    1. Sekarang pindah ke `master` dan coba `git merge salty`, lalu `git merge
       sweet`. Apa yang terjadi? Lihat isi `recipe.txt` - apa arti penanda `<<<<<<<`, `=======`, dan `>>>>>>>`?
    1. Selesaikan konfliknya dengan mengedit berkas supaya isinya sesuai keinginan Anda, menghapus penanda konflik, lalu menuntaskan merge dengan `git add` dan `git commit` (atau `git merge --continue`). Atau coba gunakan `git mergetool` untuk menyelesaikan konflik dengan tool merge berbasis grafis atau terminal.
    1. Gunakan `git log --graph --oneline` untuk memvisualisasikan riwayat merge yang baru saja
       Anda buat.
