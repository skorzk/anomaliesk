### Mermaid: Diagramming and Visualization Tool

### 1\. Pengenalan Mermaid

Mermaid adalah tool berbasis JavaScript yang digunakan untuk membuat diagram dan visualisasi menggunakan teks dan kode.

Mermaid menggunakan sintaks yang terinspirasi dari Markdown (Markdown-inspired syntax).

Artinya, kita tidak perlu menggambar diagram secara manual. Cukup menuliskan struktur diagram dalam bentuk teks, kemudian Mermaid akan mengubahnya menjadi visualisasi.

Contoh:

```mermaid
flowchart TD
    A[Mulai] --> B[Belajar Python]
    B --> C[Membuat Project]
    C --> D[Selesai]
```

Kode tersebut akan menghasilkan diagram alur secara otomatis.

### 2\. Mengapa Menggunakan Mermaid?

Salah satu tujuan utama Mermaid adalah membantu dokumentasi tetap selaras dengan perkembangan proyek.

Dalam pengembangan software, dokumentasi sering mengalami masalah yang disebut Doc-Rot.

Doc-Rot adalah kondisi ketika dokumentasi menjadi usang karena tidak diperbarui mengikuti perubahan proyek.

Mermaid membantu mengatasi masalah tersebut karena diagram disimpan dalam bentuk teks yang mudah diedit dan diperbarui.

### Keuntungan Mermaid

* Diagram dibuat menggunakan teks dan kode.

* Mudah diperbarui tanpa menggambar ulang.

* Dapat disimpan bersama dokumentasi proyek.

* Mendukung banyak jenis diagram.

* Dapat diintegrasikan ke dalam workflow pengembangan software.

* Memungkinkan diagram dibuat oleh orang yang tidak memiliki kemampuan desain grafis.

### 3\. Jenis-Jenis Diagram Mermaid

Mermaid mendukung berbagai jenis diagram untuk kebutuhan dokumentasi dan visualisasi.

### 3.1 Flowchart

Diagram alur

Digunakan untuk menggambarkan urutan proses, alur kerja, dan pengambilan keputusan.

```mermaid
flowchart TD
    A[Mulai] --> B[Input Data]
    B --> C{Data Valid?}
    C -->|Ya| D[Proses Data]
    C -->|Tidak| E[Tampilkan Error]
    D --> F[Selesai]
    E --> F
```

Contoh penggunaan:

* Algoritma program.

* Alur aplikasi.

* Proses bisnis.

* Logika pengambilan keputusan.

### 3.2 Sequence Diagram

Diagram interaksi

Digunakan untuk menggambarkan komunikasi antarobjek atau komponen berdasarkan urutan waktu.

```mermaid
sequenceDiagram
    actor User
    participant App
    participant Database

    User->>App: Login
    App->>Database: Validasi akun
    Database-->>App: Hasil validasi
    App-->>User: Login berhasil
```

Contoh penggunaan:

* Proses login.

* Komunikasi API.

* Interaksi frontend dan backend.

### 3.3 Class Diagram

Diagram struktur kelas

Digunakan untuk menggambarkan struktur class, atribut, method, dan hubungan antarclass.

```mermaid
classDiagram
    class User {
        +String name
        +String email
        +login()
        +logout()
    }

    class Admin {
        +manageUsers()
    }

    User <|-- Admin
```

Contoh penggunaan:

* Object-Oriented Programming (OOP).

* Perancangan struktur aplikasi.

* Hubungan inheritance dan association.

### 3.4 Entity Relationship Diagram (ERD)

Diagram hubungan entitas

Digunakan untuk menggambarkan hubungan antarentitas dalam database.

```mermaid
erDiagram
    USER ||--o{ POST : creates
    POST ||--o{ COMMENT : has

    USER {
        int id
        string name
        string email
    }

    POST {
        int id
        string title
        int user_id
    }

    COMMENT {
        int id
        string content
        int post_id
    }
```

Contoh penggunaan:

