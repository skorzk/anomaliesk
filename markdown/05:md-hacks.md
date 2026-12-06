### Markdown Hacks

Trik dan solusi alternatif untuk mengatasi keterbatasan Markdown yang tidak didukung secara resmi.

### 1\. Gambaran Umum

Markdown memiliki sintaks dasar dan lanjutan, tetapi tidak semua kebutuhan penulisan dapat dipenuhi oleh sintaks tersebut.

Halaman ini membahas beberapa solusi alternatif menggunakan HTML dan teknik lainnya.

> \[!warning\] Perhatian Trik berikut tidak dijamin berfungsi di semua aplikasi Markdown. Dukungan bergantung pada Markdown processor yang digunakan.

### 2\. Underline (Garis Bawah)

Markdown tidak menyediakan sintaks bawaan untuk memberikan garis bawah pada teks.

Jika Markdown processor mendukung HTML, gunakan tag `<ins>`.

Contoh:

```html
Some of these words <ins>will be underlined</ins>.
```

Hasil:

Some of these words

.

### 3\. Indent (Indentasi)

Markdown tidak menyediakan cara sederhana untuk membuat indentasi paragraf menggunakan tombol Tab.

Beberapa alternatif:

* Menggunakan Markdown editor yang mendukung pengaturan indentasi.

* Menggunakan HTML entity `&nbsp;` untuk menambahkan spasi.

Contoh:

```html
&nbsp;&nbsp;&nbsp;&nbsp;This is the first sentence of my indented paragraph.
```

Setiap `&nbsp;` menghasilkan satu spasi yang tidak terputus.

### 4\. Center (Rata Tengah)

Markdown tidak menyediakan sintaks bawaan untuk mengatur perataan teks.

Gunakan HTML `<center>` jika didukung oleh Markdown processor.

Contoh:

```html
<center>This text is centered.</center>
```

Alternatif menggunakan CSS:

```html
<p style="text-align:center">Center this text</p>
```

> \[!warning\] Catatan Tag `<center>` sudah deprecated (tidak direkomendasikan untuk penggunaan baru). Alternatif CSS juga bergantung pada dukungan aplikasi Markdown.

### 5\. Color (Warna Teks)

Markdown tidak menyediakan sintaks bawaan untuk mengubah warna teks.

Salah satu alternatifnya adalah menggunakan HTML.

Contoh:

```html
<font color="red">This text is red!</font>
```

Alternatif menggunakan CSS:

```html
<p style="color:blue">Make this text blue.</p>
```

> \[!warning\] Catatan Tag `<font>` sudah deprecated. Penggunaan CSS juga tidak didukung oleh semua aplikasi Markdown.

### 6\. Comments (Komentar)

Markdown tidak memiliki sintaks komentar resmi.

Salah satu solusi alternatif adalah menggunakan format referensi Markdown yang tidak akan ditampilkan dalam hasil render.

Contoh:

```markdown
Here's a paragraph that will be visible.

[This is a comment that will be hidden.]: #

And here's another paragraph that's visible.
```

Teks komentar tidak muncul dalam hasil render.

### 7\. Admonitions (Peringatan dan Catatan)

Admonitions digunakan untuk menampilkan informasi khusus seperti:

* Warning: Peringatan.

* Note: Catatan.

* Tip: Tips atau saran.

Markdown tidak menyediakan sintaks admonition bawaan. Salah satu alternatifnya adalah menggunakan blockquote, emoji, dan teks tebal.

Contoh:

```markdown
> :warning: **Warning:** Do not push the big red button.

> :memo: **Note:** Sunrises are beautiful.

> :bulb: **Tip:** Remember to appreciate the little things in life.
```

Hasil:

> ⚠️ Warning: Do not push the big red button.

> 📝 Note: Sunrises are beautiful.

> 💡 Tip: Remember to appreciate the little things in life.

### 8\. Image Size (Ukuran Gambar)

Sintaks gambar Markdown tidak menyediakan pengaturan lebar dan tinggi gambar.

Jika aplikasi mendukung HTML, gunakan tag `<img>` dengan atribut `width` dan `height`.

Contoh:

```html
<img src="image.png" width="200" height="100">
```

Ukuran gambar ditentukan dalam piksel.

### 9\. Image Captions (Keterangan Gambar)

Markdown tidak menyediakan sintaks bawaan untuk memberikan keterangan pada gambar.

Ada dua alternatif.

### Menggunakan HTML

Gunakan elemen `<figure>` dan `<figcaption>`.

```html
<figure>
    <img src="/assets/images/albuquerque.jpg"
         alt="Albuquerque, New Mexico">
    <figcaption>A single track trail outside of Albuquerque, New Mexico.</figcaption>
</figure>
```

### Menggunakan Markdown

Jika aplikasi tidak mendukung HTML, letakkan keterangan tepat di bawah gambar.

