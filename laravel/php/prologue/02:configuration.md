### Konfigurasi Laravel

### Introduction

Seluruh file konfigurasi framework Laravel disimpan di direktori `config/`.

File-file tersebut digunakan untuk mengatur berbagai kebutuhan aplikasi, seperti:

* Informasi koneksi database.

* Konfigurasi mail server.

* URL aplikasi.

* Encryption key.

* Berbagai konfigurasi inti framework.

Laravel menyediakan dokumentasi pada setiap opsi konfigurasi sehingga developer dapat mempelajari dan menyesuaikannya sesuai kebutuhan aplikasi.

### 1\. About Command

Laravel menyediakan perintah Artisan `about` untuk menampilkan ringkasan konfigurasi, driver, dan lingkungan aplikasi.

```bash
php artisan about
```

Untuk menampilkan bagian tertentu saja, gunakan opsi `--only`:

```bash
php artisan about --only=environment
```

Untuk melihat konfigurasi file tertentu secara lebih detail:

```bash
php artisan config:show database
```

Perintah tersebut menampilkan konfigurasi yang terdapat dalam file `database`.

### Environment Configuration

Environment Configuration memungkinkan aplikasi menggunakan konfigurasi berbeda berdasarkan lingkungan tempat aplikasi dijalankan.

Contohnya:

* Development: Menggunakan konfigurasi database lokal.

* Production: Menggunakan konfigurasi database server.

* Testing: Menggunakan konfigurasi khusus pengujian.

Laravel menggunakan library PHP bernama DotEnv untuk mengelola environment variables.

### 1\. File `.env`

Pada instalasi Laravel baru, terdapat file:

```text
.env.example
```

File tersebut berisi contoh environment variables yang umum digunakan.

Ketika Laravel diinstal, file tersebut otomatis disalin menjadi:

```text
.env
```

File `.env` berada di root direktori proyek.

Contoh:

```text
APP_NAME=Laravel
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost
```

Nilai-nilai tersebut kemudian dibaca oleh file konfigurasi dalam direktori `config/` menggunakan fungsi `env()`.

### 2\. File `.env.example`

Jika bekerja dalam tim, developer disarankan tetap menyertakan dan memperbarui `.env.example`.

File ini berfungsi sebagai dokumentasi environment variables yang dibutuhkan aplikasi.

Contoh:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=
```

Developer lain dapat mengetahui konfigurasi yang dibutuhkan tanpa harus mengetahui kredensial asli.

Environment variables dari luar aplikasi, seperti konfigurasi sistem operasi atau server, juga dapat menimpa nilai dalam `.env`.

### 3\. Environment File Security

File `.env` tidak boleh dimasukkan ke dalam Git repository karena dapat berisi informasi sensitif, seperti:

* Database password.

* API keys.

* Application encryption key.

* Kredensial layanan eksternal.

Jika seseorang memperoleh akses ke repository tersebut, informasi sensitif dapat terekspos.

Laravel juga menyediakan fitur untuk mengenkripsi file environment sehingga file terenkripsi dapat disimpan dalam source control.

### 4\. Additional Environment Files

Laravel mendukung beberapa file environment.

Contohnya:

```text
.env
.env.local
.env.staging
.env.production
```

Sebelum memuat environment variables, Laravel akan memeriksa apakah terdapat `APP_ENV` dari lingkungan eksternal atau argumen CLI `--env`.

Jika tersedia, Laravel akan mencoba memuat file `.env.[APP_ENV]`.

Jika file tersebut tidak ditemukan, Laravel akan menggunakan `.env` sebagai alternatif.

### Environment Variable Types

Secara umum, nilai dalam file `.env` dibaca sebagai string.

Namun, Laravel menyediakan beberapa nilai khusus agar fungsi `env()` dapat menghasilkan tipe data yang berbeda.

| Nilai .env | Hasil env()   |
| ---------- | ------------- |
| true       | Boolean true  |
| (true)     | Boolean true  |
| false      | Boolean false |
| (false)    | Boolean false |
| empty      | String kosong |
| (empty)    | String kosong |
| null       | Null          |
| (null)     | Null          |

Jika nilai environment variable mengandung spasi, gunakan tanda kutip ganda.

```env
APP_NAME="My Application"
```

### Retrieving Environment Configuration

Laravel menyediakan fungsi `env()` untuk mengambil nilai environment variables.

Seluruh variabel dalam `.env` akan dimuat ke PHP superglobal `$_ENV` ketika aplikasi menerima request.

Contoh penggunaan dalam file konfigurasi:

```php
'debug' => (bool) env('APP_DEBUG', false),
```

Penjelasan:

* `APP_DEBUG`: Nama environment variable.

* `false`: Nilai default jika variabel tidak ditemukan.

* `(bool)`: Mengubah hasil menjadi tipe boolean.

Parameter kedua dalam fungsi `env()` merupakan nilai default.

Contoh:

```php
$value = env('APP_DEBUG', false);
```

Jika `APP_DEBUG` tidak ditemukan, fungsi tersebut akan mengembalikan `false`.

Catatan: Fungsi `env()` sebaiknya hanya digunakan di dalam file konfigurasi Laravel. Untuk mengambil konfigurasi dari bagian aplikasi lainnya, gunakan fungsi `config()`.

### Determining the Current Environment

Laravel menggunakan variabel `APP_ENV` untuk menentukan lingkungan aplikasi yang sedang berjalan.

Contohnya:

```env
APP_ENV=local
```

Laravel menyediakan `App` facade untuk mengetahui lingkungan aplikasi.

```php
use Illuminate\Support\Facades\App;

