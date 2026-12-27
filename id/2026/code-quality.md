---
layout: lecture-id
title: "Code Quality"
description: >
  Pelajari formatting, linting, testing, continuous integration, dan lainnya.
thumbnail: /static/assets/thumbnails/2026/lec9.png
date: 2026-01-23
ready: true
video:
  aspect: 56.25
  id: XBiLUNx84CQ
lang: id
permalink: /id/2026/code-quality/
---

Ada berbagai tool dan teknik yang membantu developer menulis kode berkualitas tinggi. Di kuliah ini, kita akan membahas:

- [Formatting](#formatting)
- [Linting](#linting)
- [Testing](#testing)
- [Pre-commit hooks](#pre-commit-hooks)
- [Continuous integration](#continuous-integration)
- [Command runners](#command-runners)

Sebagai topik bonus, kita juga akan membahas [regular expression](#regular-expressions), topik lintas bidang yang berguna untuk kualitas kode (misalnya menjalankan sebagian test yang cocok dengan suatu pola) maupun bidang lain seperti IDE (misalnya untuk search and replace).

Banyak dari tool ini khusus untuk bahasa tertentu (misalnya linter/formatter [Ruff](https://docs.astral.sh/ruff/) untuk Python). Beberapa tool mendukung banyak bahasa (misalnya code formatter [Prettier](https://prettier.io/)). Namun, konsepnya hampir universal --- code formatter, linter, library testing, dan sebagainya tersedia untuk bahasa pemrograman apa pun.

<a id="formatting"></a>
# Formatting

Auto-formatter kode merapikan sintaks permukaan secara otomatis. Dengan begitu, Anda bisa berfokus pada masalah yang lebih dalam dan menantang, sementara tool ini mengurus detail remeh seperti konsistensi `'` dan `"` untuk string, spasi di sekitar operator biner (`x + y`, bukan `x+y`), pengurutan statement `import`, dan menghindari baris yang terlalu panjang. Salah satu manfaat terbesar code formatter adalah menyeragamkan gaya kode semua developer yang mengerjakan sebuah codebase.

Beberapa tool seperti Prettier [sangat bisa dikonfigurasi](https://prettier.io/docs/configuration); masukkan berkas konfigurasinya ke [version control](/2026/version-control/) proyek Anda. Tool lain, seperti [Black](https://github.com/psf/black) dan [gofmt](https://pkg.go.dev/cmd/gofmt), hanya punya sedikit konfigurasi atau tidak sama sekali, untuk mengurangi [bikeshedding](https://en.wikipedia.org/wiki/Law_of_triviality).

Anda bisa menyiapkan [integrasi IDE](/2026/development-environment/#code-intelligence-and-language-servers) dengan code formatter supaya kode diformat otomatis saat Anda mengetik atau menyimpan berkas. Anda juga bisa menambahkan berkas [EditorConfig](https://editorconfig.org/) ke proyek, yang memberi tahu IDE beberapa pengaturan tingkat proyek seperti ukuran indentasi untuk setiap jenis berkas.

<a id="linting"></a>
# Linting

Linter melakukan analisis statis (menganalisis kode tanpa menjalankannya) untuk menemukan antipattern dan potensi masalah di kode. Tool ini bekerja lebih dalam daripada autoformatter, melampaui sintaks permukaan. Kedalaman analisisnya berbeda-beda.

Linter dilengkapi daftar _rule_, dengan preset yang bisa dikonfigurasi di tingkat proyek. Beberapa rule linter menghasilkan false positive, jadi Anda bisa menonaktifkannya per berkas atau per baris.

Linter yang baik punya bantuan bawaan atau dokumentasi yang menjelaskan setiap rule --- apa yang dicarinya, mengapa itu buruk, dan apa alternatif yang lebih baik. Sebagai contoh, lihat dokumentasi rule [SIM102](https://docs.astral.sh/ruff/rules/collapsible-if/) di [Ruff](https://docs.astral.sh/ruff/), yang menangkap statement `if` bersarang yang tidak perlu di kode Python.

Beberapa linter tidak hanya menandai masalah, tetapi juga bisa memperbaiki masalah tertentu secara otomatis.

Selain linter khusus bahasa, tool lain yang mungkin berguna adalah [semgrep](https://github.com/semgrep/semgrep), sebuah "semantic grep" yang bekerja di tingkat AST (bukan tingkat karakter seperti grep) dan mendukung banyak bahasa. Dengan semgrep, Anda bisa menulis rule linter sendiri dengan mudah. Misalnya, jika ingin mencegah `subprocess.Popen(..., shell=True)` yang berbahaya di Python, Anda bisa mencari pola kode itu dengan:

```bash
semgrep -l python -e "subprocess.Popen(..., shell=True, ...)"
```

<a id="testing"></a>
# Testing

Software testing adalah teknik standar untuk meningkatkan keyakinan bahwa kode Anda benar. Anda menulis kode, lalu menulis kode lain yang menjalankan kode tadi dan memunculkan error jika hasilnya tidak sesuai harapan.

Anda bisa menulis test untuk potongan kode dengan tingkat kerincian berbeda: _unit test_ untuk fungsi individual, _integration test_ untuk interaksi antar-module atau layanan, dan _functional test_ untuk skenario end-to-end. Anda bisa menerapkan _test-driven development_, yaitu menulis test sebelum menulis kode implementasi apa pun. Saat menemukan bug di kode, Anda bisa menulis _regression test_ supaya ketahuan jika fungsinya rusak lagi di masa depan. Anda bisa menulis _property-based test_, yang dipelopori oleh [QuickCheck](https://hackage.haskell.org/package/QuickCheck) di Haskell dan diimplementasikan di banyak library seperti [Hypothesis](https://hypothesis.readthedocs.io/) untuk Python. Pendekatan mana yang tepat bergantung pada proyek Anda; kemungkinan besar Anda akan memakai kombinasinya.

Jika program Anda punya dependensi eksternal seperti database atau web API, mungkin ada baiknya me-_mock_ dependensi itu dalam test, daripada membuat kode berinteraksi dengan dependensi pihak ketiga saat pengujian.

## Code coverage

Code coverage adalah metrik untuk mengukur seberapa baik test Anda. Code coverage melihat baris kode mana yang dieksekusi saat test berjalan, sehingga Anda bisa memastikan semua jalur kode tercakup. Tool code coverage bisa menunjukkan cakupan baris demi baris untuk memandu Anda menulis test. Layanan seperti [Codecov](https://app.codecov.io) menyediakan antarmuka web untuk melacak dan melihat code coverage sepanjang riwayat proyek.

Seperti metrik apa pun, code coverage tidak sempurna; jangan terlalu terpaku pada coverage, fokuslah menulis test yang berkualitas tinggi.

<a id="pre-commit-hooks"></a>
# Pre-commit hooks

[Hook](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) pre-commit Git, yang dipermudah oleh framework [pre-commit](https://pre-commit.com/), otomatis menjalankan kode yang ditentukan pengguna sebelum setiap Git commit. Proyek umumnya memakai hook pre-commit untuk menjalankan formatter dan linter, dan kadang test, secara otomatis sebelum setiap commit, untuk memastikan kode yang di-commit sesuai dengan gaya kode proyek dan bebas dari masalah tertentu.

<a id="continuous-integration"></a>
# Continuous integration

Layanan continuous integration (CI) seperti [GitHub Actions](https://github.com/features/actions) bisa menjalankan skrip setiap kali Anda melakukan push (atau pada setiap pull request, atau menurut jadwal). Developer umumnya memakai CI untuk menjalankan tool kualitas kode, termasuk formatter, linter, dan test. Untuk bahasa terkompilasi, Anda bisa memastikan kodenya bisa dikompilasi; untuk bahasa bertipe statis, Anda bisa memastikan kodenya lulus type checking. Menjalankan CI pada setiap push commit baru bisa menangkap error yang masuk ke versi utama kode; menjalankannya pada pull request bisa menangkap masalah pada kiriman kontributor; menjalankannya menurut jadwal bisa menangkap masalah pada dependensi eksternal (misalnya, developer tidak sengaja merilis breaking change sebagai versi yang [kompatibel menurut semver](/2026/shipping-code/#releases--versioning)).

Karena skrip CI berjalan terpisah dari mesin developer, job yang berjalan lama mudah dijalankan di sana. Ini bisa dimanfaatkan, misalnya, untuk menjalankan _matrix_ test di berbagai sistem operasi dan versi bahasa pemrograman guna memastikan software berjalan dengan baik di semuanya.

Umumnya, skrip yang berjalan di CI tidak langsung mengubah kode Anda: tool dijalankan dalam mode "check-only", bukan "fix". Jadi, misalnya, auto-formatter akan memunculkan error ketika kode tidak sesuai format.

Repository sering mencantumkan [status badge](https://docs.github.com/en/actions/how-tos/monitor-workflows/add-a-status-badge) di README, yang menunjukkan status CI dan informasi lain seperti code coverage. Misalnya, di bawah ini status build Missing Semester saat ini.

[![Build Status](https://github.com/missing-semester/missing-semester/actions/workflows/build.yml/badge.svg)](https://github.com/missing-semester/missing-semester/actions/workflows/build.yml) [![Links Status](https://github.com/missing-semester/missing-semester/actions/workflows/links.yml/badge.svg)](https://github.com/missing-semester/missing-semester/actions/workflows/links.yml)

> [Pemeriksa tautan](https://github.com/missing-semester/missing-semester/blob/master/.github/workflows/links.yml) kami, yang memakai GitHub Action [proof-html](https://github.com/anishathalye/proof-html), sering gagal, biasanya karena masalah di situs web pihak ketiga. Meski begitu, pemeriksa ini sudah membantu kami menemukan dan memperbaiki banyak tautan rusak (kadang karena salah ketik, sering kali karena situs web memindahkan konten tanpa menambahkan redirect atau situsnya hilang).

Cara yang baik untuk mempelajari seluk-beluk layanan CI, formatter, linter, dan library testing adalah lewat contoh. Temukan proyek open-source berkualitas tinggi di GitHub---makin mirip dengan proyek Anda dalam hal bahasa pemrograman, bidang, ukuran, cakupan, dan sebagainya, makin baik---lalu pelajari `pyproject.toml`, `.github/workflows/`, `DEVELOPMENT.md`, dan berkas relevan lainnya.

## Continuous deployment

Continuous deployment memanfaatkan infrastruktur CI untuk benar-benar _men-deploy_ perubahan. Misalnya, repository Missing Semester memakai continuous deployment ke GitHub Pages, sehingga setiap kali kami melakukan `git push` catatan kuliah yang diperbarui, situsnya otomatis di-build dan di-deploy. Anda bisa mem-build jenis [artifact](/2026/shipping-code/) lain di CI, seperti binary untuk aplikasi atau Docker image untuk layanan.

<a id="command-runners"></a>
# Command runners

Command runner seperti [just](https://github.com/casey/just) menyederhanakan cara menjalankan perintah dalam konteks sebuah proyek. Saat membangun infrastruktur kualitas kode, Anda tentu tidak ingin developer harus menghafal perintah seperti `uv run ruff check --fix`. Dengan command runner, perintah itu bisa menjadi `just lint`, dan Anda bisa punya perintah serupa seperti `just format`, `just typecheck`, dan sebagainya untuk semua tool yang mungkin ingin dijalankan developer di proyek Anda.

Beberapa project manager atau package manager khusus bahasa sudah mendukung fungsi seperti ini, jadi Anda tidak memerlukan tool yang tidak terikat bahasa seperti `just`. Misalnya, fungsi ini didukung oleh bagian `scripts` di `package.json` untuk [npm](https://nodejs.org/en/learn/getting-started/an-introduction-to-the-npm-package-manager) (Node.js) dan bagian `tool.hatch.envs.*.scripts` di `pyproject.toml` untuk [Hatch](https://hatch.pypa.io/) (Python).

<a id="regular-expressions"></a>
# Regular expressions

_Regular expression_, umumnya disingkat "regex", adalah bahasa untuk merepresentasikan himpunan string. Pola regex umum dipakai untuk pencocokan pola di berbagai konteks, seperti tool command-line dan IDE. Misalnya, [ag](https://github.com/ggreer/the_silver_searcher) mendukung pola regex untuk pencarian di seluruh codebase (contohnya, `ag "import .* as .*"` menemukan semua import yang diganti namanya di Python), dan [go test](https://pkg.go.dev/cmd/go#hdr-Test_packages) mendukung opsi `-run [regexp]` untuk memilih sebagian test. Selain itu, bahasa pemrograman punya dukungan bawaan atau library pihak ketiga untuk pencocokan regular expression, sehingga Anda bisa memakai regex untuk pencocokan pola, validasi, dan parsing.

Untuk membangun intuisi, berikut beberapa contoh pola regex. Di kuliah ini, kita memakai [sintaks regex Python](https://docs.python.org/3/library/re.html). Ada banyak ragam regex dengan sedikit perbedaan di antaranya, terutama pada fungsi yang lebih canggih. Anda bisa memakai penguji regex daring seperti [regex101](https://regex101.com/) untuk mengembangkan dan men-debug regular expression.

- `abc` --- cocok dengan "abc" secara literal.
- `missing|semester` --- cocok dengan string "missing" atau string "semester".
- `\d{4}-\d{2}-\d{2}` --- cocok dengan tanggal dalam format YYYY-MM-DD, seperti "2026-01-14". Pola ini hanya memastikan string terdiri dari empat digit, tanda hubung, dua digit, tanda hubung, dan dua digit, tanpa memvalidasi tanggalnya, jadi "2026-01-99" juga cocok.
- `.+@.+` --- cocok dengan alamat email, yaitu string yang memuat teks, lalu "@", lalu teks lagi. Validasinya sangat dasar dan cocok juga dengan string seperti "nonsense@@@email". Regex yang cocok dengan alamat email tanpa false positive atau false negative [memang ada](https://pdw.ex-parrot.com/Mail-RFC822-Address.html), tetapi tidak praktis.

## Sintaks regex

Panduan lengkap sintaks regex ada di [dokumentasi ini](https://docs.python.org/3/library/re.html#regular-expression-syntax) (atau di banyak sumber lain di internet). Berikut beberapa unsur dasarnya:

- `abc` cocok dengan string literal itu, jika karakternya tidak punya makna khusus (dalam contoh ini, "abc")
- `.` cocok dengan satu karakter apa pun
- `[abc]` cocok dengan satu karakter yang ada di dalam kurung siku (dalam contoh ini, "a", "b", atau "c")
- `[^abc]` cocok dengan satu karakter selain yang ada di dalam kurung siku (misalnya "d")
- `[a-f]` cocok dengan satu karakter dalam rentang yang ditunjukkan di kurung siku (misalnya "c", tetapi bukan "q")
- `a|b` cocok dengan salah satu pola (misalnya "a" atau "b")
- `\d` cocok dengan karakter digit apa pun (misalnya "3")
- `\w` cocok dengan karakter kata apa pun (misalnya "x")
- `\b` cocok dengan _batas_ kata apa pun (misalnya, dalam string "missing semester", cocok tepat sebelum "m", tepat setelah "g", tepat sebelum "s", dan tepat setelah "r")
- `(...)` cocok dengan grup dari sebuah pola
- `...?` cocok dengan nol atau satu kemunculan pola, misalnya `words?` cocok dengan "word" atau "words"
- `...*` cocok dengan berapa pun kemunculan pola, misalnya `.*` cocok dengan berapa pun karakter apa pun
- `...+` cocok dengan satu atau lebih kemunculan pola, misalnya `\d+` cocok dengan satu digit atau lebih
- `...{N}` cocok dengan tepat N kemunculan pola, misalnya `\d{4}` untuk 4 digit
- `\.` cocok dengan "." secara literal
- `\\` cocok dengan "\\" secara literal
- `^` cocok dengan awal baris
- `$` cocok dengan akhir baris

## Capture group dan reference

Jika memakai grup regex `(...)`, Anda bisa merujuk ke bagian tertentu dari hasil pencocokan untuk ekstraksi atau search-and-replace. Misalnya, untuk mengambil bulannya saja dari tanggal bergaya YYYY-MM-DD, Anda bisa memakai kode Python berikut:

```python
>>> import re
>>> re.match(r"\d{4}-(\d{2})-\d{2}", "2026-01-14").group(1)
'01'
```

Di text editor, Anda bisa merujuk capture group dalam pola pengganti. Sintaksnya mungkin berbeda antar-IDE. Misalnya, di VS Code Anda bisa memakai variabel seperti `$1`, `$2`, dan seterusnya, sedangkan di Vim Anda bisa memakai `\1`, `\2`, dan seterusnya untuk merujuk grup.

## Keterbatasan

[Regular language](https://en.wikipedia.org/wiki/Regular_language) punya kemampuan besar, tetapi terbatas; ada kelas string yang tidak bisa dinyatakan dengan regex standar (misalnya, [tidak mungkin](https://en.wikipedia.org/wiki/Pumping_lemma_for_regular_languages) menulis regular expression yang cocok dengan himpunan string {a^n b^n \| n &ge; 0}, yaitu string berisi sejumlah "a" diikuti "b" dengan jumlah yang sama; contoh yang lebih praktis, bahasa seperti HTML bukan regular language). Dalam praktiknya, mesin regex modern mendukung fitur seperti lookahead dan backreference yang memperluas dukungan melampaui regular language dan sangat berguna, tetapi perlu diketahui bahwa daya ungkapnya tetap terbatas. Untuk bahasa yang lebih rumit, Anda mungkin memerlukan jenis parser yang lebih mampu (salah satu contohnya [pyparsing](https://github.com/pyparsing/pyparsing), sebuah parser [PEG](https://en.wikipedia.org/wiki/Parsing_expression_grammar)).

## Mempelajari regex

Kami menyarankan mempelajari dasarnya (yang sudah kita bahas di kuliah ini), lalu melihat referensi regex saat diperlukan, daripada menghafal seluruh bahasanya.

Tool AI percakapan bisa efektif membantu Anda membuat pola regex. Misalnya, coba beri LLM favorit Anda prompt berikut:

```
Write a Python-style regex pattern that matches the requested path from log lines from Nginx. Here is an example log line:

169.254.1.1 - - [09/Jan/2026:21:28:51 +0000] "GET /feed.xml HTTP/2.0" 200 2995 "-" "python-requests/2.32.3"
```

# Latihan

1. Konfigurasikan formatter, linter, dan hook pre-commit untuk proyek yang sedang Anda kerjakan. Jika error-nya banyak: autoformatting seharusnya membereskan error format. Untuk error linter, coba gunakan [AI agent](/2026/agentic-coding/) untuk memperbaiki semuanya. Pastikan AI agent bisa menjalankan linter dan melihat hasilnya, sehingga bisa mengulang sampai semua masalah beres. Periksa hasilnya dengan saksama untuk memastikan AI tidak merusak kode Anda!
1. Pelajari library testing untuk bahasa yang Anda kuasai dan tulis unit test untuk proyek yang sedang Anda kerjakan. Jalankan tool code coverage, buat laporan coverage berformat HTML, dan amati hasilnya. Bisakah Anda menemukan baris yang tercakup? Code coverage Anda kemungkinan sangat rendah. Coba tulis beberapa test secara manual untuk meningkatkannya. Coba juga gunakan [AI agent](/2026/agentic-coding/) untuk meningkatkan coverage; pastikan coding agent bisa menjalankan test dengan coverage dan membuat laporan coverage baris demi baris, supaya tahu harus fokus di mana. Apakah test buatan AI benar-benar bagus?
1. Siapkan continuous integration yang berjalan pada setiap push untuk proyek yang sedang Anda kerjakan. Buat CI menjalankan formatting, linting, dan test. Rusak kode Anda dengan sengaja (misalnya dengan pelanggaran linter), lalu pastikan CI menangkapnya.
1. Coba tulis [pola regex](#regular-expressions) dan gunakan [tool command-line](/2026/course-shell/) `grep` untuk menemukan kemunculan `subprocess.Popen(..., shell=True)` di kode Anda. Sekarang, coba "patahkan" pola regex itu. Apakah [semgrep](#linting) masih berhasil mencocokkan kode berbahaya yang lolos dari grep Anda?
1. Latih search-and-replace dengan regex di IDE atau text editor dengan mengganti [penanda butir daftar Markdown](https://spec.commonmark.org/0.31.2/#bullet-list-marker) `-` menjadi penanda `*` di [catatan kuliah ini](https://raw.githubusercontent.com/missing-semester/missing-semester/refs/heads/master/_2026/code-quality.md). Perhatikan bahwa mengganti semua karakter "-" di berkas itu akan keliru, karena karakter itu banyak dipakai bukan sebagai penanda butir.
1. Tulis regex untuk mengambil nama dari struktur JSON berbentuk `{"name": "Alyssa P. Hacker", "college": "MIT"}` (dalam contoh ini, `Alyssa P. Hacker`). Petunjuk: pada percobaan pertama, regex Anda mungkin malah mengambil `Alyssa P. Hacker", "college": "MIT`; baca tentang greedy quantifier di [dokumentasi regex Python](https://docs.python.org/3/library/re.html) untuk mengetahui cara memperbaikinya.
    1. Buat pola regex itu tetap berfungsi meskipun namanya memuat karakter `"` (tanda kutip ganda bisa di-escape di JSON dengan `\"`).
    1. Dalam praktiknya, kami **tidak** menyarankan regular expression untuk masalah parsing yang rumit. Cari tahu cara memakai parser JSON di bahasa pemrograman Anda untuk tugas ini. Tulis program command-line yang menerima struktur JSON seperti di atas dari stdin dan menampilkan namanya ke stdout. Beberapa baris kode saja seharusnya cukup. Di Python, Anda bisa melakukannya dengan mudah dalam satu baris kode selain `import json`.
