# Mental Illness Burden Dataset

This repository contains a dataset on the estimated burden of major mental illnesses across countries and years.

## Overview

The dataset is stored as a CSV file:

- `burden-disease-from-each-mental-illness.csv`

It includes age-standardized Disability-Adjusted Life Year (DALY) estimates per 100,000 people for several mental health conditions, grouped by:

- `Entity`
- `Code`
- `Year`
- DALYs from depressive disorders
- DALYs from schizophrenia
- DALYs from bipolar disorder
- DALYs from eating disorders
- DALYs from anxiety disorders

## Purpose

This dataset is useful for:

- tracking the burden of mental illness over time
- comparing countries or regions
- exploring public health patterns in mental disorders
- building dashboards, charts, and analysis reports

## Data format

The CSV file uses a standard tabular format with one row per country-year observation. Example:

```csv
Entity,Code,Year,DALYs from depressive disorders per 100,000 people in, both sexes aged age-standardized,...
Afghanistan,AFG,1990,895.22565,138.24825,147.64412,26.471115,440.33
```

## Example: Loading the data in Python

```python
import pandas as pd

path = "burden-disease-from-each-mental-illness.csv"
df = pd.read_csv(path)

print(df.head())
print(df.columns.tolist())
```

## Suggested analysis ideas

- compare trends by country across years
- calculate average burden by disorder
- visualize changes over time
- identify countries with the highest burden for each condition

## Notes

- The dataset is intended for research, education, and exploratory analysis.
- Values are reported as DALYs per 100,000 people and are age-standardized.
- Missing or incomplete values may appear depending on the source data coverage.

## Repository contents

This project is currently a data-focused repository, with the main resource being the CSV file above.
