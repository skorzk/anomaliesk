### Markdown Cheat Sheet

Panduan singkat sintaks Markdown untuk membuat dan memformat dokumen.

### 1\. Overview

Markdown Cheat Sheet memberikan referensi singkat mengenai berbagai elemen sintaks Markdown.

Panduan ini mencakup sintaks dasar dan sintaks tambahan. Tidak semua aplikasi Markdown mendukung seluruh fitur tambahan.

### 2\. Basic Syntax

Sintaks dasar Markdown berdasarkan rancangan asli John Gruber. Elemen-elemen berikut didukung oleh hampir semua aplikasi Markdown.

| Elemen          | Sintaks Markdown                 |
| --------------- | -------------------------------- |
| Heading         | # H1                             |
| Heading 2       | ## H2                            |
| Heading 3       | ### H3                           |
| Bold            | **bold text**                    |
| Italic          | *italicized text*                |
| Blockquote      | > blockquote                     |
| Ordered List    | 1. First item                    |
| Unordered List  | - First item                     |
| Code            | `code`                           |
| Horizontal Rule | ---                              |
| Link            | [title](https://www.example.com) |
| Image           | ![alt text](image.jpg)           |

### 2.1 Heading

Digunakan untuk membuat judul dan subjudul.

```markdown
# Heading 1
## Heading 2
### Heading 3
```

### 2.2 Bold dan Italic

```markdown
**Teks tebal**

*Teks miring*
```

### 2.3 Blockquote

Digunakan untuk menampilkan kutipan.

```markdown
> Ini adalah kutipan.
```

### 2.4 Ordered List

Digunakan untuk membuat daftar berurutan.

```markdown
1. Item pertama
2. Item kedua
3. Item ketiga
```

### 2.5 Unordered List

Digunakan untuk membuat daftar tanpa urutan angka.

```markdown
- Item pertama
- Item kedua
- Item ketiga
```

### 2.6 Code

Digunakan untuk menampilkan kode pendek di dalam teks.

```markdown
`print("Hello World")`
```

### 2.7 Horizontal Rule

Digunakan untuk membuat garis pemisah.

```markdown
---
```

### 2.8 Link

Digunakan untuk menyisipkan tautan.

```markdown
[Google](https://www.google.com)
```

### 2.9 Image

Digunakan untuk menampilkan gambar.

```markdown
![Deskripsi gambar](image.jpg)
```

### 3\. Extended Syntax

Sintaks tambahan Markdown menyediakan fitur yang lebih beragam. Namun, tidak semua aplikasi Markdown mendukung seluruh fitur ini.

| Elemen            | Sintaks Markdown            |
| ----------------- | --------------------------- |
| Table             | \\\| Header \\\| Title \\\| |
| Fenced Code Block | Menggunakan tiga backtick   |
| Footnote          | [^1]                        |
| Heading ID        | ### Heading {#custom-id}    |
| Definition List   | term diikuti : definition   |
| Strikethrough     | ~~teks~~                    |
| Task List         | - [x] Tugas selesai         |
| Emoji             | :joy:                       |
| Highlight         | ==teks==                    |
| Subscript         | H~2~O                       |
| Superscript       | X^2^                        |

### 3.1 Table

Digunakan untuk membuat tabel.

```markdown
| Syntax | Description |
|---|---|
| Header | Title |
| Paragraph | Text |
```

### 3.2 Fenced Code Block

Digunakan untuk menampilkan blok kode.

````markdown
```json
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
````

````

### 3.3 Footnote

Digunakan untuk menambahkan catatan kaki.

```markdown
Ini adalah kalimat dengan catatan kaki.[^1]

[^1]: Ini adalah catatan kaki.
````

### 3.4 Heading ID

Digunakan untuk memberikan ID khusus pada heading.

```markdown
### My Great Heading {#custom-id}
```

### 3.5 Definition List

Digunakan untuk membuat daftar istilah beserta definisinya.

```markdown
Term
: Definition
```

### 3.6 Strikethrough

Digunakan untuk mencoret teks.

```markdown
~~The world is flat.~~
```

### 3.7 Task List

Digunakan untuk membuat daftar tugas dengan checkbox.

```markdown
- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media
```

### 3.8 Emoji

Digunakan untuk menampilkan emoji menggunakan kode tertentu.

```markdown
That is so funny! :joy:
```

### 3.9 Highlight

Digunakan untuk menyorot teks.

```markdown
I need to highlight these ==very important words==.
```

### 3.10 Subscript

Digunakan untuk menampilkan teks berukuran lebih kecil di bawah garis teks.

```markdown
H~2~O
```

Hasil: H₂O

### 3.11 Superscript

Digunakan untuk menampilkan teks berukuran lebih kecil di atas garis teks.

```markdown
X^2^
```

Hasil: X²

### 4\. Downloads

Markdown Cheat Sheet dapat diunduh dalam format Markdown (`.md`) untuk digunakan pada aplikasi Markdown.

### 5\. Referensi

* Dokumentasi: [Markdown Guide](https://www.markdownguide.org/?utm_source=chatgpt.com)

* Publikasi: JotBird Markdown Cheat Sheet

* Lisensi: CC BY-SA 4.0

Catatan kompatibilitas: Sintaks dasar umumnya didukung oleh Obsidian. Beberapa sintaks tambahan seperti Highlight, Subscript, Superscript, dan Definition List bergantung pada dukungan aplikasi atau plugin.
