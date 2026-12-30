# Aviation Occurrence Dashboard (CENIPA)

Streamlit dashboard exploring Brazil's aviation occurrence open data published by CENIPA,
the Brazilian air accident investigation authority.

## What it shows

- Occurrences by year, type and severity
- Aircraft involved, by model, manufacturer and operator
- Contributing factors most frequently cited in investigations
- Safety recommendations issued

## Data

Five CENIPA CSV exports: occurrences, aircraft, occurrence types, contributing factors and
safety recommendations. The files live in `data/` and are loaded with pandas. CENIPA writes
missing values as `***`, `NULL`, `NA` and similar markers, so the loader normalises them
before any aggregation.

## Stack

Python, pandas, Streamlit, Plotly and Altair.

## Running locally

```
pip install -r requirements.txt
streamlit run app.py
```

The dashboard reads only the CSVs in `data/`, so it runs without any credentials or external
service.
