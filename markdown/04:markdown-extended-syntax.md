### Markdown Extended Syntax

Panduan ini membahas fitur lanjutan Markdown (Extended Syntax) yang memperluas kemampuan sintaks dasar.

Extended Syntax menyediakan fitur tambahan seperti tabel, fenced code blocks, syntax highlighting, footnotes, heading IDs, task lists, dan format teks lainnya.

### 1\. Overview

Sintaks dasar Markdown belum mencakup seluruh kebutuhan dokumentasi. Oleh karena itu, beberapa pengembang dan organisasi menambahkan fitur tambahan.

Extended Syntax dapat digunakan melalui:

* Lightweight Markup Language yang memperluas Markdown.

* Ekstensi pada Markdown Processor.

### 1.1 Availability

Tidak semua aplikasi Markdown mendukung seluruh fitur Extended Syntax.

Beberapa implementasi Markdown yang populer:

| Implementasi                   | Keterangan                                  |
| ------------------------------ | ------------------------------------------- |
| CommonMark                     | Spesifikasi Markdown yang terstandarisasi   |
| GitHub Flavored Markdown (GFM) | Markdown dengan fitur tambahan untuk GitHub |
| Markdown Extra                 | Ekstensi Markdown dengan fitur tambahan     |
| MultiMarkdown                  | Implementasi Markdown dengan fitur lanjutan |
| R Markdown                     | Markdown untuk dokumen dan analisis data    |

Markdown Processor juga dapat menyediakan ekstensi tambahan sesuai implementasinya.

### 2\. Tables

Tabel digunakan untuk menyusun informasi dalam bentuk baris dan kolom.

Gunakan karakter pipe (`|`) untuk memisahkan kolom dan minimal tiga tanda hubung (`---`) untuk membuat pemisah header.

### 2.1 Membuat Tabel

```markdown
| Syntax | Description |
| ----------- | ----------- |
| Header | Title |
| Paragraph | Text |
```

Hasil:

| Syntax    | Description |
| --------- | ----------- |
| Header    | Title       |
| Paragraph | Text        |

### 2.2 Alignment

Teks dalam kolom dapat diatur agar rata kiri, tengah, atau kanan menggunakan karakter titik dua (`:`).

```markdown
| Syntax | Description | Test Text |
| :--- | :---: | ---: |
| Header | Title | Here's this |
| Paragraph | Text | And more |
```

Aturan alignment:

| Sintaks | Perataan    |
| ------- | ----------- |
| :---    | Rata kiri   |
| :---:   | Rata tengah |
| ---:    | Rata kanan  |

### 2.3 Formatting Text in Tables

Teks di dalam tabel dapat menggunakan beberapa format Markdown, seperti:

* Link

* Inline code

* Bold

* Italic

Contoh:

```markdown
| Elemen | Contoh |
|---|---|
| Link | [Google](https://google.com) |
| Code | `print()` |
| Bold | **Teks tebal** |
| Italic | *Teks miring* |
```

Beberapa elemen yang umumnya tidak dapat digunakan langsung di dalam sel tabel:

* Heading

* Blockquote

* Lists

* Horizontal Rules

* Images

* Sebagian besar tag HTML

HTML dapat digunakan untuk membuat line break dan daftar di dalam sel tabel jika didukung oleh aplikasi.

### 2.4 Escaping Pipe Characters

Untuk menampilkan karakter pipe (`|`) sebagai teks biasa di dalam tabel, gunakan kode karakter HTML `&#124;`.

```markdown
| Syntax | Description |
|---|---|
| `&#124;` | Pipe character |
```

### 3\. Fenced Code Blocks

Fenced Code Block digunakan untuk menampilkan blok kode tanpa perlu memberikan indentasi empat spasi.

Gunakan tiga backtick (```` ``` ````) atau tiga tilde (`~~~`) sebelum dan sesudah blok kode.

Contoh:

````markdown
```
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```
````

### 3.1 Syntax Highlighting

Syntax Highlighting digunakan untuk memberikan warna pada kode berdasarkan bahasa pemrogramannya.

Tambahkan nama bahasa setelah tiga backtick pembuka.

Contoh:

````markdown
```json
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```
````

Contoh bahasa yang dapat digunakan:

````markdown
```python
print("Hello World")
```

```php
<?php
echo "Hello World";
```

```javascript
console.log("Hello World");
```

```bash
echo "Hello World"
```
````

Syntax highlighting bergantung pada dukungan Markdown Processor atau editor yang digunakan.

### 4\. Footnotes

