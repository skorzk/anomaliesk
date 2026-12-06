### Pernyataan Python (Python Statements)

### 1\. Pengertian Statements

Statement adalah instruksi dalam program yang akan dijalankan oleh komputer.

Dalam bahasa pemrograman, setiap instruksi yang diberikan kepada komputer disebut statement.

Contoh:

```python
print("Python is fun!")
```

Penjelasan:

* `print()` merupakan fungsi untuk menampilkan output.

* `"Python is fun!"` merupakan teks yang akan ditampilkan.

* Seluruh baris tersebut merupakan satu statement.

Dalam Python, sebuah statement biasanya berakhir ketika baris kode berakhir. Python tidak mengharuskan penggunaan titik koma (`;`) seperti pada beberapa bahasa pemrograman lain, misalnya Java dan C.

### 2\. Multiple Statements

Sebagian besar program Python terdiri dari banyak statement.

Statement dieksekusi satu per satu sesuai urutan penulisannya dalam kode.

Contoh:

```python
print("Hello World!")
print("Have a good day.")
print("Learning Python is fun!")
```

Penjelasan:

Terdapat tiga statement dalam program tersebut:

* `print("Hello World!")`

* `print("Have a good day.")`

* `print("Learning Python is fun!")`

Python menjalankan setiap statement secara berurutan:

Output:

```text
Hello World!
Have a good day.
Learning Python is fun!
```

Urutan eksekusi:

* Statement pertama dijalankan.

* Statement kedua dijalankan.

* Statement ketiga dijalankan.

Konsep ini disebut eksekusi berurutan (sequential execution).

### 3\. Semicolons (Opsional dan Jarang Digunakan)

Python memperbolehkan penggunaan titik koma (`;`), tetapi penggunaannya bersifat opsional dan jarang direkomendasikan.

Titik koma dapat digunakan untuk memisahkan beberapa statement dalam satu baris.

Contoh:

```python
print("Hello"); print("How are you?"); print("Bye bye!")
```

Output:

```text
Hello
How are you?
Bye bye!
```

Ketiga statement tersebut tetap dieksekusi secara berurutan meskipun ditulis dalam satu baris.

### Statement tanpa pemisah

Jika dua statement ditulis dalam satu baris tanpa pemisah, Python akan menghasilkan error.

Contoh:

```python
print("Python is fun!") print("Really!")
```

Output:

```text
SyntaxError: invalid syntax
```

Hal ini terjadi karena Python tidak dapat menentukan batas antara kedua statement tersebut.

### Best Practice

Sebaiknya tulis setiap statement pada baris tersendiri agar kode lebih mudah dibaca, dipahami, dan dipelihara.

Contoh yang direkomendasikan:

```python
print("Hello")
print("How are you?")
print("Bye bye!")
```

### 4\. Ringkasan

| Konsep               | Penjelasan                                         |
| -------------------- | -------------------------------------------------- |
| Statement            | Instruksi yang akan dieksekusi oleh komputer       |
| Single Statement     | Satu instruksi dalam program                       |
| Multiple Statements  | Beberapa instruksi dalam program                   |
| Sequential Execution | Eksekusi statement berdasarkan urutan penulisannya |
| Semicolon (;)        | Pemisah beberapa statement dalam satu baris        |
| SyntaxError          | Kesalahan dalam penulisan sintaks Python           |

### 5\. Referensi

\- [W3Schools - Python Statements](https://www.w3schools.com/python/python_statements.asp?utm_source=chatgpt.com)
