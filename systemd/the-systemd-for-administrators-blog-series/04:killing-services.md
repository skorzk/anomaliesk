### systemd for Administrators, Part IV

Tanggal: 19 November 2010 Topik: Menghentikan proses layanan (Killing Services)

### 1\. Pendahuluan

Menghentikan sebuah daemon sistem terlihat sederhana. Kita bisa menggunakan perintah seperti:

```bash
killall rsyslogd
```

Namun, pendekatan ini memiliki kelemahan karena akan menghentikan semua proses dengan nama tersebut, termasuk proses milik pengguna yang kebetulan memiliki nama sama.

Alternatif lainnya adalah menggunakan PID dari file `.pid`:

```bash
kill $(cat /var/run/syslogd.pid)
```

Cara ini lebih spesifik, tetapi masih memiliki masalah ketika sebuah layanan menjalankan banyak proses anak (child processes).

### 2\. Masalah Menghentikan Layanan Tradisional

Beberapa layanan seperti:

* Apache

* crond

* atd

Dapat membuat proses anak selama beroperasi.

Contohnya, Apache dapat menjalankan CGI scripts atau aplikasi server lainnya. Sementara itu, `crond` dan `atd` dapat menjalankan pekerjaan terjadwal.

Ketika proses utama dihentikan, proses anak belum tentu ikut berhenti.

Akibatnya:

* Proses anak bisa tetap berjalan.

* Proses dapat diadopsi oleh `init`.

* Proses yang tersisa menjadi lebih sulit dilacak dan dikelola.

### 3\. Solusi systemd: `systemctl kill`

systemd menyediakan perintah `systemctl kill` untuk mengirimkan sinyal kepada proses-proses dalam sebuah service.

Contoh:

```bash
systemctl kill crond.service
```

Perintah tersebut mengirimkan sinyal `SIGTERM` ke seluruh proses dalam service `crond`, bukan hanya proses utamanya.

### Mengirim sinyal tertentu

Kita juga dapat menentukan sinyal yang ingin dikirim.

Contoh menggunakan `SIGKILL`:

```bash
systemctl kill -s SIGKILL crond.service
```

Perbedaannya:

| Sinyal  | Fungsi                                                                   |
| ------- | ------------------------------------------------------------------------ |
| SIGTERM | Meminta proses berhenti secara normal                                    |
| SIGKILL | Menghentikan proses secara paksa                                         |
| SIGHUP  | Mengirim sinyal hangup, sering digunakan untuk memicu reload konfigurasi |

Catatan: `SIGKILL` tidak memberikan kesempatan kepada proses untuk melakukan pembersihan sebelum dihentikan.

### 4\. Mengirim Sinyal Hanya ke Proses Utama

Terkadang kita hanya ingin mengirimkan sinyal ke proses utama (main process), misalnya untuk meminta layanan memuat ulang konfigurasi menggunakan `SIGHUP`.

systemd menyediakan opsi `--kill-who=main`.

Contoh:

```bash
systemctl kill -s HUP --kill-who=main crond.service
```

Dengan opsi tersebut, sinyal hanya dikirimkan ke proses utama service.

### 5\. Perbedaan `systemctl stop` dan `systemctl kill`

Keduanya sama-sama berkaitan dengan penghentian layanan, tetapi mekanismenya berbeda.

| Perintah       | Cara kerja                                                            |
| -------------- | --------------------------------------------------------------------- |
| systemctl stop | Menghentikan service melalui mekanisme penghentian yang dikonfigurasi |
| systemctl kill | Mengirimkan sinyal langsung ke proses dalam service                   |

### `systemctl stop`

Perintah ini menggunakan mekanisme penghentian resmi yang dikonfigurasi melalui `ExecStop=` pada service file.

Biasanya, ini merupakan cara yang disarankan untuk menghentikan layanan.

```bash
systemctl stop crond.service
```

### `systemctl kill`

Perintah ini mengirimkan sinyal langsung ke proses dalam service.

Biasanya digunakan ketika:

* Kita membutuhkan sinyal tertentu.

* Mekanisme penghentian resmi tidak diperlukan.

* Service mengalami hang atau tidak merespons dengan benar.

Contoh:

```bash
systemctl kill -s SIGTERM crond.service
```

### 6\. Ringkasan

Kontribusi utama systemd dalam pengelolaan proses adalah kemampuannya mengelompokkan dan mengendalikan proses berdasarkan service.

Sebelum systemd, menghentikan sebuah daemon sering kali bergantung pada kemampuan daemon itu sendiri untuk menghentikan proses anaknya.

Dengan `systemctl kill`, systemd dapat mengirimkan sinyal ke proses-proses yang menjadi bagian dari service tersebut.

### Perintah penting

| Perintah                                           | Kegunaan                                        |
| -------------------------------------------------- | ----------------------------------------------- |
| systemctl kill nama.service                        | Mengirim SIGTERM ke proses service              |
| systemctl kill -s SIGKILL nama.service             | Mengirim SIGKILL                                |
| systemctl kill -s HUP --kill-who=main nama.service | Mengirim SIGHUP ke proses utama                 |
| systemctl stop nama.service                        | Menghentikan service melalui mekanisme resminya |

### Catatan versi modern

Artikel ini ditulis pada 2010. Beberapa detail opsi dan perilaku `systemctl kill` dapat berbeda pada versi systemd modern. Periksa dokumentasi lokal melalui:

```bash
man systemctl
```

Bagian yang relevan:

```bash
systemctl kill --help
```

Referensi: Lennart Poettering, systemd for Administrators, Part IV, 19 November 2010.
