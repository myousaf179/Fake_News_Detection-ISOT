# ISOT Fake News Detection — Project README

**Author:** Muhamamd Yousaf (GitHub: `myousaf179`) — *This README is written by me, Muhamamd Yousaf.*

---

## Project overview

This repository contains the Jupyter notebook and supporting files used to train and evaluate a fake-news detection model using the **ISOT Fake News Dataset**. The goal of the project is to provide a reproducible pipeline (A → Z) for preprocessing, feature extraction, training, evaluation, and basic analysis suitable for research and extension.

> Notebook: `ISOT_Research_Lab_University_of_Victoria__ISOT_Fake_News_Dataset_exist_in_paper.ipynb`

---

## What you'll find in this repo

- `ISOT_Research_Lab_University_of_Victoria__ISOT_Fake_News_Dataset_exist_in_paper.ipynb` — Main notebook with end-to-end experiments (data loading, cleaning, feature engineering, model training, evaluation, plots, and comments).
- `requirements.txt` — Python dependencies used for the experiments (example: scikit-learn, pandas, numpy, matplotlib, seaborn, transformers, torch — see below for exact pins).
- `README.md` — (this file) project overview and reproduction instructions.
- `data/` — expected folder to contain the ISOT dataset (not included in this repository unless you add it). Suggested files: `True.csv`, `Fake.csv`, or `news_articles.csv` depending on your dataset arrangement.
- `models/` — directory where trained models or checkpoints can be saved (optional).

---

## Dataset

This project uses the ISOT Fake News Dataset collected and published by the ISOT Research Lab (University of Victoria). The dataset is a compilation of real and fake news articles (titles, bodies, dates, topics). **You must download the dataset separately** and place the CSV(s) under the repository `data/` folder before running the notebook. See the original ISOT dataset page for details and download links.

**Suggested dataset location (example):** `data/news_articles.csv` or `data/True.csv` + `data/Fake.csv`.

---

## Environment & dependencies

Below is an example `requirements.txt` you can use. Pin versions as needed for reproducibility.

```
python>=3.8
pandas
numpy
scikit-learn
matplotlib
seaborn
jupyter
nltk
spacy
transformers    # only if using transformer models
torch           # only if using transformers/pytorch
joblib
```

Create and activate a virtual environment (recommended):

```bash
python -m venv venv
source venv/bin/activate   # macOS / Linux
venv\Scripts\activate     # Windows
pip install -r requirements.txt
```

---

## How to run (quick start)

1. Clone your repository to your local machine or upload files to GitHub.
2. Download the ISOT dataset and place it into `data/` (see Dataset section).
3. Open the notebook in Jupyter:

```bash
jupyter notebook ISOT_Research_Lab_University_of_Victoria__ISOT_Fake_News_Dataset_exist_in_paper.ipynb
```

4. Run the cells sequentially. The notebook contains comments and sections for preprocessing, training, and evaluation. If a cell depends on a missing file path, update the path at the top of the notebook (there's a dedicated `DATA_PATH` variable — search for it).

---

## Reproducing experiments

The notebook is organized into clear sections:

1. **Data loading & inspection** — load CSV(s), examine class balance and basic statistics.
2. **Preprocessing** — lowercasing, tokenization, stopword removal, optional stemming/lemmatization, and handling of missing values.
3. **Feature engineering** — TF-IDF, n-grams, custom lexical or readability features, and optional embeddings (BERT/transformers).
4. **Modeling** — baseline classifiers (Logistic Regression, SVM, Random Forest), and optional deep-learning models (BERT-based classifiers).
5. **Evaluation** — accuracy, precision, recall, F1-score, confusion matrix, and ROC-AUC. The notebook saves metrics and sample predictions to `results/` when cells are executed.

Notes to reproduce exact results:
- Fix random seeds in numpy, sklearn, and torch (if used).
- Use the same train/test split or save/restore the `train_test_split` indices.
- Pin dependency versions in `requirements.txt`.

---

## Typical hyperparameters (examples)

- TF-IDF: `max_features=20000`, `ngram_range=(1,2)`
- Logistic Regression: `C=1.0`, `solver='liblinear'`
- RandomForest: `n_estimators=200`, `max_depth=None`
- BERT fine-tuning: `epochs=3`, `batch_size=8-32`, `learning_rate=2e-5`

Adjust these values in the notebook where the model training cell defines them.

---

## Results & logs

The notebook includes visualizations and prints summary metrics. You can optionally save final models to `models/` and experiment outputs to `results/`. Consider adding a `metrics.json` or `report.md` for each experiment run to track provenance.

---

## Citation / Acknowledgements

If you reuse the ISOT dataset in a publication, please cite the ISOT Research Lab dataset and any original paper describing it (refer to the ISOT Research Lab website for the canonical citation). Acknowledge other libraries and researchers whose code or datasets you reuse.

---

## License

This repository uses the **MIT License** by default. Add `LICENSE` file if you want a different license.

---

## Contact

MuhmmadYousaf — GitHub: `myousaf179`

If you want me to adapt this README (add code snippets, include explicit commands to run specific cells, or pin exact dependency versions), tell me which details to include and I will update the file.

---

*Prepared automatically for upload to GitHub.*

