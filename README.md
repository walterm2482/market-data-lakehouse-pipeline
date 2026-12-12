# Market Data Lakehouse Pipeline

This project is a Duke University course assignment for the Advanced Data Engineering module.

An end-to-end Market Data Engineering pipeline implementing the Medallion Architecture (Bronze -> Silver -> Gold) in Python using Polars and Apache Parquet. The project processes BTC-USD and ETH-USD market data, applies data-quality controls, engineers point-in-time trading features, and validates the resulting Gold feature store.

## Architecture

```text
Kraken Public REST API
        |
        | 1-minute OHLCV: BTC-USD, ETH-USD
        v
+-----------------------+
|     BRONZE LAYER      |
| Immutable raw data    |
| + chaos simulation    |
+-----------------------+
        |
        | Price and null validation
        v
+-------------+  +-----------------------+
| QUARANTINE  |  |     SILVER LAYER      |
| Invalid/DLQ |  | Deduplicated, ordered |
+-------------+  | canonical UTC records |
                 +-----------------------+
                              |
                              | Window functions
                              | + backward ASOF join
                              v
                 +-----------------------+
                 |      GOLD LAYER       |
                 | ML trading features   |
                 | SMA-15, SMA-60,       |
                 | volatility, returns   |
                 | and sentiment         |
                 +-----------------------+
```

## Pipeline Phases

1. **Bronze:** extracts market data, injects controlled duplicate/null/outlier scenarios, adds lineage metadata, and persists immutable Parquet data.
2. **Silver:** validates prices and required fields, routes bad records to quarantine, removes duplicates, sorts chronologically, and writes canonical records.
3. **Gold:** calculates rolling quantitative features and performs a point-in-time ASOF join to prevent look-ahead bias.
4. **Validation and visualization:** executes four Gold-layer assertions and renders a BTC-USD multipanel chart.

## Repository Contents

- `market_data_lakehouse_pipeline.ipynb`: executable pipeline notebook with embedded outputs.
- `requirements.txt`: project dependencies.
- `.gitignore`: excludes generated data and local environment artifacts.

Generated `.parquet` files are intentionally not committed.

## Setup

Python 3.10 is recommended because the pinned NumPy and PyArrow versions require a compatible runtime.

```bash
python3.10 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook market_data_lakehouse_pipeline.ipynb
```

In Jupyter, run **Kernel -> Restart & Run All** to reproduce the pipeline.
