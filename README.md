# EcoSort — image-based waste classification

EcoSort is a portfolio/bootcamp project for classifying waste images into six categories and presenting the prediction in a Streamlit application. The repository contains training and evaluation notebooks/scripts, a saved model experiment, a Streamlit UI, and Docker configuration.

> **Demo:** No hosted public demo is currently available. Run the application locally using the steps below. Predictions are model outputs for an educational project and should not be treated as authoritative recycling guidance.

## Problem and approach

The project explores how image classification can assist waste sorting. The pipeline uses image preprocessing and a CNN feature extractor, then compares/combines conventional ML classifiers. The app displays predictions and confidence and includes a feedback workflow.

## Architecture

```text
Labeled image folders
        │
        ▼
Preprocessing / train-validation-test split
        │
        ▼
CNN feature extraction (PyTorch / ResNet family)
        │
        ▼
Classifiers and ensemble experiments (scikit-learn and related libraries)
        │
        ├── Training outputs under models/trained/
        └── Streamlit app: image upload → prediction → feedback
```

The repository includes a saved experiment under `models/trained/`. Training from scratch is optional and may require downloading/preparing the dataset; the app's model-loading behavior depends on the paths configured in the source.

## Tech stack

| Area | Technologies |
|---|---|
| ML / data | Python, PyTorch, torchvision, scikit-learn, pandas, NumPy |
| Experimentation | Jupyter, Optuna, matplotlib |
| UI | Streamlit |
| Packaging | Docker |

## Requirements

- Python 3.10+
- Git and pip
- Disk space for Python/ML dependencies and image data
- Optional NVIDIA GPU/CUDA for faster training; CPU inference/training may be slower

## Installation

```bash
git clone https://github.com/Lazaroth93/eco.short.git
cd eco.short
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install the pinned dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

## Run the application

```bash
streamlit run app/app_streamlit.py
```

Open the URL printed by Streamlit (normally `http://localhost:8501`). Upload a JPG or PNG image and submit it for classification.

## Train models (optional)

The repository includes the six class folders in `data/raw/garbage_classification/`. Training can consume substantial time, memory, and disk space. Start with:

```bash
python scripts/train_models.py --help
```

Then select training options appropriate for your machine. Generated artifacts should remain local unless they are intentionally versioned; do not overwrite or publish model results without recording the dataset and experiment configuration.

## Tests and verification

There is no automated test suite in the current repository (`tests/` contains no tests). Basic syntax check:

```bash
python -m compileall -q app scripts src
```

This does not validate model loading or prediction quality. For a manual smoke test, start Streamlit, upload a sample image, confirm a prediction is returned, and verify that feedback behaves as expected.

## Configuration and data safety

The local app does not require API credentials for inference. If you add external integrations, keep secrets in an ignored local `.env` file or a secret manager. Review feedback images and records before publishing: they may contain user-provided data.

## Results and limitations

Use the experiment artifacts and technical report in this repository as the source of truth for metrics. Include dataset split, class balance, evaluation protocol, and baseline when quoting a score. A training accuracy or a single experiment is not a guarantee of performance on new real-world images.

## Background

Developed collaboratively as part of the Factoría F5 AI/ML program. See the repository history and project materials for team attribution.
