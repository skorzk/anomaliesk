### Output Angka Python (Python Output Numbers)

### 1\. Menampilkan Angka (Print Numbers)

Selain menampilkan teks, fungsi `print()` juga dapat digunakan untuk menampilkan angka.

Berbeda dengan teks (string), angka tidak perlu ditulis di dalam tanda kutip.

Contoh:

```python
print(3)
print(358)
print(50000)
```

Output:

```text
3
358
50000
```

Penjelasan:

* `3`, `358`, dan `50000` merupakan nilai numerik.

* Angka ditulis langsung tanpa tanda kutip.

* Python mengenali nilai tersebut sebagai tipe data angka, bukan string.

### 2\. Melakukan Operasi Matematika dalam Print

Python memungkinkan operasi matematika dilakukan langsung di dalam fungsi `print()`.

Contoh:

```python
print(3 + 3)
print(2 * 5)
```

Output:

```text
6
10
```

Beberapa operator matematika yang dapat digunakan:

| Operator | Operasi     | Contoh | Hasil |
| -------- | ----------- | ------ | ----- |
| +        | Penjumlahan | 3 + 3  | 6     |
| -        | Pengurangan | 5 - 2  | 3     |
| *        | Perkalian   | 2 * 5  | 10    |
| /        | Pembagian   | 10 / 2 | 5.0   |

Python akan menghitung ekspresi matematika terlebih dahulu, kemudian menampilkan hasilnya.

### 3\. Menggabungkan Teks dan Angka (Mix Text and Numbers)

Teks dan angka dapat ditampilkan bersamaan menggunakan fungsi `print()` dengan memisahkan setiap nilai menggunakan tanda koma (`,`).

Contoh:

```python
print("I am", 35, "years old.")
```

Output:

```text
I am 35 years old.
```

Penjelasan:

* `"I am"` merupakan string.

* `35` merupakan nilai integer.

* `"years old."` merupakan string.

* Tanda koma memisahkan beberapa argumen dalam fungsi `print()`.

* Secara default, Python memberikan spasi di antara setiap argumen.

Konsep penggabungan teks dan variable akan dibahas lebih lanjut pada materi Python Variables dan Python Strings.

### 4\. Ringkasan

| Konsep             | Penjelasan                                 |
| ------------------ | ------------------------------------------ |
| print()            | Menampilkan output                         |
| Integer            | Bilangan bulat tanpa tanda kutip           |
| Numeric Expression | Operasi matematika yang menghasilkan nilai |
| +                  | Operator penjumlahan                       |
| -                  | Operator pengurangan                       |
| *                  | Operator perkalian                         |
| /                  | Operator pembagian                         |
| ,                  | Memisahkan argumen dalam fungsi print()    |
| String             | Teks yang ditulis di dalam tanda kutip     |

### 5\. Referensi

* [W3Schools - Python Output Numbers](https://www.w3schools.com/python/python_output_numbers.asp?utm_source=chatgpt.com)

* [Python Documentation - print()](https://docs.python.org/3/library/functions.html?utm_source=chatgpt.com#print)
