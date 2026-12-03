Menurutku, lebih baik kamu menggunakan satu repository GitHub dan satu Obsidian Vault untuk seluruh dokumentasi pembelajaran, tetapi isinya dipisahkan berdasarkan kategori.

Jangan membuat repository baru untuk setiap teknologi. Nanti bukannya belajar Linux dan Python, malah sibuk mengelola repository. 😅

Konsep yang cocok adalah membuat Personal Knowledge Base: satu tempat untuk menyimpan materi, dokumentasi, catatan praktik, dan referensi teknis.

### 1\. Arsitektur yang disarankan

GitHub Repository

Private / Public

knowledge-base/

README.md

Linux/

Programming/

Development/

Computer-Science/

Resources/

Clone / Sync

Obsidian Vault

Membuka folder repository yang sama sebagai Vault.

Markdown native

Kelebihannya:

* GitHub menjadi tempat penyimpanan dan backup.

* Obsidian menjadi tempat membaca, menghubungkan, dan mengembangkan catatan.

* File `.md` bisa dibuka langsung di keduanya.

* Perubahan bisa dilacak menggunakan Git.

### 2\. Struktur folder yang aku rekomendasikan

Aku menyarankan struktur berbasis kategori teknologi, bukan berdasarkan jenis file.

```text
knowledge-base/
│
├── README.md
│
├── Linux/
│   ├── README.md
│   ├── systemd/
│   │   ├── README.md
│   │   ├── systemd-for-administrators-01.md
│   │   ├── systemctl.md
│   │   └── services.md
│   │
│   ├── shell/
│   └── networking/
│
├── Programming/
│   ├── Python/
│   │   ├── README.md
│   │   ├── basic-syntax.md
│   │   ├── variables.md
│   │   ├── functions.md
│   │   └── modules.md
│   │
│   ├── JavaScript/
│   └── QML/
│
├── Development/
│   ├── Git/
│   ├── GitHub/
│   ├── Docker/
│   └── VSCode/
│
├── Computer-Science/
│   ├── Algorithms/
│   ├── Data-Structures/
│   └── Operating-Systems/
│
└── Resources/
    ├── Books/
    ├── Articles/
    └── References/
```

Struktur ini bisa berkembang tanpa harus mengubah keseluruhan sistem ketika kamu mempelajari teknologi baru.

### 3\. Format setiap dokumentasi

Aku menyarankan menggunakan Markdown (`.md`) sebagai format utama.

Contohnya:

systemd-for-administrators-01.md

````markdown
---
title: Systemd for Administrators
topic: Linux
category: systemd
source: Lennart Poettering
date: 2010-08-23
tags:
  - linux
  - systemd
  - system-administration
---

# Systemd for Administrators

## Overview

Penjelasan umum tentang materi.

## 1. Verifying Bootup

Penjelasan...

## 2. Memeriksa Unit

Penjelasan...

## Commands

```bash
systemctl
systemctl status
````

### References

\- Original Article

```
</box>

Frontmatter tersebut membantu Obsidian mengenali metadata catatan.

Satu hal penting: gunakan rangkuman dan penjelasan dengan bahasamu sendiri, sertakan sumber asli, dan hindari menyalin seluruh dokumentasi atau artikel berhak cipta ke repository publik.

## 4. Bagaimana hubungan GitHub dan Obsidian?

<AsyncImage query="Obsidian markdown knowledge base graph view desktop screenshot" aspectRatio="16:9" width="100%" maxHeight={180}/>

Keduanya sebenarnya bekerja dengan file yang sama.

| Aktivitas | Aplikasi |
|---|---|
| Membuat materi | Obsidian |
| Membaca dokumentasi | Obsidian |
| Menghubungkan materi | Obsidian |
| Mengelola versi | Git |
| Backup dan publikasi | GitHub |
| Membaca dokumentasi online | GitHub |

Contoh alur kerja:

1. Kamu mempelajari systemd.
2. Aku membantu menyusun materi menjadi Markdown.
3. Kamu menyimpan materi di folder `Linux/systemd/`.
4. Obsidian langsung membaca file tersebut.
5. Kamu melakukan commit dan push ke GitHub.
6. Dokumentasi bisa dibuka melalui GitHub dari perangkat lain.

Untuk Git, kamu bisa menggunakan aplikasi seperti <Entity value="Git" category="software"/> dan <Entity value="GitHub" category="software"/>.

## 5. Satu hal yang perlu diperhatikan

Aku menyarankan repository dibuat **Private terlebih dahulu**.

Setelah struktur dan isi dokumentasi sudah rapi, kamu bisa menjadikannya Public jika memang ingin berbagi pengetahuan.

Jangan lupa:
- Jangan memasukkan password, API key, token, atau data pribadi.
- Simpan gambar dan attachment Obsidian di folder khusus.
- Pertimbangkan untuk mengabaikan cache dan konfigurasi lokal Obsidian yang tidak diperlukan melalui `.gitignore`.
- Hindari mengedit file yang sama secara bersamaan di beberapa perangkat sebelum melakukan sinkronisasi.

---

## 6. Rekomendasi akhir

<box border radius="lg" padding={3} gap={3}>
<row align="center" justify="between">
  **Satu repository**
  <badge color="success">Direkomendasikan</badge>
</row>
<title size="2xl">knowledge-base</title>
<text color="secondary" size="sm">Satu repository GitHub = satu Obsidian Vault.</text>
<divider color="subtle"/>
<row align="center" gap={2}>
  <icon name="github" size="xl"/>
  GitHub sebagai penyimpanan dan version control
</row>
<row align="center" gap={2}>
  <icon name="book-open" size="xl"/>
  Obsidian sebagai antarmuka knowledge management
</row>
<row align="center" gap={2}>
  <icon name="file-code" size="xl"/>
  Markdown sebagai format universal
</row>
<row align="center" gap={2}>
  <icon name="git-branch" size="xl"/>
  Git sebagai pengelola perubahan
</row>
</box>

**Menurutku, ini jauh lebih baik daripada membuat banyak vault terpisah.** Kamu bisa menghubungkan materi Python dengan Linux, systemd dengan Operating Systems, atau Git dengan Development menggunakan internal links Obsidian.

Pada akhirnya, kamu bukan sekadar mengumpulkan tutorial. Kamu sedang membangun perpustakaan pengetahuan pribadi yang bisa terus berkembang.
```
