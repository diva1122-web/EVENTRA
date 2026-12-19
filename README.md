<<<<<<< HEAD
# Eventra. — Platform Event & Seminar (Laravel CRUD)

Aplikasi web fullstack berbasis **Laravel** dan **MySQL/SQLite** untuk mengelola event, seminar, peserta, tiket, kuota kursi, dan check-in dengan desain **Editorial Obsidian Sidebar** (`Space Grotesk` + `Inter`, palet `#121216`, `#faf8f5`, `#f97316`).

---

## ✨ Fitur Utama

- **Autentikasi Split-Screen**: Login, registrasi panitia, toggle password, proteksi rute, dan logout.
  - Akun Demo Default: Username `admin` | Password `admin123`
- **CRUD Peserta & Tiket (`/dashboard`, `/registrasi`)**:
  - Modal interaktif (Tambah, Edit, Detail & Update Status Cepat, Hapus) + halaman dedicated
  - **Kalkulator Harga Tiket Otomatis**: `Reguler` (harga dasar), `VIP` (+Rp 100.000), `Mahasiswa` (diskon 50%)
  - **Cek Kuota Kursi Realtime** di server & form (`/events/{id}/kuota`)
  - **Anti Duplikat Email** per event aktif
  - **Check-in 1-Klik** langsung dari tabel atau halaman tiket
  - **E-Ticket / Conference Pass Siap Cetak** (`/registrasi/{id}`) lengkap dengan barcode visual & tombol cetak
- **CRUD Katalog Event & Seminar (`/events`)**:
  - Kartu event dengan cover kategori (Teknologi, Workshop, Bisnis, Desain, Akademik, Karier)
  - Progress bar keterisian kuota & filter kategori/format (`Offline`, `Online`, `Hybrid`)
- **Agenda Timeline (`/agenda`)**: Tampilan kronologis dikelompokkan per bulan.

---

## 🚀 Cara Menjalankan di CMD (Windows)

```cmd
cd C:\Users\Acer\.gemini\antigravity\scratch\eventra-seminar-laravel
```

### Opsi A — MySQL (XAMPP)
1. Start **MySQL** di XAMPP Control Panel.
2. Buat database `db_eventra`:
   ```cmd
   C:\xampp\mysql\bin\mysql.exe -u root -e "CREATE DATABASE IF NOT EXISTS db_eventra CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
   ```
3. Jalankan migrasi & seeder (atau import `database\db_eventra.sql` lewat phpMyAdmin):
   ```cmd
   php artisan migrate --seed
   ```
4. Jalankan server:
   ```cmd
   php artisan serve
   ```

### Opsi B — SQLite (Tanpa XAMPP)
Ubah `DB_CONNECTION=sqlite` di `.env`, lalu:
```cmd
type nul > database\database.sqlite
php artisan migrate --seed
php artisan serve
```

Buka browser di **`http://127.0.0.1:8000`**.

---

## 🧪 Pengujian Otomatis

```cmd
php artisan test
```
=======
# EVENTRA
>>>>>>> d489cf309abedc4108c194ee93fa181b31993eaa
