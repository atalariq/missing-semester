---
layout: lecture-id
title: "Web dan Browser"
presenter: Jose
date: 2019-01-31
order: 1
video:
  aspect: 62.5
  id: XpZO3S8odec
special: true
lang: id
permalink: /id/2019/web/
---

Selain terminal, browser web adalah tool yang akan menyita banyak waktu Anda. Karena itu, ada baiknya mempelajari cara memakainya secara efisien dan produktif.

## Shortcut

Mengeklik ke sana kemari di browser sering kali bukan cara tercepat. Mengenal shortcut yang umum bisa sangat menguntungkan dalam jangka panjang.

- `Middle Button Click` pada tautan membukanya di tab baru
- `Ctrl+T` membuka tab baru
- `Ctrl+Shift+T` membuka kembali tab yang baru ditutup
- `Ctrl+L` memilih isi bilah pencarian
- `Ctrl+F` untuk mencari di dalam halaman web. Jika sering melakukannya, Anda mungkin terbantu oleh ekstensi yang mendukung regular expression dalam pencarian.


## Operator pencarian

Mesin pencari web seperti Google atau DuckDuckGo menyediakan operator pencarian untuk pencarian yang lebih terperinci:

- `"bar foo"` mengharuskan kecocokan persis dengan bar foo
- `foo site:bar.com` mencari foo di dalam bar.com
- `foo -bar ` mengecualikan hasil yang memuat bar dari pencarian
- `foobar filetype:pdf` mencari berkas dengan ekstensi itu
- `(foo|bar)` mencari hasil yang memuat foo ATAU bar

