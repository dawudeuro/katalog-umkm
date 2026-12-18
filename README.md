# Dapur Sejahtera · Katalog Produk UMKM Berbasis API

Mini portofolio studi kasus **Digital Skill Fair 56.0 (Dibimbing), Day 3**.

## Masalah klien
Sebuah UMKM mengirim foto produk satu per satu lewat WhatsApp. Pelanggan sulit mencari produk, dan admin menjawab pertanyaan yang sama setiap hari.

## Solusi
Katalog online untuk **Dapur Sejahtera** (UMKM fiktif, toko perlengkapan dapur rumahan) yang:

- mengambil 62 produk dari [DummyJSON](https://dummyjson.com) (3 kategori) dengan React `useState` + `useEffect` + `fetch`;
- menangani 3 kondisi: **memuat** (kartu kerangka), **gagal** (tombol *Coba lagi*), dan **hasil kosong** (tombol *Lihat semua produk*);
- bisa **cari nama + filter kategori sekaligus**, menyaring data di memori tanpa `fetch` ulang;
- punya **keranjang belanja**: jumlah barang bisa diatur sampai batas stok, total dihitung otomatis, dan isinya tersimpan di `localStorage` sehingga tidak hilang saat halaman dimuat ulang;
- mengirim **satu pesan WhatsApp gabungan** berisi daftar barang, jumlah, dan total (`encodeURIComponent`);
- membagi produk menjadi **12 per halaman** (6 halaman untuk 62 produk). Data diambil sekali lalu dipotong dengan `slice`, jadi pindah halaman tidak memanggil API lagi.

## Keputusan bisnis
1. **Harga dalam Rupiah.** Harga USD dikonversi (kurs tetap Rp16.500) dan dibulatkan ke Rp500 terdekat, supaya pelanggan lokal tidak perlu bertanya "itu berapa rupiah?".
2. **Penanganan stok.** Stok ≤ 10 diberi label "Sisa N" untuk mendorong pelanggan segera memesan. Stok 0 diberi label "Stok habis" dan tombolnya dimatikan, supaya admin tidak menerima pesanan untuk barang kosong.

## Cara menjalankan
Cukup buka `index.html` lewat server statis apa saja, misalnya:

```bash
python3 -m http.server 5180
# buka http://127.0.0.1:5180
```

Tambahkan `?gagal=1` di URL untuk melihat tampilan saat katalog gagal dimuat.

## Pengaturan
Nomor WhatsApp, kurs, batas stok tipis, dan jumlah produk per halaman ada di bagian atas skrip `index.html` (`WA_NUMBER`, `KURS_USD_KE_RUPIAH`, `BATAS_STOK_TIPIS`, `PER_HALAMAN`).

## Proses
Dikerjakan dengan alur *vibe coding* dari kelas: rencana ([rencana-katalog.md](rencana-katalog.md)) → desain ([desain-katalog.md](desain-katalog.md)) → bangun bertahap → uji di DevTools dan sebagai pelanggan (desktop 1280 px dan HP 390 px). Dibangun bersama AI coding assistant.
