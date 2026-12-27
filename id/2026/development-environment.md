---
layout: lecture-id
title: "Development Environment dan Tool"
description: >
  Pelajari IDE, Vim, language server, dan tool pengembangan berbasis AI.
thumbnail: /static/assets/thumbnails/2026/lec3.png
date: 2026-01-14
ready: true
video:
  aspect: 56.25
  id: QnM1nVzrkx8
lang: id
permalink: /id/2026/development-environment/
---

_Development environment_ adalah sekumpulan tool untuk mengembangkan software. Intinya adalah kemampuan mengedit teks, beserta fitur pendamping seperti syntax highlighting, type checking, pemformatan kode, dan autocomplete. _Integrated development environment_ (IDE) seperti [VS Code][vs-code] menyatukan semua kemampuan ini dalam satu aplikasi. Alur kerja pengembangan berbasis terminal menggabungkan tool seperti [tmux](https://github.com/tmux/tmux) (terminal multiplexer), [Vim](https://www.vim.org/) (text editor), [Zsh](https://www.zsh.org/) (shell), dan tool command-line khusus bahasa tertentu, seperti [Ruff](https://docs.astral.sh/ruff/) (linter dan code formatter Python) serta [Mypy](https://mypy-lang.org/) (type checker Python).

IDE dan alur kerja berbasis terminal punya kelebihan dan kekurangan masing-masing. Misalnya, IDE grafis bisa lebih mudah dipelajari, dan IDE masa kini umumnya punya integrasi AI bawaan yang lebih baik, seperti autocomplete AI. Di sisi lain, alur kerja berbasis terminal itu ringan, dan mungkin menjadi satu-satunya pilihan di lingkungan tanpa GUI atau yang tidak mengizinkan Anda memasang software. Kami menyarankan Anda mengenal dasar keduanya dan benar-benar menguasai setidaknya satu. Jika belum punya IDE favorit, kami menyarankan mulai dari [VS Code][vs-code].

Di kuliah ini, kita akan membahas:

- [Text editing and Vim](#text-editing-and-vim)
- [Code intelligence and language servers](#code-intelligence-and-language-servers)
- [AI-powered development](#ai-powered-development)
- [Extensions and other IDE functionality](#extensions-and-other-ide-functionality)

[vs-code]: https://code.visualstudio.com/

<a id="text-editing-and-vim"></a>
# Pengeditan Teks dan Vim

Saat memprogram, sebagian besar waktu Anda dihabiskan untuk menelusuri kode, membaca potongan kode, dan mengubah kode, bukan menulis teks panjang atau membaca berkas dari atas ke bawah. [Vim] adalah text editor yang dioptimalkan untuk pembagian pekerjaan seperti ini.

**Filosofi Vim.** Vim dibangun di atas gagasan yang indah: antarmukanya sendiri adalah bahasa pemrograman yang dirancang untuk menelusuri dan mengedit teks. Penekanan tombol (dengan nama yang mudah diingat) adalah perintah, dan perintah-perintah ini bisa dirangkai. Vim menghindari mouse karena terlalu lambat; tombol panah pun dihindari karena menuntut terlalu banyak gerakan. Hasilnya: editor yang terasa seperti antarmuka otak-komputer dan mampu mengimbangi kecepatan berpikir Anda.

**Dukungan Vim di software lain.** Anda tidak harus memakai [Vim] itu sendiri untuk memanfaatkan gagasan intinya. Banyak program yang melibatkan pengeditan teks mendukung "Vim mode", baik sebagai fitur bawaan maupun plugin. Misalnya, VS Code punya plugin [VSCodeVim](https://marketplace.visualstudio.com/items?itemName=vscodevim.vim), Zsh punya [dukungan bawaan](https://zsh.sourceforge.io/Guide/zshguide04.html) untuk emulasi Vim, bahkan Claude Code punya [dukungan bawaan](https://code.claude.com/docs/en/interactive-mode#vim-editor-mode) untuk Vim editor mode. Kemungkinan besar, tool apa pun yang Anda pakai untuk mengedit teks mendukung Vim mode dengan suatu cara.

## Modal editing

Vim adalah _modal editor_: Vim punya beberapa mode operasi untuk jenis tugas yang berbeda.

- **Normal**: untuk berpindah-pindah di dalam berkas dan melakukan pengeditan
- **Insert**: untuk menyisipkan teks
- **Replace**: untuk mengganti teks
- **Visual** (biasa, baris, atau blok): untuk memilih blok teks
- **Command-line**: untuk menjalankan perintah

Arti penekanan tombol berbeda di setiap mode. Misalnya, huruf `x` di Insert mode menyisipkan karakter "x", di Normal mode menghapus karakter di bawah kursor, dan di Visual mode menghapus teks yang dipilih.

Dalam konfigurasi default-nya, Vim menampilkan mode saat ini di kiri bawah. Mode awal/default adalah Normal mode. Umumnya Anda akan lebih sering berada di Normal mode dan Insert mode.

Tekan `<ESC>` (tombol escape) untuk kembali ke Normal mode dari mode mana pun. Dari Normal mode, masuk ke Insert mode dengan `i`, Replace mode dengan `R`, Visual mode dengan `v`, Visual Line mode dengan `V`, Visual Block mode dengan `<C-v>` (Ctrl-V, kadang ditulis `^V`), dan Command-line mode dengan `:`.

Tombol `<ESC>` sangat sering dipakai di Vim: pertimbangkan untuk memetakan Caps Lock ke Escape ([petunjuk macOS](https://vim.fandom.com/wiki/Map_caps_lock_to_escape_in_macOS)) atau membuat [pemetaan alternatif](https://vim.fandom.com/wiki/Avoid_the_escape_key#Mappings) untuk `<ESC>` dengan urutan tombol yang sederhana.

## Dasar-dasar: menyisipkan teks

Dari Normal mode, tekan `i` untuk masuk ke Insert mode. Sekarang Vim berperilaku seperti text editor lain sampai Anda menekan `<ESC>` untuk kembali ke Normal mode. Ini, ditambah dasar-dasar tadi, sudah cukup untuk mulai mengedit berkas dengan Vim (meskipun tidak terlalu efisien jika Anda selalu mengedit dari Insert mode).

## Antarmuka Vim adalah sebuah bahasa pemrograman

Antarmuka Vim adalah bahasa pemrograman. Penekanan tombol (dengan nama yang mudah diingat) adalah perintah, dan perintah-perintah ini bisa _dirangkai_. Ini membuat perpindahan dan pengeditan menjadi efisien, terutama setelah perintahnya menjadi memori otot, sama seperti mengetik menjadi sangat efisien setelah Anda hafal tata letak keyboard.

### Berpindah Posisi

Sebaiknya Anda lebih banyak berada di Normal mode dan memakai perintah pergerakan untuk menelusuri berkas. Pergerakan di Vim juga disebut "noun" (kata benda), karena merujuk ke potongan teks.

- Pergerakan dasar: `hjkl` (kiri, bawah, atas, kanan)
- Kata: `w` (kata berikutnya), `b` (awal kata), `e` (akhir kata)
- Baris: `0` (awal baris), `^` (karakter pertama yang bukan spasi), `$` (akhir baris)
- Layar: `H` (atas layar), `M` (tengah layar), `L` (bawah layar)
- Scroll: `Ctrl-u` (ke atas), `Ctrl-d` (ke bawah)
- Berkas: `gg` (awal berkas), `G` (akhir berkas)
- Nomor baris: `:{number}<CR>` atau `{number}G` (baris {number})
    - `<CR>` berarti carriage return / tombol enter
- Lain-lain: `%` (pasangan yang cocok, misalnya tanda kurung atau kurung kurawal)
- Find: `f{character}`, `t{character}`, `F{character}`, `T{character}`
    - find/to maju/mundur ke {character} di baris saat ini
    - `,` / `;` untuk berpindah antar-kecocokan
- Pencarian: `/{regex}`, `n` / `N` untuk berpindah antar-kecocokan

### Memilih Teks

Mode-mode visual:

- Visual: `v`
- Visual Line: `V`
- Visual Block: `Ctrl-v`

Gunakan tombol pergerakan untuk memilih teks.

### Pengeditan

Semua yang biasa Anda lakukan dengan mouse kini dilakukan dengan keyboard, memakai perintah pengeditan yang dirangkai dengan perintah pergerakan. Di sinilah antarmuka Vim mulai tampak seperti bahasa pemrograman. Perintah pengeditan Vim juga disebut "verb" (kata kerja), karena kata kerja bekerja pada kata benda.

- `i` masuk ke mode Insert
    - tetapi untuk memanipulasi/menghapus teks, sebaiknya gunakan lebih dari sekadar backspace
- `o` / `O` menyisipkan baris di bawah / di atas
- `d{motion}` menghapus {motion}
    - misalnya `dw` menghapus kata, `d$` menghapus sampai akhir baris, `d0` menghapus sampai awal baris
- `c{motion}` mengubah {motion}
    - misalnya `cw` mengubah kata
    - seperti `d{motion}` diikuti `i`
- `x` menghapus karakter (setara dengan `dl`)
- `s` mengganti karakter (setara dengan `cl`)
- Visual mode + manipulasi
    - pilih teks, lalu `d` untuk menghapus atau `c` untuk mengubahnya
- `u` untuk undo, `<C-r>` untuk redo
- `y` untuk menyalin / "yank" (beberapa perintah lain seperti `d` juga menyalin)
- `p` untuk menempel
- Masih banyak lagi yang bisa dipelajari: misalnya, `~` membalik huruf besar/kecil sebuah karakter, dan `J` menggabungkan baris

### Jumlah Pengulangan (Count)

Anda bisa menggabungkan kata benda dan kata kerja dengan sebuah angka, yang membuat suatu aksi dilakukan sebanyak angka itu.

- `3w` maju 3 kata
- `5j` turun 5 baris
- `7dw` menghapus 7 kata

### Modifiers

Anda bisa memakai modifier untuk mengubah makna kata benda. Contohnya `i`, yang berarti "inner" atau "inside" (bagian dalam), dan `a`, yang berarti "around" (termasuk pembatasnya).

- `ci(` mengubah isi di dalam pasangan tanda kurung saat ini
- `ci[` mengubah isi di dalam pasangan kurung siku saat ini
- `da'` menghapus string berkutip tunggal, termasuk tanda kutipnya

## Menggabungkan semuanya

Berikut implementasi [fizz buzz](https://en.wikipedia.org/wiki/Fizz_buzz) yang salah:

```python
def fizz_buzz(limit):
    for i in range(limit):
        if i % 3 == 0:
            print("fizz", end="")
        if i % 5 == 0:
            print("fizz", end="")
        if i % 3 and i % 5:
            print(i, end="")
        print()

def main():
    fizz_buzz(20)
```

Kita memakai urutan perintah berikut untuk memperbaikinya, dimulai dari Normal mode:

- Main tidak pernah dipanggil
    - `G` untuk melompat ke akhir berkas
    - `o` untuk membuka (**o**pen) baris baru di bawah
    - Ketik `if __name__ == "__main__": main()`
        - Jika editor Anda mendukung bahasa Python, sebagian indentasi mungkin dibuat otomatis di Insert mode
    - `<ESC>` untuk kembali ke Normal mode
- Dimulai dari 0, bukan 1
    - `/` diikuti `range` dan `<CR>` untuk mencari "range"
    - `ww` untuk maju dua kata (**w**ord) (bisa juga `2w`, tetapi untuk jumlah kecil orang biasanya mengulang tombolnya daripada memakai fitur count)
    - `i` untuk beralih ke mode **i**nsert, lalu tambahkan `1,`
    - `<ESC>` untuk kembali ke Normal mode
    - `e` untuk melompat ke akhir (**e**nd) kata berikutnya
    - `a` untuk mulai menambahkan (**a**ppend) teks, lalu tambahkan `+ 1`
    - `<ESC>` untuk kembali ke Normal mode
- Menampilkan "fizz" untuk kelipatan 5
    - `:6<CR>` untuk pergi ke baris 6
    - `ci"` untuk mengubah bagian dalam (**c**hange **i**nside) '**"**', ganti menjadi `"buzz"`
    - `<ESC>` untuk kembali ke Normal mode

## Mempelajari Vim

Cara terbaik mempelajari Vim adalah mempelajari dasarnya (yang sudah kita bahas sejauh ini), lalu mengaktifkan Vim mode di semua software Anda dan mulai memakainya dalam praktik. Tahan godaan untuk memakai mouse atau tombol panah; di beberapa editor, Anda bisa menonaktifkan tombol panah untuk memaksa diri membangun kebiasaan yang baik.

### Sumber belajar tambahan

- [Kuliah Vim](/2020/editors/) dari edisi sebelumnya kelas ini --- di sana Vim dibahas lebih mendalam
- `vimtutor` adalah tutorial yang terpasang bersama Vim --- jika Vim sudah terpasang, Anda seharusnya bisa menjalankan `vimtutor` dari shell
- [Vim Adventures](https://vim-adventures.com/) adalah game untuk mempelajari Vim
- [Vim Tips Wiki](https://vim.fandom.com/wiki/Vim_Tips_Wiki)
- [Vim Advent Calendar](https://vimways.org/2019/) berisi berbagai tips Vim
- [VimGolf](https://www.vimgolf.com/) adalah [code golf](https://en.wikipedia.org/wiki/Code_golf) dengan UI Vim sebagai bahasa pemrogramannya
- [Vi/Vim Stack Exchange](https://vi.stackexchange.com/)
- [Vim Screencasts](http://vimcasts.org/)
- [Practical Vim](https://pragprog.com/titles/dnvim2/) (buku)

[Vim]: https://www.vim.org/

<a id="code-intelligence-and-language-servers"></a>
# Code Intelligence dan Language Server

IDE umumnya menawarkan dukungan khusus bahasa, yang memerlukan pemahaman semantik atas kode, lewat ekstensi IDE yang terhubung ke _language server_ yang mengimplementasikan [Language Server Protocol](https://microsoft.github.io/language-server-protocol/). Misalnya, [ekstensi Python untuk VS Code](https://marketplace.visualstudio.com/items?itemName=ms-python.python) mengandalkan [Pylance](https://marketplace.visualstudio.com/items?itemName=ms-python.vscode-pylance), dan [ekstensi Go untuk VS Code](https://marketplace.visualstudio.com/items?itemName=golang.go) mengandalkan [gopls](https://go.dev/gopls/) yang dibuat tim Go sendiri. Dengan memasang ekstensi dan language server untuk bahasa yang Anda pakai, banyak fitur khusus bahasa bisa diaktifkan di IDE, misalnya:

- **Code completion.** Autocomplete dan autosuggest yang lebih baik, misalnya melihat field dan method sebuah objek setelah mengetik `object.`.
- **Dokumentasi inline.** Melihat dokumentasi saat hover dan autosuggest.
- **Jump-to-definition.** Melompat dari tempat pemakaian ke definisinya, misalnya dari reference field `object.field` ke definisi field itu.
- **Find references.** Kebalikan dari yang di atas: menemukan semua tempat yang merujuk ke item tertentu, seperti field atau tipe.
- **Bantuan import.** Menata import, menghapus import yang tidak terpakai, dan menandai import yang kurang.
- **Kualitas kode.** Tool ini bisa dipakai secara terpisah, tetapi fungsinya sering juga disediakan language server. Pemformatan kode mengatur indentasi dan format secara otomatis, sedangkan type checker dan linter menemukan kesalahan saat Anda mengetik. Fungsi-fungsi ini dibahas lebih mendalam di [kuliah tentang kualitas kode](/2026/code-quality/).

## Mengonfigurasi language server

Untuk beberapa bahasa, Anda cukup memasang ekstensi dan language server, dan semuanya siap. Untuk bahasa lain, supaya manfaat language server maksimal, Anda perlu memberi tahu IDE tentang environment Anda. Misalnya, dengan mengarahkan VS Code ke [environment Python](https://code.visualstudio.com/docs/python/environments) Anda, language server bisa melihat paket yang terpasang. Environment dibahas lebih mendalam di [kuliah tentang packaging dan shipping code](/2026/shipping-code/).

Tergantung bahasanya, mungkin ada beberapa pengaturan language server yang bisa dikonfigurasi. Misalnya, dengan dukungan Python di VS Code, Anda bisa menonaktifkan static type checking untuk proyek yang tidak memakai type annotation opsional Python.

<a id="ai-powered-development"></a>
# Pengembangan Berbasis AI

Sejak [GitHub Copilot][github-copilot] yang memakai [model Codex](https://openai.com/index/openai-codex/) milik OpenAI diperkenalkan pada pertengahan 2021, [LLM](https://en.wikipedia.org/wiki/Large_language_model) telah diadopsi luas dalam software engineering. Saat ini ada tiga bentuk utama yang dipakai: autocomplete, inline chat, dan coding agent.

[github-copilot]: https://github.com/features/copilot/ai-code-editor

## Autocomplete

Autocomplete berbasis AI berbentuk sama dengan autocomplete tradisional di IDE: menyarankan completion di posisi kursor saat Anda mengetik. Kadang fitur ini dipakai secara pasif dan "langsung jalan begitu saja". Selain itu, autocomplete AI umumnya [diarahkan (prompted)](https://en.wikipedia.org/wiki/Prompt_engineering) dengan komentar kode.

Misalnya, mari menulis skrip untuk mengunduh isi catatan kuliah ini dan mengambil semua tautannya. Kita bisa mulai dengan:

```python
import requests

def download_contents(url: str) -> str:
```

Model akan melengkapi isi fungsinya:

```python
    response = requests.get(url)
    return response.text
```

Completion bisa diarahkan lebih jauh dengan komentar. Misalnya, kita mulai menulis fungsi untuk mengambil semua tautan Markdown, tetapi namanya kurang deskriptif:

```python
def extract(contents: str) -> list[str]:
```

Model akan melengkapinya kira-kira seperti ini:

```python
    lines = contents.splitlines()
    return [line for line in lines if line.strip()]
```

Kita bisa mengarahkan completion lewat komentar kode:

```python
def extract(content: str) -> list[str]:
    # extract all Markdown links from the content
```

Kali ini, model memberikan completion yang lebih baik:

```python
    import re
    pattern = r'\[.*?\]\((.*?)\)'
    return re.findall(pattern, content)
```

Di sini terlihat satu kelemahan tool coding AI ini: completion hanya bisa diberikan di posisi kursor. Dalam kasus ini, `import re` sebaiknya diletakkan di tingkat module, bukan di dalam fungsi.

Contoh di atas sengaja memakai nama fungsi yang buruk untuk memperagakan cara mengarahkan code completion dengan komentar. Dalam praktiknya, tulislah kode dengan nama fungsi yang lebih deskriptif, seperti `extract_links`, lengkap dengan docstring (dan berdasarkan itu, model seharusnya menghasilkan completion yang serupa dengan di atas).

Untuk keperluan peragaan, kita bisa melengkapi skripnya:

```python
print(extract(download_contents("https://raw.githubusercontent.com/missing-semester/missing-semester/refs/heads/master/_2026/development-environment.md")))
```

## Inline chat

Inline chat memungkinkan Anda memilih sebuah baris atau blok, lalu langsung meminta model AI mengusulkan perubahan. Dalam mode interaksi ini, model bisa mengubah kode yang sudah ada (berbeda dengan autocomplete, yang hanya melengkapi kode setelah kursor).

Melanjutkan contoh di atas, misalkan kita memutuskan untuk tidak memakai library pihak ketiga `requests`. Kita bisa memilih tiga baris kode yang relevan, memanggil inline chat, dan menulis sesuatu seperti:

```
use built-in libraries instead
```

Model mengusulkan:

```python
from urllib.request import urlopen

def download_contents(url: str) -> str:
    with urlopen(url) as response:
        return response.read().decode('utf-8')
```

## Coding agents

Coding agent dibahas secara mendalam di kuliah [Agentic Coding](/2026/agentic-coding/).

## Software yang disarankan

IDE AI yang populer antara lain [VS Code][vs-code] dengan ekstensi [GitHub Copilot][github-copilot] dan [Cursor](https://cursor.com/). GitHub Copilot saat ini tersedia [gratis untuk mahasiswa](https://github.com/education/students), pengajar, dan maintainer proyek open source populer. Bidang ini berkembang sangat cepat. Banyak produk terkemuka punya fungsi yang kurang lebih setara.

<a id="extensions-and-other-ide-functionality"></a>
# Ekstensi dan Fungsi IDE Lainnya

IDE adalah tool yang ampuh, dan menjadi lebih ampuh lagi dengan _ekstensi_. Kami tidak bisa membahas semua fiturnya dalam satu kuliah, tetapi berikut beberapa ekstensi populer sebagai titik awal. Silakan jelajahi sendiri; ada banyak daftar ekstensi IDE populer di internet, seperti [Vim Awesome](https://vimawesome.com/) untuk plugin Vim dan [ekstensi VS Code yang diurutkan menurut popularitas](https://marketplace.visualstudio.com/search?target=VSCode&category=All%20categories&sortBy=Installs).

- [Development container](https://containers.dev/): didukung oleh IDE populer (misalnya, [didukung oleh VS Code](https://code.visualstudio.com/docs/devcontainers/containers)), dev container memungkinkan Anda menjalankan tool pengembangan di dalam container. Ini berguna untuk portabilitas atau isolasi. [Kuliah tentang packaging dan shipping code](/2026/shipping-code/) membahas container lebih mendalam.
- Pengembangan jarak jauh: mengembangkan software di mesin jarak jauh lewat SSH (misalnya dengan [plugin Remote SSH untuk VS Code](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh)). Ini praktis, misalnya, jika Anda ingin mengembangkan dan menjalankan kode di mesin GPU bertenaga besar di cloud.
- Pengeditan kolaboratif: mengedit berkas yang sama bersama-sama, seperti di Google Docs (misalnya dengan [plugin Live Share untuk VS Code](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare)).

# Latihan

1. Aktifkan Vim mode di semua software Anda yang mendukungnya, seperti editor dan shell, lalu gunakan Vim mode untuk semua pengeditan teks selama sebulan ke depan. Setiap kali sesuatu terasa tidak efisien, atau Anda berpikir "pasti ada cara yang lebih baik", coba cari di Google; kemungkinan besar memang ada.
1. Selesaikan satu tantangan dari [VimGolf](https://www.vimgolf.com/).
1. Konfigurasikan ekstensi IDE dan language server untuk proyek yang sedang Anda kerjakan. Pastikan semua fungsi yang diharapkan, seperti jump-to-definition untuk dependensi library, berjalan semestinya. Jika tidak punya kode untuk latihan ini, Anda bisa memakai proyek open-source dari GitHub (seperti [yang ini](https://github.com/spf13/cobra)).
1. Telusuri sebuah daftar ekstensi IDE dan pasang satu yang menurut Anda berguna.