$environment = App::environment();
```

### Memeriksa Environment Tertentu

Untuk memeriksa apakah aplikasi sedang berjalan dalam lingkungan `local`:

```php
if (App::environment('local')) {
    // The environment is local
}
```

Untuk memeriksa beberapa environment sekaligus:

```php
if (App::environment(['local', 'staging'])) {
    // The environment is either local OR staging
}
```

Fungsi tersebut akan mengembalikan `true` jika lingkungan aplikasi cocok dengan salah satu nilai yang diberikan.

Penentuan environment juga dapat ditimpa menggunakan environment variable `APP_ENV` pada tingkat server.

### Encrypting Environment Files

File `.env` yang tidak terenkripsi tidak boleh disimpan dalam source control.

Laravel menyediakan fitur enkripsi environment file agar file konfigurasi dapat disimpan bersama source code dengan lebih aman.

### 1\. Encryption

Gunakan perintah berikut untuk mengenkripsi `.env`:

```bash
php artisan env:encrypt
```

Laravel akan menghasilkan file:

```text
.env.encrypted
```

Kunci dekripsi akan ditampilkan setelah proses selesai.

Simpan kunci tersebut di tempat yang aman, misalnya password manager.

### Menggunakan Encryption Key Sendiri

```bash
php artisan env:encrypt --key=YOUR_ENCRYPTION_KEY
```

Secara default, Laravel menggunakan cipher `AES-256-CBC` yang membutuhkan kunci sepanjang 32 karakter.

Laravel juga mendukung cipher lain melalui opsi `--cipher`.

### Mengenkripsi Environment Tertentu

Jika memiliki beberapa environment file, gunakan opsi `--env`.

```bash
php artisan env:encrypt --env=staging
```

Perintah tersebut mengenkripsi file environment staging.

### 2\. Readable Variable Names

Laravel menyediakan opsi `--readable` untuk mempertahankan nama variabel agar tetap terlihat setelah dienkripsi.

```bash
php artisan env:encrypt --readable
```

Contoh hasil:

```env
APP_NAME=eyJpdiI6...
APP_ENV=eyJpdiI6...
APP_KEY=eyJpdiI6...
APP_DEBUG=eyJpdiI6...
APP_URL=eyJpdiI6...
```

Dengan format ini, nama environment variables tetap dapat dibaca, tetapi nilainya sudah terenkripsi.

Keuntungannya:

* Mempermudah pemeriksaan konfigurasi.

* Mempermudah review perubahan dalam pull request.

* Mengetahui variabel yang ditambahkan, dihapus, atau diubah namanya.

Laravel dapat mendeteksi format enkripsi tersebut secara otomatis ketika melakukan dekripsi.

### 3\. Updating Readable Environment Files

Untuk memperbarui file terenkripsi dengan mempertahankan nilai yang tidak berubah:

```bash
php artisan env:encrypt --readable --key=YOUR_ENCRYPTION_KEY
```

Laravel akan mempertahankan nilai yang masih sama dan menghapus variabel yang sudah tidak ada dalam file sumber.

Jika ingin mengenkripsi ulang seluruh nilai, gunakan `--force`:

```bash
php artisan env:encrypt --readable --force --key=YOUR_ENCRYPTION_KEY
```

Opsi tersebut juga dapat digunakan ketika ingin mengganti encryption key atau memperbarui file terenkripsi yang tidak valid.

### 4\. Decryption

Untuk mengembalikan file terenkripsi menjadi `.env`, gunakan:

```bash
php artisan env:decrypt
```

Laravel mengambil encryption key dari environment variable:

```text
LARAVEL_ENV_ENCRYPTION_KEY
```

Kunci juga dapat diberikan secara langsung:

```bash
php artisan env:decrypt --key=YOUR_ENCRYPTION_KEY
```

Laravel akan mendekripsi `.env.encrypted` dan menghasilkan kembali file `.env`.

### Menggunakan Cipher Khusus

```bash
php artisan env:decrypt --key=YOUR_ENCRYPTION_KEY --cipher=AES-128-CBC
```

### Mendekripsi Environment Tertentu

```bash
php artisan env:decrypt --env=staging
```

### Menimpa File Environment yang Sudah Ada

```bash
php artisan env:decrypt --force
```

Opsi `--force` memungkinkan Laravel menimpa file environment yang sudah ada.

### Accessing Configuration Values

Laravel menyediakan dua cara utama untuk mengambil nilai konfigurasi aplikasi:

* Config facade.

* Fungsi global `config()`.

Nilai konfigurasi dapat diakses menggunakan dot notation, yaitu format penulisan yang menggabungkan nama file dan nama opsi konfigurasi.

Contoh:

```php
use Illuminate\Support\Facades\Config;

