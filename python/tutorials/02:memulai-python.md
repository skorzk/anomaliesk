### Memulai Python (Getting Started)

### 1\. Memulai dengan Python

W3Schools menyediakan Python Online Editor yang memungkinkan pengguna menulis dan menjalankan kode Python langsung melalui browser tanpa perlu menginstal Python di komputer.

Contoh:

```python
print("Hello, World!")
```

Online Editor menampilkan kode program sekaligus hasil eksekusinya.

Editor ini juga digunakan dalam tutorial W3Schools untuk mendemonstrasikan berbagai fitur Python.

### 2\. Instalasi Python

Jika ingin menjalankan Python di komputer sendiri, Python perlu tersedia pada sistem.

Beberapa komputer Windows dan macOS mungkin sudah memiliki Python terinstal.

### Memeriksa instalasi Python

Windows

Buka Command Prompt (`cmd.exe`), kemudian jalankan:

```cmd
python --version
```

Linux dan macOS

Buka Terminal, kemudian jalankan:

```bash
python --version
```

Jika Python sudah terinstal, terminal akan menampilkan versi Python yang tersedia.

Jika belum terinstal, unduh Python melalui situs resmi:

[https://www.python.org/](https://www.python.org/?utm_source=chatgpt.com)

### 3\. Python Quickstart

Python merupakan bahasa pemrograman interpreted. Artinya, kode Python dapat ditulis dalam file berekstensi `.py`, kemudian dijalankan menggunakan Python Interpreter.

### Membuat program Python pertama

Buat file bernama `hello.py` menggunakan text editor.

Isi file:

```python
print("Hello, World!")
```

Simpan file tersebut, kemudian buka terminal dan arahkan ke direktori tempat file disimpan.

Jalankan program menggunakan perintah:

```cmd
python hello.py
```

Output:

```text
Hello, World!
```

Dengan demikian, program Python pertama berhasil dibuat dan dijalankan.

### 4\. Memeriksa Versi Python

Versi Python yang digunakan dapat diperiksa melalui modul bawaan `sys`.

Contoh:

```python
import sys

print(sys.version)
```

Penjelasan:

* `import sys` digunakan untuk mengimpor modul `sys`.

* `sys.version` berisi informasi versi Python yang sedang digunakan.

* `print()` menampilkan informasi tersebut ke layar.

Pembahasan lebih lanjut mengenai modul akan dipelajari pada materi Python Modules.

### 5\. Python Command Line

Python juga dapat dijalankan secara langsung melalui Command Line tanpa harus membuat file `.py`.

Cara ini cocok untuk menguji potongan kode pendek.

### Menjalankan Python melalui terminal

Pada Windows, Linux, atau macOS, jalankan:

```bash
python
```

Jika perintah `python` tidak berfungsi pada Windows, coba:

```bash
py
```

Jika berhasil, Python akan membuka mode interaktif (Interactive Mode).

Contoh:

```text
>>> print("Hello, World!")
Hello, World!
```

Simbol `>>>` merupakan prompt Python yang menandakan bahwa interpreter siap menerima perintah.

### Keluar dari Python Command Line

Untuk keluar dari mode interaktif, jalankan:

```python
exit()
```

### 6\. Ringkasan

| Konsep               | Penjelasan                                                   |
| -------------------- | ------------------------------------------------------------ |
| Python Online Editor | Menjalankan Python melalui browser tanpa instalasi lokal     |
| Python Installation  | Proses memasang Python pada komputer                         |
| .py                  | Ekstensi file untuk kode Python                              |
| Python Interpreter   | Program yang menjalankan kode Python                         |
| python --version     | Memeriksa versi Python                                       |
| python hello.py      | Menjalankan file Python                                      |
| import sys           | Mengimpor modul sys                                          |
| sys.version          | Mengakses informasi versi Python                             |
| Interactive Mode     | Menjalankan perintah Python secara langsung melalui terminal |
| exit()               | Keluar dari Interactive Mode                                 |

### 7\. Latihan

Pertanyaan: Apa ekstensi file yang benar untuk file Python?

* `.pp`

* `.pt`

* `.py`

Jawaban: .py

### Referensi

* [W3Schools - Python Getting Started](https://www.w3schools.com/python/python_getstarted.asp?utm_source=chatgpt.com)

* [Python Official Website](https://www.python.org/?utm_source=chatgpt.com)

* [Python Documentation](https://docs.python.org/3/?utm_source=chatgpt.com)