* Perancangan database.

* Hubungan tabel.

* Analisis struktur data.

### 3.5 State Diagram

Digunakan untuk menggambarkan perubahan keadaan suatu objek berdasarkan peristiwa tertentu.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Processing
    Processing --> Completed
    Processing --> Failed
    Completed --> [*]
    Failed --> [*]
```

Contoh penggunaan:

* Status pesanan.

* Status autentikasi.

* Siklus hidup objek.

### 3.6 Gantt Chart

Digunakan untuk menggambarkan jadwal dan durasi suatu proyek.

```mermaid
gantt
    title Project Development
    dateFormat YYYY-MM-DD

    section Planning
    Research :done, a1, 2026-12-01, 2d
    Design :a2, after a1, 3d

    section Development
    Coding :b1, after a2, 5d
    Testing :b2, after b1, 3d
```

Contoh penggunaan:

* Timeline proyek.

* Jadwal belajar.

* Perencanaan pengembangan aplikasi.

### 3.7 Mindmap

Digunakan untuk memvisualisasikan hubungan antara ide utama dan subtopik.

```mermaid
mindmap
    root((Python))
        Fundamentals
            Variables
            Data Types
            Operators
        Intermediate
            Functions
            Modules
            OOP
        Advanced
            Async
            Decorators
            Generators
```

Contoh penggunaan:

* Peta konsep pembelajaran.

* Brainstorming.

* Struktur materi.

### 3.8 GitGraph

Digunakan untuk menggambarkan riwayat branch dan commit dalam Git.

```mermaid
gitGraph
    commit
    commit
    branch develop
    checkout develop
    commit
    commit
    checkout main
    commit
    merge develop
```

Contoh penggunaan:

* Memahami branching.

* Dokumentasi Git workflow.

* Alur pengembangan fitur.

### 4\. Diagram Mermaid Lainnya

Selain diagram di atas, Mermaid juga mendukung:

| Diagram             | Kegunaan                                    |
| ------------------- | ------------------------------------------- |
| Pie Chart           | Visualisasi proporsi data                   |
| User Journey        | Menggambarkan perjalanan pengguna           |
| Quadrant Chart      | Mengelompokkan data berdasarkan dua sumbu   |
| XY Chart            | Visualisasi data pada sumbu X dan Y         |
| Requirement Diagram | Menggambarkan kebutuhan sistem              |
| Use Case Diagram    | Menggambarkan interaksi aktor dengan sistem |
| Timeline            | Menampilkan urutan peristiwa                |
| Sankey              | Menggambarkan aliran kuantitas              |
| Kanban              | Mengelola pekerjaan berdasarkan status      |
| Architecture        | Menggambarkan arsitektur sistem             |
| Block Diagram       | Menggambarkan hubungan antarkomponen        |
| Treemap             | Visualisasi hierarki data                   |

Mermaid terus berkembang dan beberapa jenis diagram masih berstatus beta atau eksperimental.

### 5\. Instalasi Mermaid

Mermaid dapat digunakan melalui beberapa cara.

### 5.1 Menggunakan Mermaid Live Editor

Cara paling sederhana adalah menggunakan editor online.

[Mermaid Live Editor](https://mermaid.live/?utm_source=chatgpt.com)

Kita dapat menulis kode Mermaid dan melihat hasil visualisasinya secara langsung.

### 5.2 Menggunakan CDN

Mermaid dapat digunakan dalam HTML tanpa instalasi package lokal.

```html
<script type="module">
  import mermaid from 'https://cdn.jsdelivr.net/npm/mermaid@12/dist/mermaid.esm.min.mjs';

  mermaid.initialize({
    startOnLoad: true
  });
