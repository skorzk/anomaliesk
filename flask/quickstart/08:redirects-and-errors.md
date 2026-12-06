### Flask Quickstart: Redirects dan Errors

Flask menyediakan beberapa fungsi untuk mengarahkan pengguna ke halaman lain dan menangani kesalahan dalam aplikasi.

Dua fungsi utama yang digunakan adalah:

* `redirect()` untuk mengarahkan pengguna ke endpoint lain.

* `abort()` untuk menghentikan request dan menghasilkan HTTP error.

### 1\. Redirects

Untuk mengarahkan pengguna ke endpoint lain, gunakan fungsi `redirect()`.

Biasanya, `redirect()` dikombinasikan dengan `url_for()` agar URL dibuat berdasarkan nama fungsi, bukan ditulis secara langsung.

```python
from flask import abort, redirect, url_for

@app.route('/')
def index():
    return redirect(url_for('login'))

@app.route('/login')
def login():
    abort(401)
    this_is_never_executed()
```

Penjelasan:

* Ketika pengguna mengakses `/`, fungsi `index()` dijalankan.

* `url_for('login')` menghasilkan URL berdasarkan endpoint `login`.

* `redirect()` mengarahkan pengguna ke URL tersebut.

* Ketika pengguna mengakses `/login`, fungsi `login()` dijalankan.

* `abort(401)` menghentikan request dan menghasilkan error HTTP `401`.

Contoh tersebut sengaja dibuat tidak praktis karena pengguna diarahkan dari halaman utama ke halaman yang tidak dapat diakses. Namun, contoh ini memperlihatkan cara kerja kedua fungsi tersebut.

### Fungsi yang Digunakan

| Fungsi     | Kegunaan                                    |
| ---------- | ------------------------------------------- |
| redirect() | Mengarahkan pengguna ke URL lain            |
| url_for()  | Membuat URL berdasarkan nama endpoint       |
| abort()    | Menghentikan request dengan kode error HTTP |

### 2\. Errors

Secara default, Flask menampilkan halaman error sederhana berwarna hitam putih untuk setiap kode error.

Jika ingin membuat halaman error sendiri, gunakan decorator `errorhandler()`.

Contoh membuat halaman khusus untuk error `404 Not Found`:

```python
from flask import render_template

@app.errorhandler(404)
def page_not_found(error):
    return render_template('page_not_found.html'), 404
```

Penjelasan:

* `@app.errorhandler(404)` mendaftarkan fungsi sebagai penangan error HTTP `404`.

* `page_not_found(error)` merupakan fungsi yang akan dijalankan ketika error tersebut terjadi.

* `render_template()` menampilkan template `page_not_found.html`.

* `404` setelah pemanggilan `render_template()` menentukan HTTP status code response.

Mengapa status code `404` harus ditulis kembali?

Secara default, Flask menganggap response berhasil dengan status code `200 OK`.

Dengan mengembalikan:

```python
return render_template('page_not_found.html'), 404
```

Flask akan menampilkan halaman HTML sekaligus mengirimkan status code `404 Not Found` kepada client.

### 3\. Contoh Struktur File

Contoh sederhana struktur aplikasi yang memiliki halaman error khusus:

```text
my-flask-app/
├── app.py
└── templates/
    └── page_not_found.html
```

app.py

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route('/')
def index():
    return 'Home Page'

@app.errorhandler(404)
def page_not_found(error):
    return render_template('page_not_found.html'), 404
```

templates/page_not_found.html

```html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>404 - Halaman Tidak Ditemukan</title>
</head>
<body>
    <h1>404</h1>
    <p>Halaman yang kamu cari tidak ditemukan.</p>
    <a href="/">Kembali ke halaman utama</a>
</body>
</html>
```

Ketika pengguna mengakses URL yang tidak memiliki route, Flask akan menjalankan error handler `404` dan menampilkan template tersebut.

### Ringkasan

| Konsep         | Fungsi                                           |
| -------------- | ------------------------------------------------ |
| redirect()     | Mengarahkan pengguna ke URL lain                 |
| url_for()      | Membuat URL berdasarkan endpoint                 |
| abort()        | Menghentikan request dengan HTTP error           |
| errorhandler() | Mendaftarkan fungsi penangan error               |
| 404            | Menandakan halaman atau resource tidak ditemukan |
| 200 OK         | Menandakan request berhasil                      |

Inti pembelajaran:

* Gunakan `redirect()` untuk mengarahkan pengguna ke halaman lain.

* Gunakan `abort()` untuk menghentikan request ketika terjadi kondisi tertentu.

* Gunakan `errorhandler()` untuk membuat halaman error khusus.

* Pastikan status code yang dikembalikan sesuai dengan kondisi response.

Flask Documentation (3.1.x)
