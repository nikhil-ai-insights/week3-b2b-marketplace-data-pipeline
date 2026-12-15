# Week 3 — B2B Marketplace Data Pipeline & Baseline Metrics

## Objective
Build a repeatable extraction, validation, transformation and reporting pipeline for the three supplied datasets: customer profiles, product catalogue and B2B orders. Calculate descriptive baseline metrics, document data reliability, and make the analysis reproducible with Python, SQL, SQLite and Git.

> **Scope limitation:** The supplied files are not a lead-level dataset. There are no lead rows containing industry, company size, enquiry type, response time and RFQ count, and no verified lead-conversion label. This project therefore does **not** train a lead-scoring model or claim an AUC / false-positive rate. Those acceptance tests require the correct lead training and test data.

## Project structure

```text
Week3_B2B_Data_Pipeline/
├── data/
│   ├── raw/                 # Original supplied CSV files (preserved)
│   └── processed/           # Reproducible transformed CSV files
├── notebooks/
│   └── week3_pipeline_baseline.ipynb
├── outputs/
│   ├── analytics.db
│   ├── baseline_metrics.csv
│   ├── category_order_metrics.csv
│   ├── data_quality_report.csv
│   ├── monthly_order_metrics.csv
│   └── run_manifest.json
├── sql/views.sql
├── src/pipeline.py
├── tests/test_pipeline.py
├── requirements.txt
└── README.md
```

## Run the pipeline

Python 3.10+ is recommended.

```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python src/pipeline.py
python -m unittest discover -s tests -v
```

The script reads only `data/raw/`, preserves those files, and regenerates processed data, baseline metrics, quality checks, monthly/category summaries, a SQLite database and an input-hash manifest.

## Baseline findings from the supplied files

| Area | Baseline | Interpretation |
|---|---:|---|
| Customer profiles | 200 | 6 churn labels are positive (3.0%); the target is highly imbalanced |
| Customer-reported orders | 2,307 | Sum of `Total_Orders` in profiles |
| Customer-reported revenue | ₹4,992,621 | Sum of `Total_Revenue` in profiles |
| Product catalogue | 50 products | Unweighted average gross margin is 58.62% |
| Product stock | 13,857 units | 5,276 units total average monthly sales |
| Aggregate stock cover | 2.63 months | Total stock / total average monthly sales |
| B2B orders | 600 | 187 unique buyers and 80 unique sellers |
| B2B order value | ₹3,968,829,214.20 | Total `total_value_inr` |
| Average order value | ₹6,614,715.36 | Mean order value; median is ₹4,817,483.05 |
| On-time delivery | 77.50% | Share of orders with `on_time_delivery = 1` |
| Repeat-buyer order share | 37.83% | Share of orders with `repeat_buyer = 1` |
| Average delivery time | 23.49 days | Mean `delivery_days` |
| Weighted return quantity rate | 1.01% | Total returned units / total ordered units |

## Data quality and integration findings

- No missing cells or fully duplicated rows were found in the three source files.
- 42 customer records have a last-purchase date earlier than the first-purchase date. They are flagged, not silently changed.
- 2 B2B orders have `return_qty` greater than `quantity_units`.
- The customer churn outcome has only 6 positive labels (3.0%); it is not a proxy for lead conversion.
- `Customer_ID` values do not match `buyer_id` values. No customer-to-order join is made.
- B2B orders contain no product identifier; no product-to-order join is made.
- B2B order history runs from 2023-01-02 to 2024-12-31, not a 12-month lead history.

## Version control (Git)

The project is structured for Git. To create a local commit:

```bash
git init
git add .
git commit -m "Week 3: add repeatable data pipeline and baseline metrics"
```

To publish it, create an empty GitHub repository and add its URL as the remote:

```bash
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repository>.git
git push -u origin main
```

Do not paste the placeholder URL into the milestone form. Paste the actual repository URL only after publishing.

## Next data required for lead scoring

A lead-level file with a unique lead ID, industry, company size, enquiry type, response time, RFQ count, creation/conversion dates and a verified converted/not-converted target; plus a separate scored batch of 5,000 new leads. A time-based train/test split and threshold validation can then be implemented.
