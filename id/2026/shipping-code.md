---
layout: lecture-id
title: "Packaging dan Shipping Code"
description: >
  Pelajari packaging proyek, environment, versioning, serta cara men-deploy library, aplikasi, dan layanan.
thumbnail: /static/assets/thumbnails/2026/lec6.png
date: 2026-01-20
ready: true
video:
  aspect: 56.25
  id: KBMiB-8P4Ns
lang: id
permalink: /id/2026/shipping-code/
---

Membuat kode berjalan sesuai harapan itu sulit; membuat kode yang sama berjalan di mesin lain sering kali lebih sulit lagi.

Shipping code berarti mengambil kode yang Anda tulis dan mengubahnya ke bentuk siap pakai yang bisa dijalankan orang lain tanpa pengaturan komputer yang persis sama. Bentuknya beragam dan bergantung pada pilihan bahasa pemrograman, library sistem, sistem operasi, dan banyak faktor lain. Yang Anda bangun juga berpengaruh: library software, tool command-line, dan layanan web punya kebutuhan dan langkah deployment yang berbeda. Meski begitu, ada pola yang sama di semua skenario ini: kita perlu menentukan apa yang akan diserahkan --- disebut juga _artifact_ --- dan asumsi apa yang dibuatnya tentang lingkungan di sekitarnya.

Di kuliah ini, kita akan membahas:

