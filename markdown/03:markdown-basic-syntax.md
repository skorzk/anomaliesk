### Markdown Basic Syntax

Panduan ini membahas sintaks dasar Markdown berdasarkan dokumentasi resmi Markdown Guide.

Markdown adalah bahasa markup ringan yang digunakan untuk memformat teks menggunakan karakter sederhana. Markdown banyak digunakan untuk dokumentasi, README GitHub, catatan Obsidian, dan file `.md`.

### 1\. Overview

Hampir semua aplikasi Markdown mendukung sintaks dasar. Namun, terdapat beberapa perbedaan dalam cara aplikasi memproses sintaks tertentu.

### 2\. Headings

Heading digunakan untuk membuat judul dan subjudul. Gunakan karakter `#` diikuti spasi dan teks judul.

```markdown
# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6
```

Terdapat enam tingkat heading:

| Sintaks | Tingkat |
| ------- | ------- |
| #       | H1      |
| ##      | H2      |
| ###     | H3      |
| ####    | H4      |
| #####   | H5      |
| ######  | H6      |

### 2.1 Alternate Syntax

Heading juga dapat dibuat menggunakan tanda `=` dan `-` pada baris berikutnya.

```markdown
Heading level 1
===============

Heading level 2
---------------
```

### 2.2 Best Practices

* Berikan spasi setelah karakter `#`.

* Gunakan baris kosong sebelum dan sesudah heading.

* Susun heading secara hierarkis agar struktur dokumen mudah dibaca.

### 3\. Paragraphs

Paragraf dibuat dengan memisahkan teks menggunakan satu baris kosong.

```markdown
Saya sedang belajar Markdown.

Markdown digunakan untuk membuat dokumentasi.
```

Jangan menggunakan indentasi spasi atau tab di awal paragraf biasa karena dapat mengubah format tampilannya.

### 4\. Line Breaks

Untuk membuat baris baru dalam satu paragraf, Markdown Guide menjelaskan penggunaan dua atau lebih spasi di akhir baris.

```markdown
Baris pertama.
Baris kedua.
```

Cara lain adalah menggunakan tag HTML `<br>` jika aplikasi mendukung HTML.

```markdown
Baris pertama.<br>
Baris kedua.
```

Catatan: Dukungan line break dapat berbeda antar aplikasi Markdown.

### 5\. Emphasis

Emphasis digunakan untuk memberikan penekanan pada teks.

### 5.1 Bold

Gunakan dua tanda bintang atau dua underscore.

```markdown
**Teks tebal**

__Teks tebal__
```

### 5.2 Italic

Gunakan satu tanda bintang atau satu underscore.

```markdown
*Teks miring*

_Teks miring_
```

### 5.3 Bold dan Italic

Gunakan tiga tanda bintang atau tiga underscore.

```markdown
***Teks tebal dan miring***
```

Best Practices: Gunakan tanda bintang (`*`) untuk kompatibilitas yang lebih baik, terutama ketika memberikan penekanan pada bagian tengah sebuah kata.

### 6\. Blockquotes

Blockquote digunakan untuk menampilkan kutipan. Tambahkan karakter `>` di awal paragraf.

```markdown
> Ini adalah sebuah kutipan.
```

### 6.1 Multiple Paragraphs

Untuk membuat kutipan dengan beberapa paragraf, tambahkan `>` pada baris kosong di antara paragraf.

```markdown
> Paragraf pertama.
>
> Paragraf kedua.
```

### 6.2 Nested Blockquotes

Blockquote dapat dibuat bertingkat menggunakan `>>`.

```markdown
> Kutipan utama.
>
>> Kutipan di dalam kutipan.
```

### 6.3 Blockquotes dengan Elemen Lain

Blockquote dapat berisi heading, daftar, teks tebal, dan elemen Markdown lainnya.

```markdown
> ### Catatan Penting
>
> - Poin pertama
> - Poin kedua
>
> Ini adalah **teks penting**.
```

### 7\. Lists

Markdown mendukung dua jenis daftar utama: Ordered Lists dan Unordered Lists.

### 7.1 Ordered Lists

Digunakan untuk membuat daftar berurutan menggunakan angka dan titik.

```markdown
1. Item pertama
2. Item kedua
3. Item ketiga
```

Angka yang ditulis sebenarnya tidak harus berurutan, tetapi hasil tampilannya akan tetap diurutkan otomatis.

```markdown
1. Item pertama
8. Item kedua
3. Item ketiga
```

