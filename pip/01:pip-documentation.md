### pip Documentation: Getting Started

### 1\. Pengenalan pip

`pip` adalah package installer untuk Python yang digunakan untuk menginstal, memperbarui, dan menghapus library atau package.

Dengan pip, kita tidak perlu membuat semua fungsi program dari awal. Kita bisa menggunakan package yang telah dibuat dan dipublikasikan oleh developer lain.

Contohnya, ketika ingin membuat aplikasi web menggunakan Flask, kita cukup menjalankan:

```bash
python -m pip install Flask
```

pip akan mengunduh dan menginstal Flask beserta dependency yang dibutuhkan.

### 2\. Memastikan pip Terinstal

Sebelum menggunakan pip, pastikan Python dan pip sudah tersedia di sistem.

### 2.1 Memeriksa versi Python

```bash
python --version
```

Contoh output:

```text
Python 3.15.2
```

### 2.2 Memeriksa versi pip

```bash
python -m pip --version
```

Contoh output:

```text
pip 26.3 from ... (python 3.15.2)
```

Jika kedua perintah berhasil menampilkan versi, berarti Python dan pip sudah siap digunakan.

Mengapa menggunakan `python -m pip` dibandingkan `pip` saja?

Karena perintah tersebut memastikan pip dijalankan melalui interpreter Python yang dipanggil.

Hal ini membantu menghindari kesalahan ketika terdapat beberapa instalasi Python dalam satu sistem.

### 3\. Common Tasks

Bagian ini membahas operasi dasar yang sering dilakukan menggunakan pip.

### 3.1 Install Package

Untuk menginstal package:

```bash
python -m pip install sampleproject
```

pip secara default mengambil package dari PyPI (Python Package Index), yaitu repositori tempat developer dapat mempublikasikan package Python.

Contoh instalasi Flask:

```bash
python -m pip install Flask
```

### 3.2 Install Package dari GitHub

Selain PyPI, pip juga dapat menginstal package langsung dari repository Git.

Contoh:

```bash
python -m pip install git+https://github.com/pypa/sampleproject.git@main
```

Penjelasan:

| Bagian     | Fungsi                                        |
| ---------- | --------------------------------------------- |
| git+       | Menunjukkan sumber instalasi menggunakan Git. |
| URL GitHub | Alamat repository.                            |
| @main      | Branch yang digunakan.                        |

Metode ini berguna ketika package belum dipublikasikan ke PyPI atau ingin menggunakan versi dari repository tertentu.

### 3.3 Install Package dari Distribution File

pip mendukung instalasi package dari file distribusi.

Ada dua format utama:

A. Source Distribution (sdist)

Berisi kode sumber package yang nantinya dapat diproses untuk instalasi.

Contoh:

```bash
python -m pip install sampleproject-1.0.tar.gz
```

B. Wheel Distribution (wheel)

Merupakan format distribusi package Python yang sudah dikemas agar proses instalasinya lebih praktis.

Contoh:

```bash
python -m pip install sampleproject-1.0-py3-none-any.whl
```

Perbedaan:

| Format  | Keterangan                     |
| ------- | ------------------------------ |
| .tar.gz | Distribusi kode sumber.        |
| .whl    | Distribusi dalam format Wheel. |

### 3.4 Install Multiple Packages

Dalam proyek Python, biasanya terdapat banyak package yang dibutuhkan.

Daripada menginstalnya satu per satu, kita dapat menggunakan file `requirements.txt`.

Contoh isi `requirements.txt`:

```text
Flask
requests
numpy
```

Untuk menginstal seluruh package:

```bash
python -m pip install -r requirements.txt
```

pip akan membaca daftar package di dalam file tersebut dan menginstalnya.

Kegunaan `requirements.txt`:

* Mendokumentasikan dependency proyek.

* Mempermudah instalasi ulang proyek.

* Membantu developer menggunakan dependency yang sama.

### 3.5 Upgrade Package

Untuk memperbarui package ke versi terbaru yang tersedia dan sesuai dengan batasan dependency:

```bash
python -m pip install --upgrade sampleproject
```

Contoh:

```bash
python -m pip install --upgrade Flask
```

### 3.6 Uninstall Package

Untuk menghapus package:

```bash
python -m pip uninstall sampleproject
```

pip akan meminta konfirmasi sebelum menghapus package.

Contoh:

```text
Proceed (Y/n)?
```

Ketik `y` untuk melanjutkan.

### 4\. Ringkasan Perintah pip

| Perintah                                     | Fungsi                                  |
| -------------------------------------------- | --------------------------------------- |
| python -m pip --version                      | Memeriksa versi pip.                    |
| python -m pip install nama-package           | Menginstal package.                     |
| python -m pip install --upgrade nama-package | Memperbarui package.                    |
| python -m pip uninstall nama-package         | Menghapus package.                      |
| python -m pip install -r requirements.txt    | Menginstal package dari requirements.   |
| python -m pip install git+URL                | Menginstal package dari repository Git. |

### 5\. Hubungan pip dengan Virtual Environment

pip dan virtual environment memiliki fungsi berbeda, tetapi saling berkaitan.

* pip: Mengelola instalasi package.

* venv: Menyediakan lingkungan Python yang terisolasi.

Contoh penggunaan dalam proyek Flask:

```bash
# Membuat folder proyek
mkdir myproject
cd myproject

# Membuat virtual environment
python -m venv .venv

# Mengaktifkan environment (Linux)
source .venv/bin/activate

# Menginstal Flask
python -m pip install Flask
```

Struktur proyek:

```text
myproject/
├── .venv/
├── app.py
└── requirements.txt
```

Untuk menyimpan daftar dependency yang terinstal:

```bash
python -m pip freeze > requirements.txt
```

Untuk menginstalnya kembali:

```bash
python -m pip install -r requirements.txt
```

Catatan: `pip freeze` mencatat seluruh package yang terinstal dalam environment beserta versinya, bukan hanya dependency yang digunakan langsung oleh kode proyek.

### 6\. Kesimpulan

Hal penting dari dokumentasi ini:

* pip merupakan package installer Python.

* PyPI merupakan repositori package Python.

* Package dapat diinstal dari PyPI, GitHub, maupun distribution file.

* `requirements.txt` digunakan untuk mendokumentasikan dependency.

* pip dapat digunakan untuk menginstal, memperbarui, dan menghapus package.

* Sebaiknya gunakan pip di dalam virtual environment.

### 7\. Referensi Konsep

```text
Python Ecosystem
│
├── Python Interpreter
│   └── Menjalankan kode Python
│
├── Virtual Environment (venv)
│   └── Mengisolasi lingkungan proyek
│
├── Package Manager (pip)
│   └── Mengelola instalasi package
│
├── Package Repository (PyPI)
│   └── Menyediakan package Python
│
└── Dependency Management
    └── requirements.txt
```

Keterkaitan dengan materi Flask sebelumnya: Flask adalah package yang diinstal menggunakan pip. Virtual environment menjaga agar dependency Flask tidak bercampur dengan proyek Python lainnya.

Catatan ini bisa ditempatkan setelah materi Virtual Environments dan Instalasi Flask dalam dokumentasi belajar Python-mu.
