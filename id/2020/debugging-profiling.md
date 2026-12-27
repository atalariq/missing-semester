---
layout: lecture-id
title: "Debugging dan Profiling"
description: >
  Pelajari cara men-debug program dengan logging, debugger, dan static analysis, serta melakukan profiling untuk performa kode.
thumbnail: /static/assets/thumbnails/2020/lec7.png
date: 2020-01-23
ready: true
video:
  aspect: 56.25
  id: l812pUnKxME
lang: id
permalink: /id/2020/debugging-profiling/
---

Aturan emas dalam pemrograman: kode tidak melakukan apa yang Anda harapkan, tetapi apa yang Anda perintahkan. Menjembatani perbedaan itu kadang cukup sulit. Di kuliah ini, kita akan membahas teknik yang berguna untuk menghadapi kode yang penuh bug dan boros sumber daya: debugging dan profiling.

# Debugging

## Debugging dengan Printf dan Logging

"Tool debugging paling efektif tetaplah pemikiran yang cermat, dipadukan dengan print statement yang ditempatkan secara bijak" — Brian Kernighan, _Unix for Beginners_.

Pendekatan pertama untuk men-debug program adalah menambahkan print statement di sekitar tempat masalahnya terdeteksi, lalu mengulanginya sampai informasi yang terkumpul cukup untuk memahami penyebab masalahnya.

Pendekatan kedua adalah memakai logging di program, bukan print statement dadakan. Logging lebih baik daripada print statement biasa karena beberapa alasan:

- Anda bisa mencatat log ke berkas, socket, atau bahkan server jarak jauh, bukan hanya standard output.
- Logging mendukung tingkat keparahan (seperti INFO, DEBUG, WARN, ERROR, dan sebagainya), sehingga Anda bisa memfilter output sesuai kebutuhan.
- Untuk masalah baru, cukup besar kemungkinannya log Anda sudah memuat cukup informasi untuk mendeteksi apa yang salah.

[Ini](/static/files/logger.py) contoh kode yang mencatat pesan log:

```bash
$ python logger.py
# Raw output as with just prints
$ python logger.py log
# Log formatted output
$ python logger.py log ERROR
# Print only ERROR levels and above
$ python logger.py color
# Color formatted output
```

