# Analysis and Classification of Software Vulnerabilities

**Authors:** Joosep-Gre Kallaste, Jan Marken Juhalu, and Indrek Nemvalts

## Motivation and goal

The project studies whether technical properties of software vulnerabilities can
distinguish CVEs listed in CISA's Known Exploited Vulnerabilities (KEV) Catalog
from CVEs not listed there. This is a retrospective classification task, not a
prediction of future cyberattacks. Absence from the KEV snapshot does not prove
that a vulnerability has never been exploited.

The NVD data covers CVEs published in 2022-2024. The NVD and KEV data are joined
by CVE identifier. Sources: [NVD data feeds](https://nvd.nist.gov/vuln/data-feeds)
and the [CISA KEV Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog).

## Run the notebooks

Install the requirements in the Python environment used by Jupyter:

```powershell
python -m pip install -r requirements.txt
```

In VS Code, open the notebooks in `src/` and run their cells from top to bottom:

1. `01_data_preparation.ipynb` validates and joins the HW10 NVD CSV files with
   the HW7 KEV catalog. It writes the prepared dataset to
   `data/processed/nvd_kev_2022_2024.csv`.
2. `02_model_comparison.ipynb` trains on 2022-2023 and evaluates on 2024. It
   compares majority-class and CVSS >= 9 baselines with logistic regression, a
   decision tree, and a random forest.

## Preparing the NVD CSV inputs

The project notebooks expect `HW10/nvd_2022.csv`, `HW10/nvd_2023.csv`, and
`HW10/nvd_2024.csv`. These generated CSVs are excluded from Git by
`.gitignore`, so they are not available in a fresh clone. To recreate them:

1. Download the NVD JSON feeds for 2022, 2023, and 2024 from the
   [NVD data feeds](https://nvd.nist.gov/vuln/data-feeds) page and extract the
   JSON files into `HW7/` as `nvdcve-2.0-2022.json`,
   `nvdcve-2.0-2023.json`, and `nvdcve-2.0-2024.json`.
2. Open `HW10/IDS2026_HW10.ipynb` and run its JSON-to-CSV preparation cell with
   the notebook working directory set to `HW10/`. It writes the three CSV files
   into that directory.
3. Run `src/01_data_preparation.ipynb`, then
   `src/02_model_comparison.ipynb`.

Model selection uses 5-fold stratified cross-validation on the training data
and average precision (PR-AUC). The classification threshold is based on
out-of-fold training scores to approximate a 10% review capacity. Metrics,
feature importance, and plots are displayed in the notebook outputs; no
separate `results/` folder is needed.

The models use CVSS score, attack vector, attack complexity, and user
interaction. KEV fields, CVE identifiers, publication dates, severity labels,
and descriptions are not model inputs. Record the KEV catalog snapshot date
when reporting results.

## Repository contents

- `HW7/` and `HW10/` - course notebooks, source data, and prepared NVD CSVs.
- `src/` - project notebooks for data preparation and model comparison.
- `data/processed/` - generated analysis dataset.
- `poster/` and `forms/` - final project submissions.
