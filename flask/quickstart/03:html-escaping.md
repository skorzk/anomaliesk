### Flask Quickstart: HTML Escaping

Ketika Flask mengembalikan HTML sebagai respons (tipe respons default), nilai yang berasal dari pengguna harus melalui proses HTML escaping untuk melindungi aplikasi dari serangan injeksi.

HTML escaping mengubah karakter khusus HTML menjadi representasi teks sehingga browser tidak menafsirkannya sebagai kode HTML atau JavaScript.

### 1\. Mengapa HTML Escaping Diperlukan?

Bayangkan aplikasi Flask menerima input dari pengguna dan langsung memasukkannya ke dalam respons HTML.

Contoh kode yang tidak aman:

```python
from flask import request

@app.route("/hello")
def hello():
    name = request.args.get("name", "Flask")
    return f"Hello, {name}!"
```

Pengguna dapat mengakses URL berikut:

```text
/hello?name=<script>alert("bad")</script>
```

Karena input pengguna langsung dimasukkan ke dalam HTML, browser dapat menafsirkan tag `<script>` sebagai kode JavaScript dan menjalankannya.

Hal ini dapat menyebabkan serangan Cross-Site Scripting (XSS).

### 2\. Menggunakan `escape()`

Flask menyediakan fungsi `escape()` melalui library `MarkupSafe` untuk melakukan HTML escaping secara manual.

Contoh implementasi:

```python
from flask import request
from markupsafe import escape

@app.route("/hello")
def hello():
    name = request.args.get("name", "Flask")
    return f"Hello, {escape(name)}!"
```

Perhatikan perubahan berikut:

```python
from markupsafe import escape
```

Mengimpor fungsi `escape()` dari library `MarkupSafe`.

```python
escape(name)
```

Mengubah karakter khusus HTML pada input pengguna menjadi representasi yang aman.

### 3\. Hasil HTML Escaping

Misalnya pengguna mengirimkan input:

```html
<script>alert("bad")</script>
```

Tanpa escaping, browser dapat menafsirkan input tersebut sebagai elemen HTML dan menjalankan JavaScript.

Dengan escaping, karakter khusus akan diubah menjadi HTML entities.

| Karakter | Hasil Escaping |
| -------- | -------------- |
| <        | &lt;           |
| >        | &gt;           |
| &        | &amp;          |
| '        | &#39;          |
| "        | &#34;          |

Hasil escaping:

```html
&lt;script&gt;alert(&#34;bad&#34;)&lt;/script&gt;
```

Browser akan menampilkan input tersebut sebagai teks biasa, bukan menjalankan script.

### 4\. HTML Templates dan Jinja

Flask menyediakan template engine bernama Jinja untuk menghasilkan HTML.

Jinja secara otomatis melakukan HTML escaping pada variabel yang ditampilkan melalui template HTML.

Contoh:

```python
from flask import render_template

@app.route("/hello")
def hello():
    name = request.args.get("name", "Flask")
    return render_template("hello.html", name=name)
```

File `templates/hello.html`:

```html
<!doctype html>
<title>Hello from Flask</title>

<h1>Hello {{ name }}!</h1>
```

Jika variabel `name` berisi HTML, Jinja akan melakukan escaping secara otomatis.

Dengan demikian, developer tidak perlu memanggil `escape()` secara manual untuk setiap variabel yang ditampilkan dalam template HTML dengan autoescaping aktif.

### 5\. Ringkasan

| Komponen           | Fungsi                                                                                     |
| ------------------ | ------------------------------------------------------------------------------------------ |
| HTML Escaping      | Mengubah karakter khusus HTML menjadi representasi teks yang aman.                         |
| escape()           | Melakukan HTML escaping secara manual.                                                     |
| MarkupSafe         | Library yang menyediakan fungsi keamanan untuk penanganan markup.                          |
| request.args       | Mengambil parameter dari URL.                                                              |
| Jinja              | Template engine yang digunakan Flask.                                                      |
| Automatic Escaping | Melakukan HTML escaping otomatis pada variabel template yang memenuhi aturan autoescaping. |
| XSS                | Serangan yang memungkinkan injeksi script ke halaman web.                                  |

Jangan memasukkan input pengguna yang tidak tepercaya langsung ke dalam HTML. Gunakan HTML escaping atau template engine dengan autoescaping aktif.

### 6\. Referensi

* [Flask Documentation - HTML Escaping](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com#html-escaping)

* [MarkupSafe Documentation](https://markupsafe.palletsprojects.com/?utm_source=chatgpt.com)

* [OWASP - Cross Site Scripting Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html?utm_source=chatgpt.com)

Sumber utama: Flask Documentation 3.1.x. Flask Documentation (3.1.x)
