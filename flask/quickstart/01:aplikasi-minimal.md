### Flask Quickstart: Aplikasi Minimal

Aplikasi Flask paling sederhana memiliki struktur seperti berikut:

### 1\. Membuat Aplikasi Flask

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"
```

### 2\. Penjelasan Kode

* Mengimpor Flask

    ```python
    from flask import Flask
    ```

    Mengimpor class `Flask` dari modul Flask. Instance dari class ini akan menjadi aplikasi WSGI (Web Server Gateway Interface) yang digunakan oleh server untuk menjalankan aplikasi.

* Membuat instance aplikasi

    ```python
    app = Flask(__name__)
    ```

    Membuat instance dari class `Flask`.

    Argumen pertama adalah nama modul atau package aplikasi. `__name__` merupakan cara praktis untuk memperoleh nama tersebut dan sesuai untuk sebagian besar kasus.

    Flask menggunakan informasi ini untuk mengetahui lokasi sumber daya aplikasi, seperti:

    * Templates

    * Static files

* Menentukan URL menggunakan decorator `route()`

    ```python
    @app.route("/")
    ```

    Decorator `route()` memberi tahu Flask URL mana yang akan menjalankan fungsi tertentu.

    Dalam contoh ini, fungsi `hello_world()` akan dijalankan ketika pengguna mengakses URL `/`.

* Mengembalikan respons

    ```python
    def hello_world():
        return "<p>Hello, World!</p>"
    ```

    Fungsi mengembalikan pesan yang akan ditampilkan pada browser pengguna.

    Secara default, Flask menggunakan tipe konten HTML. Karena itu, string HTML yang dikembalikan akan dirender oleh browser.

### 3\. Menyimpan File Aplikasi

Simpan kode tersebut dengan nama file seperti:

```text
hello.py
```

Jangan memberi nama file aplikasi `flask.py`, karena nama tersebut akan bertabrakan dengan modul Flask itu sendiri.

### 4\. Menjalankan Aplikasi

Untuk menjalankan aplikasi, gunakan perintah `flask` atau `python -m flask`.

Flask perlu mengetahui lokasi aplikasi melalui opsi `--app`.

```bash
flask --app hello run
```

Contoh output:

```text
 * Serving Flask app 'hello'
 * Running on http://127.0.0.1:5000 (Press CTRL+C to quit)
```

Buka alamat berikut melalui browser:

```text
http://127.0.0.1:5000/
```

Hasil yang ditampilkan:

```html
Hello, World!
```

### 5\. Application Discovery Behavior

Flask menyediakan cara singkat untuk menemukan aplikasi secara otomatis.

Jika nama file aplikasi adalah:

* `app.py`

* `wsgi.py`

Kamu tidak perlu menggunakan opsi `--app` ketika menjalankan perintah Flask.

### 6\. Development Server

Perintah `flask run` menjalankan server bawaan Flask.

Server ini cukup untuk kebutuhan pengujian dan pengembangan, tetapi tidak direkomendasikan untuk lingkungan produksi (production).

Untuk aplikasi yang akan digunakan secara nyata, gunakan server dan metode deployment yang sesuai.

### 7\. Externally Visible Server

Secara default, server Flask hanya dapat diakses dari komputer tempat server dijalankan.

Server tidak dapat diakses oleh komputer lain dalam jaringan.

Hal ini merupakan perilaku yang disengaja karena ketika debug mode aktif, pengguna aplikasi dapat menjalankan kode Python pada komputer tempat server berjalan.

Jika debugger dinonaktifkan atau kamu mempercayai pengguna dalam jaringan, server dapat dibuat tersedia melalui jaringan dengan menambahkan opsi `--host=0.0.0.0`.

```bash
flask run --host=0.0.0.0
```

Opsi tersebut memberi tahu sistem operasi agar server mendengarkan koneksi melalui seluruh alamat IP yang tersedia.

### Ringkasan

| Komponen                | Fungsi                                         |
| ----------------------- | ---------------------------------------------- |
| from flask import Flask | Mengimpor class Flask.                         |
| Flask(__name__)         | Membuat instance aplikasi Flask.               |
| app                     | Menyimpan instance aplikasi.                   |
| @app.route("/")         | Menghubungkan URL dengan fungsi.               |
| hello_world()           | Fungsi yang dijalankan ketika URL diakses.     |
| return                  | Mengembalikan respons kepada browser.          |
| flask --app hello run   | Menjalankan aplikasi Flask.                    |
| --host=0.0.0.0          | Membuat server dapat diakses melalui jaringan. |

### Referensi

* [Flask Documentation - Quickstart](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com#a-minimal-application)

* Versi dokumentasi: Flask 3.1.x

Flask Documentation (3.1.x)
