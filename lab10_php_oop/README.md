# Lab10Web - PHP OOP dan Framework Modular

Aplikasi latihan Praktikum 10 Pemrograman Web: class & object, class library
(Form, Database), serta kerangka aplikasi modular dengan front controller, routing
whitelist, template, dan URL rewrite (.htaccess). Studi kasus: CRUD **Artikel** dan **Kategori**.

## Kebutuhan
- PHP 8.0+ (ekstensi mysqli, mbstring)
- Apache dengan `mod_rewrite` aktif dan `AllowOverride All` (XAMPP/Laragon)
- MySQL/MariaDB
- Browser dan Visual Studio Code

## Instalasi
1. Salin folder `lab10_php_oop` ke docroot (`htdocs` XAMPP / `www` Laragon).
2. Jalankan Apache dan MySQL.
3. Import `database/latihan_oop.sql` lewat phpMyAdmin (tab Import) atau CLI:
   `mysql -u root -p < database/latihan_oop.sql`
4. Sesuaikan `config.php` (host, username, password, db_name, base_url).
5. Pastikan `RewriteBase` di `.htaccess` sama dengan nama folder project.
6. Buka `http://localhost/lab10_php_oop/`

## Struktur folder
```
lab10_php_oop/
├── .htaccess            URL rewrite ke index.php
├── config.php           konfigurasi database + base_url
├── index.php            front controller, router whitelist, fungsi bantu
├── class/               Form.php, Database.php
├── module/
│   ├── artikel/         index, tambah, ubah, hapus (+ _form.php)
│   └── kategori/        index, tambah, ubah, hapus (+ _form.php)
├── template/            header, sidebar, footer
├── assets/style.css
├── database/latihan_oop.sql
└── mobil.php, mahasiswa.php, produk.php,      latihan class/object
    form_input.php, db_test.php, simpan_user.php   latihan Form & Database
```

## Daftar route
| URL | Keterangan |
|---|---|
| `/artikel/index` | daftar artikel (default) |
| `/artikel/tambah` | form tambah artikel |
| `/artikel/ubah?id=N` | form ubah artikel |
| `/artikel/hapus` | hapus artikel (POST + token CSRF) |
| `/kategori/index`, `/tambah`, `/ubah?id=N`, `/hapus` | CRUD kategori |
| selain di atas | halaman 404 |

(Semua diawali `/lab10_php_oop`.)

## Langkah pengujian
1. Buka `mobil.php`, `mahasiswa.php`, `produk.php` dan amati hasil object.
2. Buka `form_input.php`, uji semua tipe input (termasuk checkbox multi-nilai).
3. Buka `db_test.php` untuk uji koneksi; `simpan_user.php` untuk integrasi Form + Database.
4. Uji CRUD kategori, lalu CRUD artikel (coba input tanda kutip `' "` dan `<script>`).
5. Uji validasi: kosongkan judul/isi, pastikan pesan error muncul tanpa menghapus input.
6. Akses `/lab10_php_oop/admin/rahasia` dan `/lab10_php_oop/artikel/xyz` -> harus 404.

## Kendala dan solusi
(Isi dengan kendala yang Anda alami selama praktikum beserta solusinya.)