- [Dependencies & Environments](#dependencies--environments)
- [Artifacts & Packaging](#artifacts--packaging)
- [Releases & Versioning](#releases--versioning)
- [Reproducibility](#reproducibility)
- [VMs & Containers](#vms--containers)
- [Configuration](#configuration)
- [Services & Orchestration](#services--orchestration)
- [Publishing](#publishing)

Kami akan menjelaskan konsep-konsep ini lewat contoh dari ekosistem Python, karena contoh konkret membantu pemahaman. Meskipun ekosistem bahasa pemrograman lain memakai tool yang berbeda, konsepnya sebagian besar sama.

<a id="dependencies--environments"></a>
# Dependensi dan Environment

Dalam pengembangan software modern, lapisan abstraksi ada di mana-mana. Wajar jika program menyerahkan sebagian logikanya ke library atau layanan lain. Namun, ini menimbulkan hubungan _dependensi_ antara program Anda dan library yang diperlukannya untuk berfungsi. Misalnya, untuk mengambil isi sebuah situs web di Python, kita sering menulis:

```python
import requests

response = requests.get("https://missing.csail.mit.edu")
```

Namun, library `requests` tidak disertakan bersama runtime Python. Jadi, jika kita menjalankan kode ini tanpa memasang `requests`, Python akan memunculkan error:

```console
$ python fetch.py
Traceback (most recent call last):
  File "fetch.py", line 1, in <module>
    import requests
ModuleNotFoundError: No module named 'requests'
```

Supaya library ini tersedia, kita perlu menjalankan `pip install requests` terlebih dahulu untuk memasangnya. `pip` adalah tool command-line yang disediakan bahasa pemrograman Python untuk memasang paket. Menjalankan `pip install requests` memicu rangkaian tindakan berikut:

1. Mencari requests di Python Package Index ([PyPI](https://pypi.org/))
1. Mencari artifact yang sesuai dengan platform yang sedang dipakai
1. Me-resolve dependensi --- library `requests` sendiri bergantung pada paket lain, jadi installer harus menemukan versi yang kompatibel untuk semua dependensi transitif dan memasangnya terlebih dahulu
1. Mengunduh artifact, lalu membongkarnya dan menyalin berkas-berkasnya ke tempat yang tepat di filesystem kita

```console
$ pip install requests
Collecting requests
  Downloading requests-2.32.3-py3-none-any.whl (64 kB)
Collecting charset-normalizer<4,>=2
  Downloading charset_normalizer-3.4.0-cp311-cp311-manylinux_x86_64.whl (142 kB)
Collecting idna<4,>=2.5
  Downloading idna-3.10-py3-none-any.whl (70 kB)
Collecting urllib3<3,>=1.21.1
  Downloading urllib3-2.2.3-py3-none-any.whl (126 kB)
Collecting certifi>=2017.4.17
  Downloading certifi-2024.8.30-py3-none-any.whl (167 kB)
Installing collected packages: urllib3, idna, charset-normalizer, certifi, requests
Successfully installed certifi-2024.8.30 charset-normalizer-3.4.0 idna-3.10 requests-2.32.3 urllib3-2.2.3
```

Di sini terlihat bahwa `requests` punya dependensinya sendiri, seperti `certifi` atau `charset-normalizer`, dan semuanya harus dipasang sebelum `requests` bisa dipasang. Setelah terpasang, runtime Python bisa menemukan library ini saat meng-import-nya.

```console
$ python -c 'import requests; print(requests.__path__)'
['/usr/local/lib/python3.11/dist-packages/requests']

$ pip list | grep requests
requests        2.32.3
```

Setiap bahasa pemrograman punya tool, konvensi, dan praktik yang berbeda untuk memasang dan memublikasikan library. Di beberapa bahasa seperti Rust, toolchain-nya terpadu --- `cargo` menangani build, pengujian, pengelolaan dependensi, dan publikasi. Di bahasa lain seperti Python, penyatuan terjadi di tingkat spesifikasi --- alih-alih satu tool, ada spesifikasi standar yang menentukan cara kerja packaging, sehingga beberapa tool bisa bersaing untuk setiap tugas (`pip` vs [`uv`](https://docs.astral.sh/uv/), `setuptools` vs [`hatch`](https://hatch.pypa.io/) vs [`poetry`](https://python-poetry.org/)). Di beberapa ekosistem seperti LaTeX, distribusi seperti TeX Live atau MacTeX sudah dilengkapi ribuan paket yang terpasang.

Menambahkan dependensi juga membuka peluang konflik dependensi. Konflik terjadi ketika program memerlukan versi yang tidak kompatibel dari dependensi yang sama. Misalnya, jika `tensorflow==2.3.0` memerlukan `numpy>=1.16.0,<1.19.0` dan `pandas==1.2.0` memerlukan `numpy>=1.16.5`, versi apa pun yang memenuhi `numpy>=1.16.5,<1.19.0` akan valid. Namun, jika paket lain di proyek Anda memerlukan `numpy>=1.19`, terjadilah konflik: tidak ada versi valid yang memenuhi semua batasan.

Situasi ini --- ketika beberapa paket memerlukan versi dependensi bersama yang saling tidak kompatibel --- umum disebut _dependency hell_. Salah satu cara mengatasi konflik adalah mengisolasi dependensi setiap program ke _environment_ tersendiri. Di Python, kita membuat virtual environment dengan menjalankan:

```console
$ which python
/usr/bin/python
$ pwd
/home/missingsemester
$ python -m venv venv
$ source venv/bin/activate
$ which python
/home/missingsemester/venv/bin/python
$ which pip
/home/missingsemester/venv/bin/pip
$ python -c 'import requests; print(requests.__path__)'
['/home/missingsemester/venv/lib/python3.11/site-packages/requests']

$ pip list
Package Version
------- -------
pip     24.0
```

Environment bisa Anda bayangkan sebagai satu versi runtime bahasa yang berdiri sendiri, lengkap dengan kumpulan paketnya sendiri. Virtual environment atau venv ini mengisolasi dependensi yang terpasang dari instalasi Python global. Praktik yang baik adalah punya satu virtual environment untuk setiap proyek, berisi dependensi yang diperlukannya.

> Meskipun banyak sistem operasi modern menyertakan runtime bahasa pemrograman seperti Python, mengubah instalasi bawaan ini tidak bijak karena OS mungkin bergantung padanya untuk fungsinya sendiri. Sebaiknya gunakan environment terpisah.

Di beberapa bahasa, protokol pemasangan tidak ditentukan oleh sebuah tool, tetapi oleh spesifikasi. Di Python, [PEP 517](https://peps.python.org/pep-0517/) menentukan antarmuka build system dan [PEP 621](https://peps.python.org/pep-0621/) menetapkan cara metadata proyek disimpan di `pyproject.toml`. Ini memungkinkan developer menyempurnakan `pip` dan menghasilkan tool yang lebih optimal seperti `uv`. Untuk memasang `uv`, cukup jalankan `pip install uv`.

`uv` memakai antarmuka yang sama dengan `pip`, tetapi jauh lebih cepat:

```console
$ uv pip install requests
Resolved 5 packages in 12ms
Prepared 5 packages in 0.45ms
Installed 5 packages in 8ms
 + certifi==2024.8.30
 + charset-normalizer==3.4.0
 + idna==3.10
 + requests==2.32.3
 + urllib3==2.2.3
```

> Kami sangat menyarankan `uv pip` daripada `pip` kapan pun memungkinkan, karena waktu pemasangannya jauh lebih singkat.

Selain mengisolasi dependensi, environment juga memungkinkan Anda punya beberapa versi runtime bahasa pemrograman.

```console
$ uv venv --python 3.12 venv312
Using CPython 3.12.7
Creating virtual environment at: venv312

$ source venv312/bin/activate && python --version
Python 3.12.7

$ uv venv --python 3.11 venv311
Using CPython 3.11.10
Creating virtual environment at: venv311

$ source venv311/bin/activate && python --version
Python 3.11.10
```

Ini membantu ketika Anda perlu menguji kode di beberapa versi Python atau ketika sebuah proyek memerlukan versi tertentu.

> Di beberapa bahasa pemrograman, setiap proyek otomatis mendapat environment sendiri untuk dependensinya tanpa perlu dibuat manual, tetapi prinsipnya sama. Sebagian besar bahasa saat ini juga punya mekanisme untuk mengelola beberapa versi bahasa di satu sistem, lalu menentukan versi mana yang dipakai untuk masing-masing proyek.

<a id="artifacts--packaging"></a>
# Artifact dan Packaging

Dalam pengembangan software, kita membedakan kode sumber dan artifact. Developer menulis dan membaca kode sumber, sedangkan artifact adalah output siap distribusi yang dikemas dari kode sumber itu --- siap dipasang atau di-deploy. Artifact bisa sesederhana satu berkas kode yang kita jalankan, atau serumit sebuah mesin virtual utuh yang memuat semua perlengkapan suatu aplikasi. Perhatikan contoh berikut, dengan berkas Python `greet.py` di direktori saat ini:

```console
$ cat greet.py
def greet(name):
    print(f"Hello, {name}!")

$ python -c "from greet import greet; greet('World')"
Hello, World!

$ cd /tmp
$ python -c "from greet import greet; greet('World')"
ModuleNotFoundError: No module named 'greet'
```

Import gagal begitu kita berpindah ke direktori lain, karena Python hanya mencari module di lokasi tertentu (direktori saat ini, paket yang terpasang, dan path di `PYTHONPATH`). Packaging menyelesaikan masalah ini dengan memasang kode ke lokasi yang sudah dikenal.

Di Python, mengemas library berarti menghasilkan artifact yang bisa dipakai installer paket seperti `pip` atau `uv` untuk memasang berkas yang relevan. Artifact Python disebut _wheel_ dan memuat semua informasi yang diperlukan untuk memasang paket: berkas kode, metadata paket (nama, versi, dependensi), dan petunjuk tempat meletakkan berkas di environment. Untuk membuat artifact, kita perlu menulis berkas proyek (sering disebut juga manifest) yang merinci spesifikasi proyek, dependensi yang diperlukan, versi paket, dan informasi lain. Di Python, kita memakai `pyproject.toml` untuk keperluan ini.

> `pyproject.toml` adalah cara modern yang disarankan. Metode packaging lama seperti `requirements.txt` atau `setup.py` masih didukung, tetapi sebaiknya pilih `pyproject.toml` kapan pun memungkinkan.

Berikut `pyproject.toml` minimal untuk library yang juga menyediakan tool command-line:

```toml
[project]
name = "greeting"
version = "0.1.0"
description = "A simple greeting library"
dependencies = ["typer>=0.9"]

[project.scripts]
greet = "greeting:cli"

[build-system]
requires = ["setuptools>=61.0"]
build-backend = "setuptools.build_meta"
```

Library `typer` adalah paket Python populer untuk membuat antarmuka command-line dengan boilerplate minimal.

Berikut `greeting.py` yang bersesuaian:

```python
import typer


def greet(name: str) -> None:
    print(f"Hello, {name}!")


def cli() -> None:
    typer.run(greet)


if __name__ == "__main__":
    cli()
```

Dengan berkas ini, kita sekarang bisa mem-build wheel:

```console
$ uv build
Building source distribution...
Building wheel from source distribution...
Successfully built dist/greeting-0.1.0.tar.gz
Successfully built dist/greeting-0.1.0-py3-none-any.whl

$ ls dist/
greeting-0.1.0-py3-none-any.whl
greeting-0.1.0.tar.gz
```

Berkas `.whl` adalah wheel (arsip zip dengan struktur tertentu), sedangkan `.tar.gz` adalah source distribution untuk sistem yang perlu mem-build dari kode sumber.

Anda bisa memeriksa isi wheel untuk melihat apa saja yang dikemas:

```console
$ unzip -l dist/greeting-0.1.0-py3-none-any.whl
Archive:  dist/greeting-0.1.0-py3-none-any.whl
  Length      Date    Time    Name
---------  ---------- -----   ----
      150  2024-01-15 10:30   greeting.py
      312  2024-01-15 10:30   greeting-0.1.0.dist-info/METADATA
       92  2024-01-15 10:30   greeting-0.1.0.dist-info/WHEEL
        9  2024-01-15 10:30   greeting-0.1.0.dist-info/top_level.txt
      435  2024-01-15 10:30   greeting-0.1.0.dist-info/RECORD
---------                     -------
      998                     5 files
```

Jika wheel ini kita berikan kepada orang lain, mereka bisa memasangnya dengan menjalankan:

```console
$ uv pip install ./greeting-0.1.0-py3-none-any.whl
$ greet Alice
Hello, Alice!
```

Perintah ini memasang library yang tadi kita build ke environment mereka, termasuk tool cli `greet`.

Pendekatan ini punya keterbatasan. Khususnya, jika library kita bergantung pada library khusus platform, misalnya CUDA untuk akselerasi GPU, artifact kita hanya berfungsi di sistem yang sudah memasang library itu. Kita mungkin perlu mem-build wheel terpisah untuk berbagai platform (Linux, macOS, Windows) dan arsitektur (x86, ARM).


Saat memasang software, ada perbedaan penting antara memasang dari kode sumber dan memasang binary prebuilt. Memasang dari kode sumber berarti mengunduh kode aslinya dan mengompilasinya di mesin Anda --- ini mengharuskan compiler dan build tool terpasang, dan bisa memakan waktu lama untuk proyek besar.

Memasang binary prebuilt berarti mengunduh artifact yang sudah dikompilasi orang lain --- lebih cepat dan sederhana, tetapi binary-nya harus cocok dengan platform dan arsitektur Anda. Misalnya, [halaman rilis ripgrep](https://github.com/BurntSushi/ripgrep/releases) menampilkan binary prebuilt untuk Linux (x86_64, ARM), macOS (Intel, Apple Silicon), dan Windows.


<a id="releases--versioning"></a>
# Release dan Versioning

Kode di-build dalam proses yang berkelanjutan, tetapi dirilis secara diskret. Dalam pengembangan software, ada perbedaan tegas antara environment development dan production. Kode perlu terbukti berfungsi di environment dev sebelum _dikirim (shipped)_ ke prod. Proses rilis melibatkan banyak langkah, termasuk pengujian, pengelolaan dependensi, versioning, konfigurasi, deployment, dan publikasi.


Library software tidak statis; seiring waktu, library berkembang dan mendapat perbaikan serta fitur baru. Kita melacak perkembangan ini dengan penanda versi diskret yang menunjukkan keadaan library pada waktu tertentu. Perubahan perilaku library bisa berupa patch yang memperbaiki fungsi nonkritis, fitur baru yang memperluas fungsinya, hingga perubahan yang merusak kompatibilitas mundur. Changelog mendokumentasikan perubahan yang dibawa suatu versi --- dokumen ini dipakai developer software untuk menyampaikan perubahan dalam rilis baru.

Namun, mengikuti perubahan yang terus terjadi di setiap dependensi tidaklah praktis, apalagi jika dependensi transitif ikut dihitung --- yaitu dependensi dari dependensi kita.

> Anda bisa memvisualisasikan seluruh pohon dependensi proyek dengan `uv tree`, yang menampilkan semua paket dan dependensi transitifnya dalam bentuk pohon.

Untuk menyederhanakan masalah ini, ada konvensi pemberian versi software. Salah satu yang paling umum adalah [Semantic Versioning](https://semver.org/) atau SemVer. Dalam Semantic Versioning, versi punya penanda berbentuk MAJOR.MINOR.PATCH, dan setiap nilainya berupa bilangan bulat. Singkatnya, menaikkan:

- PATCH (misalnya 1.2.3 → 1.2.4) seharusnya hanya memuat perbaikan bug dan sepenuhnya kompatibel mundur
- MINOR (misalnya 1.2.3 → 1.3.0) menambahkan fungsi baru dengan tetap kompatibel mundur
- MAJOR (misalnya 1.2.3 → 2.0.0) menandakan breaking change yang mungkin mengharuskan perubahan kode

> Ini penyederhanaan. Kami menganjurkan Anda membaca spesifikasi SemVer lengkap untuk memahami, misalnya, mengapa beralih dari 0.1.3 ke 0.2.0 bisa menyebabkan breaking change atau apa arti 1.0.0-rc.1.
Packaging Python mendukung penentu versi standar yang didefinisikan oleh [PEP 440](https://peps.python.org/pep-0440/), jadi saat menentukan versi dependensi, kita bisa memakai berbagai batasan:

Di `pyproject.toml`, ada beberapa cara untuk membatasi rentang versi dependensi yang kompatibel:

```toml
[project]
dependencies = [
    "requests==2.32.3",  # Exact version - only this specific version
    "click>=8.0",        # Minimum version - 8.0 or newer
    "numpy>=1.24,<2.0",  # Range - at least 1.24 but less than 2.0
    "pandas~=2.1.0",     # Compatible release - >=2.1.0 and <2.2.0
]
```

Penentu versi ada di banyak package manager (npm, cargo, dan sebagainya) dengan semantik persis yang berbeda-beda. Operator `~=` adalah operator "compatible release" di Python --- `~=2.1.0` berarti "versi apa pun yang kompatibel dengan 2.1.0", yaitu `>=2.1.0` dan `<2.2.0`. Ini kurang lebih setara dengan operator caret (`^`) di npm dan cargo, yang mengikuti pengertian kompatibilitas menurut SemVer.

Tidak semua software memakai semantic versioning. Alternatif yang umum adalah Calendar Versioning (CalVer), dengan versi yang didasarkan pada tanggal rilis, bukan makna semantik. Misalnya, Ubuntu memakai versi seperti `24.04` (April 2024) dan `24.10` (Oktober 2024). CalVer memudahkan kita melihat usia sebuah rilis, tetapi tidak menyampaikan apa pun tentang kompatibilitas. Terakhir, semantic versioning tidak sempurna, dan kadang maintainer tidak sengaja memasukkan breaking change ke rilis minor atau patch.


<a id="reproducibility"></a>
# Reproducibility

Dalam pengembangan software modern, kode yang Anda tulis berada di atas banyak lapisan abstraksi: runtime bahasa pemrograman, library pihak ketiga, sistem operasi, bahkan hardware-nya sendiri. Perbedaan di lapisan mana pun bisa mengubah perilaku kode Anda atau bahkan membuatnya tidak berjalan semestinya. Bahkan perbedaan hardware di baliknya pun memengaruhi kemampuan Anda mengirimkan software.

Melakukan pinning library berarti menentukan versi yang persis, bukan rentang, misalnya `requests==2.32.3` alih-alih `requests>=2.0`.

Salah satu tugas package manager adalah mempertimbangkan semua batasan dari dependensi --- dan dependensi transitif --- lalu menghasilkan daftar versi valid yang memenuhi semuanya. Daftar versi yang spesifik itu kemudian bisa disimpan ke berkas demi reproducibility; berkas ini disebut _lock file_.

```console
$ uv lock
Resolved 12 packages in 45ms

$ cat uv.lock | head -20
version = 1
requires-python = ">=3.11"

[[package]]
name = "certifi"
version = "2024.8.30"
source = { registry = "https://pypi.org/simple" }
sdist = { url = "https://files.pythonhosted.org/...", hash = "sha256:..." }
wheels = [
    { url = "https://files.pythonhosted.org/...", hash = "sha256:..." },
]
...
```

Satu perbedaan penting dalam urusan versi dependensi dan reproducibility adalah perbedaan antara library dan aplikasi/layanan. Library dimaksudkan untuk di-import dan dipakai kode lain yang mungkin punya dependensinya sendiri, sehingga batasan versi yang terlalu ketat bisa menimbulkan konflik dengan dependensi lain milik pengguna. Sebaliknya, aplikasi atau layanan adalah konsumen akhir software dan biasanya mengekspos fungsinya lewat antarmuka pengguna atau API, bukan antarmuka pemrograman. Untuk library, praktik yang baik adalah menentukan rentang versi supaya kompatibilitas dengan ekosistem paket yang lebih luas maksimal. Untuk aplikasi, pinning versi yang persis menjamin reproducibility --- semua orang yang menjalankan aplikasi memakai dependensi yang sama persis.


Untuk proyek yang memerlukan reproducibility maksimum, tool seperti [Nix](https://nixos.org/) dan [Bazel](https://bazel.build/) menyediakan build _hermetic_ --- setiap input, termasuk compiler, library sistem, bahkan environment build-nya sendiri, di-pin dan content-addressed. Ini menjamin output yang identik bit demi bit, kapan pun dan di mana pun build dijalankan.

> Anda bahkan bisa memakai NixOS untuk mengelola seluruh instalasi komputer, sehingga salinan baru dari pengaturan komputer Anda mudah dibuat dan konfigurasi lengkapnya bisa dikelola lewat berkas konfigurasi dalam version control.

Tarik-menarik yang tak pernah selesai dalam pengembangan software: versi baru membawa kerusakan, baik disengaja maupun tidak, sementara versi lama seiring waktu menjadi rentan karena celah keamanan. Kita bisa mengatasinya dengan pipeline continuous integration (dibahas lebih lanjut di kuliah [Code Quality dan CI](/2026/code-quality/)) yang menguji aplikasi terhadap versi software baru, serta otomatisasi yang mendeteksi rilis baru dependensi kita, seperti [Dependabot](https://github.com/dependabot).

Meskipun sudah ada pengujian CI, masalah tetap terjadi saat menaikkan versi software, sering kali karena perbedaan yang tak terhindarkan antara environment dev dan prod. Dalam keadaan itu, langkah terbaik adalah punya rencana _rollback_: kenaikan versi dibatalkan dan versi yang diketahui berfungsi baik di-deploy kembali.

<a id="vms--containers"></a>
# VM dan Container

Ketika Anda mulai mengandalkan dependensi yang lebih kompleks, dependensi kode Anda kemungkinan akan melampaui batas yang bisa ditangani package manager. Salah satu alasan umum adalah perlunya berinteraksi dengan library sistem atau driver hardware tertentu. Misalnya, dalam komputasi ilmiah dan AI, program sering memerlukan library dan driver khusus untuk memanfaatkan GPU. Banyak dependensi tingkat sistem (driver GPU, versi compiler tertentu, shared library seperti OpenSSL) masih harus dipasang di seluruh sistem.

Secara tradisional, masalah dependensi yang lebih luas ini diselesaikan dengan mesin virtual (VM). VM mengabstraksi seluruh komputer dan menyediakan lingkungan yang sepenuhnya terisolasi dengan sistem operasi sendiri. Pendekatan yang lebih modern adalah container, yang mengemas aplikasi beserta dependensi, library, dan filesystem-nya, tetapi berbagi kernel sistem operasi host, bukan memvirtualisasikan seluruh komputer. Container lebih ringan daripada VM karena berbagi kernel, sehingga lebih cepat dimulai dan lebih efisien dijalankan.

Platform container paling populer adalah [Docker](https://www.docker.com/). Docker memperkenalkan cara standar untuk mem-build, mendistribusikan, dan menjalankan container. Di balik layar, Docker memakai containerd sebagai container runtime --- standar industri yang juga dipakai tool lain seperti Kubernetes.

Menjalankan container itu mudah. Misalnya, untuk menjalankan interpreter Python di dalam container, kita memakai `docker run` (Flag `-it` membuat container interaktif dengan terminal. Saat Anda keluar, container berhenti.).

```console
$ docker run -it python:3.12 python
Python 3.12.7 (main, Nov  5 2024, 02:53:25) [GCC 12.2.0] on linux
>>> print("Hello from inside a container!")
Hello from inside a container!
```

Dalam praktiknya, program Anda mungkin bergantung pada seluruh filesystem. Untuk mengatasinya, kita bisa memakai container image yang mengirimkan seluruh filesystem aplikasi sebagai artifact. Container image dibuat secara terprogram. Dengan docker, kita menentukan secara persis dependensi, library sistem, dan konfigurasi image memakai sintaks Dockerfile:

```dockerfile
FROM python:3.12
RUN apt-get update
RUN apt-get install -y gcc
RUN apt-get install -y libpq-dev
RUN pip install numpy
RUN pip install pandas
COPY . /app
WORKDIR /app
RUN pip install .
```

Perbedaan penting: **image** Docker adalah artifact yang sudah dikemas (seperti templat), sedangkan **container** adalah instance image itu yang sedang berjalan. Anda bisa menjalankan beberapa container dari image yang sama. Image di-build berlapis-lapis; setiap instruksi (`FROM`, `RUN`, `COPY`, dan sebagainya) di Dockerfile membuat layer baru. Docker menyimpan layer ini di cache, jadi jika Anda mengubah satu baris di Dockerfile, hanya layer itu dan layer sesudahnya yang perlu di-build ulang.

Dockerfile di atas punya beberapa masalah: memakai image Python penuh, bukan varian slim; menjalankan perintah `RUN` terpisah sehingga membuat layer yang tidak perlu; versinya tidak di-pin; dan cache package manager tidak dibersihkan sehingga berkas yang tidak perlu ikut terkirim. Kesalahan lain yang sering terjadi adalah menjalankan container sebagai root secara tidak aman dan tidak sengaja menanamkan secret di layer.

Berikut versi yang lebih baik

```dockerfile
FROM python:3.12-slim
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv
RUN apt-get update && \
    apt-get install -y --no-install-recommends gcc libpq-dev && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /app
ENV PATH="/app/.venv/bin:$PATH"
COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-dev --no-install-project
COPY . .
RUN uv sync --locked --no-dev
```

Dalam contoh di atas, alih-alih memasang `uv` dari kode sumber, kita menyalin binary prebuilt dari image `ghcr.io/astral-sh/uv:latest`. Ini dikenal sebagai pola _builder_. Dengan pola ini, kita tidak perlu mengirimkan semua tool untuk mengompilasi kode, cukup binary akhir yang diperlukan untuk menjalankan aplikasi (dalam hal ini `uv`).

Docker punya keterbatasan penting yang perlu diketahui. Pertama, container image sering kali khusus untuk platform tertentu --- image yang di-build untuk `linux/amd64` tidak akan berjalan secara native di `linux/arm64` (Mac Apple Silicon) tanpa emulasi, yang lambat. Kedua, container Docker memerlukan kernel Linux, jadi di macOS dan Windows, Docker sebenarnya menjalankan VM Linux ringan di balik layar, yang menambah overhead. Ketiga, isolasi Docker lebih lemah daripada VM --- container berbagi kernel host, yang menjadi masalah keamanan di lingkungan multi-tenant.

> Belakangan ini, makin banyak proyek yang juga memanfaatkan nix untuk mengelola library dan aplikasi "tingkat sistem" sekalipun per proyek lewat [nix flakes](https://serokell.io/blog/practical-nix-flakes).

<a id="configuration"></a>
# Konfigurasi

Software pada dasarnya bisa dikonfigurasi. Di kuliah [lingkungan command-line](/2026/command-line-environment/), kita melihat program menerima opsi lewat flag, environment variable, atau bahkan berkas konfigurasi alias dotfile. Ini juga berlaku untuk aplikasi yang lebih kompleks, dan ada pola yang sudah mapan untuk mengelola konfigurasi dalam skala besar. Konfigurasi software sebaiknya tidak ditanam di kode, tetapi diberikan saat runtime. Dua cara yang umum adalah environment variable dan berkas konfigurasi.

Berikut contoh aplikasi yang dikonfigurasi lewat environment variable:

```python
import os

DATABASE_URL = os.environ.get("DATABASE_URL", "sqlite:///local.db")
DEBUG = os.environ.get("DEBUG", "false").lower() == "true"
API_KEY = os.environ["API_KEY"]  # Required - will raise if not set
```

Aplikasi juga bisa dikonfigurasi lewat berkas konfigurasi (misalnya program Python yang memuat konfigurasi lewat `yaml.load`), `config.yaml`:

```yaml
database:
  url: "postgresql://localhost/myapp"
  pool_size: 5
server:
  host: "0.0.0.0"
  port: 8080
  debug: false
```

Pedoman praktis tentang konfigurasi: codebase yang sama seharusnya bisa di-deploy ke berbagai environment (development, staging, production) hanya dengan mengubah konfigurasi, tidak pernah dengan mengubah kode.

Di antara banyak opsi konfigurasi, sering ada data sensitif seperti API key. Secret perlu ditangani dengan hati-hati supaya tidak terekspos tanpa sengaja, dan tidak boleh dimasukkan ke version control.


<a id="services--orchestration"></a>
# Layanan dan Orkestrasi

Aplikasi modern jarang berdiri sendiri. Aplikasi web pada umumnya mungkin memerlukan database untuk penyimpanan persisten, cache untuk performa, message queue untuk tugas latar belakang, dan berbagai layanan pendukung lain. Alih-alih menggabungkan semuanya menjadi satu aplikasi monolitik, arsitektur modern sering memecah fungsi ke layanan terpisah yang bisa dikembangkan, di-deploy, dan diskalakan secara independen.

Sebagai contoh, jika aplikasi kita mungkin diuntungkan oleh cache, alih-alih membuatnya sendiri, kita bisa memanfaatkan solusi yang sudah teruji seperti [Redis](https://redis.io/) atau [Memcached](https://memcached.org/). Kita bisa menanamkan Redis ke dependensi aplikasi dengan mem-build-nya sebagai bagian dari container, tetapi itu berarti menyelaraskan semua dependensi Redis dan aplikasi kita, yang bisa sulit atau bahkan mustahil. Sebagai gantinya, kita bisa men-deploy setiap aplikasi di container masing-masing. Ini umum disebut arsitektur microservice: setiap komponen berjalan sebagai layanan independen yang berkomunikasi lewat jaringan, biasanya lewat HTTP API.

[Docker Compose](https://docs.docker.com/compose/) adalah tool untuk mendefinisikan dan menjalankan aplikasi yang terdiri dari beberapa container. Alih-alih mengelola container satu per satu, Anda mendeklarasikan semua layanan di satu berkas YAML dan mengorkestrasinya bersama. Sekarang aplikasi lengkap kita mencakup lebih dari satu container:

```yaml
# docker-compose.yml
services:
  web:
    build: .
    ports:
      - "8080:8080"
    environment:
      - REDIS_URL=redis://cache:6379
    depends_on:
      - cache

  cache:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```

Dengan `docker compose up`, kedua layanan dimulai bersama, dan aplikasi web bisa terhubung ke Redis dengan hostname `cache` (DNS internal Docker me-resolve nama layanan secara otomatis). Docker Compose memungkinkan kita mendeklarasikan cara men-deploy satu atau beberapa layanan, lalu menangani orkestrasinya: memulai semuanya bersama, menyiapkan jaringan di antaranya, dan mengelola shared volume untuk persistensi data.

Untuk deployment production, Anda sering ingin layanan docker compose dimulai otomatis saat boot dan di-restart jika gagal. Pendekatan yang umum adalah memakai systemd untuk mengelola deployment docker compose:

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=My Application
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/opt/myapp
ExecStart=/usr/bin/docker compose up -d
ExecStop=/usr/bin/docker compose down

[Install]
WantedBy=multi-user.target
```

Berkas unit systemd ini memastikan aplikasi Anda dimulai saat sistem boot (setelah Docker siap), dan menyediakan kontrol standar seperti `systemctl start myapp`, `systemctl stop myapp`, dan `systemctl status myapp`.

Ketika kebutuhan deployment makin kompleks --- skalabilitas di banyak mesin, toleransi kegagalan saat layanan crash, dan jaminan ketersediaan tinggi --- organisasi beralih ke platform orkestrasi container yang canggih seperti Kubernetes (k8s), yang bisa mengelola ribuan container di sejumlah cluster mesin. Meski begitu, Kubernetes sulit dipelajari dan punya overhead operasional yang besar, sehingga sering kali berlebihan untuk proyek kecil.

Pengaturan multi-container ini sebagian dimungkinkan karena layanan modern berkomunikasi satu sama lain lewat API standar, yaitu HTTP REST API. Misalnya, setiap kali program berinteraksi dengan penyedia LLM seperti OpenAI atau Anthropic, di balik layar program itu mengirim HTTP request ke server mereka dan mem-parse responsnya:

```console
$ curl https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "content-type: application/json" \
    -H "anthropic-version: 2023-06-01" \
    -d '{"model": "claude-sonnet-4-20250514", "max_tokens": 256,
         "messages": [{"role": "user", "content": "Explain containers vs VMs in one sentence."}]}'
```

<a id="publishing"></a>
# Publikasi

Setelah kode Anda terbukti berfungsi, Anda mungkin ingin mendistribusikannya supaya orang lain bisa mengunduh dan memasangnya. Bentuk distribusi beragam dan terkait erat dengan bahasa pemrograman serta environment yang Anda pakai.

Bentuk distribusi paling sederhana adalah mengunggah artifact untuk diunduh dan dipasang secara lokal. Cara ini masih umum dan bisa Anda temukan di tempat seperti [arsip paket Ubuntu](http://archive.ubuntu.com/ubuntu/pool/main/), yang pada dasarnya adalah daftar direktori HTTP berisi berkas `.deb`.

Saat ini, GitHub sudah menjadi platform de facto untuk memublikasikan kode sumber dan artifact. Kode sumbernya sering tersedia untuk umum, sedangkan GitHub Releases memungkinkan maintainer melampirkan binary prebuilt dan artifact lain ke versi yang diberi tag.


Package manager kadang mendukung pemasangan langsung dari GitHub, baik dari kode sumber maupun dari wheel yang sudah di-build:

```console
# Install from source (will clone and build)
$ pip install git+https://github.com/psf/requests.git

# Install from a specific tag/branch
$ pip install git+https://github.com/psf/requests.git@v2.32.3

# Install a wheel directly from a GitHub release
$ pip install https://github.com/user/repo/releases/download/v1.0/package-1.0-py3-none-any.whl
```

Bahkan, beberapa bahasa seperti Go memakai model distribusi terdesentralisasi --- alih-alih repository paket terpusat, module Go didistribusikan langsung dari repository kode sumbernya. Path module seperti `github.com/gorilla/mux` menunjukkan tempat kodenya berada, dan `go get` mengambil langsung dari sana. Namun, sebagian besar package manager seperti `pip`, `cargo`, atau `brew` punya indeks terpusat berisi proyek yang sudah dikemas supaya mudah didistribusikan dan dipasang. Jika kita menjalankan

```console
$ uv pip install requests --verbose --no-cache 2>&1 | grep -F '.whl'
DEBUG Selecting: requests==2.32.5 [compatible] (requests-2.32.5-py3-none-any.whl)
DEBUG No cache entry for: https://files.pythonhosted.org/packages/1e/db/4254e3eabe8020b458f1a747140d32277ec7a271daf1d235b70dc0b4e6e3/requests-2.32.5-py3-none-any.whl.metadata
DEBUG No cache entry for: https://files.pythonhosted.org/packages/1e/db/4254e3eabe8020b458f1a747140d32277ec7a271daf1d235b70dc0b4e6e3/requests-2.32.5-py3-none-any.whl
```

kita melihat dari mana wheel `requests` diambil. Perhatikan `py3-none-any` di nama berkasnya --- artinya wheel ini berfungsi dengan versi Python 3 mana pun, di OS apa pun, di arsitektur apa pun. Untuk paket yang memuat kode terkompilasi, wheel-nya khusus untuk platform tertentu:

```console
$ uv pip install numpy --verbose --no-cache 2>&1 | grep -F '.whl'
DEBUG Selecting: numpy==2.2.1 [compatible] (numpy-2.2.1-cp312-cp312-macosx_14_0_arm64.whl)
```

Di sini, `cp312-cp312-macosx_14_0_arm64` menunjukkan bahwa wheel ini khusus untuk CPython 3.12 di macOS 14+ untuk ARM64 (Apple Silicon). Jika Anda memakai platform lain, `pip` akan mengunduh wheel yang berbeda atau mem-build dari kode sumber.

Sebaliknya, supaya orang bisa menemukan paket buatan kita, kita perlu memublikasikannya ke salah satu registry ini. Di Python, registry utamanya adalah [Python Package Index (PyPI)](https://pypi.org). Seperti pemasangan, ada beberapa cara memublikasikan paket. Perintah `uv publish` menyediakan antarmuka modern untuk mengunggah paket ke PyPI:

```console
$ uv publish --publish-url https://test.pypi.org/legacy/
Publishing greeting-0.1.0.tar.gz
Publishing greeting-0.1.0-py3-none-any.whl
```

Di sini kita memakai [TestPyPI](https://test.pypi.org) --- registry paket terpisah untuk menguji alur publikasi tanpa mengotori PyPI yang sebenarnya. Setelah diunggah, Anda bisa memasangnya dari TestPyPI:

```console
$ uv pip install --index-url https://test.pypi.org/simple/ greeting
```

Pertimbangan utama saat memublikasikan software adalah kepercayaan. Bagaimana pengguna memverifikasi bahwa paket yang mereka unduh benar-benar berasal dari Anda dan tidak diubah pihak lain? Registry paket memakai checksum untuk memverifikasi integritas, dan beberapa ekosistem mendukung penandatanganan paket sebagai bukti kriptografis tentang pembuatnya.

Setiap bahasa punya registry paketnya sendiri: [crates.io](https://crates.io) untuk Rust, [npm](https://www.npmjs.com) untuk JavaScript, [RubyGems](https://rubygems.org) untuk Ruby, dan [Docker Hub](https://hub.docker.com) untuk container image. Sementara itu, untuk paket privat atau internal, organisasi sering men-deploy repository paketnya sendiri (seperti server PyPI privat atau Docker registry privat) atau memakai solusi terkelola dari penyedia cloud.

Men-deploy layanan web ke internet memerlukan infrastruktur tambahan: pendaftaran nama domain, konfigurasi DNS untuk mengarahkan domain ke server Anda, dan sering kali reverse proxy seperti nginx untuk menangani HTTPS dan mengarahkan lalu lintas. Untuk kebutuhan yang lebih sederhana seperti dokumentasi atau situs statis, [GitHub Pages](https://pages.github.com/) menyediakan hosting gratis langsung dari repository.

<!--
## Documentation

So far we have emphasized the deliverable _artifact_ as the main output of packaging and shipping code.
In addition to the artifact, we need to document for users the code's functionality, installation instructions, and usage examples.

Tools like [Sphinx](https://www.sphinx-doc.org/) (Python) and [MkDocs](https://www.mkdocs.org/) can automatically generate browsable documentation from docstrings and markdown files, often hosted on services like [Read the Docs](https://readthedocs.org/).
For HTTP-based APIs, the [OpenAPI specification](https://www.openapis.org/) (formerly Swagger) provides a standard format for describing API endpoints, which tools can use to generate interactive documentation and client libraries automatically. -->


# Latihan

1. Simpan environment Anda dengan `printenv` ke sebuah berkas, buat venv, aktifkan, jalankan `printenv` ke berkas lain, lalu `diff before.txt after.txt`. Apa yang berubah di environment? Mengapa shell lebih memilih venv? (Petunjuk: lihat `$PATH` sebelum dan sesudah aktivasi.) Jalankan `which deactivate` dan pikirkan apa yang dilakukan fungsi bash deactivate.
1. Buat paket Python dengan `pyproject.toml` dan pasang di virtual environment. Buat lockfile dan periksa isinya.
1. Pasang Docker dan gunakan untuk mem-build situs kelas Missing Semester secara lokal dengan docker compose.
1. Tulis Dockerfile untuk aplikasi Python sederhana. Lalu tulis `docker-compose.yml` yang menjalankan aplikasi Anda bersama cache Redis.
1. Publikasikan paket Python ke TestPyPI (jangan publikasikan ke PyPI yang sebenarnya kecuali memang layak dibagikan!). Lalu build Docker image yang memuat paket itu dan push ke `ghcr.io`.
1. Buat situs web dengan [GitHub Pages](https://docs.github.com/en/pages/quickstart). Nilai (non-)tambahan: konfigurasikan dengan domain kustom.
