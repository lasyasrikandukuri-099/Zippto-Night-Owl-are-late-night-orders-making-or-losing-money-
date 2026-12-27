# Zippto Night Owl — Overall Analysis README

## Project overview
This end-to-end business analytics case study evaluates whether Zippto's midnight-to-4 AM delivery programme creates a profitable, repeat customer habit. It analyses order demand, customer behaviour, city performance, refunds, operating costs and a free-delivery experiment, then translates the findings into business recommendations and dashboard requirements.

**Business question:** Should Zippto expand Night Owl, and under what conditions can it become profitable?

## Executive summary

Night-time demand is meaningful and repeat-heavy, but the current operating model is unprofitable after rider costs, packaging and the full fixed cost of enabled night stores.

| KPI | Result |
|---|---:|
| Raw order rows | 340,249 |
| Distinct orders after deduplication | 336,547 |
| Duplicate rows removed | 3,702 |
| Clean delivered orders, full 16-week period | 316,981 |
| Delivered orders since launch | 173,726 |
| Night orders since launch | 29,343 |
| Night share of post-launch delivered orders | 16.89% |
| Night repeat rate | 85.72% |
| Night contribution margin/order | -₹24.36 |
| Day contribution margin/order | +₹94.88 |
| Night-store fixed-cost pool | ₹20,60,800 |

**Recommendation:** Retain a limited, measured pilot. Do not expand blanket free delivery until city/store-level contribution margin reaches break-even or better.

## 1. Project objectives
- Measure late-night demand and its share of delivered orders.
- Compare night and daytime AOV, repeat rate, refunds and on-time delivery.
- Calculate fully loaded night contribution margin.
- Compare performance across Bengaluru, Mumbai, Gurugram and Hyderabad.
- Evaluate the free-delivery experiment using customer-level outcomes.
- Identify whether treatment impact changes over the observed weeks.
- Recommend commercial and operational actions.

## 2. Scope and definitions
- Analysis period: 3 August–23 November 2026.
- Night Owl launch cut-off: 28 September 2026, 00:00 IST.
- Night window: 00:00–03:59 IST.
- Currency: Indian Rupees (INR).
- UTC timestamps are converted to IST; timezone-naive timestamps are treated as IST.
- Experiment analysis unit: assigned customer. Users with zero delivered orders remain in the denominator.

## 3. Data cleaning and quality
The pipeline deduplicates on `order_id`, preferring the app record when present; standardises city names; converts timestamps to IST; separates refunds from delivered orders; links refund rows to base orders; and excludes cancelled orders from delivered-order KPIs.

| Data-quality check | Result |
|---|---:|
| Raw rows | 340,249 |
| Distinct order IDs after deduplication | 336,547 |
| Duplicate rows removed | 3,702 |
| Rows requiring city normalisation | 102,359 |
| Raw test rows | 917 |
| Deduplicated test rows | 900 |
| Refund rows after deduplication | 10,005 |
| Cancelled rows after deduplication | 8,691 |
| Delivered rows after deduplication | 317,851 |
| Final clean delivered orders, full period | 316,981 |

Refunds are separate negative-GMV records linked to their base orders. They contribute to refunded GMV but are not counted as delivered orders.

## 4. Methodology

### Demand and customer behaviour
Night and day are compared using delivered orders, order share, AOV, repeat rate, refund rate and on-time delivery.

### Unit economics
The supplied cost-sheet logic is:

```text
Net revenue = 0.22 × (GMV − discount − refunded_GMV) + delivery_fee
Contribution margin = net revenue − rider cost − packaging cost
```

Packaging cost is ₹7 per order. Night economics additionally deduct the full enabled-store fixed-cost pool, including store-nights with zero orders:

```text
16 enabled stores × 56 nights × ₹2,300 = ₹20,60,800
```

The night fixed-cost pool is allocated by city across that city's night orders. Day contribution margin excludes night-store fixed costs.

### Experiment evaluation
The free-delivery experiment uses assigned customers as the analysis unit, retains zero-order users in the denominator, and reports treatment-control differences, user-level bootstrap confidence intervals and Welch tests.

## 5. Key findings

### Night vs day
| Metric | Night | Day |
|---|---:|---:|
| Contribution margin/order | -₹24.36 | +₹94.88 |
| AOV | ₹475.08 | ₹575.30 |
| On-time delivery | 80.31% | 66.58% |
| Refund rate | 2.72% | 1.81% |

Night demand represents 16.89% of post-launch delivered orders, and the night repeat rate is 85.72%. Despite repeat activity, the night unit economics remain negative.

### City performance
| City | Net GMV | Night contribution margin/order |
|---|---:|---:|
| Bengaluru | ₹3,21,23,771.74 | -₹4.69 |
| Mumbai | ₹2,91,64,027.49 | -₹12.34 |
| Gurugram | ₹1,70,17,372.66 | -₹53.49 |
| Hyderabad | ₹1,68,15,852.52 | -₹54.67 |

Bengaluru is closest to break-even. Hyderabad and Gurugram have the weakest night contribution results.

### Free-delivery experiment
The experiment contains 42,000 assigned users: 21,098 treatment and 20,902 control.

