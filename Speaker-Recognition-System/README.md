# Speaker Recognition System

A machine-learning speaker-recognition project with a Streamlit dashboard. It extracts audio features and compares three algorithms: K-Nearest Neighbors (KNN), Support Vector Machine (SVM), and K-Means.

## Model results

The supplied `model_comparison.csv` reports the following test-set accuracy:

| Model | Accuracy |
|---|---:|
| KNN | 97.02% |
| SVM | **98.14%** |
| K-Means | 76.35% |

These are the results recorded in the provided project output; they are not a guarantee of performance on new recordings.

## Project files

- `app.py` — Streamlit dashboard.
- `preprocessing.py` — audio cleaning, silence trimming, normalization, and processing.
- `feature_extraction.py` — extracts audio features and creates `features.csv`.
- `model_preparation.py` — splits data, imputes missing values, scales features, and saves prepared data.
- `train_models.py` — trains KNN, SVM, and K-Means and saves model artifacts.
- `predict_speaker.py` — command-line prediction workflow.
- `*.pkl` — trained models and preprocessing/training artifacts used by the app.
- `test_metadata.csv`, `features.csv`, `model_comparison.csv` — metadata, extracted features, and recorded model comparison.

## Setup

Use Python 3.10 or 3.11 in a virtual environment. From the project folder:

```bash
python -m venv .venv
```

Activate it:

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run the dashboard

```bash
streamlit run app.py
```

Streamlit will print a local address, usually `http://localhost:8501`.

## Important dataset note

The original audio dataset folder, `50_speakers_audio_data/`, was not among the files supplied for this repository and is intentionally excluded from Git. The dashboard's **test-dataset selection and prediction workflow** expects that folder and the original audio files to exist locally, arranged in speaker subfolders. Without it, that workflow cannot find the selected test recordings. Add the dataset locally only if you have the right to use and redistribute it; do not commit copyrighted or private recordings.

The dashboard also includes an external-audio upload section, but its current flow first requires training the selected algorithms in the running session. Confirm the complete workflow with your own permitted audio data before deploying the app publicly.

## Reproducibility

The supplied serialized model and preprocessing files are included so the project can load its existing artifacts. If you retrain the models, run the scripts in this order:

1. `preprocessing.py`
2. `feature_extraction.py`
3. `model_preparation.py`
4. `train_models.py`

The preprocessing and feature-extraction scripts expect the original dataset folder described above.

## Notes

- Keep credentials and private configuration out of the repository.
- Only publish audio data you own or are licensed to redistribute.
- Pickle/joblib files should only be loaded from sources you trust.
