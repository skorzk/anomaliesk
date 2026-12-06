### Mengintegrasikan WSGI Middleware

### 1\. Pengertian

WSGI Middleware adalah komponen perantara yang digunakan untuk memproses atau memodifikasi aplikasi WSGI sebelum permintaan diteruskan ke aplikasi Flask.

Middleware berada di antara server WSGI dan aplikasi Flask.

Beberapa kegunaannya:

* Memproses HTTP request sebelum mencapai Flask.

* Memodifikasi HTTP response sebelum dikirim ke client.

* Menangani konfigurasi proxy.

* Menambahkan lapisan pemrosesan pada aplikasi.

### 2\. Mengintegrasikan Middleware ke Flask

Untuk menambahkan WSGI Middleware ke aplikasi Flask, bungkus atribut `wsgi_app` menggunakan middleware yang ingin digunakan.

Contoh menggunakan `ProxyFix` dari Werkzeug:

```python
from werkzeug.middleware.proxy_fix import ProxyFix

app.wsgi_app = ProxyFix(app.wsgi_app)
```

`ProxyFix` digunakan ketika aplikasi Flask berjalan di belakang reverse proxy seperti Nginx.

### 3\. Mengapa Menggunakan `app.wsgi_app`?

Flask memiliki atribut `wsgi_app` yang berfungsi sebagai aplikasi WSGI sebenarnya.

Perhatikan perbedaan berikut:

```python
app.wsgi_app = ProxyFix(app.wsgi_app)
```

Middleware membungkus aplikasi WSGI tanpa mengganti objek utama Flask.

Dengan demikian:

* `app` tetap menunjuk ke aplikasi Flask.

* `app.wsgi_app` menunjuk ke aplikasi WSGI yang telah dibungkus middleware.

* Kita tetap bisa menggunakan dan mengonfigurasi objek `app` secara langsung.

### 4\. Contoh Implementasi Lengkap

```python
from flask import Flask
from werkzeug.middleware.proxy_fix import ProxyFix

app = Flask(__name__)

# Mengintegrasikan WSGI Middleware
app.wsgi_app = ProxyFix(app.wsgi_app)

@app.route("/")
def index():
    return "Hello, Flask!"

if __name__ == "__main__":
    app.run()
```

### 5\. Kesimpulan

WSGI Middleware memungkinkan kita menambahkan lapisan pemrosesan pada aplikasi Flask.

Hal penting yang perlu dipahami:

| Komponen     | Fungsi                                                      |
| ------------ | ----------------------------------------------------------- |
| WSGI         | Standar antarmuka antara server web dan aplikasi Python     |
| Middleware   | Lapisan perantara untuk memproses request dan response      |
| app.wsgi_app | Aplikasi WSGI milik Flask                                   |
| ProxyFix     | Middleware untuk menangani informasi proxy tepercaya        |
| Nginx        | Salah satu reverse proxy yang dapat digunakan bersama Flask |

Inti: Gunakan `app.wsgi_app` untuk membungkus aplikasi Flask dengan middleware tanpa mengganti objek aplikasi Flask itu sendiri.

Sumber: [Flask Documentation – Hooking in WSGI Middleware](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com)
