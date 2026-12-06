### Bab 3. Pengantar Python Secara Informal

Sumber: Python Official Documentation · Python 3.15.2

Bab ini memperkenalkan dasar penggunaan Python melalui contoh sederhana. Pembahasannya dimulai dari operasi matematika, manipulasi teks, pengelolaan list, hingga membuat program menggunakan perulangan.

### 1\. Cara membaca contoh Python

Dokumentasi Python membedakan input dan output menggunakan tanda prompt:

* `>>>` menunjukkan perintah yang dimasukkan pengguna.

* `...` menunjukkan kelanjutan perintah dalam beberapa baris.

* Baris tanpa prompt merupakan hasil keluaran interpreter.

Komentar dalam Python diawali dengan `#`. Komentar digunakan untuk memberikan keterangan dan tidak dieksekusi oleh Python.

```python
# Ini adalah komentar
spam = 1  # Komentar setelah kode

text = "# Ini bukan komentar"
```

### 2\. Menggunakan Python sebagai kalkulator

Python dapat digunakan untuk melakukan operasi matematika secara langsung.

### Operator aritmatika

| Operator | Fungsi          | Contoh  | Hasil |
| -------- | --------------- | ------- | ----- |
| +        | Penjumlahan     | 2 + 2   | 4     |
| -        | Pengurangan     | 5 - 2   | 3     |
| *        | Perkalian       | 5 * 2   | 10    |
| /        | Pembagian       | 8 / 2   | 4.0   |
| //       | Pembagian bulat | 17 // 3 | 5     |
| %        | Sisa pembagian  | 17 % 3  | 2     |
| **       | Perpangkatan    | 5 ** 2  | 25    |

Contoh:

```python
17 / 3
# 5.666666666666667

17 // 3
# 5

17 % 3
# 2

2 ** 7
# 128
```

Jenis data numerik:

* `int`: bilangan bulat, seperti `10` dan `25`.

* `float`: bilangan desimal, seperti `3.14` dan `5.0`.

Python otomatis mengonversi operasi campuran `int` dan `float` menjadi `float` jika diperlukan.

### Variabel dan assignment

Variabel digunakan untuk menyimpan nilai.

```python
width = 20
height = 5 * 9

width * height
# 900
```

Operator `=` digunakan untuk memberikan nilai kepada variabel.

Jika variabel belum didefinisikan, Python akan menghasilkan `NameError`.

```python
n
# NameError: name 'n' is not defined
```

### Variabel khusus `_`

Dalam mode interaktif Python, `_` menyimpan hasil ekspresi terakhir.

```python
tax = 12.5 / 100
price = 100.50

price * tax
# 12.5625

price + _
# 113.0625

round(_, 2)
# 113.06
```

Variabel `_` sebaiknya diperlakukan sebagai variabel khusus dan tidak ditimpa secara manual.

Python juga mendukung tipe numerik lainnya:

* `Decimal`: perhitungan desimal dengan kontrol presisi.

* `Fraction`: bilangan pecahan.

* `complex`: bilangan kompleks, menggunakan `j` untuk bagian imajiner.

### 3\. Manipulasi teks (String)

String merupakan tipe data untuk menyimpan teks. Dalam Python, tipe datanya adalah `str`.

String ditulis menggunakan tanda kutip tunggal atau ganda.

```python
name = 'Python'
message = "Hello World"

year = '1975'
```

Angka yang berada di dalam tanda kutip tetap dianggap sebagai string, bukan bilangan numerik.

### Escape character

