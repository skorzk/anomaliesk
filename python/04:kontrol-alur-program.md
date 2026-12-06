### Bab 4. More Control Flow Tools (Kontrol Alur Program)

Bab ini membahas cara mengatur alur eksekusi program Python. Kamu akan mempelajari bagaimana program mengambil keputusan, melakukan perulangan, menghentikan perulangan, mencocokkan pola, dan membuat fungsi.

### 1\. Ringkasan Materi

| Materi         | Fungsi                                   |
| -------------- | ---------------------------------------- |
| if             | Menjalankan kode berdasarkan kondisi     |
| for            | Melakukan perulangan pada suatu koleksi  |
| range()        | Menghasilkan urutan angka                |
| break          | Menghentikan perulangan                  |
| continue       | Melewati satu iterasi                    |
| else pada loop | Dijalankan jika loop selesai tanpa break |
| pass           | Instruksi kosong sebagai placeholder     |
| match          | Memilih tindakan berdasarkan pola        |
| def            | Mendefinisikan fungsi                    |
| return         | Mengembalikan nilai dari fungsi          |

### 2\. Percabangan (`if Statements`)

Digunakan untuk membuat keputusan berdasarkan kondisi tertentu.

```python
umur = 18

if umur < 18:
    print("Belum dewasa")
elif umur == 18:
    print("Baru dewasa")
else:
    print("Sudah dewasa")
```

Penjelasan:

* `if`: memeriksa kondisi pertama.

* `elif`: memeriksa kondisi alternatif.

* `else`: dijalankan jika semua kondisi sebelumnya salah.

Intinya: `if` memungkinkan program mengambil keputusan.

### 3\. Perulangan (`for Statements`)

Digunakan untuk mengulang instruksi pada setiap elemen dalam sebuah koleksi.

```python
buah = ["Apel", "Jeruk", "Mangga"]

for item in buah:
    print(item)
```

Output:

```text
Apel
Jeruk
Mangga
```

Variabel `item` akan mengambil nilai setiap elemen secara berurutan.

Perhatian: Hindari mengubah koleksi yang sedang diiterasi secara langsung karena dapat menyebabkan hasil yang tidak terduga.

### 4\. Fungsi `range()`

Digunakan untuk menghasilkan urutan angka, biasanya bersama `for`.

```python
for i in range(5):
    print(i)
```

Output:

```text
0
1
2
3
4
```

Ada tiga parameter yang perlu diketahui:

```python
range(start, stop, step)
```

| Parameter | Keterangan                       |
| --------- | -------------------------------- |
| start     | Angka awal                       |
| stop      | Batas akhir, tidak ikut dihitung |
| step      | Jarak antarangka                 |

Contoh:

```python
range(2, 10, 2)
```

Hasil:

```text
2, 4, 6, 8
```

`range()` tidak langsung membuat list, melainkan menghasilkan objek iterable yang menyediakan angka ketika diiterasi. Ini lebih hemat memori.

### 5\. `break` dan `continue`

Keduanya digunakan untuk mengontrol jalannya perulangan.

break

Menghentikan perulangan secara langsung.

```python
for i in range(10):
    if i == 5:
        break
    print(i)
```

Output:

```text
0
1
2
3
4
```

continue

Melewati iterasi saat ini dan melanjutkan ke iterasi berikutnya.

```python
for i in range(5):
    if i == 2:
        continue
    print(i)
```

Output:

```text
0
1
3
4
```

Perbedaannya:

* `break` = keluar dari loop.

* `continue` = melewati iterasi sekarang.

### 6\. `else` pada Perulangan

Python memungkinkan penggunaan `else` pada `for` dan `while`.

Berbeda dari `else` pada `if`, bagian ini dijalankan ketika perulangan selesai secara normal tanpa menjalankan `break`.

```python
for i in range(5):
    print(i)
else:
    print("Perulangan selesai")
```

Jika loop dihentikan menggunakan `break`, bagian `else` tidak dijalankan.

Contoh penerapan: mencari bilangan prima.

```python
for n in range(2, 10):
    for x in range(2, n):
        if n % x == 0:
            break
    else:
        print(n, "adalah bilangan prima")
```

### 7\. `pass` Statements

`pass` merupakan instruksi yang tidak melakukan apa pun.

Biasanya digunakan sebagai placeholder ketika struktur kode sudah dibuat, tetapi implementasinya belum tersedia.

