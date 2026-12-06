### Laravel Starter Kits

Laravel Starter Kits adalah kumpulan kode awal (boilerplate) yang disediakan Laravel untuk mempercepat proses pembuatan aplikasi.

Starter Kit menyediakan fondasi aplikasi yang sudah mencakup:

* Routes.

* Controllers.

* Views.

* Authentication.

* Struktur frontend.

Artinya, kita tidak perlu membangun seluruh fitur dasar dari nol. Manusia memang suka mengulang pekerjaan yang sudah pernah diselesaikan, jadi Laravel mencoba mencegahnya.

### 1\. Introduction

Laravel menyediakan Starter Kits untuk membantu developer memulai proyek baru.

Semua Starter Kit menggunakan Laravel Fortify untuk menangani authentication, seperti:

* Login.

* Register.

* Logout.

* Password reset.

* Email verification.

Starter Kit bersifat opsional. Kita tetap bisa membuat aplikasi Laravel dari instalasi kosong tanpa menggunakannya.

### 2\. Membuat Aplikasi Menggunakan Starter Kit

Ada tiga tahapan utama.

### A. Instalasi Laravel CLI

Jika PHP dan Composer sudah terinstal, kita bisa memasang Laravel CLI menggunakan:

```bash
curl -fsSL https://laravel.com/install.sh | sh
```

Perintah tersebut digunakan pada macOS/Linux.

### B. Membuat proyek

```bash
laravel new my-app
```

Laravel CLI akan meminta kita memilih beberapa konfigurasi, termasuk bahasa pemrograman frontend dan Starter Kit yang ingin digunakan.

### C. Menjalankan aplikasi

Masuk ke direktori proyek:

```bash
cd my-app
```

Instal dependency frontend dan build assets:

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

Alur pembuatan aplikasi

* Instal Laravel CLI

* Buat proyek dengan `laravel new my-app`

* Pilih Starter Kit

* Instal dependency dengan NPM

* Jalankan `composer run dev`

* Akses aplikasi melalui browser

### 3\. Available Starter Kits

Laravel menyediakan empat Starter Kit utama.