$value = Config::get('app.timezone');
```

Menggunakan fungsi global:

```php
$value = config('app.timezone');
```

### Menentukan Nilai Default

Jika konfigurasi tidak ditemukan, Laravel dapat mengembalikan nilai default.

```php
$value = config('app.timezone', 'Asia/Seoul');
```

### Mengubah Nilai Konfigurasi Saat Runtime

Menggunakan Config facade:

```php
Config::set('app.timezone', 'America/Chicago');
```

Menggunakan fungsi `config()`:

```php
config(['app.timezone' => 'America/Chicago']);
```

Perubahan tersebut berlaku selama aplikasi berjalan dan tidak otomatis mengubah file konfigurasi permanen.

### Typed Configuration Retrieval

Config facade juga menyediakan metode pengambilan konfigurasi berdasarkan tipe data.

```php
Config::string('config-key');

Config::integer('config-key');

Config::float('config-key');

Config::boolean('config-key');

Config::array('config-key');

Config::collection('config-key');
```

Jika nilai konfigurasi tidak sesuai dengan tipe data yang diminta, Laravel akan menghasilkan exception.

### Configuration Caching

Laravel menyediakan fitur configuration caching untuk meningkatkan performa aplikasi.

Dengan perintah `config:cache`, seluruh konfigurasi aplikasi digabungkan ke dalam satu file cache sehingga dapat dimuat lebih cepat.

### 1\. Membuat Configuration Cache

```bash
php artisan config:cache
```

Perintah ini umumnya dijalankan ketika melakukan deployment ke production.

Jangan menjalankannya selama pengembangan lokal, karena konfigurasi mungkin sering mengalami perubahan.

### 2\. Dampak Configuration Caching

Setelah konfigurasi di-cache:

* Laravel tidak memuat file `.env` ketika menjalankan request atau perintah Artisan.

* Fungsi `env()` hanya akan membaca environment variables dari lingkungan eksternal atau sistem.

* Fungsi `config()` tetap dapat digunakan untuk mengambil konfigurasi aplikasi.

Karena itu, pastikan fungsi `env()` hanya digunakan di dalam file konfigurasi.

### 3\. Menghapus Configuration Cache

Jika ingin menghapus cache konfigurasi:

```bash
php artisan config:clear
```

Perintah tersebut menghapus konfigurasi yang sebelumnya di-cache.

### Configuration Publishing

Sebagian besar file konfigurasi Laravel sudah tersedia dalam direktori `config/`.

Namun, beberapa konfigurasi tidak diterbitkan secara default karena sebagian besar aplikasi tidak memerlukan perubahan pada konfigurasi tersebut.

Contohnya:

* `cors.php`

* `view.php`

Untuk menerbitkan file konfigurasi yang belum tersedia:

```bash
php artisan config:publish
```

Untuk menerbitkan seluruh file konfigurasi yang tersedia:

```bash
php artisan config:publish --all
```

### Debug Mode

Debug mode menentukan seberapa banyak informasi error yang ditampilkan kepada pengguna ketika terjadi kesalahan dalam aplikasi.

Konfigurasi ini dikendalikan melalui:

```env
APP_DEBUG=true
```

### Development

Saat pengembangan lokal:

```env
APP_DEBUG=true
```

Informasi error ditampilkan secara lebih lengkap untuk membantu developer menemukan masalah.

### Production

Pada server production:

```env
APP_DEBUG=false
```

Debug mode harus dinonaktifkan dalam production.

Jika tetap aktif, informasi sensitif seperti konfigurasi aplikasi dapat terekspos kepada pengguna.

### Maintenance Mode

Maintenance Mode memungkinkan developer menonaktifkan sementara akses normal ke aplikasi ketika sedang melakukan pembaruan atau pemeliharaan.

Ketika aktif, Laravel menampilkan halaman maintenance kepada pengguna.

Laravel menggunakan middleware untuk memeriksa status maintenance mode.

Jika aplikasi sedang dalam mode tersebut, Laravel menghasilkan HTTP status code `503`.

### 1\. Mengaktifkan Maintenance Mode

```bash
php artisan down
```

Setelah dijalankan, pengguna akan melihat halaman maintenance.

### 2\. Refresh Header

Untuk mengirimkan HTTP Refresh Header:

```bash
php artisan down --refresh=15
```

Browser akan menerima instruksi untuk memuat ulang halaman setelah 15 detik.

### 3\. Retry Header

```bash
php artisan down --retry=60
```

Perintah tersebut mengatur nilai HTTP `Retry-After` menjadi 60 detik.

Header ini memberikan informasi kapan pengguna dapat mencoba mengakses aplikasi kembali.

### Bypassing Maintenance Mode

Laravel memungkinkan developer melewati maintenance mode menggunakan secret token.

### 1\. Mengatur Secret Token

```bash
php artisan down --secret="YOUR_SECRET_TOKEN"
```

Setelah maintenance mode aktif, developer dapat mengakses URL khusus:

```text
https://example.com/YOUR_SECRET_TOKEN
```

Laravel akan memberikan maintenance mode bypass cookie kepada browser.

Setelah cookie diterbitkan, browser tersebut dapat mengakses aplikasi secara normal meskipun maintenance mode masih aktif.

### 2\. Membuat Secret Token Otomatis

Laravel dapat menghasilkan secret token secara otomatis:

```bash
php artisan down --with-secret
```

Token akan ditampilkan setelah maintenance mode diaktifkan.

Catatan: Gunakan karakter alfanumerik dan tanda hubung (`-`). Hindari karakter khusus URL seperti `?` dan `&`.

### Maintenance Mode on Multiple Servers

Secara default, Laravel menggunakan sistem berbasis file untuk menentukan status maintenance mode.

Artinya, jika aplikasi berjalan di beberapa server, perintah:

```bash
php artisan down
```

harus dijalankan pada setiap server.

Sebagai alternatif, Laravel menyediakan sistem berbasis cache.

Contoh konfigurasi dalam `.env`:

```env
APP_MAINTENANCE_DRIVER=cache
APP_MAINTENANCE_STORE=database
```

Dengan pendekatan ini, perintah maintenance mode cukup dijalankan pada satu server.

Syaratnya, seluruh server harus menggunakan cache store yang dapat diakses bersama agar status maintenance tetap konsisten.

### Pre-Rendering the Maintenance Mode View

Ketika maintenance mode diaktifkan, Laravel biasanya harus memuat sebagian framework terlebih dahulu sebelum menampilkan halaman maintenance.

Hal ini berpotensi menyebabkan error ketika pengguna mengakses aplikasi saat dependency atau komponen infrastruktur sedang diperbarui.

Untuk mengatasi masalah tersebut, Laravel menyediakan fitur pre-rendering maintenance view.

Contoh:

```bash
php artisan down --render="errors::503"
```

Dengan fitur ini, Laravel dapat menampilkan halaman maintenance sebelum seluruh dependency aplikasi dimuat.

### Redirecting Maintenance Mode Requests

Secara default, Laravel menampilkan halaman maintenance pada seluruh URL yang diakses pengguna.

Namun, developer dapat mengarahkan seluruh request ke URL tertentu menggunakan opsi `--redirect`.

Contoh:

```bash
php artisan down --redirect=/
```

Perintah tersebut mengarahkan seluruh request ke halaman utama (`/`).

### Disabling Maintenance Mode

Untuk menonaktifkan maintenance mode:

```bash
php artisan up
```

Laravel juga memungkinkan developer membuat halaman maintenance sendiri.

Lokasi template:

```text
resources/
└── views/
    └── errors/
        └── 503.blade.php
