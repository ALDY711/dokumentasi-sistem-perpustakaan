# 📚 Sistem Informasi Perpustakaan Digital

## Dokumentasi Lengkap

---

## 📋 Daftar Isi

1. [Deskripsi Proyek](#-deskripsi-proyek)
2. [Teknologi yang Digunakan](#-teknologi-yang-digunakan)
3. [Struktur Proyek](#-struktur-proyek)
4. [Struktur Database](#-struktur-database)
5. [Entity Relationship Diagram (ERD)](#-entity-relationship-diagram-erd)
6. [Alur Sistem](#-alur-sistem)
7. [Role & Hak Akses](#-role--hak-akses)
8. [Fitur-Fitur Sistem](#-fitur-fitur-sistem)
9. [API Routes](#-api-routes)
10. [Instalasi & Konfigurasi](#-instalasi--konfigurasi)
11. [Akun Demo](#-akun-demo)

---

## 📖 Deskripsi Proyek

**Sistem Informasi Perpustakaan Digital** adalah aplikasi web berbasis Laravel yang dirancang untuk mengelola operasional perpustakaan secara digital. Sistem ini memungkinkan pengelolaan:

- **Katalog Buku** - Manajemen data buku lengkap dengan kategori
- **Keanggotaan** - Manajemen pengguna dengan berbagai level akses
- **Peminjaman** - Proses peminjaman dan pengembalian buku
- **Laporan** - Dashboard dengan statistik perpustakaan

---

## 🎯 Kegunaan dan Fungsi Sistem

### Tujuan Utama

Sistem ini adalah aplikasi web yang dirancang untuk **mengelola operasional perpustakaan secara digital**, menggantikan sistem manual berbasis kertas dengan sistem terkomputerisasi yang lebih efisien.

### Siapa yang Menggunakan Sistem Ini?

| Pengguna | Fungsi |
|----------|--------|
| **Admin** | Mengelola seluruh sistem termasuk user, kategori, buku, dan peminjaman |
| **Pustakawan** | Mengelola koleksi buku dan memproses peminjaman/pengembalian |
| **Anggota** | Mencari buku, meminjam buku, dan melihat riwayat pinjaman |

### Fungsi-Fungsi Utama

#### 1. Manajemen Koleksi Buku
- Menyimpan data buku lengkap (judul, penulis, penerbit, ISBN, tahun, stok, cover)
- Mengelompokkan buku berdasarkan kategori (Fiksi, Non-Fiksi, Sains, Agama, dll)
- Menampilkan katalog buku yang bisa dicari oleh anggota

#### 2. Sistem Peminjaman
- Anggota dapat meminjam buku secara online melalui katalog
- **Periode peminjaman otomatis 14 hari**
- Sistem mencegah peminjaman jika:
  - Stok buku habis (semua sedang dipinjam)
  - Anggota sudah meminjam buku yang sama

#### 3. Pengembalian Buku
- Pustakawan/Admin memproses pengembalian buku
- Sistem mencatat tanggal pengembalian
- Status otomatis berubah: `dipinjam` → `dikembalikan`

#### 4. Manajemen User
- Registrasi anggota baru secara mandiri
- Admin dapat menambah user dengan role tertentu
- Pengaturan hak akses berdasarkan role

#### 5. Dashboard & Statistik
- Menampilkan ringkasan data perpustakaan:
  - Total buku dan kategori
  - Jumlah peminjaman aktif
  - Peminjaman terlambat
  - Aktivitas terbaru

### Alur Kerja Sistem (User Story)

```
👤 ANGGOTA BARU
   └── Daftar akun → Login → Lihat Katalog → Pilih Buku → Klik "Pinjam"
                                                              ↓
📚 SISTEM                                          Validasi stok & duplikasi
                                                              ↓
                                               ✅ Peminjaman tercatat (14 hari)
                                                              ↓
👨‍💼 PUSTAKAWAN                                   Melihat daftar peminjaman
                                                              ↓
                                               Memproses pengembalian buku
                                                              ↓
                                               ✅ Status: Dikembalikan
```

### Manfaat Sistem

| Aspek | Sebelum (Manual) | Sesudah (Digital) |
|-------|------------------|-------------------|
| **Pencatatan** | Buku catatan/kartu | Database otomatis |
| **Pencarian Buku** | Mencari di rak | Pencarian online instan |
| **Stok Buku** | Hitung manual | Kalkulasi otomatis |
| **Peminjaman** | Isi formulir kertas | Klik tombol "Pinjam" |
| **Pengingat Jatuh Tempo** | Tidak ada | Status terlambat otomatis |
| **Laporan** | Tulis manual | Dashboard real-time |

### Cocok Digunakan Untuk
- Perpustakaan Sekolah (SD, SMP, SMA, SMK)
- Perpustakaan Kampus/Universitas
- Perpustakaan Desa/Komunitas
- Taman Bacaan Masyarakat

---

## 🛠 Teknologi yang Digunakan

| Komponen | Teknologi | Versi |
|----------|-----------|-------|
| **Backend Framework** | Laravel | 10.x |
| **Database** | MySQL/MariaDB | 10.4+ |
| **PHP** | PHP | 8.2+ |
| **Frontend** | Blade Template + CSS | - |
| **Build Tool** | Vite | 4.x |
| **Font** | Inter (Google Fonts) | - |

---

## 📁 Struktur Proyek

```
sistem-informasi-perpustakaan-digital/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── AuthController.php        # Autentikasi (login/register/logout)
│   │   │   ├── BookController.php        # CRUD Buku + Katalog
│   │   │   ├── CategoryController.php    # CRUD Kategori
│   │   │   ├── DashboardController.php   # Dashboard berdasarkan role
│   │   │   ├── LoanController.php        # Peminjaman & Pengembalian
│   │   │   └── UserController.php        # CRUD User (Admin only)
│   │   └── Middleware/
│   │       └── RoleMiddleware.php        # Kontrol akses berdasarkan role
│   └── Models/
│       ├── Book.php                      # Model Buku
│       ├── Category.php                  # Model Kategori
│       ├── Loan.php                      # Model Peminjaman
│       └── User.php                      # Model User
├── database/
│   ├── migrations/                       # Migrasi database
│   └── seeders/
│       └── DatabaseSeeder.php            # Data awal
├── resources/
│   └── views/
│       ├── auth/                         # Halaman login/register
│       ├── books/                        # Halaman kelola buku
│       ├── catalog/                      # Halaman katalog publik
│       ├── categories/                   # Halaman kelola kategori
│       ├── dashboard/                    # Halaman dashboard (per role)
│       ├── layouts/                      # Layout utama
│       ├── loans/                        # Halaman peminjaman
│       └── users/                        # Halaman kelola user
├── routes/
│   └── web.php                           # Definisi routes
└── public/
    └── css/
        └── style.css                     # Styling aplikasi
```

---

## 🗄 Struktur Database

### Tabel: `users`

| Kolom | Tipe Data | Keterangan |
|-------|-----------|------------|
| `id` | BIGINT UNSIGNED | Primary Key (Auto Increment) |
| `name` | VARCHAR(255) | Nama lengkap pengguna |
| `email` | VARCHAR(255) | Email unik untuk login |
| `email_verified_at` | TIMESTAMP | Waktu verifikasi email |
| `password` | VARCHAR(255) | Password ter-hash |
| `role` | ENUM('admin', 'pustakawan', 'anggota') | Peran pengguna (default: anggota) |
| `phone` | VARCHAR(255) | Nomor telepon (opsional) |
| `address` | TEXT | Alamat (opsional) |
| `remember_token` | VARCHAR(100) | Token "Remember Me" |
| `created_at` | TIMESTAMP | Waktu pembuatan |
| `updated_at` | TIMESTAMP | Waktu update terakhir |

---

### Tabel: `categories`

| Kolom | Tipe Data | Keterangan |
|-------|-----------|------------|
| `id` | BIGINT UNSIGNED | Primary Key (Auto Increment) |
| `name` | VARCHAR(255) | Nama kategori |
| `description` | TEXT | Deskripsi kategori (opsional) |
| `created_at` | TIMESTAMP | Waktu pembuatan |
| `updated_at` | TIMESTAMP | Waktu update terakhir |

---

### Tabel: `books`

| Kolom | Tipe Data | Keterangan |
|-------|-----------|------------|
| `id` | BIGINT UNSIGNED | Primary Key (Auto Increment) |
| `category_id` | BIGINT UNSIGNED | Foreign Key → categories.id |
| `title` | VARCHAR(255) | Judul buku |
| `author` | VARCHAR(255) | Penulis buku |
| `publisher` | VARCHAR(255) | Penerbit (opsional) |
| `isbn` | VARCHAR(255) | ISBN unik (opsional) |
| `year` | YEAR | Tahun terbit (opsional) |
| `stock` | INT | Jumlah stok (default: 1) |
| `cover` | VARCHAR(255) | Path gambar sampul (opsional) |
| `description` | TEXT | Deskripsi buku (opsional) |
| `created_at` | TIMESTAMP | Waktu pembuatan |
| `updated_at` | TIMESTAMP | Waktu update terakhir |

---

### Tabel: `loans`

| Kolom | Tipe Data | Keterangan |
|-------|-----------|------------|
| `id` | BIGINT UNSIGNED | Primary Key (Auto Increment) |
| `user_id` | BIGINT UNSIGNED | Foreign Key → users.id |
| `book_id` | BIGINT UNSIGNED | Foreign Key → books.id |
| `loan_date` | DATE | Tanggal peminjaman |
| `due_date` | DATE | Tanggal jatuh tempo |
| `return_date` | DATE | Tanggal pengembalian (nullable) |
| `status` | ENUM('dipinjam', 'dikembalikan', 'terlambat') | Status peminjaman |
| `notes` | TEXT | Catatan tambahan (opsional) |
| `created_at` | TIMESTAMP | Waktu pembuatan |
| `updated_at` | TIMESTAMP | Waktu update terakhir |

---

## 📊 Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    users ||--o{ loans : "memiliki"
    books ||--o{ loans : "dipinjam dalam"
    categories ||--o{ books : "memiliki"
    
    users {
        bigint id PK
        string name
        string email UK
        string password
        enum role
        string phone
        text address
        timestamp created_at
        timestamp updated_at
    }
    
    categories {
        bigint id PK
        string name
        text description
        timestamp created_at
        timestamp updated_at
    }
    
    books {
        bigint id PK
        bigint category_id FK
        string title
        string author
        string publisher
        string isbn UK
        year year
        int stock
        string cover
        text description
        timestamp created_at
        timestamp updated_at
    }
    
    loans {
        bigint id PK
        bigint user_id FK
        bigint book_id FK
        date loan_date
        date due_date
        date return_date
        enum status
        text notes
        timestamp created_at
        timestamp updated_at
    }
```

### Relasi Database

| Tabel Asal | Relasi | Tabel Tujuan | Keterangan |
|------------|--------|--------------|------------|
| `books` | Many-to-One | `categories` | Setiap buku memiliki satu kategori |
| `loans` | Many-to-One | `users` | Setiap peminjaman dimiliki oleh satu user |
| `loans` | Many-to-One | `books` | Setiap peminjaman untuk satu buku |
| `categories` | One-to-Many | `books` | Satu kategori dapat memiliki banyak buku |
| `users` | One-to-Many | `loans` | Satu user dapat memiliki banyak peminjaman |

---

## 🔄 Alur Sistem

### Diagram Alur Umum Sistem

```mermaid
flowchart TD
    A[Pengguna Baru] -->|Registrasi| B[Halaman Register]
    B -->|Submit Form| C{Validasi Data}
    C -->|Gagal| B
    C -->|Berhasil| D[Akun Dibuat sebagai Anggota]
    D --> E[Halaman Login]
    
    F[Pengguna Terdaftar] --> E
    E -->|Login| G{Autentikasi}
    G -->|Gagal| E
    G -->|Berhasil| H{Cek Role}
    
    H -->|Admin| I[Dashboard Admin]
    H -->|Pustakawan| J[Dashboard Pustakawan]
    H -->|Anggota| K[Dashboard Anggota]
    
    I --> L[Kelola User]
    I --> M[Kelola Kategori]
    I --> N[Kelola Buku]
    I --> O[Kelola Peminjaman]
    
    J --> N
    J --> O
    
    K --> P[Lihat Katalog]
    K --> Q[Pinjam Buku]
    K --> R[Pinjaman Saya]
```

### Alur Peminjaman Buku

```mermaid
sequenceDiagram
    participant A as Anggota
    participant S as Sistem
    participant DB as Database
    
    A->>S: Akses Katalog Buku
    S->>DB: Query daftar buku
    DB-->>S: Return data buku
    S-->>A: Tampilkan katalog
    
    A->>S: Pilih buku dan klik "Pinjam"
    S->>S: Cek apakah user adalah anggota
    S->>DB: Cek stok tersedia
    DB-->>S: Return stok info
    
    alt Stok Tersedia
        S->>DB: Cek peminjaman aktif user
        DB-->>S: Return data peminjaman
        
        alt Belum Pernah Meminjam Buku Ini
            S->>DB: Buat record peminjaman baru
            Note right of DB: loan_date = today<br/>due_date = +14 hari<br/>status = dipinjam
            DB-->>S: Konfirmasi sukses
            S-->>A: "Buku berhasil dipinjam!"
        else Sudah Meminjam
            S-->>A: "Anda sudah meminjam buku ini!"
        end
    else Stok Habis
        S-->>A: "Buku tidak tersedia!"
    end
```

### Alur Pengembalian Buku

```mermaid
sequenceDiagram
    participant P as Pustakawan/Admin
    participant S as Sistem
    participant DB as Database
    
    P->>S: Akses halaman peminjaman
    S->>DB: Query daftar peminjaman aktif
    DB-->>S: Return data peminjaman
    S-->>P: Tampilkan daftar
    
    P->>S: Klik "Kembalikan" pada peminjaman
    S->>DB: Update record peminjaman
    Note right of DB: return_date = today<br/>status = dikembalikan
    DB-->>S: Konfirmasi sukses
    S-->>P: "Buku berhasil dikembalikan!"
```

---

## 👥 Role & Hak Akses

```mermaid
graph TB
    subgraph "Admin"
        A1[Dashboard Admin]
        A2[Kelola User]
        A3[Kelola Kategori]
        A4[Kelola Buku]
        A5[Kelola Peminjaman]
        A6[Katalog Buku]
    end
    
    subgraph "Pustakawan"
        P1[Dashboard Pustakawan]
        P4[Kelola Buku]
        P5[Kelola Peminjaman]
        P6[Katalog Buku]
    end
    
    subgraph "Anggota"
        AN1[Dashboard Anggota]
        AN2[Katalog Buku]
        AN3[Pinjam Buku]
        AN4[Pinjaman Saya]
    end
```

### Matriks Hak Akses

| Fitur | Admin | Pustakawan | Anggota |
|-------|:-----:|:----------:|:-------:|
| Dashboard | ✅ (Admin View) | ✅ (Pustakawan View) | ✅ (Anggota View) |
| Katalog Buku | ✅ | ✅ | ✅ |
| Detail Buku | ✅ | ✅ | ✅ |
| Pinjam Buku | ❌ | ❌ | ✅ |
| Pinjaman Saya | ❌ | ❌ | ✅ |
| CRUD Buku | ✅ | ✅ | ❌ |
| CRUD Peminjaman | ✅ | ✅ | ❌ |
| Kembalikan Buku | ✅ | ✅ | ❌ |
| CRUD Kategori | ✅ | ❌ | ❌ |
| CRUD User | ✅ | ❌ | ❌ |

---

## ✨ Fitur-Fitur Sistem

### 1. **Autentikasi**
- ✅ Login dengan email & password
- ✅ Registrasi anggota baru
- ✅ Remember me
- ✅ Logout

### 2. **Dashboard**
- ✅ Statistik total buku, kategori, peminjaman aktif
- ✅ View berbeda sesuai role
- ✅ Peminjaman terbaru (Admin/Pustakawan)
- ✅ User terbaru (Admin)
- ✅ Peminjaman terlambat (Pustakawan)
- ✅ Pinjaman saya (Anggota)

### 3. **Katalog Buku**
- ✅ Daftar buku dengan pagination (12 per halaman)
- ✅ Detail buku dengan informasi lengkap
- ✅ Buku terkait berdasarkan kategori
- ✅ Indikator ketersediaan stok

### 4. **Manajemen Buku** (Admin & Pustakawan)
- ✅ Tambah buku baru dengan upload cover
- ✅ Edit informasi buku
- ✅ Hapus buku (dengan hapus cover dari storage)
- ✅ Validasi ISBN unik

### 5. **Manajemen Kategori** (Admin only)
- ✅ Tambah kategori baru
- ✅ Edit kategori
- ✅ Hapus kategori (hanya jika tidak ada buku)
- ✅ Jumlah buku per kategori

### 6. **Manajemen User** (Admin only)
- ✅ Tambah user baru dengan role
- ✅ Edit user (termasuk ubah role)
- ✅ Hapus user (tidak bisa hapus diri sendiri)
- ✅ Lihat riwayat peminjaman user

### 7. **Peminjaman**
- ✅ Peminjaman otomatis via katalog (Anggota)
- ✅ Input peminjaman manual (Admin/Pustakawan)
- ✅ Pengembalian buku
- ✅ Periode peminjaman 14 hari
- ✅ Deteksi status terlambat
- ✅ Cegah peminjaman duplikat

---

## 🛣 API Routes

### Routes Publik (Tanpa Login)

| Method | URI | Controller | Deskripsi |
|--------|-----|------------|-----------|
| GET | `/` | AuthController@showLogin | Redirect ke login |
| GET | `/login` | AuthController@showLogin | Halaman login |
| POST | `/login` | AuthController@login | Proses login |
| GET | `/register` | AuthController@showRegister | Halaman register |
| POST | `/register` | AuthController@register | Proses register |
| POST | `/logout` | AuthController@logout | Proses logout |

### Routes Authenticated (Semua Role)

| Method | URI | Controller | Deskripsi |
|--------|-----|------------|-----------|
| GET | `/dashboard` | DashboardController@index | Dashboard |
| GET | `/katalog` | BookController@catalog | Katalog buku |
| GET | `/katalog/{book}` | BookController@detail | Detail buku |

### Routes Anggota

| Method | URI | Controller | Deskripsi |
|--------|-----|------------|-----------|
| GET | `/pinjaman-saya` | LoanController@myLoans | Daftar pinjaman saya |
| POST | `/pinjam/{book}` | LoanController@borrow | Pinjam buku |

### Routes Admin Only

| Method | URI | Controller | Deskripsi |
|--------|-----|------------|-----------|
| GET | `/admin/users` | UserController@index | Daftar user |
| GET | `/admin/users/create` | UserController@create | Form tambah user |
| POST | `/admin/users` | UserController@store | Simpan user baru |
| GET | `/admin/users/{user}` | UserController@show | Detail user |
| GET | `/admin/users/{user}/edit` | UserController@edit | Form edit user |
| PUT/PATCH | `/admin/users/{user}` | UserController@update | Update user |
| DELETE | `/admin/users/{user}` | UserController@destroy | Hapus user |
| GET | `/admin/categories` | CategoryController@index | Daftar kategori |
| GET | `/admin/categories/create` | CategoryController@create | Form tambah kategori |
| POST | `/admin/categories` | CategoryController@store | Simpan kategori baru |
| GET | `/admin/categories/{category}` | CategoryController@show | Detail kategori |
| GET | `/admin/categories/{category}/edit` | CategoryController@edit | Form edit kategori |
| PUT/PATCH | `/admin/categories/{category}` | CategoryController@update | Update kategori |
| DELETE | `/admin/categories/{category}` | CategoryController@destroy | Hapus kategori |

### Routes Admin & Pustakawan

| Method | URI | Controller | Deskripsi |
|--------|-----|------------|-----------|
| GET | `/books` | BookController@index | Daftar buku (manajemen) |
| GET | `/books/create` | BookController@create | Form tambah buku |
| POST | `/books` | BookController@store | Simpan buku baru |
| GET | `/books/{book}` | BookController@show | Detail buku (manajemen) |
| GET | `/books/{book}/edit` | BookController@edit | Form edit buku |
| PUT/PATCH | `/books/{book}` | BookController@update | Update buku |
| DELETE | `/books/{book}` | BookController@destroy | Hapus buku |
| GET | `/loans` | LoanController@index | Daftar peminjaman |
| GET | `/loans/create` | LoanController@create | Form tambah peminjaman |
| POST | `/loans` | LoanController@store | Simpan peminjaman baru |
| GET | `/loans/{loan}` | LoanController@show | Detail peminjaman |
| DELETE | `/loans/{loan}` | LoanController@destroy | Hapus peminjaman |
| POST | `/loans/{loan}/return` | LoanController@return | Kembalikan buku |

---

## 🚀 Instalasi & Konfigurasi

### Prasyarat

- PHP >= 8.2
- Composer
- MySQL/MariaDB
- Node.js & NPM

### Langkah Instalasi

1. **Clone Repository**
   ```bash
   git clone [repository-url]
   cd sistem-informasi-perpustakaan-digital
   ```

2. **Install Dependencies**
   ```bash
   composer install
   npm install
   ```

3. **Konfigurasi Environment**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

4. **Setup Database**
   
   Edit file `.env`:
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=perpustakaan_digital
   DB_USERNAME=root
   DB_PASSWORD=
   ```

5. **Migrate & Seed Database**
   ```bash
   php artisan migrate --seed
   ```
   
   Atau import file SQL langsung:
   ```bash
   mysql -u root perpustakaan_digital < perpustakaan_digital.sql
   ```

6. **Link Storage**
   ```bash
   php artisan storage:link
   ```

7. **Build Assets**
   ```bash
   npm run build
   ```

8. **Jalankan Server**
   ```bash
   php artisan serve
   ```

   Akses di: `http://127.0.0.1:8000`

---

## 🔐 Akun Demo

Sistem sudah dilengkapi dengan akun demo untuk testing:

| Role | Email | Password |
|------|-------|----------|
| **Admin** | admin@perpustakaan.com | password |
| **Pustakawan** | pustakawan@perpustakaan.com | password |
| **Anggota** | anggota1@perpustakaan.com | password |
| **Anggota** | anggota2@perpustakaan.com | password |

---

## 📝 Catatan Tambahan

### Validasi Sistem

1. **ISBN** harus unik untuk setiap buku
2. **Email** harus unik untuk setiap user
3. **Password** minimal 8 karakter
4. Kategori tidak dapat dihapus jika masih memiliki buku
5. User tidak dapat menghapus akun sendiri
6. Anggota tidak dapat meminjam buku yang sama yang masih aktif dipinjam
7. Buku tidak dapat dipinjam jika stok habis (semua dipinjam)

### Perhitungan Stok

- **Stok Total**: Nilai di field `stock` pada tabel `books`
- **Stok Tersedia**: `stock - jumlah peminjaman dengan status 'dipinjam'`
- **Buku Tersedia**: `stok tersedia > 0`

### Periode Peminjaman

- Default: **14 hari** dari tanggal peminjaman
- Status berubah menjadi **'terlambat'** jika melewati due_date dan belum dikembalikan

---

## 📞 Kontak

Untuk pertanyaan atau bantuan lebih lanjut, silakan hubungi pengembang.

---

*Dokumentasi ini dibuat pada: 19 Januari 2026*


Firzy
