### Struktur Direktori Laravel 13

### 1\. Pendahuluan

Struktur aplikasi default Laravel dirancang untuk menjadi titik awal yang baik bagi aplikasi berskala kecil maupun besar.

Namun, kamu bebas mengatur struktur aplikasi sesuai kebutuhan. Laravel hampir tidak membatasi lokasi penyimpanan suatu class, selama Composer dapat melakukan autoload terhadap class tersebut.

### 2\. Direktori Root

Direktori root adalah direktori utama proyek Laravel. Di dalamnya terdapat beberapa direktori penting.

### `app/`

Berisi kode inti aplikasi. Hampir semua class yang dibuat untuk aplikasi akan berada di direktori ini.

### `bootstrap/`

Berisi file `app.php` yang digunakan untuk melakukan bootstrap framework Laravel.

Direktori ini juga memiliki folder `cache/` yang menyimpan file hasil generate framework untuk meningkatkan performa, seperti:

* Cache route.

* Cache service.

### `config/`

Berisi seluruh file konfigurasi aplikasi.

Sebaiknya pelajari file-file di dalam direktori ini untuk memahami berbagai opsi konfigurasi yang tersedia.

### `database/`

Berisi berbagai kebutuhan database, seperti:

* Database migrations.

* Model factories.

* Database seeds.

Direktori ini juga dapat digunakan untuk menyimpan database SQLite.

### `public/`

Berisi file `index.php`, yaitu titik masuk (entry point) untuk semua request yang diterima aplikasi.

File tersebut juga mengatur proses autoloading.

Direktori ini menjadi tempat penyimpanan aset publik, seperti:

* Gambar.

* JavaScript.

* CSS.

### `resources/`

Berisi:

* Views aplikasi.

* Aset mentah yang belum dikompilasi, seperti CSS dan JavaScript.

### `routes/`

Berisi seluruh definisi route aplikasi.

Secara default, Laravel menyediakan dua file route:

* `web.php`

* `console.php`

### `web.php`

Berisi route yang dimasukkan Laravel ke dalam middleware group `web`.

Middleware ini menyediakan:

* Session state.

* Perlindungan CSRF.

* Enkripsi cookie.

Jika aplikasi tidak menyediakan RESTful API stateless, kemungkinan besar seluruh route akan didefinisikan di `web.php`.

### `console.php`

Digunakan untuk mendefinisikan console command berbasis closure.

Setiap closure terhubung dengan instance command sehingga dapat berinteraksi dengan metode input dan output command.

Meskipun file ini tidak mendefinisikan HTTP route, file ini menyediakan titik masuk berbasis console ke dalam aplikasi.

File ini juga dapat digunakan untuk menjadwalkan tugas (task scheduling).

### File Route Opsional

Laravel memungkinkan penambahan file route lainnya melalui Artisan command:

```bash
php artisan install:api
php artisan install:broadcasting
```

Perintah tersebut dapat memasang:

* `api.php`

* `channels.php`

`api.php`

Berisi route untuk API yang bersifat stateless.

Request yang masuk melalui route ini umumnya menggunakan autentikasi berbasis token dan tidak memiliki akses ke session state.

`channels.php`

Digunakan untuk mendaftarkan event broadcasting channel yang didukung aplikasi.

### `storage/`

Berisi berbagai file yang dihasilkan oleh aplikasi maupun framework, seperti:

* Log aplikasi.

* Compiled Blade templates.

* File-based sessions.

* File caches.

* File hasil generate lainnya.

Direktori ini dibagi menjadi tiga bagian:

| Direktori  | Fungsi                                            |
| ---------- | ------------------------------------------------- |
| app/       | Menyimpan file yang dihasilkan aplikasi           |
| framework/ | Menyimpan file dan cache hasil generate framework |
| logs/      | Menyimpan log aplikasi                            |

### `storage/app/public`

Digunakan untuk menyimpan file yang dibuat atau diunggah pengguna dan perlu diakses secara publik, misalnya avatar profil.

Agar direktori ini dapat diakses melalui web, buat symbolic link dari `public/storage` menuju direktori tersebut.

