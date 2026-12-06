### Instalasi Laravel

Laravel adalah framework aplikasi web berbasis PHP dengan sintaks yang ekspresif dan elegan. Framework web menyediakan struktur dan fondasi untuk membangun aplikasi sehingga developer dapat berfokus pada pengembangan fitur tanpa harus menangani seluruh kebutuhan dasar secara manual.

Laravel berusaha memberikan pengalaman pengembangan yang baik melalui berbagai fitur, seperti:

* Dependency Injection: Mengelola dependensi antarobjek.

* Database Abstraction: Mempermudah interaksi dengan database.

* Queues: Menjalankan pekerjaan secara antrean.

* Scheduled Jobs: Menjadwalkan pekerjaan otomatis.

* Testing: Mendukung unit testing dan integration testing.

### Mengenal Laravel

### Mengapa Laravel?

Ada berbagai framework dan tools yang dapat digunakan untuk membangun aplikasi web. Laravel menjadi salah satu pilihan untuk mengembangkan aplikasi web modern, baik secara full-stack maupun sebagai backend API.

### 1\. Progressive Framework

Laravel disebut sebagai framework progresif karena dapat berkembang mengikuti kemampuan developer.

* Pemula: Dokumentasi, panduan, dan tutorial video membantu mempelajari pengembangan web secara bertahap.

* Developer berpengalaman: Menyediakan fitur seperti dependency injection, unit testing, queues, dan real-time events.

Laravel dirancang untuk membangun aplikasi profesional hingga aplikasi berskala perusahaan.

### 2\. Scalable Framework

Laravel memiliki kemampuan untuk menangani pertumbuhan aplikasi.

Beberapa teknologi yang mendukung skalabilitas Laravel:

* PHP.

* Redis untuk sistem cache terdistribusi.

* Horizontal scaling untuk mendistribusikan beban aplikasi ke beberapa server.

Laravel dapat digunakan untuk membangun aplikasi dengan jumlah permintaan yang sangat besar.

### 3\. Agent-Ready Framework

Laravel memiliki struktur direktori, konvensi, dan pola pengembangan yang konsisten sehingga cocok digunakan bersama AI Coding Agent.

Contohnya:

* Controller memiliki lokasi direktori yang jelas.

* Migration mengikuti pola penamaan tertentu.

* Eloquent Relationship memiliki pola penggunaan yang konsisten.

* Form Request dan Middleware mengikuti konvensi framework.

Konsistensi tersebut membantu AI menghasilkan kode yang sesuai dengan standar Laravel.

### 4\. Community Framework

Laravel didukung oleh komunitas developer yang besar. Framework ini juga menggabungkan berbagai package dari ekosistem PHP untuk menyediakan fitur pengembangan aplikasi yang lebih lengkap.

### Membuat Aplikasi Laravel

### 1\. Menggunakan AI Coding Agent

Laravel menyediakan panduan khusus untuk AI Coding Agent seperti Claude Code dan OpenCode.

Berikut prompt yang dapat digunakan:

```text
I'm building a new Laravel application.

Fetch and follow the instructions from
https://laravel.com/for/agents.

Treat the returned Markdown as the source of truth
for how to install and set up Laravel in this session.
```

Prompt tersebut memberikan instruksi kepada AI untuk membaca panduan resmi Laravel sebelum melakukan instalasi dan konfigurasi proyek.

### 2\. Instalasi PHP dan Laravel CLI

Sebelum membuat aplikasi Laravel, pastikan perangkat sudah memiliki:

| Komponen         | Fungsi                                       |
| ---------------- | -------------------------------------------- |
| PHP              | Bahasa pemrograman utama Laravel             |
| Composer         | Dependency manager PHP                       |
| Laravel CLI      | Membuat dan mengelola proyek Laravel         |
| Node.js dan NPM  | Mengelola serta mengompilasi frontend assets |
| Bun (alternatif) | Runtime JavaScript dan package manager       |

### Instalasi PHP dan Composer

Dokumentasi menyediakan installer untuk macOS, Windows, dan Linux.

Contoh instalasi Linux:

