### systemd for Administrators, Part III

### Mengubah SysV Init Script menjadi systemd Service File

Artikel ketiga membahas cara mengonversi service lama yang menggunakan SysV init script menjadi konfigurasi native systemd.

Topik ini penting karena kita mulai belajar bukan hanya menggunakan systemd, tetapi juga memahami cara membuat dan mengonfigurasi service sendiri.

### 1\. Memahami SysV Init Script

Secara tradisional, Linux menggunakan SysV init script untuk menjalankan dan mengelola service (daemon).

SysV init script merupakan program berbasis Bourne Shell yang biasanya berada di:

```text
/etc/rc.d/init.d/
```

Script tersebut menerima beberapa argumen standar untuk mengontrol service:

| Perintah | Fungsi                    |
| -------- | ------------------------- |
| start    | Menjalankan service.      |
| stop     | Menghentikan service.     |
| restart  | Memulai ulang service.    |
| status   | Memeriksa status service. |

Contoh penggunaan:

```bash
/etc/init.d/sshd start
/etc/init.d/sshd stop
/etc/init.d/sshd restart
```

Ketika perintah `start` dijalankan, script biasanya memanggil binary daemon yang kemudian membuat proses berjalan di background.

### Kekurangan SysV Init Script

Menurut penulis, terdapat beberapa kekurangan:

* Script shell cenderung lebih lambat.

* Konfigurasi sering kali terlalu panjang.

* Sulit dibaca dan dipelihara.

* Pengaturan eksekusi paralel lebih rumit.

* Pengawasan proses (process supervision) tidak optimal.

* Pengaturan lingkungan eksekusi tidak fleksibel.

systemd tetap menyediakan kompatibilitas dengan SysV init script, tetapi penulis merekomendasikan penggunaan native systemd service file.

Keuntungannya adalah konfigurasi service menjadi lebih ringkas dan konsisten antar-distribusi Linux yang menggunakan systemd.

### 2\. Mengenal systemd Service File

systemd menggunakan file konfigurasi dengan ekstensi:

```text
.service
```

Contoh:

```text
abrtd.service
```

File tersebut menentukan bagaimana systemd menjalankan, mengelola, dan mengawasi suatu service.

Untuk memahami proses konversi, artikel menggunakan ABRT sebagai contoh.

ABRT (Automatic Bug Reporting Tool) merupakan service yang bertugas mengumpulkan informasi crash aplikasi.

Binary yang digunakan:

```text
/usr/sbin/abrtd
```

### Mengidentifikasi informasi dari SysV Script

Langkah pertama bukan langsung menulis konfigurasi, melainkan membaca script lama dan mengambil informasi yang benar-benar diperlukan.

Dari SysV init script ABRT, penulis menemukan:

| Informasi   | Nilai                          |
| ----------- | ------------------------------ |
| Description | Daemon to detect crashing apps |
| Dependency  | syslog                         |
| Runlevel    | 3 dan 5                        |
| Binary      | /usr/sbin/abrtd                |

Sebagian besar isi script lainnya merupakan kode boilerplate, seperti:

* Pengelolaan lock file.

* Pengaturan urutan startup.

* Menampilkan pesan status.

* Memproses argumen `start`, `stop`, dan `restart`.

Informasi tersebut tidak perlu diterjemahkan satu per satu karena systemd sudah menyediakan mekanisme tersendiri.

### 3\. Struktur systemd Service File

Berikut konfigurasi pertama yang dibuat dalam artikel:

```ini
[Unit]
Description=Daemon to detect crashing apps
After=syslog.target

[Service]
ExecStart=/usr/sbin/abrtd
Type=forking

[Install]
WantedBy=multi-user.target
```

Service file tersebut memiliki tiga bagian utama.

### A. `[Unit]`

Bagian ini berisi informasi umum mengenai unit.

```ini
[Unit]
Description=Daemon to detect crashing apps
After=syslog.target
```

| Directive    | Fungsi                                              |
| ------------ | --------------------------------------------------- |
| Description= | Memberikan deskripsi unit.                          |
| After=       | Mengatur urutan startup relatif terhadap unit lain. |

Memahami `After=`

```ini
After=syslog.target
```

Artinya, jika kedua unit dijalankan, ABRT akan dijalankan setelah `syslog.target`.

