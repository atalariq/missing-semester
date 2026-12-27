---
layout: lecture-id
title: "Di Luar Kode"
description: >
  Pelajari soft skill penting, termasuk dokumentasi, norma komunitas open-source, dan etiket memakai AI.
thumbnail: /static/assets/thumbnails/2026/lec8.png
date: 2026-01-22
ready: true
video:
  aspect: 56.25
  id: 2DOEATfXT8k
lang: id
permalink: /id/2026/beyond-code/
---

Menjadi software engineer yang baik bukan hanya soal menulis kode yang berfungsi. Yang juga penting adalah menulis kode yang bisa dipahami, dipelihara, dan dikembangkan oleh orang lain (termasuk diri Anda di masa depan). Selain itu, Anda perlu berkomunikasi dengan jelas, berkontribusi dengan penuh pertimbangan, dan menjadi warga yang baik di ekosistem yang Anda ikuti—baik open source maupun proprietary.

# Komunikasi satu arah

Banyak pekerjaan software engineering berupa menulis untuk orang yang tidak punya konteks Anda saat ini: rekan tim yang bergabung belakangan, maintainer yang mewarisi kode Anda, atau diri Anda sendiri enam bulan lagi saat sudah lupa alasan sebuah pilihan. Saran utama untuk semua tulisan seperti ini: tujuannya adalah menangkap dan menyampaikan *mengapa*, bukan hanya *apa*. Bagian "apa" cenderung jelas dengan sendirinya, sedangkan *mengapa* adalah pengetahuan yang diperoleh dengan susah payah dan mudah hilang ditelan waktu.

Mungkin bentuk komunikasi antar-engineer yang paling umum (selain kode itu sendiri) adalah komentar kode. Menurut pengalaman pribadi saya, banyak komentar kode tidak berguna. Namun, tidak harus begitu! Komentar yang baik menjelaskan hal yang tidak bisa dijelaskan kodenya sendiri: *mengapa* sesuatu dilakukan dengan cara tertentu, bukan *bagaimana* cara kerjanya (itu sudah ditunjukkan kode). Komentar yang baik bisa menghemat berjam-jam kebingungan, sedangkan komentar yang buruk hanya menambah gangguan atau, lebih parah lagi, menyesatkan.

Jenis komentar yang hampir selalu bermanfaat:

- **TODO**: Tandai kode yang belum selesai atau belum rapi, dengan konteks yang cukup supaya orang lain memahami apa yang tersisa dan mengapa ditunda. "TODO: optimize" tidak berguna; "TODO: this O(n²) loop is fine for `n<100`, but will need indexing if we scale" bisa ditindaklanjuti.
- **Referensi**: Tautkan ke sumber eksternal ketika kode mengimplementasikan algoritma dari sebuah paper, mengadaptasi kode dari tempat lain, atau menerapkan perilaku yang ditetapkan dalam dokumentasi. Gunakan permalink. Catat setiap perbedaan dari referensinya.
- **Argumen kebenaran**: Jelaskan *mengapa* kode yang tidak sepele memberi hasil yang benar. Kode menunjukkan langkah-langkahnya; komentar menjelaskan mengapa langkah itu berhasil.
- **Pelajaran yang diperoleh dengan susah payah**: Jika Anda menghabiskan 30+ menit men-debug sesuatu dan perbaikannya ternyata mantra yang tidak jelas alasannya, dokumentasikan. Anda yang dulu tidak menyadari bahwa itu diperlukan; pembaca di masa depan juga tidak akan menyadarinya.
- **Alasan di balik konstanta**: Magic number perlu dijelaskan. Mengapa 1492? Mengapa 16 bit? Apakah dipilih secara acak, diperoleh dari pengujian, atau diperlukan demi kebenaran? Bahkan "dipilih secara sembarang" adalah informasi yang berguna.
- **Pilihan yang menentukan**: Jika kebenaran bergantung pada detail implementasi yang tampak sepele (misalnya "must be a BTreeSet because iteration order matters below"), nyatakan secara eksplisit.
- **"Mengapa tidak"**: Ketika Anda sengaja menghindari pendekatan yang paling lazim terpikir, jelaskan alasannya. Jika tidak, kelak seseorang akan "memperbaikinya" dan malah merusak sesuatu.

