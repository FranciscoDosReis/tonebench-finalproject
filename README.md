# Tone Bench: Labeling Sound Through Data

> **Can a machine hear genres?**  
> An end-to-end audio feature extraction, music genre classification, and mastering benchmark pipeline built to bridge machine learning insights with human audio engineering decisions.

---

## Overview

**Tone Bench** explores how acoustic properties translate into numerical data—and how far machine learning can go in classifying musical genres and assisting audio engineers during mixing and mastering.

Rather than treating genre classification purely as an abstract accuracy competition, Tone Bench pairs statistical modeling with **genre-specific audio benchmarks** and **human-readable diagnostic notes**. These notes highlight deviations from genre norms so engineers can quickly evaluate whether a sonic deviation is an intentional creative choice or an issue worth addressing before final delivery.

---

## Core Objectives

1. **Benchmark Genre Classifiers:** Train and evaluate multi-class machine learning models.
2. **Stress-Test Against Modern Mastering:** Evaluate how a model trained on older dynamic masters performs when exposed to modern, heavily limited productions.
3. **Engineer-Assist Decision Notes:** Generate plain-English mastering feedback comparing any input track against genre medians and interquartile ranges (IQR).

---

## Turning Sound Into Numbers

Tone Bench extracts **57 acoustic features** across six core perceptual dimensions:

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


• "RMS mean 0.2818 is louder than genre median (0.1824); above IQR [0.129, 0.227]."
• "Centroid 2869.2 Hz is brighter than genre median (2500.5 Hz); above IQR [2243, 2783]."
• "ZCR mean 0.1340 is higher (more transients/scratchiness) than median (0.1068)."


### Key Philosophy: Human-in-the-Loop
* **Model flags the deviation** against statistical genre norms.
* **Human judges the intention** based on the artistic vision of the song.
* Deviations are not automatically errors, they serve as a diagnostic compass so engineers can decide whether to refine the mix/master or proceed with the final master.

---

## Repository Structure

```text
├── data/
│   ├── audio/
│   │   ├── audio_testers/
│   │   │   └── README.md                    # Download link inside
│   │   └── gtzan_audio_references/
│   │       └── README.md                    # Download link inside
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
│   └── README.md                            # Presentation link inside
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
* `librosa`, `scikit-learn`, `pandas`, `numpy`, `matplotlib`, `seaborn`

### Installation & Quick Run

# Clone the repository
git clone https://github.com/FranciscoDosReis/tonebench-finalproject.git

---

## Future Roadmap

* **Expand the Modern Catalog:** Scale beyond 54 tracks to reduce variance and capture finer sub-genre distinctions across contemporary streaming releases.
* **Interactive DAW / Web Companion:** Build a lightweight web UI or plugin helper where engineers can drop a bounce and inspect real-time IQR deviations against reference genres.

---

## Author

**Francisco Reis**  