Penting: `After=` hanya mengatur urutan. Directive ini tidak otomatis menyebabkan syslog dijalankan.

Jika ingin menarik unit lain sebagai dependency, terdapat directive seperti `Wants=` dan `Requires=`.

### B. `[Service]`

Bagian ini berisi konfigurasi khusus service.

```ini
[Service]
ExecStart=/usr/sbin/abrtd
Type=forking
```

| Directive  | Fungsi                                                                                       |
| ---------- | -------------------------------------------------------------------------------------------- |
| ExecStart= | Menentukan program yang dijalankan ketika service dimulai.                                   |
| Type=      | Menentukan mekanisme systemd dalam mengetahui bahwa service telah selesai melakukan startup. |

Memahami `ExecStart=`

```ini
ExecStart=/usr/sbin/abrtd
```

Menentukan binary yang akan dieksekusi oleh systemd.

Memahami `Type=forking`

```ini
Type=forking
```

Digunakan untuk daemon tradisional yang melakukan fork dan melepaskan diri dari proses awal.

Systemd menunggu proses awal selesai melakukan fork, kemudian mengidentifikasi proses daemon yang masih berjalan.

### C. `[Install]`

Bagian ini menentukan bagaimana service diintegrasikan ke dalam proses aktivasi sistem.

```ini
[Install]
WantedBy=multi-user.target
```

| Directive | Fungsi                                                                                              |
| --------- | --------------------------------------------------------------------------------------------------- |
| WantedBy= | Menentukan target yang akan menarik service ketika service diaktifkan menggunakan systemctl enable. |

`multi-user.target` merupakan target sistem untuk mode multi-user.

Target ini secara umum berkaitan dengan SysV runlevel 3.

### 4\. Menginstal dan Menguji Service

Setelah konfigurasi selesai, simpan file sebagai:

```text
/etc/systemd/system/abrtd.service
```

Kemudian jalankan langkah berikut.

1\. Memuat ulang konfigurasi systemd

```bash
sudo systemctl daemon-reload
```

Perintah ini membuat systemd membaca ulang konfigurasi unit.

2\. Menjalankan service

```bash
sudo systemctl start abrtd.service
```

3\. Memeriksa status

```bash
systemctl status abrtd.service
```

4\. Menghentikan service

```bash
sudo systemctl stop abrtd.service
```

5\. Mengaktifkan service saat booting

```bash
sudo systemctl enable abrtd.service
```

Perbedaan penting:

* `start`: Menjalankan service sekarang.

* `enable`: Mengatur agar service diaktifkan melalui mekanisme boot atau target terkait.

* `daemon-reload`: Memuat ulang konfigurasi unit.

Ketiganya memiliki fungsi berbeda.

### 5\. Meningkatkan Konfigurasi Service

Penulis kemudian memperbarui konfigurasi awal menjadi:

```ini
[Unit]
Description=ABRT Automated Bug Reporting Tool
After=syslog.target

[Service]
Type=dbus
BusName=com.redhat.abrt
ExecStart=/usr/sbin/abrtd -d -s

[Install]
WantedBy=multi-user.target
```

Terdapat dua perubahan penting:

* Deskripsi service diperjelas.

* `Type=forking` diganti menjadi `Type=dbus`.

### Mengapa menggunakan Type=dbus?

Pada konfigurasi sebelumnya, ABRT menggunakan mekanisme daemon tradisional yang melakukan fork.

Namun, systemd memiliki kemampuan untuk mengawasi proses secara langsung.

Agar pengawasan lebih efektif, penulis mengubah ABRT supaya tidak melakukan daemonizing dan menggunakan D-Bus sebagai indikator bahwa service telah selesai melakukan inisialisasi.

Konfigurasinya:

```ini
Type=dbus
BusName=com.redhat.abrt
ExecStart=/usr/sbin/abrtd -d -s
```

| Directive  | Fungsi                                                                     |
| ---------- | -------------------------------------------------------------------------- |
| Type=dbus  | Menandakan service siap ketika nama D-Bus yang ditentukan telah diperoleh. |
| BusName=   | Menentukan nama yang harus diperoleh service pada D-Bus.                   |
| ExecStart= | Menjalankan ABRT dengan argumen tambahan.                                  |

