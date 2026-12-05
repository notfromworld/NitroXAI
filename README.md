# NitroXAI

**NitroXAI** is a sequence-based framework for residue-level **human S-nitrosylation (SNO) site prediction** with post-hoc **Integrated Gradients (IG)** attribution. It provides two frozen five-fold ensemble predictors for identifying candidate S-nitrosylated cysteine residues from complete protein sequences:

- **NitroXAI** — a hybrid model integrating handcrafted biochemical and cysteine-relative positional descriptors with contextual **ESM-2 150M** protein language model representations through attention-based fusion.
- **SNO-CLIM** — a lightweight **CNN-BiLSTM** baseline using handcrafted biochemical and positional features.

Both predictors support single-cysteine scoring, all-cysteine scanning, raw sequence, FASTA, and optional UniProt inputs, batch prediction, and **256-step Integrated Gradients** post-hoc attribution.

---

## Repository Contents

| Archive / File | Description |
| :--- | :--- |
| `NitroXAI-SNOCLIM-Inference_new.zip` | Frozen **NitroXAI** (`nitroxai 0.1.1.post1`) and **SNO-CLIM** (`snoclim 0.1.1.post1`) inference wheels, matching source code, five-fold checkpoints and scalers, `environment-nitroxai_cv.yml`, `examples/reviewer_sample.fasta`, and 256-step Integrated Gradients attribution (`NitroXAI-SNOCLIM-Inference-256/`). |
| `NitroXAI-Revision_new.zip` | Curated human site cohort, exact protein-grouped folds and training row order, model training and feature-generation code, analysis scripts, and numerical outputs from the revision analyses (`NitroXAI-Revision/`). |
| `DATASET.zip` | Curated S-nitrosylation dataset archive. |
| `environment-nitroxai_cv.yml` | Conda environment specification (Python 3.11.16) for both inference and training (`nitroxai_cv`). |
| `LICENSE` | MIT License. |

---

## Installation (Inference Package)

Extract `NitroXAI-SNOCLIM-Inference_new.zip`, create the included Python 3.11 Conda environment (`nitroxai_cv`), and install both wheels from the extracted folder:

```bash
unzip NitroXAI-SNOCLIM-Inference_new.zip
cd NitroXAI-SNOCLIM-Inference-256
conda env create -f environment-nitroxai_cv.yml
conda activate nitroxai_cv
python -m pip install SNO-CLIM/dist/*.whl NitroXAI/dist/*.whl
```

> **Notes:**
> - Both packages require the dependencies listed in their `pyproject.toml` files (matching source code is included under `NitroXAI/` and `SNO-CLIM/`).
> - NitroXAI uses the frozen **ESM-2 150M** model (`esm2_t30_150M_UR50D`), which `fair-esm` retrieves into the PyTorch cache on first use if not already present.
> - Prediction thresholds, model weights, input features, and ensemble averaging are frozen and unchanged from the original Zenodo inference release. Integrated Gradients explanations in `0.1.1.post1` use **256 right-Riemann integration steps**, a zero reference in each standardized input space, and the pre-sigmoid logit.

---

## Release and Citation

The original frozen inference release (**NitroXAI v0.1.1**) is permanently archived on Zenodo:

- **Zenodo DOI:** [10.5281/zenodo.22238589](https://doi.org/10.5281/zenodo.22238589)

The inference pipeline is fully frozen: it **does not retrain models, refit preprocessing scalers, optimize decision thresholds, or fine-tune ESM-2** during prediction.

If you use NitroXAI or SNO-CLIM in academic work, please cite the Zenodo software record and associated manuscript.

---

## Important Input Rule

> **For NitroXAI, always provide the complete protein sequence.**

NitroXAI encodes the **full protein sequence** with frozen ESM-2 before extracting **cysteine-centred 61-residue contextual windows** for prediction. **Do not pass a pre-extracted 61-residue fragment** as the input protein sequence. All residue positions are **one-based**.

---

## Command-Line Usage

Use `--device auto`, `--device cpu`, or `--device cuda` to control execution hardware. Run `nitroxai --help` or `snoclim --help` for full CLI options.

### Quick Start (Included Sample FASTA)

From the extracted `NitroXAI-SNOCLIM-Inference-256/` directory:

```bash
snoclim predict --fasta examples/reviewer_sample.fasta --output snoclim_predictions.csv
nitroxai predict --fasta examples/reviewer_sample.fasta --output nitroxai_predictions.csv
snoclim explain --sequence "MPEPTIDECPEPTIDE" --position 9 --output snoclim_explanation.csv
nitroxai explain --sequence "MPEPTIDECPEPTIDE" --position 9 --output nitroxai_explanation.csv
```

### NitroXAI

```bash
# Check installation and frozen model metadata
nitroxai --version
nitroxai info

# Scan all cysteines from a FASTA file, UniProt accession, or complete sequence
nitroxai predict --fasta protein.fasta
nitroxai predict --uniprot P04637
nitroxai predict --sequence "M..."

# Predict a specific 1-based cysteine position
nitroxai predict --uniprot P04637 --position 182
nitroxai predict --fasta protein.fasta --position 182 --output prediction.csv

# Batch prediction from multi-FASTA or UniProt accession list
nitroxai batch --fasta proteins.fasta --output predictions.csv
nitroxai batch --accessions accessions.txt --output predictions.csv

# Post-hoc 256-step Integrated Gradients attribution for one cysteine
nitroxai explain --uniprot P04637 --position 182 --output explanation.csv
nitroxai explain --uniprot P04637 --position 182 --attention --output explanation.json
```

### SNO-CLIM

```bash
# Check installation and frozen model metadata
snoclim --version
snoclim info

# Scan all cysteines or score a specific 1-based cysteine position
snoclim predict --fasta protein.fasta
snoclim predict --uniprot P04637
snoclim predict --sequence "MPEPTIDECPEPTIDE" --position 9

# Batch prediction from multi-FASTA or UniProt accession list
snoclim batch --fasta proteins.fasta --output predictions.csv
snoclim batch --accessions accessions.txt --output predictions.csv

# Post-hoc 256-step Integrated Gradients attribution for one cysteine
snoclim explain --uniprot P04637 --position 182 --output explanation.csv
snoclim explain --uniprot P04637 --position 182 --detailed --output explanation.csv
```

---

## Training and Reproducibility

Complete training code, the curated human site cohort, exact protein-grouped folds, training row orders, and numerical outputs from the revision analyses are provided in `NitroXAI-Revision_new.zip`:

```bash
unzip NitroXAI-Revision_new.zip
cd NitroXAI-Revision
tar -xf data_and_raw_results.tar.xz
```

See `NitroXAI-Revision/README.md` and `NitroXAI-Revision/training/README.md` for step-by-step verification (`python code/verify.py`) and retraining instructions.

---

## Interpretability and Intended Use

NitroXAI and SNO-CLIM are intended for computational prioritization of candidate human S-nitrosylation sites, large-scale screening, and hypothesis generation for site-resolved experimental validation and flanking-residue mutagenesis. Integrated Gradients outputs provide **post-hoc attributions of model inputs** rather than direct evidence of biochemical causality, and predicted SNO sites require experimental validation.

---

## Authors and License

Copyright © 2026 **Soumyadeep Ray and Ganesh Bagler**. Correspondence: `bagler@iiitd.ac.in`.

Distributed under the **MIT License** (see `LICENSE`). Third-party resources and dependencies, including UniProt services and ESM-2 model weights, remain subject to their respective licenses and terms of use.
