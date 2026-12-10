# Tone Bench: Labeling Sound Through Data

> **Can a machine hear genres?**  
> An end-to-end audio feature extraction, music genre classification, and mastering benchmark pipeline built to bridge machine learning insights with human audio engineering decisions.

---

## Overview

**Tone Bench** explores how acoustic properties translate into numerical data—and how far machine learning can go in classifying musical genres and assisting audio engineers during mixing and mastering.

Rather than treating genre classification purely as an abstract accuracy competition, Tone Bench pairs statistical modeling with **genre-specific audio benchmarks** and **human-readable diagnostic notes**. These notes highlight deviations from genre norms so engineers can quickly evaluate whether a sonic deviation is an intentional creative choice or an issue worth addressing before final delivery.

### Core Objectives
1. **Benchmark Genre Classifiers:** Train and evaluate multi-class machine learning models.
2. **Stress-Test Against Modern Mastering:** Evaluate how a model trained on older dynamic masters performs when exposed to modern, heavily limited productions.
3. **Engineer-Assist Decision Notes:** Generate plain-English mastering feedback comparing any input track against genre medians and interquartile ranges (IQR).

---

## Presentation & External Audio Datasets

Because GitHub enforces strict repository and file size limits, large raw audio files are hosted on a dedicated Google Drive rather than stored directly in this repository:

* **Project Presentation (Canva):** [View Tone Bench Presentation](https://canva.link/hyuhvfqe2pg525d)
* **Test Audio Samples (`audio_testers`):** [Download from Google Drive](https://drive.google.com/drive/folders/1f-x2o7cjJ5ri27tdC3hKU10XTUjwK0UG?usp=drive_link)
* **GTZAN Reference Audio (`gtzan_audio_references`):** [Download from Google Drive](https://drive.google.com/drive/folders/1f-x2o7cjJ5ri27tdC3hKU10XTUjwK0UG?usp=drive_link)

---

## Turning Sound Into Numbers

Tone Bench extracts **57 acoustic features** across six core perceptual dimensions:

1. **Loudness & Dynamics:** RMS energy (mean and variance) to capture overall perceived volume and dynamic range.
2. **Brightness & Timbre:** Spectral centroid, spectral rolloff, and spectral bandwidth to measure high-frequency presence and tonal balance.
3. **Transients & Percussion:** Zero-crossing rate (ZCR) and harmonic/percussive energy separation to quantify transient sharpness.
4. **Harmonic & Tonal Content:** Chroma features (12 pitch classes) to summarize harmonic distribution and key tendencies.
5. **Vocal & Formant Envelope:** 20 Mel-Frequency Cepstral Coefficients (MFCCs, mean and variance) to capture timbral texture.
6. **Rhythm & Groove:** Tempo (BPM) and beat-tracking statistics to characterize rhythmic pacing.

---

## Key Experiments & Results

### 1. Baseline Classification
* **Dataset:** 1,000 audio clips (30s each) across **10 genres** (100 clips/genre), 57 features.
* **Model Comparison (Validation / Holdout Test):**
  * **Random Forest:** **70.0%** validation / **71.0%** test accuracy *(Selected Best Model)*
  * **Gradient Boosting:** **69.3%** validation accuracy
  * **K-Nearest Neighbors (KNN):** **65.6%** validation accuracy

### 2. Legacy Model vs. Modern Catalog
* **Test Setup:** 54 modern commercial tracks across 4 genres (11 clips/genre evaluated), 57 features.
* **Old Model on New Catalog:** Accuracy dropped from 70% to **31.5%**, driven by modern brickwall limiting, squashed transients, and elevated low-end energy.
* **Retrained Model on New Catalog:** Accuracy recovered to **65.0%**, with remaining errors driven by overlapping sub-bass/programmed drum production across modern Pop, Electronic, and Hip-Hop, alongside smaller sample size constraints.

---

## Human-Readable Mastering Notes

Because **audio engineers ≠ data analysts**, Tone Bench translates raw feature deviations into immediate session feedback:

```text
• "RMS mean 0.2818 is louder than genre median (0.1824); above IQR [0.129, 0.227]."
• "Centroid 2869.2 Hz is brighter than genre median (2500.5 Hz); above IQR [2243, 2783]."
• "ZCR mean 0.1340 is higher (more transients/scratchiness) than median (0.1068)."
```

### Key Philosophy: Human-in-the-Loop
* **Model flags the deviation** against statistical genre norms.
* **Human judges the intention** based on the artistic vision of the song.
* Deviations are not automatically errors—they serve as a diagnostic compass so engineers can decide whether to refine the mix/master or proceed with the final master.

---

## Repository Structure

```text
tonebench-finalproject/
├── data/
│   ├── audio/
│   │   ├── audio_testers/
│   │   │   └── README.md                    # Google Drive download link inside
│   │   └── gtzan_audio_references/
│   │       └── README.md                    # Google Drive download link inside
│   ├── clean/
│   │   ├── genre_benchmarks_long.csv
│   │   ├── genre_mastering_benchmarks.csv
│   │   └── updated_references.csv
│   └── raw/
│       └── features_30_sec.csv
├── figures/
│   ├── human.png
│   ├── old_vs_new.png
│   └── presentation_symbols.png
├── models/
│   ├── genre_classifier.joblib
│   └── genre_classifier_44k.joblib
├── notebooks/
│   ├── audio_analysis_gtzan.ipynb
│   ├── gtzan_ml_models.ipynb
│   └── new_catalog_model.ipynb
├── slides/
│   └── README.md                            # Canva presentation link inside
├── .gitignore
├── .python-version
├── README.md
├── pyproject.toml
└── uv.lock
```

---

## Getting Started

### Prerequisites
* Python 3.9+
* [`uv`](https://docs.astral.sh/uv/) (recommended) or `pip` / Conda (`librosa`, `scikit-learn`, `pandas`, `numpy`, `matplotlib`, `seaborn`)

### Installation & Quick Run
```bash
# Clone the repository
git clone https://github.com/FranciscoDosReis/tonebench-finalproject.git
cd tonebench-finalproject

# Option A: Install locked environment with uv (recommended)
uv sync

# Option B: Install dependencies into an active Conda/virtual environment
pip install .
```

1. *(Optional for the updated model test run)* Download the audios from Google Drive and place them inside `data/audio/audio_testers/` and `data/audio/gtzan_audio_references/`.
2. Run `notebooks/audio_analysis_gtzan.ipynb` to extract acoustic features and build genre IQR benchmarks.
3. Run `notebooks/gtzan_ml_models.ipynb` and `notebooks/new_catalog_model.ipynb` to train, evaluate, and generate mastering diagnostic notes.

---

## Future Roadmap

* **Expand the Modern Catalog:** Scale beyond 54 tracks to reduce variance and capture finer sub-genre distinctions across contemporary streaming releases.
* **Interactive DAW / Web Companion:** Build a lightweight web UI or plugin helper where engineers can drop a bounce and inspect real-time IQR deviations against reference genres.

---

## Author

**Francisco Reis**
