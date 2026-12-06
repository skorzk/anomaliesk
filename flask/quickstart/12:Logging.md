### Logging

Logging adalah mekanisme untuk mencatat informasi, peringatan, dan kesalahan yang terjadi selama aplikasi berjalan.

Flask menyediakan logger yang sudah dikonfigurasi secara otomatis melalui objek `app.logger`.

Logging berguna ketika aplikasi menerima data yang tidak sesuai, mengalami kesalahan, atau menemukan aktivitas yang mencurigakan.

### 1\. Mengapa Logging Dibutuhkan?

Misalnya, aplikasi menerima HTTP request dengan format yang tidak valid.

Penyebabnya bisa berupa:

* Pengguna mengubah data request secara manual.

* Kode JavaScript pada sisi client mengalami kesalahan.

* Data yang dikirim tidak sesuai dengan format yang diharapkan.

Dalam beberapa situasi, aplikasi cukup memberikan response `400 Bad Request`.

Namun, terkadang aplikasi tetap perlu melanjutkan proses sambil mencatat kejadian tersebut.

Di sinilah Logging digunakan.

### 2\. Menggunakan Logger Flask

Flask menyediakan objek `app.logger` yang dapat digunakan langsung tanpa konfigurasi tambahan.

Contoh:

```python
app.logger.debug('A value for debugging')

app.logger.warning('A warning occurred (%d apples)', 42)

app.logger.error('An error occurred')
```

Penjelasan:

* `app.logger`: objek logger yang disediakan Flask.

* `debug()`: mencatat informasi untuk kebutuhan debugging.

* `warning()`: mencatat kondisi yang berpotensi menjadi masalah.

* `error()`: mencatat kesalahan yang terjadi pada aplikasi.

### 3\. Tingkatan Logging

Flask menggunakan sistem logging standar Python (`logging`).

Berikut tingkatan logging yang tersedia:

| Level    | Fungsi                                          |
| -------- | ----------------------------------------------- |
| DEBUG    | Informasi detail untuk debugging                |
| INFO     | Informasi mengenai proses aplikasi              |
| WARNING  | Peringatan terhadap kondisi tertentu            |
| ERROR    | Kesalahan yang terjadi                          |
| CRITICAL | Kesalahan serius yang dapat mengganggu aplikasi |

Urutan tingkat keparahan:

```text
DEBUG
  ↓
INFO
  ↓
WARNING
  ↓
ERROR
  ↓
CRITICAL
```

### 4\. Contoh Penggunaan Logging

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def index():
    app.logger.info('Homepage accessed')
    return 'Hello, World!'

@app.route('/error')
def error():
    app.logger.error('An error occurred')
    return 'Something went wrong', 500
```

Penjelasan:

* Ketika pengguna mengakses `/`, aplikasi mencatat informasi menggunakan `info()`.

* Ketika pengguna mengakses `/error`, aplikasi mencatat kesalahan menggunakan `error()`.

* Pesan logging dapat digunakan untuk membantu memantau aktivitas aplikasi.

### 5\. Hubungan Flask Logging dengan Python Logging

`app.logger` merupakan objek logger standar Python.

Artinya, dokumentasi resmi Python tentang modul `logging` juga berlaku untuk Flask.

Dokumentasi lanjutan:

[Python Logging Documentation](https://docs.python.org/3/library/logging.html?utm_source=chatgpt.com)

### Konsep Penting

| Komponen   | Fungsi                       |
| ---------- | ---------------------------- |
| app.logger | Mengakses logger Flask       |
| debug()    | Mencatat informasi debugging |
| info()     | Mencatat informasi aktivitas |
| warning()  | Mencatat peringatan          |
| error()    | Mencatat kesalahan           |
| critical() | Mencatat kesalahan kritis    |

Inti pembelajaran: Logging membantu developer memantau aktivitas aplikasi dan mengetahui kesalahan yang terjadi tanpa harus selalu memeriksa kode secara manual.

Referensi: [Flask Documentation – Logging](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com)
