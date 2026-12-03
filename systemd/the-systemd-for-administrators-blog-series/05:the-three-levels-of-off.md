### systemd for Administrators, Part V

Tanggal: 2 Maret 2011 Topik: Tiga Tingkatan Menonaktifkan Layanan (The Three Levels of "Off")

### 1\. Pendahuluan

Dalam systemd, terdapat tiga tingkatan untuk menonaktifkan sebuah service atau unit:

* `stop` – menghentikan service yang sedang berjalan.

* `disable` – menonaktifkan pemicu otomatis service.

* `mask` – memblokir service agar tidak dapat dijalankan, termasuk secara manual.

Ketiganya memiliki fungsi berbeda. Memahami perbedaannya penting agar tidak salah mengelola layanan sistem.

### 2\. Tingkat Pertama: `stop`

Perintah `stop` digunakan untuk menghentikan instance service yang sedang berjalan.

Contoh:

```bash
systemctl stop ntpd.service
```

Perintah ini hanya menghentikan service saat itu. Jika service diminta berjalan kembali melalui mekanisme aktivasi, systemd masih dapat menjalankannya.

Pemicu aktivasi dapat berupa:

* Aktivasi manual.

* Socket activation.

* Bus activation.

* Aktivasi saat boot.

* Aktivasi melalui perangkat keras.

Pada sistem berbasis SysV, perintah yang kurang lebih setara adalah:

```bash
service ntpd stop
```

Karakteristik `stop`:

* Menghentikan service yang sedang berjalan.

* Tidak menonaktifkan aktivasi otomatis.

* Bersifat sementara.

* Service masih bisa dijalankan kembali.

### 3\. Tingkat Kedua: `disable`

Perintah `disable` digunakan untuk melepaskan service dari pemicu aktivasi otomatisnya.

Contoh:

```bash
systemctl disable ntpd.service
```

Setelah dinonaktifkan, service tidak lagi diaktifkan melalui mekanisme yang bergantung pada konfigurasi enablement-nya, seperti aktivasi saat boot.

Namun, service masih dapat dijalankan secara manual:

```bash
systemctl start ntpd.service
```

Pada sistem Fedora tradisional, perintah yang kurang lebih setara adalah:

```bash
chkconfig ntpd off
```

Karakteristik `disable`:

* Menonaktifkan konfigurasi aktivasi otomatis.

* Tidak otomatis menghentikan service yang sedang berjalan.

* Service masih dapat dijalankan secara manual.

* Perubahannya tetap berlaku setelah reboot sampai diaktifkan kembali.

### Menggabungkan `stop` dan `disable`

Jika ingin menghentikan service sekaligus mencegah aktivasi otomatisnya, gunakan keduanya:

```bash
systemctl disable ntpd.service
systemctl stop ntpd.service
```

Urutannya tidak mengubah tujuan akhirnya.

Perbedaan penting:

| Perintah       | Menghentikan service aktif | Menonaktifkan aktivasi otomatis |
| -------------- | -------------------------- | ------------------------------- |
| stop           | Ya                         | Tidak                           |
| disable        | Tidak                      | Ya                              |
| stop + disable | Ya                         | Ya                              |

### 4\. Tingkat Ketiga: `mask`

`mask` merupakan tingkatan penonaktifan yang lebih ketat dibandingkan `disable`.

Jika `disable` hanya menonaktifkan pemicu otomatis, `mask` memblokir service agar tidak dapat dijalankan, termasuk melalui perintah manual.

Pada artikel tahun 2011, proses ini dilakukan dengan membuat symbolic link menuju `/dev/null`:

```bash
ln -s /dev/null /etc/systemd/system/ntpd.service
systemctl daemon-reload
```

Dengan cara tersebut, systemd tidak akan menggunakan unit file asli untuk menjalankan service tersebut.

### Mengapa menggunakan `/dev/null`?

`/dev/null` merupakan perangkat khusus yang membuang data yang ditulis kepadanya.

