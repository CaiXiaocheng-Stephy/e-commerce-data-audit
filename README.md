# E-Commerce Sales Analytics — Coursework & Data Audit

Analysis of a public e-commerce transaction dataset, originally produced for **CISC7204** (Data Science coursework) and later extended into an independent data-usability audit.

> **Note on provenance.** This repository contains two things: the original coursework deliverables (assignments 01–02, completed with a second group member) and, in a separate branch of work, an independent audit of the same dataset. The coursework and the audit reach different conclusions — see [Why an audit](#why-an-audit) below.
>
> **Relationship to other repositories.** The assignments also appear in [`data-science-portfolio`](https://github.com/CaiXiaocheng-Stephy/data-science-portfolio), which collects all CISC7204 coursework in one place. This repository is the focused version: the same two assignments, restructured so the delivery record and the data audit sit side by side, with the audit reasoning written out in full. If you are reading one, read this one.

---

## Dataset

**E-Commerce Sales and Customer Analytics** — published by Shair Khan on Kaggle, released under CC0 (public domain).

- Dataset page: <https://www.kaggle.com/datasets/datascikhan/e-commerce-sales-and-customer-analytics>
- Coverage: 1 January 2021 – 31 December 2025, global
- Licence: CC0 1.0 (Public Domain)

### Files

| File | Rows | Role |
|---|---:|---|
| `ecommerce_sales_customer_analytics_150k.csv` | 138,116 | Primary order-level table |
| `customer_master.csv` | 25,000 | Customer key and profile |
| `order_items.csv` | 397,569 | Order-item level breakdown |
| `product_catalog.csv` | 1,175 | Product key and attributes |
| `dataset_statistics.csv` | 1 | Published summary |

**The CSVs are not committed to this repository** (≈ 88 MB total). Download them from the Kaggle page above and place all five files in `data/`. Exact checksums are recorded in [`data_manifest.csv`](Assignment02/CISC7204-Assgn02-MC651373-PreliminaryProjectProposal/data_manifest.csv); the assignment notebook verifies them before loading and stops if they do not match.

### Quick download

```bash
# Requires a Kaggle API token at ~/.kaggle/kaggle.json
kaggle datasets download -d datascikhan/e-commerce-sales-and-customer-analytics -p data/ --unzip
```

---

## Repository contents

```
Assignment01/     EDA, reconciliation and descriptive analysis
Assignment02/     RFM segmentation and repeat-purchase prediction
audit/            Independent data-usability audit of the same dataset
data/             Downloaded CSVs (git-ignored)
```

Each assignment folder contains an executed notebook and the written proposal; `Assignment02/` additionally ships a `requirements.txt`. The `audit/` notebook depends only on `pandas`, `numpy`, `matplotlib` and `seaborn` (listed in `audit/requirements.txt`), ships with its outputs stored, and resolves the data directory itself (from `/kaggle/input`, `../data/` or `./data/`).

### Assignment 01 — Descriptive analysis

**Question.** How are customer characteristics and purchasing behaviour associated with sales performance?

The notebook is deliberately associational. It establishes data scope first: five KPIs are defined (all orders / completed / realised / returned), monetary analysis is restricted to the USD cohort because the source provides no exchange-rate table, and product-level financial conclusions are excluded because order-level and item-level totals do not reconcile.

### Assignment 02 — Segmentation and prediction

**Question.** What behavioural segments exist among USD customers with completed and paid histories, and how accurately do pre-cutoff features predict repeat purchase over the following six months?

RFM segmentation with K-Means, then a temporally-split repeat-purchase classifier (logistic regression vs random forest). **Test ROC-AUC ≈ 0.51.** The notebook reports this openly as weak discrimination and describes the model as an exploratory ranking exercise, not a deployable retention system.

---

## Why an audit

Across twelve categorical dimensions and four business metrics, **no dimension clears Cohen's medium threshold (0.5) on order value (max 0.17, `state`) or discount rate (max 0.33, `customer_segment`)**. Only `state` (0.687) and `country` (0.635) cross 0.5 at all, both on profit margin (`currency` mirrors `country` because the two are collinear); the notebook traces that margin effect to tax-inclusive arithmetic and product mix rather than geography. On rating, the largest effect is `customer_segment` at 0.416 — below the threshold.

That result is not a modelling failure; it is the correct answer for this dataset. Six checks establish why:

| Check | Finding |
|---|---|
| Annual order volume | Coefficient of variation below 0.005 across five years |
| Seasonal curve | Identical across years to within 0.63% of a year's orders |
| Weekday distribution | Range of 0.34% — effectively uniform |
| Purchase gaps | Skewness 1.60, against 2.5–4.0 for real transactional data |
| Field construction | `delivery_status` is a hard threshold on lateness; review text draws from 25 fixed strings; rating missingness is determined 1:1 by order status |
| Geography | Currency is perfectly collinear with country (7 to 7); `state → region` is a hard-coded lookup with zero exceptions |

The dataset is a cross-sectional simulation. Its discount, margin and delivery logic is coherent and analysable. Its customer history has no retail process signature — order counts form a symmetric hump and purchase gaps are bounded and near-uniform — so longitudinal questions such as repeat purchase, churn and CLV cannot be validated on it.

**This is a finding about the data, not an excuse for a weak model.** The 0.51 is the ceiling the generator imposes. Two properties show it directly.

**The base rate is healthy, not degenerate.** Six-month repeat rates are 29.3%, 37.1% and 29.4% across the three cohorts — an ordinary classification setting, so nothing about class balance limits discrimination.

**Conditional repeat rates are flat across every available pre-cutoff feature.** Using the 2024 H2 cohort (n = 14,047, base rate 37.1%), all 18 pre-cutoff features of the coursework model carry univariate ROC-AUCs between 0.498 and 0.508, and stratified repeat rates stay within 35.9–38.9%:

| Stratification | Repeat rate across the range | Univariate ROC-AUC |
|---|---|---|
| Prior order count, 1 → 5+ | 36.4% → 37.4% | 0.506 |
| Recency, quartile 1 → 4 | 36.3% → 37.8% | 0.508 |
| Monetary, quartile 1 → 4 | 36.1% → 36.0% | 0.499 |

No gradient in any direction. There is no signal for a model to find, which is why tuning cannot move the result: the conditional distribution of the outcome given the features is constant.

Section 4 of the audit notebook (`audit/ecommerce-data-audit.ipynb`) builds these cohorts, plots the flat repeat rates, prints the univariate AUCs for the three core features and scores all 18 pre-cutoff features of the prior model; the notebook is also published on Kaggle (link below).

---

## Reproduction

```bash
git clone <this-repo>
cd "E-Commerce Sales Analytics"
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r Assignment02/CISC7204-Assgn02-MC651373-PreliminaryProjectProposal/requirements.txt
```

Tested on Python 3.14 with numpy 2.4, pandas 3.0, matplotlib 3.11, seaborn 0.13, scikit-learn 1.9.

Place the five CSVs in `data/` (or beside the notebook you intend to run), then execute top to bottom. Assignment 01 searches for a `Dataset1` folder or its immediate parent; Assignment 02 and the audit notebook search for the CSVs beside the notebook or in `../data/`.

Non-interactive verification used in Assignment 02:

```bash
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 \
  "Assignment02/CISC7204-Assgn02-MC651373-PreliminaryProjectProposal/CISC7204-Assgn02-MC651373-CustomerAnalytics.ipynb"

jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 \
  "audit/ecommerce-data-audit.ipynb"
```

---

## Credit and scope

Assignments 01 and 02 were completed as a two-person group project for CISC7204 (student IDs MC651373 and MC651762). Both members contributed to the analysis and the written proposals. The data-usability audit described under [Why an audit](#why-an-audit) was conducted separately and is the independent work of the first author.

---

## Links

- Kaggle dataset: <https://www.kaggle.com/datasets/datascikhan/e-commerce-sales-and-customer-analytics>
- Audit notebook in this repository: [`audit/ecommerce-data-audit.ipynb`](audit/ecommerce-data-audit.ipynb)
- Kaggle notebook: <https://www.kaggle.com/code/stephycaixiaocheng/e-commerce-sales-analytics-eda>

## Licence

Code and written analysis in this repository: MIT.
Dataset: CC0 1.0 Universal (public domain) — see the Kaggle page.
