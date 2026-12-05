# Analysis and Classification of Software Vulnerabilities

**Authors:** Joosep-Gre Kallaste, Jan Marken Juhalu, and Indrek Nemvalts

## Project Overview

This project investigates whether technical characteristics of software vulnerabilities can help distinguish vulnerabilities included in CISA's Known Exploited Vulnerabilities (KEV) catalog from those not listed.

We use data from the National Vulnerability Database (NVD) covering vulnerabilities published between 2022 and 2024, together with a fixed CISA KEV catalog snapshot from November 8, 2026.

The analysis is retrospective: we classify KEV membership rather than predict future exploitation. A vulnerability not included in the catalog is not necessarily unexploited.

**Data sources:**
- [National Vulnerability Database (NVD)](https://nvd.nist.gov/vuln/data-feeds)
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

## Background and Terminology

Software vulnerabilities are weaknesses in software that attackers may exploit to gain unauthorized access, steal information, or disrupt systems. Because thousands of vulnerabilities are reported each year, organizations cannot always investigate and fix every issue immediately. **Vulnerability prioritization** helps security teams decide which vulnerabilities should receive attention first.

Our project uses several key cybersecurity concepts:

- **CVE (Common Vulnerabilities and Exposures):** A unique identifier assigned to a publicly known software vulnerability.
- **NVD (National Vulnerability Database):** A database containing information about vulnerabilities, including their technical characteristics and severity scores.
- **CVSS (Common Vulnerability Scoring System):** A standardized system that measures vulnerability severity on a scale from 0 to 10. Higher scores generally indicate more severe vulnerabilities.
- **CISA KEV (Known Exploited Vulnerabilities):** A catalog maintained by the U.S. Cybersecurity and Infrastructure Security Agency containing vulnerabilities with evidence of exploitation in the real world.

### Why Vulnerability Prioritization Matters

A high CVSS score indicates technical severity, but it does not necessarily mean that a vulnerability has been exploited. Conversely, vulnerabilities with lower severity scores may still be exploited in real-world attacks.

Since security teams have limited time and resources, prioritizing vulnerabilities based on severity alone may not always be the most effective approach.

## Repository Structure

```text
project/
├── data/
│   ├── raw/
│   │   ├── nvdcve-2.0-2022.zip
│   │   ├── nvdcve-2.0-2023.zip
│   │   ├── nvdcve-2.0-2024.zip
│   │   └── known_exploited_vulnerabilities.csv
│   └── processed/
│       └── nvd_kev_2022_2024.csv
├── src/
│   ├── 01_data_preparation.ipynb
│   └── 02_model_comparison.ipynb
├── poster/
├── forms/
├── requirements.txt
└── README.md
```

The `data/raw/` folder contains the original datasets, while `data/processed/` contains the cleaned dataset generated during preparation.

## Running the Project

Install the required Python packages:

```bash
python -m pip install -r requirements.txt
```

Open the notebooks in Jupyter or VS Code and run them in the following order:

**1. `src/01_data_preparation.ipynb`**

- Reads NVD JSON data directly from the ZIP archives in `data/raw/`.
- Combines the NVD records and matches them with the CISA KEV catalog using CVE identifiers.
- Filters vulnerabilities by publication date (2022–2024).
- Checks data quality and removes records without CVSS v3.1 information.
- Saves the cleaned dataset to `data/processed/nvd_kev_2022_2024.csv`.

**2. `src/02_model_comparison.ipynb`**

- Explores the relationship between technical vulnerability characteristics and KEV membership.
- Trains Logistic Regression, Decision Tree, and Random Forest classifiers.
- Compares the models against majority-class and CVSS-based baselines.
- Evaluates model performance and feature importance.
- Examines how effectively different methods prioritize KEV-listed vulnerabilities.

The notebooks can locate the project data directories when run from the project root or its subdirectories.

## Methodology

The prepared dataset contains **84,791 vulnerabilities**, of which **446 (0.53%)** are included in the KEV catalog.

We use four technical characteristics as model inputs: CVSS score, attack vector, attack complexity, and user interaction. KEV membership is the binary target variable.

The models are trained on vulnerabilities published in 2022–2023. Vulnerabilities published in 2024 are reserved for testing.

Model selection and hyperparameter tuning use five-fold stratified cross-validation, with average precision as the main selection metric. Balanced class weights are applied to account for the strong class imbalance.

For each model, a classification threshold is selected using out-of-fold training predictions, targeting approximately 10% of vulnerabilities for review.

We evaluate the models using accuracy, precision, recall, F1-score, ROC AUC, and average precision. We also examine permutation feature importance and compare vulnerability prioritization at different review capacities.

## Main Findings

Random Forest achieved the highest average precision during cross-validation and was selected as the final model. However, Logistic Regression performed better on several evaluation metrics in the 2024 test set.

The Random Forest correctly identified 43 of the 161 KEV-listed vulnerabilities in the test set, achieving 26.7% recall and approximately 1.2% precision. The simple CVSS-based baseline also performed competitively.

CVSS score was the most influential feature, while attack vector, attack complexity, and user interaction contributed relatively little additional predictive information.

Overall, the machine-learning models did not consistently outperform simpler CVSS-based prioritization. Their usefulness also depended on how many vulnerabilities could be reviewed.

## Limitations

The main limitation is the strong class imbalance: KEV-listed vulnerabilities represent only a small fraction of the dataset.

Additionally, our models use only four technical characteristics. Other information, such as vulnerability descriptions, CWE categories, and exploit-related indicators, could potentially improve classification.

The study uses a fixed retrospective dataset. KEV membership does not establish that unlisted vulnerabilities have never been exploited. Furthermore, some NVD information, including CVSS scores and technical characteristics, may have been added or updated after a vulnerability was first disclosed. Although the models are evaluated on a later publication year, this does not guarantee that all input features were available at the time of disclosure. Therefore, our results describe retrospective KEV classification rather than real-time prediction of future exploitation.

## Project Outputs

The data-preparation notebook generates the processed dataset, while the model-comparison notebook contains the analyses, tables, figures, and evaluation results. The `poster/` and `forms/` directories contain the final project materials.