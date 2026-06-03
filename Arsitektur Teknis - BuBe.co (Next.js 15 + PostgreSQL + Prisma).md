## 1. Desain Arsitektur

```mermaid
flowchart TB
  U["Pengguna (Pelanggan/Admin)"] --> FE["Next.js 15 (App Router)"]
  FE --> UI["UI (React + Tailwind)"]
  FE --> R["Routing + Server Components"]
  FE --> API["Route Handlers / Server Actions"]
  API --> S["Layanan Domain (Order, Produk, Voucher, Blog)"]
  S --> D["Prisma ORM"]
  D --> DB["PostgreSQL"]
  FE --> EXT["Layanan Eksternal (Opsional)"]
  EXT --> GA["Google Analytics (GA4)"]
  EXT --> PIX["Meta Pixel"]
  EXT --> MAIL["SMTP/Email Provider"]
```

Prinsip:
- Fokus pada arsitektur monolit Next.js (frontend + backend) agar mudah deploy ke Vercel
- Data access hanya melalui Prisma untuk konsistensi dan keamanan
- Auth berbasis JWT menggunakan cookie httpOnly; role-based access untuk admin

## 2. Deskripsi Teknologi
- Frontend: Next.js 15 + React + Tailwind CSS
- Backend: Next.js Route Handlers + Server Actions (Node runtime)
- Database: PostgreSQL
- ORM: Prisma
- Auth: JWT (cookie httpOnly) + password hashing (bcrypt)
- Upload gambar: penyimpanan berbasis URL (tahap awal) + opsi integrasi storage (S3/R2) kemudian
- PDF: generator invoice sisi server (Node runtime)
- Email: Node mailer melalui SMTP/provider (diatur via env)
- Observability: basic logging tanpa data sensitif; error boundaries

## 3. Definisi Route
Catatan: struktur mengacu pada App Router.

| Route | Tujuan |
|---|---|
| / | Home |
| /shop | Katalog produk + filter/sorting |
| /kategori/[slug] | Listing produk per kategori |
| /produk/[slug] | Detail produk |
| /keranjang | Keranjang belanja |
| /checkout | Checkout |
| /pembayaran/[orderId] | Instruksi pembayaran + status |
| /pengiriman/[orderId] | Informasi pengiriman + tracking |
| /akun | Dashboard akun pelanggan |
| /akun/wishlist | Wishlist |
| /akun/pesanan | Riwayat pesanan |
| /tentang | Tentang BuBe.co |
| /kontak | Kontak |
| /blog | Listing artikel |
| /blog/[slug] | Detail artikel |
| /admin | Admin dashboard (protected) |
| /admin/produk | CRUD produk |
| /admin/kategori | CRUD kategori |
| /admin/pesanan | Kelola pesanan |
| /admin/pembayaran | Kelola pembayaran |
| /admin/pelanggan | Kelola pelanggan |
| /admin/voucher | Kelola voucher |
| /admin/blog | Kelola blog |
| /admin/laporan | Laporan penjualan |

## 4. Definisi API
Pendekatan: gunakan Route Handlers untuk endpoint publik/terproteksi dan Server Actions untuk form submission internal.

### 4.1 Auth
- POST /api/auth/register
  - Request:
    - email: string
    - password: string
    - name: string
  - Response:
    - user: { id, email, name }
- POST /api/auth/login
  - Request:
    - email: string
    - password: string
  - Response:
    - user: { id, email, name, role }
    - Set-Cookie: access_token (httpOnly)
- POST /api/auth/logout
  - Response: clear cookie
- GET /api/auth/me
  - Response: user profil ringkas (dari JWT + DB)

### 4.2 Produk & Katalog
- GET /api/products
  - Query: q, category, size, color, minPrice, maxPrice, sort, page
  - Response: { items, pagination }
- GET /api/products/[idOrSlug]
- GET /api/categories

### 4.3 Keranjang (Server-side untuk user login, client-side fallback untuk guest)
- GET /api/cart
- POST /api/cart/items
- PATCH /api/cart/items/[id]
- DELETE /api/cart/items/[id]

### 4.4 Checkout & Order
- POST /api/checkout
  - Request:
    - addressId | address payload
    - shippingMethodId
    - paymentMethodId
    - voucherCode? string
    - items[]: { variantId, qty }
  - Response:
    - order: { id, status, totals }
    - payment: { method, instructions }
