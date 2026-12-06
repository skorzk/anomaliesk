### Frontend Development di Laravel

Laravel merupakan framework backend yang menyediakan berbagai fitur untuk membangun aplikasi web modern, seperti routing, validasi, caching, queues, penyimpanan file, dan lainnya.

Namun, Laravel juga menyediakan beberapa pendekatan untuk membangun frontend, yaitu bagian aplikasi yang berinteraksi langsung dengan pengguna.

Ada dua pendekatan utama dalam membangun frontend menggunakan Laravel:

* Menggunakan PHP.

* Menggunakan JavaScript Framework seperti React, Svelte, atau Vue.

### 1\. Menggunakan PHP

Laravel memungkinkan kita membangun tampilan website menggunakan PHP melalui Views dan Blade.

### PHP dan Blade

Sebelum menggunakan Blade, PHP biasanya menghasilkan HTML menggunakan perintah `echo`.

Contoh PHP biasa:

```php
<div>
    <?php foreach ($users as $user): ?>
        Hello, <?php echo $user->name; ?> <br />
    <?php endforeach; ?>
</div>
```

Laravel menyediakan Blade sebagai templating engine yang membuat penulisan HTML dan PHP lebih sederhana.

Contoh menggunakan Blade:

```blade
<div>
    @foreach ($users as $user)
        Hello, {{ $user->name }} <br />
    @endforeach
</div>
```

Perhatikan perbedaannya:

| PHP biasa                 | Blade                      |
| ------------------------- | -------------------------- |
| foreach ($users as $user) | @foreach ($users as $user) |
| echo $user->name          | {{ $user->name }}          |
| Sintaks lebih panjang     | Sintaks lebih ringkas      |

Bagaimana cara kerjanya?

* Pengguna mengakses halaman website.

* Laravel mengambil data yang diperlukan, misalnya dari database.

* Blade menggabungkan data dengan template HTML.

* Laravel mengirimkan HTML ke browser.

* Browser menampilkan halaman kepada pengguna.

### Cara kerja interaksi Blade

Dalam pendekatan ini, ketika pengguna mengirim formulir atau melakukan interaksi tertentu, server biasanya mengirimkan dokumen HTML baru.

Browser kemudian melakukan render ulang terhadap halaman tersebut.

Pendekatan ini masih sangat cocok untuk banyak aplikasi web, terutama aplikasi yang tidak membutuhkan interaksi kompleks.

### 2\. Growing Expectations

Seiring berkembangnya aplikasi web, kebutuhan pengguna juga meningkat.

Pengguna mengharapkan aplikasi yang lebih dinamis, misalnya:

* Tampilan berubah tanpa memuat ulang seluruh halaman.

* Dialog atau modal interaktif.

* Pembaruan data secara langsung.

* Animasi dan transisi yang lebih responsif.

Kebutuhan tersebut mendorong banyak developer menggunakan JavaScript Framework seperti:

* React.

* Vue.

* Svelte.

Namun, tidak semua developer ingin meninggalkan PHP untuk membangun frontend.

Karena itu, ekosistem Laravel menghadirkan Livewire dan Alpine.js.

### 3\. Livewire

