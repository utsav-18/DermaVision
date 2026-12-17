# DermaVision

**An Explainable Deep Learning Framework for Skin Cancer Diagnosis**

> **Project status** — Planning and repository setup. Implementation has yet to begin. No model has been trained or evaluated.

DermaVision is a capstone research project on seven-class skin lesion classification using dermoscopic images from [HAM10000](https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000). The team will study whether a compact image classifier can distinguish visually similar lesions and show which regions influenced each prediction.

## Objectives

- Build a lightweight classifier that extracts features and predicts a lesion class in one network.
- Measure whether particle swarm optimization (PSO) improves performance over a fixed baseline.
- Examine errors across all seven classes, including less common lesions.
- Present predictions and visual explanations in a Streamlit demonstration for academic review.

## Proposed methodology

1. **Prepare the data.** Group images by lesion ID before creating training, validation and test splits. Keep views of the same lesion together and apply augmentation only to training images.
2. **Establish a baseline.** Train MobileNetV3-Small with a documented configuration and record the split, random seed and training settings.
3. **Tune with PSO.** Search a small set of hyperparameters using validation performance. Keep the test set separate from all tuning decisions.
4. **Evaluate the models.** Compare the baseline and tuned model on the same held-out test set. Report macro F1 to give each class equal weight and per-class recall to show which lesions are missed.
5. **Inspect predictions.** Use Grad-CAM to highlight image regions that influence a class score. Review correct predictions and errors for signs of reliance on background details or image artifacts.

This is an academic prototype. Heatmaps cannot establish that a prediction is medically correct. The project is intended for research and education only.

## Repository structure

| Path | Planned contents |
| --- | --- |
| `app/` | Streamlit demonstration |
| `configs/` | Shared preprocessing, training and evaluation settings |
| `data/{raw,processed,splits}/` | Original images, prepared inputs and split assignments, kept locally |
| `docs/{presentations,research-papers}/` | Local review slides and reference papers |
| `notebooks/` | Exploratory analysis |
| `src/preprocessing/` | Image preparation and grouped splitting |
| `src/models/` | MobileNetV3-Small model definitions |
| `src/training/` | Training and validation routines |
| `src/optimization/` | PSO search and validation objective |
| `src/evaluation/` | Classification metrics and error analysis |
| `src/explainability/` | Grad-CAM generation and inspection |
| `src/utils/` | Shared utilities |
| `experiments/` | Versioned experiment plans and run descriptions |
| `checkpoints/`, `results/` | Local model snapshots and generated outputs |
| `tests/` | Tests for data handling, models and evaluation |

## Working with the repository

- Start from the latest `main` and use a separate branch for each task.
- Obtain the dataset under its own terms and keep source files in `data/raw/`. Keep identifiers, credentials and restricted documents out of Git.
- Share reproducible settings in `configs/` and experiment descriptions in `experiments/`. Save generated artifacts in the ignored output directories.
- Empty directories contain `.gitkeep` placeholders. Installation and run instructions will follow once implementation begins.