### 7.2 Unordered Lists

Digunakan untuk membuat daftar tanpa nomor. Gunakan tanda `-`, `*`, atau `+`.

```markdown
- Item pertama
- Item kedua
- Item ketiga
```

Contoh menggunakan tanda lainnya:

```markdown
* Item pertama
* Item kedua
```

```markdown
+ Item pertama
+ Item kedua
```

Jangan mencampur tanda daftar dalam satu kelompok daftar jika ingin menjaga kompatibilitas.

### 7.3 Nested Lists

Daftar dapat dibuat bertingkat dengan memberikan indentasi pada item di dalamnya.

```markdown
- Item utama
    - Subitem pertama
    - Subitem kedua
- Item utama lainnya
```

### 7.4 Menambahkan Elemen dalam Lists

Daftar dapat berisi paragraf, blockquote, blok kode, gambar, dan daftar lainnya.

Untuk mempertahankan struktur daftar, berikan indentasi yang sesuai. Dokumentasi merekomendasikan empat spasi atau satu tab untuk elemen tambahan.

Contoh:

```markdown
- Item pertama
- Item kedua

    Paragraf tambahan untuk item kedua.

- Item ketiga
```

### 7.5 Menggunakan Angka di Awal Unordered List

Jika teks item dimulai dengan angka yang diikuti titik, gunakan backslash untuk menghindari interpretasi sebagai ordered list.

```markdown
- 1968\. Tahun yang luar biasa!
- 1969 adalah tahun berikutnya.
```

### 8\. Code

Code digunakan untuk menampilkan kata atau frasa sebagai kode di dalam teks.

