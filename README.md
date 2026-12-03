# Aged Inventory Markdown Engine

## 1. Project overview

This project recommends weekly list prices and B2B allocations for refurbished-phone inventory. It estimates channel-level price response, evaluates four-week margin, flags segments requiring human review, and compares the proposed strategy with two baselines.

Snapshot date: **16 November 2026**.

## 2. Project structure

```text
aged_inventory_engine/
├── config.yaml
├── main.py
├── requirements.txt
├── data/
│   ├── inventory_snapshot.csv
│   ├── sales_history.csv
│   ├── price_change_log.csv
│   └── b2b_quotes.csv
├── src/
│   ├── data_processing.py
│   ├── demand_forecasting.py
│   └── optimisation.py
└── outputs/
    ├── recommendations.csv
    ├── human_attention.csv
    ├── validation_log.txt
    ├── baseline_comparison.csv
    └── scenario_details.csv
```

The `outputs/` directory is created automatically when the job runs. The analysis notebook or SQL used for Task 1 and Task 2 should also be included in the submitted project if maintained separately.

## 3. Environment setup

Use Python 3.10 or later.

### Windows Command Prompt

From the project root:

```bat
python -m venv myenv
myenv\Scripts\activate
pip install -r requirements.txt
```

If the virtual environment already exists and dependencies are installed, activate it instead:

```bat
myenv\Scripts\activate
```

## 4. Run the engine

From the project root directory, run:

```bat
python main.py
```

The job reads the input paths and business assumptions from `config.yaml`, executes the processing, forecasting and optimisation steps, and writes output files under `outputs/`.

## 5. Input files

Place the following supplied CSV files in the `data/` directory:

| File | Purpose |
|---|---|
| `inventory_snapshot.csv` | Snapshot of inventory, location, current price and cost fields |
| `sales_history.csv` | Historical orders and realised sales |
| `price_change_log.csv` | Historical list-price changes |
| `b2b_quotes.csv` | B2B quotes by model, storage and grade |

Do not change the column names expected by the Python modules unless the corresponding code is updated as well.

## 6. Configuration and business assumptions

The main constraint values are maintained in `config.yaml`:

- Maximum price decrease: 15%.
- Maximum price increase: 5%.
- Retail price floor: 3% above average segment landed cost.
- Weekly B2B capacity: 500 units.
- Aged-stock clearance target: 80% of stock older than 60 days.

The supplied modelling assumptions include:

- Landed cost = acquisition cost + refurb cost.
- Holding cost = ₹75 per unit per week.
- B2B quote depreciation = 0.75% per week.
- Forecast horizon = four weeks.
- RETURNED orders are treated as no sale; returned phones are assumed to become sellable after 14 days.
- Recommended list prices are held constant over the four-week forecast.

Confirm the exact values in `config.yaml` before running scenarios.

## 7. Outputs

| Output | Description |
|---|---|
| `recommendations.csv` | Segment-level current and recommended prices, B2B allocation, demand and expected margin |
| `human_attention.csv` | Segments requiring manual review, including negative expected-margin cases |
| `validation_log.txt` | Reconciliation of input and recommended inventory units and landed cost |
| `baseline_comparison.csv` | Summary comparison of change-nothing, aged-stock-to-B2B and optimised strategies |
| `scenario_details.csv` | Segment-level details for each comparison scenario |

The validation log should be reviewed after every run. Do not use recommendations if unit or landed-cost reconciliation fails.

## 8. Modelling approach and interpretation

- Weekly unit sales are modelled by channel using a Poisson GLM with log price, segment and week effects, and an exposure offset.
- Price elasticity is estimated separately for D2C and STORE channels.
- The optimiser evaluates candidate prices within the configured movement limits and retail price floor.
- B2B allocation is capped by the configured capacity and prioritises older inventory and weaker retail sell-through.
- The four-week margin estimate includes retail sales margin, immediate B2B margin, holding costs and terminal valuation of unsold units at the week-four B2B quote.

### Important limitations

- Forecasts are estimates based on historical synthetic data and may not reflect future market conditions.
- The baseline comparison uses simplified segment-level demand and cost assumptions; compare scenario results as model estimates, not realised profit.
- Aged-stock clearance is estimated using a FIFO assumption within each segment. The 100% estimate is not a guarantee that all aged units will sell.
- Thirteen segments were flagged for human attention in the recorded run because their expected four-week margin was negative. Review the current `human_attention.csv`; the count can change when inputs or configuration change.
- Review missing quotes, unusual costs and negative-margin recommendations before executing any price or liquidation decision.

## 9. Recommended operating workflow

1. Refresh the four input CSV files.
2. Check `config.yaml` and confirm the snapshot date and business constraints.
3. Run `python main.py`.
4. Review `validation_log.txt`.
5. Review `human_attention.csv` and resolve or explicitly approve flagged segments.
6. Review `baseline_comparison.csv` and `scenario_details.csv`.
7. Compare forecasts with actual weekly sales, realised prices, B2B dispatches and margin.

## 10. Reproducibility

Keep the input snapshot, `config.yaml`, Python source files and generated outputs together for each run. Record any changes to assumptions so results can be reproduced and explained during review.
