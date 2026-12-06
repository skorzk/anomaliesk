### Flask Quickstart: Rendering Templates

Flask menggunakan template engine bernama Jinja untuk menghasilkan HTML secara dinamis.

Dengan template, struktur HTML dapat dipisahkan dari kode Python sehingga aplikasi lebih mudah dikelola dan dikembangkan.

### 1\. Apa Itu Template?

Membuat HTML langsung di dalam kode Python bukanlah pendekatan yang praktis.

Contohnya:

```python
@app.route('/')
def index():
    return '<html><body><h1>Hello, World!</h1></body></html>'
```

Pendekatan tersebut memiliki beberapa kekurangan:

* Struktur HTML bercampur dengan kode Python.

* Sulit mengelola halaman HTML yang kompleks.

* HTML escaping harus ditangani secara manual untuk menjaga keamanan aplikasi.

* Penggunaan ulang komponen HTML menjadi lebih sulit.

Untuk mengatasi masalah tersebut, Flask menyediakan integrasi dengan Jinja.

### 2\. Jinja Template Engine

Flask secara otomatis mengonfigurasi Jinja sebagai template engine.

Template digunakan untuk menghasilkan berbagai jenis file teks, seperti:

* HTML untuk halaman web.

* Markdown.

* Plain text untuk email.

* Format teks lainnya.

Untuk aplikasi web, penggunaan utamanya adalah menghasilkan halaman HTML.

### 3\. Menggunakan `render_template()`

Flask menyediakan fungsi `render_template()` untuk memproses template.

Sintaks:

```python
render_template(template_name, **context)
```

Parameter:

| Parameter     | Fungsi                                                          |
| ------------- | --------------------------------------------------------------- |
| template_name | Nama file template yang akan digunakan.                         |
| **context     | Variabel yang dikirimkan ke template sebagai keyword arguments. |

Contoh implementasi:

File `app.py`:

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/hello/')
@app.route('/hello/<name>')
def hello(name=None):
    return render_template('hello.html', person=name)
```

Penjelasan:

* Mengimpor `render_template` dari Flask.

* Membuat dua route untuk fungsi `hello()`.

* Parameter `name` memiliki nilai default `None`.

* Memanggil `render_template()` untuk memproses file `hello.html`.

* Mengirimkan variabel `person` dengan nilai dari `name` ke template.

### 4\. Struktur Direktori Template

Flask secara otomatis mencari template di dalam folder bernama `templates`.

Lokasi folder bergantung pada struktur aplikasi.

### 4.1 Jika Aplikasi Berupa Modul

Jika aplikasi menggunakan satu file Python sebagai modul, folder `templates` diletakkan sejajar dengan file tersebut.

```text
application/
├── application.py
└── templates/
    └── hello.html
```

### 4.2 Jika Aplikasi Berupa Package

Jika aplikasi menggunakan struktur package, folder `templates` diletakkan di dalam package aplikasi.

```text
application/
├── __init__.py
└── templates/
    └── hello.html
```

### 5\. Membuat File Template

Buat file bernama `hello.html` di dalam folder `templates`.

File `templates/hello.html`:

```html
<!doctype html>
<title>Hello from Flask</title>

{% if person %}
    <h1>Hello {{ person }}!</h1>
{% else %}
    <h1>Hello, World!</h1>
{% endif %}
```

Template tersebut menggunakan sintaks Jinja.

### 5.1 Variable

```jinja2
{{ person }}
```

Digunakan untuk menampilkan nilai variabel yang dikirimkan dari Python.

### 5.2 Conditional Statement

```jinja2
{% if person %}
    <h1>Hello {{ person }}!</h1>
{% else %}
    <h1>Hello, World!</h1>
{% endif %}
```

Digunakan untuk menjalankan kondisi berdasarkan nilai variabel.

* Jika `person` memiliki nilai, tampilkan nama pengguna.

* Jika `person` kosong atau bernilai `None`, tampilkan `Hello, World!`.

### 6\. Objek dan Fungsi yang Tersedia dalam Template

Di dalam template, Flask menyediakan akses ke beberapa objek dan fungsi secara otomatis.

| Objek / Fungsi         | Kegunaan                                                            |
| ---------------------- | ------------------------------------------------------------------- |
| config                 | Mengakses konfigurasi aplikasi.                                     |
| request                | Mengakses informasi HTTP request saat ini.                          |
| session                | Mengakses data session pengguna.                                    |
| g                      | Menyimpan data selama konteks aplikasi atau request berlangsung.    |
| url_for()              | Menghasilkan URL berdasarkan endpoint.                              |
| get_flashed_messages() | Mengambil pesan sementara yang dikirim menggunakan flash messaging. |

Objek dan fungsi tersebut dapat digunakan langsung di dalam template tanpa harus dikirim secara manual melalui `render_template()`.

### 7\. Template Inheritance

Template sangat berguna ketika menggunakan konsep template inheritance.

Template inheritance memungkinkan beberapa halaman menggunakan struktur HTML yang sama.

Contohnya, beberapa halaman biasanya memiliki elemen yang sama:

* Header

* Navigation

* Footer

Daripada menulis ulang elemen tersebut di setiap halaman, struktur utama dapat dibuat dalam satu template dasar.

Halaman lain kemudian dapat mewarisi struktur tersebut.

Konsep ini membantu mengurangi pengulangan kode dan mempermudah pemeliharaan aplikasi.

### 8\. Automatic HTML Escaping

Flask mengaktifkan HTML escaping secara otomatis pada template.

Jika variabel `person` berisi kode HTML, Jinja akan mengubah karakter khusus menjadi representasi teks yang aman.

Contoh:

```python
@app.route('/hello')
def hello():
    name = '<script>alert("bad")</script>'
    return render_template('hello.html', person=name)