README (Anda punya, kan?) juga sering menjadi titik kontak pertama dengan developer lain. README yang baik langsung menjawab empat pertanyaan: Apa fungsinya? Mengapa saya harus peduli? Bagaimana cara memakainya? Bagaimana cara memasangnya? Urutannya pun begitu. Susunlah seperti corong: satu kalimat ringkas dan mungkin demo visual di bagian atas supaya orang bisa memutuskan dalam hitungan detik apakah ini menyelesaikan masalah mereka, lalu tambahkan detail secara bertahap. Tunjukkan pemakaian sebelum pemasangan — orang ingin melihat apa yang akan mereka dapatkan sebelum mengikuti langkah pemasangan.

Pesan commit adalah bentuk lain dari "menulis untuk orang lain" yang sering diabaikan. Pesannya sering hanya "fixed blah" atau "added foo". Dalam beberapa kasus itu mungkin cukup, tetapi kita mudah lupa bahwa pesan commit membentuk catatan sejarah tentang *mengapa* codebase berkembang seperti sekarang. Ketika seseorang (termasuk Anda!) menjalankan `git blame` untuk memahami perubahan yang membingungkan, pesan commit yang baik seharusnya memberi jawabannya.

Secara umum, isi pesan sebaiknya menjawab:
- Masalah apa yang mendorong perubahan ini?
- Alternatif apa yang Anda pertimbangkan?
- Apa trade-off atau implikasinya?
- Apa yang mungkin mengejutkan dari pendekatan ini?

> Tentu saja, sesuaikan detailnya dengan kompleksitas. Perbaikan salah ketik satu baris hanya memerlukan subjek. Perbaikan race condition halus yang makan waktu berjam-jam untuk di-debug layak mendapat beberapa paragraf yang menjelaskan masalah dan solusinya.

Untuk perubahan yang kompleks, struktur Masalah → Solusi → Implikasi bisa berguna: mulai dari hal yang mendorong perubahan atau keterbatasan yang ada, jelaskan apa yang berubah dan keputusan desain utamanya, lalu sebutkan konsekuensi yang penting (positif dan negatif). Bagian terakhir itu sangat penting; engineering yang sesungguhnya adalah menyeimbangkan berbagai kepentingan, dan mencatat bahwa sebuah trade-off memang disengaja mencegah developer berikutnya mengira Anda melewatkan masalahnya.

LLM _bisa_ membantu menulis pesan commit. Namun, jika Anda hanya menunjukkan perubahannya dan meminta LLM menulis pesan commit, LLM hanya tahu _apa_, bukan _mengapa_. Pesan yang dihasilkan pun sebagian besar deskriptif (kebalikan dari yang kita inginkan!). Jika sejak awal Anda memakai LLM untuk membuat perubahan itu, meminta LLM menulis pesan commit di sesi yang sama bisa jauh lebih baik, karena percakapan Anda dengan LLM sudah merupakan sumber konteks yang kaya tentang perubahan itu! Jika tidak, atau sebagai tambahan, trik yang berguna adalah meminta secara khusus pesan commit yang berfokus pada "mengapa" (dan nuansa lain dari catatan di atas), lalu _minta LLM bertanya kepada Anda tentang konteks yang kurang_. Pada dasarnya, Anda berperan seperti "tool" MCP bagi coding agent untuk "membaca" konteks.

Seiring perubahan Anda makin kompleks, pastikan juga memecah commit secara logis (`git add -p` adalah sahabat Anda). Setiap commit sebaiknya mewakili satu perubahan utuh yang bisa dipahami dan di-review secara terpisah. Jangan mencampur refactoring dengan fitur baru atau menggabungkan perbaikan bug yang tidak berkaitan, karena itu mengaburkan perubahan mana yang memperbaiki masalah apa, dan hampir pasti memperlambat review nantinya. Pemecahan ini juga memberi Anda kekuatan super lewat `git bisect`, tetapi itu cerita untuk lain waktu.

> Satu catatan ketika Anda mulai lebih tekun dan lebih banyak menulis teks teknis: hargai pembaca. Saat baru mulai, orang mudah menjelaskan secara berlebihan, tetapi tahan dorongan itu supaya pembaca tidak berakhir melewatkan _seluruh_ tulisan Anda. Jelaskan "mengapa" dan percayakan kepada mereka untuk menemukan "bagaimana" sesuai situasi masing-masing.

# Kolaborasi

Sebagai engineer, kita mungkin menghabiskan sebagian besar pekerjaan dengan coding di depan keyboard sendiri, tetapi porsi yang cukup besar juga dipakai untuk berkomunikasi dengan orang lain. Waktu itu biasanya terbagi antara kolaborasi dan pembelajaran, dan hasil dari meningkatkan kemampuan di keduanya sangat besar.

