### Flask Quickstart: Routing

Routing adalah mekanisme untuk menghubungkan URL dengan fungsi tertentu di dalam aplikasi Flask.

URL yang bermakna membantu pengguna mengingat alamat halaman dan mengaksesnya secara langsung.

### 1\. Dasar Routing

Flask menggunakan decorator `@app.route()` untuk menghubungkan URL dengan fungsi.

Contoh:

```python
@app.route('/')
def index():
    return 'Index Page'

@app.route('/hello')
def hello():
    return 'Hello, World'
```

Penjelasan:

* `@app.route('/')`: menghubungkan URL `/` dengan fungsi `index()`.

* `@app.route('/hello')`: menghubungkan URL `/hello` dengan fungsi `hello()`.

* `return`: mengembalikan respons kepada pengguna.

Ketika pengguna mengakses URL `/hello`, Flask menjalankan fungsi `hello()`.

### 2\. Variable Rules

Flask memungkinkan sebagian URL menggunakan variabel dinamis.

Variabel ditentukan dengan menuliskan nama variabel di dalam tanda kurung sudut `<variable_name>`.

Nilai variabel tersebut akan diteruskan ke fungsi sebagai keyword argument.

Contoh:

```python
from markupsafe import escape

@app.route('/user/<username>')
def show_user_profile(username):
    return f'User {escape(username)}'
```

Jika pengguna mengakses:

```text
/user/sk
```

Hasil:

```text
User sk
```

Pada contoh tersebut, `username` mengambil nilai dari bagian URL setelah `/user/`.

### 2.1 Menggunakan Converter

Flask menyediakan converter untuk menentukan tipe data yang diterima oleh variabel URL.

Sintaks:

```python
@app.route('/path/<converter:variable_name>')
```

Contoh:

```python
@app.route('/post/<int:post_id>')
def show_post(post_id):
    return f'Post {post_id}'
```

Jika pengguna mengakses:

```text
/post/123
```

Hasil:

```text
Post 123
```

Flask akan mengonversi nilai `post_id` menjadi integer sebelum meneruskannya ke fungsi.

### 2.2 Jenis Converter

| Converter | Fungsi                                    |
| --------- | ----------------------------------------- |
| string    | Default. Menerima teks apa pun kecuali /. |
| int       | Menerima bilangan bulat positif.          |
| float     | Menerima bilangan desimal positif.        |
| path      | Seperti string, tetapi juga menerima /.   |
| uuid      | Menerima string UUID.                     |

Contoh penggunaan beberapa converter:

```python
@app.route('/user/<username>')
def user(username):
    return f'User: {escape(username)}'

@app.route('/post/<int:post_id>')
def post(post_id):
    return f'Post ID: {post_id}'

@app.route('/price/<float:amount>')
def price(amount):
    return f'Price: {amount}'

@app.route('/path/<path:subpath>')
def show_path(subpath):
    return f'Path: {escape(subpath)}'
```

### 3\. Unique URLs / Redirection Behavior

Flask memiliki aturan khusus mengenai penggunaan trailing slash (`/`) pada URL.

Perbedaan penggunaan trailing slash menentukan URL kanonis (canonical URL) untuk suatu endpoint.

### 3.1 URL dengan Trailing Slash

```python
@app.route('/projects/')
def projects():
    return 'The project page'
```

URL kanonis:

```text
/projects/
```

Jika pengguna mengakses:

```text
/projects
```

Flask akan mengarahkan pengguna ke:

```text
/projects/
```

Perilaku ini mirip dengan direktori dalam sistem file.

### 3.2 URL tanpa Trailing Slash

```python
@app.route('/about')
def about():
    return 'The about page'
```

URL kanonis:

```text
/about
```

Jika pengguna mengakses:

```text
/about/
```

Flask akan menghasilkan error `404 Not Found`.

Perilaku ini mirip dengan nama file dalam sistem file.

### 3.3 Perbandingan

| Route      | URL yang benar | Perilaku               |
| ---------- | -------------- | ---------------------- |
| /projects/ | /projects/     | Berhasil               |
| /projects/ | /projects      | Redirect ke /projects/ |
| /about     | /about         | Berhasil               |
| /about     | /about/        | Error 404              |

Aturan ini membantu menjaga URL tetap konsisten sehingga mesin pencari tidak mengindeks beberapa URL untuk sumber daya yang sama.

### 4\. URL Building

