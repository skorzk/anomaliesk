### Deploying to a Web Server

### 1\. Pengertian

Deploying to a Web Server adalah proses menempatkan aplikasi Flask pada server agar dapat diakses oleh pengguna melalui jaringan, termasuk internet.

Selama proses pengembangan, Flask biasanya dijalankan menggunakan development server:

```bash
flask --app hello run
```

Server tersebut cocok untuk pengujian dan pengembangan lokal, tetapi tidak ditujukan untuk penggunaan production.

### 2\. Development Server vs Production Server

Keduanya memiliki tujuan berbeda.

| Aspek               | Development Server               | Production Server                               |
| ------------------- | -------------------------------- | ----------------------------------------------- |
| Tujuan              | Pengembangan dan pengujian       | Menjalankan aplikasi sebenarnya                 |
| Penggunaan          | Lokal                            | Server deployment                               |
| Debugger            | Dapat diaktifkan                 | Tidak boleh diaktifkan                          |
| Keamanan            | Tidak ditujukan untuk production | Dikonfigurasi untuk production                  |
| Pengelolaan request | Untuk kebutuhan development      | Menggunakan server yang sesuai untuk production |

### 3\. Mengapa Tidak Menggunakan Development Server?

Flask menyediakan development server bawaan agar pengembang dapat menjalankan aplikasi dengan mudah.

Namun, server ini memiliki keterbatasan untuk production.

Beberapa alasannya:

* Tidak dirancang untuk kebutuhan deployment production.

* Tidak ditujukan untuk menangani beban aplikasi production.

* Debugger dapat memungkinkan eksekusi kode Python melalui browser.

* Tidak menyediakan konfigurasi deployment production secara lengkap.

Karena itu, jangan menjalankan development server atau debugger dalam lingkungan production.

### 4\. Menggunakan Production Server

Untuk menjalankan aplikasi Flask di production, gunakan server yang mendukung WSGI.

Contoh teknologi yang dapat digunakan:

* Gunicorn

* Waitress

* uWSGI

* mod_wsgi

Server tersebut bertugas menjalankan aplikasi Flask melalui antarmuka WSGI.

Gambaran arsitekturnya:

Client / Browser

Pengguna mengakses aplikasi

Web Server / Reverse Proxy

Contoh: Nginx

WSGI Server

Contoh: Gunicorn

Flask Application

Routing, view functions, dan business logic

Alur sederhananya:

* Pengguna mengirim HTTP request.

* Nginx menerima request.

* Nginx meneruskan request ke WSGI Server.

* WSGI Server menjalankan aplikasi Flask.

* Flask memproses request dan menghasilkan response.

* Response dikirim kembali kepada pengguna.

### 5\. Contoh Menjalankan Flask dengan Gunicorn

Instal Gunicorn:

```bash
pip install gunicorn
```

Misalnya struktur proyek:

```text
my-project/
├── app.py
└── requirements.txt
```

Isi `app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def index():
    return "Hello, Production!"
```

Jalankan menggunakan Gunicorn:

```bash
gunicorn -w 4 app:app
```

Penjelasan:

| Bagian   | Fungsi                                |
| -------- | ------------------------------------- |
| gunicorn | Menjalankan WSGI server               |
| -w 4     | Menggunakan 4 worker process          |
| app:app  | Mengambil objek app dari modul app.py |

### 6\. Kesimpulan

Deploying to a Web Server merupakan tahap menjalankan aplikasi Flask pada lingkungan production.

Hal penting yang perlu dipahami:

| Komponen           | Fungsi                                               |
| ------------------ | ---------------------------------------------------- |
| Development Server | Menjalankan aplikasi selama pengembangan             |
| Production Server  | Menjalankan aplikasi dalam lingkungan production     |
| WSGI               | Standar komunikasi antara server dan aplikasi Python |
| Gunicorn           | WSGI server untuk menjalankan aplikasi Flask         |
| Nginx              | Web server dan reverse proxy                         |
| Flask              | Aplikasi yang menangani logika web                   |

Inti: Development server digunakan untuk belajar dan menguji aplikasi, sedangkan production deployment membutuhkan server yang memang dirancang untuk menjalankan aplikasi web secara nyata.

Sumber: [Flask Documentation – Deploying to a Web Server](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com) · [Deploying to Production](https://flask.palletsprojects.com/en/stable/deploying/?utm_source=chatgpt.com)
