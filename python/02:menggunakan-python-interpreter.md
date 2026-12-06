### 2\. Menggunakan Python Interpreter

### Ringkasan

Python Interpreter adalah program yang bertugas membaca, menerjemahkan, dan menjalankan kode Python. Interpreter memungkinkan kita menjalankan kode secara langsung melalui terminal maupun menjalankan kode yang tersimpan dalam file `.py`.

### 2.1. Menjalankan Interpreter (Invoking the Interpreter)

Python Interpreter dapat dijalankan melalui beberapa cara.

### A. Melalui terminal

Pada Linux, Python biasanya dapat dijalankan menggunakan:

```bash
python3.15
```

Pada Windows, perintah yang dapat digunakan antara lain:

```powershell
python3.15
```

atau:

```powershell
py
```

Setelah dijalankan, kita akan masuk ke mode interaktif Python.

### B. Keluar dari Interpreter

Untuk keluar dari Python Interpreter:

```python
quit()
```

Alternatif menggunakan keyboard:

* Linux/macOS: `Ctrl + D`

* Windows: `Ctrl + Z`, kemudian Enter.

### C. Menjalankan file Python

Interpreter tidak hanya menjalankan perintah secara langsung, tetapi juga dapat mengeksekusi file Python.

Contoh:

```bash
python3 main.py
```

Interpreter akan membaca dan menjalankan kode yang terdapat dalam `main.py`.

### D. Menjalankan perintah langsung

Kita dapat menjalankan kode Python tanpa membuat file menggunakan opsi `-c`.

```bash
python3 -c "print('Hello World')"
```

Output:

```text
Hello World
```

### E. Menjalankan modul Python

Opsi `-m` digunakan untuk menjalankan sebuah modul sebagai program.

```bash
python3 -m http.server
```

Perintah tersebut menjalankan modul `http.server` untuk membuat HTTP server sederhana.

### F. Menjalankan file dan masuk ke mode interaktif

Opsi `-i` memungkinkan kita menjalankan sebuah file Python terlebih dahulu, kemudian masuk ke mode interaktif.

```bash
python3 -i main.py
```

### 2.1.1. Argument Passing

Argument Passing adalah mekanisme untuk memberikan argumen atau informasi tambahan kepada program ketika dijalankan melalui terminal.

Python menyimpan nama file dan argumen tersebut dalam variabel `argv` pada modul `sys`.

Contoh:

```python
import sys

print(sys.argv)
```

Jalankan melalui terminal:

```bash
python3 main.py bub 20
```

Output:

```python
['main.py', 'bub', '20']
```

Penjelasan:

| Elemen      | Keterangan               |
| ----------- | ------------------------ |
| sys.argv    | Menyimpan daftar argumen |
| sys.argv[0] | Nama file Python         |
| sys.argv[1] | Argumen pertama          |
| sys.argv[2] | Argumen kedua            |

Catatan:

* Semua argumen disimpan sebagai string.

* Jika tidak ada file atau argumen, `sys.argv[0]` berupa string kosong.

* Jika menggunakan `-c`, nilai `sys.argv[0]` adalah `-c`.

* Jika menggunakan `-m`, nilai `sys.argv[0]` adalah nama lengkap modul.

### 2.1.2. Interactive Mode

Interactive Mode adalah mode ketika Python membaca dan menjalankan perintah secara langsung dari terminal.

Mode ini biasanya ditandai dengan prompt:

```python
>>>
```

Contoh:

```python
>>> print("Hello World")
Hello World

>>> 10 + 20
30

>>> name = "Python"
>>> print(name)
Python
```

### A. Primary Prompt

Simbol `>>>` disebut Primary Prompt.

Digunakan untuk memasukkan perintah Python baru.

### B. Secondary Prompt

Simbol `...` disebut Secondary Prompt.

Digunakan ketika Python membutuhkan baris kode tambahan untuk menyelesaikan suatu struktur program.

Contoh:

```python
>>> the_world_is_flat = True
>>> if the_world_is_flat:
...     print("Be careful!")
...
Be careful!
```

Secondary Prompt biasanya muncul ketika kita menulis struktur seperti:

* `if`

* `for`

* `while`

* `def`

* `class`

Kegunaan Interactive Mode:

* Menguji potongan kode.

* Melakukan perhitungan sederhana.

* Mengeksplorasi fungsi dan modul.

* Mempelajari perilaku Python secara langsung.

### 2.2. Interpreter dan Lingkungannya

Bagian ini membahas bagaimana Python berinteraksi dengan lingkungan sistem serta bagaimana kode sumber diproses.

### 2.2.1. Source Code Encoding

Source Code Encoding adalah metode untuk mengubah karakter dalam file kode menjadi representasi yang dapat dibaca komputer.

Secara default, Python menggunakan encoding UTF-8 untuk membaca file sumber.

Contoh:

```python
nama = "Budi"
pesan = "Selamat belajar Python"

print(pesan, nama)
```

UTF-8 memungkinkan kita menggunakan berbagai karakter dan bahasa dalam kode Python.

### A. Mendeklarasikan Encoding

Jika ingin menggunakan encoding selain UTF-8, kita dapat menambahkan komentar khusus pada baris pertama file Python.

Format:

```python
# -*- coding: encoding -*-
```

Contoh menggunakan Windows-1252:

```python
# -*- coding: cp1252 -*-

print("Hello World")
```

### B. Menggunakan Shebang

Jika file menggunakan Shebang, deklarasi encoding ditempatkan pada baris kedua.

Contoh:

```python
#!/usr/bin/env python3
# -*- coding: cp1252 -*-

print("Hello World")
```

Shebang membantu sistem Unix menentukan interpreter yang digunakan untuk menjalankan file tersebut.

### Konsep penting bab 2

| Konsep             | Fungsi                                              |
| ------------------ | --------------------------------------------------- |
| Python Interpreter | Menjalankan kode Python                             |
| Interactive Mode   | Menjalankan kode secara langsung                    |
| Script             | File berisi kode Python                             |
| -c                 | Menjalankan perintah Python langsung                |
| -m                 | Menjalankan modul Python                            |
| -i                 | Masuk ke mode interaktif setelah menjalankan script |
| sys.argv           | Mengakses argumen dari terminal                     |
| Primary Prompt     | Penanda >>>                                         |
| Secondary Prompt   | Penanda ...                                         |
| UTF-8              | Encoding default file Python                        |
| Shebang            | Menentukan interpreter untuk menjalankan script     |

### Kesimpulan

Bab 2 memperkenalkan cara kerja Python Interpreter dan interaksinya dengan sistem operasi.

Terdapat tiga hal utama yang perlu dipahami:

* Menjalankan Python: Melalui terminal, file `.py`, maupun perintah langsung.

* Interaksi dengan Python: Menggunakan Interactive Mode dan Argument Passing.

* Lingkungan Python: Memahami encoding file sumber dan cara interpreter membaca kode.

Inti pembelajaran

Python dapat digunakan melalui dua pendekatan utama: menjalankan perintah secara langsung menggunakan Interactive Mode atau menjalankan kumpulan instruksi melalui file script.
