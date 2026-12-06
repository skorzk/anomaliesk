### Agentic Development

### Introduction

Laravel dirancang untuk mendukung AI-assisted development dan agentic development.

Perkembangan AI Coding Agent seperti Claude Code, OpenCode, Cursor, dan GitHub Copilot telah mengubah cara developer menulis kode.

AI Coding Agent dapat membantu:

* Menghasilkan fitur aplikasi.

* Melakukan debugging.

* Melakukan refactoring.

* Memahami struktur proyek.

* Mengotomatisasi berbagai tugas pengembangan.

Namun, efektivitas AI sangat bergantung pada seberapa baik AI memahami struktur dan teknologi yang digunakan dalam proyek.

Laravel menyediakan ekosistem khusus agar AI dapat memahami aplikasi secara lebih mendalam.

### Why Laravel for AI Development?

Laravel memiliki konvensi dan struktur proyek yang konsisten. Hal ini membuatnya cocok digunakan bersama AI Coding Agent.

Contohnya:

* Ketika diminta membuat Controller, AI mengetahui lokasi direktori yang tepat.

* Ketika diminta membuat Migration, AI memahami pola penamaan dan lokasi file.

* Ketika mengelola Eloquent Relationships, AI dapat mengikuti pola yang sudah ditentukan Laravel.

* Ketika membuat Form Request dan Middleware, AI dapat menggunakan konvensi framework.

Selain struktur proyek, Laravel juga menyediakan sintaks yang ekspresif dan dokumentasi lengkap.

Konsistensi tersebut membantu AI menghasilkan kode yang sesuai dengan standar pengembangan Laravel, bukan sekadar kode PHP generik.

### Laravel Boost

Laravel Boost merupakan alat yang menghubungkan AI Coding Agent dengan aplikasi Laravel.

Boost menggunakan MCP (Model Context Protocol) untuk memberikan akses kepada AI terhadap informasi dan berbagai fitur dalam aplikasi.

Dengan Boost, AI tidak hanya bertindak sebagai asisten pemrograman umum, tetapi juga dapat memahami kondisi proyek Laravel yang sedang dikerjakan.

Boost memiliki tiga kemampuan utama:

* MCP Tools: Menyediakan alat untuk memeriksa dan berinteraksi dengan aplikasi.

* AI Guidelines: Memberikan panduan penulisan kode berdasarkan konvensi Laravel.

* Documentation API: Menyediakan akses ke lebih dari 17.000 dokumentasi khusus ekosistem Laravel.

### 1\. Installation

Laravel Boost mendukung aplikasi Laravel versi 10, 11, 12, dan 13 dengan PHP 8.1 atau lebih baru.

Instal Boost sebagai development dependency menggunakan Composer:

```bash
composer require laravel/boost --dev
```

Setelah instalasi selesai, jalankan:

```bash
php artisan boost:install
```

Installer akan mendeteksi IDE dan AI Coding Agent yang tersedia.

Developer dapat memilih integrasi yang ingin digunakan.

Boost kemudian menghasilkan file konfigurasi yang diperlukan, seperti:

```text
.mcp.json
CLAUDE.md
boost.json
```

File tersebut dapat dimasukkan ke `.gitignore` jika setiap developer ingin mengatur lingkungan AI mereka sendiri.

### 2\. Available Tools

Laravel Boost menyediakan lebih dari 15 MCP Tools yang memungkinkan AI memahami dan berinteraksi dengan aplikasi Laravel.

| Tools                     | Fungsi                                                                            |
| ------------------------- | --------------------------------------------------------------------------------- |
| Application Introspection | Memeriksa versi PHP, Laravel, package, konfigurasi, dan environment variables     |
| Database Tools            | Memeriksa skema database, menjalankan query read-only, dan memahami struktur data |
| Route Inspection          | Melihat daftar route, middleware, controller, dan parameter                       |
| Artisan Commands          | Menemukan perintah Artisan beserta argumennya                                     |
| Log Analysis              | Membaca dan menganalisis log aplikasi                                             |
| Browser Logs              | Mengakses console logs dan error browser                                          |
| Tinker Integration        | Menjalankan kode PHP dalam konteks aplikasi melalui Laravel Tinker                |
| Documentation Search      | Mencari dokumentasi sesuai versi package yang digunakan                           |

Tools tersebut memungkinkan AI memperoleh informasi langsung dari proyek sehingga proses analisis dan debugging menjadi lebih akurat.

### 3\. AI Guidelines

Boost menyediakan kumpulan panduan khusus untuk membantu AI menghasilkan kode yang mengikuti standar ekosistem Laravel.

Panduan tersebut mengajarkan AI untuk:

* Mengikuti konvensi Laravel.

* Menggunakan pola penulisan kode yang sesuai.

* Menghindari penggunaan fitur yang sudah tidak direkomendasikan.

* Menyesuaikan kode dengan versi package yang digunakan.

AI Guidelines tersedia untuk Laravel dan lebih dari 16 package dalam ekosistemnya.

Beberapa di antaranya:

| Package      | Versi yang Didukung |
| ------------ | ------------------- |
| Livewire     | 2.x, 3.x, 4.x       |
| Inertia.js   | React, Svelte, Vue  |
| Tailwind CSS | 3.x, 4.x            |
| Filament     | 3.x, 4.x            |
| PHPUnit      | Testing             |
| Pest PHP     | Testing             |
| Laravel Pint | Code formatting     |

Ketika menjalankan:

```bash
php artisan boost:install
```

Boost akan mendeteksi package yang digunakan aplikasi dan mengumpulkan panduan yang relevan ke dalam file konteks AI proyek.

### 4\. Agent Skills

Agent Skills merupakan modul pengetahuan yang dapat diaktifkan AI ketika dibutuhkan untuk mengerjakan bidang tertentu.

Perbedaan utama antara AI Guidelines dan Agent Skills:

| AI Guidelines                   | Agent Skills                       |
| ------------------------------- | ---------------------------------- |
| Dimuat sebagai konteks awal     | Diaktifkan sesuai kebutuhan        |
| Berisi aturan dan konvensi umum | Berisi panduan khusus suatu bidang |
| Selalu menjadi acuan AI         | Digunakan ketika relevan           |

Contohnya, ketika AI mengerjakan bagian frontend menggunakan Livewire, AI dapat mengaktifkan skill khusus Livewire.

Pendekatan ini mengurangi context bloat, yaitu penumpukan informasi yang tidak relevan dalam konteks AI.

Agent Skills tersedia untuk berbagai package Laravel seperti:

* Livewire.

* Inertia.

* Tailwind CSS.

* Pest.

* Dan lainnya.

Ketika memilih fitur Skills dalam `boost:install`, Boost akan memasang skill berdasarkan package yang terdeteksi dalam `composer.json`.

### 5\. Documentation Search

Laravel Boost menyediakan Documentation API yang berisi lebih dari 17.000 dokumentasi ekosistem Laravel.

Dokumentasi tersebut telah diindeks dan di-vectorize sehingga AI dapat melakukan pencarian berdasarkan konteks.

Keunggulan utamanya adalah hasil pencarian dapat disesuaikan dengan versi package yang digunakan dalam proyek.

Contohnya:

Jika proyek menggunakan Laravel 13, AI dapat mencari dokumentasi yang sesuai dengan Laravel 13 daripada memberikan contoh kode dari versi framework yang lebih lama.

Hal ini membantu mengurangi risiko penggunaan:

* Method yang sudah deprecated.

* Sintaks lama.

* Fitur yang tidak tersedia pada versi package tertentu.

### 6\. Agents Integration

Laravel Boost mendukung berbagai IDE dan AI Coding Agent yang menggunakan Model Context Protocol.

Beberapa integrasi yang tersedia:

* Cursor.

* Claude Code.

* Codex.

* Gemini CLI.

* GitHub Copilot.

* Junie.

Setiap agent memiliki panduan konfigurasi tersendiri dalam dokumentasi Laravel Boost.

### Memahami Hubungan Laravel Boost dan AI Coding Agent

Berikut gambaran sederhana bagaimana komponen-komponen tersebut saling berhubungan.

AI Coding Agent

Cursor · Codex · Claude Code · GitHub Copilot

Model Context Protocol (MCP)

Laravel Boost

MCP Tools

Guidelines

Documentation

Laravel Application

Code · Database · Routes · Configuration · Logs

Secara sederhana:

* Developer memberikan instruksi kepada AI Coding Agent.

* AI menggunakan Laravel Boost untuk memperoleh informasi proyek.

* Boost menyediakan informasi melalui MCP Tools dan dokumentasi.

* AI menggunakan informasi tersebut untuk memahami struktur aplikasi.

* AI membantu menghasilkan atau memperbaiki kode sesuai konvensi Laravel.

### Ringkasan

| Konsep              | Penjelasan                                                             |
| ------------------- | ---------------------------------------------------------------------- |
| Agentic Development | Pengembangan aplikasi dengan bantuan AI Agent                          |
| AI Coding Agent     | AI yang dapat membantu menulis dan mengelola kode                      |
| MCP                 | Protokol komunikasi antara AI dan tools eksternal                      |
| Laravel Boost       | Penghubung AI Coding Agent dengan aplikasi Laravel                     |
| MCP Tools           | Alat untuk memeriksa dan berinteraksi dengan aplikasi                  |
| AI Guidelines       | Panduan agar AI mengikuti konvensi Laravel                             |
| Agent Skills        | Modul pengetahuan yang diaktifkan sesuai kebutuhan                     |
| Documentation API   | Dokumentasi Laravel yang dapat dicari AI berdasarkan konteks dan versi |

### Referensi

* [Laravel Documentation: Agentic Development](https://laravel.com/docs/13.x/ai?utm_source=chatgpt.com)

* [Laravel Boost Repository](https://github.com/laravel/boost?utm_source=chatgpt.com)

* [Model Context Protocol](https://modelcontextprotocol.io/?utm_source=chatgpt.com)
