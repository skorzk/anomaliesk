### systemd for Administrators, Part II

### Mengetahui service pemilik suatu proses (Which Service Owns Which Processes?)

Artikel kedua membahas bagaimana systemd mengelompokkan proses berdasarkan service yang menjalankannya.

Masalah yang ingin diselesaikan adalah kesulitan administrator Linux dalam mengetahui proses mana yang dimiliki oleh service tertentu.

### 1\. Permasalahan dalam manajemen proses

Dalam sistem Linux, terdapat banyak proses yang berjalan secara bersamaan.

Beberapa service bahkan menjalankan proses tambahan (worker processes) untuk menangani tugas tertentu.

Contohnya:

* Apache dapat menjalankan proses CGI.

* Cron dapat menjalankan program milik pengguna.

* NetworkManager dapat menjalankan proses tambahan untuk mengelola koneksi jaringan.

Akibatnya, ketika administrator menjalankan:

```bash
ps aux
```

Daftar proses bisa menjadi sangat panjang dan sulit dipahami.

### Mengapa process tree tidak selalu cukup?

Linux memiliki hubungan parent-child antarproses.

Administrator dapat melihat hubungan tersebut menggunakan:

```bash
ps xaf
```

Namun, pendekatan ini memiliki keterbatasan:

* Ketika parent process berhenti, child process dapat diadopsi oleh PID 1.

* Informasi hubungan proses sebelumnya bisa hilang.

* Proses dapat melakukan double fork sehingga hubungan dengan proses awal tidak lagi terlihat.

* Nama proses dapat diubah sehingga lebih sulit dikenali.

Dengan demikian, process tree tidak selalu bisa digunakan untuk menentukan service pemilik suatu proses.

### 2\. Solusi systemd: Control Groups (cgroups)

systemd menggunakan mekanisme bernama Control Groups (cgroups) untuk mengelompokkan proses berdasarkan service yang menjalankannya.

### Apa itu cgroups?

Control Groups merupakan mekanisme kernel Linux untuk mengelompokkan proses ke dalam struktur hierarki.

Setiap kelompok dapat diberikan identitas dan digunakan untuk mengelola sekumpulan proses.

Dalam konteks systemd, cgroups memiliki beberapa fungsi:

* Mengelompokkan proses berdasarkan service.

* Mempertahankan identitas kelompok meskipun proses membuat child process.

* Memudahkan administrator mengidentifikasi pemilik proses.

* Memungkinkan pengelolaan proses dalam satu kelompok secara terpusat.

Ilustrasi hierarki proses

systemd

PID 1

nginx.service

Master process

Worker process 1

Worker process 2

sshd.service

SSH daemon

SSH session

Child process

Ilustrasi konseptual: setiap service memiliki kelompok proses tersendiri.

Hal menariknya adalah ketika suatu proses membuat proses turunan, proses tersebut secara otomatis menjadi anggota cgroup yang sama.

Proses biasa juga tidak dapat begitu saja keluar dari cgroup tanpa hak akses yang sesuai.

Karena itu, pengelompokan ini lebih dapat diandalkan daripada hanya mengandalkan hubungan parent-child.

### 3\. Melihat proses berdasarkan cgroup menggunakan ps

Artikel memperkenalkan perintah berikut:

```bash
ps xawf -eo pid,user,cgroup,args
```

Perintah ini menampilkan daftar proses beserta informasi cgroup masing-masing.

### Memahami opsi perintah

| Opsi | Fungsi                                                   |
| ---- | -------------------------------------------------------- |
| x    | Menampilkan proses tanpa terminal pengendali.            |
| a    | Menampilkan proses milik berbagai pengguna.              |
| w    | Memperlebar tampilan agar argumen proses lebih terlihat. |
| f    | Menampilkan format hierarki proses.                      |
| -e   | Memilih seluruh proses.                                  |
| -o   | Menentukan kolom output.                                 |

Kolom yang digunakan:

| Kolom  | Fungsi                              |
| ------ | ----------------------------------- |
| pid    | Process ID.                         |
| user   | Pemilik proses.                     |
| cgroup | Control group tempat proses berada. |
| args   | Perintah beserta argumennya.        |

Contoh output:

```text
PID    USER    CGROUP                     COMMAND
1171   root    /system.slice/Network...   NetworkManager
4028   root    /system.slice/Network...   dhclient
1362   root    /system.slice/sshd...      sshd
```

