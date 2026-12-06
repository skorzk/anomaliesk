### Output Python (Print)

### 1\. Menampilkan Teks (Print Text)

Python menyediakan fungsi bawaan `print()` untuk menampilkan teks atau nilai sebagai output program.

Contoh:

```python
print("Hello World!")
```

Output:

```text
Hello World!
```

Fungsi `print()` dapat digunakan berkali-kali dalam satu program. Secara default, setiap pemanggilan `print()` akan menampilkan output pada baris baru.

Contoh:

```python
print("Hello World!")
print("I am learning Python.")
print("It is awesome!")
```

Output:

```text
Hello World!
I am learning Python.
It is awesome!
```

### 2\. Penggunaan Tanda Kutip (Double Quotes & Single Quotes)

Dalam Python, teks harus ditulis di dalam tanda kutip.

Python mendukung dua jenis tanda kutip:

* Double Quotes (`" "`): Tanda kutip ganda.

* Single Quotes (`' '`): Tanda kutip tunggal.

Keduanya dapat digunakan untuk membuat tipe data `string`.

Contoh:

```python
print("This will work!")
print('This will also work!')
```

Output:

```text
This will work!
This will also work!
```

### Kesalahan penggunaan tanda kutip

Jika teks tidak ditulis di dalam tanda kutip, Python akan menghasilkan error.

Contoh:

```python
print(This will cause an error)
```

Output:

```text
SyntaxError: invalid syntax
```

Hal ini terjadi karena Python menganggap teks tersebut sebagai bagian dari sintaks atau identifier, bukan sebagai string.

### 3\. Menampilkan Output Tanpa Baris Baru (Print Without a New Line)

Secara default, fungsi `print()` akan mengakhiri output dengan karakter baris baru (`\n`).

Jika ingin menampilkan beberapa teks dalam satu baris, gunakan parameter `end`.

Contoh:

```python
print("Hello World!", end=" ")
print("I will print on the same line.")
```

Output:

```text
Hello World! I will print on the same line.
```

Penjelasan:

* `end` merupakan parameter fungsi `print()`.

* Secara default, `end` bernilai `"\n"` (baris baru).

* `end=" "` mengubah karakter akhir menjadi spasi.

* Karena tidak ada karakter baris baru, pemanggilan `print()` berikutnya melanjutkan output pada baris yang sama.

### Perbandingan penggunaan `end`

| Kode                | Perilaku                       |
| ------------------- | ------------------------------ |
| print("A")          | Output diakhiri baris baru     |
| print("A", end=" ") | Output diakhiri spasi          |
| print("A", end="")  | Output tanpa karakter tambahan |
| print("A", end="-") | Output diakhiri tanda -        |

Contoh:

```python
print("Python", end="-")
print("Programming")
```

Output:

```text
Python-Programming
```

### 4\. Ringkasan

| Konsep        | Penjelasan                                          |
| ------------- | --------------------------------------------------- |
| print()       | Fungsi untuk menampilkan output                     |
| String        | Teks yang ditulis di dalam tanda kutip              |
| Double Quotes | Tanda kutip ganda " "                               |
| Single Quotes | Tanda kutip tunggal ' '                             |
| end           | Parameter untuk menentukan karakter di akhir output |
| \\n           | Karakter baris baru                                 |
| end=" "       | Mengakhiri output dengan spasi                      |

### 5\. Referensi

* [W3Schools - Python Output / Print](https://www.w3schools.com/python/python_output.asp?utm_source=chatgpt.com)

* [Python Documentation - print()](https://docs.python.org/3/library/functions.html?utm_source=chatgpt.com#print)
