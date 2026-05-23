# Credit Card Recommendation Analytics Dashboard

Fintech analytics project focused on user segmentation, financial behavior analysis, and credit product matching using SQL, Python, DuckDB, Jupyter, and Power BI.

## Dataset

This project is intended to use the Kaggle `ccdata` dataset:

`https://www.kaggle.com/datasets/arjunbhasin2013/ccdata`

Place the downloaded raw file(s) in `data/raw/`.

## Project Structure

```text
credit-card-recommendation-dashboard/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
├── sql/
├── dashboard/
│   └── screenshots/
├── insights.md
├── data_dictionary.md
├── README.md
└── requirements.txt
```

## Setup

```bash
source /private/tmp/credit-card-dashboard-venv/bin/activate
jupyter notebook
```

## Notes

- Python virtual environments cannot be created inside this repo path on macOS because the folder name contains `:`. The working local environment is `/private/tmp/credit-card-dashboard-venv`.
- `data/raw/` is gitignored for local dataset files.
- `data/processed/` is gitignored for derived outputs.
- `dashboard/screenshots/` is scaffolded and ready for exported Power BI images.