Daftar yang lebih lengkap tersedia untuk mesin populer seperti [Google](https://ahrefs.com/blog/google-advanced-search-operators/) dan [DuckDuckGo](https://duck.co/help/results/syntax)


## Searchbar

Bilah pencarian juga tool yang ampuh. Sebagian besar browser bisa mengenali mesin pencari dari situs web dan menyimpannya. Anda bisa mengedit argumen keyword-nya

- Di Google Chrome, letaknya di [chrome://settings/searchEngines](chrome://settings/searchEngines)
- Di Firefox, letaknya di [about:preferences#search](about:preferences#search)

Misalnya, Anda bisa membuat `y SOME SEARCH TERMS` langsung mencari di youtube.

Selain itu, jika punya domain, Anda bisa menyiapkan penerusan subdomain lewat registrar. Misalnya, saya memetakan `https://ht.josejg.com` ke situs web kursus ini. Dengan begitu, saya cukup mengetik `ht.` dan bilah pencarian akan melengkapinya otomatis. Kelebihan lain pengaturan ini: berbeda dengan bookmark, cara ini berfungsi di semua browser.

## Ekstensi privasi

Sekarang menjelajahi web bisa cukup menjengkelkan karena iklan, dan mengganggu privasi karena pelacak. Selain memblokir sebagian besar iklan, adblocker yang bagus juga memblokir situs web mencurigakan dan berbahaya karena situs itu tercantum di blacklist yang umum. Kadang adblocker juga mempercepat pemuatan halaman karena mengurangi jumlah request. Beberapa saran:

- **uBlock origin** ([Chrome](https://chrome.google.com/webstore/detail/ublock-origin/cjpalhdlnbpafiamejdnhcphjbkeiagm), [Firefox](https://addons.mozilla.org/en-US/firefox/addon/ublock-origin/)): memblokir iklan dan pelacak berdasarkan aturan yang sudah ditentukan. Pertimbangkan juga melihat blacklist yang aktif di pengaturan, karena Anda bisa mengaktifkan lebih banyak sesuai wilayah atau kebiasaan menjelajah. Anda bahkan bisa memasang filter dari [berbagai tempat di web](https://github.com/gorhill/uBlock/wiki/Filter-lists-from-around-the-web)

- **[Privacy Badger](https://privacybadger.org/)**: mendeteksi dan memblokir pelacak secara otomatis. Misalnya, saat Anda berpindah dari satu situs web ke situs lain, perusahaan iklan melacak situs yang Anda kunjungi dan menyusun profil Anda

- **[HTTPS everywhere](https://www.eff.org/https-everywhere)** adalah ekstensi luar biasa yang otomatis mengalihkan ke versi HTTPS sebuah situs web, jika tersedia.

Lebih banyak addon seperti ini ada [di sini](https://www.privacytools.io/privacy-browser-addons/)

## Kustomisasi tampilan

Browser web hanyalah software lain yang berjalan di _mesin Anda_, jadi biasanya Andalah yang menentukan apa yang ditampilkan atau bagaimana perilakunya. Contohnya adalah style kustom. Browser menentukan cara me-render tampilan halaman web dengan Cascading Style Sheets, yang sering disingkat CSS.

Anda bisa mengakses kode sumber situs web dengan melakukan inspect, serta mengubah isi dan style-nya untuk sementara (ini juga alasan mengapa Anda sebaiknya tidak pernah memercayai screenshot halaman web).

Jika ingin membuat browser secara permanen menimpa pengaturan style sebuah halaman web, Anda perlu memakai ekstensi. Yang kami sarankan adalah **[Stylus](https://github.com/openstyles/stylus)** ([Firefox](https://addons.mozilla.org/en-US/firefox/addon/styl-us/), [Chrome](https://chrome.google.com/webstore/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne?hl=en)).


Misalnya, kita bisa menulis style berikut untuk situs web kelas ini


```css

body {
    background-color: #2d2d2d;
    color: #eee;
    font-family: Fira Code;
    font-size: 16pt;
}

a:link {
    text-decoration: none;
    color: #0a0;
}
```

Selain itu, Stylus bisa menemukan style yang ditulis pengguna lain dan dipublikasikan di [userstyles.org](https://userstyles.org/). Sebagian besar situs web umum punya satu atau beberapa stylesheet tema gelap, misalnya. Sekadar info, sebaiknya jangan memakai Stylish karena terbukti membocorkan data pengguna, selengkapnya [di sini](https://arstechnica.com/information-technology/2018/07/stylish-extension-with-2m-downloads-banished-for-tracking-every-site-visit/)


## Kustomisasi fungsi

Seperti halnya style, Anda juga bisa mengubah perilaku situs web dengan menulis javascript kustom lalu memuatnya lewat ekstensi browser web seperti [Tampermonkey](https://tampermonkey.net/)

Misalnya, skrip berikut mengaktifkan navigasi ala vim dengan tombol J dan K.

```js
// ==UserScript==
// @name         VIM HT
// @namespace    http://tampermonkey.net/
// @version      0.1
// @description  Vim JK for our website
// @author       You
// @match        https://hacker-tools.github.io/*
// @grant        none
// ==/UserScript==


(function() {
    'use strict';

    window.onkeyup = function(e) {
        var key = e.keyCode ? e.keyCode : e.which;

        if (key == 74) { // J is key 74
            window.scrollBy(0,500);;
        }else if (key == 75) { // K is key 75
            window.scrollBy(0,-500);;
        }
    }
})();
```

Ada juga repository skrip seperti [OpenUserJS](https://openuserjs.org/) dan [Greasy Fork](https://greasyfork.org/en). Namun, berhati-hatilah: memasang user script dari orang lain bisa sangat berbahaya karena skrip itu bisa melakukan hampir apa saja, seperti mencuri nomor kartu kredit Anda. Jangan pernah memasang skrip kecuali Anda sudah membaca semuanya sendiri, memahami fungsinya, dan benar-benar yakin skrip itu tidak melakukan hal yang mencurigakan. Jangan pernah memasang skrip yang memuat kode minified atau obfuscated yang tidak bisa Anda baca!

## API Web

Makin banyak layanan web yang menawarkan antarmuka aplikasi alias web API, sehingga Anda bisa berinteraksi dengan layanan itu lewat request web. Pengantar yang lebih mendalam ada [di sini](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Client-side_web_APIs/Introduction). Ada [banyak API publik](https://github.com/toddmotto/public-apis). Web API bisa berguna untuk banyak hal:

- **Pengambilan data**. Web API bisa dengan mudah memberi Anda informasi seperti peta, cuaca, atau alamat ip publik Anda. Misalnya, `curl ipinfo.io` akan mengembalikan objek JSON berisi beberapa detail tentang ip publik, wilayah, lokasi, dan sebagainya. Dengan parsing yang tepat, tool ini bahkan bisa diintegrasikan dengan tool command line. Fungsi bash berikut berkomunikasi dengan API autocompletion Google dan mengembalikan sepuluh hasil pertama.

```bash
function c() {
    url='https://www.google.com/complete/search?client=hp&hl=en&xhr=t'
    # NB: user-agent must be specified to get back UTF-8 data!
    curl -H 'user-agent: Mozilla/5.0' -sSG --data-urlencode "q=$*" "$url" |
        jq -r ".[1][][0]" |
        sed 's,</\?b>,,g'
}
```

- **Interaksi**. Endpoint web API juga bisa dipakai untuk memicu tindakan. Biasanya ini memerlukan semacam token autentikasi yang bisa diperoleh lewat layanannya. Misalnya, menjalankan `curl -X POST -H 'Content-type: application/json' --data '{"text":"Hello, World!"}' "https://hooks.slack.com/services/$SLACK_TOKEN"` akan mengirim pesan `Hello, World!` ke sebuah channel.

- **Penggabungan**. Karena beberapa layanan dengan web API cukup populer, "perekat" web API yang umum sudah diimplementasikan dan disediakan lengkap dengan servernya. Contohnya adalah layanan seperti [If This Then That](https://ifttt.com/) dan [Zapier](https://zapier.com/)


## Otomatisasi Web

Kadang web API tidak cukup. Jika hanya perlu membaca, Anda bisa memakai parser html seperti `pup` atau memakai library, misalnya BeautifulSoup di python. Namun, jika diperlukan interaktivitas atau eksekusi javascript, solusi itu tidak memadai.

- **WebDriver**. Misalnya, skrip berikut akan menyimpan url yang ditentukan dengan wayback machine, dengan menyimulasikan interaksi mengetik alamat situs webnya.

```python
from selenium.webdriver import Firefox
from selenium.webdriver.common.keys import Keys


def snapshot_wayback(driver, url):

    driver.get("https://web.archive.org/")
    elem = driver.find_element_by_class_name('web-save-url-input')
    elem.clear()
    elem.send_keys(url)
    elem.send_keys(Keys.RETURN)
    driver.close()


driver = Firefox()
url = 'https://hacker-tools.github.io'
snapshot_wayback(driver, url)
```


## Latihan

1. Edit mesin pencari keyword yang sering Anda pakai di browser web
1. Pasang ekstensi yang disebutkan tadi. Cari tahu cara menonaktifkan uBlock Origin/Privacy Badger untuk sebuah situs web. Apa perbedaan yang Anda lihat? Coba di situs web dengan banyak iklan seperti YouTube.
1. Pasang Stylus dan tulis style kustom untuk situs web kelas ini dengan CSS yang disediakan. Berikut beberapa karakter pemrograman yang umum `=   ==   ===   >=   =>   ++   /=   ~=`. Apa yang terjadi pada karakter itu saat font diganti ke Fira Code? Jika ingin tahu lebih banyak, cari tentang ligature pada font pemrograman.
1. Temukan web api untuk memperoleh informasi cuaca di kota/daerah Anda.
1. Gunakan software WebDriver seperti [Selenium](https://www.selenium.dev/documentation/) untuk mengotomatiskan tugas manual berulang yang sering Anda lakukan di browser.