```bash
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

Setelah instalasi, buka kembali terminal.

### Instalasi Laravel CLI

Untuk Linux dan macOS:

```bash
curl -fsSL https://laravel.com/install.sh | sh
```

Installer akan menambahkan Laravel CLI ke:

```text
~/.laravel/bin
```

Pastikan direktori tersebut sudah masuk ke environment variable `PATH`.

### Memeriksa Instalasi

```bash
laravel --version
```

Untuk memastikan binary Laravel yang digunakan:

```bash
which -a laravel
```

Jika terdapat beberapa instalasi Laravel, periksa urutan direktori pada `PATH`.

### 3\. Membuat Aplikasi Laravel

Setelah seluruh kebutuhan terpasang, buat proyek baru:

```bash
laravel new example-app
```

Ganti `example-app` dengan nama proyek yang diinginkan.

Saat proses pembuatan, Laravel akan menampilkan beberapa pilihan konfigurasi.

### 4\. Menjalankan Aplikasi

Masuk ke direktori proyek:

```bash
cd example-app
```

Instal dan kompilasi frontend assets:

```bash
npm install && npm run build
```

Jalankan development server:

```bash
composer run dev
```

Aplikasi dapat diakses melalui:

```text
http://localhost:8000
```

Laravel juga menyediakan Starter Kits yang berisi fondasi backend dan frontend authentication.

### Konfigurasi Awal

Seluruh file konfigurasi Laravel disimpan di direktori:

```text
config/
```

Laravel memiliki konfigurasi bawaan yang memungkinkan developer langsung memulai pengembangan aplikasi.

Salah satu file yang perlu diperhatikan:

```text
config/app.php
```

File tersebut berisi konfigurasi aplikasi seperti URL dan locale.

### 1\. Environment-Based Configuration

Laravel menggunakan file `.env` untuk menyimpan konfigurasi lingkungan aplikasi.

Lokasi:

```text
example-app/
├── .env
├── app/
├── bootstrap/
├── config/
├── database/
└── routes/
```

File `.env` digunakan untuk menyimpan konfigurasi yang dapat berbeda antara lingkungan lokal dan server produksi.

Contohnya:

* Database credentials.

* Application URL.

* Application environment.

* API keys.

* Konfigurasi layanan eksternal.

Penting: Jangan memasukkan file `.env` ke dalam Git repository karena dapat mengekspos informasi sensitif seperti kredensial database.

### 2\. Database dan Migration

Secara default, Laravel menggunakan SQLite sebagai database.

Saat proyek dibuat, Laravel otomatis:

* Membuat file database SQLite.

* Menyimpannya di `database/database.sqlite`.

* Menjalankan migration awal untuk membuat tabel database.

Jika ingin menggunakan MySQL, ubah konfigurasi `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=
```

Buat database terlebih dahulu, kemudian jalankan:

```bash
php artisan migrate
```

Perintah tersebut menjalankan migration untuk membuat struktur tabel database.

### 3\. Directory Configuration

Laravel harus dijalankan melalui root direktori web yang telah dikonfigurasi pada web server.

Jangan menjalankan aplikasi Laravel dari subdirektori web root karena dapat menyebabkan file sensitif dalam proyek terekspos.

### Instalasi Menggunakan Laravel Herd

Laravel Herd merupakan lingkungan pengembangan PHP dan Laravel yang menyediakan berbagai kebutuhan pengembangan dalam satu instalasi.

Herd menyediakan:

* PHP.

* Nginx.

* Composer.

* Laravel CLI.

* Node.js.

* NPM.

* NVM.

Herd tersedia untuk macOS dan Windows.

Herd Pro juga menyediakan fitur tambahan seperti pengelolaan database MySQL, PostgreSQL, Redis, serta pemantauan log.

### Herd pada macOS

Setelah menginstal Herd, buat proyek melalui:

```bash
cd ~/Herd
laravel new my-app
cd my-app
herd open
```

Herd menggunakan direktori `~/Herd` sebagai direktori proyek bawaan.

Aplikasi dapat diakses melalui domain:

```text
http://my-app.test
```

### Herd pada Windows

Setelah menginstal Herd, buka PowerShell:

```powershell
cd ~\Herd
laravel new my-app
cd my-app
herd open
```

Herd menggunakan direktori:

```text
%USERPROFILE%\Herd
```

Aplikasi dalam direktori tersebut dapat diakses menggunakan domain `.test`.

### Dukungan IDE

Laravel dapat dikembangkan menggunakan berbagai code editor.

Beberapa pilihan yang tersedia:

| IDE / Editor | Fitur                                            |
| ------------ | ------------------------------------------------ |
| VS Code      | Syntax highlighting, snippets, Laravel extension |
| Cursor       | Editor dengan dukungan AI                        |
| PhpStorm     | Dukungan Laravel terintegrasi                    |
| Sublime Text | Laravel extension                                |
| Zed          | Laravel extension                                |
| Neovim       | Dukungan melalui language server                 |

### Laravel LSP

Laravel menyediakan Language Server Protocol (LSP) untuk meningkatkan pengalaman pengembangan.

Fitur yang disediakan:

* Code completion.

* Hover information.

* Diagnostics.

* Document links.

* Go to definition.

* Quick fixes.

Instalasi melalui Composer:

```bash
composer global require laravel/lsp
```

Pastikan direktori global Composer sudah masuk ke `PATH`.

### Laravel dan AI

Laravel menyediakan integrasi khusus untuk AI Coding Agent melalui Laravel Boost.

### Laravel Boost

Laravel Boost memberikan konteks khusus Laravel kepada AI Coding Agent sehingga AI dapat menghasilkan kode yang lebih sesuai dengan versi dan struktur proyek.

Fitur yang tersedia meliputi:

* Informasi package yang digunakan.

* Query database.

* Pencarian dokumentasi Laravel.

* Membaca browser logs.

* Membuat automated tests.

* Menjalankan kode melalui Tinker.

Boost juga menyediakan lebih dari 17.000 dokumentasi ekosistem Laravel dalam format vectorized documentation.

### Instalasi Laravel Boost

Boost mendukung Laravel 10, 11, 12, dan 13 dengan PHP 8.1 atau lebih baru.

Instal sebagai development dependency:

```bash
composer require laravel/boost --dev
```

Jalankan installer:

```bash
php artisan boost:install
```

Installer akan mendeteksi IDE dan AI Coding Agent yang digunakan.

### Custom AI Guidelines

Developer dapat menambahkan panduan khusus untuk AI ke direktori:

```text
.ai/
└── guidelines/
    ├── coding-style.md
    └── project-rules.md