| Outcome | Treatment-control difference | Result |
|---|---:|---|
| Conversion | +0.04 percentage points | Not significant |
| Orders/assigned user | +0.129 | Significant increase |
| Night orders/assigned user | +0.097 | Significant increase |
| GMV/assigned user | +₹73.97 | Significant increase |
| Contribution margin/assigned user | -₹14.47 | Significant decrease |
| User-level AOV among purchasers | +₹2.38 | Not significant |

Night orders per assigned user increased by 14.85% (bootstrap 95% CI: +10.09% to +19.85%). Contribution margin per assigned user decreased by ₹14.47 (95% CI: -₹20.37 to -₹8.66).

**Interpretation:** Free delivery increases order frequency and GMV, but does not create profitable growth under the observed cost structure.

### Novelty pattern
Relative treatment lift in night orders per assigned user was about 36.6% in the first observed week and narrowed to approximately zero in the eighth observed week. This is consistent with possible novelty decay, but a formal week-by-treatment interaction model is required to test it.

### Additional behavioural observation
Among active customers, night users averaged 3.44 daytime orders per customer, compared with 3.97 for customers with no night orders. This is observational and does not establish causality.

## 6. Recommendations
1. Do not expand blanket free delivery yet.
2. Retain a controlled Night Owl pilot in markets where fully loaded contribution margin can reach break-even.
3. Prioritise Bengaluru for operational optimisation; it is closest to break-even but remains negative.
4. Improve rider utilisation, order density, store coverage and fee recovery in Hyderabad and Gurugram before expanding there.
5. Test minimum basket values, delivery-fee thresholds and targeted credits instead of universal subsidies.
6. Run a pre-registered follow-up experiment with retention, treatment-by-week effects and fully loaded contribution margin as primary outcomes.
7. Require non-negative city/store-night contribution margin and stable service quality before scaling.

## 7. Power BI dashboard plan
Suggested report pages:
- **Executive Overview:** orders, GMV, AOV, contribution margin, night share and repeat rate.
- **City Performance:** city-level GMV and night contribution margin.
- **Night Demand:** hourly and weekly order trends.
- **Unit Economics:** revenue components, rider cost, packaging and fixed-cost impact.
- **Experiment Analysis:** treatment/control outcomes, lift and confidence intervals.
- **Data Quality:** duplicates, refunds, cancellations and city normalisation.

The current analysis uses historical data. A live Power BI report requires a continuously updated and securely accessible source, such as a cloud database or managed data platform, plus a configured refresh or streaming architecture. Do not publish customer-level or order-level data in a public repository.

## 8. Repository structure

```text
zippto-night-owl-analysis/
├── README.md
├── data/raw/              # Source data; local only, do not publish
├── notebooks/             # Exploratory and analytical notebooks
├── src/analyze.py         # Canonical analysis pipeline
├── sql/                   # DuckDB cleaning and analysis queries
├── dashboard/app.py       # Streamlit dashboard
├── outputs/               # Aggregate analysis outputs
├── reports/               # Executive report and decision readouts
└── docs/                   # Methodology and publishing guides
```

## 9. Run the project

Requirements: Python 3.10+ and packages listed in `requirements.txt`.

```bash
git clone https://github.com/<your-username>/zippto-night-owl-analysis.git
cd zippto-night-owl-analysis
pip install -r requirements.txt
```

Extract the supplied source dataset into `data/raw/` locally. Do not commit raw data or row-level customer/order extracts to a public repository.

Run the canonical pipeline:

```bash
python src/analyze.py
```

Run the Streamlit dashboard:

```bash
streamlit run dashboard/app.py
```

Run the DuckDB SQL workflow after executing the Python pipeline, because the SQL views use generated local analysis outputs.

## 10. Tools
- Python, Pandas and NumPy for data cleaning and analysis.
- DuckDB and SQL for query-based transformations.
- Power BI for interactive business intelligence reporting.
- Streamlit for the companion dashboard.
- Jupyter Notebook for exploratory analysis.

## 11. Limitations and assumptions
- The post-launch observation window is short; long-term retention and customer lifetime value are not established.
- Refunds are linked to base orders by order ID.
- City-level fixed costs are allocated across that city's night orders; store-level economics may differ.
- Night/day and customer cohort comparisons are descriptive, not causal.
- Experiment balance checks do not prove randomisation was flawless.
- The novelty interpretation is descriptive; a formal interaction model is still needed.
- The four-week demand estimate is a simple trailing-average baseline, not a validated production forecast.
- Results depend on the supplied dataset and cost-sheet assumptions.

## 12. Final conclusion
Zippto Night Owl has real, repeat-heavy late-night demand. However, night contribution margin is negative, and free delivery increases volume while reducing contribution margin per assigned user. The recommended decision is to **retain a controlled pilot, improve city/store-level economics, and scale only after sustainable positive contribution margin is demonstrated**.

## Project status
- [x] Data cleaning and validation
- [x] Demand and customer analysis
- [x] Unit economics and city comparison
- [x] Free-delivery experiment readout
- [x] Business recommendations
- [x] SQL and Python analysis assets
- [x] Dashboard starter assets
- [ ] Connect a continuously updated production data source
- [ ] Publish and configure the live Power BI report

