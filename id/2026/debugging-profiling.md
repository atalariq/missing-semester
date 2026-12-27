---
layout: lecture-id
title: "Debugging dan Profiling"
description: >
  Pelajari cara men-debug program dengan logging dan debugger, serta melakukan profiling untuk meningkatkan performa kode.
thumbnail: /static/assets/thumbnails/2026/lec4.png
date: 2026-01-15
ready: true
panopto: "https://mit.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=a72c48e3-5eb2-46fa-aa03-b3b700e1ca8d"
video:
  aspect: 56.25
  id: 8VYT9TcUmKs
lang: id
permalink: /id/2026/debugging-profiling/
---

Aturan emas dalam pemrograman: kode tidak melakukan apa yang Anda harapkan, tetapi apa yang Anda perintahkan. Menjembatani perbedaan itu kadang cukup sulit. Di kuliah ini, kita akan membahas teknik yang berguna untuk menghadapi kode yang penuh bug dan boros sumber daya: debugging dan profiling.

# Debugging

## Debugging dengan Printf dan Logging

> "Tool debugging paling efektif tetaplah pemikiran yang cermat, dipadukan dengan print statement yang ditempatkan secara bijak" — Brian Kernighan, _Unix for Beginners_.

Pendekatan pertama untuk men-debug program adalah menambahkan print statement di sekitar tempat masalahnya terdeteksi, lalu mengulanginya sampai informasi yang terkumpul cukup untuk memahami penyebab masalahnya.

Pendekatan kedua adalah memakai logging di program, bukan print statement dadakan. Logging pada dasarnya adalah "mencetak dengan lebih rapi", dan biasanya dilakukan lewat framework logging yang punya dukungan bawaan untuk hal-hal seperti:

- mengarahkan log (atau sebagian log) ke tujuan output lain;
- menetapkan tingkat keparahan (seperti INFO, DEBUG, WARN, ERROR, dan sebagainya) dan memfilter output berdasarkan tingkat itu; dan
- logging terstruktur untuk data yang terkait dengan entri log, sehingga datanya lebih mudah diambil belakangan.

Logging statement juga biasanya ditambahkan sejak awal saat memprogram, sehingga data yang Anda perlukan untuk debugging mungkin sudah tersedia! Bahkan, setelah menemukan dan memperbaiki masalah dengan print statement, sering kali ada baiknya mengubah print itu menjadi log statement yang layak sebelum menghapusnya. Dengan begitu, jika bug serupa muncul lagi, informasi diagnostiknya sudah ada tanpa perlu mengubah kode.

> **Log pihak ketiga**: Banyak program mendukung flag `-v` atau `--verbose` untuk menampilkan informasi lebih banyak saat berjalan. Ini berguna untuk mencari tahu mengapa sebuah perintah gagal. Beberapa program bahkan membolehkan flag itu diulang untuk detail tambahan. Saat men-debug masalah pada layanan (database, web server, dan sebagainya), periksa log-nya—di Linux sering kali ada di `/var/log/`. Gunakan `journalctl -u <service>` untuk melihat log layanan systemd. Untuk library pihak ketiga, periksa apakah debug logging bisa diaktifkan lewat environment variable atau konfigurasi.

## Debuggers

Debugging dengan print cocok jika Anda tahu apa yang harus dicetak serta bisa mengubah dan menjalankan ulang kode dengan mudah. Debugger menjadi berharga ketika Anda belum yakin informasi apa yang diperlukan, ketika bug hanya muncul dalam kondisi yang sulit direproduksi, atau ketika mengubah dan me-restart program memakan biaya besar (waktu mulai yang lama, state kompleks yang harus dibuat ulang, dan sebagainya).

Debugger adalah program yang memungkinkan Anda berinteraksi dengan eksekusi program saat berlangsung. Dengan debugger, Anda bisa:

- Menghentikan eksekusi saat mencapai baris tertentu.
- Menjalankan program satu instruksi demi satu instruksi.
- Memeriksa nilai variabel setelah crash.
- Menghentikan eksekusi hanya jika kondisi tertentu terpenuhi.
- Dan banyak fitur lanjutan lain.

