## 1. Gambaran Produk
BuBe.co adalah website e-commerce fashion wanita modern dan premium untuk belanja tunik, blouse, dress, outer, setelan wanita, dan hijab.
- Tujuan: memudahkan pelanggan menemukan produk yang elegan & nyaman, checkout cepat, serta pengalaman brand yang terasa premium di desktop dan mobile
- Target: wanita 18–45 tahun yang butuh outfit harian hingga formal dengan citra feminin, anggun, berkelas

## 2. Fitur Inti

### 2.1 Peran Pengguna
| Peran | Metode Registrasi | Izin Utama |
|------|---------------------|-----------|
| Pelanggan | Email + password | Jelajah katalog, wishlist, keranjang, checkout, review, lihat riwayat & tracking pesanan |
| Admin | Email + password (role admin) | Kelola produk/kategori, pesanan, pembayaran, pelanggan, voucher, blog, laporan & statistik |

### 2.2 Modul Fitur
1. **Home**: hero, koleksi terbaru, produk terlaris, kategori, testimoni, newsletter, feed Instagram, footer
2. **Shop/Katalog**: pencarian, filter (kategori/ukuran/warna/harga), sorting, grid produk, pagination
3. **Kategori**: landing per kategori (Tunik, Dress, Blouse, Kemeja Wanita, Outer, Setelan Wanita, Hijab)
4. **Detail Produk**: galeri HD + zoom, deskripsi, size chart, varian (ukuran S–XXL, warna), stok, review, produk terkait, add to cart, buy now
5. **Keranjang**: update qty, hapus item, ringkasan biaya, kode voucher
6. **Checkout**: alamat, metode pengiriman, metode pembayaran, ringkasan, konfirmasi
7. **Pembayaran**: pilihan metode (QRIS, transfer bank, VA, e-wallet, kartu) + instruksi pembayaran & status
8. **Pengiriman**: pilihan kurir (JNE, J&T, SiCepat, AnterAja, Ninja, POS) + estimasi & tracking link/nomor resi
9. **Akun Pelanggan**: registrasi/login, profil, wishlist, riwayat pesanan, detail pesanan, tracking
10. **Tentang**: cerita brand, visi misi, nilai brand
11. **Kontak**: WhatsApp, email, form kontak, Google Maps
12. **Blog Fashion**: daftar artikel, detail artikel, kategori/tag, SEO
13. **Admin Dashboard**: statistik ringkas, tabel data, form CRUD, laporan

### 2.3 Detail Halaman
| Nama Halaman | Modul | Deskripsi Fitur |
|---|---|---|
| Home | Hero | Banner premium dengan slogan “BuBe.co – Elegance in Every Style”, CTA “Belanja Sekarang”, animasi halus, responsif |
| Home | Koleksi Terbaru | Carousel/grid produk terbaru dari katalog, badge “New”, link ke Shop |
| Home | Produk Terlaris | Produk dengan metrik populer (penjualan/klik), badge “Best Seller” |
| Home | Kategori | Kartu kategori dengan visual editorial, link ke halaman kategori |
| Home | Testimoni | Slider testimoni + rating, kutipan pendek, nama kota |
| Home | Newsletter | Form email + persetujuan, pesan benefit, konfirmasi sukses |
| Home | Instagram Feed | Grid preview, link ke profil/hashtag (data statis/opsional integrasi) |
| Shop | Search + Filter | Debounce search, filter multi (kategori/ukuran/warna/harga), sorting (terbaru, terlaris, harga) |
| Kategori | Landing | Header kategori, deskripsi singkat, filter/sorting yang sama dengan Shop |
| Detail Produk | Galeri + Zoom | Galeri multi foto, zoom/expand modal, gunakan image optimization |
| Detail Produk | Varian | Pilih ukuran S–XXL dan warna, validasi stok, tampilkan sisa stok jika rendah |
| Detail Produk | Size Chart | Tabel ukuran per kategori, dapat dibuka di modal |
| Detail Produk | Review | List + ringkasan rating, pelanggan terverifikasi (berdasarkan order) |
| Detail Produk | Related | Produk terkait (kategori sama/atribut mirip) |
| Keranjang | Voucher | Input kode voucher, validasi rules, update total |
| Checkout | Alamat | Simpan multi alamat, pilih alamat default, validasi nomor HP |
| Checkout | Pengiriman | Pilih kurir + layanan, hitung ongkir (mode sederhana: tarif tabel; mode lanjutan: integrasi aggregator) |
| Checkout | Pembayaran | Pilih metode, tampilkan instruksi, buat order dengan status “Menunggu Pembayaran” |
| Pembayaran | Instruksi | Halaman detail pembayaran per order (QR/nomor VA/instruksi), tombol konfirmasi bayar (opsional) |
| Pengiriman | Tracking | Tampilkan nomor resi, status, link tracking (jika tersedia) |
| Akun | Wishlist | Tambah/hapus wishlist, sinkron login, guest fallback (local) |
| Akun | Riwayat Pesanan | List order + status, detail order, unduh invoice PDF |
| Kontak | Form Kontak | Kirim pesan (email/admin inbox), anti-spam basic (rate limit/captcha opsional) |
| Blog | Listing + Detail | Artikel dengan cover image, rich text/MDX, breadcrumb, meta SEO |
| Admin | Kelola Produk | CRUD produk, varian (warna/ukuran), stok, foto, pricing, flash sale |
| Admin | Kelola Pesanan | Update status order (diproses/dikirim/selesai), input resi, export |
| Admin | Kelola Voucher | CRUD voucher (persen/nominal), aturan min belanja, periode, kuota |
| Admin | Kelola Blog | CRUD artikel, draft/publish, kategori/tag |
| Admin | Laporan | Ringkasan penjualan, top produk, periode, export CSV |