Footnotes digunakan untuk menambahkan catatan atau referensi tanpa memenuhi isi utama dokumen.

Ketika footnote digunakan, akan muncul angka kecil yang dapat diklik untuk menuju catatan di bagian bawah dokumen.

### 4.1 Membuat Footnotes

Gunakan format `[^identifier]` untuk menandai referensi dan `[^identifier]:` untuk menulis catatannya.

```markdown
Ini adalah kalimat dengan catatan kaki.[^1]

[^1]: Ini adalah catatan kaki.
```

Identifier dapat berupa angka atau kata, tetapi tidak boleh mengandung spasi atau tab.

Contoh menggunakan identifier berupa kata:

```markdown
Ini adalah penjelasan tambahan.[^catatan]

[^catatan]: Informasi tambahan mengenai penjelasan tersebut.
```

### 4.2 Multiple Paragraphs

Footnote dapat berisi beberapa paragraf dan blok kode.

Gunakan indentasi untuk memasukkan elemen tambahan ke dalam footnote.

```markdown
Ini adalah catatan.[^detail]

[^detail]: Paragraf pertama dalam catatan.

    Paragraf kedua dalam catatan.

    `contoh_kode()`
```

Footnote tidak harus selalu ditempatkan di akhir dokumen, tetapi tidak dapat ditempatkan di dalam elemen seperti list, blockquote, dan table.

### 5\. Heading IDs

Heading IDs digunakan untuk memberikan ID khusus pada heading.

ID ini memungkinkan pengguna membuat tautan langsung menuju bagian tertentu dalam dokumen dan memodifikasi heading menggunakan CSS.

### 5.1 Membuat Heading ID

Tambahkan ID di dalam kurung kurawal pada baris heading.

```markdown
### My Great Heading {#custom-id}
```

Hasil HTML:

```html
<h3 id="custom-id">My Great Heading</h3>
```

### 5.2 Linking to Heading IDs

Heading dengan ID khusus dapat dijadikan tujuan link menggunakan karakter `#` diikuti ID heading.

```markdown
[Menuju Heading](#custom-id)
```

Untuk mengakses heading dari halaman website lain:

```markdown
[Menuju Heading](https://example.com/page#custom-id)
```

Heading IDs bergantung pada dukungan Markdown Processor yang digunakan.

### 6\. Definition Lists

Definition Lists digunakan untuk menampilkan istilah beserta definisinya.

Tulis istilah pada baris pertama, kemudian tulis titik dua (`:`), spasi, dan definisinya pada baris berikutnya.

### 6.1 Membuat Definition List

```markdown
First Term
: This is the definition of the first term.

Second Term
: This is one definition of the second term.
: This is another definition of the second term.
```

Satu istilah dapat memiliki lebih dari satu definisi.

Hasil HTML menggunakan elemen:

* `<dl>`: Definition List.

* `<dt>`: Definition Term.

* `<dd>`: Definition Description.

### 7\. Strikethrough

Strikethrough digunakan untuk memberikan garis coretan pada teks.

Gunakan dua tanda tilde (`~~`) sebelum dan sesudah teks.

```markdown
~~The world is flat.~~ We now know that the world is round.
```

Hasil:

The world is flat. We now know that the world is round.

Fitur ini berguna untuk menandai informasi yang salah, tidak berlaku, atau sudah tidak digunakan.

### 8\. Task Lists

Task Lists atau Checklist digunakan untuk membuat daftar tugas dengan checkbox.

Gunakan tanda minus (`-`), kurung siku (`[ ]`), dan spasi sebelum teks tugas.

### 8.1 Membuat Task List

```markdown
- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media
```

Keterangan:

| Sintaks | Status        |
| ------- | ------------- |
| [ ]     | Belum selesai |
| [x]     | Sudah selesai |

Task Lists berguna untuk:

* Daftar pekerjaan.

* Checklist pembelajaran.

* Progress project.

* Dokumentasi pengembangan aplikasi.

### 9\. Emoji

Emoji dapat ditambahkan ke dokumen Markdown melalui dua cara.

### 9.1 Copying and Pasting Emoji

Salin emoji dari sumber lain dan tempelkan langsung ke dokumen.

```markdown
Saya sedang belajar Markdown 📚

Project selesai! 🎉
```

Sebagian besar aplikasi Markdown dapat menampilkan emoji secara langsung.

### 9.2 Using Emoji Shortcodes

Beberapa aplikasi Markdown mendukung shortcode emoji.

Shortcode menggunakan tanda titik dua (`:`) sebelum dan sesudah nama emoji.

