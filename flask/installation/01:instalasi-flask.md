### Instalasi Flask (Flask 3.1.x)

### 1\. Persyaratan Python

Flask merekomendasikan penggunaan versi Python terbaru.

Versi Python yang didukung Flask 3.1.x adalah:

\- Python 3.9 atau lebih baru.

### 2\. Dependencies

Flask memiliki beberapa dependency (ketergantungan), yaitu library yang dibutuhkan agar Flask dapat bekerja.

Dependency berikut akan terinstal secara otomatis ketika Flask diinstal.

| Library      | Fungsi                                                                                      |
| ------------ | ------------------------------------------------------------------------------------------- |
| Werkzeug     | Mengimplementasikan WSGI, standar antarmuka antara aplikasi Python dan server.              |
| Jinja        | Template engine untuk menghasilkan halaman yang disajikan aplikasi.                         |
| MarkupSafe   | Mengamankan input yang tidak tepercaya ketika ditampilkan dalam template.                   |
| ItsDangerous | Menandatangani data secara aman untuk menjaga integritasnya, termasuk session cookie Flask. |
| Click        | Framework untuk membuat aplikasi command-line dan menyediakan perintah flask.               |
| Blinker      | Menyediakan dukungan Signals untuk komunikasi antarbagian aplikasi.                         |

### 2.1 Optional Dependencies

Optional dependencies adalah library tambahan yang tidak diinstal secara otomatis.

Flask akan mendeteksi dan menggunakannya apabila library tersebut tersedia.

| Library       | Fungsi                                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| python-dotenv | Memungkinkan Flask membaca environment variables dari file .env.                                       |
| Watchdog      | Menyediakan mekanisme pemantauan perubahan file yang lebih cepat dan efisien untuk development server. |
| greenlet      | Dibutuhkan untuk penggunaan Async dengan Gevent pada kondisi tertentu.                                 |

Catatan:

* Penggunaan Gevent dengan Async membutuhkan `greenlet >= 1.0`.

* Jika menggunakan PyPy, diperlukan PyPy `>= 7.3.7`.

* Versi tersebut merupakan versi pertama yang menyediakan fitur yang dibutuhkan, bukan versi minimum yang direkomendasikan untuk penggunaan saat ini.

### 3\. Virtual Environments

Virtual environment merupakan lingkungan Python terisolasi yang digunakan untuk mengelola dependency setiap proyek.

### 3.1 Mengapa Virtual Environment Dibutuhkan?

Bayangkan kamu memiliki dua proyek:

```text
projects/
├── project-a/
│   └── Flask 3.x
│
└── project-b/
    └── Flask 2.x
```

Kedua proyek membutuhkan versi library yang berbeda.

Jika semua library diinstal secara global, perubahan dependency pada satu proyek berpotensi mengganggu proyek lainnya.

Virtual environment menyelesaikan masalah tersebut dengan menyediakan lingkungan terpisah untuk setiap proyek.

Keuntungan:

* Setiap proyek memiliki dependency sendiri.

* Versi library dapat berbeda antarproyek.

* Mengurangi konflik dependency.

* Tidak mengganggu package Python milik sistem operasi.

Python menyediakan modul bawaan `venv` untuk membuat virtual environment.

### 4\. Membuat Virtual Environment

Buat direktori proyek terlebih dahulu.

### macOS / Linux

```bash
mkdir myproject
cd myproject
python3 -m venv .venv
```

### Windows

```powershell
mkdir myproject
cd myproject
python -m venv .venv
```

Penjelasan:

| Perintah              | Fungsi                                     |
| --------------------- | ------------------------------------------ |
| mkdir myproject       | Membuat direktori proyek.                  |
| cd myproject          | Masuk ke direktori proyek.                 |
| python3 -m venv .venv | Membuat virtual environment bernama .venv. |

Struktur direktori setelah menjalankan perintah:

```text
myproject/
└── .venv/
    ├── bin/        # Linux/macOS
    ├── lib/
    └── pyvenv.cfg
```

Struktur internal .venv dapat berbeda tergantung sistem operasi.

### 5\. Mengaktifkan Virtual Environment

Sebelum mengerjakan proyek, aktifkan virtual environment terlebih dahulu.

### macOS / Linux

```bash
source .venv/bin/activate
```

### Windows (PowerShell)

```powershell
.venv\Scripts\Activate.ps1
```

Setelah berhasil diaktifkan, terminal akan menampilkan nama environment.

Contoh:

```bash
(.venv) user@computer:~/myproject$
```

Tanda `(.venv)` menunjukkan bahwa virtual environment sedang aktif.

### 6\. Menginstal Flask

Pastikan virtual environment sudah aktif, kemudian jalankan:

```bash
pip install Flask
```

Perintah tersebut akan mengunduh dan menginstal Flask beserta dependency yang dibutuhkan.

Untuk memeriksa instalasi:

```bash
python -m flask --version
```

Jika berhasil, versi Flask dan Python akan ditampilkan.

### 7\. Struktur Proyek Akhir

Setelah instalasi, struktur proyek secara sederhana akan terlihat seperti berikut:

```text
myproject/
├── .venv/
│   ├── bin/
│   ├── lib/
│   └── pyvenv.cfg
│
└── app.py
```

`app.py` nantinya menjadi salah satu tempat untuk menulis kode aplikasi Flask.

### 8\. Ringkasan Konsep

| Konsep                | Penjelasan                                                |
| --------------------- | --------------------------------------------------------- |
| Python Version        | Versi Python yang didukung Flask.                         |
| Dependencies          | Library yang dibutuhkan Flask.                            |
| Optional Dependencies | Library tambahan yang dapat meningkatkan kemampuan Flask. |
| Virtual Environment   | Lingkungan Python terisolasi untuk setiap proyek.         |
| venv                  | Modul bawaan Python untuk membuat virtual environment.    |
| pip                   | Package installer Python.                                 |

### 9\. Alur Instalasi Flask

```mermaid
flowchart TD
    A[Pastikan Python Terinstal] --> B[Buat Folder Proyek]
    B --> C[Buat Virtual Environment]
    C --> D[Aktifkan Virtual Environment]
    D --> E[Install Flask dengan pip]
    E --> F[Verifikasi Instalasi]
    F --> G[Mulai Membuat Aplikasi]
```

Inti pembahasan: Virtual environment merupakan bagian penting dalam pengembangan Python. Biasakan membuat satu environment untuk setiap proyek agar dependency tidak saling bertabrakan.
