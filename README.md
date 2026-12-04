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
   the HW7 KEV catalog by CVE ID, filters on actual publication dates, and
   summarizes class balance, missing-CVSS exclusions, and KEV rates by year.
   It writes the prepared dataset to `data/processed/nvd_kev_2022_2024.csv`.
2. `02_model_comparison.ipynb` explores CVSS distributions and technical
   feature associations, then trains on 2022-2023 and evaluates on 2024. It
   compares majority-class and CVSS baselines with tuned logistic regression,
   decision tree, and random forest models.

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

Model selection and hyperparameter tuning use 5-fold stratified
cross-validation on the training data and average precision (PR-AUC). The
classification threshold is based on out-of-fold training scores to
approximate a 10% review capacity. The notebooks report class-aware metrics,
Wilson intervals for observed rates, effect sizes, precision-recall and ROC
curves, review-capacity comparisons, and permutation importance. Results and
figures are displayed in the notebooks; no separate `results/` folder is
needed.

The models use CVSS score, attack vector, attack complexity, and user
interaction. KEV fields, CVE identifiers, publication dates, severity labels,
and descriptions are not model inputs. Record the KEV catalog download date in
`KEV_SNAPSHOT_DATE` in the first notebook when reporting results. The supplied
KEV CSV does not contain its download date; `dateAdded` is not a substitute.

The KEV label is retrospective membership in the supplied catalog snapshot.
Absence from that snapshot does not prove a CVE was never exploited, and older
CVEs had more time to be added than newer ones. The 2024 holdout therefore
evaluates later-year retrospective classification, not prediction of future
attacks. CVEs without CVSS are excluded and their KEV rate is compared with the
retained data to make the selection visible.

## Repository contents

- `HW7/` and `HW10/` - course notebooks, source data, and prepared NVD CSVs.
- `src/` - project notebooks for data preparation and model comparison.
- `data/processed/` - generated analysis dataset.
- `poster/` and `forms/` - final project submissions.
