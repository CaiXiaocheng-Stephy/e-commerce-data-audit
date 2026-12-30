# CISC7204 Assignment 02 Project Package

## Dataset reuse notice

**Assignment 02 reuses the same Kaggle e-commerce dataset that was used in Assignment 01. It is not a newly collected or different dataset.** All five CSV files included here are byte-for-byte identical to the Assignment 01 copies, as confirmed by their SHA-256 checksums.

This package includes the data, the executed analysis notebook, the proposal document, and the environment instructions. After extracting the package, the notebook can be run without the original author's computer paths and without downloading the data again.

## Dataset details

- **Dataset title:** E-Commerce Sales Analytics Dataset
- **Publisher:** Shair Khan
- **Dataset page:** https://www.kaggle.com/datasets/datascikhan/e-commerce-sales-and-customer-analytics
- **Direct CSV example:** https://www.kaggle.com/datasets/datascikhan/e-commerce-sales-and-customer-analytics?select=ecommerce_sales_customer_analytics_150k.csv
- **Licence:** CC0: Public Domain
- **Coverage:** 1 January 2021 to 31 December 2025
- **Region and domain:** Global e-commerce sales and customer purchase behaviour

The five files are frozen copies of the Assignment 01 data. The notebook checks all five SHA-256 values before loading the analysis tables. If a different dataset version is used, the check intentionally stops the notebook so that results are not silently mixed with another source.

## Included data

| File | Rows | Role |
|---|---:|---|
| `ecommerce_sales_customer_analytics_150k.csv` | 138,116 | Main order-level analysis table |
| `customer_master.csv` | 25,000 | Customer key and profile validation |
| `order_items.csv` | 397,569 | Order-item reconciliation |
| `product_catalog.csv` | 1,175 | Product key validation |
| `dataset_statistics.csv` | 1 | Published dataset summary |

The exact checksums and direct source links are recorded in `data_manifest.csv`.

## How to run

1. Extract the entire submission ZIP to a normal folder. Keep all files together.
2. Open a terminal in the extracted folder.
3. Create and activate a Python environment if desired:

   ```bash
   python -m venv .venv
   ```

   On Windows:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

4. Install the required packages:

   ```bash
   python -m pip install -r requirements.txt
   ```

5. Start Jupyter:

   ```bash
   jupyter notebook
   ```

6. Open `CISC7204-Assgn02-MC651373-CustomerAnalytics.ipynb` and select **Run All**.

The notebook searches the current folder and its immediate parent for the supplied CSV files. It also accepts a child folder named `data` or `新建文件夹`. No absolute path on the original author's computer is used.

The full workbook was also verified non-interactively with:

```bash
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=1800 "CISC7204-Assgn02-MC651373-CustomerAnalytics.ipynb"
```

## Expected analysis scope

- Completed and paid orders: 102,253
- Customers in that all-currency population: 24,574
- Completed, paid, USD orders: 61,099
- Customers in the USD population: 14,680
- Six-month repeat rates: 29.3%, 37.1%, and 29.4%
- Test ROC-AUC for the selected Logistic Regression: approximately 0.51

The weak model discrimination is reported explicitly. The model is an exploratory ranking exercise, not a deployable retention system.

## Message for the teammate

> 这次 Assignment 02 沿用 Assignment 01 的同一套 Kaggle 电商数据，5 个 CSV 的 SHA-256 与上次完全一致，不是重新收集的数据。压缩包已经包含数据、Notebook、Word 和运行说明；解压后安装 `requirements.txt`，打开 Notebook 执行 Run All 即可。Notebook 中已删除原来的本机绝对路径，并在全新解压目录中验证过。

