---
layout: lecture-id
title: "Agentic Coding"
description: >
  Pelajari cara memakai AI coding agent secara efektif untuk tugas pengembangan software.
thumbnail: /static/assets/thumbnails/2026/lec7.png
date: 2026-01-21
ready: true
video:
  aspect: 56.25
  id: sTdz6PZoAnw
lang: id
permalink: /id/2026/agentic-coding/
---

Coding agent adalah model AI percakapan yang punya akses ke tool, misalnya untuk membaca/menulis berkas, mencari di web, dan menjalankan perintah shell. Agent ini berada di IDE atau di tool command-line maupun GUI tersendiri. Coding agent sangat otonom dan canggih, sehingga bisa dipakai untuk beragam kebutuhan.

Kuliah ini melanjutkan materi pengembangan berbasis AI dari kuliah [Development Environment dan Tool](/2026/development-environment/). Sebagai demo singkat, mari melanjutkan contoh dari bagian [pengembangan berbasis AI](/2026/development-environment/#ai-powered-development):

```python
from urllib.request import urlopen

def download_contents(url: str) -> str:
    with urlopen(url) as response:
        return response.read().decode('utf-8')

def extract(content: str) -> list[str]:
    import re
    pattern = r'\[.*?\]\((.*?)\)'
    return re.findall(pattern, content)

print(extract(download_contents("https://raw.githubusercontent.com/missing-semester/missing-semester/refs/heads/master/_2026/development-environment.md")))
```

Kita bisa memberi coding agent tugas berikut:

```
Turn this into a proper command-line program, with argparse for argument parsing. Add type annotations, and make sure the program passes type checking.
```

Agent akan membaca berkas itu untuk memahaminya, melakukan beberapa pengeditan, lalu menjalankan type checker untuk memastikan type annotation-nya benar. Jika kesalahannya membuat type checking gagal, agent kemungkinan akan memperbaikinya lalu mencoba lagi, meskipun untuk tugas sesederhana ini hal itu kecil kemungkinannya. Karena coding agent punya akses ke tool yang mungkin berbahaya, secara default agent harness meminta konfirmasi pengguna untuk setiap pemanggilan tool.

> Jika coding agent melakukan kesalahan --- misalnya, binary `mypy` tersedia langsung di `$PATH` tetapi agent mencoba memanggil `python -m mypy` --- Anda bisa memberinya masukan teks supaya kembali ke arah yang benar.

Coding agent mendukung interaksi beberapa giliran, jadi Anda bisa menyempurnakan pekerjaan lewat percakapan bolak-balik. Anda bahkan bisa menyela agent jika arahnya keliru. Salah satu model mental yang membantu adalah membayangkan diri sebagai manajer seorang pemagang: pemagang mengerjakan detail-detailnya, tetapi memerlukan arahan, dan sesekali melakukan hal yang salah sehingga perlu dikoreksi.

> Untuk demo yang lebih jelas, coba lanjutkan percakapan dengan meminta agent menjalankan skrip yang dihasilkan. Amati output-nya, lalu coba minta perubahan (misalnya, hanya menyertakan URL absolut).

<a id="how-ai-models-and-agents-work"></a>
# Cara kerja model AI dan agent

Penjelasan lengkap tentang cara kerja [large language model (LLM)](https://en.wikipedia.org/wiki/Large_language_model) modern dan infrastruktur seperti agent harness berada di luar cakupan kursus ini. Namun, pemahaman umum tentang beberapa gagasan utamanya berguna untuk _memakai_ teknologi mutakhir ini secara efektif dan memahami keterbatasannya.

LLM bisa dipandang sebagai pemodelan distribusi probabilitas string completion (output) jika diberikan string prompt (input). Inferensi LLM (yang terjadi ketika Anda, misalnya, mengirim pertanyaan ke aplikasi chat) mengambil _sampel_ dari distribusi probabilitas ini. LLM punya _context window_ yang tetap, yaitu panjang maksimum string input dan output.

{% comment %}
> In mathematical notation, the LLM models the probability distribution $\pi_\theta$ of completions $y$ conditioned on prompts $x$, and we sample from this distribution: $\hat{y} \sim \pi_\theta(\cdot \mid x)$.
{% endcomment %}

Tool AI seperti chat dan coding agent dibangun di atas primitif ini. Untuk interaksi beberapa giliran, aplikasi chat dan agent memakai penanda giliran dan mengirimkan seluruh riwayat percakapan sebagai string prompt setiap kali ada prompt pengguna baru, sehingga inferensi LLM dijalankan sekali per prompt pengguna. Pada agent yang bisa memanggil tool, harness menafsirkan output LLM tertentu sebagai permintaan untuk memanggil tool, lalu mengirimkan hasilnya kembali ke model sebagai bagian dari string prompt (jadi inferensi LLM dijalankan lagi setiap ada pemanggilan/respons tool). Konsep inti agent seperti ini bisa [diimplementasikan dalam 200 baris kode](https://www.mihaileric.com/The-Emperor-Has-No-Clothes/).

## Privasi

Dalam konfigurasi standarnya, sebagian besar tool coding AI mengirim banyak data Anda ke cloud. Kadang harness berjalan secara lokal sementara inferensi LLM berjalan di cloud; kadang lebih banyak lagi bagian software yang berjalan di cloud (sehingga, misalnya, penyedia layanan pada praktiknya bisa memperoleh salinan seluruh repository Anda serta semua interaksi Anda dengan tool AI itu).

Ada tool coding AI open-source dan LLM open-source yang cukup bagus (meskipun belum sebagus model proprietary). Namun, saat ini, bagi sebagian besar pengguna, menjalankan LLM terbuka paling mutakhir secara lokal tidak memungkinkan karena keterbatasan hardware.

# Contoh Penggunaan

Coding agent bisa membantu beragam tugas. Beberapa contohnya:

- **Mengimplementasikan fitur baru.** Seperti pada contoh di atas, Anda bisa meminta coding agent mengimplementasikan sebuah fitur. Memberikan spesifikasi yang baik saat ini masih lebih merupakan seni daripada sains; input untuk agent harus cukup deskriptif supaya agent melakukan yang Anda inginkan (setidaknya menuju arah yang benar sehingga bisa disempurnakan), tetapi tidak terlalu rinci sampai Anda mengerjakan terlalu banyak sendiri. Test-driven development bisa sangat efektif: tulis test (atau minta bantuan coding agent menulisnya), periksa apakah test itu benar-benar mencerminkan keinginan Anda, lalu minta coding agent mengimplementasikan fiturnya. Model terus membaik, jadi intuisi Anda tentang kemampuan model perlu terus diperbarui.
    > Kami memakai Claude Code untuk [mengimplementasikan](https://github.com/missing-semester/missing-semester/pull/345) sidenote bergaya Tufte ini.
{%- comment %}
No need to demo this, since the intro of a lecture was a small demo of adding a new feature.
{% endcomment %}
- **Memperbaiki error.** Jika ada error dari compiler, linter, type checker, atau test, Anda bisa meminta agent memperbaikinya, misalnya dengan prompt seperti "fix the issues with mypy". Coding model sangat efektif jika berada dalam feedback loop, jadi usahakan supaya model bisa langsung menjalankan pemeriksaan yang gagal, sehingga bisa mengulang secara otonom. Jika tidak praktis, Anda bisa memberi model umpan balik secara manual.
    > Pada commit [f552b55](https://github.com/missing-semester/missing-semester/commit/f552b5523462b22b8893a8404d2110c4e59613dd) di repo missing-semester, kami memberi Claude Code prompt "Review the agentic coding lecture for typos and grammatical issues", lalu memintanya memperbaiki masalah yang ditemukan. Perbaikannya di-commit di [f1e1c41](https://github.com/missing-semester/missing-semester/commit/f1e1c417adba6b4149f7eef91ff5624de40dc637).
{%- comment %}
Demo a coding agent fixing the bug in https://github.com/anishathalye/dotbot/commit/cef40c902ef0f52f484153413142b5154bbc5e99.

Write the failing tests to demo the bug, and then ask the agent to fix. Prepped in branch demo-bugfix.

Can run the failing test with:

    hatch test tests/test_cli.py::test_issue_357

Can prompt coding agent with:

    There is a bug I wrote a failing test for, you can repro it with `hatch test tests/test_cli.py::test_issue_357`. Fix the bug.

Get it to commit the changes.
{% endcomment %}
- **Refactoring.** Anda bisa memakai coding agent untuk me-refactor kode dengan berbagai cara, dari tugas sederhana seperti mengganti nama method (refactoring jenis ini juga didukung oleh [code intelligence](/2026/development-environment/#code-intelligence-and-language-servers)) hingga tugas yang lebih kompleks seperti memisahkan fungsionalitas ke module tersendiri.
    > Kami memakai Claude Code untuk [memisahkan](https://github.com/missing-semester/missing-semester/pull/344) agentic coding menjadi kuliah tersendiri.
{%- comment %}
Show usage in Missing Semester, point out that the agent did make some mistakes.
{% endcomment %}
- **Code review.** Anda bisa meminta coding agent me-review kode. Arahannya bisa sederhana, misalnya "review my latest changes that are not yet committed". Jika Anda ingin me-review sebuah pull request dan coding agent Anda mendukung web fetch, atau tool command-line seperti [GitHub CLI](https://cli.github.com/) sudah terpasang, Anda bahkan mungkin bisa meminta "Review the pull request {link}" dan selebihnya diurus oleh agent.
{%- comment %}
In Porcupine repo, prompt agent with:

    Review this PR: https://github.com/anishathalye/porcupine/pull/39
{% endcomment %}
- **Memahami kode.** Anda bisa bertanya kepada coding agent tentang sebuah codebase, yang sangat membantu saat onboarding.
{%- comment %}
Some prompts to try in the missing-semester repo:

    How do I run this site locally?

    How are the social preview cards implemented?
{% endcomment %}
- **Sebagai shell.** Anda bisa meminta coding agent memakai tool tertentu untuk menyelesaikan tugas, sehingga perintah shell bisa dijalankan dengan bahasa alami, misalnya "use the find command to find all files older than 30 days" atau "use mogrify to resize all the jpgs to 50% of their original size".
{%- comment %}
In Dotbot repo, prompt agent with:

    Use the ag command to find all Python renaming imports
{% endcomment %}
- **Vibe coding.** Kemampuan agent sudah cukup tinggi sehingga sebagian aplikasi bisa Anda implementasikan tanpa menulis satu baris kode pun sendiri.
    > [Ini contoh](https://github.com/cleanlab/office-presence-dashboard) proyek nyata yang di-vibe-code oleh salah satu pengajar.
{%- comment %}
In missing-semester repo, prompt agent with:

    Make this site look retro.
{% endcomment %}

# Agent tingkat lanjut

Berikut gambaran singkat beberapa pola pemakaian dan kemampuan coding agent yang lebih lanjut.

- **Prompt yang bisa dipakai ulang.** Buat prompt atau template yang bisa dipakai ulang. Misalnya, Anda bisa menulis prompt terperinci untuk melakukan code review dengan cara tertentu, lalu menyimpannya supaya bisa dipakai lagi.
    > Tool agent berkembang cepat. Di beberapa tool, prompt yang bisa dipakai ulang sebagai fitur tersendiri sudah tidak disarankan. Misalnya, di Codex dan Claude Code, fitur itu sudah [digantikan](https://developers.openai.com/codex/custom-prompts) oleh [skill](https://code.claude.com/docs/en/skills).
- **Agent paralel.** Coding agent bisa lambat: setelah diberi prompt, agent bisa mengerjakan sebuah masalah selama puluhan menit. Anda bisa menjalankan beberapa salinan agent sekaligus, baik untuk tugas yang sama (LLM bersifat stokastik, jadi menjalankan hal yang sama beberapa kali dan mengambil solusi terbaik bisa membantu) maupun tugas yang berbeda (misalnya mengimplementasikan dua fitur yang tidak tumpang tindih). Supaya perubahan dari agent yang berbeda tidak saling mengganggu, Anda bisa memakai [git worktree](https://git-scm.com/docs/git-worktree), yang kami bahas di kuliah [version control](/2026/version-control/).
- **MCP.** MCP, singkatan dari _Model Context Protocol_, adalah protokol terbuka untuk menghubungkan coding agent dengan tool. Misalnya, [server MCP Notion](https://github.com/makenotion/notion-mcp-server) ini memungkinkan agent membaca/menulis dokumen Notion, sehingga Anda bisa meminta hal seperti "read the spec linked in {Notion doc}, draft an implementation plan as a new page in Notion, and then implement a prototype". Untuk menemukan MCP, Anda bisa memakai direktori seperti [Pulse](https://www.pulsemcp.com/servers) dan [Glama](https://glama.ai/mcp/servers).
- **Pengelolaan context.** Seperti disebutkan [di atas](#how-ai-models-and-agents-work), LLM yang mendasari coding agent punya _context window_ terbatas. Supaya coding agent efektif, context harus dimanfaatkan dengan baik. Pastikan agent punya akses ke informasi yang diperlukannya, tetapi hindari context yang tidak perlu supaya context window tidak meluap atau performa model tidak menurun (yang cenderung terjadi saat ukuran context bertambah, meskipun belum meluap). Agent harness otomatis menyediakan dan, sampai batas tertentu, mengelola context, tetapi banyak kendali diserahkan kepada pengguna.
    - **Mengosongkan context window.** Ini kendali paling dasar: coding agent mendukung pengosongan context window (memulai percakapan baru), dan sebaiknya ini dilakukan untuk pertanyaan yang tidak berkaitan.
    - **Memutar balik percakapan.** Beberapa coding agent mendukung pembatalan langkah dalam riwayat percakapan. Dalam situasi ketika "undo" lebih masuk akal daripada mengirim pesan lanjutan untuk mengubah arah agent, cara ini mengelola context dengan lebih efektif.
{%- comment %}
Make up a quick demo.
{% endcomment %}
    - **Compaction.** Supaya percakapan bisa berlangsung tanpa batas panjang, coding agent mendukung _compaction_ context: jika riwayat percakapan terlalu panjang, agent otomatis memanggil LLM untuk merangkum bagian awal percakapan, lalu mengganti riwayat itu dengan rangkumannya. Beberapa agent membiarkan pengguna menjalankan compaction kapan pun diinginkan.
{%- comment %}
Show `/compact` in Claude Code, show full summary.
{% endcomment %}
    - **llms.txt.** Berkas `/llms.txt` adalah lokasi [standar](https://llmstxt.org/) yang diusulkan untuk dokumen yang ditujukan bagi LLM saat inferensi. Produk (misalnya [cursor.com/llms.txt](https://cursor.com/llms.txt)), library (misalnya [ai.pydantic.dev/llms.txt](https://ai.pydantic.dev/llms.txt)), dan API (misalnya [apify.com/llms.txt](https://apify.com/llms.txt)) mungkin punya berkas `llms.txt` yang berguna untuk pengembangan. Dokumen seperti ini memuat lebih banyak informasi per token, sehingga lebih hemat context daripada meminta coding agent mengambil dan membaca halaman HTML. Dokumentasi eksternal berguna ketika coding agent tidak punya pengetahuan bawaan tentang dependensi yang ingin Anda pakai (misalnya karena dirilis setelah knowledge cutoff LLM).
{%- comment %}
Side-by-side comparison in an empty repo (on Desktop or some other self-contained place, with `git init` run in it):

    Write a single-file Python program example in demo.py using semlib to sort "Ilya Sutskever", "Soumith Chintala", and "Donald Knuth" in terms of their fame as AI researchers.

    Write a single-file Python program example in demo.py using semlib to sort "Ilya Sutskever", "Soumith Chintala", and "Donald Knuth" in terms of their fame as AI researchers. See https://semlib.anish.io/llms.txt. Follow links to Markdown versions of any pages linked in llms.txt files.

Not sure why the agent doesn't do this by default. You'd probably put that last sentence in a CLAUDE.md file.
{% endcomment %}
    - **AGENTS.md.** Sebagian besar coding agent mendukung [AGENTS.md](https://agents.md/) atau yang serupa (misalnya, Claude Code mencari `CLAUDE.md`) sebagai README untuk coding agent. Saat dimulai, agent mengisi context dengan seluruh isi `AGENTS.md`. Anda bisa memakainya untuk memberi arahan yang berlaku di semua sesi (misalnya, selalu jalankan type-checker setelah mengubah kode, cara menjalankan unit test, atau tautan ke dokumentasi pihak ketiga yang bisa ditelusuri agent). Beberapa coding agent bisa membuat berkas ini secara otomatis (misalnya perintah `/init` di Claude Code). Lihat contoh nyata `AGENTS.md` [di sini](https://github.com/pydantic/pydantic-ai/blob/main/CLAUDE.md).
{%- comment %}
Dotbot example, CLAUDE.md that includes @DEVELOPMENT.md and says to always run the type checker and code formatter after making any changes to Python code.

Example prompt, off of master:

    Remove the "--version" command-line flag.

This is something that'll be fast, for demonstration purposes.
{% endcomment %}
    - **Skill.** Isi `AGENTS.md` selalu dimuat seluruhnya ke context window agent. _Skill_ menambahkan satu tingkat perantara supaya context tidak membengkak: Anda memberi agent daftar skill beserta deskripsinya, dan agent bisa "membuka" sebuah skill (memuatnya ke context window) saat diperlukan.
    - **Subagent.** Beberapa coding agent memungkinkan Anda mendefinisikan subagent, yaitu agent untuk alur kerja khusus suatu tugas. Coding agent tingkat atas bisa memanggil subagent untuk menyelesaikan tugas tertentu, sehingga keduanya bisa mengelola context dengan lebih efektif. Context agent tingkat atas tidak dipenuhi semua yang dilihat subagent, dan subagent hanya mendapat context yang diperlukan untuk tugasnya. Sebagai contoh, beberapa coding agent mengimplementasikan riset web sebagai subagent: agent tingkat atas mengajukan pertanyaan kepada subagent, lalu subagent menjalankan pencarian web, mengambil halaman-halamannya, menganalisisnya, dan memberikan jawaban. Dengan begitu, context agent tingkat atas tidak dipenuhi isi lengkap semua halaman web itu, dan context subagent tidak memuat sisa riwayat percakapan agent tingkat atas.

Untuk banyak fitur lanjutan yang mengharuskan penulisan prompt (misalnya skill atau subagent), Anda bisa memakai LLM untuk memulainya. Beberapa coding agent bahkan punya dukungan bawaan untuk ini. Misalnya, Claude Code bisa membuat subagent dari prompt singkat (panggil `/agents` lalu buat agent baru). Coba buat subagent dengan prompt ini:

```
A Python code checking agent that uses `mypy` and `ruff` to type-check, lint, and format *check* any files that have been modified from the last git commit.
```

Setelah itu, Anda bisa memakai agent tingkat atas untuk memanggil subagent secara eksplisit dengan pesan seperti "use the code checker subagent". Anda mungkin juga bisa membuat agent tingkat atas memanggil subagent secara otomatis saat sesuai, misalnya setelah mengubah berkas Python apa pun.

# Hal yang perlu diwaspadai

Tool AI bisa membuat kesalahan. Tool ini dibangun di atas LLM, yang hanyalah model probabilistik untuk memprediksi token berikutnya. LLM tidak "cerdas" seperti manusia. Periksa kebenaran output AI dan bug keamanannya. Kadang memverifikasi kode lebih sulit daripada menulisnya sendiri; untuk kode yang kritis, pertimbangkan menulisnya dengan tangan. AI bisa tersesat terlalu jauh dan bersikeras meyakinkan Anda bahwa ia benar; waspadai debugging yang berputar-putar. Jangan jadikan AI sebagai tongkat penyangga, dan waspadai ketergantungan berlebihan atau pemahaman yang dangkal. Masih ada banyak sekali jenis tugas pemrograman yang belum mampu dilakukan AI. Computational thinking tetap berharga.

# Software yang disarankan

Banyak IDE / ekstensi coding AI menyertakan coding agent (lihat rekomendasi di [kuliah development environment](/2026/development-environment/)). Coding agent populer lainnya antara lain [Claude Code](https://www.claude.com/product/claude-code) dari Anthropic, [Codex](https://openai.com/codex/) dari OpenAI, dan agent open-source seperti [opencode](https://github.com/anomalyco/opencode).

# Latihan

1. Bandingkan pengalaman coding dengan tangan, memakai autocomplete AI, inline chat, dan agent dengan mengerjakan tugas pemrograman yang sama empat kali. Kandidat terbaiknya adalah fitur kecil dari proyek yang sedang Anda kerjakan. Jika mencari ide lain, Anda bisa mengerjakan tugas bergaya "good first issue" di proyek open-source di GitHub, atau soal [Advent of Code](https://adventofcode.com/) atau [LeetCode](https://leetcode.com/).
1. Gunakan AI coding agent untuk menelusuri codebase yang belum Anda kenal. Paling baik jika Anda memang ingin men-debug atau menambahkan fitur di proyek yang Anda pedulikan. Jika tidak ada yang terpikir, coba gunakan agent AI untuk memahami cara kerja fitur terkait keamanan di agent [opencode](https://github.com/anomalyco/opencode).
1. Vibe code sebuah aplikasi kecil dari nol. Jangan menulis satu baris kode pun dengan tangan.
1. Untuk coding agent pilihan Anda, buat dan uji sebuah `AGENTS.md` (atau padanannya di agent itu, seperti `CLAUDE.md`), sebuah skill (misalnya [skill di Claude Code](https://code.claude.com/docs/en/skills) atau [skill di Codex](https://developers.openai.com/codex/skills/)), dan sebuah subagent (misalnya [subagent di Claude Code](https://code.claude.com/docs/en/sub-agents)). Pikirkan kapan Anda akan memakai yang satu dan bukan yang lain. Perhatikan bahwa coding agent pilihan Anda mungkin tidak mendukung sebagian fungsi ini; Anda bisa melewatinya atau mencoba coding agent lain yang mendukungnya.
1. Gunakan coding agent untuk mencapai tujuan yang sama dengan latihan regex butir daftar Markdown dari [kuliah Code Quality](/2026/code-quality/). Apakah agent menyelesaikannya dengan mengedit berkas secara langsung? Apa kelemahan dan keterbatasan agent yang mengedit berkas secara langsung untuk tugas seperti ini? Cari tahu cara memberi prompt supaya agent tidak menyelesaikan tugas dengan mengedit berkas secara langsung. Petunjuk: minta agent memakai salah satu tool command-line yang disebut di [kuliah pertama](/2026/course-shell/).
1. Sebagian besar coding agent mendukung semacam "yolo mode" (misalnya `--dangerously-skip-permissions` di Claude Code). Memakai mode ini secara langsung tidaklah aman, tetapi menjalankan coding agent di lingkungan terisolasi seperti mesin virtual atau container lalu mengaktifkan operasi otonom mungkin bisa diterima. Siapkan pengaturan ini di mesin Anda. Dokumentasi seperti [Claude Code devcontainers](https://code.claude.com/docs/en/devcontainer) atau [Docker Sandboxes / Claude Code](https://docs.docker.com/ai/sandboxes/agents/claude-code/) mungkin berguna. Ada lebih dari satu cara untuk menyiapkannya.