Sebagian besar bahasa pemrograman mendukung (atau dilengkapi dengan) suatu debugger. Yang paling serbaguna adalah **debugger umum** seperti [`gdb`](https://www.gnu.org/software/gdb/) (GNU Debugger) dan [`lldb`](https://lldb.llvm.org/) (LLVM Debugger), yang bisa men-debug binary native apa pun. Banyak bahasa juga punya **debugger khusus bahasa** yang terintegrasi lebih erat dengan runtime-nya (seperti pdb untuk Python atau jdb untuk Java).

`gdb` adalah debugger standar de facto untuk C, C++, Rust, dan bahasa terkompilasi lainnya. Dengan gdb, Anda bisa menyelidiki hampir semua proses dan melihat keadaan mesinnya saat ini: register, stack, program counter, dan lainnya.

Beberapa perintah GDB yang berguna:

- `run` - Memulai program
- `b {function}` atau `b {file}:{line}` - Memasang breakpoint
- `c` - Melanjutkan eksekusi
- `step` / `next` / `finish` - Step in / step over / step out
- `p {variable}` - Menampilkan nilai variabel
- `bt` - Menampilkan backtrace (call stack)
- `watch {expression}` - Berhenti saat nilainya berubah

> Pertimbangkan memakai mode TUI milik GDB (`gdb -tui` atau tekan `Ctrl-x a` di dalam GDB) untuk tampilan layar terbagi yang menampilkan kode sumber di samping prompt perintah.

### Record-Replay Debugging

Bug yang paling membuat frustrasi antara lain _Heisenbug_: bug yang seolah menghilang atau berubah perilaku ketika Anda mencoba mengamatinya. Race condition, bug yang bergantung pada timing, dan masalah yang hanya muncul dalam kondisi sistem tertentu termasuk kategori ini. Debugging tradisional sering tidak berguna di sini, karena menjalankan ulang program menghasilkan perilaku berbeda (misalnya, print statement bisa cukup memperlambat kode sehingga race tidak terjadi lagi).

**Record-replay debugging** mengatasinya dengan merekam eksekusi program lalu memutarnya ulang secara deterministik sebanyak yang Anda perlukan. Lebih bagus lagi, Anda bisa berjalan _mundur_ dalam eksekusi untuk menemukan tepat di mana kesalahannya mulai terjadi.

[rr](https://rr-project.org/) adalah tool ampuh untuk Linux yang merekam eksekusi program dan memutarnya ulang secara deterministik dengan kemampuan debugging lengkap. rr bekerja dengan GDB, jadi antarmukanya sudah Anda kenal.

Pemakaian dasar:

```bash
# Record a program execution
rr record ./my_program

# Replay the recording (opens GDB)
rr replay
```

Keajaibannya muncul saat replay. Karena eksekusinya deterministik, Anda bisa memakai perintah **reverse debugging**:

- `reverse-continue` (`rc`) - Berjalan mundur sampai mengenai breakpoint
- `reverse-step` (`rs`) - Mundur satu baris
- `reverse-next` (`rn`) - Mundur satu langkah, tanpa masuk ke pemanggilan fungsi
- `reverse-finish` - Berjalan mundur sampai titik masuk fungsi saat ini

Ini luar biasa ampuh untuk debugging. Misalkan program crash—alih-alih menebak letak bug dan memasang breakpoint, Anda bisa:

1. Menjalankan program sampai crash
2. Memeriksa state yang rusak
3. Memasang watchpoint pada variabel yang rusak
4. Menjalankan `reverse-continue` untuk menemukan tepat di mana variabel itu rusak

**Kapan memakai rr:**
- Flaky test yang kadang-kadang gagal
- Race condition dan bug threading
- Crash yang sulit direproduksi
- Bug apa pun yang membuat Anda berharap bisa "kembali ke masa lalu"

> Catatan: rr hanya berjalan di Linux dan memerlukan hardware performance counter. rr tidak berfungsi di VM yang tidak mengekspos counter ini, seperti sebagian besar instance AWS EC2, dan tidak mendukung akses GPU. Untuk macOS, lihat [Warpspeed](https://warpspeed.dev/).

> **rr dan konkurensi**: Karena merekam eksekusi secara deterministik, rr membuat penjadwalan thread menjadi serial. Akibatnya, sebagian race condition mungkin tidak muncul di bawah rr jika bergantung pada timing tertentu. rr tetap berguna untuk men-debug race—begitu eksekusi yang gagal berhasil direkam, Anda bisa memutarnya ulang dengan andal—tetapi bug yang muncul sesekali mungkin memerlukan beberapa kali percobaan rekam. Untuk bug yang tidak melibatkan konkurensi, rr paling bersinar: Anda selalu bisa mereproduksi eksekusi yang sama persis dan memakai reverse debugging untuk memburu penyebab kerusakan data.

## System Call Tracing

Kadang Anda perlu memahami interaksi program dengan sistem operasi. Program melakukan [system call](https://en.wikipedia.org/wiki/System_call) untuk meminta layanan dari kernel—membuka berkas, mengalokasikan memori, membuat proses, dan lainnya. Dengan melacak panggilan ini, Anda bisa mengetahui mengapa program hang, berkas apa yang coba diaksesnya, atau di mana waktunya habis untuk menunggu.

### strace (Linux) dan dtruss (macOS)

[`strace`](https://www.man7.org/linux/man-pages/man1/strace.1.html) memungkinkan Anda mengamati setiap system call yang dilakukan program:

```bash
# Trace all system calls
strace ./my_program

# Trace only file-related calls
strace -e trace=file ./my_program

# Follow child processes (important for programs that start other programs)
strace -f ./my_program

# Trace a running process
strace -p <PID>

# Show timing information
strace -T ./my_program
```

> Di macOS dan BSD, gunakan [`dtruss`](https://www.manpagez.com/man/1/dtruss/) (yang membungkus `dtrace`) untuk fungsi serupa:

> Untuk mendalami `strace`, lihat [zine strace](https://jvns.ca/strace-zine-unfolded.pdf) karya Julia Evans yang sangat bagus.

### bpftrace dan eBPF

[eBPF](https://ebpf.io/) (extended Berkeley Packet Filter) adalah teknologi Linux yang ampuh dan memungkinkan program dalam sandbox dijalankan di kernel. [`bpftrace`](https://github.com/iovisor/bpftrace) menyediakan sintaks tingkat tinggi untuk menulis program eBPF. Karena berupa program bebas yang berjalan di kernel, daya ungkapnya sangat besar (meskipun sintaksnya yang mirip awk agak kikuk). Kegunaan paling umum adalah menyelidiki system call apa saja yang dipanggil, termasuk membuat agregasi (seperti jumlah atau statistik latensi) atau memeriksa (bahkan memfilter berdasarkan) argumen system call.

```bash
# Trace file opens system-wide (prints immediately)
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_openat { printf("%s %s\n", comm, str(args->filename)); }'

# Count system calls by name (prints summary on Ctrl-C)
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_* { @[probe] = count(); }'
```

Anda juga bisa menulis program eBPF langsung dalam C dengan toolchain seperti [`bcc`](https://github.com/iovisor/bcc), yang disertai [banyak tool praktis](https://www.brendangregg.com/blog/2015-09-22/bcc-linux-4.3-tracing.html) seperti `biosnoop` untuk menampilkan distribusi latensi operasi disk atau `opensnoop` untuk menampilkan semua berkas yang dibuka.

`strace` berguna karena bisa langsung dipakai, sedangkan `bpftrace` adalah pilihan ketika Anda memerlukan overhead lebih rendah, ingin melacak fungsi kernel, perlu melakukan agregasi, dan sebagainya. Perhatikan bahwa `bpftrace` harus dijalankan sebagai `root` dan umumnya memantau seluruh kernel, bukan hanya satu proses. Untuk menargetkan program tertentu, Anda bisa memfilter berdasarkan nama perintah atau PID:

```bash
# Filter by command name (prints summary on Ctrl-C)
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_* /comm == "bash"/ { @[probe] = count(); }'

# Trace a specific command from startup using -c (cpid = child PID)
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_* /pid == cpid/ { @[probe] = count(); }' -c 'ls -la'
```

Flag `-c` menjalankan perintah yang diberikan dan mengisi `cpid` dengan PID-nya, yang berguna untuk melacak program sejak awal dijalankan. Saat perintah yang dilacak selesai, bpftrace menampilkan hasil agregasinya.

### Network Debugging

Untuk masalah jaringan, [`tcpdump`](https://www.man7.org/linux/man-pages/man1/tcpdump.1.html) dan [Wireshark](https://www.wireshark.org/) memungkinkan Anda menangkap dan menganalisis paket jaringan:

```bash
# Capture packets on port 80
sudo tcpdump -i any port 80

# Capture and save to file for Wireshark analysis
sudo tcpdump -i any -w capture.pcap
```

Untuk lalu lintas HTTPS, enkripsi membuat tcpdump kurang berguna. Tool seperti [mitmproxy](https://mitmproxy.org/) bisa berperan sebagai intercepting proxy untuk memeriksa lalu lintas terenkripsi. Developer tools di browser (tab Network) sering kali merupakan cara termudah untuk men-debug request HTTPS dari aplikasi web—data request/response yang sudah didekripsi, header, dan timing-nya semua ditampilkan.

## Memory Debugging

Bug memori—buffer overflow, use-after-free, memory leak—termasuk bug yang paling berbahaya dan sulit di-debug. Bug seperti ini sering tidak langsung menyebabkan crash, tetapi merusak memori sehingga menimbulkan masalah jauh setelahnya.

### Sanitizers

Salah satu cara menemukan bug memori adalah memakai **sanitizer**, yaitu fitur compiler yang menambahkan instrumentasi ke kode untuk mendeteksi kesalahan saat runtime. Misalnya, **AddressSanitizer (ASan)** yang banyak dipakai mendeteksi:
- Buffer overflow (stack, heap, dan global)
- Use-after-free
- Use-after-return
- Memory leak

```bash
# Compile with AddressSanitizer
gcc -fsanitize=address -g program.c -o program
./program
```

Ada berbagai sanitizer yang berguna:

- **ThreadSanitizer (TSan)**: Mendeteksi data race di kode multithread (`-fsanitize=thread`)
- **MemorySanitizer (MSan)**: Mendeteksi pembacaan memori yang belum diinisialisasi (`-fsanitize=memory`)
- **UndefinedBehaviorSanitizer (UBSan)**: Mendeteksi undefined behavior seperti integer overflow (`-fsanitize=undefined`)

Sanitizer mengharuskan kompilasi ulang, tetapi cukup cepat untuk dipakai di pipeline CI dan selama pengembangan sehari-hari.

### Valgrind: Ketika Anda Tidak Bisa Mengompilasi Ulang

[Valgrind](https://valgrind.org/) menjalankan program Anda di sesuatu yang mirip mesin virtual untuk mendeteksi kesalahan memori. Valgrind lebih lambat daripada sanitizer, tetapi tidak memerlukan kompilasi ulang:

```bash
valgrind --leak-check=full ./my_program
```

Gunakan Valgrind ketika:
- Anda tidak punya kode sumbernya
- Anda tidak bisa mengompilasi ulang (library pihak ketiga)
- Anda memerlukan tool tertentu yang tidak tersedia sebagai sanitizer

Valgrind sebenarnya adalah lingkungan eksekusi terkendali yang sangat ampuh. Kita akan menjumpainya lagi nanti di bagian profiling!

## AI untuk Debugging

Large language model ternyata menjadi asisten debugging yang sangat berguna. LLM unggul dalam tugas debugging tertentu yang melengkapi tool tradisional.

**Di mana LLM unggul:**

- **Menjelaskan pesan error yang sulit dimengerti**: Error compiler, terutama dari template C++ atau borrow checker Rust, terkenal sulit dimengerti. LLM bisa menerjemahkannya ke bahasa yang mudah dan menyarankan perbaikan.

- **Melintasi batas bahasa dan abstraksi**: Jika Anda men-debug masalah yang mencakup beberapa bahasa (misalnya bug di library C yang muncul lewat binding Python), LLM bisa membantu menelusuri lapisan-lapisannya. LLM khususnya pandai memahami batas FFI, masalah build system, dan debugging lintas bahasa (misalnya, program saya error, tetapi saya yakin penyebabnya bug di salah satu dependensi).

- **Menghubungkan gejala dengan akar masalah**: "Program saya berjalan baik, tetapi memakai memori 10x lebih banyak dari perkiraan" adalah jenis gejala samar yang bisa dibantu diselidiki LLM, dengan menyarankan kemungkinan penyebab dan apa yang perlu dicari.

- **Menganalisis crash dump dan stack trace**: Tempelkan stack trace dan tanyakan apa yang mungkin menyebabkannya.

> **Catatan tentang debug symbol**: Supaya stack trace dan debugging bermakna, pastikan binary Anda (dan library yang di-link) dikompilasi dengan debug symbol (flag `-g`). Informasi debug biasanya disimpan dalam format DWARF. Selain itu, mengompilasi dengan frame pointer (`-fno-omit-frame-pointer`) membuat stack trace lebih andal, terutama untuk tool profiling. Tanpa ini, stack trace mungkin hanya menampilkan alamat memori atau tidak lengkap. Hal ini lebih penting untuk program yang dikompilasi secara native (C++, Rust) daripada Python atau Java.

**Keterbatasan yang perlu diingat:**
- LLM bisa berhalusinasi dan memberi penjelasan yang terdengar masuk akal tetapi salah
- LLM mungkin menyarankan perbaikan yang menutupi bug, bukan memperbaikinya
- Selalu verifikasi sarannya dengan tool debugging yang sebenarnya
- LLM paling baik dipakai sebagai pelengkap pemahaman Anda atas kode, bukan penggantinya

> Ini berbeda dengan [kemampuan coding AI secara umum](/2026/development-environment/#ai-powered-development) yang dibahas di kuliah Development Environment. Di sini, kita khusus membicarakan LLM sebagai alat bantu debugging.

# Profiling

Meskipun kode Anda berfungsi sesuai harapan, itu mungkin belum cukup jika kode itu menghabiskan seluruh CPU atau memori. Kelas algoritma sering mengajarkan notasi big _O_, tetapi tidak mengajarkan cara menemukan hot spot di program. Karena [optimasi prematur adalah akar segala kejahatan](https://wiki.c2.com/?PrematureOptimization), Anda perlu mengenal profiler dan tool pemantauan. Keduanya membantu Anda memahami bagian program mana yang paling banyak memakan waktu dan/atau sumber daya, sehingga Anda bisa berfokus mengoptimalkan bagian itu.

## Mengukur Waktu

Cara paling sederhana untuk mengukur performa adalah mengukur waktu. Dalam banyak skenario, menampilkan waktu yang dihabiskan kode di antara dua titik sudah cukup.

Namun, wall clock time bisa menyesatkan karena komputer mungkin sedang menjalankan proses lain atau menunggu suatu event. Perintah `time` membedakan waktu _Real_, _User_, dan _Sys_:

- **Real** - Wall clock time dari awal sampai akhir, termasuk waktu menunggu
- **User** - Waktu CPU yang dipakai menjalankan kode pengguna
- **Sys** - Waktu CPU yang dipakai menjalankan kode kernel

```bash
$ time curl https://missing.csail.mit.edu &> /dev/null
real	0m0.272s
user	0m0.079s
sys	    0m0.028s
```

Di sini, request memakan hampir 300 milidetik (waktu real), tetapi hanya 107ms waktu CPU (user + sys). Sisanya menunggu jaringan.

## Resource Monitoring

Kadang langkah pertama untuk menganalisis performa program adalah memahami konsumsi sumber dayanya yang sebenarnya. Program sering berjalan lambat ketika kekurangan sumber daya.

- **Pemantauan Umum**: [`htop`](https://htop.dev/) adalah versi `top` yang lebih baik dan menampilkan berbagai statistik proses yang sedang berjalan. Keybind yang berguna: `<F6>` untuk mengurutkan proses, `t` untuk menampilkan hierarki pohon, `h` untuk menampilkan/menyembunyikan thread. Ada juga [`btop`](https://github.com/aristocratos/btop) yang memantau _jauh_ lebih banyak hal.

- **Operasi I/O**: [`iotop`](https://www.man7.org/linux/man-pages/man8/iotop.8.html) menampilkan informasi pemakaian I/O secara langsung.

- **Pemakaian Memori**: [`free`](https://www.man7.org/linux/man-pages/man1/free.1.html) menampilkan total memori yang bebas dan terpakai.

- **Berkas yang Terbuka**: [`lsof`](https://www.man7.org/linux/man-pages/man8/lsof.8.html) menampilkan informasi berkas yang dibuka oleh proses. Berguna untuk memeriksa proses mana yang membuka berkas tertentu.

- **Koneksi Jaringan**: [`ss`](https://www.man7.org/linux/man-pages/man8/ss.8.html) memungkinkan Anda memantau koneksi jaringan. Kegunaan yang umum adalah mencari tahu proses mana yang memakai port tertentu: `ss -tlnp | grep :8080`.

- **Pemakaian Jaringan**: [`nethogs`](https://github.com/raboof/nethogs) dan [`iftop`](https://pdw.ex-parrot.com/iftop/) adalah tool CLI interaktif yang bagus untuk memantau pemakaian jaringan per proses.

## Memvisualisasikan Data Performa

Manusia jauh lebih cepat mengenali pola di grafik daripada di tabel angka. Saat menganalisis performa, membuat plot data sering mengungkap tren, lonjakan, dan anomali yang tidak akan terlihat dari angka mentah.

**Membuat data mudah diplot**: Saat menambahkan print atau log statement untuk debugging, pertimbangkan memformat output-nya supaya mudah dibuat grafiknya nanti. Timestamp dan nilai sederhana dalam format CSV (`1705012345,42.5`) jauh lebih mudah diplot daripada kalimat. Log berstruktur JSON juga bisa di-parse dan diplot dengan mudah. Dengan kata lain, catat data Anda [secara rapi (tidy)](https://vita.had.co.nz/papers/tidy-data.pdf).

**Plot cepat dengan gnuplot**: Untuk plot sederhana dari command-line, [`gnuplot`](http://www.gnuplot.info/) bisa membuat grafik langsung dari berkas data:

```bash
# Plot a simple CSV with timestamp,value
gnuplot -e "set datafile separator ','; plot 'latency.csv' using 1:2 with lines"
```

**Eksplorasi iteratif dengan matplotlib dan ggplot2**: Untuk analisis lebih mendalam, [`matplotlib`](https://matplotlib.org/) di Python dan [`ggplot2`](https://ggplot2.tidyverse.org/) di R memungkinkan eksplorasi secara iteratif. Berbeda dengan plot sekali pakai, tool ini memungkinkan Anda memotong dan mengubah data dengan cepat untuk menguji hipotesis. Facet plot di ggplot2 sangat ampuh—Anda bisa membagi satu dataset ke beberapa subplot menurut kategori (misalnya latensi request per endpoint atau per waktu dalam sehari) untuk memunculkan pola yang tidak akan terlihat dengan cara lain.

**Contoh kegunaan:**
- Plot latensi request dari waktu ke waktu mengungkap perlambatan berkala (garbage collection, cron job, pola lalu lintas) yang tersamarkan oleh angka persentil mentah
- Visualisasi waktu penyisipan pada struktur data yang terus membesar bisa mengungkap masalah kompleksitas algoritma—plot penyisipan vector menunjukkan lonjakan khas setiap kali ukuran array di baliknya digandakan
- Memecah metrik berdasarkan dimensi berbeda (jenis request, kelompok pengguna, server) sering mengungkap bahwa masalah "seluruh sistem" sebenarnya hanya terjadi di satu kategori

## CPU Profilers

Ketika orang menyebut _profiler_, yang dimaksud biasanya _CPU profiler_. Ada dua jenis utama:

- **Tracing profiler** mencatat setiap pemanggilan fungsi yang dilakukan program
- **Sampling profiler** memeriksa program secara berkala (umumnya setiap milidetik) dan mencatat stack-nya

Sampling profiler punya overhead lebih rendah dan umumnya lebih disukai untuk pemakaian di production.

### perf: Sampling Profiler

[`perf`](https://www.man7.org/linux/man-pages/man1/perf.1.html) adalah profiler standar Linux. Tool ini bisa melakukan profiling pada program apa pun tanpa kompilasi ulang:

`perf stat` memberi gambaran cepat tentang ke mana waktu dihabiskan:

```bash
$ perf stat ./slow_program

 Performance counter stats for './slow_program':

         3,210.45 msec task-clock                #    0.998 CPUs utilized
               12      context-switches          #    3.738 /sec
                0      cpu-migrations            #    0.000 /sec
              156      page-faults               #   48.587 /sec
   12,345,678,901      cycles                    #    3.845 GHz
    9,876,543,210      instructions              #    0.80  insn per cycle
    1,234,567,890      branches                  #  384.532 M/sec
       12,345,678      branch-misses             #    1.00% of all branches
```

Output profiler untuk program dunia nyata memuat banyak sekali informasi. Manusia adalah makhluk visual dan sangat payah membaca angka dalam jumlah besar. [Flame graph](https://www.brendangregg.com/flamegraphs.html) adalah visualisasi yang membuat data profiling jauh lebih mudah dipahami.

Flame graph menampilkan hierarki pemanggilan fungsi di sumbu Y dan waktu secara proporsional di sumbu X. Flame graph bersifat interaktif—Anda bisa mengklik untuk memperbesar bagian tertentu dari program.

[![FlameGraph](https://www.brendangregg.com/FlameGraphs/cpu-bash-flamegraph.svg)](https://www.brendangregg.com/FlameGraphs/cpu-bash-flamegraph.svg)

Untuk membuat flame graph dari data `perf`:

```bash
# Record profile
perf record -g ./my_program

# Generate flame graph (requires flamegraph scripts)
perf script | stackcollapse-perf.pl | flamegraph.pl > flamegraph.svg
```

> Pertimbangkan [Speedscope](https://www.speedscope.app/) untuk penampil flame graph interaktif berbasis web, atau [Perfetto](https://perfetto.dev/) untuk analisis menyeluruh di tingkat sistem.

### Callgrind dari Valgrind: Tracing Profiler

[`callgrind`](https://valgrind.org/docs/manual/cl-manual.html) adalah tool profiling yang mencatat riwayat pemanggilan dan jumlah instruksi program Anda. Berbeda dengan sampling profiler, callgrind memberi jumlah pemanggilan yang tepat dan bisa menunjukkan hubungan antara caller dan callee:

```bash
# Run with callgrind
valgrind --tool=callgrind ./my_program

# Analyze with callgrind_annotate (text) or kcachegrind (GUI)
callgrind_annotate callgrind.out.<pid>
kcachegrind callgrind.out.<pid>
```

Callgrind lebih lambat daripada sampling profiler, tetapi memberi jumlah pemanggilan yang presisi dan secara opsional bisa menyimulasikan perilaku cache (dengan `--cache-sim=yes`) jika Anda memerlukan informasi itu.

> Bahasa tertentu mungkin punya profiler yang lebih khusus. Misalnya, Python punya [`cProfile`](https://docs.python.org/3/library/profile.html) dan [`py-spy`](https://github.com/benfred/py-spy), Go punya [`go tool pprof`](https://pkg.go.dev/cmd/pprof), dan Rust punya [`cargo-flamegraph`](https://github.com/flamegraph-rs/flamegraph) (yang sebenarnya bisa dipakai untuk program terkompilasi apa pun!).

## Memory Profilers

Memory profiler membantu Anda memahami pemakaian memori program dari waktu ke waktu dan menemukan memory leak.

### Massif dari Valgrind

[`massif`](https://valgrind.org/docs/manual/ms-manual.html) melakukan profiling pada pemakaian memori heap:

```bash
valgrind --tool=massif ./my_program
ms_print massif.out.<pid>
```

Hasilnya menunjukkan pemakaian heap dari waktu ke waktu, sehingga membantu menemukan memory leak dan alokasi berlebihan.

> Untuk Python, [`memory-profiler`](https://pypi.org/project/memory-profiler/) memberi informasi pemakaian memori baris demi baris.

## Benchmarking

Ketika perlu membandingkan performa beberapa implementasi atau tool, [`hyperfine`](https://github.com/sharkdp/hyperfine) sangat bagus untuk mem-benchmark program command-line:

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

> Untuk pengembangan web, developer tools di browser punya profiler yang sangat bagus. Lihat dokumentasi [Firefox Profiler](https://profiler.firefox.com/docs/) dan [Chrome DevTools](https://developers.google.com/web/tools/chrome-devtools/rendering-tools).

# Latihan

## Debugging

1. **Debug algoritma pengurutan**: Pseudocode berikut mengimplementasikan merge sort, tetapi mengandung bug. Implementasikan dalam bahasa pilihan Anda, lalu gunakan debugger (gdb, lldb, pdb, atau debugger di IDE) untuk menemukan dan memperbaiki bug-nya.

   ```
   function merge_sort(arr):
       if length(arr) <= 1:
           return arr
       mid = length(arr) / 2
       left = merge_sort(arr[0..mid])
       right = merge_sort(arr[mid..end])
       return merge(left, right)

   function merge(left, right):
       result = []
       i = 0, j = 0
       while i < length(left) AND j < length(right):
           if left[i] <= right[j]:
               append result, left[i]
               i = i + 1
           else:
               append result, right[i]
               j = j + 1
       append remaining elements from left and right
       return result
   ```

   Data uji: `merge_sort([3, 1, 4, 1, 5, 9, 2, 6])` harus mengembalikan `[1, 1, 2, 3, 4, 5, 6, 9]`. Gunakan breakpoint dan jalankan fungsi merge langkah demi langkah untuk menemukan di mana elemen yang salah dipilih.

1. Pasang [`rr`](https://rr-project.org/) dan gunakan reverse debugging untuk menemukan bug yang merusak data. Simpan program ini sebagai `corruption.c`:

   ```c
   #include <stdio.h>

   typedef struct {
       int id;
       int scores[3];
   } Student;

   Student students[2];

   void init() {
       students[0].id = 1001;
       students[0].scores[0] = 85;
       students[0].scores[1] = 92;
       students[0].scores[2] = 78;

       students[1].id = 1002;
       students[1].scores[0] = 90;
       students[1].scores[1] = 88;
       students[1].scores[2] = 95;
   }

   void curve_scores(int student_idx, int curve) {
       for (int i = 0; i < 4; i++) {
           students[student_idx].scores[i] += curve;
       }
   }

   int main() {
       init();
       printf("=== Initial state ===\n");
       printf("Student 0: id=%d\n", students[0].id);
       printf("Student 1: id=%d\n", students[1].id);

       curve_scores(0, 5);

       printf("\n=== After curving ===\n");
       printf("Student 0: id=%d\n", students[0].id);
       printf("Student 1: id=%d\n", students[1].id);

       if (students[1].id != 1002) {
           printf("\nERROR: Student 1's ID was corrupted! Expected 1002, got %d\n",
                  students[1].id);
           return 1;
       }
       return 0;
   }
   ```

   Kompilasi dengan `gcc -g corruption.c -o corruption`, lalu jalankan. ID milik student 1 rusak, padahal kerusakannya terjadi di fungsi yang hanya menyentuh student 0. Gunakan `rr record ./corruption` dan `rr replay` untuk menemukan penyebabnya. Pasang watchpoint pada `students[1].id`, lalu gunakan `reverse-continue` setelah kerusakan terjadi untuk menemukan tepat baris kode mana yang menimpanya.

1. Debug kesalahan memori dengan AddressSanitizer. Simpan ini sebagai `uaf.c`:

   ```c
   #include <stdlib.h>
   #include <string.h>
   #include <stdio.h>

   int main() {
       char *greeting = malloc(32);
       strcpy(greeting, "Hello, world!");
       printf("%s\n", greeting);

       free(greeting);

       greeting[0] = 'J';
       printf("%s\n", greeting);

       return 0;
   }
   ```

   Pertama, kompilasi dan jalankan tanpa sanitizer: `gcc uaf.c -o uaf && ./uaf`. Program mungkin tampak berjalan baik. Sekarang kompilasi dengan AddressSanitizer: `gcc -fsanitize=address -g uaf.c -o uaf && ./uaf`. Baca laporan error-nya. Bug apa yang ditemukan ASan? Perbaiki masalah itu.

1. Gunakan `strace` (Linux) atau `dtruss` (macOS) untuk melacak system call yang dilakukan perintah seperti `ls -l`. System call apa saja yang dilakukannya? Coba lacak program yang lebih kompleks dan lihat berkas apa saja yang dibukanya.

1. Gunakan LLM untuk membantu men-debug pesan error yang sulit dimengerti. Coba salin error compiler (terutama dari template C++ atau Rust) lalu minta penjelasan dan perbaikannya. Coba juga masukkan sebagian output `strace` atau address sanitizer.

## Profiling

1. Gunakan `perf stat` untuk memperoleh statistik performa dasar dari program pilihan Anda. Apa arti masing-masing counter?

1. Lakukan profiling dengan `perf record`. Simpan ini sebagai `slow.c`:

   ```c
   #include <math.h>
   #include <stdio.h>

   double slow_computation(int n) {
       double result = 0;
       for (int i = 0; i < n; i++) {
           for (int j = 0; j < 1000; j++) {
               result += sin(i * j) * cos(i + j);
           }
       }
       return result;
   }

   int main() {
       double r = 0;
       for (int i = 0; i < 100; i++) {
           r += slow_computation(1000);
       }
       printf("Result: %f\n", r);
       return 0;
   }
   ```

   Kompilasi dengan debug symbol: `gcc -g -O2 slow.c -o slow -lm`. Jalankan `perf record -g ./slow`, lalu `perf report` untuk melihat ke mana waktu dihabiskan. Coba buat flame graph dengan skrip flamegraph.

1. Gunakan `hyperfine` untuk mem-benchmark dua implementasi berbeda dari tugas yang sama (misalnya `find` vs `fd`, `grep` vs `ripgrep`, atau dua versi kode Anda sendiri).

1. Gunakan `htop` untuk memantau sistem sambil menjalankan program yang boros sumber daya. Coba gunakan `taskset` untuk membatasi CPU yang bisa dipakai sebuah proses: `taskset --cpu-list 0,2 stress -c 3`. Mengapa `stress` tidak memakai tiga CPU?

1. Masalah yang umum: port yang ingin Anda pakai untuk listen sudah dipakai proses lain. Pelajari cara menemukan proses itu: pertama, jalankan `python -m http.server 4444` untuk memulai web server minimal di port 4444. Di terminal lain, jalankan `ss -tlnp | grep 4444` untuk menemukan prosesnya. Hentikan dengan `kill <PID>`.