```python
def login():
    pass
```

Kode tersebut tetap valid meskipun fungsi belum memiliki implementasi.

### 8\. `match` Statements

`match` digunakan untuk mencocokkan suatu nilai dengan beberapa pola.

Konsepnya mirip `switch-case` pada bahasa pemrograman lain.

```python
status = 404

match status:
    case 200:
        print("Berhasil")
    case 404:
        print("Tidak ditemukan")
    case 500:
        print("Kesalahan server")
    case _:
        print("Status tidak diketahui")
```

Output:

```text
Tidak ditemukan
```

Keterangan:

* `match`: nilai yang akan diperiksa.

* `case`: pola yang dicocokkan.

* `_`: pola wildcard atau kondisi umum yang cocok dengan nilai apa pun.

Python juga mendukung pattern matching yang lebih kompleks, seperti tuple, list, dictionary, class, dan kondisi tambahan menggunakan `if` (guard).

### 9\. Mendefinisikan Fungsi (`Defining Functions`)

Fungsi adalah blok kode yang dibuat untuk menjalankan tugas tertentu dan dapat digunakan berulang kali.

Sintaks dasar:

```python
def nama_fungsi(parameter):
    # kode
    return hasil
```

Contoh:

```python
def sapa(nama):
    print("Halo", nama)

sapa("Bub")
```

Output:

```text
Halo Bub
```

### Parameter dan Argumen

* Parameter: variabel yang ditentukan ketika fungsi dibuat.

* Argumen: nilai yang diberikan ketika fungsi dipanggil.

```python
def tambah(a, b):  # parameter
    return a + b

hasil = tambah(5, 3)  # argumen
print(hasil)
```

Output:

```text
8
```

### `return`

Digunakan untuk mengembalikan nilai dari fungsi.

```python
def kuadrat(angka):
    return angka * angka

hasil = kuadrat(4)
print(hasil)
```

Output:

```text
16
```

Jika fungsi tidak menggunakan `return`, Python secara otomatis mengembalikan `None`.

### Docstring

Docstring merupakan dokumentasi singkat yang ditulis di dalam fungsi.

```python
def tambah(a, b):
    """Menjumlahkan dua angka."""
    return a + b
```

Docstring membantu menjelaskan tujuan dan cara penggunaan fungsi.

### 10\. More on Defining Functions

Bagian ini membahas fitur lanjutan dalam penggunaan fungsi.

| Fitur                    | Penjelasan                                          |
| ------------------------ | --------------------------------------------------- |
| Default Argument Values  | Parameter memiliki nilai bawaan                     |
| Keyword Arguments        | Argumen diberikan berdasarkan nama parameter        |
| Positional Arguments     | Argumen diberikan berdasarkan urutan                |
| Positional-Only          | Parameter hanya dapat diberikan berdasarkan posisi  |
| Keyword-Only             | Parameter hanya dapat diberikan berdasarkan nama    |
| Arbitrary Argument Lists | Menerima jumlah argumen yang tidak ditentukan       |
| Unpacking Argument Lists | Membongkar koleksi menjadi argumen                  |
| Lambda Expressions       | Membuat fungsi anonim                               |
| Documentation Strings    | Memberikan dokumentasi fungsi                       |
| Function Annotations     | Memberikan informasi tipe pada parameter dan return |

### 10.1 Default Argument Values

Parameter dapat memiliki nilai bawaan.

```python
def sapa(nama="Teman"):
    print("Halo", nama)

sapa()
sapa("Budi")
```

Output:

```text
Halo Teman
Halo Budi
```

### 10.2 Keyword Arguments

Argumen diberikan dengan menyebutkan nama parameternya.

```python
def perkenalan(nama, umur):
    print(nama, umur)

perkenalan(umur=20, nama="Budi")
```

Urutan argumen tidak harus mengikuti urutan parameter jika menggunakan keyword arguments.

### 10.3 Special Parameters

Python memiliki aturan khusus dalam menentukan cara parameter diberikan.

* Positional-or-Keyword: bisa menggunakan posisi maupun nama.

* Positional-Only: hanya menggunakan posisi.

* Keyword-Only: hanya menggunakan nama.

Contoh:

```python
def contoh(a, /, b, *, c):
    print(a, b, c)

contoh(1, 2, c=3)
```

Simbol:

* `/` menandai parameter positional-only.

* `*` menandai parameter keyword-only setelahnya.

