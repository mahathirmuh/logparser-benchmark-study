# Mini Project — Log Abstraction & Log Parsing

**Mata Kuliah:** Komputasi Berbasis Jaringan
**Area:** Digital Forensics & Incident Response
**Toolkit:** [logpai/logparser](https://github.com/logpai/logparser)
**Durasi:** 4 Pekan

> 📦 **Untuk instalasi environment, lihat [SETUP.md](SETUP.md)** (Colab / Windows / Linux + troubleshooting).

---

## 1. Tujuan Project

Melakukan studi komparatif terhadap algoritma-algoritma log parsing pada toolkit `logpai/logparser` untuk mengevaluasi performa otomatisasi ekstraksi event template dari unstructured system log, ditinjau dari tiga dimensi:

1. **Akurasi parsing** — Group Accuracy (GA), Parsing Accuracy (PA), Full-Group Accuracy (FGA).
2. **Efisiensi komputasi** — parsing time, peak memory, throughput, skalabilitas.
3. **Kualitas template** — over-abstraction, under-abstraction, stabilitas output.

---

## 2. Requirements

### 2.1 Functional Requirements

| ID | Requirement | Prioritas |
|----|-------------|-----------|
| FR-01 | Menjalankan minimal **8 parser inti** pada 16 dataset `loghub_2k_corrected` | Wajib |
| FR-02 | Mengukur GA dan PA untuk setiap kombinasi parser × dataset | Wajib |
| FR-03 | Melakukan hyperparameter sensitivity analysis pada Drain & Brain | Wajib |
| FR-04 | Uji skalabilitas pada volume 2K → 500K baris untuk parser terpilih | Wajib |
| FR-05 | Menghitung over/under-abstraction rate per parser | Wajib |
| FR-06 | Demonstrasi downstream use case (anomaly detection sederhana) | Wajib |
| FR-07 | Visualisasi hasil benchmark (minimal 7 jenis chart) | Wajib |
| FR-08 | Menjalankan parser Tier-2 (6 parser tambahan) | Best-effort |
| FR-09 | Menjalankan parser Tier-3 (NuLog, DivLog) | Opsional |
| FR-10 | Statistical significance test (Friedman + Nemenyi / CD diagram) | Opsional |

### 2.2 Technical Requirements

**Environment**
- Python 3.6+ (rekomendasi 3.10)
- Google Colab CPU runtime (RAM 12 GB) atau lokal setara
- OS: Linux / Windows (WSL) / macOS

**Dependensi Inti**
```
logparser3
regex==2022.3.2
numpy
pandas
scipy
scikit-learn
matplotlib
seaborn
```

**Dependensi Kondisional**
```
deap          # untuk MoLFI
nltk          # untuk SHISO
torch         # untuk NuLog (Tier-3)
openai, tiktoken   # untuk DivLog (Tier-3, butuh API key berbayar)
memory_profiler    # untuk pengukuran memori
scikit-posthocs    # untuk CD diagram (opsional)
```

### 2.3 Dataset Requirements

| Dataset | Volume | Sumber | Status |
|---------|--------|--------|--------|
| **loghub_2k_corrected** (16 sistem) | 2K baris × 16 | [repo logparser/data/loghub_2k_corrected](https://github.com/logpai/logparser/tree/main/data/loghub_2k_corrected) | **Primary** — ground-truth yang sudah dikoreksi |
| loghub_2k (original) | 2K baris × 16 | [repo logparser/data/loghub_2k](https://github.com/logpai/logparser/tree/main/data/loghub_2k) | Opsional — untuk validasi vs paper ICSE 2019 |
| loghub full-scale (HDFS, Linux, dll) | 10K–10M baris | [Zenodo 8196385 — Loghub v8](https://zenodo.org/records/8196385) | Wajib (untuk FR-04 skalabilitas) |

> 💡 **Pilihan dataset:** Kita pakai `loghub_2k_corrected` (bukan original `loghub_2k`) sebagai primary karena versi ini memperbaiki beberapa ground-truth template yang salah di versi original. Hasil GA/PA jadi lebih akurat. Folder `loghub_2k_corrected` baru ditambahkan ke repo logparser dan belum disebut di paper ICSE 2019 atau dokumen tugas asli.

### 2.4 Scope Parser

| Tier | Parser | Justifikasi |
|------|--------|-------------|
| **Tier-1 (Wajib)** | Drain, Brain, IPLoM, Spell, Logram, AEL, LenMa, SLCT | Cepat, stabil, dokumentasi lengkap di README logparser |
| **Tier-2 (Best-effort)** | LKE, LFA, LogSig, SHISO, LogCluster, LogMine, MoLFI, ULP | Lebih lambat / dependensi tambahan, di-skip jika timeout |
| **Tier-3 (Opsional)** | NuLog, DivLog | Butuh GPU / OpenAI API berbayar |

### 2.5 Non-Functional Requirements

- **Reproducibility:** seed tetap = 42, setiap eksperimen diulang 3× (rata-rata + std-dev).
- **Isolasi:** setiap parser dijalankan dengan fresh kernel restart.
- **Timeout:** maksimum 30 menit per kombinasi parser × dataset. Jika melebihi → catat sebagai TIMEOUT, lanjut ke berikutnya.
- **Versioning:** semua skrip + hasil disimpan di repo Git dengan tagging per pekan.

---

## 3. Project Plan & Phases

### Phase Overview

```
Pekan 1: Setup & Baseline       ████░░░░░░░░░░░░  25%
Pekan 2: Full Benchmark         ░░░░████████░░░░  50%
Pekan 3: Tuning & Skalabilitas  ░░░░░░░░████░░░░  75%
Pekan 4: Downstream & Report    ░░░░░░░░░░░░████  100%
```

### Phase 1 — Pekan 1: Environment Setup & Baseline

**Tujuan:** Memastikan environment siap dan memahami format I/O parser.

| Task | Output | Estimasi |
|------|--------|----------|
| Install logparser3 + dependensi | `requirements.txt` final | 0.5 hari |
| Setup repo Git + struktur folder | Repo dengan `data/`, `results/`, `scripts/`, `notebooks/` | 0.5 hari |
| Jalankan `demo.py` untuk 4 parser (Drain, IPLoM, Spell, Logram) | Notebook eksplorasi I/O | 1 hari |
| Pelajari format output `*_templates.csv` dan `*_structured.csv` | Catatan ringkas + contoh anotasi | 0.5 hari |
| Baseline Drain pada 16 dataset `loghub_2k_corrected` | `results/week1_baseline_drain.csv` | 1 hari |
| Dokumentasi environment (Python, OS, hardware) | `docs/environment.md` | 0.5 hari |

**Deliverable Pekan 1:**
- ✅ Environment fully reproducible
- ✅ Baseline GA Drain untuk 16 dataset
- ✅ README setup yang bisa diikuti orang lain

**Definition of Done:** Anggota lain tim bisa setup ulang environment dari `requirements.txt` + README dalam < 30 menit.

---

### Phase 2 — Pekan 2: Full Benchmark Tier-1

**Tujuan:** Menjalankan benchmark akurasi penuh untuk semua parser Tier-1.

| Task | Output | Estimasi |
|------|--------|----------|
| Skrip otomasi runner (parser × dataset × seed) | `scripts/run_benchmark.py` | 1 hari |
| Jalankan 8 parser × 16 dataset × 3 seed = **384 run** | `results/week2_accuracy.csv` | 2 hari |
| Tangani error/crash (catat, skip, dokumentasikan) | `docs/error_log.md` | 0.5 hari |
| Mulai eksekusi Tier-2 (best-effort, parallel) | `results/week2_tier2.csv` | 1.5 hari |
| Spreadsheet hasil benchmark + identifikasi best/worst per dataset | `results/week2_summary.xlsx` | 1 hari |

**Deliverable Pekan 2:**
- ✅ Matriks GA & PA lengkap Tier-1 (8 × 16)
- ✅ Catatan error per parser × dataset
- ✅ Ranking awal parser

**Risk:** Beberapa parser Tier-2 (LogSig, MoLFI) bisa timeout. Mitigasi: timeout 30 menit, lanjut.

---

### Phase 3 — Pekan 3: Hyperparameter Sensitivity & Skalabilitas

**Tujuan:** Memahami robustness parser terhadap hyperparameter dan volume data.

#### 3a. Hyperparameter Sensitivity

| Parser | Grid | Dataset Uji |
|--------|------|-------------|
| Drain | depth ∈ {2,3,4,5} × st ∈ {0.3,0.4,0.5,0.6,0.7} = **20 konfigurasi** | HDFS, Linux, OpenSSH |
| Brain | tau ∈ {0.3, 0.5, 0.7, 0.9} = **4 konfigurasi** | HDFS, Linux, OpenSSH |
| Logram | n-gram ∈ {2, 3, 4} = **3 konfigurasi** | HDFS, Linux, OpenSSH |

Total: (20 + 4 + 3) × 3 dataset = **81 run** + replikasi.

#### 3b. Skalabilitas

| Volume | Parser Diuji | Dataset |
|--------|--------------|---------|
| 2K, 10K, 50K, 100K, 500K | Drain, Brain, Spell, IPLoM, Logram (5 parser) | HDFS, Linux |

Total: 5 volume × 5 parser × 2 dataset = **50 run**. Timeout 30 menit untuk 500K — jika melebihi, fallback ke 100K.

#### 3c. Over/Under-Abstraction

| Task | Output |
|------|--------|
| Implementasi rumus over-abstraction (wildcard >50% token) | `scripts/abstraction_metrics.py` |
| Implementasi rumus under-abstraction (template seharusnya merged) | idem |
| Hitung untuk semua Tier-1 × 16 dataset | `results/week3_abstraction.csv` |

> **Catatan:** Definisi over/under-abstraction non-standard. Gunakan definisi yang konsisten dan cite sumber (paper Brain TSC 2023 sebagai referensi).

**Deliverable Pekan 3:**
- ✅ Heatmap sensitivity Drain & Brain
- ✅ Scaling curves (Parsing Time vs. volume)
- ✅ Tabel over/under-abstraction per parser

---

### Phase 4 — Pekan 4: Downstream Analysis, Visualisasi & Report

**Tujuan:** Demonstrasi dampak kualitas parsing terhadap downstream analytics + finalisasi report.

#### 4a. Downstream Anomaly Detection

| Pilihan | Justifikasi | Dataset |
|---------|-------------|---------|
| **PCA-based (Xu et al. SOSP'09)** — direkomendasikan | Ringan, ada ground truth HDFS | HDFS |
| Frequency-based baseline | Simple, dapat dibandingkan | HDFS / BGL |

Bandingkan: jumlah anomali terdeteksi + precision/recall (jika ground truth tersedia) menggunakan output dari **3 parser terbaik vs 3 parser terburuk**.

#### 4b. Visualisasi (10 chart)

| # | Visualisasi | Library |
|---|-------------|---------|
| 1 | Heatmap GA (parser × dataset) | seaborn |
| 2 | Heatmap PA (parser × dataset) | seaborn |
| 3 | Radar chart 5 parser terbaik (multi-metrik) | matplotlib |
| 4 | Bar chart ranking rata-rata GA + error bar | matplotlib |
| 5 | Scatter akurasi vs. waktu + Pareto front | matplotlib |
| 6 | Heatmap hyperparameter sensitivity (Drain & Brain) | seaborn |
| 7 | Line chart skalabilitas (Parsing Time vs. volume) | matplotlib |
| 8 | Bar chart jumlah template vs. ground truth | matplotlib |
| 9 | CD diagram (Friedman + Nemenyi) | scikit-posthocs |
| 10 | Box plot GA per parser family | seaborn |

#### 4c. Report

**Struktur Laporan (8–12 halaman):**
1. Abstrak
2. Pendahuluan & motivasi (log parsing untuk DFIR)
3. Metodologi (parser, dataset, metrik, environment)
4. Hasil benchmark akurasi (Tabel + heatmap)
5. Hasil performa komputasi & skalabilitas
6. Hyperparameter sensitivity analysis
7. Analisis kualitas template (over/under-abstraction)
8. Downstream anomaly detection
9. Diskusi: parser mana yang paling praktis untuk AIOps pipeline?
10. Kesimpulan & saran future work

**Deliverable Akhir:**
- ✅ Laporan PDF
- ✅ Notebook Colab final (reproducible)
- ✅ Slide presentasi (10–15 slide)
- ✅ Repo Git lengkap dengan tag `v1.0-final`

---

## 4. Variabel Eksperimen (Ringkasan)

### 4.1 Variabel Tetap
- Dataset: `loghub_2k_corrected` 16 sistem (2.000 baris/sistem)
- Preprocessing: default per-parser config (regex IP, angka, path)
- Seed: 42, replikasi 3×
- Environment: Colab CPU runtime, RAM 12 GB

### 4.2 Variabel Manipulasi
- Algoritma parser (8 Tier-1 + best-effort)
- Dataset (16 sistem log)
- Hyperparameter (Drain, Brain, Logram)
- Volume log (2K → 500K baris)

### 4.3 Variabel Respon
| Variabel | Satuan | Tool Pengukuran |
|----------|--------|-----------------|
| Group Accuracy (GA) | [0,1] | logparser evaluator |
| Parsing Accuracy (PA) | [0,1] | logparser evaluator |
| Full-Group Accuracy (FGA) | [0,1] | logparser evaluator (jika tersedia) |
| Jumlah Template | count | output `*_templates.csv` |
| Over-abstraction Rate | % | skrip custom |
| Under-abstraction Rate | % | skrip custom |
| Parsing Time | detik | `time.perf_counter()` |
| Peak Memory | MB | `tracemalloc` / `memory_profiler` |
| Throughput | baris/dtk | derivasi |
| Template Stability (CV) | float | std-dev / mean antar seed (hanya parser stochastic) |

---

## 5. Timeline & Milestone

```
W1   W2   W3   W4
│    │    │    │
├─── M1: Baseline siap (Drain pada 16 dataset)
│    │    │    │
│    ├─── M2: Full benchmark Tier-1 selesai
│    │    │    │
│    │    ├─── M3: Sensitivity + skalabilitas selesai
│    │    │    │
│    │    │    └─── M4: Report + slide final
```

| Milestone | Tanggal Target* | Definition of Done |
|-----------|----------------|--------------------|
| M1 | Akhir Pekan 1 | Baseline Drain tervalidasi vs README logparser |
| M2 | Akhir Pekan 2 | Matriks 8×16 GA & PA lengkap, error log terdokumentasi |
| M3 | Akhir Pekan 3 | Heatmap sensitivity + scaling curve siap |
| M4 | Akhir Pekan 4 | Laporan PDF + slide + repo ter-tag |

*Sesuaikan dengan tanggal kalender mata kuliah.

---

## 6. Risk Management

| Risk | Likelihood | Impact | Mitigasi |
|------|-----------|--------|----------|
| Parser Tier-2 crash/timeout | Tinggi | Sedang | Timeout 30 menit; downgrade ke Tier-1 only |
| Colab disconnect saat eksperimen panjang | Tinggi | Sedang | Checkpoint hasil ke Google Drive per dataset |
| DivLog tidak feasible (biaya OpenAI) | Tinggi | Rendah | Skip Tier-3; ganti dengan ablation Tier-1 |
| Dataset full-scale terlalu besar untuk RAM 12 GB | Sedang | Sedang | Cap volume di 100K untuk parser O(n²) |
| Konflik dependensi (regex, numpy) | Sedang | Tinggi | Pin semua versi di `requirements.txt`; gunakan venv |
| FGA tidak tersedia di evaluator | Rendah | Rendah | Skip FGA, gunakan GA + PA sebagai metrik utama |
| Ground truth anomali tidak tersedia untuk dataset selain HDFS | Sedang | Rendah | Batasi downstream eksperimen ke HDFS saja |

---

## 7. Struktur Repository

```
KBJFPv2/
├── README.md
├── PROJECT_PLAN.md              # dokumen ini
├── requirements.txt
├── data/
│   ├── loghub_2k_corrected/    # 16 dataset (primary, ground-truth dikoreksi)
│   ├── loghub_2k/              # 16 dataset original (validasi vs ICSE 2019)
│   └── loghub_full/            # dataset skalabilitas (gitignore)
├── scripts/
│   ├── run_benchmark.py        # runner utama
│   ├── abstraction_metrics.py  # over/under-abstraction
│   ├── downstream_anomaly.py   # PCA-based detection
│   └── visualize.py            # generate semua chart
├── notebooks/
│   ├── 01_setup_demo.ipynb
│   ├── 02_full_benchmark.ipynb
│   ├── 03_sensitivity.ipynb
│   └── 04_downstream_report.ipynb
├── results/
│   ├── week1_baseline_drain.csv
│   ├── week2_accuracy.csv
│   ├── week3_sensitivity.csv
│   └── week3_scalability.csv
├── figures/                    # semua chart PNG/PDF
└── report/
    ├── report.pdf
    └── slide.pdf
```

---

## 8. Success Criteria

Project dianggap **berhasil** jika:

- ✅ Minimal 8 parser Tier-1 berjalan pada 16 dataset → matriks akurasi lengkap.
- ✅ Hyperparameter sensitivity Drain & Brain terdokumentasi dengan heatmap.
- ✅ Scaling curve untuk minimal 3 parser pada minimal 3 volume berbeda.
- ✅ Minimal 7 dari 10 visualisasi terhasilkan.
- ✅ Downstream anomaly detection didemonstrasikan pada minimal 1 dataset (HDFS).
- ✅ Laporan komparatif final terselesaikan dengan diskusi rekomendasi parser.
- ✅ Repository reproducible — orang lain bisa replikasi hasil.

**Bonus** jika tercapai:
- 🌟 Tier-2 parser semua tereksekusi (14 parser total).
- 🌟 CD diagram dengan statistical significance.
- 🌟 Tier-3 (NuLog atau DivLog) berhasil dijalankan.

---

## 9. Referensi

**Repository Utama**
- [logpai/logparser](https://github.com/logpai/logparser)

**Dataset**
- [loghub_2k_corrected](https://github.com/logpai/logparser/tree/main/data/loghub_2k_corrected) — **primary**, ground-truth template yang sudah dikoreksi (2K baris × 16 sistem)
- [loghub_2k](https://github.com/logpai/logparser/tree/main/data/loghub_2k) — original, untuk validasi terhadap paper ICSE 2019
- [Loghub v8 — full-scale (Zenodo 8196385)](https://zenodo.org/records/8196385) — 10K–10M baris untuk uji skalabilitas

> 📝 **Catatan:** Dokumen tugas asli (`.docx`) menyebut Zenodo URL `15493424`, namun URL tersebut sebenarnya merujuk ke dataset _forensic timeline (Plaso)_ yang tidak terkait dengan log parsing. Loghub yang benar ada di Zenodo `8196385`. Konfirmasi ke dosen/asisten jika ragu.

**Paper**
- Zhu et al. *Tools and Benchmarks for Automated Log Parsing.* ICSE 2019. [arXiv](https://arxiv.org/pdf/1811.03509.pdf)
- He et al. *An Evaluation Study on Log Parsing and Its Use in Log Mining.* DSN 2016.
- He et al. *Drain: An Online Log Parsing Approach with Fixed Depth Tree.* ICWS 2017.
- Yu et al. *Brain: Log Parsing with Bidirectional Parallel Tree.* TSC 2023.
- Xu et al. *DivLog: Log Parsing with Prompt Enhanced In-Context Learning.* ICSE 2024.
- Xu et al. *Detecting Large-Scale System Problems by Mining Console Logs.* SOSP 2009. (untuk downstream PCA anomaly detection)