Salah satu tips favorit saya supaya log lebih mudah dibaca adalah memberinya warna. Anda mungkin sudah menyadari bahwa terminal memakai warna supaya tampilannya lebih mudah dibaca. Namun, bagaimana caranya? Program seperti `ls` atau `grep` memakai [ANSI escape code](https://en.wikipedia.org/wiki/ANSI_escape_code), yaitu urutan karakter khusus yang memberi tahu shell untuk mengubah warna output. Misalnya, menjalankan `echo -e "\e[38;2;255;0;0mThis is red\e[0m"` menampilkan pesan `This is red` berwarna merah di terminal, selama terminal itu mendukung [true color](https://github.com/termstandard/colors#truecolor-support-in-output-devices). Jika terminal Anda tidak mendukungnya (misalnya Terminal.app di macOS), Anda bisa memakai escape code 16 warna yang didukung lebih luas, misalnya `echo -e "\e[31;1mThis is red\e[0m"`.

Skrip berikut menunjukkan cara menampilkan banyak warna RGB di terminal (sekali lagi, selama terminalnya mendukung true color).

```bash
#!/usr/bin/env bash
for R in $(seq 0 20 255); do
    for G in $(seq 0 20 255); do
        for B in $(seq 0 20 255); do
            printf "\e[38;2;${R};${G};${B}m█\e[0m";
        done
    done
done
```

## Log pihak ketiga

Ketika mulai membangun sistem software yang lebih besar, kemungkinan besar Anda akan menjumpai dependensi yang berjalan sebagai program terpisah. Web server, database, dan message broker adalah contoh umum dependensi seperti ini. Saat berinteraksi dengan sistem ini, membaca log-nya sering kali diperlukan, karena pesan error di sisi klien mungkin tidak cukup.

Untungnya, sebagian besar program menulis log-nya sendiri di suatu tempat di sistem Anda. Di sistem UNIX, program lazim menulis log di bawah `/var/log`. Misalnya, webserver [NGINX](https://www.nginx.com/) menaruh log-nya di `/var/log/nginx`. Belakangan ini, sistem mulai memakai **log sistem**, yang makin menjadi tujuan semua pesan log. Sebagian besar (tetapi tidak semua) sistem Linux memakai `systemd`, sebuah daemon sistem yang mengendalikan banyak hal, seperti layanan mana yang aktif dan berjalan. `systemd` menaruh log di `/var/log/journal` dalam format khusus, dan Anda bisa memakai perintah [`journalctl`](https://www.man7.org/linux/man-pages/man1/journalctl.1.html) untuk menampilkan pesannya. Demikian pula, di macOS masih ada `/var/log/system.log`, tetapi makin banyak tool memakai log sistem, yang bisa ditampilkan dengan [`log show`](https://www.manpagez.com/man/1/log/). Di sebagian besar sistem UNIX, Anda juga bisa memakai perintah [`dmesg`](https://www.man7.org/linux/man-pages/man1/dmesg.1.html) untuk mengakses log kernel.

Untuk mencatat ke log sistem, Anda bisa memakai program shell [`logger`](https://www.man7.org/linux/man-pages/man1/logger.1.html). Berikut contoh memakai `logger` dan cara memeriksa bahwa entrinya masuk ke log sistem. Selain itu, sebagian besar bahasa pemrograman punya binding untuk mencatat ke log sistem.

```bash
logger "Hello Logs"
# On macOS
log show --last 1m | grep Hello
# On Linux
journalctl --since "1m ago" | grep Hello
```

Seperti yang kita lihat di kuliah data wrangling, log bisa sangat panjang dan perlu diolah serta difilter untuk memperoleh informasi yang Anda inginkan. Jika Anda banyak memfilter lewat `journalctl` dan `log show`, pertimbangkan memakai flag-nya, yang bisa melakukan penyaringan awal atas output-nya. Ada juga tool seperti [`lnav`](https://lnav.org/), yang menyajikan berkas log dengan tampilan dan navigasi yang lebih baik.

## Debuggers

Jika debugging dengan printf tidak cukup, gunakan debugger. Debugger adalah program yang memungkinkan Anda berinteraksi dengan eksekusi program. Dengan debugger, Anda bisa:

- Menghentikan eksekusi program saat mencapai baris tertentu.
- Menjalankan program satu instruksi demi satu instruksi.
- Memeriksa nilai variabel setelah program crash.
- Menghentikan eksekusi hanya jika kondisi tertentu terpenuhi.
- Dan banyak fitur lanjutan lain

Banyak bahasa pemrograman dilengkapi suatu bentuk debugger. Di Python, ini adalah Python Debugger [`pdb`](https://docs.python.org/3/library/pdb.html).

Berikut penjelasan singkat beberapa perintah yang didukung `pdb`:

- **l**(ist) - Menampilkan 11 baris di sekitar baris saat ini atau melanjutkan tampilan sebelumnya.
- **s**(tep) - Menjalankan baris saat ini, lalu berhenti di kesempatan pertama yang memungkinkan.
- **n**(ext) - Melanjutkan eksekusi sampai baris berikutnya di fungsi saat ini tercapai atau fungsinya kembali.
- **b**(reak) - Memasang breakpoint (tergantung argumen yang diberikan).
- **p**(rint) - Mengevaluasi ekspresi dalam konteks saat ini dan menampilkan nilainya. Ada juga **pp** untuk menampilkannya dengan [`pprint`](https://docs.python.org/3/library/pprint.html).
- **r**(eturn) - Melanjutkan eksekusi sampai fungsi saat ini kembali.
- **q**(uit) - Keluar dari debugger.

Mari lihat contoh memakai `pdb` untuk memperbaiki kode python yang mengandung bug berikut. (Lihat video kuliah).

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(n):
            if arr[j] > arr[j+1]:
                arr[j] = arr[j+1]
                arr[j+1] = arr[j]
    return arr

print(bubble_sort([4, 2, 1, 8, 7, 6]))
```


Perhatikan bahwa karena Python adalah bahasa yang diinterpretasikan, kita bisa memakai shell `pdb` untuk menjalankan perintah maupun instruksi. [`ipdb`](https://pypi.org/project/ipdb/) adalah `pdb` yang disempurnakan dan memakai REPL [`IPython`](https://ipython.org), sehingga mendukung tab completion, syntax highlighting, traceback yang lebih baik, dan introspeksi yang lebih baik, dengan antarmuka yang tetap sama dengan module `pdb`.

Untuk pemrograman tingkat lebih rendah, Anda mungkin perlu mempelajari [`gdb`](https://www.gnu.org/software/gdb/) (dan modifikasinya yang lebih nyaman, [`pwndbg`](https://github.com/pwndbg/pwndbg)) serta [`lldb`](https://lldb.llvm.org/). Keduanya dioptimalkan untuk debugging bahasa mirip C, tetapi memungkinkan Anda menyelidiki hampir semua proses dan melihat keadaan mesinnya saat ini: register, stack, program counter, dan sebagainya.


## Tool Khusus

Bahkan jika yang ingin Anda debug adalah binary black box, ada tool yang bisa membantu. Setiap kali program perlu melakukan hal yang hanya bisa dilakukan kernel, program memakai [System Call](https://en.wikipedia.org/wiki/System_call). Ada perintah yang memungkinkan Anda melacak syscall yang dilakukan program. Di Linux ada [`strace`](https://www.man7.org/linux/man-pages/man1/strace.1.html), sedangkan macOS dan BSD punya [`dtrace`](https://dtrace.org/about/). `dtrace` bisa agak sulit dipakai karena memakai bahasa `D`-nya sendiri, tetapi ada wrapper bernama [`dtruss`](https://www.manpagez.com/man/1/dtruss/) dengan antarmuka yang lebih mirip `strace` (detailnya [di sini](https://8thlight.com/blog/colin-jones/2015/11/06/dtrace-even-better-than-strace-for-osx.html)).

Berikut beberapa contoh memakai `strace` atau `dtruss` untuk menampilkan jejak syscall [`stat`](https://www.man7.org/linux/man-pages/man2/stat.2.html) dari eksekusi `ls`. Untuk mendalami `strace`, [artikel ini](https://blogs.oracle.com/linux/strace-the-sysadmins-microscope-v2) dan [zine ini](https://jvns.ca/strace-zine-unfolded.pdf) layak dibaca.

```bash
# On Linux
sudo strace -e lstat ls -l > /dev/null
# On macOS
sudo dtruss -t lstat64_extended ls -l > /dev/null
```

Dalam keadaan tertentu, Anda mungkin perlu melihat paket jaringan untuk menemukan masalah di program. Tool seperti [`tcpdump`](https://www.man7.org/linux/man-pages/man1/tcpdump.1.html) dan [Wireshark](https://www.wireshark.org/) adalah penganalisis paket jaringan yang memungkinkan Anda membaca isi paket dan memfilternya berdasarkan berbagai kriteria.

Untuk pengembangan web, developer tools di Chrome/Firefox cukup praktis. Banyak tool tersedia di dalamnya, antara lain:
- Source code - Memeriksa kode sumber HTML/CSS/JS situs web mana pun.
- Modifikasi HTML, CSS, JS secara langsung - Mengubah isi, gaya, dan perilaku situs web untuk pengujian (Anda bisa melihat sendiri bahwa screenshot situs web bukan bukti yang sah).
- Shell Javascript - Menjalankan perintah di REPL JS.
- Network - Menganalisis urutan waktu request.
- Storage - Melihat Cookie dan penyimpanan aplikasi lokal.

## Static Analysis

Untuk beberapa masalah, Anda tidak perlu menjalankan kode apa pun. Misalnya, hanya dengan mengamati kode secara cermat, Anda bisa menyadari bahwa variabel loop menutupi (shadow) variabel atau nama fungsi yang sudah ada, atau bahwa program membaca variabel sebelum mendefinisikannya. Di sinilah tool [static analysis](https://en.wikipedia.org/wiki/Static_program_analysis) berperan. Program static analysis menerima kode sumber sebagai input dan menganalisisnya dengan aturan coding untuk menilai kebenarannya.

Dalam potongan Python berikut ada beberapa kesalahan. Pertama, variabel loop `foo` menutupi definisi fungsi `foo` sebelumnya. Kita juga menulis `baz`, bukan `bar`, di baris terakhir, sehingga program akan crash setelah menyelesaikan pemanggilan `sleep` (yang memakan waktu satu menit).

```python
import time

def foo():
    return 42

for foo in range(5):
    print(foo)
bar = 1
bar *= 0.2
time.sleep(60)
print(baz)
```

Tool static analysis bisa menemukan masalah seperti ini. Saat kita menjalankan [`pyflakes`](https://pypi.org/project/pyflakes) pada kode itu, muncul error yang terkait dengan kedua bug. [`mypy`](https://mypy-lang.org/) adalah tool lain yang bisa mendeteksi masalah type checking. Di sini, `mypy` memperingatkan bahwa `bar` awalnya `int` lalu diubah menjadi `float`. Sekali lagi, semua masalah ini terdeteksi tanpa perlu menjalankan kodenya.

```bash
$ pyflakes foobar.py
foobar.py:6: redefinition of unused 'foo' from line 3
foobar.py:11: undefined name 'baz'

$ mypy foobar.py
foobar.py:6: error: Incompatible types in assignment (expression has type "int", variable has type "Callable[[], Any]")
foobar.py:9: error: Incompatible types in assignment (expression has type "float", variable has type "int")
foobar.py:11: error: Name 'baz' is not defined
Found 3 errors in 1 file (checked 1 source file)
```

Di kuliah shell tools, kita membahas [`shellcheck`](https://www.shellcheck.net/), tool serupa untuk skrip shell.

Sebagian besar editor dan IDE bisa menampilkan output tool ini langsung di dalam editor, dengan menyorot lokasi peringatan dan error. Ini sering disebut **code linting**, dan bisa juga dipakai untuk menampilkan jenis masalah lain seperti pelanggaran gaya atau konstruksi yang tidak aman.

Di vim, plugin [`ale`](https://vimawesome.com/plugin/ale) atau [`syntastic`](https://vimawesome.com/plugin/syntastic) memungkinkan hal itu. Untuk Python, [`pylint`](https://github.com/PyCQA/pylint) dan [`pep8`](https://pypi.org/project/pep8/) adalah contoh linter gaya, sedangkan [`bandit`](https://pypi.org/project/bandit/) adalah tool untuk menemukan masalah keamanan yang umum. Untuk bahasa lain, orang sudah menyusun daftar lengkap tool static analysis yang berguna, seperti [Awesome Static Analysis](https://github.com/mre/awesome-static-analysis) (Anda mungkin ingin melihat bagian _Writing_), dan untuk linter ada [Awesome Linters](https://github.com/caramelomartins/awesome-linters).

Tool pelengkap linting gaya adalah code formatter seperti [`black`](https://github.com/psf/black) untuk Python, `gofmt` untuk Go, `rustfmt` untuk Rust, atau [`prettier`](https://prettier.io/) untuk JavaScript, HTML, dan CSS. Tool ini memformat kode secara otomatis supaya konsisten dengan gaya yang umum untuk bahasa pemrograman itu. Anda mungkin enggan melepaskan kendali atas gaya kode, tetapi format yang seragam membantu orang lain membaca kode Anda dan membuat Anda lebih mudah membaca kode orang lain (yang gayanya juga seragam).

# Profiling

Meskipun kode Anda berfungsi sesuai harapan, itu mungkin belum cukup jika kode itu menghabiskan seluruh CPU atau memori. Kelas algoritma sering mengajarkan notasi big _O_, tetapi tidak mengajarkan cara menemukan hot spot di program. Karena [optimasi prematur adalah akar segala kejahatan](https://wiki.c2.com/?PrematureOptimization), Anda perlu mengenal profiler dan tool pemantauan. Keduanya membantu Anda memahami bagian program mana yang paling banyak memakan waktu dan/atau sumber daya, sehingga Anda bisa berfokus mengoptimalkan bagian itu.

<a id="timing"></a>
## Pengukuran Waktu

Seperti halnya debugging, dalam banyak skenario cukup dengan menampilkan waktu yang dihabiskan kode di antara dua titik. Berikut contoh di Python dengan module [`time`](https://docs.python.org/3/library/time.html).

```python
import time, random
n = random.randint(1, 10) * 100

# Get current time
start = time.time()

# Do some work
print("Sleeping for {} ms".format(n))
time.sleep(n/1000)

# Compute time between start and now
print(time.time() - start)

# Output
# Sleeping for 500 ms
# 0.5713930130004883
```

Namun, wall clock time bisa menyesatkan karena komputer mungkin sedang menjalankan proses lain pada saat yang sama atau menunggu suatu event terjadi. Tool lazim membedakan waktu _Real_, _User_, dan _Sys_. Umumnya, _User_ + _Sys_ menunjukkan berapa lama proses Anda benar-benar memakai CPU (penjelasan lebih terperinci [di sini](https://stackoverflow.com/questions/556405/what-do-real-user-and-sys-mean-in-the-output-of-time1)).

- _Real_ - Waktu yang berlalu dari awal sampai akhir program menurut jam dinding, termasuk waktu yang dipakai proses lain dan waktu saat terblokir (misalnya menunggu I/O atau jaringan)
- _User_ - Waktu CPU yang dipakai menjalankan kode pengguna
- _Sys_ - Waktu CPU yang dipakai menjalankan kode kernel

Misalnya, coba jalankan perintah yang melakukan HTTP request dengan awalan [`time`](https://www.man7.org/linux/man-pages/man1/time.1.html). Pada koneksi yang lambat, output-nya mungkin seperti di bawah ini. Di sini, request memakan waktu lebih dari 2 detik, tetapi prosesnya hanya memakai 15ms waktu CPU user dan 12ms waktu CPU kernel.

```bash
$ time curl https://missing.csail.mit.edu &> /dev/null
real    0m2.561s
user    0m0.015s
sys     0m0.012s
```

## Profilers

### CPU

Ketika orang menyebut _profiler_, yang dimaksud biasanya _CPU profiler_, jenis yang paling umum. Ada dua jenis utama CPU profiler: _tracing_ dan _sampling_. Tracing profiler mencatat setiap pemanggilan fungsi yang dilakukan program, sedangkan sampling profiler memeriksa program secara berkala (umumnya setiap milidetik) dan mencatat stack-nya. Catatan ini dipakai untuk menyajikan statistik gabungan tentang apa yang paling banyak menghabiskan waktu program Anda. [Di sini](https://jvns.ca/blog/2017/12/17/how-do-ruby---python-profilers-work-) ada artikel pengantar yang bagus jika Anda ingin detail lebih lanjut.

Sebagian besar bahasa pemrograman punya suatu profiler command-line yang bisa dipakai untuk menganalisis kode. Profiler ini sering terintegrasi dengan IDE lengkap, tetapi di kuliah ini kita akan berfokus pada tool command-line-nya sendiri.

Di Python, kita bisa memakai module `cProfile` untuk mengukur waktu per pemanggilan fungsi. Berikut contoh yang mengimplementasikan grep sederhana di Python:

```python
#!/usr/bin/env python

import sys, re

def grep(pattern, file):
    with open(file, 'r') as f:
        print(file)
        for i, line in enumerate(f.readlines()):
            pattern = re.compile(pattern)
            match = pattern.search(line)
            if match is not None:
                print("{}: {}".format(i, line), end="")

if __name__ == '__main__':
    times = int(sys.argv[1])
    pattern = sys.argv[2]
    for i in range(times):
        for file in sys.argv[3:]:
            grep(pattern, file)
```

Kita bisa melakukan profiling pada kode ini dengan perintah berikut. Dari output-nya terlihat bahwa IO memakan sebagian besar waktu, dan mengompilasi regex juga memakan cukup banyak waktu. Karena regex hanya perlu dikompilasi sekali, kita bisa memindahkannya ke luar for.

```
$ python -m cProfile -s tottime grep.py 1000 '^(import|\s*def)[^,]*$' *.py

[omitted program output]

 ncalls  tottime  percall  cumtime  percall filename:lineno(function)
     8000    0.266    0.000    0.292    0.000 {built-in method io.open}
     8000    0.153    0.000    0.894    0.000 grep.py:5(grep)
    17000    0.101    0.000    0.101    0.000 {built-in method builtins.print}
     8000    0.100    0.000    0.129    0.000 {method 'readlines' of '_io._IOBase' objects}
    93000    0.097    0.000    0.111    0.000 re.py:286(_compile)
    93000    0.069    0.000    0.069    0.000 {method 'search' of '_sre.SRE_Pattern' objects}
    93000    0.030    0.000    0.141    0.000 re.py:231(compile)
    17000    0.019    0.000    0.029    0.000 codecs.py:318(decode)
        1    0.017    0.017    0.911    0.911 grep.py:3(<module>)

[omitted lines]
```


Kelemahan profiler `cProfile` milik Python (dan banyak profiler lain) adalah waktu ditampilkan per pemanggilan fungsi. Ini bisa cepat menjadi tidak intuitif, terutama jika kode Anda memakai library pihak ketiga, karena pemanggilan fungsi internal juga ikut dihitung. Cara yang lebih intuitif untuk menampilkan informasi profiling adalah menyertakan waktu per baris kode, dan itulah yang dilakukan _line profiler_.

Misalnya, kode Python berikut mengirim request ke situs web kelas dan mem-parse responsnya untuk memperoleh semua URL di halaman itu:

```python
#!/usr/bin/env python
import requests
from bs4 import BeautifulSoup

# This is a decorator that tells line_profiler
# that we want to analyze this function
@profile
def get_urls():
    response = requests.get('https://missing.csail.mit.edu')
    s = BeautifulSoup(response.content, 'lxml')
    urls = []
    for url in s.find_all('a'):
        urls.append(url['href'])

if __name__ == '__main__':
    get_urls()
```

Jika memakai profiler `cProfile` milik Python, kita akan memperoleh lebih dari 2500 baris output, dan meskipun diurutkan, tetap sulit memahami ke mana waktu dihabiskan. Menjalankan [`line_profiler`](https://github.com/pyutils/line_profiler) sebentar saja sudah menunjukkan waktu per baris:

```bash
$ kernprof -l -v a.py
Wrote profile results to urls.py.lprof
Timer unit: 1e-06 s

Total time: 0.636188 s
File: a.py
Function: get_urls at line 5

Line #  Hits         Time  Per Hit   % Time  Line Contents
==============================================================
 5                                           @profile
 6                                           def get_urls():
 7         1     613909.0 613909.0     96.5      response = requests.get('https://missing.csail.mit.edu')
 8         1      21559.0  21559.0      3.4      s = BeautifulSoup(response.content, 'lxml')
 9         1          2.0      2.0      0.0      urls = []
10        25        685.0     27.4      0.1      for url in s.find_all('a'):
11        24         33.0      1.4      0.0          urls.append(url['href'])
```

### Memori

Di bahasa seperti C atau C++, memory leak bisa membuat program tidak pernah melepaskan memori yang sudah tidak diperlukan. Untuk membantu debugging memori, Anda bisa memakai tool seperti [Valgrind](https://valgrind.org/) yang membantu menemukan memory leak.

Di bahasa dengan garbage collection seperti Python, memory profiler tetap berguna karena selama Anda masih punya pointer ke objek di memori, objek itu tidak akan di-garbage collect. Berikut contoh program dan output-nya saat dijalankan dengan [memory-profiler](https://pypi.org/project/memory-profiler/) (perhatikan decorator-nya, seperti pada `line-profiler`).

```python
@profile
def my_func():
    a = [1] * (10 ** 6)
    b = [2] * (2 * 10 ** 7)
    del b
    return a

if __name__ == '__main__':
    my_func()
```

```bash
$ python -m memory_profiler example.py
Line #    Mem usage  Increment   Line Contents
==============================================
     3                           @profile
     4      5.97 MB    0.00 MB   def my_func():
     5     13.61 MB    7.64 MB       a = [1] * (10 ** 6)
     6    166.20 MB  152.59 MB       b = [2] * (2 * 10 ** 7)
     7     13.61 MB -152.59 MB       del b
     8     13.61 MB    0.00 MB       return a
```

### Event Profiling

Seperti saat memakai `strace` untuk debugging, Anda mungkin ingin mengabaikan rincian kode yang dijalankan dan memperlakukannya sebagai black box saat melakukan profiling. Perintah [`perf`](https://www.man7.org/linux/man-pages/man1/perf.1.html) mengabstraksi perbedaan CPU dan tidak melaporkan waktu atau memori, tetapi event sistem yang terkait dengan program Anda. Misalnya, `perf` bisa dengan mudah melaporkan cache locality yang buruk, page fault yang tinggi, atau livelock. Berikut gambaran umum perintahnya:

- `perf list` - Menampilkan daftar event yang bisa dilacak dengan perf
- `perf stat COMMAND ARG1 ARG2` - Menghitung berbagai event yang terkait dengan proses atau perintah
- `perf record COMMAND ARG1 ARG2` - Merekam jalannya perintah dan menyimpan data statistiknya ke berkas bernama `perf.data`
- `perf report` - Memformat dan menampilkan data yang terkumpul di `perf.data`


### Visualisasi

Output profiler untuk program dunia nyata memuat banyak sekali informasi karena proyek software pada dasarnya kompleks. Manusia adalah makhluk visual dan sangat payah membaca serta memahami angka dalam jumlah besar. Karena itu, ada banyak tool yang menampilkan output profiler dengan cara yang lebih mudah dicerna.

Salah satu cara umum menampilkan informasi CPU profiling dari sampling profiler adalah [Flame Graph](https://www.brendangregg.com/flamegraphs.html), yang menampilkan hierarki pemanggilan fungsi di sumbu Y dan waktu secara proporsional di sumbu X. Flame graph juga interaktif, sehingga Anda bisa memperbesar bagian tertentu program dan melihat stack trace-nya (coba klik gambar di bawah).

[![FlameGraph](https://www.brendangregg.com/FlameGraphs/cpu-bash-flamegraph.svg)](https://www.brendangregg.com/FlameGraphs/cpu-bash-flamegraph.svg)

Call graph atau control flow graph menampilkan hubungan antar-subrutin dalam program, dengan fungsi sebagai node dan pemanggilan fungsi di antaranya sebagai edge berarah. Jika digabungkan dengan informasi profiling seperti jumlah pemanggilan dan waktu, call graph bisa sangat berguna untuk memahami alur program. Di Python, Anda bisa memakai library [`pycallgraph`](https://pycallgraph.readthedocs.io/) untuk membuatnya.

![Call Graph](https://upload.wikimedia.org/wikipedia/commons/2/2f/A_Call_Graph_generated_by_pycallgraph.png)


## Resource Monitoring

Kadang langkah pertama untuk menganalisis performa program adalah memahami konsumsi sumber dayanya yang sebenarnya. Program sering berjalan lambat ketika kekurangan sumber daya, misalnya memori tidak cukup atau koneksi jaringannya lambat. Ada beragam tool command-line untuk memeriksa dan menampilkan berbagai sumber daya sistem seperti pemakaian CPU, memori, jaringan, disk, dan sebagainya.

- **Pemantauan Umum** - Mungkin yang paling populer adalah [`htop`](https://htop.dev/), versi [`top`](https://www.man7.org/linux/man-pages/man1/top.1.html) yang lebih baik. `htop` menampilkan berbagai statistik proses yang sedang berjalan di sistem. `htop` punya beragam opsi dan keybind; beberapa yang berguna: `<F6>` untuk mengurutkan proses, `t` untuk menampilkan hierarki pohon, dan `h` untuk menampilkan/menyembunyikan thread. Lihat juga [`glances`](https://nicolargo.github.io/glances/) untuk implementasi serupa dengan UI yang sangat bagus. Untuk ukuran gabungan dari semua proses, [`dool`](https://github.com/scottchiefbaker/dool) adalah tool praktis lain yang menghitung metrik sumber daya secara real-time untuk banyak subsistem seperti I/O, jaringan, pemakaian CPU, context switch, dan sebagainya.
- **Operasi I/O** - [`iotop`](https://www.man7.org/linux/man-pages/man8/iotop.8.html) menampilkan informasi pemakaian I/O secara langsung dan praktis untuk memeriksa apakah sebuah proses melakukan operasi disk I/O yang berat
- **Pemakaian Disk** - [`df`](https://www.man7.org/linux/man-pages/man1/df.1.html) menampilkan metrik per partisi, dan [`du`](https://man7.org/linux/man-pages/man1/du.1.html) menampilkan pemakaian disk (**d**isk **u**sage) per berkas untuk direktori saat ini. Di kedua tool ini, flag `-h` membuat program menampilkan format yang mudah dibaca manusia (**h**uman readable). Versi `du` yang lebih interaktif adalah [`ncdu`](https://dev.yorhel.nl/ncdu), yang memungkinkan Anda menelusuri folder sekaligus menghapus berkas dan folder.
- **Pemakaian Memori** - [`free`](https://www.man7.org/linux/man-pages/man1/free.1.html) menampilkan total memori yang bebas dan terpakai di sistem. Memori juga ditampilkan di tool seperti `htop`.
- **Berkas yang Terbuka** - [`lsof`](https://www.man7.org/linux/man-pages/man8/lsof.8.html) menampilkan informasi berkas yang dibuka oleh proses. Berguna untuk memeriksa proses mana yang membuka berkas tertentu.
- **Koneksi dan Konfigurasi Jaringan** - [`ss`](https://www.man7.org/linux/man-pages/man8/ss.8.html) memungkinkan Anda memantau statistik paket jaringan yang masuk dan keluar serta statistik interface. Kegunaan `ss` yang umum adalah mencari tahu proses mana yang memakai port tertentu di sebuah mesin. Untuk menampilkan routing, perangkat jaringan, dan interface, Anda bisa memakai [`ip`](https://man7.org/linux/man-pages/man8/ip.8.html). Perhatikan bahwa `netstat` dan `ifconfig` sudah tidak disarankan dan masing-masing digantikan oleh kedua tool tadi.
- **Pemakaian Jaringan** - [`nethogs`](https://github.com/raboof/nethogs) dan [`iftop`](https://pdw.ex-parrot.com/iftop/) adalah tool CLI interaktif yang bagus untuk memantau pemakaian jaringan.

Jika ingin menguji tool ini, Anda juga bisa memberi beban buatan pada mesin dengan perintah [`stress`](https://linux.die.net/man/1/stress).


### Tool khusus

Kadang benchmark secara black box sudah cukup untuk menentukan software mana yang dipakai. Tool seperti [`hyperfine`](https://github.com/sharkdp/hyperfine) memungkinkan Anda mem-benchmark program command-line dengan cepat. Misalnya, di kuliah shell tool dan scripting kami menyarankan `fd` daripada `find`. Kita bisa memakai `hyperfine` untuk membandingkan keduanya dalam tugas yang sering dijalankan. Contohnya, di bawah ini `fd` 20x lebih cepat daripada `find` di mesin saya.

```bash
$ hyperfine --warmup 3 'fd -e jpg' 'find . -iname "*.jpg"'
Benchmark #1: fd -e jpg
  Time (mean ± σ):      51.4 ms ±   2.9 ms    [User: 121.0 ms, System: 160.5 ms]
  Range (min … max):    44.2 ms …  60.1 ms    56 runs

Benchmark #2: find . -iname "*.jpg"
  Time (mean ± σ):      1.126 s ±  0.101 s    [User: 141.1 ms, System: 956.1 ms]
  Range (min … max):    0.975 s …  1.287 s    10 runs

Summary
  'fd -e jpg' ran
   21.89 ± 2.33 times faster than 'find . -iname "*.jpg"'
```

Seperti halnya debugging, browser juga dilengkapi kumpulan tool yang sangat bagus untuk melakukan profiling pada pemuatan halaman web, sehingga Anda bisa mengetahui ke mana waktu dihabiskan (loading, rendering, scripting, dan sebagainya). Info lebih lanjut untuk [Firefox](https://profiler.firefox.com/docs/) dan [Chrome](https://developers.google.com/web/tools/chrome-devtools/rendering-tools).

# Latihan

## Debugging
1. Gunakan `journalctl` di Linux atau `log show` di macOS untuk melihat catatan akses dan perintah super user dalam sehari terakhir. Jika tidak ada, Anda bisa menjalankan perintah yang tidak berbahaya seperti `sudo ls` lalu memeriksa lagi.

1. Kerjakan tutorial praktik `pdb` [ini](https://github.com/spiside/pdb-tutorial) untuk membiasakan diri dengan perintah-perintahnya. Untuk tutorial yang lebih mendalam, baca [ini](https://realpython.com/python-debugging-pdb).

1. Pasang [`shellcheck`](https://www.shellcheck.net/) dan coba periksa skrip berikut. Apa yang salah dengan kodenya? Perbaiki. Pasang plugin linter di editor Anda supaya peringatan muncul secara otomatis.

   ```bash
   #!/bin/sh
   ## Example: a typical script with several problems
   for f in $(ls *.m3u)
   do
     grep -qi hq.*mp3 $f \
       && echo -e 'Playlist $f contains a HQ file in mp3 format'
   done
   ```

1. (Lanjutan) Baca tentang [reversible debugging](https://undo.io/resources/reverse-debugging-whitepaper/) dan buat contoh sederhana yang berfungsi dengan [`rr`](https://rr-project.org/) atau [`RevPDB`](https://morepypy.blogspot.com/2016/07/reverse-debugging-for-python.html).
## Profiling

1. [Di sini](/static/files/sorts.py) ada beberapa implementasi algoritma pengurutan. Gunakan [`cProfile`](https://docs.python.org/3/library/profile.html) dan [`line_profiler`](https://github.com/pyutils/line_profiler) untuk membandingkan waktu eksekusi insertion sort dan quicksort. Apa bottleneck masing-masing algoritma? Lalu gunakan `memory_profiler` untuk memeriksa konsumsi memorinya; mengapa insertion sort lebih baik? Sekarang periksa versi inplace dari quicksort. Tantangan: gunakan `perf` untuk melihat jumlah cycle serta cache hit dan miss setiap algoritma.

1. Berikut kode Python (yang bisa dibilang berbelit-belit) untuk menghitung bilangan Fibonacci dengan satu fungsi untuk setiap bilangan.

   ```python
   #!/usr/bin/env python
   def fib0(): return 0

   def fib1(): return 1

   s = """def fib{}(): return fib{}() + fib{}()"""

   if __name__ == '__main__':

       for n in range(2, 10):
           exec(s.format(n, n-1, n-2))
       # from functools import lru_cache
       # for n in range(10):
       #     exec("fib{} = lru_cache(1)(fib{})".format(n, n))
       print(eval("fib9()"))
   ```

   Simpan kode itu ke berkas dan jadikan executable. Pasang prasyaratnya: [`pycallgraph`](https://lewiscowles1986.github.io/py-call-graph/) dan [`graphviz`](https://graphviz.org/). (Jika Anda bisa menjalankan `dot`, berarti GraphViz sudah ada.) Jalankan kodenya apa adanya dengan `pycallgraph graphviz -- ./fib.py` dan periksa berkas `pycallgraph.png`. Berapa kali `fib0` dipanggil? Kita bisa membuatnya lebih baik dengan memoization. Aktifkan baris yang dikomentari dan buat ulang gambarnya. Sekarang, berapa kali setiap fungsi `fibN` dipanggil?

1. Masalah yang umum: port yang ingin Anda pakai untuk listen sudah dipakai proses lain. Mari pelajari cara menemukan pid proses itu. Pertama, jalankan `python -m http.server 4444` untuk memulai web server minimal yang listen di port `4444`. Di terminal lain, jalankan `lsof | grep LISTEN` untuk menampilkan semua proses dan port yang sedang listen. Temukan pid proses itu dan hentikan dengan `kill <PID>`.

1. Membatasi sumber daya sebuah proses juga bisa menjadi teknik yang praktis. Coba jalankan `stress -c 3` dan lihat konsumsi CPU-nya dengan `htop`. Sekarang jalankan `taskset --cpu-list 0,2 stress -c 3` dan lihat lagi. Apakah `stress` memakai tiga CPU? Mengapa tidak? Baca [`man taskset`](https://www.man7.org/linux/man-pages/man1/taskset.1.html). Tantangan: capai hal yang sama dengan [`cgroups`](https://www.man7.org/linux/man-pages/man7/cgroups.7.html). Coba batasi konsumsi memori `stress -m`.

1. (Lanjutan) Perintah `curl ipinfo.io` melakukan HTTP request dan mengambil informasi tentang IP publik Anda. Buka [Wireshark](https://www.wireshark.org/) dan coba sadap paket request dan reply yang dikirim dan diterima `curl`. (Petunjuk: gunakan filter `http` untuk hanya melihat paket HTTP).