Gunakan perintah:

```bash
php artisan storage:link
```

### `tests/`

Berisi automated tests untuk aplikasi.

Laravel menyediakan contoh unit test dan feature test menggunakan Pest atau PHPUnit.

Setiap nama class test sebaiknya diakhiri dengan kata `Test`.

Menjalankan test secara langsung:

```bash
./vendor/bin/pest
```

atau:

```bash
./vendor/bin/phpunit
```

Laravel juga menyediakan Artisan command dengan tampilan hasil pengujian yang lebih informatif:

```bash
php artisan test
```

### `vendor/`

Berisi seluruh dependency Composer yang digunakan oleh aplikasi.

### 3\. Direktori `app/`

Sebagian besar kode aplikasi berada di dalam direktori `app/`.

Secara default, direktori ini menggunakan namespace `App` dan di-autoload oleh Composer menggunakan standar PSR-4.

Pada instalasi Laravel baru, direktori ini biasanya berisi:

* `Http/`

* `Models/`

* `Providers/`

Seiring perkembangan aplikasi, direktori lain dapat dibuat menggunakan Artisan command.

Contohnya, direktori `app/Console/` tidak akan tersedia secara default sampai kamu membuat command class menggunakan:

```bash
php artisan make:command
```

Direktori `Console/` dan `Http/` dapat dianggap sebagai dua jalur untuk berinteraksi dengan inti aplikasi:

* HTTP digunakan untuk menerima request melalui protokol HTTP.

* CLI digunakan untuk menjalankan perintah melalui terminal.

Keduanya merupakan mekanisme interaksi dengan aplikasi, bukan tempat utama untuk menyimpan business logic.

| Direktori | Isi                                   |
| --------- | ------------------------------------- |
| Console/  | Seluruh Artisan command               |
| Http/     | Controllers, middleware, dan requests |

Untuk melihat seluruh command yang tersedia guna membuat class:

```bash
php artisan list make
```

### 4\. Subdirektori dalam `app/`

Beberapa direktori berikut tidak tersedia secara default. Direktori tersebut akan dibuat ketika kamu menggunakan Artisan command tertentu.

### `Broadcasting/`

Berisi seluruh class broadcast channel aplikasi.

Dibuat menggunakan:

```bash
php artisan make:channel
```

Direktori ini akan muncul ketika kamu membuat channel pertama.

### `Console/`

Berisi custom Artisan command yang dibuat untuk aplikasi.

Buat command menggunakan:

```bash
php artisan make:command
```

### `Events/`

Berisi event class.

Direktori ini dapat dibuat menggunakan:

```bash
php artisan event:generate
```

atau:

```bash
php artisan make:event
```

Event digunakan untuk memberi tahu bagian lain dari aplikasi bahwa suatu tindakan telah terjadi.

Hal ini membantu menciptakan aplikasi yang lebih fleksibel dan mengurangi ketergantungan antarbagian kode (decoupling).

### `Exceptions/`

Berisi seluruh custom exception aplikasi.

Buat exception menggunakan:

```bash
php artisan make:exception
```

### `Http/`

Berisi:

* Controllers.

* Middleware.

* Form Requests.

Hampir seluruh logic yang menangani request masuk ke aplikasi ditempatkan di direktori ini.

### `Jobs/`

Berisi queueable jobs untuk aplikasi.

Direktori ini dibuat ketika kamu menjalankan:

```bash
php artisan make:job
```

Job dapat dijalankan melalui dua cara:

* Dimasukkan ke dalam queue untuk dijalankan nanti.

* Dijalankan secara langsung dalam siklus request saat ini.

Job yang berjalan secara langsung terkadang disebut sebagai command karena menerapkan pola desain Command Pattern.

### `Listeners/`

Berisi class yang menangani event.

Direktori ini dapat dibuat menggunakan:

```bash
php artisan event:generate
```

atau:

```bash
php artisan make:listener
```

Event listener menerima instance event dan menjalankan logic sebagai respons terhadap event tersebut.

Contoh:

Ketika event `UserRegistered` terjadi, listener `SendWelcomeEmail` dapat menangani pengiriman email selamat datang.