```

File `503.blade.php` digunakan untuk menyesuaikan tampilan halaman maintenance.

### Maintenance Mode and Queues

Ketika aplikasi berada dalam maintenance mode, queued jobs tidak akan diproses.

Job yang berada dalam antrean akan tetap menunggu hingga maintenance mode dinonaktifkan.

Setelah aplikasi kembali normal, pemrosesan antrean akan berjalan seperti biasa.

### Alternatives to Maintenance Mode

Maintenance mode menyebabkan aplikasi mengalami downtime selama proses pemeliharaan.

Untuk aplikasi yang membutuhkan ketersediaan tinggi, Laravel merekomendasikan penggunaan platform terkelola seperti Laravel Cloud.

Platform tersebut mendukung zero-downtime deployment, sehingga pembaruan aplikasi dapat dilakukan tanpa mengharuskan pengguna mengalami downtime.

### Ringkasan

| Materi             | Fungsi                              |
| ------------------ | ----------------------------------- |
| config/            | Menyimpan file konfigurasi Laravel  |
| .env               | Menyimpan environment variables     |
| .env.example       | Template konfigurasi environment    |
| env()              | Mengambil environment variables     |
| App::environment() | Memeriksa environment aplikasi      |
| env:encrypt        | Mengenkripsi file environment       |
| env:decrypt        | Mendekripsi file environment        |
| config()           | Mengambil atau mengubah konfigurasi |
| config:cache       | Menyimpan konfigurasi dalam cache   |
| config:clear       | Menghapus configuration cache       |
| config:publish     | Menerbitkan file konfigurasi        |
| APP_DEBUG          | Mengatur debug mode                 |
| artisan down       | Mengaktifkan maintenance mode       |
| artisan up         | Menonaktifkan maintenance mode      |

### Referensi

* [Laravel Documentation: Configuration](https://laravel.com/docs/13.x/configuration?utm_source=chatgpt.com)

* [Laravel Documentation: Installation](https://laravel.com/docs/13.x/installation?utm_source=chatgpt.com)
