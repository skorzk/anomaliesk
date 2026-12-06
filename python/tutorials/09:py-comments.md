### Python Comments

### 1\. Pengertian Comments

Comments adalah teks dalam kode Python yang digunakan untuk memberikan penjelasan atau keterangan mengenai kode.

Python akan mengabaikan comments sehingga tidak memengaruhi hasil eksekusi program.

Comments memiliki beberapa kegunaan:

* Menjelaskan kode agar lebih mudah dibaca.

* Memberikan keterangan tentang fungsi suatu bagian kode.

* Menonaktifkan kode sementara saat melakukan pengujian.

### 2\. Membuat Comment

Comments dalam Python diawali dengan karakter `#`.

```python
#This is a comment
print("Hello, World!")
```

Output:

```text
Hello, World!
```

Python mengabaikan baris yang diawali `#` dan hanya menjalankan perintah `print()`.

### Comment di Akhir Baris

Comments juga dapat ditulis setelah perintah kode.

```python
print("Hello, World!") #This is a comment
```

Python hanya menjalankan `print("Hello, World!")` dan mengabaikan teks setelah `#`.

### Menggunakan Comment untuk Menonaktifkan Kode

Comments dapat digunakan untuk mencegah suatu kode dieksekusi sementara.

```python
#print("Hello, World!")
print("Cheers, Mate!")
```

Output:

```text
Cheers, Mate!
```

Karena perintah pertama diawali `#`, Python tidak menjalankannya.

### 3\. Multiline Comments

Python tidak menyediakan sintaks khusus untuk membuat multiline comments.

Namun, terdapat dua cara yang dapat digunakan.

### Menggunakan `#` pada Setiap Baris

Setiap baris harus diawali dengan karakter `#`.

```python
#This is a comment
#written in
#more than just one line
print("Hello, World!")
```

### Menggunakan Multiline String

Multiline string dapat dibuat menggunakan tiga tanda kutip (`"""` atau `'''`).

```python
"""
This is a comment
written in
more than just one line
"""
print("Hello, World!")
```

Output:

```text
Hello, World!
```

String tersebut tidak ditampilkan karena tidak disimpan ke dalam variabel atau digunakan dalam ekspresi.

> Catatan: Multiline string bukan komentar secara teknis. Python tetap memperlakukannya sebagai string literal. Untuk membuat komentar multiline, penggunaan `#` pada setiap baris lebih disarankan.

### 4\. Exercise

Pertanyaan: Karakter apa yang digunakan untuk mendefinisikan comment dalam Python?

Pilihan:

* `'`

* `//`

* `#`

* `/*`

Jawaban: `#`

### 5\. Ringkasan

| Konsep              | Keterangan                                    |
| ------------------- | --------------------------------------------- |
| #                   | Menandai comment                              |
| Single-line comment | Comment dalam satu baris                      |
| Inline comment      | Comment di akhir baris kode                   |
| Multiline comment   | Menggunakan # pada setiap baris               |
| Multiline string    | Menggunakan """ atau '''                      |
| Fungsi comment      | Menjelaskan atau menonaktifkan kode sementara |

### 6\. Kesimpulan

Comments digunakan untuk memberikan penjelasan pada kode Python dan membantu meningkatkan keterbacaan program. Karakter `#` merupakan cara standar untuk membuat comment. Python tidak akan mengeksekusi teks yang ditandai sebagai comment.
