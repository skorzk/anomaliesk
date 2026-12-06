### Message Flashing

Message Flashing adalah fitur Flask untuk menampilkan pesan sementara kepada pengguna setelah suatu proses dilakukan.

Contohnya:

* Menampilkan pesan berhasil setelah login.

* Menampilkan pesan error ketika login gagal.

* Menampilkan notifikasi setelah data berhasil disimpan.

* Menampilkan peringatan ketika pengguna mengirim form yang tidak valid.

Flashing biasanya digunakan bersama `redirect()` agar pesan dapat ditampilkan pada halaman tujuan setelah proses selesai.

### 1\. Menggunakan Flash Messages

Flask menyediakan fungsi `flash()` untuk menyimpan pesan sementara.

```python
from flask import Flask, flash, redirect, url_for

app = Flask(__name__)
app.secret_key = "your-secret-key"

@app.route('/')
def index():
    flash('You were successfully logged in')
    return redirect(url_for('login'))

@app.route('/login')
def login():
    return 'Login Page'
```

Penjelasan:

* `flash()`: menyimpan pesan sementara untuk request berikutnya.

* `redirect()`: mengarahkan pengguna ke halaman lain.

* `url_for()`: menghasilkan URL berdasarkan nama fungsi route.

* `app.secret_key`: diperlukan karena flash messages menggunakan session Flask.

Pada contoh tersebut, pesan disimpan ketika pengguna mengakses `/`, kemudian pengguna diarahkan ke `/login`.

### 2\. Mengambil Flash Messages

Untuk menampilkan pesan yang telah disimpan, gunakan fungsi `get_flashed_messages()`.

Contoh penggunaan dalam template HTML:

```html
<!-- templates/layout.html -->

{% with messages = get_flashed_messages() %}
  {% if messages %}
    <ul>
      {% for message in messages %}
        <li>{{ message }}</li>
      {% endfor %}
    </ul>
  {% endif %}
{% endwith %}
```

Penjelasan:

* `get_flashed_messages()`: mengambil pesan yang sebelumnya disimpan menggunakan `flash()`.

* `{% with %}`: menyimpan hasil pengambilan pesan ke variabel `messages`.

* `{% if messages %}`: memeriksa apakah terdapat pesan.

* `{% for message in messages %}`: melakukan iterasi terhadap setiap pesan.

* `{{ message }}`: menampilkan isi pesan.

### 3\. Memahami Siklus Flash Messages

Alur kerja Message Flashing:

* Pengguna melakukan suatu tindakan, misalnya login.

* Flask menjalankan `flash()` untuk menyimpan pesan.

* Flask mengarahkan pengguna ke halaman lain menggunakan `redirect()`.

* Halaman tujuan mengambil pesan menggunakan `get_flashed_messages()`.

* Pesan ditampilkan kepada pengguna.

* Pesan tersebut tidak tersedia lagi pada request berikutnya.

### 4\. Karakteristik Message Flashing

| Komponen               | Fungsi                               |
| ---------------------- | ------------------------------------ |
| flash()                | Menyimpan pesan sementara            |
| get_flashed_messages() | Mengambil pesan sementara            |
| messages               | Variabel penampung pesan             |
| redirect()             | Mengarahkan pengguna ke halaman lain |

Hal penting:

* Flash messages hanya tersedia untuk request berikutnya.

* Pesan biasanya digunakan bersama `redirect()`.

* Flash messages menggunakan mekanisme session Flask.

* Oleh karena itu, aplikasi harus memiliki `secret_key`.

### 5\. Perbedaan Sessions dan Message Flashing

| Sessions                              | Message Flashing                       |
| ------------------------------------- | -------------------------------------- |
| Menyimpan informasi pengguna          | Menyimpan pesan sementara              |
| Dapat digunakan pada beberapa request | Ditujukan untuk request berikutnya     |
| Contoh: username, preferensi          | Contoh: login berhasil, data tersimpan |
| Menggunakan session                   | Menggunakan flash()                    |

Inti pembelajaran: Message Flashing merupakan mekanisme komunikasi sementara antara aplikasi Flask dan pengguna, biasanya untuk memberikan feedback setelah suatu tindakan dilakukan.

Referensi: [Flask Documentation – Message Flashing](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com)