</script>
```

### 5.3 Menggunakan NPM

Untuk proyek JavaScript, Mermaid dapat diinstal melalui package manager.

```bash
npm install mermaid
```

Alternatif lainnya:

```bash
yarn add mermaid
```

```bash
pnpm add mermaid
```

Persyaratan Node.js untuk proses deployment yang dijelaskan dokumentasi adalah versi 22.12.0 atau lebih baru.

### 6\. Menggunakan Mermaid dalam Markdown

Salah satu kelebihan Mermaid adalah integrasinya dengan Markdown.

Untuk membuat diagram, gunakan code fence dengan identifier `mermaid`.

Contoh:

````markdown
```mermaid
flowchart TD
    A[Start] --> B[Process]
    B --> C[End]
```
````

Aplikasi yang mendukung Mermaid akan merender kode tersebut menjadi diagram.

Tidak semua Markdown processor mendukung Mermaid secara bawaan.

### 7\. Mermaid dalam Obsidian dan GitHub

Mermaid dapat digunakan untuk membuat dokumentasi yang lebih informatif.

### Obsidian

Obsidian mendukung rendering Mermaid secara langsung.

Contoh penerapan:

* MOC menggunakan mindmap.

* Flowchart materi pemrograman.

* Diagram hubungan antar-konsep.

* Sequence diagram untuk memahami API.

### GitHub

GitHub juga mendukung diagram Mermaid dalam file Markdown tertentu.

Contohnya:

* README.md

* Dokumentasi proyek.

* Pull request.

* Issue.

Dengan demikian, diagram dapat ikut tersimpan dalam repository tanpa perlu mengelola file gambar secara terpisah.

### 8\. Security dan Safe Diagrams

Dokumentasi Mermaid juga membahas aspek keamanan.

Diagram dapat berasal dari input pengguna. Jika konten tersebut diproses dan ditampilkan kembali pada website, terdapat risiko penyalahgunaan kode berbahaya.

Mermaid menyediakan mekanisme keamanan melalui sandboxed iframe untuk membatasi eksekusi JavaScript dari konten diagram.

Konsekuensinya, beberapa fitur interaktif mungkin tidak tersedia ketika mode keamanan tersebut digunakan.

Catatan: Jika Mermaid digunakan untuk menerima diagram dari pengguna eksternal, konfigurasi keamanan harus diperhatikan.

### 9\. Kesimpulan

Mermaid adalah tool visualisasi berbasis teks yang membantu membuat dan memelihara diagram dalam dokumentasi.

Konsep penting:

* Mermaid menggunakan sintaks berbasis teks.

* Diagram dirender secara otomatis menjadi visualisasi.

* Mendukung berbagai jenis diagram.

* Dapat diintegrasikan dengan Markdown.

* Mendukung Obsidian dan GitHub.

* Membantu mengurangi masalah dokumentasi usang (Doc-Rot).

Inti pembahasan: Mermaid memungkinkan diagram diperlakukan seperti kode. Diagram dapat disimpan, diperbarui, dan dikelola menggunakan workflow dokumentasi yang sama dengan file Markdown.

### 10\. Referensi

* [Mermaid Official Documentation](https://mermaid.js.org/?utm_source=chatgpt.com)

* [Mermaid Introduction](https://mermaid.js.org/intro/?utm_source=chatgpt.com)

* [Flowchart Syntax](https://mermaid.js.org/syntax/flowchart.html?utm_source=chatgpt.com)

* [Mermaid Live Editor](https://mermaid.live/?utm_source=chatgpt.com)

* [Mermaid GitHub Repository](https://github.com/mermaid-js/mermaid?utm_source=chatgpt.com)

### 11\. Struktur Materi Dokumentasi

```text
documentation/
└── markdown/
    ├── README.md
    ├── getting-started.md
    └── mermaid/
        ├── README.md
        ├── introduction.md
        ├── flowchart.md
        ├── sequence-diagram.md
        ├── class-diagram.md
        └── er-diagram.md
```

Sebaiknya pisahkan materi pengenalan Mermaid dari dokumentasi setiap jenis diagram. Dengan begitu, ketika nanti mempelajari sintaks diagram secara mendalam, catatan tidak berubah menjadi satu dokumen raksasa yang sulit dipelihara. 📚
