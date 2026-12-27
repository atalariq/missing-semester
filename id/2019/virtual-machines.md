---
layout: lecture-id
title: "Mesin Virtual dan Container"
presenter: Anish, Jon
date: 2019-01-15
order: 2
video:
  aspect: 56.25
  id: LJ9ki5zq6Ik
lang: id
permalink: /id/2019/virtual-machines/
---

# Virtual Machines

Mesin virtual adalah komputer yang disimulasikan. Anda bisa mengonfigurasi mesin virtual guest dengan sistem operasi dan konfigurasi tertentu, lalu memakainya tanpa memengaruhi lingkungan host.

Untuk kelas ini, Anda bisa memakai VM untuk mencoba sistem operasi, software, dan konfigurasi tanpa risiko: lingkungan pengembangan utama Anda tidak akan terpengaruh.

Secara umum, VM punya banyak kegunaan. VM umum dipakai untuk menjalankan software yang hanya berjalan di sistem operasi tertentu (misalnya memakai VM Windows di Linux untuk menjalankan software khusus Windows). VM juga sering dipakai untuk bereksperimen dengan software yang mungkin berbahaya.

## Fitur yang berguna

- **Isolasi**: hypervisor cukup baik dalam mengisolasi guest dari host, jadi Anda bisa memakai VM untuk menjalankan software yang penuh bug atau tidak tepercaya dengan cukup aman.

- **Snapshot**: Anda bisa mengambil "snapshot" mesin virtual yang menangkap seluruh state mesin (disk, memori, dan sebagainya), membuat perubahan, lalu memulihkannya ke state sebelumnya. Ini berguna antara lain untuk menguji tindakan yang mungkin merusak.

## Kekurangan

Mesin virtual umumnya lebih lambat daripada berjalan langsung di bare metal, jadi mungkin tidak cocok untuk aplikasi tertentu.

## Penyiapan

- **Resource**: dibagi dengan mesin host; perhatikan hal ini saat mengalokasikan resource fisik.

- **Jaringan**: ada banyak opsi; default NAT seharusnya cukup untuk sebagian besar keperluan.

- **Guest addon**: banyak hypervisor bisa memasang software di guest supaya integrasinya dengan sistem host lebih baik. Sebaiknya gunakan ini jika bisa.

## Sumber belajar

- Hypervisor
    - [VirtualBox](https://www.virtualbox.org/) (open-source)
    - [Virt-manager](https://virt-manager.org/) (open source, mengelola mesin virtual KVM dan container LXC)
    - [VMWare](https://www.vmware.com/) (komersial, tersedia dari IS&T [untuk
    mahasiswa MIT](https://ist.mit.edu/vmware-fusion))

Jika sudah mengenal hypervisor/VM populer, Anda mungkin ingin mempelajari cara melakukannya lewat command line. Salah satu pilihannya adalah toolkit [libvirt](https://wiki.libvirt.org/page/UbuntuKVMWalkthrough), yang memungkinkan Anda mengelola beberapa penyedia virtualisasi/hypervisor yang berbeda.

## Latihan

1. Unduh dan pasang sebuah hypervisor.

1. Buat mesin virtual baru dan pasang distribusi Linux (misalnya [Debian](https://www.debian.org/)).

1. Bereksperimenlah dengan snapshot. Coba hal yang selalu ingin Anda coba, seperti menjalankan `sudo rm -rf --no-preserve-root /`, dan lihat apakah Anda bisa memulihkannya dengan mudah.

1. Baca apa itu [fork-bomb](https://en.wikipedia.org/wiki/Fork_bomb) (`:(){ :|:& };:`), lalu jalankan di VM untuk melihat bahwa isolasi resource (CPU, memori, dan sebagainya) berfungsi.

1. Pasang guest addon dan coba berbagai mode window, berbagi berkas, dan fitur lainnya.

# Containers

Mesin virtual relatif berat; bagaimana jika Anda ingin menyalakan mesin secara otomatis? Di sinilah container berperan!

 - Amazon Firecracker
 - Docker
 - rkt
 - lxc

Container _pada dasarnya_ hanyalah gabungan berbagai fitur keamanan Linux, seperti filesystem virtual, antarmuka jaringan virtual, chroot, trik memori virtual, dan semacamnya, yang bersama-sama memberi kesan virtualisasi.

Container tidak seaman atau seterisolasi VM, tetapi cukup mendekati dan terus membaik. Biasanya performanya lebih tinggi dan jauh lebih cepat dinyalakan, tetapi tidak selalu.

Peningkatan performanya berasal dari kenyataan bahwa container berbagi kernel linux dengan host, sedangkan VM menjalankan salinan lengkap sistem operasi. Namun, perhatikan bahwa jika Anda menjalankan container linux di Windows/macOS, sebuah VM Linux harus aktif sebagai lapisan perantara di antara keduanya.

![Docker vs VM](/2019/files/containers-vs-vms.png)
_Perbandingan antara container Docker dan Virtual Machine. Kredit: blog.docker.com_

Container praktis saat Anda ingin menjalankan tugas otomatis di lingkungan yang terstandardisasi:

 - Build system
 - Lingkungan pengembangan
 - Server siap pakai
 - Menjalankan program yang tidak tepercaya
   - Menilai tugas mahasiswa
   - (Sebagian) komputasi cloud
 - Continuous integration
   - Travis CI
   - GitHub Actions

Selain itu, software container seperti Docker juga banyak dipakai sebagai solusi untuk [dependency hell](https://en.wikipedia.org/wiki/Dependency_hell). Jika sebuah mesin perlu menjalankan banyak layanan dengan dependensi yang bertentangan, semuanya bisa diisolasi dengan container.

Biasanya Anda menulis berkas yang mendefinisikan cara menyusun container. Anda mulai dari _base image_ minimal (seperti Alpine Linux), lalu daftar perintah yang dijalankan untuk menyiapkan lingkungan yang Anda inginkan (memasang paket, menyalin berkas, mem-build sesuatu, menulis berkas konfigurasi, dan sebagainya). Biasanya ada juga cara untuk menentukan port eksternal yang harus tersedia, dan _entrypoint_ yang menentukan perintah yang dijalankan saat container dimulai (seperti skrip penilaian).

Seperti situs repository kode ([GitHub](https://github.com/), misalnya), ada situs repository container (seperti [DockerHub](https://hub.docker.com/)) tempat banyak layanan software menyediakan image siap pakai yang mudah di-deploy.

## Latihan

1. Pilih software container (Docker, LXC, …) dan pasang image Linux sederhana. Coba masuk ke dalamnya dengan SSH.

1. Cari dan unduh image container siap pakai untuk server web populer (nginx, apache, …)
