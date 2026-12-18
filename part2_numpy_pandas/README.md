# Part 2 — NumPy & Pandas Data Wrangling

Self-contained data wrangling pipeline for **CryptoWatch** (`part2_numpy_pandas/`), reading inputs only from `part2_numpy_pandas/data/`.

## Data & Scope Note
- Data comes from the program team's synthetic generator (frozen snapshot through **30 June 2026**; no live feeds, scraping, APIs, or financial advice).
- Every Part folder is self-contained and does not read files from other Part folders.

## Planned Deliverables
- `part2_numpy_pandas.ipynb`: Vectorised Pandas & NumPy price/post cleaning, `8 × 546` calendar grid, returns & volatility, daily sentiment aggregation, lag features with no-look-ahead assertions, and tidy CSV exports.
- `requirements.txt`: Required Python packages (`numpy`, `pandas`).
- `data/`: Input CSV files and exported tidy tables (`coins.csv`, `prices_daily.csv`, `daily_sentiment.csv`, `posts_scored.csv`).
