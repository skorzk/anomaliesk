### Flask Quickstart: Static Files

Aplikasi web dinamis biasanya membutuhkan file statis (static files) seperti CSS dan JavaScript untuk mengatur tampilan serta perilaku halaman web.

Flask menyediakan mekanisme untuk mengakses dan menyajikan file statis selama proses pengembangan.

### 1\. Apa Itu Static Files?

Static files adalah file yang dikirimkan server kepada browser tanpa harus dibuat ulang secara dinamis oleh fungsi aplikasi untuk setiap request.

Contohnya:

* CSS: Mengatur tampilan dan desain halaman.

* JavaScript: Mengatur interaksi dan perilaku halaman.

* Images: Menampilkan gambar.

* Fonts: Menyediakan jenis huruf.

* Icons: Menampilkan ikon.

Idealnya, web server dikonfigurasi untuk menangani file statis secara langsung. Namun, selama pengembangan, Flask juga dapat menyajikannya.

### 2\. Membuat Folder `static`

Untuk menggunakan file statis, buat folder bernama `static` di dalam package aplikasi atau di samping modul aplikasi.

Contoh struktur direktori:

```text
myproject/
├── hello.py
└── static/
    ├── style.css
    ├── script.js
    └── logo.png
```

Flask secara otomatis menyediakan akses ke folder tersebut melalui URL:

```text
/static
```

Dengan demikian, file berikut:

```text
static/style.css
```

Dapat diakses melalui:

```text
http://127.0.0.1:5000/static/style.css
```

### 3\. Menggunakan `url_for()` untuk Static Files

Flask menyediakan endpoint khusus bernama `static` untuk menghasilkan URL file statis.

Gunakan fungsi `url_for()` dengan format berikut:

```python
url_for('static', filename='style.css')
```

Penjelasan:

| Komponen    | Fungsi                                   |
| ----------- | ---------------------------------------- |
| url_for()   | Menghasilkan URL berdasarkan endpoint.   |
| 'static'    | Nama endpoint khusus untuk file statis.  |
| filename    | Nama file yang ingin diakses.            |
| 'style.css' | File yang berada di dalam folder static. |

File harus disimpan pada lokasi:

```text
static/style.css
```

### 4\. Menggunakan Static Files dalam HTML

Fungsi `url_for()` dapat digunakan dalam template Jinja untuk memanggil file CSS, JavaScript, maupun gambar.

Contoh struktur proyek:

```text
myproject/
├── app.py
├── static/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   └── script.js
│   └── images/
│       └── logo.png
└── templates/
    └── index.html
```

File `app.py`:

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    return render_template('index.html')
```

File `templates/index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Flask Static Files</title>

    <link
        rel="stylesheet"
        href="{{ url_for('static', filename='css/style.css') }}"
    >
</head>
<body>
    <h1>Hello, Flask!</h1>

    <img
        src="{{ url_for('static', filename='images/logo.png') }}"
        alt="Logo"
    >

    <script src="{{ url_for('static', filename='js/script.js') }}"></script>
</body>
</html>
```

File `static/css/style.css`:

```css
body {
    font-family: Arial, sans-serif;
    background-color: #f5f5f5;
}

h1 {
    color: blue;
}
```

File `static/js/script.js`:

```javascript
console.log("Flask static files loaded!");
```

Pada contoh tersebut:

* CSS digunakan untuk mengatur tampilan halaman.

* JavaScript digunakan untuk menjalankan kode pada browser.

* Gambar ditampilkan menggunakan URL yang dihasilkan Flask.

### 5\. Ringkasan

| Komponen     | Fungsi                                                                 |
| ------------ | ---------------------------------------------------------------------- |
| Static Files | File yang digunakan untuk mendukung tampilan dan perilaku halaman web. |
| static/      | Direktori penyimpanan file statis.                                     |
| /static      | URL dasar untuk mengakses file statis.                                 |
| url_for()    | Menghasilkan URL berdasarkan endpoint.                                 |
| 'static'     | Endpoint khusus untuk file statis.                                     |
| filename     | Menentukan file yang akan diakses.                                     |
| style.css    | File untuk mengatur tampilan halaman.                                  |
| script.js    | File untuk mengatur interaksi halaman.                                 |

### 6\. Referensi

* [Flask Documentation - Static Files](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com#static-files)

* Versi dokumentasi: Flask 3.1.x

Flask Documentation (3.1.x)
