### Sintaks Python (Python Syntax)

### 1\. Menjalankan Sintaks Python

Kode Python dapat dijalankan dengan dua cara:

### A. Melalui Command Line secara langsung

Perintah Python dapat ditulis langsung pada Command Line menggunakan mode interaktif.

Contoh:

```python
>>> print("Hello, World!")
Hello, World!
```

### B. Melalui File Python

Kode dapat ditulis dalam file dengan ekstensi `.py`, kemudian dijalankan melalui Command Line.

Contoh file `myfile.py`:

```python
print("Hello, World!")
```

Jalankan menggunakan perintah:

```bash
python myfile.py
```

### 2\. Indentation Python

Indentation adalah spasi kosong pada bagian awal baris kode.

Dalam beberapa bahasa pemrograman, indentation hanya digunakan untuk meningkatkan keterbacaan kode. Namun, Python menggunakan indentation untuk menentukan blok kode (code block).

Contoh:

```python
if 5 > 2:
    print("Five is greater than two!")
```

Pada contoh tersebut:

* `if 5 > 2:` merupakan kondisi.

* `print()` berada di dalam blok `if` karena memiliki indentation.

* Python menggunakan indentation untuk mengetahui bagian kode yang termasuk dalam blok tersebut.

### Kesalahan indentation

Jika indentation tidak digunakan dengan benar, Python akan menghasilkan error.

Contoh yang salah:

```python
if 5 > 2:
print("Five is greater than two!")
```

Output:

```text
IndentationError: expected an indented block
```

### Jumlah spasi indentation

Jumlah spasi sebenarnya dapat ditentukan oleh programmer, tetapi harus konsisten.

Ketentuan:

* Minimal menggunakan satu spasi.

* Empat spasi merupakan standar yang umum digunakan (PEP 8).

* Semua baris dalam blok kode yang sama harus memiliki indentation yang konsisten.

Contoh:

```python
if 5 > 2:
    print("Five is greater than two!")
```

Contoh lainnya:

```python
if 5 > 2:
 print("Five is greater than two!")
```

Keduanya dapat dijalankan karena indentation pada masing-masing blok konsisten.

### Indentation tidak konsisten

Contoh yang salah:

```python
if 5 > 2:
    print("Five is greater than two!")
        print("Five is greater than two!")
```

Kode tersebut menghasilkan error karena indentation tidak sesuai dengan struktur blok kode.

### 3\. Variables Python

Variable adalah tempat untuk menyimpan nilai yang dapat digunakan dan diolah dalam program.

Dalam Python, variable dibuat ketika sebuah nilai diberikan menggunakan operator assignment (`=`).

Contoh:

```python
x = 5
y = "Hello, World!"
```

Penjelasan:

* `x` menyimpan nilai angka `5`.

* `y` menyimpan teks `"Hello, World!"`.

* Operator `=` digunakan untuk memberikan nilai kepada variable.

Python tidak memerlukan perintah khusus untuk mendeklarasikan variable sebelum digunakan.

Pembahasan lebih lanjut terdapat pada materi Python Variables.

### 4\. Comments Python

Comment adalah bagian dari kode yang digunakan untuk memberikan keterangan atau dokumentasi kepada programmer.

Comment tidak dieksekusi sebagai perintah program oleh Python.

Python menggunakan simbol `#` untuk membuat komentar satu baris.

Contoh:

```python
# This is a comment.
print("Hello, World!")
```

Penjelasan:

* `#` menandakan awal komentar.

* `This is a comment.` merupakan teks komentar.

* `print()` tetap dijalankan oleh Python.

Komentar berguna untuk:

* Menjelaskan fungsi suatu kode.

* Memberikan catatan kepada programmer.

* Membantu memahami kode ketika dibaca kembali.

* Mendokumentasikan bagian tertentu dari program.

### 5\. Ringkasan

| Konsep         | Penjelasan                                      |
| -------------- | ----------------------------------------------- |
| Python Syntax  | Aturan penulisan kode Python                    |
| Command Line   | Menjalankan kode Python melalui terminal        |
| .py            | Ekstensi file Python                            |
| Indentation    | Spasi di awal baris untuk menentukan blok kode  |
| Code Block     | Sekumpulan perintah yang berada dalam satu blok |
| Variable       | Tempat menyimpan nilai                          |
| Assignment (=) | Operator untuk memberikan nilai kepada variable |
| Comment (#)    | Keterangan dalam kode yang tidak dieksekusi     |

### 6\. Latihan

Pertanyaan: Benar atau salah: Indentation dalam Python hanya digunakan untuk meningkatkan keterbacaan kode.

Jawaban: False (Salah)

Indentation dalam Python bukan sekadar untuk keterbacaan, tetapi merupakan bagian penting dari sintaks untuk menentukan struktur blok kode.

### Referensi

* [W3Schools - Python Syntax](https://www.w3schools.com/python/python_syntax.asp?utm_source=chatgpt.com)

* [Python Official Documentation](https://docs.python.org/3/reference/lexical_analysis.html?utm_source=chatgpt.com)
