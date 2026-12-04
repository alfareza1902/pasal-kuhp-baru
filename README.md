# Pasal KUHP Baru

Website buku pedoman **KUHP Baru** dengan UI/UX interaktif. Pengunjung dapat menelusuri pasal per kategori beserta status pasalnya, dan membaca berita hukum terkait. Konten dikelola melalui panel admin.

## Fitur

- **Daftar & detail pasal** dengan kategori dan status pasal (berlaku, kadaluwarsa, berubah, uji coba)
- **Berita**: daftar berita, filter per kategori, berita unggulan, dan halaman penulis
- **Panel admin (Filament)** untuk mengelola pasal, kategori pasal, berita, kategori berita, dan penulis
- Optimasi performa halaman (lazy loading, preload), lihat [PERFORMANCE_OPTIMIZATION.md](PERFORMANCE_OPTIMIZATION.md)

## Teknologi

- Laravel 12 (PHP 8.2+)
- Filament 3 (admin panel)
- Tailwind CSS 4 + Vite
- SQLite (default, bisa diganti MySQL)

## Step to reproduce

Prasyarat: PHP 8.2+, Composer, Node.js 18+, dan Git.

1. Clone repository dan install dependensi:

   ```bash
   git clone https://github.com/alfareza1902/pasal-kuhp-baru.git
   cd pasal-kuhp-baru
   composer install
   npm install
   ```

2. Siapkan file environment dan application key:

   ```bash
   cp .env.example .env        # Windows PowerShell: copy .env.example .env
   php artisan key:generate
   ```

3. Siapkan database (default SQLite) dan link storage untuk upload gambar:

   ```bash
   php artisan migrate         # jawab "yes" bila diminta membuat database.sqlite
   php artisan storage:link
   ```

   Untuk MySQL, ubah `DB_CONNECTION`, `DB_DATABASE`, `DB_USERNAME`, dan `DB_PASSWORD` di `.env` sebelum migrate.

4. Buat akun admin untuk panel Filament:

   ```bash
   php artisan make:filament-user
   ```

5. Build aset dan jalankan server:

   ```bash
   npm run build
   php artisan serve
   ```

   Atau untuk mode development (server + Vite sekaligus): `composer run dev`.

6. Buka:
   - Website: http://localhost:8000
   - Panel admin: http://localhost:8000/admin (login dengan akun dari langkah 4), lalu isi kategori, pasal, dan berita.

## Rute utama

| URL | Halaman |
|---|---|
| `/` | Landing page |
| `/pasal`, `/pasal/{id}` | Daftar dan detail pasal |
| `/news`, `/news/{slug}` | Daftar dan detail berita |
| `/news/category/{slug}` | Berita per kategori |
| `/author/{username}` | Profil penulis |
| `/admin` | Panel admin Filament |
