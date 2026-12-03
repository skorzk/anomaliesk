### systemd for Administrators, Part 1

### Memverifikasi proses boot (Verifying Bootup)

Seperti yang kita ketahui, systemd merupakan sistem init baru yang digunakan Fedora mulai versi F14 dan juga mulai diadopsi oleh distribusi Linux lainnya, seperti openSUSE.

Bagi administrator sistem, systemd menyediakan berbagai fitur baru yang membantu meningkatkan proses administrasi sistem.

Artikel ini merupakan bagian pertama dari serangkaian artikel yang membahas fitur-fitur systemd.

### Memverifikasi proses boot

Secara tradisional, ketika Linux melakukan booting, pengguna akan melihat banyak pesan yang muncul di layar.

Pesan tersebut memberikan informasi mengenai setiap service yang dijalankan selama proses booting, termasuk apakah service berhasil dijalankan atau mengalami kegagalan.

Biasanya ditampilkan menggunakan indikator:

* `[ OK ]` : Service berhasil dijalankan.

* `[ FAILED ]` : Service gagal dijalankan.

Namun, seiring berkembangnya teknologi booting yang semakin cepat dan berjalan secara paralel, pesan tersebut semakin sulit dibaca. Bahkan, terkadang tidak terlihat sama sekali karena penggunaan graphical boot splash seperti Plymouth.

Untuk mengatasi masalah tersebut, systemd menyediakan fitur yang dapat melacak dan menyimpan status setiap service, baik selama proses startup maupun ketika sistem sedang berjalan.

Informasi yang dicatat meliputi:

* Service berhasil dijalankan.

* Service berhenti dengan exit code bukan nol.

* Service mengalami timeout.

* Service berhenti secara tidak normal, misalnya akibat segmentation fault.

Dengan demikian, administrator dapat memeriksa kondisi service kapan saja tanpa harus melihat pesan booting.

### 1\. Memeriksa seluruh unit systemd

Gunakan perintah:

```bash
systemctl
```

Perintah tersebut menampilkan daftar seluruh unit yang dikelola systemd, termasuk:

* `.service` : Mengelola service.

* `.socket` : Mengelola socket activation.

* `.mount` : Mengelola filesystem mount.

* `.automount` : Mengelola automount.

* `.device` : Merepresentasikan perangkat.

* `.target` : Mengelompokkan unit untuk mencapai kondisi sistem tertentu.

* `.swap` : Mengelola swap.

Contoh output:

```text
UNIT                LOAD     ACTIVE   SUB       DESCRIPTION
sshd.service        loaded   active   running   OpenSSH Server
dbus.service        loaded   active   running   D-Bus System Message Bus
cups.service        loaded   active   running   CUPS Printing Service
```

### Memahami kolom output

| Kolom       | Penjelasan                                    |
| ----------- | --------------------------------------------- |
| UNIT        | Nama unit systemd.                            |
| LOAD        | Status pemuatan konfigurasi unit.             |
| ACTIVE      | Status aktivasi tingkat tinggi.               |
| SUB         | Status operasional yang lebih spesifik.       |
| JOB         | Pekerjaan yang sedang menunggu atau diproses. |
| DESCRIPTION | Deskripsi unit.                               |

Perbedaan ACTIVE dan SUB:

* `ACTIVE` memberikan gambaran umum kondisi unit.

* `SUB` memberikan kondisi yang lebih spesifik sesuai jenis unit.

Contohnya:

```text
ACTIVE: active
SUB: running
```

Artinya service sedang aktif dan prosesnya berjalan.

### 2\. Memeriksa status service tertentu

Untuk memeriksa informasi lebih detail mengenai suatu service, gunakan:

```bash
systemctl status nama-service.service
```

Contoh:

```bash
systemctl status sshd.service
```

Perintah tersebut menampilkan informasi seperti:

* Nama dan deskripsi service.

* Lokasi file konfigurasi unit.

* Status service.

* PID proses utama.

* Informasi error jika terjadi kegagalan.

Contoh gambaran output:

```text
sshd.service - OpenSSH Server
     Loaded: loaded
     Active: active (running)
       Main PID: 1234
```

### 3\. Memahami status kegagalan service

Dalam artikel aslinya, terdapat contoh service `ntpd.service` yang mengalami kegagalan.

Ketika menjalankan:

```bash
systemctl status ntpd.service
```

Hasilnya menunjukkan:

```text
ntpd.service - Network Time Service
     Loaded: loaded
     Active: maintenance
       Main: 953 (code=exited, status=255)
```

Informasi tersebut menunjukkan bahwa:

* Service berhasil dimuat.

* Service mengalami masalah ketika berjalan.

* Proses utama menggunakan PID `953`.

* Proses berhenti dengan exit status `255`.

Dengan informasi ini, administrator dapat mengetahui bahwa service mengalami masalah tanpa harus mengandalkan pesan yang muncul saat booting.

Catatan: `maintenance` merupakan istilah status pada versi systemd lama yang digunakan dalam artikel tahun 2010. Versi systemd modern menggunakan status seperti `failed`.

### 4\. Perintah yang perlu dipahami

| Perintah                      | Fungsi                                               |
| ----------------------------- | ---------------------------------------------------- |
| systemctl                     | Menampilkan daftar unit.                             |
| systemctl --all               | Menampilkan seluruh unit, termasuk yang tidak aktif. |
| systemctl status              | Menampilkan status sistem atau unit.                 |
| systemctl status nama.service | Memeriksa service tertentu.                          |

### Kesimpulan

Fitur utama yang dibahas dalam artikel ini adalah kemampuan systemd untuk melacak dan menyimpan status service.

Sebelumnya, administrator harus memperhatikan pesan booting untuk mengetahui apakah suatu service berhasil dijalankan.

Dengan systemd, informasi tersebut dapat diperiksa kapan saja menggunakan:

```bash
systemctl
systemctl status nama-service.service
```

Hal ini membuat proses troubleshooting menjadi lebih mudah karena administrator dapat mengetahui kondisi service, termasuk kegagalan yang terjadi ketika sistem sedang berjalan.

### Catatan pembelajaran

Materi 1 selesai

Konsep utama yang perlu dipahami:

* systemd mengelola berbagai jenis unit, bukan hanya service.

* `systemctl` digunakan untuk melihat kondisi unit.

* `systemctl status` digunakan untuk memeriksa detail unit.

* Status `ACTIVE` dan `SUB` memiliki fungsi berbeda.

* systemd dapat mencatat kegagalan service selama startup maupun runtime.

Referensi: Lennart Poettering, systemd for Administrators, Part 1, 23 Agustus 2010.
