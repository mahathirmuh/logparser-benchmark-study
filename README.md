# Logparser Benchmark Study

> Studi komparatif **17 algoritma log parsing** pada toolkit [logpai/logparser](https://github.com/logpai/logparser) — benchmark akurasi, efisiensi, dan kualitas template pada **16 dataset `loghub_2k_corrected`**.

![Status](https://img.shields.io/badge/status-in--progress-yellow)
![Python](https://img.shields.io/badge/python-3.10-blue)
![License](https://img.shields.io/badge/license-Academic-lightgrey)

**Mata Kuliah:** Komputasi Berbasis Jaringan
**Area:** Digital Forensics & Incident Response

---

## Apa Itu Project Ini?

Log abstraction (log parsing) adalah proses otomatis mengubah raw log message yang tidak terstruktur menjadi **event template** terstruktur — mengganti bagian dinamis (angka, IP, path, ID) dengan wildcard `<*>`. Proses ini fundamental dalam pipeline log analytics modern, AIOps, dan Digital Forensics & Incident Response (DFIR).

Repo ini mendokumentasikan **studi komparatif** untuk menjawab:

1. **Akurasi** — parser mana yang menghasilkan template paling akurat (GA, PA, FGA)?
2. **Efisiensi** — bagaimana trade-off antara akurasi vs. parsing time & memory?
3. **Skalabilitas** — bagaimana performa pada volume log 2K → 500K baris?
4. **Robustness** — seberapa sensitif parser terhadap hyperparameter?
5. **Downstream impact** — bagaimana kualitas parsing mempengaruhi anomaly detection?

---

## Quick Links

| Dokumen | Isi |
|---------|-----|
| [PROJECT_PLAN.md](PROJECT_PLAN.md) | Requirements, fase mingguan, timeline, risk management, success criteria |
| [SETUP.md](SETUP.md) | Panduan instalasi (Colab / Windows / Linux) + troubleshooting |
| [Log abstraction-parser.docx](Log%20abstraction-parser.docx) | Dokumen tugas asli |

---

## Scope

### Parser yang Dievaluasi (17 algoritma)

| Tier | Parser | Status |
|------|--------|--------|
| **Tier-1 (Wajib)** | Drain, Brain, IPLoM, Spell, Logram, AEL, LenMa, SLCT | Akan dijalankan penuh |
| **Tier-2 (Best-effort)** | LKE, LFA, LogSig, SHISO, LogCluster, LogMine, MoLFI, ULP | Sesuai resource |
| **Tier-3 (Opsional)** | NuLog, DivLog | Butuh GPU / OpenAI API |

### Dataset (16 sistem)

HDFS, Hadoop, Spark, Zookeeper, BGL, HPC, Thunderbird, Windows, Linux, Android, HealthApp, Apache, Proxifier, OpenSSH, OpenStack, Mac.

Sumber: [`loghub_2k_corrected`](https://github.com/logpai/logparser/tree/main/data/loghub_2k_corrected) (primary, ground-truth dikoreksi, 2.000 baris/sistem) + [Loghub v8 full-scale (Zenodo 8196385)](https://zenodo.org/records/8196385) untuk uji skalabilitas.

---

## Quick Start

```bash
# Clone repo
git clone https://github.com/mahathirmuh/logparser-benchmark-study.git
cd logparser-benchmark-study

# Install (lihat SETUP.md untuk detail)
python -m venv .venv
.\.venv\Scripts\Activate.ps1     # Windows
# source .venv/bin/activate      # Linux/macOS

pip install logparser3 regex==2022.3.2 numpy pandas scipy scikit-learn \
            matplotlib seaborn memory_profiler tqdm openpyxl

# Clone toolkit logparser untuk akses dataset
git clone https://github.com/logpai/logparser.git
```

Verifikasi instalasi di **[SETUP.md §Verifikasi Hasil](SETUP.md#verifikasi-hasil)**.

---

## Roadmap

```
Pekan 1: Environment Setup & Baseline
Pekan 2: Full Benchmark Tier-1 (8 parser × 16 dataset)
Pekan 3: Hyperparameter Sensitivity & Skalabilitas
Pekan 4: Downstream Anomaly Detection & Final Report
```

Detail per pekan: [PROJECT_PLAN.md §3](PROJECT_PLAN.md#3-project-plan--phases).

---

## Metrik Evaluasi

| Kategori | Metrik |
|----------|--------|
| **Akurasi** | Group Accuracy (GA), Parsing Accuracy (PA), Full-Group Accuracy (FGA) |
| **Efisiensi** | Parsing Time (detik), Peak Memory (MB), Throughput (baris/detik) |
| **Kualitas Template** | Over-abstraction Rate, Under-abstraction Rate, Template Stability (CV) |

---

## Deliverable Akhir

- ✅ Matriks akurasi GA & PA (parser × dataset)
- ✅ Heatmap hyperparameter sensitivity (Drain & Brain)
- ✅ Scaling curve (parsing time vs. volume)
- ✅ Downstream anomaly detection (PCA-based pada HDFS)
- ✅ 10 visualisasi komparatif (heatmap, radar, Pareto, CD diagram)
- ✅ Laporan PDF 8–12 halaman + slide presentasi
- ✅ Notebook Colab reproducible

---

## Referensi Utama

- **Toolkit:** [logpai/logparser](https://github.com/logpai/logparser)
- **Paper:** Zhu et al. _Tools and Benchmarks for Automated Log Parsing._ ICSE 2019. [[arXiv]](https://arxiv.org/pdf/1811.03509.pdf)
- **Dataset:** [Loghub on Zenodo](https://zenodo.org/records/15493424)

Daftar referensi lengkap: [PROJECT_PLAN.md §9](PROJECT_PLAN.md#9-referensi).

---

## Author

**Mahathir Muhammad** — [@mahathirmuh](https://github.com/mahathirmuh)

---

## License

Project akademik untuk keperluan mini project mata kuliah Komputasi Berbasis Jaringan. Toolkit `logpai/logparser` mengikuti lisensi MIT (lihat repo aslinya).
