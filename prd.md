# PRD — Rasa, aplikasi resep rumahan

## Ringkasan
Rasa adalah aplikasi web resep berbahasa Indonesia untuk membantu orang menemukan inspirasi masakan rumahan dan mengikuti langkah memasak dengan mudah. Antarmuka dibuat responsif untuk ponsel maupun desktop.

## Tujuan
- Memudahkan pengguna menemukan resep melalui pencarian dan kategori.
- Menyajikan bahan, jumlah porsi, waktu, tingkat kesulitan, dan langkah memasak dengan jelas.
- Memudahkan pengguna menyimpan resep favorit di perangkat.

## Pengguna
Siapa saja yang ingin mencari inspirasi masakan sehari-hari, dari pemula hingga orang yang sudah terbiasa memasak.

## Fitur versi pertama
| Fitur | Perilaku |
|---|---|
| Jelajahi resep | Kartu resep dengan gambar, kategori, pembuat, waktu, kesulitan, dan rating. |
| Cari resep | Pencarian nama resep secara langsung. |
| Kategori | Semua, sarapan, makan siang, makan malam, sehat, dan camilan. |
| Filter waktu | Tampilkan resep yang dapat dibuat dalam 25 menit atau kurang. |
| Resep tersimpan | Tandai dan hapus favorit; pilihan tersimpan di localStorage perangkat. |
| Detail resep | Deskripsi, bahan, langkah, waktu, dan tingkat kesulitan dalam dialog. |
| Pengaturan porsi | Naikkan atau turunkan porsi; kuantitas bahan disesuaikan. |
| Daftar bahan | Tandai bahan yang sudah tersedia saat memasak. |
| Tampilan responsif | Navigasi desktop dan navigasi bawah pada layar ponsel. |

## Alur utama
Pengguna membuka halaman → menjelajahi resep atau mencari nama bahan/resep → memilih resep → menyesuaikan porsi → mengikuti daftar bahan dan langkah memasak → menyimpan resep bila diinginkan.

## Persyaratan nonfungsional
- Semua teks antarmuka menggunakan bahasa Indonesia.
- Layout beradaptasi untuk lebar ponsel dan desktop.
- Kontrol interaktif dapat digunakan dengan keyboard dan memiliki indikator fokus.
- Daftar resep merupakan data statis di aplikasi; gambar dimuat dari Unsplash melalui URL.

## Di luar cakupan versi pertama
Akun pengguna, sinkronisasi favorit lintas perangkat, kontribusi resep oleh pengguna, daftar belanja lintas resep, backend resep, dan penilaian pengguna.

## Kriteria selesai
- Pengguna dapat mencari dan memfilter koleksi resep.
- Pengguna dapat membuka detail, mengubah porsi, serta menandai bahan dan mengikuti langkah.
- Pengguna dapat menyimpan favorit dan mendapati favorit tetap ada setelah halaman dimuat ulang di perangkat yang sama.
- Halaman dapat digunakan pada ponsel dan desktop.
