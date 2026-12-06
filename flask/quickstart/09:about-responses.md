### Flask Quickstart: About Responses

Setiap view function di Flask harus mengembalikan sebuah nilai yang nantinya digunakan sebagai HTTP response.

Flask secara otomatis mengubah nilai yang dikembalikan oleh view function menjadi sebuah response object.

Response object berisi informasi yang dikirimkan server kepada client, seperti:

* Response body: isi atau konten yang dikirimkan.

* Status code: kode status HTTP.

* Headers: informasi tambahan pada response.

* MIME type: jenis konten yang dikirimkan.

### 1\. Konversi Return Value Menjadi Response Object

Flask memiliki aturan untuk mengubah nilai return dari view function menjadi response object.

Berikut urutan konversinya:

| Return Value            | Hasil Konversi                                                                          |
| ----------------------- | --------------------------------------------------------------------------------------- |
| Response object         | Langsung dikembalikan sebagai response                                                  |
| string                  | Dibuat menjadi response dengan string sebagai response body                             |
| iterator atau generator | Diproses sebagai streaming response jika menghasilkan string atau bytes                 |
| dict atau list          | Dibuat menjadi JSON response menggunakan jsonify()                                      |
| tuple                   | Digunakan untuk memberikan informasi tambahan seperti status code dan headers           |
| WSGI application        | Jika tidak cocok dengan aturan sebelumnya, Flask menganggapnya sebagai WSGI application |

### A. Mengembalikan String

Jika view function mengembalikan string, Flask akan membuat response object secara otomatis.

```python
@app.route('/')
def index():
    return 'Hello, World!'
```

Secara default, response yang dihasilkan memiliki:

| Properti      | Nilai         |
| ------------- | ------------- |
| Response body | Hello, World! |
| Status code   | 200 OK        |
| MIME type     | text/html     |

### B. Mengembalikan Response Object

Jika view function mengembalikan response object dengan tipe yang sesuai, Flask akan langsung menggunakannya.

```python
from flask import make_response

@app.route('/')
def index():
    response = make_response('Hello, World!')
    return response
```

`make_response()` digunakan untuk membuat response object secara eksplisit.

### C. Mengembalikan Iterator atau Generator

Jika view function mengembalikan iterator atau generator yang menghasilkan string atau bytes, Flask akan memperlakukannya sebagai streaming response.

Streaming response memungkinkan konten dikirim secara bertahap, bukan harus dikumpulkan seluruhnya sebelum dikirimkan.

```python
@app.route('/stream')
def stream():
    def generate():
        yield 'Hello '
        yield 'World!'

    return generate()
```

Pada contoh tersebut, generator menghasilkan konten secara bertahap menggunakan `yield`.

### D. Mengembalikan Dictionary atau List

Jika view function mengembalikan `dict` atau `list`, Flask secara otomatis menggunakan `jsonify()` untuk menghasilkan JSON response.

```python
@app.route('/me')
def me_api():
    user = get_current_user()

    return {
        "username": user.username,
        "theme": user.theme,
        "image": url_for(
            "user_image",
            filename=user.image
        ),
    }
```

Contoh lainnya:

```python
@app.route('/users')
def users_api():
    users = get_all_users()

    return [user.to_json() for user in users]
```

Kedua contoh tersebut menghasilkan JSON response.

Pengembalian `dict` atau `list` merupakan cara singkat untuk menggunakan `jsonify()`.

Namun, semua data di dalamnya harus dapat diserialisasi menjadi JSON.

Untuk tipe data kompleks, seperti database model, gunakan library serialisasi untuk mengubahnya menjadi tipe data JSON yang valid.

### E. Mengembalikan Tuple

Flask memungkinkan view function mengembalikan tuple untuk memberikan informasi tambahan pada response.

Terdapat tiga bentuk tuple yang didukung:

```python
(response, status)
```

```python
(response, headers)
```

```python
(response, status, headers)
```

Contoh:

```python
@app.route('/')
def index():
    return 'Created', 201
```

Response tersebut memiliki status code `201`.

