### Laravel Deployment

Deployment adalah proses memindahkan aplikasi dari lingkungan pengembangan (development) ke lingkungan produksi (production) agar dapat diakses oleh pengguna melalui internet.

Pada tahap development, aplikasi biasanya berjalan di komputer lokal. Setelah deployment, aplikasi berjalan di server yang terhubung ke internet.

Laravel menyediakan beberapa fitur untuk membantu proses deployment, mulai dari konfigurasi server, optimasi performa, caching, hingga monitoring kesehatan aplikasi.

### 1\. Introduction

Sebelum aplikasi Laravel digunakan secara publik, ada beberapa hal yang perlu diperhatikan:

* Memastikan server memenuhi kebutuhan Laravel.

* Mengonfigurasi web server.

* Mengatur permission direktori.

* Mengoptimalkan aplikasi.

* Mengamankan konfigurasi production.

* Memastikan aplikasi dapat dimonitor.

Alur deployment Laravel

Development

Menulis dan menguji kode secara lokal

Deployment

Mengirim aplikasi dan mengatur server

Production

Aplikasi berjalan dan dapat diakses pengguna

### 2\. Server Requirements

Sebelum menjalankan Laravel di server, kita harus memastikan server memiliki software dan ekstensi yang dibutuhkan.

### Laravel PHP Requirements

Laravel 13 membutuhkan:

PHP >= 8.3

Selain PHP, Laravel membutuhkan beberapa ekstensi:

| Ekstensi  | Fungsi umum                 |
| --------- | --------------------------- |
| Ctype     | Pemeriksaan karakter        |
| cURL      | Komunikasi melalui URL      |
| DOM       | Manipulasi dokumen XML/HTML |
| Fileinfo  | Identifikasi informasi file |
| Filter    | Validasi dan filtering data |
| Hash      | Proses hashing              |
| Mbstring  | Manipulasi string multibyte |
| OpenSSL   | Operasi kriptografi         |
| PCRE      | Regular expression          |
| PDO       | Koneksi database            |
| Session   | Pengelolaan session         |
| Tokenizer | Analisis token PHP          |
| XML       | Pemrosesan XML              |

Untuk memeriksa versi PHP:

```bash
php -v
```

Contoh hasil:

```text
PHP 8.3.x (cli)
```

Jika versi PHP di bawah 8.3, server belum memenuhi persyaratan Laravel 13.

Konsep penting: PHP CLI dan PHP yang digunakan web server bisa memiliki konfigurasi berbeda. Pastikan keduanya menggunakan versi dan ekstensi yang sesuai.

### 3\. Server Configuration

Setelah persyaratan terpenuhi, kita perlu mengonfigurasi web server.

Web server bertugas menerima HTTP request dari pengguna dan meneruskannya ke aplikasi Laravel.

Dokumentasi membahas dua pilihan:

* Nginx.

* FrankenPHP.

### A. Nginx

![File:Nginx logo.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/NXQbQcceZbqadjKZ-CW5ehT7gTo0qLLXgiuTWJvvoo8xWNzk0hoSLqJQszCEc0ufADq2D5KP3kNWrudzckW6TQguZhJqBDJV8_FzlelyVRRJdzEj_fT2Wj3rFYhUTSAlWRlGk0QaPVv8NBdhsl8DOGXJPB-HLzteNmVi0r9D6UfFokY3_5mgtb3UzkkQMQTS?purpose=fullsize)

Nginx adalah web server yang dapat digunakan untuk menerima request HTTP dan meneruskannya ke aplikasi PHP melalui PHP-FPM.

Laravel menyediakan konfigurasi Nginx sebagai titik awal.

