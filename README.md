<div align="center">

# NitroXAI

**Learning Complementary Sequence Representations for Human S-Nitrosylation Site Prediction**

[![Python 3.11](https://img.shields.io/badge/Python-3.11.16-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![PyTorch 2.13](https://img.shields.io/badge/PyTorch-2.13.0-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![ESM-2 150M](https://img.shields.io/badge/ESM--2-150M-6B46C1)](https://github.com/facebookresearch/esm)
[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22238589.svg)](https://doi.org/10.5281/zenodo.22238589)
[![License: MIT](https://img.shields.io/badge/License-MIT-2EA44F.svg)](LICENSE)

<p>
  <a href="#overview">Overview</a> •
  <a href="#repository-contents">Repository Contents</a> •
  <a href="#installation">Installation</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#command-line-reference">CLI Reference</a> •
  <a href="#benchmark-performance">Performance</a> •
  <a href="#training-and-reproducibility">Reproducibility</a> •
  <a href="#citation">Citation</a>
</p>

</div>

---

## Overview

**NitroXAI** is a sequence-based deep learning framework for residue-level **human S-nitrosylation (SNO) site prediction** with **256-step Integrated Gradients (IG)** post-hoc attribution. It distributes two frozen five-fold ensemble predictors for scoring candidate cysteine residues from complete protein sequences:

| Model | Representation | Architecture | Trainable Params | Decision Threshold |
| :--- | :--- | :--- | ---: | ---: |
| **NitroXAI** | Handcrafted 61 × 27 descriptors + frozen full-protein **ESM-2 150M** (61 × 640) | CNN–BiLSTM + attention-pooled ESM-2 fusion | 195,970 | `0.5757` |
| **SNO-CLIM** | Handcrafted 61 × 27 biochemical & cysteine-relative positional descriptors | Lightweight CNN–BiLSTM baseline | 154,369 | `0.5858` |

Both packages provide single-site scoring, all-cysteine proteome scanning, FASTA / raw-sequence / UniProt workflows, batch processing, CPU or CUDA execution, and residue-level post-hoc attribution.

<div align="center">
  <img src="assets/nitroxai_vs_snoclim.gif" alt="SNO-CLIM vs NitroXAI conceptual animation" width="92%"/>
  <br/>
  <sub><em>Note: Conceptual animation for illustration only; not real per-site model outputs.</em></sub>
</div>

---

## Repository Contents

| File | Size | Description |
| :--- | ---: | :--- |
| **`NitroXAI-Inference.zip`** | ~13 MB | Frozen inference release (`nitroxai 0.1.1.post1` & `snoclim 0.1.1.post1` wheels, matching source code, five-fold checkpoints & scalers, `environment-nitroxai_cv.yml`, `examples/reviewer_sample.fasta`, and 256-step Integrated Gradients). Extracts to `NitroXAI-Inference/`. |
| **`NitroXAI-Reproducibility.zip`** | ~23 MB | Complete training and analysis archive: curated human site cohort, exact protein-grouped folds and training row orders, feature-generation & training code, verification scripts, and numerical outputs. Extracts to `NitroXAI-Reproducibility/`. |
| **`DATASET.zip`** | ~1.9 MB | Curated human S-nitrosylation FASTA and labeled cysteine site dataset derived from iCysMod and mapped to UniProt. |
| **`environment-nitroxai_cv.yml`** | <1 KB | Conda environment specification (Python `3.11.16`) shared by inference and training workflows. |
| **`LICENSE`** | 1 KB | MIT License. |

---

## Installation

Extract `NitroXAI-Inference.zip`, create the `nitroxai_cv` Conda environment, and install both frozen wheel packages:

```bash
unzip NitroXAI-Inference.zip
cd NitroXAI-Inference

conda env create -f environment-nitroxai_cv.yml
conda activate nitroxai_cv

python -m pip install SNO-CLIM/dist/*.whl NitroXAI/dist/*.whl
```

Verify the installation:

```bash
nitroxai --version && nitroxai info
snoclim --version && snoclim info
```

> [!NOTE]
> - Both packages install locally from `SNO-CLIM/dist/*.whl` and `NitroXAI/dist/*.whl`; matching source code is included inside each subfolder.
> - NitroXAI uses the frozen **ESM-2 150M** backbone (`esm2_t30_150M_UR50D`), which `fair-esm` automatically downloads into the PyTorch cache on first run.
> - Model weights, input features, fold scalers, ensemble averaging, and decision thresholds are fully frozen and unchanged from the archived Zenodo release ([10.5281/zenodo.22238589](https://doi.org/10.5281/zenodo.22238589)). Integrated Gradients in `0.1.1.post1` uses **256 right-Riemann steps**, a zero reference in each standardized input space, and the pre-sigmoid logit.

---

## Quick Start

> [!IMPORTANT]
> **Always provide the complete protein sequence to NitroXAI.**
> NitroXAI embeds the full-length protein sequence with frozen ESM-2 before extracting cysteine-centered 61-residue windows. Do not pass pre-cut 61-residue fragments. All residue coordinates are **one-based**.

Run inference and 256-step Integrated Gradients attribution on the included sample inputs (from `NitroXAI-Inference/`):

```bash
# All-cysteine FASTA scanning
snoclim predict --fasta examples/reviewer_sample.fasta --output snoclim_predictions.csv
nitroxai predict --fasta examples/reviewer_sample.fasta --output nitroxai_predictions.csv

# Residue-level 256-step Integrated Gradients explanation for Cys9
snoclim explain --sequence "MPEPTIDECPEPTIDE" --position 9 --output snoclim_explanation.csv
nitroxai explain --sequence "MPEPTIDECPEPTIDE" --position 9 --output nitroxai_explanation.csv
```

Use `--device auto`, `--device cpu`, or `--device cuda` to control hardware placement.

---

## Command-Line Reference

<details open>
<summary><strong>NitroXAI CLI (<code>nitroxai</code>)</strong></summary>

```bash
# Scan all cysteines in a protein (FASTA, UniProt accession, or full raw sequence)
nitroxai predict --fasta protein.fasta
nitroxai predict --uniprot P04637
nitroxai predict --sequence "M..."

# Score a single 1-based cysteine coordinate
nitroxai predict --uniprot P04637 --position 182
nitroxai predict --fasta protein.fasta --position 182 --output prediction.csv

# Batch inference from a multi-FASTA or accession list
nitroxai batch --fasta proteins.fasta --output predictions.csv
nitroxai batch --accessions accessions.txt --output predictions.csv

# 256-step Integrated Gradients attribution (optionally export ESM attention weights)
nitroxai explain --uniprot P04637 --position 182 --output explanation.csv
nitroxai explain --uniprot P04637 --position 182 --attention --output explanation.json
```

</details>

<details>
<summary><strong>SNO-CLIM CLI (<code>snoclim</code>)</strong></summary>

```bash
# Scan all cysteines or score a single 1-based cysteine coordinate
snoclim predict --fasta protein.fasta
snoclim predict --uniprot P04637
snoclim predict --sequence "MPEPTIDECPEPTIDE" --position 9

# Batch inference from a multi-FASTA or accession list
snoclim batch --fasta proteins.fasta --output predictions.csv
snoclim batch --accessions accessions.txt --output predictions.csv

# 256-step Integrated Gradients attribution (optionally include feature-group breakdown)
snoclim explain --uniprot P04637 --position 182 --output explanation.csv
snoclim explain --uniprot P04637 --position 182 --detailed --output explanation.csv
```

</details>

Run `nitroxai --help` or `snoclim --help` for all options (`--format table|csv|json`, `--device`, `--protein-id`).

---

## Benchmark Performance

Evaluated on the frozen protein-grouped human independent test set (**758** proteins, **10,138** cysteine sites: **1,888** annotated SNO positives and **8,250** operational negatives; zero protein overlap with development):

| Model | MCC | AUROC | AUPRC | Sensitivity | Specificity |
| :--- | ---: | ---: | ---: | ---: | ---: |
| **NitroXAI** | **0.512** | **0.882** | **0.625** | **0.789** | **0.813** |
| NitroXAI-NoPos | 0.466 | 0.863 | 0.591 | 0.763 | 0.792 |
| **SNO-CLIM** | 0.430 | 0.840 | 0.507 | 0.760 | 0.762 |
| ESM-2-only (attention-pooled) | 0.343 | 0.784 | 0.456 | 0.721 | 0.706 |
| Central-ESM logistic regression | 0.316 | 0.765 | 0.427 | 0.693 | 0.700 |

---

## Training and Reproducibility

Full training code, exact protein-grouped splits, feature caching, and numerical analysis outputs are packaged in `NitroXAI-Reproducibility.zip`:

```bash
unzip NitroXAI-Reproducibility.zip
cd NitroXAI-Reproducibility
tar -xf data_and_raw_results.tar.xz
```

### 1. Verify Splits & Recompute Reported Metrics (CPU)

```bash
cd training
conda activate nitroxai_cv
python code/verify.py
```

### 2. Feature Extraction & Model Training (CUDA GPU Recommended)

```bash
# Quick smoke test on two short proteins per split
python code/build_features.py smoke_features --smoke

# Full feature cache (~8 GB) and model training
python code/build_features.py features
python code/train.py SNO-CLIM
python code/train.py NitroXAI
python code/train.py ESM-2-only
python code/train.py NitroXAI-NoPos
python code/train.py Central-ESM-logistic
```

See `NitroXAI-Reproducibility/README.md` and `NitroXAI-Reproducibility/training/README.md` for repeat-seed, partition-sensitivity, and benchmark (`--benchmark`) options.

---

## Interpretability & Scope

<div align="center">
  <img src="assets/ig_sno_pink_glow.gif" alt="NitroXAI sequence scanning and 256-step Integrated Gradients conceptual animation" width="92%"/>
  <br/>
  <sub><em>Note: Conceptual animation for illustration only; not real per-site model outputs.</em></sub>
</div>

<br/>

NitroXAI and SNO-CLIM are designed to prioritize candidate human S-nitrosylation sites for site-resolved mass spectrometry and guide targeted flanking-residue mutagenesis. Predicted sites represent computational candidates requiring experimental validation, and Integrated Gradients scores provide **post-hoc attributions of model inputs** rather than direct proof of biochemical causality.

---

## Citation

If you use NitroXAI, SNO-CLIM, or the curated human dataset in your work, please cite the Zenodo archive and accompanying manuscript:

```bibtex
@software{ray2026nitroxai,
  author    = {Ray, Soumyadeep and Bagler, Ganesh},
  title     = {NitroXAI: Learning Complementary Sequence Representations for Human S-Nitrosylation Site Prediction},
  year      = {2026},
  version   = {v0.1.1},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.22238589},
  url       = {https://doi.org/10.5281/zenodo.22238589}
}
```

---

## Authors & License

Copyright © 2026 **Soumyadeep Ray** and **Ganesh Bagler** (IIIT-Delhi).
Correspondence: `bagler@iiitd.ac.in`

Released under the **MIT License** (see [LICENSE](LICENSE)). Third-party services and pretrained weights (including UniProt APIs and Meta AI's ESM-2 weights) remain subject to their respective licenses.
