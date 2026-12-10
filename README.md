# Dorier_Alexandre_Capstone_PTR
Estimation of German regional price-to-rent ratios using Gradient Boosting – Replication of Vogt (2025).
# German Regional Price-to-Rent Ratios

## AI for Finance – Final Capstone Project

**Author:** Alexandre Dorier

**Institution:** IE University, Madrid, Spain

**Professor:** Josep Gisbert

**Project type:** Type B – Replication (Technical Focus)

## Project Overview

This project replicates and extends Vogt (2025) by applying Gradient Boosting regression trees to the estimation of price-to-rent (PTR) ratios across 401 German districts over the effective modelling period 2019–2025. The model is compared with Ordinary Least Squares (OLS), Random Forest, Multilayer Perceptron (MLP) and a mean baseline.

## Repository Contents

- `Dorier_Alexandre_Capstone_Code.ipynb`: Python notebook containing the methodology, implementation and saved empirical results.
- `README.md`: Project documentation and execution instructions.

## Data Sources

Seven CSV files are required. Retain the original filenames and formats. The notebook identifies files using the following filename prefixes:

| Dataset | Filename prefix | Source |
|---|---|---|
| Housing purchase prices | AHS-Index-res-PURCH-COUNTY | Ahlfeldt et al. (2023), version 2026 |
| Housing rental prices | AHS-Index-res-RENT-COUNTY | Ahlfeldt et al. (2023), version 2026 |
| Consumer Price Index | 61111-0001 | Destatis |
| Real wage index | 62361-0020 | Destatis |
| Interbank interest rates | IR3TIB01DEM156N | OECD/FRED |
| DAX Kursindex | Germany DAX Index (Kursindex) | S&P Capital IQ Pro |
| DAX Performance Index | Germany DAX Index (Performance) | S&P Capital IQ Pro |

### Data Retrieval

- Housing data: https://sites.google.com/view/ahlfeldt/toolkits-and-webtools/property-price-indices — select the 2026 county-level residential purchase and rental datasets covering 2007–2025.
- CPI: https://genesis.destatis.de/datenbank/online/statistic/61111/details — Table 61111-0001, annual German CPI, base 2020 = 100.
- Real wages: https://genesis.destatis.de/datenbank/online/statistic/62361/details — Table 62361-0020, annual real wage index, base 2025 = 100.
- Interest rates: https://data-explorer.oecd.org/ — Key short-term economic indicators, Germany, short-term interest rates (IR3TIB), monthly, percent per annum, January 2006–December 2025. The original OECD export was reformatted for compatibility with the notebook.
- DAX indices: https://www.capitaliq.spglobal.com/ — export monthly historical closing levels for both indices, including December 2006 through December 2025. The CSV parser expects Date and Close columns, dates formatted MM.YYYY and European-formatted closing values.

The original Capital IQ datasets are not included because redistribution permissions have not been confirmed. Authorized users should obtain the datasets through their institutional subscription. All data remain subject to their respective licensing conditions.
Due to potential licensing restrictions, the individual values and descriptive statistics of the dividend yield proxy derived from the S&P Capital IQ datasets are not displayed in the notebook's data inspection tables. However, the dividend yield proxy remains fully included in the feature engineering, model estimation and empirical analysis. This precaution only affects the display of the data and does not alter the methodology or the empirical results reported in the accompanying manuscript. All seven original datasets are required to reproduce the complete analysis.

## How to Run the Notebook

1. Download the .ipynb notebook from this repository.
2. Open https://colab.research.google.com/ and upload the notebook.
3. Obtain all seven original CSV datasets and upload them to the Colab Files panel.
4. Install SHAP if necessary by uncommenting the installation command in the first code cell.
5. Select the desired execution mode.
6. Click Runtime > Run all.

The notebook automatically identifies the datasets and generates the empirical results, tables and figures. Output files are saved in the `ptr_results` directory.

## Execution Modes

- **Quick mode (`FULL_SEARCH = False`):** Default mode. Reuses previously computed hyperparameter selection and historical cross-validation results, refits the final models and recomputes downstream empirical results.
- **Full mode (`FULL_SEARCH = True`):** Repeats hyperparameter optimization and nested cross-validation. This mode is more computationally demanding.

A fixed random seed of 42 is used for reproducibility. Exact numerical reproduction requires the original data versions and compatible software dependencies.
Both quick mode and full-search mode have been successfully executed and reproduce the empirical results reported in the accompanying manuscript at the reported numerical precision.

## Main Results

| Metric | Gradient Boosting |
|---|---:|
| In-sample R² | 69.23% |
| Cross-validation R² | 51.74% |
| Nested cross-validation R² | 51.00% |
| Held-out test R² | 56.87% |
| RMSE | 4.4028 |
| MAE | 3.4497 |

The selected Gradient Boosting configuration consists of 1,000 trees, a maximum depth of 3 and a learning rate of 0.01.

The previously inspected holdout results are exploratory. The model estimates contemporaneous PTR ratios rather than forecasting future values.

## Dependencies

- Python
- NumPy
- pandas
- Matplotlib
- Scikit-learn
- SHAP

## Original Research Paper

Vogt, J. (2025). Understanding price-to-rent ratios through simulation-based distributions and explainable machine learning. *Real Estate Management and Valuation, 33*(3), 36–48. https://doi.org/10.2478/remav-2025-0024

## Acknowledgment of AI

ChatGPT (OpenAI) was used to assist with methodological development, data source identification, Python code generation and debugging, interpretation of empirical results and linguistic revision.

I take full responsibility for the methodology, implementation, results and conclusions of this project.
