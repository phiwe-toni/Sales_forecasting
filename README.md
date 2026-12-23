# Restaurant Sales Analysis

An exploratory notebook and Python script for joining restaurant sales,
product, and store data, then visualizing sales patterns and training
forecasting models.

## Data

The analysis expects three CSV files in the working directory:

- `sales.csv` — `date`, `item_id`, `item_count`, and `price`
- `items.csv` — `id`, `store_id`, `name`, `kcal`, and `cost`
- `restaurants.csv` — `id` and `name`

The CSV files are not included. Use data you are authorized to use and
confirm that the column names match the joins in the notebook before running.
No real restaurant data is represented by the repository.

## Run

Python 3.10 to 3.12 is recommended for the TensorFlow workflow.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python sales_forecasting_project.py
```

The notebook version is `Sales_forecasting_project.ipynb`. It can be opened
in Jupyter or Google Colab.

## Limitations

This is a portfolio analysis, not a deployed forecasting service. Validate
date handling, time-based train/test splits, and model performance against a
baseline before using predictions operationally.
