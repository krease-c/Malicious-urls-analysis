
# Malicious URL Data Analysis

Data cleaning, preprocessing and exploratory data analysis (EDA) on the Malicious URLs dataset, using Python and pandas.

The dataset contains about 651,000 URLs labeled as **benign**, **defacement**, **phishing** or **malware**. This project audits and cleans the raw data, extracts features from the URL text, explores how the four classes differ, and packages a verified, model-ready dataset.

> **No machine learning model is trained in this project.** The goal is to understand and prepare the data properly first.

## Dataset

- **Source:** [Malicious URLs dataset on Kaggle](https://www.kaggle.com/datasets/sid321axn/malicious-urls-dataset)
- **File:** `malicious_phish.csv`
- **Columns:** `url` (the URL text), `type` (benign, defacement, phishing or malware)
- **Raw size:** 651,191 rows, 2 columns

The dataset is not included in this repository. Download it from Kaggle and place it in your Google Drive (or next to the notebook if running locally).

## Notebook Workflow

| Phase | What happens |
|---|---|
| 1 | Data loading and initial audit |
| 2 | Standardization and duplicate handling |
| 3 | URL parsing, category standardization and format validation |
| 4 | Missing data and outlier inspection |
| 5 | Feature engineering, data types and a reusable cleaning pipeline |
| 6 | Exploratory data analysis: how do the four classes differ? |
| 7 | Verification, model-ready split and export |

## Key Design Decisions

- **The original data is never modified.** All cleaning happens on a copy (`df`), while `raw_df` stays untouched.
- **Questionable records are flagged, not silently deleted.** This applies to URLs with conflicting labels, structurally invalid URLs and URL-length outliers.
- **Exact duplicates are removed.** Rows with the same URL and the same label are dropped.
- **Every cleaning step is a reusable function**, chained together with `.pipe()` into one pipeline that starts from the raw data.
- **A cleaning log** records each operation performed.
- **Group-based train/test split.** The same URL never appears in both sets, which prevents leakage.
- **Scheme features are excluded by default** (`has_scheme`, `is_https`) because the presence of `http://` or `https://` is very uneven across classes, partly due to how the data was collected. Set `USE_SCHEME_FEATURES = True` to include them.

## Features Engineered

26 numeric features extracted from each URL, plus a file-extension column and length bands:

- **Size:** URL, host, path and query length
- **Character counts:** dots, digits, letters, special characters, slashes, hyphens, underscores, `@`, `?`, `=`, `&`, `%`
- **Structure:** digit ratio, subdomain count, path depth
- **Risk indicators:** IP-address host, suspicious keywords, URL shortener
- **Scheme and parts:** has scheme, is HTTPS, has query, has fragment

## Requirements

- Python 3
- pandas, NumPy, Matplotlib, Seaborn
- scikit-learn (used only for the train/test split)

## How to Run

### Google Colab (recommended)

1. Upload `malicious_phish.csv` to your Google Drive.
2. Open `malicious_url_cleaning_eda.ipynb` in Google Colab.
3. In section 1.1, set `DATA_PATH` to the location of the file in your Drive, for example:
   ```python
   DATA_PATH = Path("/content/drive/MyDrive/malicious_phish.csv")
   ```
4. Run all cells (**Runtime > Run all**) and allow Drive access when prompted.

### Locally

1. Install the requirements:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
2. Remove the `google.colab` import and the `drive.mount(...)` line in section 1.1, and set `DATA_PATH = Path("malicious_phish.csv")` (or the full path on your computer).
3. Run the notebook with Jupyter.

## Outputs

The notebook saves three files to an `outputs/` folder:

| File | Description |
|---|---|
| `malicious_urls_cleaned.csv` | Cleaned dataset with parsed URL fields, flags and features |
| `malicious_urls_train.csv` | Model-ready training set (80%) |
| `malicious_urls_test.csv` | Model-ready test set (20%) |

## Limitations

- Only the URL text is available: no page content, hosting information or domain age.
- Labels come from the original dataset and are not independently verified.
- Subdomain counting is a simple estimate and does not handle suffixes like `.co.uk`.
- The suspicious keyword list is hand-picked.
- The dataset is imbalanced, so any future model should be judged with per-class precision, recall and F1, not accuracy alone.

