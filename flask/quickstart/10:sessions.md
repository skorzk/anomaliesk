### Sessions

Sessions digunakan untuk menyimpan informasi khusus pengguna dari satu HTTP request ke request berikutnya.

Di Flask, `session` dibangun menggunakan cookies dan dilindungi dengan tanda tangan kriptografi (cryptographic signing).

### 1\. Cara kerja Sessions

Flask menyediakan objek `session` untuk menyimpan data pengguna.

Karakteristiknya:

* Data session disimpan dalam cookie browser.

* Cookie ditandatangani secara kriptografis.

* Pengguna dapat melihat isi cookie, tetapi tidak dapat mengubahnya tanpa mengetahui secret key.

* Informasi session dapat digunakan kembali pada request berikutnya.

### 2\. Mengatur Secret Key

Untuk menggunakan session, aplikasi harus memiliki `secret_key`.

```python
from flask import session

# Atur secret key menggunakan bytes acak.
# Jaga kerahasiaannya!
app.secret_key = b'_5#y2L"F4Q8z\n\xec]/'
```

`secret_key` digunakan Flask untuk menandatangani cookie session agar perubahan yang tidak sah dapat dideteksi.

### 3\. Menggunakan Sessions

Contoh berikut menunjukkan cara menggunakan session untuk menyimpan username pengguna.

```python
from flask import session

@app.route('/')
def index():
    if 'username' in session:
        return f'Logged in as {session["username"]}'
    return 'You are not logged in'
```

Penjelasan:

* `session`: objek untuk mengakses data session.

* `'username' in session`: memeriksa apakah username tersedia dalam session.

* `session["username"]`: mengambil nilai username dari session.

* Jika username tersedia, tampilkan status login.

* Jika tidak tersedia, tampilkan status belum login.

### 4\. Menyimpan Data ke Sessions

Berikut contoh route login:

```python
@app.route('/login', methods=['GET', 'POST'])
def login():
    if request.method == 'POST':
        session['username'] = request.form['username']
        return redirect(url_for('index'))

    return '''
        <form method="post">
            <p><input type=text name=username>
            <p><input type=submit value=Login>
        </form>
    '''
```

Penjelasan:

* Route `/login` menerima HTTP method `GET` dan `POST`.

* Jika menggunakan `POST`, aplikasi mengambil username dari form.

* `session['username']` menyimpan username ke dalam session.

* `redirect(url_for('index'))` mengarahkan pengguna ke halaman utama.

* Jika menggunakan `GET`, Flask menampilkan form login.

### 5\. Menghapus Data dari Sessions

Untuk menghapus session ketika pengguna logout:

```python
@app.route('/logout')
def logout():
    # Hapus username dari session jika tersedia
    session.pop('username', None)
    return redirect(url_for('index'))
```

Penjelasan:

* `session.pop('username', None)`: menghapus data `username` dari session.

* `None`: nilai default jika key `username` tidak ditemukan.

* `redirect(url_for('index'))`: mengarahkan pengguna kembali ke halaman utama.

### 6\. Membuat Secret Key yang Aman

Secret key sebaiknya dibuat secara acak menggunakan generator kriptografi dari sistem operasi.

Gunakan perintah berikut:

```bash
python -c 'import secrets; print(secrets.token_hex())'
```

Contoh output:

```text
192b9bdd22ab9ed4d12e236c78afcb9a393ec15f71bbf5dc987d54727823bcbf
```

Nilai tersebut dapat digunakan sebagai `Flask.secret_key` atau konfigurasi `SECRET_KEY`.

Catatan keamanan:

* Gunakan secret key yang benar-benar acak.

* Jangan membagikan secret key kepada orang lain.

* Jangan menyimpan secret key secara langsung dalam kode yang dipublikasikan.

### 7\. Catatan tentang Cookie-Based Sessions

Flask menggunakan cookie untuk menyimpan data session.

Hal yang perlu diperhatikan:

* Data session diserialisasi ke dalam cookie.

* Browser memiliki batas ukuran cookie.

* Jika data session tidak tersimpan antar-request, periksa apakah cookie telah diaktifkan.

* Periksa ukuran cookie pada response halaman dan bandingkan dengan batas yang didukung browser.

Jika membutuhkan penyimpanan session di sisi server (server-side sessions), tersedia beberapa ekstensi Flask yang mendukungnya.

Konsep penting:

| Komponen            | Fungsi                              |
| ------------------- | ----------------------------------- |
| session             | Menyimpan data khusus pengguna      |
| secret_key          | Menandatangani cookie session       |
| session['key']      | Menyimpan data                      |
| session.get()       | Mengambil data dengan nilai default |
| session.pop()       | Menghapus data                      |
| secrets.token_hex() | Menghasilkan secret key acak        |

Referensi: [Flask Documentation – Sessions](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com)
