### Markdown Guide: Getting Started

### 1\. Apa itu Markdown?

Markdown adalah bahasa markup ringan (lightweight markup language) yang digunakan untuk memberikan format pada dokumen teks biasa (plaintext).

Markdown dibuat oleh John Gruber pada tahun 2004 dengan tujuan membuat teks mudah ditulis dan dibaca tanpa harus menggunakan editor dokumen yang kompleks.

Markdown menggunakan karakter sederhana untuk memberikan format pada teks.

Contoh:

```markdown
# Heading 1

## Heading 2

**Teks tebal**

*Teks miring*

- Item pertama
- Item kedua
```

Hasil render:

### Heading 1

### Heading 2

Teks tebal

Teks miring

* Item pertama

* Item kedua

Berbeda dengan Microsoft Word yang menggunakan tombol untuk memformat teks, Markdown menggunakan sintaks khusus yang ditulis langsung dalam dokumen.

### 2\. Mengapa Menggunakan Markdown?

Ada beberapa alasan mengapa Markdown banyak digunakan.

### 2.1 Universal

Markdown dapat digunakan untuk berbagai kebutuhan:

* Website

* Dokumentasi teknis

* Catatan belajar

* Buku

* Presentasi

* Email

* README proyek

### 2.2 Portable

File Markdown dapat dibuka menggunakan hampir semua aplikasi editor teks.

Contohnya:

* Obsidian

* Visual Studio Code

* Notepad

* Typora

Jika suatu saat berpindah aplikasi, file Markdown tetap dapat digunakan tanpa harus melakukan konversi format.

### 2.3 Platform Independent

Markdown dapat dibuat dan dibaca di berbagai sistem operasi:

* Linux

* Windows

* macOS

* Android

* iOS

### 2.4 Future Proof

Markdown disimpan dalam format teks biasa.

Artinya, meskipun aplikasi yang digunakan sudah tidak tersedia, isi dokumen tetap dapat dibaca menggunakan text editor biasa.

### 2.5 Didukung Banyak Platform

Markdown telah digunakan secara luas oleh berbagai platform, seperti:

* GitHub

* Reddit

* Obsidian

* GitLab

* Discord

### 3\. Cara Kerja Markdown

Markdown sebenarnya bukan format dokumen visual seperti DOCX.

File Markdown menyimpan teks beserta sintaks formatting. Untuk menampilkan hasilnya dalam bentuk visual, diperlukan Markdown processor.

### 3.1 Proses Konversi

Alur kerja Markdown secara umum:

```mermaid
flowchart TD
    A[Menulis File Markdown .md] --> B[Markdown Processor]
    B --> C[Konversi ke HTML]
    C --> D[Browser]
    D --> E[Dokumen Ditampilkan]
```

Contohnya:

Input Markdown:

```markdown
# Belajar Python

Python adalah bahasa pemrograman **high-level**.
```

Hasil HTML:

```html
<h1>Belajar Python</h1>

<p>Python adalah bahasa pemrograman <strong>high-level</strong>.</p>
```

Browser kemudian menampilkan HTML tersebut sebagai dokumen yang sudah diformat.

### 3.2 Empat Tahapan Markdown

* Membuat file Markdown menggunakan text editor.

* Membuka file menggunakan aplikasi Markdown.

* Mengonversi Markdown menjadi HTML.

* Menampilkan HTML melalui browser atau mengonversinya ke format lain seperti PDF.

Tidak semua aplikasi mengharuskan pengguna melakukan tahapan tersebut secara manual. Banyak aplikasi menyediakan preview secara langsung.

### 4\. Kegunaan Markdown

Markdown dapat digunakan untuk berbagai kebutuhan.

### 4.1 Websites

Markdown dapat menjadi sumber konten untuk membuat website.

Beberapa tools yang disebutkan dalam dokumentasi:

| Tools      | Fungsi                               |
| ---------- | ------------------------------------ |
| Jekyll     | Static site generator                |
| MkDocs     | Generator website dokumentasi        |
| Docusaurus | Generator website dokumentasi        |
| VuePress   | Generator dokumentasi berbasis Vue   |
| Ghost      | Platform blogging dan CMS            |
| Blot       | Publikasi website dari file Markdown |

### 4.2 Documents

Markdown dapat digunakan untuk membuat dokumen sederhana seperti:

* Tugas kuliah

* Surat

* Laporan

* Dokumentasi

* Artikel

Dokumen Markdown juga dapat diekspor menjadi PDF atau HTML.

Beberapa aplikasi:

| Platform    | Aplikasi                      |
| ----------- | ----------------------------- |
| macOS       | MacDown, iA Writer, Marked 2  |
| Windows     | ghostwriter, Markdown Monster |
| Linux       | ReText, ghostwriter           |
| Android/iOS | iA Writer                     |
| Web         | JotBird, Dillinger, StackEdit |

### 4.3 Notes

Markdown sangat cocok untuk membuat catatan karena sintaksnya sederhana dan mudah dipindahkan.

