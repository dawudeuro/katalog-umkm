# Rencana Katalog: Dapur Sejahtera

## Masalah pelanggan (1 kalimat)
Pelanggan Dapur Sejahtera, toko perlengkapan dapur rumahan, harus menunggu admin mengirim foto produk satu per satu lewat WhatsApp, sehingga sulit mencari barang dan admin menjawab pertanyaan yang sama setiap hari.

## Siapa usahanya
- **Nama:** Dapur Sejahtera (UMKM fiktif untuk studi kasus)
- **Pelanggan:** ibu rumah tangga, anak kos, dan pemilik usaha makanan rumahan yang belanja lewat HP.
- **Kategori produk:** Bahan Dapur (`groceries`), Alat Masak (`kitchen-accessories`), Hiasan Rumah (`home-decoration`). Total 62 produk dari DummyJSON.

## Fitur dan alasan bisnisnya

| Fitur | Alasan bisnis |
|---|---|
| Katalog dari API (`fetch` + `useEffect`) | Admin cukup memperbarui data di satu tempat, tidak kirim foto satu per satu. |
| 3 kondisi tampilan: memuat, gagal (+ coba lagi), hasil kosong (+ reset) | Pelanggan tidak bingung saat sinyal lemah atau kata kuncinya tidak cocok. |
| Cari nama + filter kategori sekaligus | Pertanyaan "ada X nggak?" bisa dijawab pelanggan sendiri dalam hitungan detik. |
| Tombol "Pesan lewat WhatsApp" per produk | Pesan masuk sudah berisi nama dan harga produk, jadi admin langsung tahu barangnya. |
| **Keputusan bisnis:** harga Rupiah + penanganan stok | Lihat bagian di bawah. |

## Urutan pengerjaan (1 fitur per langkah)
1. Ambil data dari 3 endpoint kategori, tampilkan kartu (foto, nama, harga).
2. Tambah state memuat, gagal + coba lagi.
3. Tambah cari + filter kategori (menyaring state `products` di memori, tanpa `fetch` ulang).
4. Tambah hasil kosong + tombol reset.
5. Tambah tombol WhatsApp (`encodeURIComponent`).
6. Terapkan keputusan bisnis (Rupiah + stok).
7. Uji di DevTools (Console, Network, Response) dan sebagai pelanggan, di desktop dan HP.

## Keputusan bisnis

| Pilihan | Kelebihan | Kekurangan |
|---|---|---|
| **A. Harga dalam Rupiah** (dipilih) | Pelanggan lokal langsung paham harga; tidak ada pertanyaan "itu berapa rupiah?" | Kurs tetap (Rp16.500/USD) perlu diperbarui manual. |
| **B. Stok habis & stok menipis** (dipilih) | Pesan untuk barang kosong tidak masuk (tombol mati), dan label "Sisa N" mendorong pelanggan cepat memesan. | Butuh data stok yang selalu benar. |
| C. Label promo | Menarik perhatian | Tanpa data diskon nyata, mudah terasa menipu. |

**Alasan memilih A + B:** dua hal ini paling sering membuat admin menjawab pertanyaan yang sama ("berapa?" dan "masih ada?"). Harga dibulatkan ke Rp500 terdekat supaya terasa seperti harga toko sungguhan.
