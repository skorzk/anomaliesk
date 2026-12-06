### Flask Quickstart: Mengakses Data Request

Dalam aplikasi web, server perlu memproses data yang dikirimkan oleh client (browser). Di Flask, informasi request tersedia melalui objek global `request`.

Objek ini memungkinkan aplikasi mengakses berbagai informasi, seperti:

* HTTP method yang digunakan.

* Data dari form.

* Parameter URL.

* File yang diunggah.

* Cookies yang dikirimkan browser.

### 1\. Context Locals

Flask menyediakan beberapa objek global, tetapi objek tersebut bukan global biasa. Objek-objek tersebut merupakan proxy yang mengarah ke objek lokal berdasarkan konteks tertentu.

Sebagai contoh, ketika sebuah request diterima:

* Web server menerima request dari client.

* Server menentukan thread atau konteks yang akan menangani request tersebut.

* Flask mengikat aplikasi dan lingkungan WSGI ke konteks yang sedang aktif.

* Objek seperti `request` mengakses data sesuai konteks tersebut.

Mekanisme ini memungkinkan Flask menangani beberapa request secara bersamaan tanpa mencampurkan data antar-request.

Dalam penggunaan normal, mekanisme ini tidak perlu terlalu diperhatikan. Namun, hal ini penting ketika melakukan unit testing karena kode yang menggunakan `request` membutuhkan konteks request yang aktif.

### Menggunakan `test_request_context()`

Flask menyediakan `test_request_context()` untuk membuat konteks request ketika melakukan pengujian.

```python
from flask import request

with app.test_request_context('/hello', method='POST'):
    assert request.path == '/hello'
    assert request.method == 'POST'
```

Selama blok `with` berjalan, Flask menganggap aplikasi sedang menangani request ke `/hello` menggunakan method `POST`.

Alternatif lainnya adalah menggunakan `request_context()` dengan memberikan lingkungan WSGI secara langsung.

```python
with app.request_context(environ):
    assert request.method == 'POST'
```

### 2\. Request Object

Untuk mengakses objek request, impor `request` dari modul `flask`.

```python
from flask import request
```

Beberapa atribut yang umum digunakan:

| Atribut         | Fungsi                                   |
| --------------- | ---------------------------------------- |
| request.method  | Mengakses HTTP method yang digunakan     |
| request.form    | Mengakses data yang dikirim melalui form |
| request.args    | Mengakses parameter URL                  |
| request.files   | Mengakses file yang diunggah             |
| request.cookies | Mengakses cookies dari client            |

### Mengakses HTTP Method dan Form Data

Atribut `request.method` digunakan untuk mengetahui HTTP method yang sedang digunakan.

Untuk mengambil data dari form yang dikirim menggunakan method `POST` atau `PUT`, gunakan `request.form`.

Contoh:

```python
@app.route('/login', methods=['POST', 'GET'])
def login():
    error = None

    if request.method == 'POST':
        if valid_login(
            request.form['username'],
            request.form['password']
        ):
            return log_the_user_in(request.form['username'])
        else:
            error = 'Invalid username/password'

    # Kode berikut dijalankan jika method GET
    # atau kredensial yang diberikan tidak valid.
    return render_template('login.html', error=error)
```

Pada contoh tersebut:

* Route `/login` menerima request `GET` dan `POST`.

* Jika method yang digunakan adalah `POST`, aplikasi mengambil data username dan password.

* Fungsi `valid_login()` memeriksa kredensial.

* Jika valid, pengguna akan masuk ke aplikasi.

* Jika tidak valid, halaman login ditampilkan kembali dengan pesan kesalahan.

Bagaimana jika key tidak ditemukan di `request.form`?

Flask akan menghasilkan exception `KeyError`.

Exception tersebut dapat ditangani seperti `KeyError` biasa. Jika tidak ditangani, Flask akan menampilkan halaman HTTP `400 Bad Request`.

### Mengakses Parameter URL

Parameter URL merupakan data yang dikirim melalui query string.

Contoh URL:

```text
/search?key=python
```

Untuk mengakses parameter tersebut, gunakan atribut `request.args`.

```python
searchword = request.args.get('key', '')
```

Penjelasan:

* `request.args` mengambil parameter dari URL.

* `.get('key', '')` mengambil nilai parameter bernama `key`.

* Jika parameter tidak ditemukan, nilai default berupa string kosong (`''`) akan digunakan.

Penggunaan `.get()` lebih disarankan daripada mengakses parameter secara langsung karena pengguna dapat mengubah URL secara manual.

Contoh:

