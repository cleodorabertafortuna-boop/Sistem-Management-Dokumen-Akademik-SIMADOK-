# SIMADOK – Sistem Manajemen Dokumen Akademik

SIMADOK (Sistem Manajemen Dokumen Akademik) adalah aplikasi berbasis web yang dikembangkan untuk membantu pengelolaan dokumen akademik di lingkungan sekolah kejuruan. Aplikasi ini menyediakan pengelolaan akses berdasarkan peran pengguna, pengunggahan dan pengelolaan dokumen, pembuatan surat dalam format PDF, serta proses peminjaman dokumen secara digital untuk meningkatkan efisiensi administrasi dan pengarsipan dokumen akademik.

## Tech Stack

Teknologi yang digunakan dalam pengembangan aplikasi SIMADOK:

- **Backend:** PHP 8.3+
- **Framework:** Laravel 13
- **Database:** MySQL
- **Frontend:** HTML, CSS, JavaScript, Blade
- **CSS Framework:** Tailwind CSS 4
- **Build Tool:** Vite
- **PDF Generator:** Laravel DomPDF
- **Spreadsheet Processing:** PhpSpreadsheet
- **Dependency Manager:** Composer dan NPM
- **Version Control:** Git dan GitHub

## Screenshot

Berikut merupakan dokumentasi tampilan dan fitur aplikasi SIMADOK.

### 1. Dashboard Aplikasi

Menampilkan halaman utama aplikasi sebagai pusat informasi dan navigasi pengelolaan dokumen akademik.

<img width="1911" height="1023" alt="image" src="https://github.com/user-attachments/assets/fa14605c-6326-4697-935c-f3a76c2d19e5" />


### 2. Manajemen Dokumen

Menampilkan halaman pengelolaan dokumen akademik yang digunakan untuk melihat dan mengatur dokumen.

<img width="1919" height="1031" alt="image" src="https://github.com/user-attachments/assets/7e7c62e7-257e-47b3-a7c6-c3dd5806cdfa" />


### 3. Upload Dokumen

Menampilkan fitur pengunggahan dokumen untuk mempermudah penyimpanan dan pengarsipan dokumen akademik.

<img width="1919" height="1035" alt="image" src="https://github.com/user-attachments/assets/b637d9f2-9f7c-4699-8758-16759d22ed1b" />

### 4. Generate Surat PDF

Menampilkan proses atau hasil pembuatan surat akademik dalam format PDF.

<img width="1919" height="969" alt="image" src="https://github.com/user-attachments/assets/4fc6963d-0573-496e-928a-808ab641ddcd" />
<img width="1898" height="969" alt="image" src="https://github.com/user-attachments/assets/99d3f2ec-2aae-4481-b76b-40871f1a76bf" />


### 5. Peminjaman Dokumen

Menampilkan fitur alur peminjaman dokumen untuk mendukung proses administrasi dan pengelolaan peminjaman.

<img width="1910" height="989" alt="image" src="https://github.com/user-attachments/assets/5489d4b6-38d1-4d75-84ba-de003a868c2f" />

### 6. Login dan Hak Akses Pengguna

Menampilkan halaman login atau pengelolaan akses pengguna berdasarkan peran masing-masing.

<img width="1919" height="974" alt="image" src="https://github.com/user-attachments/assets/66ff74e0-a627-4b01-b27a-202ebc048e4d" />


## Cara Menjalankan

Berikut langkah-langkah untuk menjalankan aplikasi SIMADOK secara lokal.

### Persyaratan Sistem

Pastikan perangkat sudah memiliki:

- PHP versi 8.3 atau lebih baru
- Composer
- MySQL
- Node.js dan NPM
- Git

### 1. Clone Repository

Jalankan perintah berikut pada terminal:

```bash
git clone https://github.com/cleodorabertafortuna-boop/Sistem-Management-Dokumen-Akademik-SIMADOK-.git
```

### 2. Masuk ke Direktori Project

```bash
cd Sistem-Management-Dokumen-Akademik-SIMADOK-
```

### 3. Install Dependency Laravel

```bash
composer install
```

### 4. Konfigurasi Environment

Salin file `.env.example` menjadi `.env`:

```bash
cp .env.example .env
```

### 5. Generate Application Key

```bash
php artisan key:generate
```

### 6. Konfigurasi Database

Buat database baru melalui MySQL, kemudian sesuaikan konfigurasi pada file `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=simadok
DB_USERNAME=root
DB_PASSWORD=
```

Sesuaikan username dan password database dengan konfigurasi perangkat masing-masing.

### 7. Jalankan Database Migration

```bash
php artisan migrate
```

Jika project menyediakan database seeder, jalankan:

```bash
php artisan db:seed
```

### 8. Hubungkan Storage Laravel

```bash
php artisan storage:link
```

### 9. Install Dependency Frontend

```bash
npm install
```

Kemudian jalankan proses build:

```bash
npm run build
```

### 10. Jalankan Aplikasi

```bash
php artisan serve
```

Buka browser dan akses alamat berikut:

```text
http://127.0.0.1:8000
```

Aplikasi SIMADOK siap dijalankan secara lokal.

## Demo Live

Aplikasi SIMADOK dapat diakses melalui tautan demo berikut:


https://simadok.tefarpl.my.id/

Admin 
email:admin@smkn5surakarta.sch.id
password: admin123
## Portofolio Lengkap

Informasi lebih lanjut mengenai pengembangan aplikasi SIMADOK, termasuk dokumentasi project, Jurnal Keputusan, proses pengembangan, dan hasil penilaian industri dapat dilihat melalui Edusoft Portfolio.

https://buktikarya.id/contributors/cleodora-berta-fortuna)](https://buktikarya.id/contributors/cleodora-berta-fortuna

---

**Project:** SIMADOK – Sistem Manajemen Dokumen Akademik

**Repository:** https://github.com/cleodorabertafortuna-boop/Sistem-Management-Dokumen-Akademik-SIMADOK-

**Developer:** cleodorabertafortuna-boop

**Framework:** Laravel

**Database:** MySQL

**License:** MIT