Catatan: format cgroup di atas merupakan ilustrasi modern. Output artikel tahun 2010 menggunakan format hierarki cgroup lama.

### Membuat alias psc

Penulis merekomendasikan membuat alias agar perintah tersebut lebih mudah digunakan.

```bash
alias psc='ps xawf -eo pid,user,cgroup,args'
```

Setelah itu, cukup jalankan:

```bash
psc
```

Untuk menjadikannya permanen, masukkan alias tersebut ke konfigurasi shell, misalnya:

```bash
# Bash
~/.bashrc
```

Kemudian muat ulang:

```bash
source ~/.bashrc
```

### 4\. Melihat hierarki cgroup menggunakan systemd-cgls

Selain menggunakan `ps`, systemd juga menyediakan perintah:

```bash
systemd-cgls
```

Perintah ini menampilkan hierarki cgroup dalam bentuk pohon.

Contoh sederhana:

```text
Control group /
├── system.slice
│   ├── sshd.service
│   │   └── sshd
│   ├── NetworkManager.service
│   │   ├── NetworkManager
│   │   └── dhclient
│   └── nginx.service
│       ├── nginx
│       ├── worker 1
│       └── worker 2
│
└── user.slice
    └── user-1000.slice
        └── session-1.scope
            └── bash
```

Dengan tampilan ini, administrator dapat memahami hubungan antara kelompok proses dan service secara visual.

Catatan: `systemd-cgls` merupakan tool yang diperkenalkan dalam artikel ini. Pada sistem modern, perintah tersebut masih tersedia pada banyak distribusi yang menggunakan systemd.

### 5\. Perbandingan kedua pendekatan

| Aspek             | ps            | systemd-cgls         |
| ----------------- | ------------- | -------------------- |
| Informasi PID     | Ya            | Ya                   |
| Informasi user    | Ya            | Tidak menjadi fokus  |
| Informasi cgroup  | Ya            | Ya                   |
| Tampilan hierarki | Process tree  | Cgroup tree          |
| Fokus             | Detail proses | Pengelompokan proses |

Keduanya memiliki fungsi yang saling melengkapi.

### 6\. Perintah penting

| Perintah                         | Fungsi                         |
| -------------------------------- | ------------------------------ |
| ps aux                           | Melihat daftar proses.         |
| ps xaf                           | Melihat hierarki proses.       |
| ps xawf -eo pid,user,cgroup,args | Melihat proses beserta cgroup. |
| systemd-cgls                     | Melihat hierarki cgroup.       |

### Kesimpulan

Artikel kedua memperkenalkan penggunaan cgroups sebagai mekanisme untuk mengelompokkan proses berdasarkan service.

Masalah yang sebelumnya sulit diselesaikan menggunakan process tree dapat ditangani dengan lebih baik melalui cgroups.

Dua alat yang diperkenalkan:

* `ps`: Menampilkan detail proses beserta informasi cgroup.

* `systemd-cgls`: Menampilkan hierarki cgroup dalam bentuk pohon.

Konsep terpenting: hubungan proses parent-child tidak selalu menunjukkan service pemilik proses. Cgroups memberikan cara yang lebih konsisten untuk mengidentifikasi dan mengelola kelompok proses.

### Catatan tambahan: Relevansi dengan systemd modern

Beberapa hal yang perlu kamu ketahui:

* systemd modern umumnya menggunakan hierarki cgroup v2.

* `systemd-cgls` masih digunakan untuk memeriksa hierarki cgroup.

* `systemctl status nama.service` juga dapat memperlihatkan informasi proses dan cgroup suatu service.

* `systemd-cgls nama.service` dapat digunakan untuk memeriksa hierarki cgroup unit tertentu pada versi yang mendukungnya.

### Referensi

* Lennart Poettering, systemd for Administrators, Part II, 8 September 2010.

* Topik lanjutan: Linux Process Management dan Control Groups (cgroups).

Materi 2 selesai

Urutan belajar systemd sejauh ini:

* Part I: Verifying Bootup

* Part II: Which Service Owns Which Processes?

Materi berikutnya akan lebih mudah dipahami jika kamu sudah mengerti hubungan antara process, PID, parent-child process, dan cgroups.
