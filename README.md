# Commercial Transaction Anomaly Detection

An end-to-end project for detecting and explaining unusual commercial transactions using Python, statistical methods, Machine Learning, and Power BI.

## Project Objectives

- Identify data-quality errors in commercial transactions.
- Detect statistically unusual transactions.
- Apply Isolation Forest for anomaly detection.
- Assign anomaly scores and explain detected cases.
- Visualize results through an interactive Power BI dashboard.

## Project Structure

```text
powerbi-anomaly-detection/
├── data/
│   ├── raw/AdventureWorks Sales.xlsx      # source dataset (PL-300 course, MIT license)
│   └── processed/                         # sales_prepared.csv (created by notebook 01)
├── docs/
│   ├── Projet11_Cadrage_metier_et_choix_des_donnees.pdf
│   ├── Projet11_Plan_de_Projet.pdf
│   ├── Projet11_Rapport_Detection_Anomalies.pdf
│   └── architecture / schema diagrams (.png, .svg)
├── notebooks/
│   ├── 01_preparation_analyse_exploratoire.ipynb
│   └── 02_modele_detection_anomalies.ipynb
├── outputs/                               # results for Power BI (created by notebook 02)
│   ├── FactSalesScored.csv                # every sales line with status, score and explanation
│   ├── AnomalyReasons.csv                 # one row per triggered rule
│   ├── RulesCatalog.csv                   # the 16 detection rules
│   ├── DailyAnomalies.csv                 # daily revenue, expected band, atypical days
│   ├── CategoryBreaks.csv                 # categories that suddenly stop selling
│   └── ComparaisonModeles.csv             # Isolation Forest vs LOF vs One-Class SVM vs z-score
├── powerbi/
├── src/
├── tests/
├── requirements.txt
├── .gitignore
└── README.md
```

## Current Progress

- [x] Business framing and dataset selection
- [x] Data preparation and exploratory analysis
- [x] Anomaly detection model
- [ ] Python pipeline organization and automated tests
- [ ] Power BI dashboard
- [ ] Integration and final validation

## Technologies

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Jupyter Notebook
- Power BI

## Getting Started

Clone the repository:

```bash
git clone https://github.com/mahmoudelloumi/powerbi-anomaly-detection.git
cd powerbi-anomaly-detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebooks in order (from the repository root or from `notebooks/`):

1. `notebooks/01_preparation_analyse_exploratoire.ipynb` converts the Excel file to CSV, joins the tables, profiles the data and writes `data/processed/sales_prepared.csv`.
2. `notebooks/02_modele_detection_anomalies.ipynb` applies the quality rules, robust z-scores and Isolation Forest, tests the method on injected errors, compares models and writes the CSV files in `outputs/`.

Both notebooks run in under a minute and give the same results on every run (fixed seed 42).

## Key Results

| Status | Lines | Revenue |
|---|---|---|
| Data-quality error | 3,282 | $5.4M |
| Statistical anomaly | 142 | $1.4M |
| To watch | 1,278 | $4.0M |
| Awaiting shipment | 2,053 | $1.2M |
| Normal | 114,498 | $97.7M |

- Injected-error test: 193 / 200 errors found (96%); 100% of logical errors and large errors.
- Model comparison: Isolation Forest kept (best balance between recall and number of alerts).

## Team

- Ahmed Mezghani — Product Owner / Technical Mentor
- Amin Frikha — Contributor
- Mahmoud Elloumi — Contributor
- Donia Bahloul — Contributor