![GitHub - michael-rubel/livewire-best-practices: Laravel Livewire Best Practices · GitHub](https://images.openai.com/static-rsc-4/5s6fDvK_We85f7HgzMfJoIWrdKWP4-XpI59kMUmAkq4IzAswmjA9OdDUEjdEzGz1bB8zeqXVCFjkZhFyMsZkhpgB-MJL_uU52O9kCnBqX16DHPZO37l9ZyRve4tnQfXwSPpZZ3YXg0wq2ukJfyc5aFzUbWEfMgWkDAsHjyPfisT3LPjDop_BZ1C4BnhNXAbq?purpose=fullsize)

Laravel Livewire adalah framework untuk membangun frontend dinamis menggunakan Laravel dan PHP.

Livewire memungkinkan developer membuat komponen interaktif tanpa harus menulis banyak JavaScript.

### Konsep Component

Livewire menggunakan komponen yang memiliki:

* Data atau state.

* Method atau fungsi.

* Tampilan HTML.

Contoh komponen Counter:

```php
<?php

use Livewire\Component;

new class extends Component
{
    public $count = 0;

    public function increment()
    {
        $this->count++;
    }
};
?>

<div>
    <button wire:click="increment">+</button>
    <h1>{{ $count }}</h1>
</div>
```

Mari kita uraikan.

1\. State

```php
public $count = 0;
```

Variabel `$count` menyimpan nilai yang digunakan oleh komponen.

2\. Method

```php
public function increment()
{
    $this->count++;
}
```

Method ini bertugas menambah nilai `$count` sebanyak satu.

3\. Event

```html
<button wire:click="increment">+</button>
```

Atribut `wire:click` menghubungkan interaksi pengguna dengan method PHP.

4\. Menampilkan data

```blade
<h1>{{ $count }}</h1>
```

Blade menampilkan nilai `$count` pada halaman.

Ketika tombol ditekan, Livewire memproses perubahan state dan memperbarui bagian tampilan yang diperlukan.

### Alpine.js

Livewire biasanya dipadukan dengan Alpine.js.

Alpine.js digunakan untuk menambahkan interaksi JavaScript sederhana pada frontend.

Contohnya:

* Membuka dan menutup modal.

* Dropdown menu.

* Toggle.

* Animasi sederhana.

Dengan kombinasi Livewire dan Alpine.js, developer dapat membangun aplikasi interaktif tanpa harus menggunakan JavaScript Framework besar.

### Kapan menggunakan Livewire?

Livewire cocok ketika:

* Ingin tetap menggunakan PHP untuk sebagian besar pekerjaan frontend.

* Tidak membutuhkan frontend yang sepenuhnya terpisah.

* Ingin membuat aplikasi interaktif dengan struktur Laravel yang sederhana.

Laravel merekomendasikan pemula untuk memahami Views dan Blade terlebih dahulu sebelum mempelajari Livewire.

### 4\. Menggunakan React, Svelte, atau Vue

Selain menggunakan PHP, Laravel juga mendukung JavaScript Framework.

Ketiga framework tersebut memungkinkan developer membangun frontend yang lebih kompleks dan dinamis.

Namun, ada tantangan ketika menggabungkan Laravel dengan JavaScript Framework secara langsung.

### Permasalahan arsitektur terpisah

Bayangkan kita membangun aplikasi menggunakan:

* Laravel sebagai backend.

* React sebagai frontend.

Tanpa bantuan teknologi tambahan, kita perlu mengelola beberapa hal:

* Client-side routing.

* Data hydration.

* Authentication.

* Komunikasi antara frontend dan backend.

* Deployment kedua aplikasi.

Kita bahkan mungkin perlu mengelola dua repository berbeda.

Arsitektur terpisah

React Frontend

UI, routing, interaksi pengguna

Laravel Backend

API, database, authentication, business logic

Frontend dan backend dikelola sebagai aplikasi terpisah.

Pendekatan ini bisa digunakan, tetapi membutuhkan pengelolaan tambahan.

Laravel menawarkan solusi bernama Inertia.js.

### 5\. Inertia.js

![Projects - Jonathan Reinink](https://images.openai.com/static-rsc-4/58NSOZ2-bMUIe6yeLJKNVRfcaLWL86di8t1ou6pOowLAY_R0h5-wMoDEsCnbrl5JWh02HaqvMJfy3sZLm1gVwizmE3-ug46bnev86iHQ6HYDzdB2bbkdFnVSrKR3Y8p6tMuPSxygprfaM24sFpvPfcvcOloLCBjCq4AuoMz5qwEG0zo-LSKS6-V0BVg2fGJm?purpose=fullsize)

Inertia.js merupakan penghubung antara Laravel sebagai backend dengan React, Vue, atau Svelte sebagai frontend.

Tujuannya adalah menggabungkan kelebihan kedua teknologi tanpa harus membangun frontend dan backend sebagai dua aplikasi terpisah.

Dengan Inertia:

* Laravel tetap menangani routing.

* Laravel tetap menangani controller.

* Laravel tetap menangani authentication.

* React, Vue, atau Svelte menangani tampilan frontend.

* Semua berada dalam satu repository.

Arsitektur Laravel + Inertia

Laravel Backend

Routes · Controllers · Models · Database

Inertia.js

Penghubung backend dan frontend

React / Vue / Svelte

UI · Components · Interactions

Satu aplikasi dan satu repository.

### Contoh implementasi

Misalnya kita ingin menampilkan profil pengguna.

1\. Laravel Controller

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Inertia\Inertia;
use Inertia\Response;

class UserController extends Controller
{
    public function show(string $id): Response
    {
        return Inertia::render('users/show', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

Perhatikan bagian:

```php
return Inertia::render('users/show', [
    'user' => User::findOrFail($id)
]);
```

Artinya:

* Laravel mengambil data pengguna dari database.

* Laravel mengirimkan data tersebut ke halaman `users/show`.

* Inertia menghubungkan data tersebut dengan komponen frontend.

2\. React Component

```jsx
import Layout from '@/layouts/authenticated';
import { Head } from '@inertiajs/react';

export default function Show({ user }) {
    return (
        <Layout>
            <Head title="Welcome" />

            <h1>Welcome</h1>
            <p>
                Hello {user.name}, welcome to Inertia.
            </p>
        </Layout>
    )
}
```

Perhatikan:

```jsx
export default function Show({ user })
```

`user` merupakan data yang dikirim Laravel melalui `Inertia::render()`.

React kemudian menggunakan data tersebut untuk menampilkan halaman.

### Server-Side Rendering (SSR)

Inertia juga mendukung Server-Side Rendering (SSR).

SSR memungkinkan halaman dirender di server terlebih dahulu sebelum dikirimkan ke browser.

Hal ini dapat membantu meningkatkan pengalaman awal pengguna dan mendukung kebutuhan SEO.

### Starter Kits

Laravel menyediakan starter kit untuk mempercepat pembuatan aplikasi.

Starter kit Inertia tersedia untuk:

* React.

* Vue.

* Svelte.

Starter kit tersebut sudah menyediakan fondasi seperti:

* Authentication.

* Inertia.

* Tailwind CSS.

* Vite.

### 6\. Bundling Assets

![Vite の HMR（ホットモジュールリプレース）の仕組みを徹底解説 | 記事 | エンジニアブログ | T-CREATOR](https://images.openai.com/static-rsc-4/y04VshglTEKRDYqlwseo2e67hP1QANyHHyXVh5EQtgmURPshfRX-hXE_c3L_iwK-JGUuPiyiAOeOg3iP9ehxbFpDk4VSl5wP7lGZV0r3W7dND-vpcgj3qFaVLgIxcfxaSnkVraJVm7S2uKCt8yK-oJJJiPtQ8Swd--7mDv-ABRr3qS0Db95_Xv3RqEnsMqVq?purpose=fullsize)

Terlepas dari pendekatan frontend yang dipilih, aplikasi Laravel biasanya membutuhkan proses bundling assets.

Bundling adalah proses menggabungkan dan memproses file frontend agar siap digunakan di production.

Contohnya:

* CSS.

* JavaScript.

* Komponen React, Vue, atau Svelte.

Laravel menggunakan Vite sebagai default asset bundler.

### Apa fungsi Vite?

Vite menyediakan beberapa fitur:

* Memproses dan membangun assets untuk production.

* Mempercepat proses development.

* Menyediakan Hot Module Replacement (HMR).

Hot Module Replacement (HMR) memungkinkan perubahan kode frontend terlihat di browser tanpa harus melakukan reload halaman secara penuh dalam banyak kasus.

File konfigurasi Vite pada Laravel:

```text
vite.config.js
```

File tersebut mengatur bagaimana assets frontend diproses oleh Vite.

### 7\. Perbandingan Pendekatan Frontend Laravel

| Teknologi | Bahasa utama       | Kegunaan                              |
| --------- | ------------------ | ------------------------------------- |
| Blade     | PHP                | Membuat halaman HTML                  |
| Livewire  | PHP                | Membuat UI interaktif                 |
| Alpine.js | JavaScript         | Interaksi frontend sederhana          |
| React     | JavaScript         | UI kompleks dan dinamis               |
| Vue       | JavaScript         | UI kompleks dan dinamis               |
| Svelte    | JavaScript         | UI kompleks dan dinamis               |
| Inertia   | Penghubung         | Integrasi Laravel dengan JS Framework |
| Vite      | JavaScript tooling | Bundling assets                       |

### 8\. Kesimpulan

Laravel memberikan beberapa pilihan untuk membangun frontend.

Blade

PHP

Membuat halaman menggunakan template HTML dan PHP.

Livewire + Alpine.js

PHP-first

Membuat frontend dinamis tanpa bergantung pada JavaScript Framework besar.

Inertia + React / Vue / Svelte

Full-stack

Menggunakan JavaScript Framework untuk frontend dan Laravel untuk backend.

Vite

Build tool

Memproses assets frontend untuk development dan production.

Inti yang perlu dipahami:

Laravel tidak mengharuskan developer menggunakan satu teknologi frontend tertentu. Kamu bisa memilih pendekatan berdasarkan kebutuhan dan kompleksitas aplikasi.

### 9\. MOC (Mind Map)

```text
frontend-development/
├── MOC-frontend-development.md
├── php/
│   ├── php-and-blade.md
│   └── views.md
├── livewire/
│   ├── introduction.md
│   ├── components.md
│   └── alpine-js.md
├── javascript-frameworks/
│   ├── react.md
│   ├── vue.md
│   └── svelte.md
├── inertia/
│   ├── introduction.md
│   ├── architecture.md
│   └── server-side-rendering.md
└── asset-bundling/
    ├── introduction.md
    └── vite.md
```

Materi selanjutnya yang perlu dipelajari:

* Laravel Views.

* Blade Templates.

* Blade Components.

* Layout dan Template Inheritance.

* Form Handling.

Urutan ini mengikuti fondasi Laravel yang disarankan dokumentasi sebelum masuk ke Livewire atau integrasi frontend yang lebih kompleks.