### `Mail/`

Berisi seluruh class yang merepresentasikan email yang dikirim oleh aplikasi.

Direktori ini dibuat menggunakan:

```bash
php artisan make:mail
```

Mail class memungkinkan seluruh logic pembuatan email dikemas dalam satu class sederhana.

Email dapat dikirim menggunakan metode:

```php
Mail::send();
```

### `Models/`

Berisi seluruh Eloquent Model aplikasi.

Eloquent ORM merupakan implementasi Active Record yang digunakan Laravel untuk berinteraksi dengan database.

Setiap tabel database biasanya memiliki Model yang berhubungan dengannya.

Model digunakan untuk:

* Mengambil data dari tabel.

* Melakukan query.

* Menambahkan record baru.

* Berinteraksi dengan data lainnya.

### `Notifications/`

Berisi seluruh notifikasi transaksional yang dikirim oleh aplikasi.

Direktori ini dibuat menggunakan:

```bash
php artisan make:notification
```

Laravel Notification menyediakan abstraksi untuk mengirim notifikasi melalui berbagai driver, seperti:

* Email.

* Slack.

* SMS.

* Database.

### `Policies/`

Berisi class authorization policy untuk aplikasi.

Direktori ini dibuat menggunakan:

```bash
php artisan make:policy
```

Policy digunakan untuk menentukan apakah pengguna memiliki izin melakukan tindakan tertentu terhadap suatu resource.

### `Providers/`

Berisi seluruh service provider aplikasi.

Service provider bertugas melakukan bootstrap aplikasi, seperti:

* Mendaftarkan service ke dalam service container.

* Mendaftarkan event.

* Menjalankan tugas persiapan lainnya sebelum aplikasi menerima request.

Pada instalasi Laravel baru, direktori ini sudah berisi `AppServiceProvider`.

Kamu dapat menambahkan service provider sendiri sesuai kebutuhan.

### `Rules/`

Berisi custom validation rule objects.

Direktori ini dibuat menggunakan:

```bash
php artisan make:rule
```

Rules digunakan untuk mengemas logic validasi yang kompleks ke dalam object sederhana.

### 5\. Ringkasan Struktur Direktori

```text
laravel/
├── app/
│   ├── Broadcasting/
│   ├── Console/
│   ├── Events/
│   ├── Exceptions/
│   ├── Http/
│   ├── Jobs/
│   ├── Listeners/
│   ├── Mail/
│   ├── Models/
│   ├── Notifications/
│   ├── Policies/
│   ├── Providers/
│   └── Rules/
│
├── bootstrap/
│   └── cache/
│
├── config/
│
├── database/
│
├── public/
│   ├── index.php
│   └── storage/
│
├── resources/
│
├── routes/
│   ├── web.php
│   ├── console.php
│   ├── api.php
│   └── channels.php
│
├── storage/
│   ├── app/
│   ├── framework/
│   └── logs/
│
├── tests/
│
└── vendor/
```

Catatan: Struktur di atas merupakan gambaran direktori yang mungkin ditemukan. Beberapa folder dan file bersifat opsional atau baru dibuat ketika dibutuhkan.

### 6\. Konsep Penting

| Konsep      | Penjelasan                                           |
| ----------- | ---------------------------------------------------- |
| Entry Point | Titik masuk request aplikasi, yaitu public/index.php |
| Autoloading | Mekanisme Composer memuat class secara otomatis      |
| PSR-4       | Standar pemetaan namespace ke direktori              |
| Middleware  | Lapisan yang memproses atau memeriksa HTTP request   |
| Controller  | Menangani request dan mengatur alur respons          |
| Model       | Representasi dan pengelolaan data database           |
| Migration   | Pengelolaan struktur database melalui kode           |
| Seeder      | Mengisi database dengan data awal atau contoh        |
| Event       | Menandakan bahwa suatu tindakan telah terjadi        |
| Listener    | Menangani event yang dipicu aplikasi                 |
| Job         | Unit pekerjaan yang dapat dijalankan melalui queue   |
| Policy      | Mengatur hak akses pengguna terhadap resource        |