Ketika unit file diarahkan ke `/dev/null`, systemd mengenalinya sebagai unit yang diblokir (masked).

Jika mencoba menjalankannya:

```bash
systemctl start ntpd.service
```

Systemd akan menolak permintaan tersebut.

### Lokasi unit file

Artikel ini menjelaskan dua lokasi penting:

| Direktori            | Fungsi                                          |
| -------------------- | ----------------------------------------------- |
| /etc/systemd/system/ | Konfigurasi yang dikelola administrator         |
| /lib/systemd/system/ | Unit file yang biasanya disediakan paket sistem |

Konfigurasi di `/etc/systemd/system/` memiliki prioritas lebih tinggi daripada unit file dengan nama sama di direktori sistem.

Hal ini memungkinkan administrator mengganti atau memblokir konfigurasi bawaan tanpa mengubah file milik package manager.

Karakteristik `mask`:

* Memblokir aktivasi otomatis.

* Memblokir aktivasi manual.

* Perubahan tetap berlaku sampai dibatalkan.

* Lebih ketat daripada `disable`.

### 5\. Mengaktifkan Kembali Service

Ketiga tingkatan tersebut memiliki cara pembatalan masing-masing.

| Tindakan sebelumnya | Cara mengembalikan |
| ------------------- | ------------------ |
| stop                | systemctl start    |
| disable             | systemctl enable   |
| mask                | systemctl unmask   |

Contoh:

```bash
# Mengaktifkan kembali service
systemctl start ntpd.service

# Mengaktifkan pemicu otomatis
systemctl enable ntpd.service

# Menghapus status mask
systemctl unmask ntpd.service
```

### 6\. Perbandingan Ketiga Tingkatan

| Aspek                      | Stop   | Disable | Mask                  |
| -------------------------- | ------ | ------- | --------------------- |
| Menghentikan proses aktif  | Ya     | Tidak   | Tidak secara otomatis |
| Mencegah aktivasi otomatis | Tidak  | Ya      | Ya                    |
| Mencegah aktivasi manual   | Tidak  | Tidak   | Ya                    |
| Persisten setelah reboot   | Tidak  | Ya      | Ya                    |
| Tingkat pembatasan         | Rendah | Sedang  | Tinggi                |

Perlu diperhatikan bahwa `mask` sendiri tidak selalu menghentikan service yang sudah berjalan. Jika ingin menghentikan sekaligus memblokirnya, gunakan:

```bash
systemctl stop ntpd.service
systemctl mask ntpd.service
```

### 7\. Ringkasan

Tiga tingkatan penonaktifan service dalam systemd:

* Stop: menghentikan service untuk sementara.

* Disable: mencegah service diaktifkan secara otomatis.

* Mask: memblokir service agar tidak dapat dijalankan sama sekali melalui systemd.

Perbedaan utamanya terletak pada seberapa jauh administrator ingin membatasi sebuah service.

### 8\. Catatan untuk systemd Modern

Artikel ini ditulis pada 2011. Pada systemd modern, tersedia perintah khusus untuk masking dan unmasking. Tidak perlu membuat symbolic link secara manual.

Contoh penggunaan modern:

```bash
# Menghentikan service
sudo systemctl stop ntpd.service

# Menonaktifkan aktivasi otomatis
sudo systemctl disable ntpd.service

# Memblokir service
sudo systemctl mask ntpd.service

# Membatalkan pemblokiran
sudo systemctl unmask ntpd.service

# Mengaktifkan kembali
sudo systemctl enable ntpd.service
```

Untuk memeriksa status sebuah unit:

```bash
systemctl status ntpd.service
```

Untuk melihat apakah unit sedang dalam kondisi masked:

```bash
systemctl is-enabled ntpd.service
```

Hasilnya dapat berupa `enabled`, `disabled`, atau `masked`, bergantung pada kondisi unit.

Referensi: Lennart Poettering, systemd for Administrators, Part V, 2 Maret 2011.