```python
# Lebih aman untuk parameter yang mungkin tidak tersedia
searchword = request.args.get('key', '')

# Dapat menghasilkan KeyError jika parameter tidak tersedia
searchword = request.args['key']
```

### 3\. File Uploads

Flask menyediakan mekanisme untuk menangani file yang diunggah melalui form HTML.

Agar browser dapat mengirimkan file, form harus menggunakan atribut:

```html
enctype="multipart/form-data"
```

Contoh form:

```html
<form method="POST" enctype="multipart/form-data">
    <input type="file" name="the_file">
    <button type="submit">Upload</button>
</form>
```

### Mengakses File yang Diunggah

File yang dikirimkan client dapat diakses melalui atribut `request.files`.

```python
from flask import request

@app.route('/upload', methods=['GET', 'POST'])
def upload_file():
    if request.method == 'POST':
        f = request.files['the_file']
        f.save('/var/www/uploads/uploaded_file.txt')

    ...
```

Penjelasan:

* `request.files` berisi file yang dikirimkan melalui request.

* `'the_file'` merupakan nama input file pada form HTML.

* `.save()` digunakan untuk menyimpan file ke filesystem server.

Objek file yang diunggah berperilaku seperti objek file Python biasa dan menyediakan method tambahan seperti `.save()`.

### Mengamankan Nama File

Nama file yang dikirimkan client dapat diakses melalui atribut `filename`.

Namun, nama file tersebut tidak boleh dipercaya begitu saja karena pengguna dapat memanipulasinya.

Gunakan `secure_filename()` dari `werkzeug.utils` sebelum menggunakan nama file dari client untuk menyimpan file di server.

```python
from werkzeug.utils import secure_filename

@app.route('/upload', methods=['GET', 'POST'])
def upload_file():
    if request.method == 'POST':
        file = request.files['the_file']

        file.save(
            f"/var/www/uploads/{secure_filename(file.filename)}"
        )

    ...
```

`secure_filename()` membantu membersihkan nama file agar lebih aman digunakan sebagai nama file pada filesystem.

### 4\. Cookies

Cookies merupakan data kecil yang dikirimkan browser kepada server melalui request.

Flask menyediakan atribut `request.cookies` untuk membaca cookies dan method `set_cookie()` pada response object untuk menyimpan cookies.

### Membaca Cookies

```python
from flask import request

@app.route('/')
def index():
    username = request.cookies.get('username')

    # Gunakan cookies.get(key), bukan cookies[key],
    # agar tidak menghasilkan KeyError jika cookie tidak tersedia.
```

`request.cookies` berbentuk dictionary yang berisi cookies yang dikirimkan oleh client.

Penggunaan `.get()` membantu menghindari `KeyError` ketika cookie tidak ditemukan.

### Menyimpan Cookies

Untuk menyimpan cookies, gunakan `set_cookie()` pada response object.

```python
from flask import make_response

@app.route('/')
def index():
    resp = make_response(render_template(...))
    resp.set_cookie('username', 'the username')

    return resp
```

Penjelasan:

* `make_response()` membuat response object.

* `set_cookie()` menambahkan cookie ke response.

* `return resp` mengirimkan response beserta cookie kepada browser.

Cookies disimpan melalui response object. Flask biasanya mengubah nilai yang dikembalikan oleh view function menjadi response object secara otomatis.

Jika ingin mengubah response secara langsung, gunakan `make_response()`.

Catatan: Jika ingin mengelola sesi pengguna, gunakan `session` milik Flask daripada mengelola cookies secara langsung. `session` menyediakan lapisan keamanan tambahan di atas cookies.

Lihat juga dokumentasi [Deferred Request Callbacks](https://flask.palletsprojects.com/en/stable/patterns/deferredcallbacks/?utm_source=chatgpt.com) dan [About Responses](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com#about-responses).

### Ringkasan

| Konsep                 | Fungsi                                     |
| ---------------------- | ------------------------------------------ |
| request                | Mengakses informasi request dari client    |
| test_request_context() | Membuat konteks request untuk pengujian    |
| request.method         | Mengakses HTTP method                      |
| request.form           | Mengambil data dari form                   |
| request.args           | Mengambil parameter URL                    |
| request.files          | Mengakses file yang diunggah               |
| secure_filename()      | Membersihkan nama file dari client         |
| request.cookies        | Membaca cookies                            |
| make_response()        | Membuat response object                    |
| set_cookie()           | Menambahkan cookie ke response             |
| session                | Menyimpan informasi pengguna antar-request |

Inti pembelajaran: Objek `request` merupakan bagian penting dalam Flask karena menjadi pintu masuk untuk memproses data yang dikirimkan client kepada server.

Flask Documentation (3.1.x)