### 10.4 Arbitrary Argument Lists

Digunakan ketika jumlah argumen tidak diketahui sebelumnya.

```python
def jumlahkan(*angka):
    return sum(angka)

print(jumlahkan(1, 2, 3, 4))
```

Output:

```text
10
```

`*angka` mengumpulkan argumen positional menjadi tuple.

Sedangkan `**kwargs` mengumpulkan keyword arguments menjadi dictionary.

### 10.5 Unpacking Argument Lists

Digunakan untuk membongkar koleksi menjadi argumen fungsi.

```python
def tambah(a, b):
    return a + b

angka = [5, 10]

print(tambah(*angka))
```

Output:

```text
15
```

### 10.6 Lambda Expressions

Lambda merupakan cara membuat fungsi anonim dalam satu ekspresi.

```python
kuadrat = lambda x: x * x

print(kuadrat(5))
```

Output:

```text
25
```

Cocok untuk fungsi sederhana, bukan pengganti semua fungsi `def`.

### 10.7 Documentation Strings

Digunakan untuk memberikan dokumentasi pada fungsi.

```python
def luas_persegi(sisi):
    """Menghitung luas persegi."""
    return sisi * sisi
```

### 10.8 Function Annotations

Digunakan untuk memberikan informasi tipe pada parameter dan nilai kembalian fungsi.

```python
def tambah(a: int, b: int) -> int:
    return a + b
```

Keterangan:

* `a: int`: parameter diharapkan berupa integer.

* `b: int`: parameter diharapkan berupa integer.

* `-> int`: hasil fungsi diharapkan berupa integer.

Annotations tidak otomatis memaksa Python memeriksa tipe tersebut saat runtime.

### 11\. Intermezzo: Coding Style

Bagian ini membahas gaya penulisan kode agar mudah dibaca dan dipelihara.

Beberapa prinsip penting:

* Gunakan indentasi 4 spasi.

* Gunakan nama variabel yang jelas.

* Pisahkan fungsi berdasarkan tanggung jawabnya.

* Gunakan komentar seperlunya.

* Gunakan docstring untuk mendokumentasikan fungsi.

* Ikuti panduan PEP 8.

Contoh:

```python
# Kurang jelas
def f(x):
    return x * 2

# Lebih jelas
def kalikan_dua(angka):
    """Mengalikan angka dengan dua."""
    return angka * 2
```

### 12\. Peta Konsep Bab 4

```mermaid
flowchart TD
    A["More Control Flow Tools"]

    A --> B["Percabangan"]
    A --> C["Perulangan"]
    A --> D["Pattern Matching"]
    A --> E["Fungsi"]
    A --> F["Coding Style"]

    B --> B1["if"]
    B --> B2["elif"]
    B --> B3["else"]

    C --> C1["for"]
    C --> C2["range"]
    C --> C3["break"]
    C --> C4["continue"]
    C --> C5["else pada loop"]
    C --> C6["pass"]

    D --> D1["match"]
    D --> D2["case"]
    D --> D3["Wildcard"]

    E --> E1["def"]
    E --> E2["Parameter dan Argumen"]
    E --> E3["return"]
    E --> E4["Lambda"]
    E --> E5["Annotations"]
    E --> E6["Docstring"]

    F --> F1["PEP 8"]
```

### 13\. Hal yang Harus Dipahami

Sebelum melanjutkan ke Bab 5, pastikan kamu memahami konsep berikut:

* Membedakan `if`, `elif`, dan `else`.

* Memahami cara kerja `for`.

* Memahami parameter `range()`.

* Membedakan `break` dan `continue`.

* Memahami `else` pada perulangan.

* Mengetahui kegunaan `pass`.

* Memahami cara kerja `match-case`.

* Membuat fungsi menggunakan `def`.

* Memahami parameter, argumen, dan `return`.

* Memahami dasar `*args` dan `**kwargs`.

* Mengenal lambda dan function annotations.

### 14\. Kesimpulan

Bab 4 memperkenalkan tiga kemampuan penting dalam pemrograman:

* Decision Making: program dapat mengambil keputusan menggunakan percabangan.

* Iteration: program dapat mengulang pekerjaan menggunakan perulangan.

* Code Reusability: program dapat menyimpan logika dalam fungsi agar bisa digunakan kembali.

Ketiganya merupakan fondasi untuk membangun program Python yang lebih kompleks.