```

Dengan automatic escaping, kode tersebut tidak akan dijalankan sebagai JavaScript oleh browser.

### 8.1 Menandai HTML sebagai Safe

Jika suatu variabel berisi HTML yang benar-benar tepercaya dan memang harus dirender sebagai HTML, kamu dapat menggunakan class `Markup` dari `MarkupSafe` atau filter `safe` di Jinja.

Menggunakan `Markup`:

```python
from markupsafe import Markup

value = Markup('<strong>Hello!</strong>')
```

Menggunakan filter `safe` dalam template:

```jinja2
{{ value|safe }}
```

Perhatian

Jangan menggunakan `Markup` atau filter `safe` pada input pengguna yang belum dipercaya. Tindakan tersebut melewati HTML escaping dan dapat membuka celah Cross-Site Scripting (XSS).

### 9\. Memahami Class `Markup`

`Markup` merupakan class dari library `MarkupSafe` yang digunakan untuk merepresentasikan string HTML yang dianggap aman.

### 9.1 Menggunakan `Markup`

```python
>>> from markupsafe import Markup

>>> Markup('<strong>Hello %s!</strong>') % '<blink>hacker</blink>'

Markup('<strong>Hello &lt;blink&gt;hacker&lt;/blink&gt;!</strong>')
```

HTML yang dimasukkan melalui operasi tersebut akan di-escape sebelum digabungkan dengan markup.

### 9.2 Menggunakan `Markup.escape()`

```python
>>> Markup.escape('<blink>hacker</blink>')

Markup('&lt;blink&gt;hacker&lt;/blink&gt;')
```

Fungsi ini melakukan escaping terhadap karakter khusus HTML.

### 9.3 Menggunakan `striptags()`

```python
>>> Markup('<em>Marked up</em> &raquo; HTML').striptags()

'Marked up » HTML'
```

Method `striptags()` menghapus tag HTML dari string dan menghasilkan teks biasa.

### 10\. Ketentuan Automatic Escaping

Automatic escaping tidak selalu aktif untuk semua jenis template.

Flask mengaktifkan automatic escaping berdasarkan ekstensi file template berikut:

| Ekstensi             | Automatic Escaping      |
| -------------------- | ----------------------- |
| .html                | Aktif                   |
| .htm                 | Aktif                   |
| .xml                 | Aktif                   |
| .xhtml               | Aktif                   |
| Template dari string | Nonaktif secara default |

Karena itu, ekstensi file template perlu diperhatikan ketika menggunakan automatic escaping.

### 11\. Ringkasan

| Komponen               | Fungsi                                              |
| ---------------------- | --------------------------------------------------- |
| Jinja                  | Template engine yang digunakan Flask.               |
| render_template()      | Memproses template dan menghasilkan respons.        |
| templates/             | Direktori penyimpanan file template.                |
| {{ variable }}         | Menampilkan nilai variabel.                         |
| {% if %}               | Menjalankan kondisi dalam template.                 |
| config                 | Mengakses konfigurasi aplikasi.                     |
| request                | Mengakses informasi request.                        |
| session                | Mengakses data session.                             |
| g                      | Menyimpan data dalam konteks aplikasi atau request. |
| url_for()              | Menghasilkan URL berdasarkan endpoint.              |
| get_flashed_messages() | Mengambil pesan flash.                              |
| Template Inheritance   | Menggunakan kembali struktur template.              |
| Automatic Escaping     | Melindungi output HTML dari injeksi.                |
| Markup                 | Menandai string sebagai markup yang aman.           |
| striptags()            | Menghapus tag HTML dari string.                     |

### 12\. Referensi

* [Flask Documentation - Rendering Templates](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com#rendering-templates)

* [Jinja Documentation](https://jinja.palletsprojects.com/?utm_source=chatgpt.com)

* [MarkupSafe Documentation](https://markupsafe.palletsprojects.com/?utm_source=chatgpt.com)

Dokumentasi Flask 3.1.x. Flask Documentation (3.1.x)