```

File `.blade.php` dan `.md` di direktori tersebut akan disertakan sebagai panduan Laravel Boost.

### Langkah Selanjutnya

Setelah instalasi Laravel selesai, dokumentasi merekomendasikan beberapa materi untuk dipelajari.

| Materi              | Fokus Pembelajaran                        |
| ------------------- | ----------------------------------------- |
| Request Lifecycle   | Alur pemrosesan request dalam Laravel     |
| Configuration       | Pengaturan aplikasi                       |
| Directory Structure | Struktur direktori proyek                 |
| Frontend            | Pengembangan antarmuka                    |
| Service Container   | Dependency management                     |
| Facades             | Antarmuka untuk mengakses layanan Laravel |

### Laravel sebagai Full-Stack Framework

Laravel dapat digunakan untuk mengembangkan frontend dan backend dalam satu ekosistem.

Teknologi yang dapat digunakan:

* Blade: Template engine Laravel.

* Inertia: Menghubungkan backend Laravel dengan frontend JavaScript.

* Livewire: Membangun antarmuka interaktif menggunakan PHP.

* Vite: Mengompilasi CSS dan JavaScript.

Materi lanjutan:

* Frontend Development.

* Routing.

* Views.

* Eloquent ORM.

* Application Starter Kits.

### Laravel sebagai API Backend

Laravel juga dapat digunakan sebagai backend API untuk aplikasi frontend terpisah atau aplikasi mobile.

Contohnya:

```text
Frontend (Next.js)
       |
       v
   Laravel API
       |
       v
    Database
```

Laravel bertanggung jawab menyediakan:

* Authentication.

* Penyimpanan dan pengambilan data.

* Queues.

* Email.

* Notifications.

Materi lanjutan:

* Routing.

* Laravel Sanctum.

* Eloquent ORM.

### Referensi

* [Laravel Documentation](https://laravel.com/docs?utm_source=chatgpt.com)

* [Laravel Installation](https://laravel.com/docs/installation?utm_source=chatgpt.com)

* [Laravel Boost](https://github.com/laravel/boost?utm_source=chatgpt.com)

* [Laravel Herd](https://herd.laravel.com/?utm_source=chatgpt.com)

* [Laravel LSP](https://github.com/laravel/lsp?utm_source=chatgpt.com)

* [Laracasts](https://laracasts.com/?utm_source=chatgpt.com)