Contoh menggunakan headers:

```python
@app.route('/')
def index():
    return 'Hello', {
        'X-App-Name': 'Flask App'
    }
```

Contoh menggabungkan status code dan headers:

```python
@app.route('/')
def index():
    return 'Created', 201, {
        'X-App-Name': 'Flask App'
    }
```

Penjelasan:

* `response`: isi response yang dikirimkan.

* `status`: menggantikan status code default.

* `headers`: daftar atau dictionary berisi informasi tambahan pada response.

### 2\. Menggunakan make_response()

Jika ingin mengakses atau memodifikasi response object secara langsung di dalam view function, gunakan `make_response()`.

Misalnya, terdapat error handler berikut:

```python
from flask import render_template

@app.errorhandler(404)
def not_found(error):
    return render_template('error.html'), 404
```

Contoh tersebut mengembalikan template `error.html` dengan status code `404`.

Jika ingin memodifikasi headers pada response, bungkus nilai return menggunakan `make_response()`.

```python
from flask import make_response, render_template

@app.errorhandler(404)
def not_found(error):
    response = make_response(
        render_template('error.html'),
        404
    )

    response.headers['X-Something'] = 'A value'

    return response
```

Penjelasan:

* `render_template()` menghasilkan halaman HTML.

* `make_response()` membuat response object dengan status code `404`.

* `response.headers` digunakan untuk mengakses headers.

* `response.headers['X-Something']` menambahkan custom header.

* `return response` mengembalikan response object kepada client.

### 3\. APIs with JSON

JSON merupakan format data yang umum digunakan ketika membuat API.

Flask mempermudah pembuatan API karena view function dapat langsung mengembalikan `dict` atau `list`.

Contoh API yang mengembalikan informasi pengguna:

```python
@app.route('/me')
def me_api():
    user = get_current_user()

    return {
        "username": user.username,
        "theme": user.theme,
        "image": url_for(
            "user_image",
            filename=user.image
        ),
    }
```

Contoh API yang mengembalikan daftar pengguna:

```python
@app.route('/users')
def users_api():
    users = get_all_users()

    return [user.to_json() for user in users]
```

Flask secara otomatis mengubah data tersebut menjadi JSON response.

Perilaku ini setara dengan memberikan data kepada fungsi `jsonify()`.

Contoh penggunaan `jsonify()` secara eksplisit:

```python
from flask import jsonify

@app.route('/api/user')
def user_api():
    return jsonify({
        "username": "sk",
        "role": "admin"
    })
```

Hasil JSON:

```json
{
    "username": "sk",
    "role": "admin"
}
```

### Serialisasi Data Kompleks

Tidak semua tipe data Python dapat langsung diserialisasi menjadi JSON.

Contohnya:

* Database model.

* Objek Python khusus.

* Tipe data kompleks lainnya.

Untuk menangani tipe data tersebut, gunakan library serialisasi yang dapat mengubahnya menjadi tipe data JSON yang valid.

### Ringkasan

| Konsep             | Fungsi                                     |
| ------------------ | ------------------------------------------ |
| Response object    | Objek yang merepresentasikan HTTP response |
| make_response()    | Membuat response object secara eksplisit   |
| jsonify()          | Menghasilkan JSON response                 |
| response.headers   | Mengakses atau memodifikasi HTTP headers   |
| response body      | Konten yang dikirimkan server              |
| status code        | Menunjukkan hasil pemrosesan request       |
| MIME type          | Menentukan jenis konten response           |
| Streaming response | Mengirimkan konten secara bertahap         |

Inti pembelajaran:

* Flask mengubah return value dari view function menjadi response object secara otomatis.

* String menghasilkan response HTML dengan status code `200 OK`.

* `dict` dan `list` menghasilkan JSON response.

* Tuple dapat digunakan untuk menentukan status code dan headers.

* `make_response()` digunakan ketika perlu memodifikasi response object secara langsung.

* `jsonify()` digunakan untuk menghasilkan JSON response secara eksplisit.

Flask Documentation (3.1.x)
