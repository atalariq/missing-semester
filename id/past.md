---
layout: page
title: Edisi Sebelumnya
description: >
  Temukan semua edisi Missing Semester sebelumnya.
lang: id
permalink: /id/past/
---

{% comment %} pop to remove default "posts" collection {% endcomment %}
{% assign sorted_collections = site.collections | sort: 'label' | pop | reverse %}
<ul>
{% for collection in sorted_collections %}
    <li><a href="/{{ collection.label }}/">{{ collection.label }}</a></li>
{% endfor %}
</ul>

Kuliah setiap tahun berdiri sendiri sepenuhnya. Kami menyarankan mulai dari versi materi yang terbaru. Topik yang dibahas berbeda dari tahun ke tahun, jadi catatan dan video versi sebelumnya tetap kami sediakan.