![File:React-icon.svg - Wikimedia Commons](https://images.openai.com/static-rsc-4/GAruqNlRgX0K-6SLOSgLIXhPRmx9hipuX-kgsl4quf_xww3OSQXjUqNhG0h0MVMA-bQzDdv8YnLH__ZCCLFU_fYB_UI9KCSOodOaZCGLrXCIQiQ3sYLI8Os2IE6KybxkLOhxg1hqy5LOGO1uuYTI4LLDjkDvplNnxptFa62G3OW340PUIZZTjzF7rZb2wjOR?purpose=fullsize)

React Starter Kit

Menggunakan React untuk frontend dengan Inertia sebagai penghubung ke Laravel.

* React 19

* TypeScript

* Tailwind CSS

* shadcn/ui

![Download Svelte Logo Vector Online | Logowik](https://images.openai.com/static-rsc-4/WI0PS5jQJlJzhl1fYgUs2kZqTYq6zDYlCMiPnLtG2aPlhZmFLtmS0Vh7Ue9Jitu6V1QAru7WSN2WTp_fd1_PCvmuycFWapAonszxP823SbJ9fMj5FZeE-3ujkBnGfWdyH9Ige5vmS8hxFTRa3_Dw2fYV1Vc1yYuiAU8ShdFvH-CqvPEMMifuv76xOjsdZhFf?purpose=fullsize)

Svelte Starter Kit

Menggunakan Svelte untuk membangun frontend.

* Svelte 5

* TypeScript

* Tailwind CSS

* shadcn-svelte

![Incentius](https://images.openai.com/static-rsc-4/BnJNbtvjfV3XgBd7_OOT1kylRTgd9yfIBxFtCS5LGe4I5CShcz_MtZN9D_gQK80p1jWFzOh6k4lrF-9rSQoyJRiBRu5Q-eAtFZh_zI41ebS91sFleV6NM5RCtrJszlaRzhCwbd1M0FbF66840BGmveCNrgN69nGD1WWFw1_9aY6U8xIbXiKKEgOa9Ry03IDB?purpose=fullsize)

Vue Starter Kit

Menggunakan Vue Composition API.

* Vue 3

* TypeScript

* Tailwind CSS

* shadcn-vue

![Laravel Livewire Logo PNG,  Vector (AI, EPS, CDR, PDF, SVG) - iconLogoVector](https://images.openai.com/static-rsc-4/VFIFc_T2L-0_FhNwohe4gBcICCZ0kbw1uI0Eln5VNZ0kK5U0vQLO2oUd1vstskWojlxG9AkY-2XQ_RnaQ93lU9cXhHRwRkW8Dqnr9n4T7B7lL8Fa9p78I-TR8VUJFKFQEw0hU-tTgnwLMS1FN45PsZ2zp-vxffrXlvHcrSPZbbv0CSAlppp_1Gxn7Ca2e-xI?purpose=fullsize)

Livewire Starter Kit

Menggunakan PHP untuk membangun frontend dinamis.

* Livewire 4

* Tailwind CSS

* Flux UI

### Perbandingan

| Starter Kit | Frontend    | Penghubung |
| ----------- | ----------- | ---------- |
| React       | React       | Inertia    |
| Svelte      | Svelte      | Inertia    |
| Vue         | Vue         | Inertia    |
| Livewire    | PHP + Blade | Livewire   |

### 4\. Starter Kit Customization

Salah satu hal penting dari Starter Kit adalah seluruh kode backend dan frontend tetap berada di dalam proyek Laravel.

Kita bebas mengubah struktur maupun tampilannya.

### A. React

Sebagian besar kode frontend berada di:

```text
resources/js/
├── components/
├── hooks/
├── layouts/
├── lib/
├── pages/
└── types/
```

Fungsi masing-masing direktori:

| Direktori  | Fungsi                                      |
| ---------- | ------------------------------------------- |
| components | Komponen React yang dapat digunakan kembali |
| hooks      | Custom React Hooks                          |
| layouts    | Struktur layout halaman                     |
| lib        | Utility functions dan konfigurasi           |
| pages      | Komponen halaman                            |
| types      | Definisi tipe TypeScript                    |

### Menggunakan shadcn/ui

Laravel React Starter Kit menggunakan shadcn/ui.

Kita bisa menambahkan komponen menggunakan:

```bash
npx shadcn@latest add switch
```

Komponen tersebut akan ditambahkan ke:

```text
resources/js/components/ui/switch.tsx
```

Kemudian dapat digunakan:

```tsx
import { Switch } from "@/components/ui/switch"

const MyPage = () => {
    return (
        <div>
            <Switch />
        </div>
    );
};

export default MyPage;
```

### B. Svelte

Struktur direktori:

```text
resources/js/
├── components/
├── layouts/
├── lib/
├── pages/
└── types/
```

Perbedaannya dengan React:

* Tidak memiliki direktori `hooks` bawaan seperti struktur React Starter Kit.

* Menggunakan Svelte rune modules dalam `lib`.

* Komponen menggunakan format `.svelte`.

Menambahkan komponen:

```bash
npx shadcn-svelte@latest add switch
```

Contoh penggunaan:

```svelte
<script lang="ts">
    import { Switch } from '@/components/ui/switch'
</script>

<div>
    <Switch />
</div>
```

### C. Vue

Struktur direktori:

```text
resources/js/
├── components/
├── composables/
├── layouts/
├── lib/
├── pages/
└── types/
```

Vue menggunakan `composables` untuk menyimpan reusable logic.

Menambahkan komponen:

```bash
npx shadcn-vue@latest add switch
```

Contoh penggunaan:

```vue
<script setup lang="ts">
import { Switch } from '@/components/ui/switch'
</script>

<template>
    <div>
        <Switch />
    </div>
</template>
```

### D. Livewire

Berbeda dari ketiga Starter Kit sebelumnya, Livewire lebih banyak menggunakan direktori `resources/views`.

```text
resources/views/
├── components/
├── flux/
├── layouts/
├── pages/
├── partials/
├── dashboard.blade.php
└── welcome.blade.php
```

| Direktori/File      | Fungsi                                |
| ------------------- | ------------------------------------- |
| components          | Komponen yang dapat digunakan kembali |
| flux                | Komponen Flux yang dikustomisasi      |
| layouts             | Layout aplikasi                       |
| pages               | Halaman Livewire                      |
| partials            | Potongan template Blade               |
| dashboard.blade.php | Dashboard pengguna                    |
| welcome.blade.php   | Halaman awal pengunjung               |

### 5\. Layout Customization

Setiap Starter Kit menyediakan pilihan layout.

Secara umum terdapat dua layout utama:

![Dashboard Sidebar Navigation + Tooltip (Dark/Light) by Fahad Ibn Sayeed for Musemind on Dribbble](https://images.openai.com/static-rsc-4/Bd8r8dzDizGbvog-al7I7fWf67zUKRq6vRrJc49I2fQ3Uu7sCLgQSuAbfzBv6vTwKwE_xZsWkBRZ236iyyx8Kxp49Xlc3aMVPKXtXjceGXOHelf8txeLMbNWwavFWN7M9ogcFtXZh0CjRhwXaf03B326cj6clm9d_Wmfc6yXl9emLNqQZOQVGpYSkFHu45U-?purpose=fullsize)

Sidebar Layout

Navigasi berada di sisi halaman.

![Morvin - Laravel 11 with Vite Admin & Dashboard Template | Themesdesign](https://images.openai.com/static-rsc-4/5vRrzRwvy7Uz5Mrgo755HLltziJ8RjwhDh7oo_9ZnbHX9A_gHlgKT8EUenKlmmgz86cAqGJP0Few5qIrIjM12lxWGbkmS0bGfb4sjCB4o31cNVv6WNIMHRRyqDykaf9XhcJCps9OjQItMlzBchUmJqZIJqEruEFbLOICRcMvczLxY_6vITQt30TTtcd5-uoo?purpose=fullsize)

Header Layout

Navigasi berada di bagian atas.

### React Layout

File konfigurasi:

```text
resources/js/layouts/app-layout.tsx
```

Menggunakan sidebar:

```tsx
import AppLayoutTemplate from '@/layouts/app/app-sidebar-layout';
```

Menggunakan header:

```tsx
import AppLayoutTemplate from '@/layouts/app/app-header-layout';
```

### Sidebar Variants

React Starter Kit juga menyediakan tiga variasi sidebar:

| Variant  | Karakteristik                     |
| -------- | --------------------------------- |
| sidebar  | Sidebar standar                   |
| inset    | Konten utama memiliki ruang inset |
| floating | Sidebar tampil mengambang         |

Contoh:

```tsx
<Sidebar collapsible="icon" variant="sidebar">
```

```tsx
<Sidebar collapsible="icon" variant="inset">
```

```tsx
<Sidebar collapsible="icon" variant="floating">
```

### Authentication Layout

Halaman login dan register juga memiliki tiga pilihan layout:

* `simple`

* `card`

* `split`

Pengaturan berada di:

```text
resources/js/layouts/auth-layout.tsx
```

Konsep customization yang sama juga tersedia pada Svelte, Vue, dan Livewire, tetapi lokasi file serta sintaksnya menyesuaikan teknologi masing-masing.

### 6\. Authentication

Konsep penting

Authentication adalah proses untuk memverifikasi identitas pengguna.

Contohnya ketika seseorang login menggunakan email dan password.

Laravel Starter Kits menggunakan Laravel Fortify untuk menangani proses tersebut.

Fortify menyediakan beberapa fitur:

| Route                 | Method   | Fungsi                         |
| --------------------- | -------- | ------------------------------ |
| /login                | GET      | Menampilkan form login         |
| /login                | POST     | Memproses login                |
| /logout               | POST     | Logout                         |
| /register             | GET      | Menampilkan form registrasi    |
| /register             | POST     | Membuat akun                   |
| /forgot-password      | GET      | Form permintaan reset password |
| /reset-password       | POST     | Memperbarui password           |
| /email/verify         | GET      | Notifikasi verifikasi email    |
| /two-factor-challenge | GET/POST | Proses verifikasi 2FA          |

Untuk melihat seluruh route aplikasi, gunakan:

```bash
php artisan route:list
```

Perintah tersebut menampilkan daftar route yang terdaftar di aplikasi Laravel.

### Enabling and Disabling Features

Kita bisa mengaktifkan atau menonaktifkan fitur authentication melalui:

```text
config/fortify.php
```

Contoh:

```php
use Laravel\Fortify\Features;

'features' => [
    Features::registration(),
    Features::resetPasswords(),
    Features::emailVerification(),

    Features::twoFactorAuthentication([
        'confirm' => true,
        'confirmPassword' => true,
    ]),
],
```

Penjelasan:

| Feature                   | Fungsi                              |
| ------------------------- | ----------------------------------- |
| registration()            | Mengaktifkan registrasi             |
| resetPasswords()          | Mengaktifkan reset password         |
| emailVerification()       | Mengaktifkan verifikasi email       |
| twoFactorAuthentication() | Mengaktifkan autentikasi dua faktor |

Jika ingin menonaktifkan registrasi publik, hapus:

```php
Features::registration(),
```

Catatan: Pada Starter Kit React, Vue, dan Svelte, referensi route yang sudah dinonaktifkan juga perlu dibersihkan dari frontend. Dokumentasi menyebut penggunaan Wayfinder untuk menghasilkan definisi route yang type-safe saat build.

### 7\. Customizing User Creation and Password Reset

Laravel menyediakan Action Classes untuk mengatur proses pembuatan akun dan reset password.

Lokasinya:

```text
app/Actions/Fortify/
├── CreateNewUser.php
├── ResetUserPassword.php
└── PasswordValidationRules.php
```

Fungsinya:

| File                        | Tanggung jawab                     |
| --------------------------- | ---------------------------------- |
| CreateNewUser.php           | Validasi dan membuat pengguna baru |
| ResetUserPassword.php       | Validasi dan memperbarui password  |
| PasswordValidationRules.php | Menentukan aturan password         |

### Contoh modifikasi registrasi

Misalnya kita ingin menambahkan field nomor telepon saat pengguna mendaftar.

```php
public function create(array $input): User
{
    Validator::make($input, [
        'name' => ['required', 'string', 'max:255'],
        'email' => ['required', 'email', 'max:255', 'unique:users'],
        'phone' => ['required', 'string', 'max:20'],
        'password' => $this->passwordRules(),
    ])->validate();

    return User::create([
        'name' => $input['name'],
        'email' => $input['email'],
        'phone' => $input['phone'],
        'password' => Hash::make($input['password']),
    ]);
}
```

Ada beberapa konsep penting di sini:

* `Validator::make()` melakukan validasi input.

* `required` memastikan field wajib diisi.

* `unique:users` memastikan email belum digunakan.

* `Hash::make()` mengamankan password dengan hashing.

* `User::create()` menyimpan data pengguna ke database.

Jangan lupa menambahkan kolom `phone` pada tabel `users` dan menyesuaikan konfigurasi mass assignment model.

### 8\. Two-Factor Authentication (2FA)

Two-Factor Authentication adalah mekanisme keamanan yang menggunakan dua tahap verifikasi.

Contohnya:

* Pengguna memasukkan email dan password.

* Pengguna memasukkan kode verifikasi dari aplikasi authenticator.

Laravel Starter Kits mendukung aplikasi authenticator yang kompatibel dengan TOTP.

TOTP adalah singkatan dari Time-Based One-Time Password.

Fitur 2FA dapat dikonfigurasi melalui:

```text
config/fortify.php
```

Contoh:

```php
Features::twoFactorAuthentication([
    'confirm' => true,
    'confirmPassword' => true,
]),
```

Penjelasan:

* `confirm`: pengguna harus memverifikasi kode sebelum 2FA benar-benar diaktifkan.

* `confirmPassword`: pengguna harus mengonfirmasi password sebelum mengaktifkan atau menonaktifkan 2FA.

### 9\. Rate Limiting

Rate Limiting digunakan untuk membatasi jumlah permintaan dalam periode tertentu.

Salah satu penerapannya adalah mencegah percobaan login berulang yang berlebihan.

Konfigurasi dilakukan melalui:

```text
app/Providers/FortifyServiceProvider.php
```

Contoh:

```php
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Cache\RateLimiting\Limit;

RateLimiter::for('login', function ($request) {
    return Limit::perMinute(5)
        ->by($request->email.$request->ip());
});
```

Penjelasan:

* `perMinute(5)` membatasi hingga lima percobaan dalam satu menit.

* `by()` menentukan identitas yang digunakan untuk mengelompokkan batas permintaan.

* Kombinasi email dan IP digunakan sebagai kunci pembatasan.

### 10\. Teams

Fitur Teams memungkinkan satu pengguna tergabung dalam satu atau beberapa tim.

Setiap pengguna juga memiliki current team, yaitu tim yang sedang aktif.

Fitur ini berguna untuk aplikasi yang mendukung banyak organisasi atau kelompok kerja.

Contohnya:

Workspace

User A

Authenticated

Team yang tersedia

Team Alpha

Active

Team Beta

Team Gamma

Fitur Teams menyediakan kemampuan:

* Membuat tim.

* Mengganti tim aktif.

* Mengundang anggota.

* Mengelola anggota.

* Memperbarui informasi tim.

### Team-aware Routing

Ketika menggunakan Teams, URL dapat menyertakan slug tim aktif.

Contoh:

```text
/{current_team}/dashboard
```

Halaman pengelolaan tim:

```text
/settings/teams/{team}
```

Laravel juga memastikan pengguna yang sedang login memiliki akses terhadap tim yang diminta melalui route tersebut.

### 11\. WorkOS AuthKit Authentication

Selain autentikasi bawaan Laravel, Starter Kit juga mendukung WorkOS AuthKit.

WorkOS menyediakan layanan autentikasi tambahan.

Fitur yang ditawarkan:

* Social Authentication: Google, Microsoft, GitHub, Apple.

* Passkey Authentication.

* Magic Auth melalui email.

* Single Sign-On (SSO).

Untuk menggunakannya, diperlukan akun WorkOS.

Saat membuat proyek menggunakan Laravel CLI, pilih opsi WorkOS pada konfigurasi Starter Kit.

### Perbandingan Authentication

| Laravel Fortify      | WorkOS AuthKit                |
| -------------------- | ----------------------------- |
| Login email/password | Social login                  |
| Registrasi           | Passkey                       |
| Password reset       | Magic Auth                    |
| Email verification   | SSO                           |
| 2FA                  | Integrasi identitas eksternal |

### 12\. Kesimpulan

Laravel Starter Kits bukan sekadar template tampilan. Starter Kit menyediakan fondasi backend dan frontend yang dapat dikembangkan sesuai kebutuhan aplikasi.

Konsep penting yang perlu dipahami:

| Konsep        | Peran                               |
| ------------- | ----------------------------------- |
| Starter Kit   | Fondasi awal aplikasi               |
| Inertia       | Penghubung Laravel dan JS Framework |
| Livewire      | Frontend dinamis berbasis PHP       |
| Fortify       | Backend authentication              |
| Wayfinder     | Type-safe route generation          |
| Tailwind      | Styling frontend                    |
| shadcn/ui     | Komponen UI                         |
| Flux UI       | Komponen UI untuk Livewire          |
| Teams         | Pengelolaan kelompok pengguna       |
| Rate Limiting | Membatasi jumlah request            |

### 13\. MOC

```text
starter-kits/
├── MOC-starter-kits.md
├── introduction.md
├── installation/
│   ├── laravel-cli.md
│   ├── creating-application.md
│   └── running-development-server.md
├── available-starter-kits/
│   ├── react.md
│   ├── svelte.md
│   ├── vue.md
│   └── livewire.md
├── customization/
│   ├── directory-structure.md
│   ├── layouts.md
│   └── ui-components.md
├── authentication/
│   ├── fortify.md
│   ├── authentication-routes.md
│   ├── feature-configuration.md
│   ├── user-creation.md
│   ├── password-reset.md
│   ├── two-factor-authentication.md
│   └── rate-limiting.md
├── teams/
│   ├── team-management.md
│   └── team-aware-routing.md
└── workos/
    └── authkit.md
```

### 14\. Urutan Belajar Berikutnya

Sebelum masuk ke implementasi Starter Kit yang kompleks, ada beberapa materi yang sebaiknya dikuasai:

* Laravel Routing.

* Controller.

* Blade dan Components.

* Database dan Eloquent ORM.

* Authentication.

* Middleware.

Catatan belajar: Jangan mencoba menghafalkan semua fitur Starter Kit sekaligus. Pahami dulu hubungan antara Route → Controller → Model → View. Setelah alur tersebut jelas, konsep Starter Kit akan jauh lebih mudah dipahami.
