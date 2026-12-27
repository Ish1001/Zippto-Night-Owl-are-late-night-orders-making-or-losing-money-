# Zippto-Night-Owl-are-late-night-orders-making-or-losing-money-
# Zippto Night Owl: Is Night Delivery Worth It?

Zippto launched midnight-to-4 AM delivery in 4 cities and waived the delivery fee for a random half of users. The CFO thinks nights burn cash; Growth says they build a habit. This project settles it with data.

## Result
**Night orders lose ₹21.52 each; day orders earn ₹97.17.** I recommend ending free night delivery, keeping Bengaluru and Mumbai nights on probation, and testing 2 night stores instead of 4 in Gurugram and Hyderabad.

| Metric (since launch) | Night | Day |
|---|---|---|
| Margin per order | ₹-21.52 | ₹97.17 |
| AOV | ₹475.08 | ₹575.30 |
| On-time % | 80.31% | 66.58% |
| Refund rate | 2.72% | 1.81% |

- Free delivery raised night orders per user by 14.9% (0.7467 vs 0.6501), but the lift fell from +37% in week 1 to 0% in week 8 and reduced margin per user by ₹7.47.
- Hyderabad (−₹52.14) and Gurugram (−₹50.65) lose the most per night order.

## What is in this repo
| Path | Contents |
|---|---|
| `report/report.pdf` | Full report; page 1 is the CFO memo |
| `sql/01_clean.sql` | Cleaning: UTC to IST, city spellings, duplicates, refunds, test orders |
| `sql/02_questions.sql` | Queries for the 12 business questions |
| `zippto_mysql.sql` | The same pipeline for MySQL Workbench |
| `experiment.py` | Free delivery vs control analysis: randomisation checks, confidence intervals, novelty effect |
| `app.py` | Streamlit dashboard with filters and store drill-down |
| `run.py`, `make_report.py` | Run the pipeline and rebuild the report |

## Data quality summary
340,249 raw rows became 316,981 clean delivered orders. 3,702 duplicates removed, 102,224 UTC timestamps converted to IST, refund rows (ending `-R`) linked to their original orders, and 900 delivered test orders removed.

## How to run
1. Download the dataset and place `orders.csv` in `data/`.
2. `pip install -r requirements.txt`
3. `python run.py && python experiment.py && streamlit run app.py`

## Tools
SQL (DuckDB, MySQL), Python (pandas, SciPy), Streamlit, Power BI.

## Limitations
Only 8 weeks of night data, refunds are excluded from margin, and the store-consolidation suggestion assumes about 84% of demand moves to the remaining stores.

*Built with AI assistance (Claude); see the M7 section of the report for how results were checked.*
