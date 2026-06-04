# Aplikasi CRUD Produk - DummyJSON Single Page Application (SPA)

Tugas mata kuliah Pemrograman Web. Aplikasi ini dibuat menggunakan HTML, Tailwind CSS (via CDN), dan Vanilla JavaScript (Pure JS) dengan memanfaatkan Fetch API untuk berinteraksi dengan layanan Mock API dari DummyJSON.

## Fitur Utama
1. **Tambah Data (POST):** Menambah data produk baru ke server DummyJSON dan memperbarui list UI secara dinamis.
2. **Edit Data (PUT):** Mengubah data nama dan harga produk secara langsung pada form, mengirimkan data perubahan, dan meng-update DOM secara *realtime*.
3. **Hapus Data (DELETE):** Menghapus data produk dari server dan menghilangkan elemen HTML terkait secara langsung tanpa reload/refresh halaman.
4. **Error Handling:** Menangkap error (seperti kesalahan URL) menggunakan blok `try...catch` dan menampilkannya berupa alert informatif di halaman web.

## Teknologi Yang Digunakan
- HTML5
- Tailwind CSS v4 (Styling via CDN)
- Vanilla JavaScript (Modern ES6+ dengan `async/await`)
- Fetch API

## Cara Menjalankan Aplikasi
1. *Clone* atau *download* repository ini ke komputer Anda.
2. Pastikan Anda memiliki koneksi internet (karena aplikasi memuat Tailwind CSS dan memanggil DummyJSON API secara online).
3. Buka file `index.html` menggunakan browser kesayangan Anda (Google Chrome, Edge, atau Firefox) dengan cara klik dua kali pada file tersebut.
4. Aplikasi siap digunakan!