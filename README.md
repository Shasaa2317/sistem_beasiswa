# 🎓 Aplikasi Pendaftaran Beasiswa

**Versi:** 1.0.0  
**Author:** shasa
**Tanggal Dibuat:** 17 November 2025  

Aplikasi ini merupakan sistem pendaftaran beasiswa dengan fitur utama seperti validasi form, IPK otomatis, upload berkas, tampilan hasil pendaftaran, dan halaman FAQ. Dibangun dengan **Laravel**, **Bootstrap**, dan **jQuery** sehingga mudah dikembangkan dan dipelihara.

---

# 📁 Struktur / Hirarki Folder Utama

```
project/
│
├── app/
│ ├── Http/
│ │ ├── Controllers/
│ │ │ ├── BeasiswaController.php
│ │ │ ├── RegisterController.php
│ │ │ └── HasilController.php
│ │ └── Requests/
│ ├── Models/
│ │ ├── Mahasiswa.php
│ │ ├── Beasiswa.php
│ │ └── Berkas.php
│
├── database/
│ ├── migrations/
│ │ ├── create_m_mahasiswa_table.php
│ │ ├── create_m_beasiswa_table.php
│ │ └── create_berkas_table.php
│ └── seeders/
│ └── BeasiswaSeeder.php
│
├── public/
│ ├── js/
│ │ └── beasiswa.js
│ ├── css/
│ └── uploads/
│ └── berkas/
│
├── resources/
│ ├── views/
│ │ ├── beasiswa/
│ │ │ ├── jenis.blade.php
│ │ │ ├── daftar.blade.php
│ │ │ └── hasil.blade.php
│ │ └── layout/
│ │ └── app.blade.php
│
├── routes/
│ └── web.php
│
└── README.md
```
yaml
Copy code

---

# 🚀 Teknologi yang Digunakan

| Komponen | Teknologi |
|---------|-----------|
| Framework Backend | Laravel 12 |
| View Engine | Blade Template |
| Frontend tailwindcss, jQuery, Font Awesome,Alpine.js |
| Database | MySQL 8 |
| Upload Handling | Laravel Storage |
| Icon | FontAwesome CDN |
| Validation | jQuery + Laravel Request Validation |

---

# 🗄 Database MySQL

## Struktur Tabel

### 1. Tabel `m_mahasiswa`
| Kolom | Tipe |
|-------|------|
| id | integer (PK) |
| nama | varchar |
| email | varchar |
| no_hp | varchar |
| semester | varchar |
| ipk_terakhir | double |
| created_at | timestamp |

### 2. Tabel `m_beasiswa`
| Kolom | Tipe |
|-------|------|
| id | integer (PK) |
| jenis| varchar |
| deskripsi | text |
| syarat | text |
| created_at | timestamp |

### 3. Tabel `berkas`
| Kolom | Tipe |
|-------|------|
| id | integer (PK) |
| nama_file | varchar |
| ukuran_file| integer|
| path_file | varchar |
| created_at | timestamp |

### 4. Tabel `r_pendaftaran`
| Kolom | Tipe |
|-------|------|
| id | integer (PK) |
| mahasiswa_id | integer |
| beasiswa_id | integer |
| berkas_id| integer |
| status_ajuan | varchar |
| created_at | timestamp |

---

# 📄 Penjelasan Fitur Sistem

### ✔ Halaman Jenis Beasiswa (FAQ)
- Toggle accordion  
- Chevron icon berubah up/down  
- Informasi mengikuti pola LPDP  

### ✔ Form Pendaftaran
- Validasi email  
- Nomor HP hanya angka  
- Semester 1–8  
- IPK otomatis (konstanta)  
- IPK < 3 → pilihan beasiswa + upload disabled  
- IPK ≥ 3 → fokus otomatis ke dropdown beasiswa  

### ✔ Upload Berkas
- Mendukung PDF, JPG, ZIP dll  
- Disimpan di `/public/uploads/berkas`  

### ✔ Halaman Hasil
- Jika `id null` → tampilkan seluruh pendaftar  
- Jika ada `id` → tampil detail  

---

# 🧠 Guideline Project

### 1. Coding Standard
- PSR-12 PHP  
- CamelCase untuk variabel JS  
- snake_case untuk tabel & kolom DB  

### 2. Best Practice Controller
- Gunakan FormRequest untuk validasi  
- Hindari logika di Blade  
- Upload menggunakan Storage::put  

### 3. Best Practice jQuery
- Semua event di `public/js/beasiswa.js`  
- Fungsi modular seperti:  
  - validateEmail()  
  - validatePhone()  
  - autoIPKCheck()  

### 4. Security
- Validasi server-side wajib  
- Sanitasi input  
- Validasi MIME upload  

### 5. Deployment
php artisan migrate --seed
php artisan storage:link

yaml
Copy code

---

# 🛠 Cara Menjalankan Project

### 1. Clone Repository
```bash
git clone https://github.com/yourname/beasiswa-project.git
cd beasiswa-project
2. Install Dependencies
bash
Copy code
composer install
3. Setup Environment
bash
Copy code
cp .env.example .env
php artisan key:generate
4. Migrasi DB
bash
Copy code
php artisan migrate --seed
5. Jalankan Aplikasi
bash
Copy code
php artisan serve
📞 Author Information
Nama: shasa
Email: (shafira.rizkia112@smk.belajar.id)
Role: Web Developer