Gunakan satu backtick (\`) sebelum dan sesudah teks.

```markdown
Gunakan perintah `nano` untuk mengedit file.
```

### 8.1 Escaping Backticks

Jika teks kode mengandung backtick, gunakan dua backtick sebagai pembungkus.

```markdown
``Use `code` in your Markdown file.``
```

### 8.2 Code Blocks

Code block digunakan untuk menampilkan beberapa baris kode.

Salah satu cara adalah menggunakan indentasi minimal empat spasi atau satu tab.

```markdown
    <html>
      <head>
      </head>
    </html>
```

Cara lainnya adalah menggunakan fenced code block dengan tiga backtick.

````markdown
```html
<html>
  <head>
  </head>
</html>
```
````

### 9\. Horizontal Rules

Horizontal rule digunakan untuk membuat garis pemisah antarbagian dokumen.

Gunakan minimal tiga karakter yang sama dalam satu baris.

```markdown
***

---

___
```

Ketiganya menghasilkan garis horizontal.

Best Practices: Berikan baris kosong sebelum dan sesudah garis pemisah agar tidak salah diproses sebagai elemen Markdown lainnya.

### 10\. Links

Link digunakan untuk menyisipkan tautan menuju halaman atau sumber lain.

Sintaks:

```markdown
[Teks Link](https://example.com)
```

Contoh:

```markdown
[Kunjungi Google](https://www.google.com)
```

### 10.1 Adding Titles

Link dapat diberi title tambahan yang biasanya muncul sebagai tooltip ketika kursor diarahkan ke link.

```markdown
[Google](https://www.google.com "Mesin pencari")
```

### 10.2 URLs and Email Addresses

URL dan alamat email dapat langsung dibuat menjadi link dengan menggunakan tanda kurung sudut.

```markdown
<https://www.markdownguide.org>

<example@email.com>
```

### 10.3 Formatting Links

Link dapat dikombinasikan dengan format Markdown lainnya.

```markdown
**[Link tebal](https://example.com)**

*[Link miring](https://example.com)*

[`Link berbentuk kode`](https://example.com)
```

### 10.4 Reference-style Links

Reference-style links memisahkan teks link dan URL agar dokumen lebih mudah dibaca.

```markdown
Dokumentasi dapat dibaca di [Markdown Guide][1].

[1]: https://www.markdownguide.org/
```

Bagian pertama berisi teks link dan label referensi. Bagian kedua berisi URL yang dituju.

Label referensi tidak membedakan huruf besar dan kecil.

### 10.5 Link Best Practices

* Gunakan `%20` untuk menggantikan spasi dalam URL.

* Gunakan `%28` untuk tanda kurung buka `(` dalam URL.

* Gunakan `%29` untuk tanda kurung tutup `)`.

* Pastikan URL dapat diakses dan ditulis dengan benar.

Contoh:

```markdown
[Halaman Dokumentasi](https://example.com/my%20great%20page)
```

### 11\. Images

Gambar dapat ditambahkan menggunakan tanda seru (`!`), teks alternatif dalam kurung siku, dan lokasi gambar dalam tanda kurung.

Sintaks:

```markdown
![Deskripsi gambar](image.jpg)
```

Contoh dengan title:

```markdown
![Pemandangan gunung](mountain.jpg "Pemandangan Gunung")
```

### 11.1 Linking Images

Gambar juga dapat dijadikan link dengan membungkus sintaks gambar menggunakan sintaks link.

```markdown
[![Deskripsi gambar](image.jpg)](https://example.com)
```

Ketika gambar diklik, pengguna akan diarahkan ke URL yang ditentukan.

### 12\. Escaping Characters

Escaping digunakan untuk menampilkan karakter khusus Markdown sebagai teks biasa tanpa menjalankan fungsi formatnya.

Gunakan backslash (`\`) sebelum karakter yang ingin ditampilkan secara literal.

Contoh:

```markdown
\* Ini bukan bullet list.
```

Tanpa backslash, karakter `*` dapat dianggap sebagai penanda daftar atau format teks.

### 12.1 Characters You Can Escape

Berikut karakter yang dapat menggunakan escaping:

| Karakter | Nama             |
| -------- | ---------------- |
| \\       | Backslash        |
| `        | Backtick         |
| *        | Asterisk         |
| _        | Underscore       |
| { }      | Curly braces     |
| [ ]      | Brackets         |
| < >      | Angle brackets   |
| ( )      | Parentheses      |
| #        | Pound sign       |
| +        | Plus sign        |
| -        | Minus sign       |
| .        | Dot              |
| !        | Exclamation mark |
| \\\|     | Pipe             |

Contoh:

```markdown
\# Ini bukan heading.

\- Ini bukan bullet list.

\* Ini bukan italic.
```

### 13\. HTML

Markdown memungkinkan penggunaan HTML secara langsung di dalam dokumen.

Fitur ini berguna ketika sintaks Markdown biasa tidak menyediakan pengaturan yang dibutuhkan.

Contoh:

```html
This <strong>word</strong> is bold.
This <em>word</em> is italic.
```

HTML juga dapat digunakan untuk mengatur atribut elemen, seperti:

* Warna teks.

* Lebar gambar.

* Ukuran elemen.

* Struktur tabel.

* Elemen HTML lainnya.

### 13.1 HTML Best Practices

* Tidak semua aplikasi Markdown mendukung HTML.

* Beberapa aplikasi hanya mendukung sebagian tag HTML.

* Periksa dokumentasi aplikasi sebelum menggunakan HTML.

* Berikan baris kosong sebelum dan sesudah elemen HTML tingkat blok seperti `<div>`, `<table>`, `<pre>`, dan `<p>`.

* Hindari indentasi yang tidak diperlukan pada tag HTML.

* Sintaks Markdown tidak dapat digunakan di dalam elemen HTML tingkat blok.

Contoh:

```html
<p>italic and **bold**</p>
```

Pada contoh tersebut, `**bold**` tidak otomatis diproses sebagai teks tebal karena berada di dalam elemen HTML tingkat blok.

### 14\. Ringkasan Sintaks Markdown

| Elemen           | Sintaks               |
| ---------------- | --------------------- |
| Heading          | # Heading             |
| Bold             | **teks**              |
| Italic           | *teks*                |
| Bold + Italic    | ***teks***            |
| Blockquote       | > kutipan             |
| Ordered List     | 1. Item               |
| Unordered List   | - Item                |
| Inline Code      | `code`                |
| Code Block       | ```                   |
| Horizontal Rule  | ---                   |
| Link             | [teks](URL)           |
| Image            | ![alt](URL)           |
| Escape Character | \\*                   |
| HTML             | <strong>teks</strong> |

### 15\. Referensi

* Dokumentasi: [Markdown Guide: Basic Syntax](https://www.markdownguide.org/basic-syntax/?utm_source=chatgpt.com)

* Penulis: Matt Cone

* Lisensi: CC BY-SA 4.0

Catatan: Dokumentasi ini membahas sintaks dasar Markdown. Fitur tambahan seperti tabel, task list, footnote, dan strikethrough dibahas dalam dokumentasi Extended Syntax.

Sumber: Markdown Guide, Basic Syntax. Markdown Guide +1
