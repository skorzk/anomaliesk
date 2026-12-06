### uv: Python Package and Project Manager

### 1\. Pengenalan uv

`uv` adalah package manager dan project manager untuk Python yang dikembangkan oleh Astral, perusahaan yang juga mengembangkan Ruff.

uv ditulis menggunakan bahasa pemrograman Rust dan dirancang untuk mengelola kebutuhan pengembangan Python dengan cepat dan efisien.

Jika sebelumnya kita mempelajari `pip` dan `venv` secara terpisah, uv menggabungkan berbagai fungsi tersebut dalam satu tool.

Perbandingan sederhana:

| Tool  | Fungsi                                 |
| ----- | -------------------------------------- |
| pip   | Menginstal dan mengelola package       |
| venv  | Membuat virtual environment            |
| pyenv | Mengelola versi Python                 |
| pipx  | Menjalankan aplikasi CLI Python        |
| uv    | Menggabungkan berbagai fungsi tersebut |

### 2\. Highlights (Fitur Utama)

Beberapa kemampuan utama uv:

* Menggantikan berbagai tool Python seperti pip, pip-tools, pipx, poetry, pyenv, dan virtualenv.

* Diklaim 10–100 kali lebih cepat dibandingkan pip dalam benchmark tertentu.

* Mengelola dependency dan virtual environment.

* Menggunakan lockfile untuk menjaga konsistensi dependency.

* Menjalankan script Python dengan dependency tersendiri.

* Menginstal dan mengelola berbagai versi Python.

* Menjalankan aplikasi CLI berbasis Python.

* Mendukung workspace untuk proyek berskala besar.

* Menggunakan global cache untuk menghemat ruang penyimpanan.

uv mendukung:

* Linux

* macOS

* Windows

### 3\. Instalasi uv

uv menyediakan installer resmi yang dapat digunakan tanpa harus menginstal Rust atau Python terlebih dahulu.

### Linux / macOS

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Setelah instalasi, periksa versi:

```bash
uv --version
```

Untuk Windows, tersedia installer khusus yang dijelaskan dalam dokumentasi resmi uv.

