### Flask Quickstart: Debug Mode

Debug mode merupakan fitur Flask yang membantu proses pengembangan aplikasi dengan menyediakan pemuatan ulang otomatis (automatic reloading) dan debugger interaktif ketika terjadi kesalahan.

### 1\. Apa Itu Debug Mode?

Perintah `flask run` tidak hanya digunakan untuk menjalankan development server. Flask juga menyediakan mode debugging yang memiliki dua fitur utama:

* Automatic Reloading: Server otomatis dimulai ulang ketika terdapat perubahan pada kode.

* Interactive Debugger: Menampilkan debugger interaktif di browser ketika terjadi error saat menangani request.

Fitur ini membantu developer menemukan dan memperbaiki kesalahan tanpa harus menjalankan ulang server secara manual.

### 2\. Mengaktifkan Debug Mode

Gunakan opsi `--debug` ketika menjalankan aplikasi Flask.

```bash
flask --app hello run --debug
```

Contoh output:

```text
 * Serving Flask app 'hello'
 * Debug mode: on
 * Running on http://127.0.0.1:5000 (Press CTRL+C to quit)
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: nnn-nnn-nnn
```

Penjelasan output:

| Output                    | Keterangan                                              |
| ------------------------- | ------------------------------------------------------- |
| Serving Flask app 'hello' | Flask menjalankan aplikasi bernama hello.               |
| Debug mode: on            | Mode debugging aktif.                                   |
| Running on                | Alamat server yang sedang berjalan.                     |
| Restarting with stat      | Server menggunakan mekanisme pemantauan perubahan file. |
| Debugger is active!       | Debugger interaktif telah aktif.                        |
| Debugger PIN              | PIN perlindungan untuk debugger.                        |

### 3\. Automatic Reloading

Ketika debug mode aktif, Flask memantau perubahan pada file aplikasi.

Jika kode diubah dan disimpan, server akan memuat ulang aplikasi secara otomatis.

Contoh:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def hello_world():
    return "<p>Hello, World!</p>"
```

Ubah respons menjadi:

```python
@app.route("/")
def hello_world():
    return "<p>Hello, Flask!</p>"
```

Setelah file disimpan, Flask akan memuat ulang aplikasi. Tidak perlu menghentikan dan menjalankan server secara manual.

### 4\. Interactive Debugger

Ketika terjadi error saat Flask menangani request, debugger akan menampilkan informasi kesalahan melalui browser.

Debugger membantu developer memeriksa:

* Jenis kesalahan (exception).

* Pesan kesalahan.

* Lokasi kesalahan pada kode.

* Urutan pemanggilan fungsi (stack trace).

* Kondisi program ketika kesalahan terjadi.

Debugger interaktif juga memungkinkan eksekusi kode Python melalui browser.

Risiko keamanan

Debugger dapat digunakan untuk menjalankan kode Python arbitrer dari browser. Meskipun dilindungi menggunakan PIN, fitur ini tetap memiliki risiko keamanan yang serius.

Jangan menjalankan development server atau debugger di lingkungan production.

### 5\. Debug Mode vs Production

| Aspek                | Development                 | Production                          |
| -------------------- | --------------------------- | ----------------------------------- |
| Debug mode           | Aktif                       | Nonaktif                            |
| Automatic reloading  | Tersedia                    | Tidak digunakan                     |
| Interactive debugger | Tersedia                    | Tidak digunakan                     |
| Tujuan               | Pengembangan dan pengujian  | Menjalankan aplikasi untuk pengguna |
| Server               | Built-in development server | Production WSGI server              |

Debug mode dirancang untuk membantu developer selama proses pengembangan, bukan untuk menjalankan aplikasi yang sudah dipublikasikan.

### 6\. Ringkasan

| Komponen             | Fungsi                                                       |
| -------------------- | ------------------------------------------------------------ |
| --debug              | Mengaktifkan debug mode.                                     |
| Automatic Reloading  | Memuat ulang aplikasi ketika kode berubah.                   |
| Interactive Debugger | Menampilkan informasi error melalui browser.                 |
| Stack Trace          | Menunjukkan urutan pemanggilan fungsi ketika terjadi error.  |
| Debugger PIN         | Perlindungan akses terhadap debugger interaktif.             |
| Production           | Lingkungan aplikasi yang digunakan oleh pengguna sebenarnya. |

### 7\. Referensi

* [Flask Documentation - Debug Mode](https://flask.palletsprojects.com/en/stable/quickstart/?utm_source=chatgpt.com#debug-mode)

* Versi dokumentasi: Flask 3.1.x

Flask Documentation (3.1.x)
