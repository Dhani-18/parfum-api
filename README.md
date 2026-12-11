# Parfum API — Katalog Parfum

API JSON statis untuk proyek katalog parfum. Host di GitHub, lalu baca lewat
link raw (langsung menampilkan JSON saat dibuka), pola yang sama seperti
API REMED 3015 dan Glowpedia 3009.

## Endpoint (setelah di-push ke GitHub)

Ganti `Dhani-18` dengan username GitHub pemilik tugas:

- Daftar semua parfum: `https://raw.githubusercontent.com/Dhani-18/parfum-api/main/api/parfum.json`
- Detail satu parfum: `https://raw.githubusercontent.com/Dhani-18/parfum-api/main/api/parfum/1.json`
- Daftar brand: `https://raw.githubusercontent.com/Dhani-18/parfum-api/main/api/brand.json`
- Daftar kategori aroma: `https://raw.githubusercontent.com/Dhani-18/parfum-api/main/api/kategori.json`

Link daftar parfum itulah yang didaftarkan sebagai **link API** ke dosen /
spreadsheet tema.

## Isi data

25 parfum kurasi (23 brand, termasuk brand lokal Indonesia
HMNS, Saff & Co., Mykonos, Scarlett, dan Kahf; 8 kategori aroma: Aquatic, Aromatic, Citrus, Floral, Fruity, Gourmand, Oriental, Woody).
Setiap item berisi: `id`, `nama`, `brand`, `kategori_aroma`, `konsentrasi`,
`gender`, `ukuran_ml`, `harga_contoh_rupiah`, `stok`, `rating_contoh`,
`top_notes`, `middle_notes`, `base_notes`, `deskripsi`, dan `foto`
(URL gambar network, siap untuk `Image.network` / thumbnail katalog).

Catatan kejujuran data: harga dan rating adalah **contoh untuk keperluan
katalog/demo** (karena itu nama field-nya `harga_contoh_rupiah` dan
`rating_contoh`), bukan harga pasar real-time. Foto adalah foto ilustrasi
parfum dari Unsplash, bukan foto botol produk persisnya.

## Cara push

1. Buat repo publik baru bernama `parfum-api` di akun GitHub pemilik tugas.
2. Upload isi folder ini (folder `api/` dan `README.md`) ke repo tersebut,
   branch `main`.
3. Buka link raw di atas untuk memastikan JSON tampil.
4. Daftarkan link API tersebut ke dosen/spreadsheet.
