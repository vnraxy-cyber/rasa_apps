# Arsitektur — Rasa

## Gambaran umum
Rasa merupakan single-page application React yang dibangun dengan Vite. Versi pertama menggunakan data resep statis di sisi klien; backend Express lama tidak dibutuhkan oleh antarmuka resep.

```text
Browser
  └─ React 18 + Vite
      ├─ src/App.jsx       UI, data resep, pencarian, kategori, favorit, detail
      ├─ src/styles.css    gaya responsif dasar
      ├─ src/overrides.css tema visual dan simbol tipografi buatan sendiri
      └─ localStorage      resep favorit pada perangkat
```

## Teknologi
- React 18 dan React DOM untuk UI.
- Vite untuk server pengembangan dan bundling.
- Simbol tipografi dan emoji untuk aksen visual, tanpa set ikon garis siap pakai.
- localStorage untuk menyimpan ID resep favorit.
- Gambar resep menggunakan URL gambar Unsplash.

## Struktur proyek
```text
├─ prd.md
├─ architecture.md
├─ index.html
├─ package.json
├─ vite.config.js
├─ public/
└─ src/
   ├─ App.jsx       komponen aplikasi dan data resep
   ├─ main.jsx      entry point React
   └─ styles.css    layout dan gaya responsif
```

## Model data resep
Setiap resep memiliki `id`, `name`, `category`, `time`, `level`, `rating`, `author`, `servings`, `image`, `description`, `ingredients`, dan `steps`. Bahan disimpan sebagai pasangan nama dan kuantitas. Kuantitas diskalakan secara proporsional berdasarkan jumlah porsi yang dipilih.

## Perilaku state
- `query`, `category`, `activeTab`, dan `quick` menyaring daftar resep di memori dengan `useMemo`.
- `saved` memuat ID favorit dari kunci `rasa-simpan` pada localStorage.
- `selected` menentukan resep yang ditampilkan dalam dialog detail.
- Checklist bahan dan jumlah porsi hanya berlaku selama dialog resep terbuka.

## Menjalankan aplikasi
```sh
npm install
npm run dev
npm run build
```

Perintah `npm run dev` yang tersedia di package saat ini turut menjalankan server Express lama. Antarmuka Rasa sendiri disediakan Vite dan tidak memanggil API tersebut.

## Batasan dan pengembangan lanjut
- Resep bawaan tidak dapat diedit dari aplikasi.
- Favorit hanya tersimpan di browser/perangkat yang sama.
- Gambar membutuhkan koneksi internet.
- Tahap berikutnya dapat menambahkan backend resep, akun, sinkronisasi favorit, dan pengelolaan daftar belanja.
