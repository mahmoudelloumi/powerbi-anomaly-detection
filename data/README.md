# Data

This directory contains the datasets used throughout the project.

It is intended to organize:
- Raw commercial transaction datasets.
- Cleaned and preprocessed datasets.
- Intermediate datasets used by the detection pipeline.

Data preparation and cleaning procedures are documented in
the notebooks and project documentation.

Note: Do not commit sensitive data or large datasets without
checking repository policies.
## Contents

- `raw/AdventureWorks Sales.xlsx`: source dataset (Microsoft powerbi-desktop-samples, MIT license).
- `raw/*.csv`: one CSV per sheet, created by notebook 01 (not committed).
- `processed/sales_prepared.csv`: joined and enriched sales lines, created by notebook 01 (not committed).
