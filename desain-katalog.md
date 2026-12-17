# Desain Katalog: Dapur Sejahtera

## Arah seni: "piring enamel"
Terinspirasi alat dapur enamel lama: permukaan putih kebiruan, bibir biru kobalt, dan label harga kuning kunyit.

| Peran | Warna |
|---|---|
| Latar halaman | `#EEF1F4` |
| Permukaan kartu | `#FFFFFF` |
| Tinta (teks utama) | `#141B2D` |
| Kobalt (aksen, tombol) | `#2346C9` |
| Kunyit (label harga) | `#F2B33D` |
| Teks redup | `#5B6375` |
| Garis rambut | `#D8DDE6` |
| Merah stok habis | `#B4232C` |

- **Font:** Bricolage Grotesque (judul) + Plus Jakarta Sans (isi), angka harga `tabular-nums`.
- **Momen tanda tangan:** label harga kuning kunyit dengan bibir kobalt, seperti label harga yang ditempel di rak toko.

## Urutan info di kartu produk
1. Foto (rasio 4:3, `loading="lazy"`)
2. Kategori (teks kecil redup)
3. Nama produk
4. Label harga Rupiah + status stok ("Sisa N" bila ≤ 10, "Stok habis" bila 0)
5. Tombol "Pesan lewat WhatsApp" (mati bila stok habis)

## Posisi cari & filter
- Bilah cari + chip kategori **menempel di atas (sticky)** saat menggulir, mudah dijangkau jempol di HP.
- Jumlah hasil ditampilkan ("12 produk") dan diumumkan ke pembaca layar (`aria-live`).

## Grid responsif
- HP (< 600 px): 1 kolom
- Tablet: 2 kolom
- Desktop (≥ 1000 px): 3 kolom, ≥ 1300 px: 4 kolom

## Teks ramah pelanggan untuk 5 kondisi
| Kondisi | Teks |
|---|---|
| Memuat | "Sebentar ya, rak produk sedang disiapkan..." (+ kartu kerangka) |
| Gagal memuat | "Katalog belum bisa dibuka. Cek koneksi internetmu, lalu coba lagi." + tombol **Coba lagi** |
| Hasil kosong | "Belum ada produk yang cocok dengan pencarianmu." + tombol **Lihat semua produk** |
| Stok habis | Label "Stok habis", tombol berubah jadi "Stok habis" dan tidak bisa ditekan |
| Foto gagal dimuat | Kotak abu-abu bertuliskan "Foto belum tersedia" |

## Poles 17 Des 2026: supaya tidak monoton
- **Warna per kategori:** Bahan Dapur hijau daun (`#E2F0E5` / `#2F7A47`), Alat Masak kobalt muda (`#E2E8FA` / `#2346C9`), Hiasan Rumah terakota (`#FBE8DD` / `#A94E26`). Dipakai di latar foto, titik kategori, dan chip filter.
- **Urutan "Pilihan toko":** produk diselang-seling antarkategori (tidak lagi 27 Bahan Dapur berderet). Ada pilihan urutan harga terendah, harga tertinggi, dan rating tertinggi.
- **Kepala toko kobalt** dengan tiga piring enamel berisi produk rating tertinggi tiap kategori, serta angka ringkas (jumlah produk, kategori, 1 klik ke WhatsApp).
- **Cara pesan 3 langkah** di bawah kepala toko.
- **Baris "Paling disukai pelanggan"** (4 produk rating tertinggi, kartu mini horizontal); hanya tampil saat tidak sedang mencari/memfilter.
- **Pita kartu:** "Favorit" untuk rating ≥ 4,5 dan "Hemat N%" untuk diskon API ≥ 15%. Rating ★ tampil di tiap kartu. Tombol pesan memakai ikon WhatsApp.
- Kartu muncul bertahap (dimatikan bila `prefers-reduced-motion`). Chip menampilkan jumlah produk per kategori.