Referensi: [uv Installation](https://docs.astral.sh/uv/getting-started/installation/?utm_source=chatgpt.com).

### 4\. Projects

Fitur Projects digunakan untuk mengelola proyek Python secara menyeluruh.

uv dapat mengelola:

* Dependency proyek.

* Virtual environment.

* Lockfile.

* Workspace.

* Build dan publishing package.

### 4.1 Membuat proyek

```bash
uv init example
```

Masuk ke direktori proyek:

```bash
cd example
```

### 4.2 Menambahkan dependency

```bash
uv add ruff
```

Perintah tersebut menambahkan Ruff sebagai dependency proyek.

### 4.3 Menjalankan perintah

```bash
uv run ruff check
```

`uv run` menjalankan perintah dalam environment proyek dengan dependency yang diperlukan.

### 4.4 Lock dan Sync

```bash
uv lock
```

Membuat atau memperbarui lockfile berdasarkan dependency proyek.

```bash
uv sync
```

Menyinkronkan virtual environment dengan dependency yang tercatat dalam konfigurasi dan lockfile.

Konsep penting:

| Istilah        | Fungsi                                           |
| -------------- | ------------------------------------------------ |
| pyproject.toml | Menyimpan konfigurasi dan dependency proyek.     |
| uv.lock        | Mencatat versi dependency yang telah di-resolve. |
| .venv          | Virtual environment proyek.                      |

Contoh struktur:

```text
example/
├── .venv/
├── pyproject.toml
├── uv.lock
└── main.py
```

### 5\. Scripts

uv juga dapat mengelola dependency untuk script Python tunggal tanpa harus membuat proyek lengkap.

Contohnya, kita memiliki file `example.py`:

```python
import requests

response = requests.get("https://astral.sh")

print(response)
```

Tambahkan dependency:

```bash
uv add --script example.py requests
```

Jalankan script:

```bash
uv run example.py
```

uv akan menyiapkan environment terisolasi untuk menjalankan script tersebut.

Fitur ini berguna ketika ingin menjalankan script sederhana tanpa membuat struktur proyek yang lengkap.

### 6\. Tools

uv dapat menjalankan dan menginstal aplikasi command-line yang dibuat menggunakan Python.

### 6.1 Menjalankan tool sementara

```bash
uvx pycowsay "hello world!"
```

`uvx` merupakan alias dari:

```bash
uv tool run pycowsay "hello world!"
```

Tool akan dijalankan dalam environment terisolasi tanpa perlu instalasi permanen.

### 6.2 Menginstal tool

```bash
uv tool install ruff
```

Setelah terinstal, tool dapat dipanggil langsung:

```bash
ruff --version
```

Perbedaan:

| Perintah        | Fungsi                                        |
| --------------- | --------------------------------------------- |
| uvx             | Menjalankan tool tanpa instalasi permanen.    |
| uv tool install | Menginstal tool agar dapat digunakan kembali. |

### 7\. Python Versions

uv dapat menginstal dan mengelola beberapa versi Python dalam satu sistem.

### 7.1 Menginstal beberapa versi Python

```bash
uv python install 3.10 3.11 3.12
```

### 7.2 Membuat virtual environment dengan versi tertentu

```bash
uv venv --python 3.12.0
```

### 7.3 Menggunakan PyPy

```bash
uv run --python pypy@3.8 -- python
```

### 7.4 Menentukan versi Python proyek

```bash
uv python pin 3.11
```

Perintah tersebut membuat konfigurasi versi Python untuk direktori proyek saat ini melalui file `.python-version`.

### 8\. The pip Interface

uv menyediakan antarmuka yang kompatibel dengan perintah pip.

Artinya, pengguna pip dapat beralih ke uv tanpa harus mempelajari seluruh sistem baru.

Beberapa kemampuan tambahan uv:

* Mengatur batasan versi dependency.

* Melakukan resolusi dependency lintas platform.

* Menghasilkan resolusi dependency yang reproducible.

* Menggunakan strategi resolusi alternatif.

### 8.1 Compile Requirements

```bash
uv pip compile requirements.in \
   --universal \
   --output-file requirements.txt
```

Perintah tersebut mengubah daftar dependency dalam `requirements.in` menjadi file `requirements.txt` yang berisi versi dependency hasil resolusi.

### 8.2 Membuat Virtual Environment

```bash
uv venv
```

Secara default, uv membuat virtual environment pada direktori `.venv`.

### 8.3 Install Locked Requirements

```bash
uv pip sync requirements.txt
```

Perintah tersebut menyinkronkan environment dengan daftar package dan versi yang tercatat dalam `requirements.txt`.

### 9\. Perbandingan pip dan uv

| Aspek                     | pip + venv               | uv                                                   |
| ------------------------- | ------------------------ | ---------------------------------------------------- |
| Install package           | pip install              | uv add atau uv pip install                           |
| Virtual environment       | python -m venv           | uv venv                                              |
| Dependency management     | pip                      | uv                                                   |
| Lockfile                  | Memerlukan tool tambahan | Bawaan workflow proyek                               |
| Python version management | Tool tambahan            | Bawaan                                               |
| Menjalankan CLI tools     | pipx                     | uvx                                                  |
| Kecepatan                 | Standar                  | Diklaim 10–100x lebih cepat dalam benchmark tertentu |

Perlu dipahami bahwa `uv add` dan `uv pip install` tidak sepenuhnya memiliki perilaku yang sama.

* `uv add`: mengelola dependency proyek melalui `pyproject.toml`.

* `uv pip install`: menyediakan workflow yang kompatibel dengan pip.

### 10\. Alur Kerja uv

```mermaid
flowchart TD
    A[Install uv] --> B[uv init]
    B --> C[uv add dependency]
    C --> D[uv lock]
    D --> E[uv sync]
    E --> F[uv run]
    F --> G[Aplikasi berjalan]
```

### 11\. Kesimpulan

uv merupakan tool terpadu untuk ekosistem Python.

Hal utama yang perlu dipahami:

* uv dapat menggantikan beberapa tool Python sekaligus.

* uv mengelola package dan virtual environment.

* uv dapat menginstal berbagai versi Python.

* uv menyediakan lockfile untuk menjaga konsistensi dependency.

* uv dapat menjalankan script dan aplikasi CLI.

* uv memiliki antarmuka kompatibel dengan pip.

Inti pembahasan: Jika pip berfokus pada pengelolaan package, uv memperluas fungsi tersebut menjadi pengelolaan proyek dan ekosistem Python secara menyeluruh.

### 12\. Referensi dan Dokumentasi

* [Dokumentasi resmi uv](https://docs.astral.sh/uv/?utm_source=chatgpt.com)

* [Getting Started](https://docs.astral.sh/uv/getting-started/?utm_source=chatgpt.com)

* [Projects](https://docs.astral.sh/uv/concepts/projects/?utm_source=chatgpt.com)

* [Guides](https://docs.astral.sh/uv/guides/?utm_source=chatgpt.com)

Catatan untuk roadmap belajar Python:

Urutan materi yang sudah dipelajari:

```text
python/
├── 01-python-introduction/
│   └── whetting-your-appetite.md
│
├── 02-python-environment/
│   ├── virtual-environments.md
│   ├── pip.md
│   └── uv.md
│
└── 03-python-interpreter/
    └── using-the-python-interpreter.md
```

Materi `uv` melengkapi pemahaman tentang `pip` dan `venv`. Ketiganya merupakan fondasi penting sebelum masuk lebih jauh ke pengembangan aplikasi menggunakan Flask.
