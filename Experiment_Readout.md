# Experiment Readout — Free Delivery vs Control

## Design and balance

- Assigned users: 42,000 total; 21,098 free-delivery and 20,902 control.
- Analysis unit: assigned customer. Users with zero delivered orders remain in the denominator.
- City balance chi-square p-value: 0.4925.
- Signup-month balance chi-square p-value: 0.0892.
- These checks show no strong evidence of imbalance on the observed attributes tested; they do not prove randomization was flawless.

## Outcomes

| Metric | Free delivery | Control | Difference (FD − control) | 95% CI | p-value |
|---|---:|---:|---:|---:|---:|
| Conversion | 89.50% | 89.46% | +0.04 pp | -0.54 to +0.63 pp | 0.891 |
| Orders / assigned user | 4.201 | 4.071 | +0.129 | +0.065 to +0.196 | 0.00012 |
| Night orders / assigned user | 0.747 | 0.650 | +0.097 | +0.067 to +0.125 | 1.66e-10 |
| GMV / assigned user | ₹2,346.43 | ₹2,272.46 | +₹73.97 | +₹34.74 to +₹112.34 | 0.00014 |
| Contribution margin / assigned user | ₹301.95 | ₹316.43 | **-₹14.47** | -₹20.37 to -₹8.66 | 3.68e-06 |
| User-level AOV among purchasers | ₹563.12 | ₹560.75 | +₹2.38 | -₹1.11 to +₹5.67 | 0.169 |

Night orders per assigned user are 14.85% higher in free delivery; bootstrap 95% CI for relative lift is +10.09% to +19.85%.

## Novelty pattern

Treatment/control night orders per assigned user peaked in the first observed week (0.108 vs 0.079, about +36.6% relative lift) and narrowed to 0.084 vs 0.084 in the eighth and final week. This is directionally consistent with novelty decay; a formal week-by-treatment interaction model would be the next test.

## Interpretation

Free delivery increases order frequency and GMV, but not conversion or AOV. The treatment reduces contribution margin per assigned user by approximately ₹14.47, with a confidence interval below zero. Do not interpret GMV growth as profitable growth.