Karakter khusus dapat ditulis menggunakan backslash (`\`).

```python
text = 'doesn\'t'
print(text)

# doesn't
```

Alternatifnya, gunakan jenis tanda kutip yang berbeda.

```python
text = "doesn't"
```

### Fungsi print()

`print()` digunakan untuk menampilkan teks dengan format yang lebih mudah dibaca.

```python
s = 'First line.\nSecond line.'

print(s)
```

Output:

```text
First line.
Second line.
```

Karakter `\n` digunakan untuk membuat baris baru.

### Raw strings

Raw string ditandai dengan huruf `r` sebelum tanda kutip. Fungsinya agar karakter backslash tidak diproses sebagai escape character.

```python
print('C:\this\name')
print(r'C:\this\name')
```

Raw string berguna ketika bekerja dengan path Windows atau pola teks tertentu.

### String multiline

String dapat ditulis dalam beberapa baris menggunakan triple quotes.

```python
print("""\
Usage: thingy [OPTIONS]
    -h    Display help
    -H    Hostname
""")
```

### Menggabungkan dan mengulang string

Operator `+` digunakan untuk menggabungkan string, sedangkan `*` digunakan untuk mengulanginya.

```python
'Py' + 'thon'
# 'Python'

3 * 'un'
# 'ununun'
```

Dua literal string yang berdekatan juga dapat digabungkan secara otomatis.

```python
'Py' 'thon'
# 'Python'
```

Namun, penggabungan variabel dan string harus menggunakan operator `+`.

```python
prefix = 'Py'

prefix + 'thon'
# 'Python'
```

### Indexing

Indexing digunakan untuk mengambil karakter berdasarkan posisinya.

Python menggunakan indeks yang dimulai dari `0`.

```python
word = 'Python'

word[0]  # P
word[1]  # y
word[5]  # n
```

Indeks negatif digunakan untuk menghitung posisi dari belakang.

```python
word[-1]  # n
word[-2]  # o
word[-6]  # P
```

### Slicing

Slicing digunakan untuk mengambil sebagian karakter dari string.

Sintaks:

```python
variable[start:end]
```

`start` merupakan posisi awal yang disertakan, sedangkan `end` merupakan batas akhir yang tidak disertakan.

```python
word = 'Python'

word[0:2]
# 'Py'

word[2:5]
# 'tho'

word[:2]
# 'Py'

word[4:]
# 'on'

word[-2:]
# 'on'
```

### Immutable string

String bersifat immutable, artinya isi string tidak dapat diubah secara langsung setelah dibuat.

Contoh yang menghasilkan error:

```python
word = 'Python'

word[0] = 'J'
# TypeError
```

Solusinya adalah membuat string baru.

```python
'J' + word[1:]
# 'Jython'
```

### Menghitung panjang string

Fungsi `len()` digunakan untuk mengetahui jumlah karakter.

```python
text = 'Python Programming'

len(text)
# 18
```

### 4\. List

List merupakan tipe data untuk menyimpan sekumpulan nilai dalam satu variabel.

List ditulis menggunakan tanda kurung siku `[]`, dengan setiap elemen dipisahkan koma.

```python
squares = [1, 4, 9, 16, 25]
```

### Indexing dan slicing pada list

Seperti string, list mendukung indexing dan slicing.

```python
squares[0]
# 1

squares[-1]
# 25

squares[-3:]
# [9, 16, 25]
```

### Menggabungkan list

Operator `+` dapat digunakan untuk menggabungkan dua list.

```python
squares = [1, 4, 9]

squares + [16, 25]
# [1, 4, 9, 16, 25]
```

### Mutable list

Berbeda dengan string, list bersifat mutable. Artinya, elemen list dapat diubah setelah dibuat.

```python
cubes = [1, 8, 27, 65, 125]

cubes[3] = 64

print(cubes)
# [1, 8, 27, 64, 125]
```

### Menambahkan elemen

Method `append()` digunakan untuk menambahkan elemen baru di bagian akhir list.

```python
cubes = [1, 8, 27, 64, 125]

cubes.append(216)
cubes.append(7 ** 3)

print(cubes)
# [1, 8, 27, 64, 125, 216, 343]
```

### Assignment dan referensi objek

Assignment list tidak otomatis membuat salinan data.

```python
rgb = ["Red", "Green", "Blue"]
rgba = rgb

rgba.append("Alpha")

print(rgb)
# ['Red', 'Green', 'Blue', 'Alpha']
```

Kedua variabel mengacu pada objek list yang sama. Karena itu, perubahan melalui satu variabel juga terlihat melalui variabel lainnya.

### Shallow copy

Jika ingin membuat salinan list, slicing dapat digunakan.

```python
rgba = ["Red", "Green", "Blue", "Alpha"]

correct_rgba = rgba[:]

correct_rgba[-1] = "White"

print(correct_rgba)
# ['Red', 'Green', 'Blue', 'White']

print(rgba)
# ['Red', 'Green', 'Blue', 'Alpha']
```

Perubahan pada list salinan tidak mengubah list aslinya pada tingkat elemen tersebut.

### Mengubah beberapa elemen sekaligus

Slicing juga dapat digunakan untuk mengganti atau menghapus beberapa elemen.

```python
letters = ['a', 'b', 'c', 'd', 'e', 'f', 'g']

# Mengganti elemen
letters[2:5] = ['C', 'D', 'E']

# Menghapus elemen
letters[2:5] = []

# Mengosongkan list
letters[:] = []
```

### List bersarang (Nested List)

List dapat menyimpan list lainnya sebagai elemen.

```python
a = ['a', 'b', 'c']
n = [1, 2, 3]

x = [a, n]

print(x)
# [['a', 'b', 'c'], [1, 2, 3]]
```

Mengakses elemen di dalam nested list:

```python
x[0]
# ['a', 'b', 'c']

x[0][1]
# 'b'
```

### 5\. Langkah pertama menuju pemrograman

Setelah memahami operasi dasar, Python dapat digunakan untuk membuat program yang lebih kompleks.

Contoh pertama adalah membuat deret Fibonacci.

### Deret Fibonacci

Fibonacci merupakan deret bilangan yang setiap angka berikutnya diperoleh dari penjumlahan dua angka sebelumnya.

Contoh:

```python
a, b = 0, 1

while a < 10:
    print(a)
    a, b = b, a + b
```

Output:

```text
0
1
1
2
3
5
8
```

### Konsep yang diperkenalkan

1\. Multiple assignment

Python memungkinkan beberapa variabel menerima nilai sekaligus.

```python
a, b = 0, 1
```

Pada contoh Fibonacci:

```python
a, b = b, a + b
```

Python mengevaluasi seluruh ekspresi di sebelah kanan terlebih dahulu sebelum menetapkan nilai baru.

2\. While loop

`while` merupakan perulangan yang berjalan selama kondisi bernilai `True`.

```python
a = 0

while a < 5:
    print(a)
    a += 1
```

Output:

```text
0
1
2
3
4
```

3\. Comparison operators

Operator perbandingan digunakan untuk membandingkan dua nilai.

| Operator | Arti                         |
| -------- | ---------------------------- |
| <        | Lebih kecil                  |
| >        | Lebih besar                  |
| ==       | Sama dengan                  |
| <=       | Lebih kecil atau sama dengan |
| >=       | Lebih besar atau sama dengan |
| !=       | Tidak sama dengan            |

4\. Indentation

Indentation merupakan spasi di awal baris untuk menentukan kelompok perintah atau blok kode.

```python
if True:
    print("Baris ini berada di dalam blok")
    print("Indentation harus konsisten")
```

Python menggunakan indentation sebagai bagian dari struktur sintaksnya. Jadi, salah spasi bisa menjadi masalah, bukan sekadar masalah kerapian.

5\. Fungsi print()

`print()` digunakan untuk menampilkan hasil program.

```python
i = 256 * 256

print('The value of i is', i)
```

Output:

```text
The value of i is 65536
```

Parameter `end` dapat digunakan untuk mengubah karakter akhir output.

```python
a, b = 0, 1

while a < 1000:
    print(a, end=',')
    a, b = b, a + b
```

Output:

```text
0,1,1,2,3,5,8,13,21,34,55,89,144,233,377,610,987,
```

### 6\. Ringkasan bab

| Konsep      | Penjelasan                          |
| ----------- | ----------------------------------- |
| int         | Tipe data bilangan bulat            |
| float       | Tipe data bilangan desimal          |
| Variable    | Tempat menyimpan nilai              |
| str         | Tipe data teks                      |
| Indexing    | Mengakses elemen berdasarkan posisi |
| Slicing     | Mengambil sebagian elemen           |
| Immutable   | Data tidak dapat diubah langsung    |
| Mutable     | Data dapat diubah                   |
| list        | Kumpulan elemen dalam satu variabel |
| append()    | Menambahkan elemen ke list          |
| len()       | Menghitung panjang data             |
| while       | Perulangan berdasarkan kondisi      |
| print()     | Menampilkan output                  |
| Indentation | Menentukan struktur blok kode       |

Inti pembelajaran: Bab ini memperkenalkan tiga fondasi Python, yaitu operasi numerik, manipulasi data (string dan list), serta alur eksekusi program menggunakan perulangan.

### 7\. Latihan mandiri

Coba kerjakan latihan berikut menggunakan Python Interpreter.

Daftar latihan

0/5 dibuka

Latihan 1 Buat variabel harga = 15000 dan jumlah = 4. Hitung total harga.

Lihat contoh solusi Salin kode

Latihan 2 Buat string 'Programming'. Ambil karakter pertama dan tiga karakter terakhir.

Lihat contoh solusi Salin kode

Latihan 3 Buat list berisi angka 1 sampai 5. Tambahkan angka 6 menggunakan append().

Lihat contoh solusi Salin kode

Latihan 4 Buat perulangan while untuk menampilkan angka 1 sampai 5.

Lihat contoh solusi Salin kode

Latihan 5 Buat program Fibonacci yang menampilkan 10 angka pertama.

Lihat contoh solusi Salin kode

Materi selanjutnya: Bab 4. More Control Flow Tools, yang membahas `if`, `for`, `range()`, `break`, `continue`, dan teknik pengendalian alur program lainnya.