```markdown
Gone camping! :tent:

That is so funny! :joy:
```

Hasil:

* `:tent:` → ⛺

* `:joy:` → 😂

Catatan: Shortcode emoji dapat berbeda antar aplikasi Markdown.

### 10\. Highlight

Highlight digunakan untuk menyorot teks agar lebih mudah diperhatikan.

Gunakan dua tanda sama dengan (`==`) sebelum dan sesudah teks.

```markdown
I need to highlight these ==very important words==.
```

Alternatif menggunakan HTML:

```html
I need to highlight these <mark>very important words</mark>.
```

Dukungan Highlight bergantung pada Markdown Processor.

### 11\. Subscript

Subscript digunakan untuk menampilkan karakter sedikit lebih rendah dari posisi teks normal.

Gunakan satu tanda tilde (`~`) sebelum dan sesudah karakter.

```markdown
H~2~O
```

Contoh hasil: H₂O

Alternatif menggunakan HTML:

```html
H<sub>2</sub>O
```

Catatan: Tidak semua aplikasi mendukung sintaks Subscript. Uji terlebih dahulu pada editor yang digunakan karena tanda tilde juga dapat memiliki fungsi lain.

### 12\. Superscript

Superscript digunakan untuk menampilkan karakter sedikit lebih tinggi dari posisi teks normal.

Gunakan satu tanda caret (`^`) sebelum dan sesudah karakter.

```markdown
X^2^
```

Contoh hasil: X²

Alternatif menggunakan HTML:

```html
X<sup>2</sup>
```

### 13\. Automatic URL Linking

Banyak Markdown Processor secara otomatis mengubah URL menjadi link meskipun tidak menggunakan sintaks link Markdown.

Contoh:

```markdown
https://www.example.com
```

URL tersebut akan otomatis ditampilkan sebagai tautan yang dapat diklik jika fitur ini didukung.

### 14\. Disabling Automatic URL Linking

Jika URL tidak ingin diubah menjadi link otomatis, bungkus URL menggunakan backtick.

```markdown
`http://www.example.com`
```

Hasilnya akan ditampilkan sebagai teks kode biasa:

`http://www.example.com`

### 15\. Ringkasan Extended Syntax

| Elemen              | Sintaks                   | Fungsi                      |
| ------------------- | ------------------------- | --------------------------- |
| Table               | \\\| A \\\| B \\\|        | Membuat tabel               |
| Alignment           | :---:                     | Mengatur perataan kolom     |
| Fenced Code Block   | ```                       | Membuat blok kode           |
| Syntax Highlighting | ```python                 | Memberikan warna pada kode  |
| Footnotes           | [^1]                      | Membuat catatan kaki        |
| Heading IDs         | {#custom-id}              | Memberikan ID pada heading  |
| Definition Lists    | Term diikuti : Definition | Membuat daftar definisi     |
| Strikethrough       | ~~teks~~                  | Mencoret teks               |
| Task Lists          | - [ ]                     | Membuat checklist           |
| Emoji               | :joy:                     | Menampilkan emoji           |
| Highlight           | ==teks==                  | Menyorot teks               |
| Subscript           | H~2~O                     | Membuat teks di bawah       |
| Superscript         | X^2^                      | Membuat teks di atas        |
| Automatic URL       | https://example.com       | Membuat link otomatis       |
| Disable URL         | `URL`                     | Menonaktifkan link otomatis |

### 16\. Kesimpulan

Extended Syntax memperluas kemampuan Markdown untuk kebutuhan dokumentasi yang lebih kompleks.

Beberapa fitur yang paling berguna untuk dokumentasi teknis:

* Tables: Menyusun informasi secara terstruktur.

* Fenced Code Blocks: Menampilkan contoh kode.

* Syntax Highlighting: Mempermudah pembacaan kode.

* Footnotes: Menambahkan referensi dan catatan.

* Heading IDs: Membuat navigasi menuju bagian tertentu.

* Task Lists: Melacak pekerjaan dan progress belajar.

### 17\. Referensi

* Dokumentasi: [Markdown Guide: Extended Syntax](https://www.markdownguide.org/extended-syntax/?utm_source=chatgpt.com)

* Penulis: Matt Cone

* Lisensi: CC BY-SA 4.0

Catatan kompatibilitas: Tidak semua fitur Extended Syntax didukung oleh setiap aplikasi Markdown. Pastikan memeriksa dukungan editor sebelum menggunakannya dalam dokumentasi.

Sumber: Markdown Guide. Markdown Guide