Beberapa aplikasi yang mendukung Markdown:

* Obsidian

* Joplin

* Simplenote

* Notable

* Bear

### 4.4 Books

Markdown dapat digunakan untuk menulis dan menerbitkan buku.

Salah satu platform yang disebutkan adalah Leanpub.

Markdown dapat dikonversi menjadi:

* PDF

* EPUB

* MOBI

### 4.5 Presentations

Markdown juga dapat digunakan untuk membuat presentasi.

Beberapa tools:

* Marp

* Remark

* Cleaver

* Deckset

* Hyperdeck

### 4.6 Email

Markdown dapat digunakan untuk menulis email dengan format yang lebih terstruktur.

Salah satu tools yang disebutkan adalah Markdown Here, sebuah browser extension yang mengonversi Markdown menjadi HTML.

### 4.7 Collaboration

Beberapa aplikasi komunikasi dan kolaborasi mendukung sintaks Markdown.

Contohnya:

* Slack

* Discord

* Wiki.js

* Mattermost

### 4.8 Documentation

Markdown sangat cocok untuk dokumentasi teknis karena mudah dibaca, dikelola, dan disimpan menggunakan version control.

Beberapa tools dokumentasi:

| Tools         | Fungsi                                               |
| ------------- | ---------------------------------------------------- |
| Read the Docs | Membuat website dokumentasi                          |
| MkDocs        | Membuat dokumentasi berbasis Markdown                |
| Docusaurus    | Dokumentasi dengan dukungan pencarian dan versioning |
| VuePress      | Dokumentasi berbasis Vue                             |
| Jekyll        | Static site generator                                |

### 5\. Markdown Flavors

Salah satu hal penting dalam Markdown adalah adanya berbagai variasi implementasi yang disebut Markdown Flavors.

Meskipun menggunakan nama Markdown, setiap aplikasi belum tentu mendukung seluruh sintaks yang sama.

Contohnya:

* CommonMark

* GitHub Flavored Markdown (GFM)

* Obsidian Flavored Markdown

* Pandoc Markdown

Konsep ini mirip dengan dialek dalam bahasa manusia.

Semua menggunakan bahasa dasar yang sama, tetapi memiliki beberapa perbedaan dalam aturan dan penggunaannya.

### Mengapa Markdown Flavors Penting?

Misalnya, sebuah dokumen menggunakan fitur khusus Obsidian:

```markdown
[[Python Basics]]
```

Sintaks tersebut merupakan internal link Obsidian.

Jika dibuka menggunakan Markdown processor biasa, sintaks tersebut belum tentu dikenali sebagai hyperlink.

Karena itu, penting untuk memahami dukungan Markdown dari aplikasi yang digunakan.

### 6\. Additional Resources

Beberapa sumber untuk mempelajari Markdown lebih lanjut:

* [John Gruber's Markdown Documentation](https://daringfireball.net/projects/markdown/?utm_source=chatgpt.com)

* [Markdown Tutorial](https://www.markdowntutorial.com/?utm_source=chatgpt.com)

* [Awesome Markdown](https://github.com/mundimark/awesome-markdown?utm_source=chatgpt.com)

* [The Markdown Guide](https://www.markdownguide.org/?utm_source=chatgpt.com)

### 7\. Kesimpulan

Markdown adalah bahasa markup ringan yang memungkinkan pengguna membuat dokumen terstruktur menggunakan teks biasa.

Karakteristik utamanya:

* Mudah dipelajari.

* Portable dan platform independent.

* Dapat digunakan untuk berbagai kebutuhan.

* Mendukung version control seperti Git.

* Dapat dikonversi menjadi HTML, PDF, dan format lainnya.

* Memiliki berbagai variasi implementasi atau flavors.

Inti pembahasan: Markdown memisahkan isi dokumen dari cara dokumen tersebut ditampilkan. Dengan begitu, konten dapat digunakan di berbagai aplikasi tanpa terikat pada satu format proprietary.

### 8\. Penerapan dalam Workflow Dokumentasi

Untuk workflow dokumentasi menggunakan Obsidian dan GitHub, Markdown dapat menjadi format utama penyimpanan materi.

```text
knowledge-base/
│
├── README.md
│
├── python/
│   ├── README.md
│   ├── introduction.md
│   ├── pip.md
│   └── uv.md
│
├── flask/
│   ├── README.md
│   └── installation.md
│
└── markdown/
    ├── README.md
    └── getting-started.md
```

Alur penggunaannya:

```mermaid
flowchart LR
    A[Menulis Markdown] --> B[Obsidian]
    B --> C[Git Repository]
    C --> D[GitHub]
    D --> E[Dokumentasi Online]
```

Dengan pendekatan ini, satu file `.md` dapat berfungsi sebagai catatan belajar, dokumentasi teknis, sekaligus sumber untuk membangun website dokumentasi.

Catatan: Markdown adalah format penulisan, sedangkan Obsidian adalah aplikasi untuk mengelola dan membaca catatan Markdown. Keduanya bukan hal yang sama.