Dengan pendekatan ini, systemd dapat mengetahui kapan service siap dan mengawasi proses utamanya dengan lebih baik.

### 6\. Fitur Tambahan systemd

Penulis juga memperkenalkan beberapa konfigurasi tambahan.

### Restart

Artikel menyebutkan:

```ini
Restart=restart-always
```

Namun, perlu koreksi: nilai tersebut bukan nilai valid pada systemd modern.

Contoh yang benar:

```ini
Restart=always
```

Directive ini membuat systemd mencoba menjalankan kembali service ketika prosesnya berhenti.

### OOMScoreAdjust

```ini
OOMScoreAdjust=-500
```

Mengatur nilai penyesuaian skor proses terhadap keputusan Linux Out-Of-Memory Killer.

Nilai negatif membuat proses relatif lebih kecil kemungkinannya dipilih sebagai korban ketika sistem kehabisan memori.

### CPUSchedulingPolicy

```ini
CPUSchedulingPolicy=idle
```

Mengatur kebijakan penjadwalan CPU agar proses dijalankan dengan prioritas idle.

Ini berguna untuk pekerjaan background yang tidak membutuhkan respons cepat.

### 7\. Perbandingan SysV dan systemd

SysV Init Script

Tradisional

```bash
#!/bin/sh
case "$1" in
  start)
    /usr/sbin/abrtd
    ;;
  stop)
    # stop service
    ;;
  restart)
    # restart service
    ;;
esac
```

systemd Service File

Native systemd

```ini
[Unit]
Description=ABRT

[Service]
ExecStart=/usr/sbin/abrtd
Type=forking

[Install]
WantedBy=multi-user.target
```

Ilustrasi perbedaan pendekatan konfigurasi, bukan implementasi lengkap.

| Aspek               | SysV         | systemd         |
| ------------------- | ------------ | --------------- |
| Format              | Shell script | Unit file       |
| Startup             | Script       | ExecStart=      |
| Dependency          | LSB header   | Unit directives |
| Process supervision | Terbatas     | Terintegrasi    |
| Konfigurasi         | Imperatif    | Deklaratif      |
| Aktivasi boot       | Runlevel     | Target          |

### 8\. Perintah dan directive penting

| Komponen             | Fungsi                              |
| -------------------- | ----------------------------------- |
| [Unit]               | Informasi umum unit.                |
| [Service]            | Konfigurasi service.                |
| [Install]            | Konfigurasi instalasi dan aktivasi. |
| Description=         | Deskripsi unit.                     |
| After=               | Mengatur urutan startup.            |
| ExecStart=           | Perintah untuk menjalankan service. |
| Type=                | Mekanisme startup service.          |
| BusName=             | Nama D-Bus service.                 |
| WantedBy=            | Target aktivasi.                    |
| Restart=             | Kebijakan restart.                  |
| OOMScoreAdjust=      | Penyesuaian skor OOM.               |
| CPUSchedulingPolicy= | Kebijakan penjadwalan CPU.          |

### Kesimpulan

Artikel ketiga mengajarkan cara mengubah SysV init script menjadi native systemd service file.

Inti prosesnya:

* Membaca SysV init script.

* Mengidentifikasi binary, dependency, dan informasi startup.

* Menentukan directive yang sesuai.

* Membuat file `.service`.

* Memuat ulang konfigurasi systemd.

* Menguji dan mengaktifkan service.

Hal terpenting yang perlu dipahami adalah bahwa systemd tidak sekadar mengganti format script. systemd menyediakan mekanisme pengelolaan service, dependency, startup, dan process supervision yang lebih terintegrasi.

### Catatan belajar

Materi 3 selesai

Urutan materi systemd:

* Part I: Verifying Bootup

* Part II: Which Service Owns Which Processes?

* Part III: Converting SysV Init Scripts

Konsep yang mulai kita bangun:

* Unit dan service.

* cgroups dan process supervision.

* Unit dependencies.

* Service types.

* systemd service configuration.

* Target dan boot activation.

Catatan versi: Artikel ini diterbitkan pada 2010. Beberapa contoh merupakan konfigurasi historis. Untuk praktik di Linux modern, selalu periksa dokumentasi `systemd.service(5)`, `systemd.unit(5)`, dan `systemd.exec(5)` sesuai versi distribusi yang digunakan.
