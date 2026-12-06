### 1\. Memancing Minat terhadap Python (Whetting Your Appetite)

Python adalah bahasa pemrograman yang dirancang untuk membantu menyelesaikan berbagai pekerjaan secara lebih sederhana dan efisien.

### 1.1 Mengapa Python?

Dalam penggunaan komputer sehari-hari, sering kali ada pekerjaan yang ingin diotomatisasi, misalnya:

* Mencari dan mengganti teks dalam banyak file.

* Mengganti nama dan mengatur ulang file foto.

* Membuat database sederhana.

* Membuat aplikasi GUI (Graphical User Interface).

* Membuat game sederhana.

Python cocok untuk pekerjaan tersebut karena relatif mudah dipelajari dan dapat digunakan untuk berbagai kebutuhan.

### 1.2 Python dibandingkan bahasa lain

Python memiliki beberapa keunggulan dibandingkan bahasa pemrograman seperti C, C++, dan Java.

| Aspek          | Python                               | C/C++/Java                            |
| -------------- | ------------------------------------ | ------------------------------------- |
| Sintaks        | Relatif sederhana                    | Cenderung lebih kompleks              |
| Penulisan kode | Lebih ringkas                        | Umumnya lebih panjang                 |
| Pengembangan   | Cepat                                | Bisa membutuhkan lebih banyak tahapan |
| Tipe data      | Banyak tersedia secara bawaan        | Bergantung pada bahasa                |
| Kompilasi      | Umumnya tidak perlu kompilasi manual | Umumnya melalui proses kompilasi      |

Python juga tersedia di berbagai sistem operasi:

* Windows

* macOS

* Unix/Linux

### 1.3 Karakteristik Python

Ada beberapa karakteristik utama Python yang perlu dipahami.

### A. Interpreted Language

Python merupakan bahasa yang dijalankan melalui interpreter.

Artinya, kode Python dapat dieksekusi tanpa harus melalui proses kompilasi dan linking manual seperti pada bahasa C atau C++.

Contoh:

```python
print("Hello, World!")
```

Output:

```text
Hello, World!
```

Interpreter juga menyediakan mode interaktif sehingga kita bisa langsung mencoba perintah Python.

### B. High-Level Language

Python merupakan bahasa pemrograman tingkat tinggi (high-level programming language).

Artinya, programmer tidak perlu terlalu banyak berurusan dengan detail teknis perangkat keras atau manajemen memori tingkat rendah.

Python juga menyediakan tipe data bawaan seperti:

* List: menyimpan sekumpulan data.

* Dictionary: menyimpan data dalam pasangan key-value.

* Tuple: menyimpan sekumpulan data yang tidak dapat diubah.

* Set: menyimpan kumpulan elemen unik.

### C. Modular

Python memungkinkan program dibagi menjadi beberapa modul.

Modul merupakan file Python yang berisi kode dan dapat digunakan kembali oleh program lain.

Contoh struktur:

```text
project/
├── main.py
├── calculator.py
└── database.py
```

Dengan modularitas, program besar dapat dibagi menjadi bagian-bagian kecil agar lebih mudah dikelola.

### D. Readable dan Compact

Python dirancang agar kode mudah dibaca.

Salah satu ciri khasnya adalah penggunaan indentasi untuk menentukan blok kode, bukan kurung kurawal seperti C atau Java.

Contoh:

```python
if age >= 18:
    print("Dewasa")
else:
    print("Belum dewasa")
```

Python juga tidak mengharuskan deklarasi tipe variabel secara eksplisit dalam penggunaan normal.

### 1.4 Python Standard Library

Python memiliki kumpulan modul bawaan yang disebut Python Standard Library.

Library ini menyediakan berbagai fungsi yang dapat langsung digunakan tanpa harus membuat semuanya dari awal.

Beberapa contohnya:

| Modul   | Kegunaan                                  |
| ------- | ----------------------------------------- |
| os      | Berinteraksi dengan sistem operasi        |
| sys     | Mengakses fungsi dan variabel interpreter |
| socket  | Komunikasi jaringan                       |
| pathlib | Mengelola path dan file                   |
| tkinter | Membuat antarmuka GUI                     |

Contoh penggunaan:

```python
import os

print(os.getcwd())
```

Kode tersebut menampilkan direktori kerja saat ini.

### 1.5 Python Extensible

Python dapat diperluas menggunakan bahasa pemrograman lain, khususnya C.

Contohnya:

* Menambahkan fungsi bawaan baru.

* Menghubungkan Python dengan library C.

* Mengoptimalkan operasi yang membutuhkan performa tinggi.

* Menjadikan Python sebagai bahasa ekstensi untuk aplikasi lain.

### 1.6 Asal Nama Python

Nama Python berasal dari acara komedi BBC berjudul Monty Python's Flying Circus.

Nama tersebut bukan berasal dari ular piton.

### 1.7 Kesimpulan

Python merupakan bahasa pemrograman yang:

* Mudah dipelajari dan digunakan.

* Mendukung berbagai sistem operasi.

* Memiliki sintaks yang ringkas dan mudah dibaca.

* Mendukung pemrograman modular.

* Menyediakan banyak modul bawaan.

* Dapat diperluas menggunakan bahasa lain.

Inti pembahasan: Python dibuat untuk membantu programmer menyelesaikan pekerjaan dengan kode yang lebih sederhana, mudah dibaca, dan cepat dikembangkan.

### 1.8 Istilah penting

| Istilah             | Pengertian                                           |
| ------------------- | ---------------------------------------------------- |
| Interpreter         | Program yang menjalankan kode Python                 |
| High-Level Language | Bahasa pemrograman dengan abstraksi tinggi           |
| Module              | File berisi kode yang dapat digunakan kembali        |
| Standard Library    | Kumpulan modul bawaan Python                         |
| GUI                 | Antarmuka grafis pengguna                            |
| Indentation         | Jarak menjorok untuk menentukan struktur blok kode   |
| Extensible          | Dapat diperluas dengan fungsi atau komponen tambahan |

Catatan belajar: Bab ini masih berupa pengenalan dan motivasi. Belum perlu menghafalkan seluruh istilah. Fokus memahami alasan Python digunakan dan karakteristik dasarnya. Selanjutnya masuk ke Bab 2: Using the Python Interpreter, tempat kita mulai berinteraksi langsung dengan Python.
