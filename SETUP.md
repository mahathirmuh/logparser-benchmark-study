# Setup Guide — Log Abstraction & Log Parsing

Panduan instalasi environment untuk mini project benchmark `logpai/logparser`.

Pilih salah satu jalur:
- **[Jalur A — Google Colab](#jalur-a--google-colab)** (rekomendasi, paling cepat, no-setup)
- **[Jalur B — Lokal Windows](#jalur-b--lokal-windows)** (rekomendasi untuk run berulang & dataset besar)
- **[Jalur C — Lokal Linux / macOS / WSL](#jalur-c--lokal-linux--macos--wsl)**

---

## Prerequisites

| Item | Versi | Catatan |
|------|-------|---------|
| Python | 3.6+ (rekomendasi **3.10**) | 3.12+ kadang konflik dengan `regex==2022.3.2` |
| RAM | minimal 8 GB (rekomendasi **12 GB+**) | Colab free tier sudah 12 GB |
| Disk | ~2 GB | Dataset loghub_2k kecil; full-scale bisa 5+ GB |
| Git | latest | Untuk clone repo |
| GPU | opsional | Hanya dibutuhkan untuk Tier-3 (NuLog) |
| OpenAI API Key | opsional | Hanya untuk DivLog (Tier-3, berbayar) |

---

## Jalur A — Google Colab

**Kelebihan:** Tidak perlu install lokal, semua dependensi sudah tersedia, gratis 12 GB RAM.
**Kekurangan:** Disconnect setelah idle ~90 menit, perlu re-setup di setiap notebook baru.

### A1. Buka Colab + Mount Google Drive

```python
from google.colab import drive
drive.mount('/content/drive')

# Buat folder kerja
import os
WORKDIR = '/content/drive/MyDrive/KBJFPv2'
os.makedirs(WORKDIR, exist_ok=True)
os.chdir(WORKDIR)
```

### A2. Install logparser3

```python
!pip install logparser3
!pip install regex==2022.3.2
!pip install memory_profiler scikit-posthocs
```

### A3. (Opsional) Dependensi Parser Lanjutan

```python
# Untuk MoLFI
!pip install deap

# Untuk SHISO
!pip install nltk
import nltk
nltk.download('punkt')

# Untuk NuLog (butuh GPU — pilih runtime GPU dulu)
!pip install torch

# Untuk DivLog (berbayar)
!pip install openai tiktoken
```

### A4. Clone Repo logparser (untuk akses dataset & demo)

```python
!git clone https://github.com/logpai/logparser.git
```

### A5. Verifikasi Instalasi

```python
from logparser.Drain import LogParser

input_dir  = 'logparser/data/loghub_2k_corrected/HDFS/'
output_dir = 'results_demo/'
log_file   = 'HDFS_2k.log'
log_format = '<Date> <Time> <Pid> <Level> <Component>: <Content>'

parser = LogParser(log_format=log_format, indir=input_dir, outdir=output_dir, depth=4, st=0.5)
parser.parse(log_file)
print("✅ Instalasi berhasil — output di:", output_dir)
```

Lanjut ke [§Verifikasi Hasil](#verifikasi-hasil).

---

## Jalur B — Lokal Windows

### B1. Install Python 3.10

Download dari [python.org](https://www.python.org/downloads/release/python-31013/) atau via winget:

```powershell
winget install Python.Python.3.10
```

Verifikasi:
```powershell
python --version    # harus Python 3.10.x
```

### B2. Clone Repo & Buat Virtual Environment

```powershell
cd C:\Users\itsupport\Documents\Apps\KBJFPv2

# Clone toolkit logparser (untuk dataset & contoh)
git clone https://github.com/logpai/logparser.git

# Buat venv terisolasi
python -m venv .venv

# Aktifkan venv (PowerShell)
.\.venv\Scripts\Activate.ps1
```

> **Jika muncul error execution policy** saat aktivasi venv:
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
> ```

### B3. Install Dependensi Inti

Buat file `requirements.txt`:

```
logparser3
regex==2022.3.2
numpy>=1.21,<2.0
pandas>=1.3
scipy>=1.7
scikit-learn>=1.0
matplotlib>=3.5
seaborn>=0.11
memory_profiler
tqdm
openpyxl
```

Install:
```powershell
pip install --upgrade pip
pip install -r requirements.txt
```

### B4. (Opsional) Dependensi Parser Lanjutan

```powershell
# Tier-2 parser
pip install deap nltk

# Statistical test (opsional, untuk CD diagram)
pip install scikit-posthocs

# Tier-3 — NuLog (CPU-only torch)
pip install torch --index-url https://download.pytorch.org/whl/cpu

# Tier-3 — DivLog (berbayar)
pip install openai tiktoken
```

NLTK perlu download data sekali:
```powershell
python -c "import nltk; nltk.download('punkt')"
```

### B5. Verifikasi Instalasi

Buat file `verify_install.py`:

```python
from logparser.Drain import LogParser

parser = LogParser(
    log_format='<Date> <Time> <Pid> <Level> <Component>: <Content>',
    indir='logparser/data/loghub_2k_corrected/HDFS/',
    outdir='results_demo/',
    depth=4, st=0.5
)
parser.parse('HDFS_2k.log')
print("Instalasi berhasil")
```

Jalankan:
```powershell
python verify_install.py
```

---

## Jalur C — Lokal Linux / macOS / WSL

### C1. Install Python 3.10 + venv

**Ubuntu / Debian:**
```bash
sudo apt update
sudo apt install -y python3.10 python3.10-venv python3-pip git
```

**macOS (Homebrew):**
```bash
brew install python@3.10 git
```

### C2. Clone & Setup venv

```bash
cd ~/projects
git clone https://github.com/logpai/logparser.git KBJFPv2-logparser
cd KBJFPv2-logparser

python3.10 -m venv .venv
source .venv/bin/activate
```

### C3. Install Dependensi

```bash
pip install --upgrade pip
pip install logparser3 regex==2022.3.2 numpy pandas scipy scikit-learn \
            matplotlib seaborn memory_profiler tqdm openpyxl
```

Untuk Tier-2 / Tier-3, lihat [§B4](#b4-opsional-dependensi-parser-lanjutan).

### C4. Verifikasi

Identik dengan [§B5](#b5-verifikasi-instalasi).

---

## Verifikasi Hasil

Setelah `verify_install.py` (atau snippet Colab) jalan, cek folder output:

```
results_demo/
├── HDFS_2k.log_structured.csv    # per-baris: EventId, EventTemplate, ParameterList
└── HDFS_2k.log_templates.csv     # unique: EventId, EventTemplate, Occurrences
```

Jumlah template Drain pada HDFS_2k seharusnya **~14** (sesuai README logparser). Jika sangat berbeda, ada masalah konfigurasi.

### Sanity Check GA (Group Accuracy)

```python
from logparser.utils import evaluator

GA = evaluator.evaluate(
    groundtruth='logparser/data/loghub_2k_corrected/HDFS/HDFS_2k.log_structured_corrected.csv',
    parsedresult='results_demo/HDFS_2k.log_structured.csv'
)
print(f"GA = {GA}")   # Drain pada HDFS biasanya ~0.998
```

---

## Download Dataset

### Loghub_2k (Wajib — sudah ter-clone)

Sudah tersedia setelah `git clone https://github.com/logpai/logparser.git`. Repo logparser punya **2 versi loghub_2k**:

| Folder | Penjelasan | Pakai Kapan |
|--------|------------|-------------|
| `logparser/data/loghub_2k_corrected/` | **Primary** — ground-truth template sudah dikoreksi | Default untuk semua benchmark |
| `logparser/data/loghub_2k/` | Original — sesuai paper ICSE 2019 | Hanya untuk validasi hasil vs paper |

Keduanya berisi 16 sistem × 2.000 baris. Kita pakai `loghub_2k_corrected` sebagai primary karena hasil GA/PA lebih akurat.

> ⚠️ **Format file ground-truth berbeda:**
> - Original: `<system>_2k.log_structured.csv`
> - Corrected: `<system>_2k.log_structured_corrected.csv`
>
> Pastikan path benar saat memanggil `evaluator.evaluate()`.

### Loghub Full-Scale (untuk uji skalabilitas Pekan 3)

> ⚠️ **Catatan:** Dokumen tugas asli (`.docx`) menyebut Zenodo URL `15493424`, tapi URL itu sebenarnya forensic timeline (Plaso), bukan loghub. Loghub yang benar ada di Zenodo `8196385` (Loghub v8, Juli 2023).

**Opsi 1 — Zenodo Loghub v8 (rekomendasi):**

```python
# Di Python / Colab
import urllib.request, zipfile, os

ZENODO_URL = "https://zenodo.org/records/8196385/files/HDFS_v1.zip"
urllib.request.urlretrieve(ZENODO_URL, "HDFS_full.zip")

with zipfile.ZipFile("HDFS_full.zip") as z:
    z.extractall("data/loghub_full/HDFS/")
```

Atau buka manual: <https://zenodo.org/records/8196385> → download dataset yang dibutuhkan. Tersedia 19 file:

| Sistem | File | Ukuran |
|--------|------|--------|
| HDFS_v1 | `HDFS_v1.zip` | 186 MB |
| HDFS_v2 | `HDFS_v2.zip` | 824 MB |
| Linux | `Linux.tar.gz` | 232 KB |
| Apache | `Apache.tar.gz` | 263 KB |
| BGL | `BGL.zip` | 57 MB |
| Hadoop | `Hadoop.zip` | 3.4 MB |
| Spark | `Spark.tar.gz` | 184 MB |
| Thunderbird | `Thunderbird.tar.gz` | 2.0 GB |
| Windows | `Windows.tar.gz` | 1.7 GB |
| Android_v2 | `Android_v2.zip` | 445 MB |
| _dan 9 file lainnya_ | | |

Untuk Pekan 3 minimal download: `HDFS_v1.zip` + `Linux.tar.gz` (~187 MB total).

**Opsi 2 — Resampling dari loghub_2k_corrected:**

Untuk uji skalabilitas cepat tanpa download besar:
```python
import pandas as pd, os

# Replikasi dataset 2K menjadi 10K, 50K, 100K dengan random sampling-with-replacement
src = open('logparser/data/loghub_2k_corrected/HDFS/HDFS_2k.log').readlines()
for n in [10_000, 50_000, 100_000]:
    import random
    sample = [random.choice(src) for _ in range(n)]
    os.makedirs(f'data/scaled/HDFS_{n}/', exist_ok=True)
    with open(f'data/scaled/HDFS_{n}/HDFS_{n}.log', 'w') as f:
        f.writelines(sample)
```

> ⚠️ Resampling **tidak menghasilkan template baru** — hanya menambah occurrence. Cocok untuk uji parsing time, tidak cocok untuk akurasi.

---

## Troubleshooting

### Error: `ModuleNotFoundError: No module named 'logparser'`
Pastikan venv aktif dan `pip install logparser3` (bukan `logparser`).

### Error: `regex.error: bad escape \p at position …`
Pin versi: `pip install regex==2022.3.2`. Versi terbaru regex kadang break beberapa parser.

### Error: `MemoryError` saat parsing volume besar
- Naikkan RAM Colab (Runtime → Change runtime type → High-RAM, perlu Colab Pro)
- Atau kurangi volume ke 100K
- Atau gunakan parser streaming (Drain, Spell) untuk volume besar

### Error: `SyntaxError` di parser tertentu (mis. LKE, LogSig)
Beberapa parser belum sepenuhnya Python 3.10+ compatible. Solusi:
- Skip parser, catat di `docs/error_log.md`
- Atau downgrade ke Python 3.8 hanya untuk parser bermasalah

### Colab disconnect saat eksperimen panjang
- Checkpoint hasil ke Google Drive setiap dataset selesai
- Gunakan pattern berikut:

```python
import json, os
ckpt = 'results/checkpoint.json'
done = json.load(open(ckpt)) if os.path.exists(ckpt) else []

for dataset in DATASETS:
    if dataset in done: continue
    run_benchmark(dataset)
    done.append(dataset)
    json.dump(done, open(ckpt, 'w'))
```

### NuLog: `RuntimeError: CUDA out of memory`
- Reduce batch size di config NuLog
- Atau jalankan di CPU-only (lambat tapi jalan)

### DivLog: `openai.AuthenticationError`
- Set env var: `$env:OPENAI_API_KEY = "sk-..."` (PowerShell) atau `export OPENAI_API_KEY=sk-...` (bash)
- Pastikan akun OpenAI punya credit

---

## Struktur Folder Setelah Setup

```
KBJFPv2/
├── .venv/                       # virtual env (gitignore)
├── logparser/                   # clone dari github (gitignore atau submodule)
│   ├── data/loghub_2k/             # original (validasi vs ICSE 2019)
│   ├── data/loghub_2k_corrected/   # primary — ground-truth dikoreksi
│   └── logparser/              # source 17 parser
├── data/
│   ├── loghub_full/            # download dari Zenodo (gitignore)
│   └── scaled/                 # hasil resampling (gitignore)
├── results/
│   └── checkpoint.json
├── requirements.txt
├── verify_install.py
├── PROJECT_PLAN.md
└── SETUP.md                    # dokumen ini
```

### `.gitignore` yang Disarankan

```
.venv/
logparser/
data/loghub_full/
data/scaled/
results/
*.pyc
__pycache__/
.ipynb_checkpoints/
results_demo/
```

---

## Next Steps

Setelah verifikasi instalasi berhasil:

1. ✅ Lanjut ke **Pekan 1** di [PROJECT_PLAN.md §3](PROJECT_PLAN.md#phase-1--pekan-1-environment-setup--baseline).
2. ✅ Catat versi Python + OS + hasil verifikasi GA di `docs/environment.md` untuk reproducibility.
3. ✅ Commit `requirements.txt` ke Git.

---

## Referensi Setup

- [logparser README — Installation](https://github.com/logpai/logparser#installation)
- [logparser per-parser README](https://github.com/logpai/logparser/tree/main/logparser) (untuk dependensi spesifik tiap parser)
- [Loghub Dataset (Zenodo)](https://zenodo.org/records/15493424)