Flask menyediakan fungsi `url_for()` untuk membuat URL berdasarkan nama fungsi atau endpoint.

Contoh:

```python
from flask import url_for

@app.route('/')
def index():
    return 'index'

@app.route('/login')
def login():
    return 'login'

@app.route('/user/<username>')
def profile(username):
    return f"{username}'s profile"
```

Menggunakan `url_for()`:

```python
with app.test_request_context():
    print(url_for('index'))
    print(url_for('login'))
    print(url_for('login', next='/'))
    print(url_for('profile', username='John Doe'))
```

Hasil:

```text
/
/login
/login?next=/
/user/John%20Doe
```

### 4.1 Mengapa Menggunakan `url_for()`?

Ada beberapa keuntungan menggunakan `url_for()` dibandingkan menulis URL secara langsung (hard-coding).

* Lebih deskriptif

    Nama fungsi menjelaskan tujuan URL yang dibuat.

* Mudah mengubah URL

    Jika URL berubah, cukup ubah route tanpa harus mencari dan mengganti semua URL yang ditulis secara manual.

* Menangani karakter khusus

    `url_for()` secara otomatis melakukan escaping terhadap karakter khusus.

* Menghasilkan absolute path

    URL yang dihasilkan menggunakan jalur absolut sehingga menghindari masalah relative path pada browser.

* Mendukung aplikasi di subpath

    Jika aplikasi ditempatkan di `/myapplication` dan bukan `/`, `url_for()` akan menyesuaikan URL yang dihasilkan.

### 4.2 Memahami `test_request_context()`

```python
with app.test_request_context():
    print(url_for('index'))
```

`test_request_context()` membuat Flask berperilaku seolah-olah sedang menangani sebuah request.

Fitur ini berguna ketika ingin menguji fungsi seperti `url_for()` melalui Python shell tanpa harus mengirim request HTTP sungguhan.

### 5\. HTTP Methods

Aplikasi web menggunakan berbagai HTTP methods untuk berkomunikasi dengan server.

Secara default, sebuah route Flask hanya menangani request `GET`.

Untuk menangani HTTP method lainnya, gunakan parameter `methods` pada decorator `route()`.

### 5.1 Menggunakan Parameter `methods`

```python
from flask import request

@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        return do_the_login()
    else:
        return show_the_login_form()
```

Penjelasan:

* `GET`: digunakan untuk menampilkan halaman login.

* `POST`: digunakan untuk memproses data login.

* `request.method`: digunakan untuk mengetahui HTTP method yang sedang digunakan.

Dengan pendekatan ini, beberapa HTTP methods dapat ditangani dalam satu fungsi.

### 5.2 Memisahkan HTTP Methods

Flask juga menyediakan decorator khusus untuk HTTP methods yang umum digunakan.

Contoh:

```python
@app.get('/login')
def login_get():
    return show_the_login_form()

@app.post('/login')
def login_post():
    return do_the_login()
```

Keuntungan pendekatan ini adalah setiap HTTP method memiliki fungsi tersendiri.

### 5.3 HTTP Methods Otomatis

Flask menyediakan beberapa perilaku otomatis:

* Jika `GET` tersedia, Flask juga otomatis mendukung `HEAD`.

* Flask otomatis menangani request `HEAD` sesuai aturan HTTP.

* `OPTIONS` juga diimplementasikan secara otomatis.

### 6\. Ringkasan

| Komponen               | Fungsi                                       |
| ---------------------- | -------------------------------------------- |
| @app.route()           | Menghubungkan URL dengan fungsi.             |
| <variable_name>        | Membuat bagian URL menjadi variabel dinamis. |
| string                 | Menerima teks tanpa /.                       |
| int                    | Menerima bilangan bulat positif.             |
| float                  | Menerima bilangan desimal positif.           |
| path                   | Menerima teks termasuk /.                    |
| uuid                   | Menerima string UUID.                        |
| Trailing Slash         | Menentukan URL kanonis suatu route.          |
| url_for()              | Membuat URL berdasarkan nama endpoint.       |
| test_request_context() | Membuat konteks request untuk pengujian.     |
| methods                | Menentukan HTTP methods yang diterima route. |
| @app.get()             | Menangani request GET.                       |
| @app.post()            | Menangani request POST.                      |
| request.method         | Mengakses HTTP method dari request.          |

### 7\. Referensi

* [Flask Documentation - Routing](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com#routing)

* Versi dokumentasi: Flask 3.1.x

Flask Documentation (3.1.x)
