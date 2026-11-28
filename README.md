# Megaline — Telecom Revenue Analysis

An academic data analytics project (TripleTen, Sprint 4), revised for an English-language portfolio. Author: Adélia Bristot.

## Business objective
Compare two prepaid telecom plans, Surf and Ultimate, to inform advertising strategy and examine whether revenue differs in the NY–NJ region.

## Tools
Python, Pandas, NumPy, SciPy, Matplotlib, Seaborn, Jupyter Notebook.

## Methodology
- Audit five source tables covering 500 sampled customers in 2018.
- Aggregate calls, texts and internet usage by customer and month; merge using outer joins.
- Apply per-call minute rounding, monthly GB rounding and plan-specific overage charges.
- Compare usage and revenue distributions with nine visualizations.
- Apply customer-level Welch t-tests and test sensitivity to subscription-date inconsistencies.

## Key findings
| Metric | Surf | Ultimate |
|---|---:|---:|
| Observed customer-months | 1,573 | 720 |
| Mean monthly revenue | $60.71 | $72.31 |
| Total sampled revenue | $95,491.18 | $52,066.00 |
| Months with overages | 72.6% | 5.7% |

Ultimate generated higher and more stable monthly revenue. The customer-level plan comparison was statistically significant (p = 5.72e-8); the regional comparison was not (p = 0.441). Results were consistent across alternative subscription-date assumptions.

## Business recommendation
Test advertising for Ultimate as a candidate for predictable revenue, while monitoring acquisition costs and retention. Keep Surf available and investigate overage-driven revenue. Revenue alone does not establish profitability or ROI.

## Reproduce the analysis
1. Obtain the five original Megaline CSV files from the TripleTen course, subject to its access and redistribution rules.
2. Place them in a local `data/` directory: `megaline_calls.csv`, `megaline_messages.csv`, `megaline_internet.csv`, `megaline_plans.csv`, `megaline_users.csv`.
3. Run `pip install -r requirements.txt`.
4. Open `telecom_revenue_analysis.ipynb` in Jupyter and run all cells from the repository root.

The datasets are not redistributed here. Executed notebook outputs are included for viewing without the source files.

## Limitations and revision notes
The sample is historical and observational. Subscription dates disagree with recorded usage in 37 customer-months; another 1,057 subscription months have no usage. The primary analysis preserves observed usage and uses alternative scopes as sensitivity checks. Billing assumptions are documented in the notebook. This AI-assisted portfolio revision corrects rounding and repeated-observation testing in the original project; the original academic conclusions were updated accordingly.