Contoh:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name example.com;
    root /srv/example.com/public;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico {
        access_log off;
        log_not_found off;
    }

    location = /robots.txt {
        access_log off;
        log_not_found off;
    }

    error_page 404 /index.php;

    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;

        fastcgi_param SCRIPT_FILENAME
            $realpath_root$fastcgi_script_name;

        include fastcgi_params;

        fastcgi_buffer_size 32k;
        fastcgi_buffers 8 32k;
        fastcgi_busy_buffers_size 64k;

        fastcgi_hide_header X-Powered-By;
    }

    location ~ \.php$ {
        return 404;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

Mari kita pahami bagian pentingnya.

1\. Root Directory

```nginx
root /srv/example.com/public;
```

Menentukan direktori publik aplikasi Laravel.

Perhatikan bahwa direktori yang digunakan adalah `public`, bukan root proyek.

Struktur proyek Laravel:

```text
my-app/
├── app/
├── bootstrap/
├── config/
├── database/
├── public/
│   └── index.php
├── resources/
├── routes/
├── storage/
├── vendor/
└── .env
```

Mengapa harus `public`?

Karena `public/index.php` merupakan entry point aplikasi Laravel.

Jika web server diarahkan ke root proyek, file sensitif seperti `.env` berisiko terekspos ke internet.

2\. Request Routing

```nginx
location / {
    try_files $uri $uri/ /index.php?$query_string;
}
```

Artinya:

* Nginx mencari file yang diminta.

* Jika file tidak ditemukan, request diteruskan ke `index.php`.

* Laravel kemudian menentukan route yang sesuai.

3\. PHP-FPM

```nginx
fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
```

Menghubungkan Nginx dengan PHP-FPM.

PHP-FPM bertugas menjalankan kode PHP yang diteruskan oleh Nginx.

Alur request Nginx + Laravel

Browser

Nginx

PHP-FPM

Laravel (`public/index.php`)

Database / Response

### B. FrankenPHP

![GitHub - php/frankenphp: 🧟 The modern PHP app server](https://images.openai.com/static-rsc-4/TiOtwHCjkuxuG5saZNoW10dcpHbb_iyGt4MmRe1reZnTb3fDkSu66PiEsm_A5uOT8S0tfI_yt5TCdMlWPebPqwyOfzFiys3NPS_TAsox5E0PyM9iffEImzI79bUhJs358J2SKgt_MpaQbec-o8Z2alcTsdnWpT9V5Zv6DKreH2xFY_cqgykh1IOkU9mHwiIX?purpose=fullsize)

FrankenPHP merupakan PHP application server yang ditulis menggunakan Go.

FrankenPHP dapat digunakan sebagai alternatif untuk menjalankan aplikasi Laravel.

Contoh perintah:

```bash
frankenphp php-server -r public/
```

Penjelasan:

* `php-server`: menjalankan server PHP.

* `-r public/`: menggunakan direktori `public/` sebagai document root.

FrankenPHP juga mendukung fitur tambahan seperti:

* Laravel Octane integration.

* HTTP/3.

* Modern compression.

* Packaging aplikasi sebagai standalone binary.

### 4\. Directory Permissions

Laravel membutuhkan izin untuk menulis file pada beberapa direktori.

Dua direktori yang perlu diperhatikan:

```text
bootstrap/cache/
storage/
```

Fungsinya:

| Direktori       | Fungsi                                           |
| --------------- | ------------------------------------------------ |
| bootstrap/cache | Menyimpan file cache framework                   |
| storage         | Menyimpan log, cache, session, dan file aplikasi |

Web server harus memiliki permission untuk menulis ke kedua direktori tersebut.

Jika permission salah, aplikasi dapat mengalami error ketika mencoba menyimpan log, cache, atau file.

Catatan keamanan: Jangan menyelesaikan masalah permission dengan memberikan akses tulis ke seluruh direktori proyek. Atur kepemilikan dan permission secara terbatas sesuai kebutuhan server.

### 5\. Optimization

Setelah aplikasi berhasil berjalan, kita perlu melakukan optimasi untuk production.

Laravel menyediakan perintah:

```bash
php artisan optimize
```

Perintah ini menjalankan beberapa proses caching sekaligus, termasuk:

* Configuration caching.

* Event caching.

* Route caching.

* View caching.

Tujuannya adalah mengurangi pekerjaan berulang yang harus dilakukan Laravel ketika menangani request.

Untuk membersihkan cache yang dihasilkan oleh proses optimasi:

```bash
php artisan optimize:clear
```

Perlu diingat bahwa perintah tersebut juga menghapus key pada default cache driver.

### A. Caching Configuration

```bash
php artisan config:cache
```

Laravel memiliki banyak file konfigurasi di:

```text
config/
```

Contohnya:

```text
config/
├── app.php
├── auth.php
├── cache.php
├── database.php
└── session.php
```

Tanpa configuration caching, Laravel perlu memuat konfigurasi dari berbagai file.

`config:cache` menggabungkan konfigurasi tersebut menjadi satu file cache.

Sebelum caching

`config/app.php`

`config/auth.php`

`config/database.php`

Setelah caching

`bootstrap/cache/config.php`

Penting: Setelah menjalankan `config:cache`, file `.env` tidak lagi dimuat seperti biasa.

Karena itu, pemanggilan fungsi `env()` sebaiknya hanya dilakukan di dalam file konfigurasi.

Contoh yang benar:

```php
// config/app.php

'debug' => env('APP_DEBUG', false),
```

Kemudian pada kode aplikasi:

```php
$debug = config('app.debug');
```

Hindari menggunakan `env()` secara langsung di controller atau service setelah konfigurasi di-cache.

### B. Caching Events

```bash
php artisan event:cache
```

Laravel menggunakan event dan listener untuk menjalankan proses tertentu ketika sebuah kejadian terjadi.

Perintah ini menyimpan hasil pemetaan event dan listener yang ditemukan secara otomatis.

Tujuannya mengurangi proses penemuan event dan listener ketika aplikasi dijalankan.

### C. Caching Routes

```bash
php artisan route:cache
```

Laravel menggunakan route untuk menentukan controller atau fungsi yang menangani HTTP request.

Contoh:

```php
Route::get('/users', [UserController::class, 'index']);
```

Ketika aplikasi memiliki banyak route, proses registrasi route dapat membutuhkan waktu.

`route:cache` menyimpan hasil registrasi route agar proses tersebut lebih efisien.

### D. Caching Views

```bash
php artisan view:cache
```

Laravel menggunakan Blade untuk menghasilkan HTML.

Sebelum ditampilkan, template Blade perlu dikompilasi menjadi PHP.

Perintah `view:cache` melakukan kompilasi tersebut terlebih dahulu sehingga Laravel tidak perlu mengompilasi template secara on-demand.

### Ringkasan perintah caching

| Perintah       | Fungsi                          |
| -------------- | ------------------------------- |
| config:cache   | Cache konfigurasi               |
| event:cache    | Cache pemetaan event            |
| route:cache    | Cache registrasi route          |
| view:cache     | Kompilasi dan cache Blade views |
| optimize       | Menjalankan optimasi utama      |
| optimize:clear | Membersihkan cache optimasi     |

### 6\. Reloading Services

Aplikasi Laravel dapat menggunakan layanan yang berjalan terus-menerus (long-running services).

Contohnya:

* Queue Workers.

* Laravel Reverb.

* Laravel Octane.

Masalahnya, ketika kita melakukan deployment versi kode baru, proses yang sedang berjalan mungkin masih menggunakan kode lama.

Laravel menyediakan perintah:

```bash
php artisan reload
```

Perintah tersebut meminta layanan yang dapat di-reload untuk mengakhiri prosesnya secara terkontrol sehingga process monitor dapat menjalankannya kembali menggunakan kode terbaru.

Jika menggunakan Laravel Cloud, proses reload layanan ditangani secara otomatis.

Jika menggunakan server sendiri, kita perlu mengonfigurasi process monitor untuk mendeteksi proses yang berhenti dan menjalankannya kembali.

### 7\. Debug Mode

Penting untuk keamanan

Debug Mode menentukan seberapa banyak informasi error yang ditampilkan kepada pengguna.

Pengaturannya berada di:

```text
config/app.php
```

Nilainya biasanya mengikuti environment variable:

```env
APP_DEBUG=true
```

Pada lingkungan development, debug mode dapat diaktifkan untuk membantu menemukan kesalahan.

Namun, pada production nilainya harus:

```env
APP_DEBUG=false
```

### Mengapa harus dinonaktifkan?

Jika debug mode aktif di production, informasi sensitif dapat terlihat ketika terjadi error.

Contohnya:

* Informasi konfigurasi.

* Detail koneksi database.

* Struktur internal aplikasi.

* Informasi teknis lainnya.

Perbandingan:

| Environment | APP_DEBUG |
| ----------- | --------- |
| Development | true      |
| Production  | false     |

Jangan menganggap halaman error sebagai tempat untuk memamerkan seluruh isi konfigurasi aplikasi. Server bukan buku harian.

### 8\. The Health Route

Laravel menyediakan fitur Health Check untuk memeriksa kondisi dasar aplikasi.

Secara default, endpoint-nya adalah:

```text
/up
```

Endpoint ini memberikan respons:

| HTTP Status | Arti                                             |
| ----------- | ------------------------------------------------ |
| 200         | Aplikasi berhasil melakukan boot tanpa exception |
| 500         | Terjadi exception saat aplikasi melakukan boot   |

### Mengubah Health Route

Konfigurasi berada di:

```text
bootstrap/app.php
```

Contoh:

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
)
```

Kita juga dapat mengubahnya menjadi:

```php
health: '/status',
```

Dengan begitu, endpoint pemeriksaan kesehatan menjadi:

```text
/status
```

### Custom Health Check

Ketika endpoint health diakses, Laravel juga mengirimkan event:

```php
Illuminate\Foundation\Events\DiagnosingHealth
```

Kita dapat menggunakan event listener untuk melakukan pemeriksaan tambahan, misalnya:

* Koneksi database.

* Koneksi cache.

* Ketersediaan layanan tertentu.

Jika ditemukan masalah, listener dapat melempar exception.

Perbedaan penting: Health route bawaan memeriksa keberhasilan boot aplikasi. Pemeriksaan database atau cache perlu ditambahkan sendiri jika memang dibutuhkan.

### 9\. Deploying With Laravel Cloud or Forge

Laravel menyediakan platform untuk membantu proses deployment.

Dua layanan yang dibahas adalah Laravel Cloud dan Laravel Forge.

![Laravel Cloud Logo PNG,  Vector (AI, EPS, CDR, PDF, SVG) - iconLogoVector](https://images.openai.com/static-rsc-4/K5aASjegrNuHejDkZGsX2h5t8IFApiDq_TBo5tNfv6RrFGZdRCtLPUUuIVZlN53ntz6HkCkRBf2pN0DjaQ-Hks1cRZtU1bpkIluVm7uVC6vD7PSFgzAlddifV3vq1nQ7nuAIl9qeaVHonqCFO3LTqzVYyNlSuaAacmK_GNqxGCt4AUoGagbFo-KhisBeuJJE?purpose=fullsize)

Laravel Cloud

Platform deployment terkelola yang menyediakan:

* Managed compute.

* Managed database.

* Cache.

* Object storage.

* Auto-scaling.

![Laravel Forge API - Developer docs, APIs, SDKs, and auth. | API Tracker](https://images.openai.com/static-rsc-4/MqDaQS6tAtishAKGxzjBP24rZefgVlHWuUWWoEm8bI-yMWQpCZDnfQ6-WwoAktzQjwj7dL54DOYWL3im8P-fSJ6aAesPRuDIKP7YzekRVg_0_8hmC4jgGfxccS64qJ8Lvydd9ovLygAs6t2Cnubiib3A66wDeewZB8cbswNold03hX5FYNZ9qDVy6bbpqzeU?purpose=fullsize)

Laravel Forge

Platform untuk mengelola server sendiri:

* Membuat dan mengelola VPS.

* Mengatur Nginx.

* Mengelola database.

* Menginstal Redis.

* Mengelola layanan server.

### Perbedaan Cloud dan Forge

| Aspek                | Laravel Cloud        | Laravel Forge            |
| -------------------- | -------------------- | ------------------------ |
| Pendekatan           | Managed platform     | Server management        |
| Infrastruktur        | Dikelola platform    | Memilih provider sendiri |
| Server configuration | Lebih otomatis       | Lebih banyak kontrol     |
| Auto-scaling         | Tersedia             | Bergantung infrastruktur |
| Cocok untuk          | Deployment terkelola | Pengelolaan VPS          |

Forge dapat membuat server menggunakan penyedia infrastruktur seperti:

* DigitalOcean.

* Linode.

* AWS.

Forge juga membantu memasang dan mengelola software yang diperlukan untuk menjalankan aplikasi Laravel.

### 10\. Kesimpulan

Deployment bukan hanya mengunggah kode ke server. Ada beberapa aspek yang harus dipersiapkan agar aplikasi berjalan dengan baik dan aman.

| Konsep                | Tujuan                               |
| --------------------- | ------------------------------------ |
| Server Requirements   | Memastikan server kompatibel         |
| Nginx                 | Menerima dan meneruskan HTTP request |
| FrankenPHP            | Menjalankan aplikasi PHP             |
| Directory Permissions | Mengatur hak akses direktori         |
| Optimization          | Meningkatkan efisiensi aplikasi      |
| Caching               | Mengurangi pekerjaan berulang        |
| Reloading Services    | Memuat kode terbaru pada layanan     |
| Debug Mode            | Mengontrol informasi error           |
| Health Route          | Memeriksa kondisi aplikasi           |
| Laravel Cloud / Forge | Membantu deployment                  |

Hal paling penting dari materi ini:

* Web server harus diarahkan ke direktori `public`.

* `storage` dan `bootstrap/cache` harus dapat ditulis oleh proses web server.

* Jalankan optimasi sebelum aplikasi digunakan di production.

* `APP_DEBUG` harus `false` di production.

* Long-running services perlu dimuat ulang setelah deployment.

* Health Check membantu memonitor kondisi aplikasi.

### 11\. MOC

```text
deployment/
├── MOC-deployment.md
├── introduction.md
├── server-requirements/
│   ├── php-requirements.md
│   └── php-extensions.md
├── server-configuration/
│   ├── nginx.md
│   ├── frankenphp.md
│   └── directory-permissions.md
├── optimization/
│   ├── introduction.md
│   ├── configuration-caching.md
│   ├── event-caching.md
│   ├── route-caching.md
│   ├── view-caching.md
│   └── reloading-services.md
├── security/
│   └── debug-mode.md
├── monitoring/
│   └── health-route.md
└── deployment-platforms/
    ├── laravel-cloud.md
    └── laravel-forge.md
```

### 12\. Urutan Belajar Berikutnya

Setelah memahami Deployment, materi Laravel yang bisa dipelajari selanjutnya:

* Environment Configuration: memahami `.env` dan konfigurasi aplikasi.

* Artisan Console: memahami perintah dan command Laravel.

* Queues: menjalankan pekerjaan secara asynchronous.

* Task Scheduling: menjalankan pekerjaan secara terjadwal.

* Logging: mencatat dan menganalisis aktivitas aplikasi.

Materi Deployment ini menjadi penghubung antara kemampuan membangun aplikasi Laravel dan kemampuan menjalankannya di lingkungan production.
