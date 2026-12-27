---
layout: lecture-id
title: "Introspeksi Program"
presenter: Anish
date: 2019-01-29
order: 1
video:
  aspect: 62.5
  id: 74MhV-7hYzg
lang: id
permalink: /id/2019/program-introspection/
---

# Debugging

Saat printf-debugging tidak lagi memadai: gunakan debugger.

Debugger memungkinkan Anda berinteraksi dengan eksekusi sebuah program, sehingga Anda bisa melakukan hal seperti:

- menghentikan eksekusi program saat mencapai baris tertentu
- menjalankan program langkah demi langkah
- memeriksa nilai variabel
- dan banyak fitur yang lebih canggih

## GDB/LLDB

[GDB](https://www.gnu.org/software/gdb/) dan [LLDB](https://lldb.llvm.org/).
Mendukung banyak bahasa mirip C.

Mari lihat [example.c](/2019/files/example.c). Kompilasi dengan flag debug:
`gcc -g -o example example.c`.

Buka GDB:

`gdb example`

Beberapa perintah:

- `run`
- `b {name of function}` - memasang breakpoint
- `b {file}:{line}` - memasang breakpoint
- `c` - continue
- `step` / `next` / `finish` - step in / step over / step out
- `p {variable}` - menampilkan nilai variabel
- `watch {expression}` - memasang watchpoint yang terpicu saat nilai ekspresi berubah
- `rwatch {expression}` - memasang watchpoint yang terpicu saat nilainya dibaca
- `layout`

## PDB

[PDB](https://docs.python.org/3/library/pdb.html) adalah debugger Python.

Sisipkan `import pdb; pdb.set_trace()` di tempat Anda ingin masuk ke PDB, yang pada dasarnya adalah gabungan debugger (seperti GDB) dan shell Python.

## Developer Tool web browser

Contoh debugger lain, kali ini dengan antarmuka grafis.

# strace

Mengamati system call yang dilakukan program: `strace {program}`.

# Profiling

Jenis profiling: CPU, memori, dan sebagainya.

Profiler paling sederhana: `time`.

## Go

Menjalankan kode pengujian dengan profiler CPU: `go test -cpuprofile=cpu.out`

Menganalisis profil: `go tool pprof -web cpu.out`

Menjalankan kode pengujian dengan profiler memori: `go test -memprofile=mem.out`

Menganalisis profil: `go tool pprof -web mem.out`

## Perf

Statistik performa dasar: `perf stat {command}`

Menjalankan program dengan profiler: `perf record {command}`

Menganalisis profil: `perf report`