- GET /api/orders (akun pelanggan)
- GET /api/orders/[id]
- PATCH /api/admin/orders/[id] (admin: update status + resi)

### 4.5 Voucher & Flash Sale
- POST /api/vouchers/validate
- CRUD admin: /api/admin/vouchers

### 4.6 Review
- POST /api/reviews (hanya user yang pernah membeli)
- GET /api/products/[id]/reviews

### 4.7 Blog
- GET /api/blog/posts
- GET /api/blog/posts/[slug]
- CRUD admin: /api/admin/blog/posts

## 5. Diagram Arsitektur Server

```mermaid
flowchart LR
  H["Route Handler / Server Action"] --> V["Validasi (Zod)"]
  V --> C["Controller (Tipis)"]
  C --> S["Service (Business Rules)"]
  S --> R["Repository (Prisma)"]
  R --> DB["PostgreSQL"]
```

## 6. Model Data

### 6.1 ERD
```mermaid
erDiagram
  USER ||--o{ ADDRESS : has
  USER ||--o{ ORDER : places
  USER ||--o{ WISHLIST_ITEM : has
  USER ||--o{ REVIEW : writes

  CATEGORY ||--o{ PRODUCT : contains
  PRODUCT ||--o{ PRODUCT_IMAGE : has
  PRODUCT ||--o{ PRODUCT_VARIANT : has
  PRODUCT ||--o{ REVIEW : receives

  ORDER ||--|{ ORDER_ITEM : includes
  PRODUCT_VARIANT ||--o{ ORDER_ITEM : referenced_by

  VOUCHER ||--o{ ORDER : applied_to

  BLOG_POST ||--o{ BLOG_TAG : tagged
```

### 6.2 Definisi DDL (Ringkas)
Catatan: implementasi final memakai Prisma schema, namun DDL berikut membantu memahami struktur.

```sql
create table users (
  id uuid primary key,
  email text not null unique,
  password_hash text not null,
  name text not null,
  role text not null default 'CUSTOMER',
  created_at timestamptz not null default now()
);

create table categories (
  id uuid primary key,
  name text not null,
  slug text not null unique,
  created_at timestamptz not null default now()
);

create table products (
  id uuid primary key,
  category_id uuid references categories(id) on delete set null,
  name text not null,
  slug text not null unique,
  description text not null,
  price integer not null,
  compare_at_price integer,
  is_active boolean not null default true,
  created_at timestamptz not null default now()
);

create table product_variants (
  id uuid primary key,
  product_id uuid not null references products(id) on delete cascade,
  size text not null,
  color text not null,
  sku text unique,
  stock integer not null default 0
);

create table orders (
  id uuid primary key,
  user_id uuid references users(id) on delete set null,
  status text not null,
  payment_status text not null,
  shipping_status text not null,
  subtotal integer not null,
  discount_total integer not null default 0,
  shipping_total integer not null default 0,
  grand_total integer not null,
  voucher_id uuid references vouchers(id) on delete set null,
  tracking_number text,
  created_at timestamptz not null default now()
);

create table order_items (
  id uuid primary key,
  order_id uuid not null references orders(id) on delete cascade,
  variant_id uuid not null references product_variants(id) on delete restrict,
  qty integer not null,
  unit_price integer not null,
  line_total integer not null
);
```

## 7. Keamanan
- JWT disimpan di cookie httpOnly, sameSite Lax, secure di production
- Password hashing menggunakan bcrypt (salt)
- Proteksi CSRF untuk action sensitif (double-submit / token per form)
- Validasi input di server (schema) + sanitasi rich text blog
- Rate limiting untuk login, form kontak, review
- Role-based access: semua /admin dan /api/admin hanya untuk role ADMIN

## 8. SEO, Analytics, Pixel
- Metadata per halaman via Next.js Metadata API
- Sitemap & robots otomatis
- Product schema dan Article schema
- Google Analytics dan Meta Pixel dipasang via ID dari environment variables (tanpa hardcode)

## 9. Deploy (Vercel + PostgreSQL)
- Build dan runtime mengikuti App Router (SSR/SSG sesuai halaman)
- Prisma migrate saat CI/CD (atau manual), gunakan connection pooling bila perlu
- Konfigurasi env:
  - DATABASE_URL
  - JWT_SECRET
  - GA_MEASUREMENT_ID (opsional)
  - META_PIXEL_ID (opsional)
  - WHATSAPP_NUMBER (opsional)
  - SMTP_* (opsional)
