---
layout: page
lang: id
title: Tentang Repository
permalink: /id/repository/
---

# The Missing Semester of Your CS Education

[![Build Status](https://github.com/missing-semester/missing-semester/actions/workflows/build.yml/badge.svg)](https://github.com/missing-semester/missing-semester/actions/workflows/build.yml) [![Links Status](https://github.com/missing-semester/missing-semester/actions/workflows/links.yml/badge.svg)](https://github.com/missing-semester/missing-semester/actions/workflows/links.yml)

Situs web untuk [The Missing Semester of Your CS Education](https://missing.csail.mit.edu/)!

Kontribusi sangat diterima! Jika Anda punya suntingan atau konten baru, silakan buka issue atau kirimkan pull request.

## Pengembangan

Untuk mem-build dan melihat situs secara lokal, jalankan:

```bash
bundle exec jekyll serve -w
```

Jika Anda lebih suka mengembangkan situs di container Docker (misalnya supaya tidak perlu memasang Ruby dan dependensinya di mesin host), jalankan:

```bash
docker compose up --build
```

Lalu buka <http://localhost:4000> di mesin host Anda untuk melihat situsnya. Jekyll akan mem-build ulang situs setiap kali Anda mengubah berkas.

## Lisensi

Semua konten kursus ini, termasuk kode sumber situs web, catatan kuliah, latihan, dan video kuliah, dilisensikan di bawah [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Informasi lebih lanjut tentang kontribusi dan terjemahan ada [di sini](https://missing.csail.mit.edu/license).

---

> **Catatan penerjemah — 2026-11-18:** Berkas ini adalah terjemahan README repositori untuk pembaca berbahasa Indonesia. README asli berbahasa Inggris di akar repositori tetap tidak berubah. Terjemahan ini disiapkan oleh penerjemah AI (Hermes) dan menunggu peninjauan; tidak ada klaim peninjauan manusia. Hak cipta dan lisensi konten asli tetap milik The Missing Semester of Your CS Education, MIT, dengan lisensi CC BY-NC-SA 4.0.