## 3. Proses Inti
Alur pelanggan berfokus pada browsing cepat, memilih varian yang tepat (ukuran/warna), lalu checkout tanpa friksi; admin mengelola stok dan pemrosesan pesanan.

```mermaid
flowchart TD
  A["Pelanggan membuka Home/Shop"] --> B["Cari & filter produk"]
  B --> C["Buka Detail Produk"]
  C --> D["Pilih ukuran/warna"]
  D --> E["Tambah ke Keranjang atau Beli Sekarang"]
  E --> F["Keranjang: cek item + masukkan voucher"]
  F --> G["Checkout: alamat + pengiriman + pembayaran"]
  G --> H["Order dibuat: Menunggu Pembayaran"]
  H --> I["Pelanggan melakukan pembayaran"]
  I --> J["Admin verifikasi pembayaran / otomatis (opsional)"]
  J --> K["Admin proses & kirim pesanan + input resi"]
  K --> L["Pelanggan tracking pesanan"]
  L --> M["Order selesai + pelanggan memberi review"]
```

```mermaid
flowchart TD
  A["Admin login"] --> B["Dashboard statistik"]
  B --> C["Kelola Produk/Kategori"]
  B --> D["Kelola Pesanan"]
  D --> E["Update status + input resi"]
  B --> F["Kelola Voucher/Flash Sale"]
  B --> G["Kelola Blog"]
  B --> H["Laporan penjualan"]
```

## 4. Desain Antarmuka

### 4.1 Gaya Desain
- Arah desain: editorial premium (magazine-like) + clean luxury, fokus tipografi, whitespace, dan detail emas halus
- Palet warna:
  - Beige/Cream/Putih untuk background dan surface
  - Soft Pink sebagai aksen feminin
  - Gold sebagai highlight premium (border/ikon/CTA kecil), gunakan hemat agar terasa eksklusif
- Tipografi:
  - Display: font serif modern untuk judul (nuansa elegan)
  - Body: sans yang lembut, mudah dibaca (untuk deskripsi dan UI)
- Tombol:
  - Primary: latar gelap/soft gold dengan teks putih/cream, hover dengan transisi halus
  - Secondary: outline gold/soft pink, background transparan
- Layout:
  - Desktop-first dengan grid editorial (12 kolom), hero besar, foto produk dominan
  - Komponen kartu produk rapi, fokus foto, badge kecil
- Animasi:
  - Micro-interactions halus (hover lift, fade-in stagger, skeleton loading)
  - Transisi halaman minimal dan elegan

### 4.2 Ringkasan Desain per Halaman
| Nama Halaman | Modul | Elemen UI |
|---|---|---|
| Home | Hero | Background gradient mesh beige + grain, headline besar, CTA kontras, highlight gold tipis |
| Home | Section Produk | Grid 2–4 kolom (responsif), quick add/wishlist, badge (New/Best) |
| Shop | Filter Sidebar/Sheet | Desktop: sidebar; Mobile: bottom sheet; chips filter aktif; sorting dropdown |
| Detail Produk | Galeri | Layout editorial: gallery kiri, info kanan; sticky panel; zoom modal |
| Keranjang/Checkout | Summary | Card ringkasan sticky, form input rapih, state error jelas |
| Akun | Tabs | Navigasi akun dengan tabs/side nav, list pesanan, status badge |
| Blog | Artikel | Layout reading nyaman, typography scale, TOC (opsional), sharing |
| Admin | Data Table | Tabel dengan search, filter, pagination, drawer/modal untuk form CRUD |

### 4.3 Responsivitas
- Mobile: navigasi sederhana, filter sebagai sheet, CTA mudah dijangkau, optimasi gambar
- Tablet: grid menengah, hero tetap besar namun ringkas
- Desktop: layout editorial penuh, whitespace luas, hover interactions aktif

### 4.4 SEO & Performa (Target)
- SEO: metadata lengkap per halaman, OpenGraph, schema.org (Product, Article), sitemap.xml, robots.txt
- Performa: optimasi image (lazy, responsive sizes), caching, streaming SSR, bundling minimal
- Aksesibilitas: fokus state, kontras memadai, navigasi keyboard, alt text wajib

## 5. Batasan & Asumsi Implementasi
- Pembayaran & ongkir tahap awal menampilkan pilihan metode + instruksi; integrasi gateway/aggregator dapat ditambahkan tanpa mengubah UI utama
- Email notifikasi memerlukan kredensial SMTP/Email provider di environment variable
- Instagram feed dapat berupa statis/placeholder data (tanpa API) untuk menjaga stabilitas dan kecepatan, dengan opsi integrasi kemudian