## Berkontribusi

Entah Anda mengirim laporan bug, menyumbangkan perbaikan bug sederhana, atau mengimplementasikan fitur besar, ingatlah bahwa jumlah pengguna biasanya berkali-kali lipat (beberapa orde besaran) lebih banyak daripada kontributor, dan kontributor sekitar satu orde besaran lebih banyak daripada maintainer. Akibatnya, waktu maintainer sangat diperebutkan. Jika ingin kontribusi Anda lebih mungkin membuahkan hasil, pastikan rasio sinyal terhadap deraunya tinggi dan kontribusinya sepadan dengan waktu maintainer.

Misalnya, laporan bug yang baik menghargai waktu maintainer dengan menyediakan semua yang diperlukan untuk memahami dan mereproduksi masalahnya:

- **Lingkungan**: OS, nomor versi, konfigurasi yang relevan
- **Apa yang Anda harapkan** vs **apa yang sebenarnya terjadi**
- **Langkah untuk mereproduksi**: Tulis secara spesifik. "Klik tombolnya" kurang berguna dibandingkan "Klik tombol Submit di halaman /settings saat login sebagai admin."
- **Apa yang sudah Anda coba**: Ini mencegah saran yang berulang dan menunjukkan bahwa Anda sudah menyelidikinya

> Jika Anda menemukan kerentanan keamanan, jangan mempostingnya secara publik. Hubungi maintainer secara pribadi terlebih dahulu dan beri mereka waktu yang wajar untuk memperbaikinya sebelum diungkapkan. Banyak proyek punya berkas SECURITY.md atau serupa untuk keperluan ini.

**Pastikan Anda mencari issue yang sudah ada.** Bug atau permintaan fitur Anda mungkin sudah dilaporkan, dan menambahkan informasi ke diskusi yang ada jauh lebih baik daripada membuat duplikat. Lagi pula, ini mengurangi gangguan bagi maintainer.

Contoh minimal yang bisa direproduksi sangat berharga, jika Anda bisa membuatnya. Contoh seperti itu sangat menghemat waktu dan tenaga maintainer, dan mereproduksi bug secara andal sering kali merupakan bagian tersulit dari memperbaikinya. Selain itu, upaya mengisolasi masalah sering membantu Anda lebih memahaminya, dan kadang membuat Anda menemukan perbaikannya sendiri.

Jika tidak langsung mendapat jawaban, ingatlah bahwa maintainer sering kali sukarelawan dengan waktu terbatas. Jika Anda menunggu balasan, menindaklanjuti dengan sopan setelah beberapa minggu itu wajar; menanyakannya setiap hari tidak. Demikian pula, komentar "saya juga" atau laporan bug yang hanya berisi salin-tempel output terminal cenderung merugikan peluang issue Anda ditanggapi.

Jika ingin menyumbangkan kode, pelajari juga panduan kontribusinya. Banyak proyek punya `CONTRIBUTING.md` — ikuti. Biasanya Anda juga sebaiknya mulai dari yang kecil; perbaikan salah ketik atau dokumentasi adalah kontribusi pertama yang bagus karena membantu Anda mempelajari proses proyek tanpa banyak diskusi bolak-balik tentang isinya.