```markdown
![Albuquerque, New Mexico](/assets/images/albuquerque.jpg)

*A single track trail outside of Albuquerque, New Mexico.*
```

### 10\. Link Targets (Target Tautan)

Sintaks tautan Markdown tidak menyediakan atribut untuk menentukan apakah tautan dibuka di tab baru.

Gunakan HTML `<a>` dengan atribut `target="_blank"`.

Contoh:

```html
<a href="https://www.markdownguide.org" target="_blank">Learn Markdown!</a>
```

Tautan tersebut akan dibuka di tab baru jika browser dan aplikasi mendukung perilaku tersebut.

### 11\. Symbols (Simbol)

Markdown tidak memiliki sintaks khusus untuk menampilkan simbol.

Cara paling sederhana adalah menyalin dan menempelkan simbol secara langsung.

Contoh:

* Pi: `π`

* Copyright: `©`

* Registered trademark: `®`

* Trademark: `™`

* Euro: `€`

* Left arrow: `←`

* Up arrow: `↑`

* Right arrow: `→`

* Down arrow: `↓`

* Degree: `°`

Alternatif lainnya adalah menggunakan HTML entities.

| Simbol | HTML Entity |
| ------ | ----------- |
| ©      | &copy;      |
| ®      | &reg;       |
| ™      | &trade;     |
| €      | &euro;      |
| ←      | &larr;      |
| ↑      | &uarr;      |
| →      | &rarr;      |
| ↓      | &darr;      |
| °      | &#176;      |
| π      | &#960;      |

### 12\. Table Formatting (Format Tabel)

Tabel Markdown memiliki beberapa keterbatasan, terutama ketika ingin memasukkan elemen lain ke dalam sel tabel.

Dua masalah umum adalah line break dan list.

### Line Break dalam Sel Tabel

Gunakan tag HTML `<br>` untuk membuat baris baru dalam satu sel tabel.

Contoh:

```markdown
| Syntax      | Description |
| ----------- | ----------- |
| Header      | Title |
| Paragraph   | First paragraph. <br><br> Second paragraph. |
```

### List dalam Sel Tabel

Gunakan tag HTML `<ul>` dan `<li>` untuk membuat daftar di dalam sel tabel.

Contoh:

```html
| Syntax      | Description |
| ----------- | ----------- |
| Header      | Title |
| List        | Here's a list! <ul><li>Item one.</li><li>Item two.</li></ul> |
```

### 13\. Table of Contents (Daftar Isi)

Beberapa aplikasi Markdown dapat membuat daftar isi secara otomatis berdasarkan heading.

Namun, fitur tersebut tidak tersedia di semua aplikasi.

Alternatifnya adalah membuat daftar isi secara manual menggunakan tautan menuju heading.

Contoh:

```markdown
#### Table of Contents

- [Underline](#underline)
- [Indent](#indent)
- [Center](#center)
- [Color](#color)
```

Tautan tersebut akan mengarah ke heading dengan ID yang sesuai.

### 14\. Videos (Video)

Jika aplikasi Markdown mendukung HTML, video dapat disematkan menggunakan kode HTML dari layanan seperti YouTube atau Vimeo.

Jika tidak mendukung HTML, gunakan gambar thumbnail yang ditautkan ke video.

### Menggunakan Thumbnail YouTube

YouTube menyediakan thumbnail otomatis untuk setiap video.

Format URL thumbnail:

```text
https://img.youtube.com/vi/YOUTUBE-ID/0.jpg
```

Gunakan gambar tersebut sebagai tautan menuju video.

Contoh:

```markdown
[![Video Thumbnail](https://img.youtube.com/vi/PYCxct2e0zI/0.jpg)](https://www.youtube.com/watch?v=PYCxct2e0zI)
```

Ketika gambar diklik, pengguna akan diarahkan ke video YouTube.

### Ringkasan

| Fitur             | Solusi alternatif          |
| ----------------- | -------------------------- |
| Underline         | HTML <ins>                 |
| Indent            | &nbsp;                     |
| Center            | HTML <center> atau CSS     |
| Color             | HTML atau CSS              |
| Comments          | [comment]: #               |
| Admonitions       | Blockquote + emoji         |
| Image Size        | HTML <img>                 |
| Image Captions    | <figure> dan <figcaption>  |
| Link Targets      | HTML <a target="_blank">   |
| Symbols           | Unicode atau HTML entities |
| Table Line Break  | <br>                       |
| List dalam Tabel  | <ul> dan <li>              |
| Table of Contents | Heading links              |
| Videos            | HTML embed atau thumbnail  |

> \[!important\] Kesimpulan Markdown memiliki keterbatasan dalam beberapa aspek pemformatan. HTML dapat digunakan sebagai solusi alternatif, tetapi hasilnya bergantung pada dukungan Markdown processor yang digunakan.

Referensi: [Markdown Guide - Hacks](https://www.markdownguide.org/hacks/?utm_source=chatgpt.com). Markdown Guide