> Periksa lisensi yang dipakai proyek, karena kode apa pun yang Anda sumbangkan akan berada di bawah lisensi yang sama. Khususnya, perhatikan lisensi copyleft (seperti GPL), yang mengharuskan karya turunannya juga open source dan bisa berdampak pada perusahaan tempat Anda bekerja jika Anda menyentuhnya! [choosealicense.com](https://choosealicense.com/) memuat lebih banyak informasi berguna.

Setelah memutuskan membuka pull request ("PR"), pertama-tama pastikan Anda memisahkan perubahan yang benar-benar ingin diterima. Jika PR Anda mengubah banyak hal lain yang tidak berkaitan, kemungkinan besar reviewer akan mengembalikannya dan meminta Anda merapikannya. Ini serupa dengan memecah git commit menjadi bagian-bagian yang berkaitan secara semantik.

Dalam beberapa kasus, jika ada banyak perubahan yang tampak terpisah tetapi semuanya diperlukan untuk satu fitur, membuka PR yang lebih besar mungkin tidak masalah. Namun, kerapian commit menjadi sangat penting supaya maintainer punya pilihan untuk me-review perubahan itu "commit demi commit".

Berikutnya, pastikan Anda menjelaskan alasan ("mengapa") di balik perubahan itu dengan baik. Jangan hanya mendeskripsikan _apa_ yang berubah — jelaskan _mengapa_ perubahan itu diperlukan dan _mengapa_ ini cara yang baik untuk mengatasi masalahnya. Tunjukkan juga secara proaktif bagian yang perlu perhatian khusus dalam review, jika ada. Tergantung `CONTRIBUTING.md` dan sifat perubahannya, reviewer mungkin juga mengharapkan informasi tambahan seperti trade-off yang Anda buat atau cara menguji perubahan itu.

> Kami menyarankan berkontribusi kembali ke proyek upstream daripada "mem-fork" proyeknya, setidaknya sebagai pendekatan pertama. Forking (jika lisensinya mengizinkan) sebaiknya dilakukan hanya ketika kontribusi yang ingin Anda buat berada di luar cakupan proyek aslinya. Jika Anda mem-fork, pastikan mencantumkan pengakuan kepada proyek aslinya!

AI membuat kode dan PR yang tampak masuk akal sangat mudah dihasilkan dengan cepat, tetapi itu tidak membebaskan Anda dari kewajiban memahami apa yang Anda sumbangkan. Mengirim kode buatan AI yang tidak bisa Anda jelaskan membebani maintainer dengan tugas me-review, dan mungkin memelihara, kode yang bahkan tidak dipahami pembuatnya. Memakai AI untuk membantu menemukan masalah dan membuat perbaikan/fitur boleh saja, **selama Anda tetap teliti** memolesnya menjadi kontribusi yang layak, bukan melimpahkan pekerjaan itu kepada maintainer (yang sudah kelebihan beban).

Ingatlah bahwa bagi maintainer, menerima PR berarti menerima tanggung jawab jangka panjang. Mereka akan memelihara kode ini lama setelah kontributornya pergi, sehingga mungkin menolak perubahan yang berniat baik tetapi tidak cocok dengan arah proyek, menambah kompleksitas yang tidak ingin mereka pelihara, atau kebutuhannya kurang terdokumentasi. Sebagai kontributor, _Anda_-lah yang harus meyakinkan bahwa kontribusi itu sepadan dengan beban pemeliharaannya.

> Saat menerima masukan pada PR, ingatlah bahwa kode Anda bukan diri Anda! Reviewer berusaha membuat kodenya lebih baik, bukan mengkritik Anda secara pribadi. Ajukan pertanyaan klarifikasi jika tidak setuju — Anda mungkin belajar sesuatu, atau mungkin justru mereka.

## Meninjau

Anda mungkin mengira code review adalah tugas developer senior, tetapi kemungkinan besar Anda akan diminta me-review kode jauh lebih awal dari perkiraan, dan sudut pandang Anda berharga. Mata yang segar menangkap hal yang terlewat oleh developer berpengalaman, dan pertanyaan dari orang yang kurang mengenal kodenya sering mengungkap asumsi yang seharusnya didokumentasikan atau disederhanakan.

Review juga salah satu cara tercepat untuk belajar. Anda akan melihat cara orang lain mendekati masalah, menyerap pola dan idiom, serta membangun intuisi tentang apa yang membuat kode mudah dibaca. Di luar perkembangan pribadi, review menangkap bug sebelum sampai ke production, menyebarkan pengetahuan di dalam tim, dan meningkatkan kualitas kode lewat kolaborasi. Review bukan sekadar beban birokrasi.

Code review yang baik adalah keterampilan yang perlu diasah dari waktu ke waktu, tetapi beberapa tips berikut bisa membuatnya jauh lebih baik dengan lebih cepat:

- **Review kodenya, bukan orangnya**: "Fungsi ini membingungkan" vs "Kode yang Anda tulis membingungkan."
- **Utamakan komentar yang bisa ditindaklanjuti**: "Bisakah variabel-variabel global ini diganti dengan config dataclass" lebih mudah ditangani daripada "Jangan pakai variabel global di sini"
- **Ajukan pertanyaan, bukan tuntutan**: "Apa yang terjadi jika X bernilai null di sini?" lebih mengundang diskusi daripada "Tangani kasus null."
- **Jelaskan "mengapa"**: "Pertimbangkan memakai konstanta di sini" kurang berguna dibandingkan "Pertimbangkan memakai konstanta di sini supaya timeout mudah disesuaikan menurut environment."
- **Bedakan masalah yang menghalangi dari saran**: Perjelas apa yang harus diubah dan apa yang hanya soal selera.
- **Akui hal yang bagus**: Menunjukkan solusi cerdas atau implementasi yang rapi memberi semangat dan membantu penulisnya tahu apa yang perlu dipertahankan.
- **Tahu kapan berhenti**: Waktu dan kesabaran kontributor terbatas, dan tidak selalu paling baik dihabiskan untuk menangani semua hal remeh. Fokuslah pada hal besar, dan pertimbangkan merapikan hal remeh sendiri setelahnya.

> Tool AI bisa menangkap masalah tertentu, tetapi bukan pengganti review manusia. AI melewatkan konteks, tidak memahami kebutuhan produk, dan bisa dengan percaya diri menyarankan hal yang salah. AI layak dipakai untuk pemeriksaan awal, tetapi tidak menggantikan review manusia yang cermat.

# Pembelajaran

Sebagai engineer, banyak waktu di luar coding kita habiskan untuk bertanya atau menjawab pertanyaan, mungkin campuran keduanya; saat berkolaborasi, berdialog dengan rekan, atau mencoba belajar. Mengajukan pertanyaan yang baik adalah keterampilan yang membuat Anda lebih mampu belajar dari siapa pun, bukan hanya dari orang yang sangat pandai menjelaskan. Julia Evans punya beberapa tulisan blog yang sangat bagus dan layak dibaca tentang "[How to ask good questions](https://jvns.ca/blog/good-questions/)" dan "[How to get useful answers to your questions](https://jvns.ca/blog/2021/10/21/how-to-get-useful-answers-to-your-questions/)".

Beberapa saran yang sangat berharga:

- **Nyatakan dulu pemahaman Anda**: Katakan apa yang menurut Anda sudah Anda ketahui, lalu tanyakan "apakah itu benar?" Ini membantu penjawab menemukan bagian mana yang sebenarnya belum Anda pahami.
- **Ajukan pertanyaan ya/tidak**: "Apakah X benar?" mencegah penjelasan yang melebar, dan biasanya tetap memancing penjelasan tambahan yang berguna.
- **Tanyakan secara spesifik**: "Bagaimana cara kerja SQL join?" terlalu kabur. "Apakah LEFT JOIN menyertakan baris yang tidak punya pasangan di tabel kanan?" bisa dijawab.
- **Akui jika Anda tidak mengerti**: Selalah untuk menanyakan istilah yang asing. Ini menunjukkan kepercayaan diri, bukan kelemahan. Demikian pula, jika mereka menanyakan hal yang tidak Anda ketahui jawabannya, sebaiknya katakan "saya tidak tahu", dan mungkin lanjutkan dengan "tetapi menurut saya ..." atau bahkan "tetapi bisa saya cari tahu".
- **Jangan menerima jawaban yang tidak lengkap**: Teruslah bertanya sampai Anda benar-benar paham.
- **Lakukan riset dulu**: Penyelidikan dasar membantu Anda mengajukan pertanyaan yang lebih terarah (meskipun pertanyaan santai antarrekan juga tidak masalah).

Ingat: pertanyaan yang disusun dengan baik bermanfaat bagi seluruh komunitas. Pertanyaan itu memunculkan asumsi tersembunyi yang juga perlu dipahami orang lain.

> Perhatikan bahwa saran ini juga berlaku saat berkomunikasi dengan LLM!

# Etiket memakai AI

Dengan makin luasnya pemakaian LLM dan AI di software engineering, norma sosial dan profesional di sekitarnya masih terus berubah. Banyak pertimbangan taktisnya sudah kami bahas di [kuliah agentic coding](/2026/agentic-coding/), tetapi ada juga sisi yang lebih "halus" yang layak didiskusikan.

Yang pertama: jika AI berkontribusi secara berarti pada pekerjaan Anda, **ungkapkan**. Ini bukan soal rasa malu — ini soal kejujuran, menetapkan harapan yang tepat, dan memastikan hasilnya di-review dengan tingkat ketelitian yang sesuai. Ada baiknya juga mengungkapkan _bagian_ mana yang memakai AI — ada perbedaan berarti antara "semuanya hasil vibecoding" dan "saya menulis tool backup ini dan memakai LLM untuk menata tampilan web frontend-nya". Misalnya, kami memakai LLM untuk membantu menulis sebagian catatan kuliah ini, termasuk proofreading, brainstorming, serta membuat draf awal potongan kode dan latihan.

Ikuti juga norma tim dan proyek tempat Anda berkontribusi. Kebijakan pemakaian AI di beberapa tim lebih ketat daripada di tim lain (misalnya karena alasan kepatuhan atau data residency), dan Anda tentu tidak ingin melanggarnya tanpa sengaja. Keterbukaan tentang pemakaian AI membantu mencegah kesalahan yang mungkin mahal.

> Jika Anda ingin belajar dari pekerjaan yang sedang dilakukan, ingatlah bahwa membiarkan AI mengerjakan semua atau sebagian besarnya bisa merugikan diri sendiri; Anda mungkin lebih banyak belajar tentang prompting (dan mungkin me-review output AI) daripada tentang tugasnya. Terutama saat belajar, yang penting bisa jadi perjalanannya, bukan tujuannya, sehingga memakai AI untuk "cepat mendapat solusi" justru bertentangan dengan tujuan itu.

Persoalan serupa muncul dalam wawancara dan situasi penilaian lain. Situasi seperti ini sering dimaksudkan khusus untuk menilai keterampilan dan kemampuan _Anda_, bukan kemampuan LLM. Makin banyak perusahaan yang membolehkan LLM dan tool berbasis AI lain dalam wawancara selama mereka boleh mengamati interaksinya sebagai bagian dari wawancara (artinya, keterampilan Anda memakai tool itu juga dinilai!), tetapi jumlahnya masih minoritas. Jika ragu apakah bantuan AI diperbolehkan untuk tugas tertentu, tanyakan!

> Sudah semestinya, jika sebuah penilaian secara eksplisit melarang tool eksternal, LLM, dan sebagainya, jangan memakainya. Mencoba memakainya diam-diam tanpa ketahuan **pasti** akan berbalik merugikan Anda.

# Latihan

1. Telusuri kode sumber proyek terkenal (misalnya [Redis](https://github.com/redis/redis) atau [curl](https://github.com/curl/curl)). Temukan contoh beberapa jenis komentar yang disebut di kuliah: TODO yang berguna, referensi ke dokumentasi eksternal, komentar "mengapa tidak" yang menjelaskan pendekatan yang dihindari, atau pelajaran yang diperoleh dengan susah payah. Apa yang akan hilang jika komentar itu tidak ada?

1. Pilih proyek open-source yang menarik bagi Anda dan lihat riwayat commit terbarunya (`git log`). Temukan satu commit dengan pesan bagus yang menjelaskan *mengapa* perubahan dibuat, dan satu dengan pesan lemah yang hanya mendeskripsikan *apa* yang berubah. Untuk yang lemah, lihat diff-nya (`git show <hash>`) dan coba tulis pesan commit yang lebih baik dengan struktur Masalah → Solusi → Implikasi. Perhatikan betapa banyak usaha yang diperlukan untuk menyusun kembali konteksnya belakangan!

1. Bandingkan README dari tiga proyek GitHub dengan 1000+ bintang. Apakah semuanya sama bergunanya? Cari hal-hal yang bagi Anda hanya terasa mengganggu, sebagai pelajaran untuk README yang akan Anda tulis sendiri.

1. Temukan issue terbuka di proyek yang Anda pakai (periksa label "good first issue" atau "help wanted" jika ada). Nilai issue itu dengan kriteria dari kuliah: apakah issue itu tampak menghargai waktu maintainer dan memuat semua informasi yang diperlukan untuk men-debug-nya, atau menurut Anda maintainer perlu beberapa kali tanya jawab dengan pengirimnya untuk sampai ke akar masalah?

1. Pikirkan bug yang pernah Anda temui di software yang Anda pakai (atau temukan satu di issue tracker). Berlatihlah membuat contoh minimal yang bisa direproduksi: buang semua yang tidak berkaitan dengan bug sampai tersisa kasus terkecil yang masih menunjukkan masalahnya. Tuliskan apa yang Anda buang dan alasannya.

1. Temukan pull request yang sudah di-merge di proyek yang Anda kenal dan punya komentar review yang berisi (bukan hanya "LGTM"). Baca review-nya. Apakah semua komentarnya sama produktifnya? Jika Anda penulis PR itu, bagaimana rasanya menerima semua komentar tersebut?

1. Buka Stack Overflow dan temukan pertanyaan tentang teknologi yang Anda kuasai yang punya jawaban dengan banyak vote. Lalu temukan satu yang ditutup atau banyak di-downvote. Bandingkan keduanya dengan saran dari kuliah; apakah bisa ditebak pertanyaan mana yang akan mendapat jawaban lebih baik?
