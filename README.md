# IPL Data Science

A structured, end-to-end data science project built on historic Indian Premier League match data from [Cricsheet](https://cricsheet.org). The primary goal is not to produce a polished portfolio piece, but to develop a deep, hands-on intuition for the full data science workflow — from raw JSON ingestion through to predictive modeling.

---

## Project Objectives

**1. EDA Engine**
Identify high-impact players and surface actionable match patterns using advanced cricket metrics — Powerplay economy, Death Over strike rate, dot ball percentage, and phase-split batting averages.

**2. Match Winner Classifier**
Predict the winning team at the innings break using only first-innings features. The model is trained on historical IPL data and evaluated with metrics appropriate for probabilistic sports prediction (ROC-AUC, Precision-Recall).

---

## Data Source

Match data is sourced from [Cricsheet](https://cricsheet.org/downloads/) in JSON format. Each file in `data/` corresponds to a single IPL match, identified by a numeric match ID (e.g., `335982.json`).

The JSON structure has three top-level keys:
- `meta` — file version and creation metadata
- `info` — match-level metadata (teams, venue, toss, outcome, players)
- `innings` — ball-by-ball delivery data, nested as innings > overs > deliveries

Data files are not committed to this repository. Download the IPL JSON pack from Cricsheet and place the files inside the `data/` directory.

---

## Project Phases

### Phase 1 — Environment Setup and Data Ingestion
Parse the corpus of JSON files into two normalized DataFrames:
- `matches_df` — one row per match, built from the `info` block
- `deliveries_df` — one row per delivery, flattened from the nested innings structure, linked to `matches_df` via `match_id`

### Phase 2 — Data Cleaning and Feature Engineering
- Normalize season identifiers (`"2007/08"` to `2008`)
- Unify team names across franchise rebrands (e.g., Delhi Daredevils to Delhi Capitals)
- Handle absent optional fields (`extras`, `wickets`) using safe `.get()` patterns
- Compute batsman, bowler, and match-state features using grouped aggregations

### Phase 3 — Exploratory Data Analysis
- Distribution analysis, outlier detection, and correlation studies
- Venue-specific and toss-based win-rate analysis
- Phase-level batting and bowling performance breakdowns

### Phase 4 — Predictive Modeling
- Feature set restricted to first-innings data to prevent data leakage
- Chronological train/test split to avoid temporal leakage across seasons
- Baseline models: Logistic Regression, Decision Tree
- Evaluation: Confusion Matrix, Precision, Recall, ROC-AUC

---

## Stack

- Python 3.11+
- pandas, numpy
- matplotlib, seaborn
- scikit-learn
- Jupyter Notebooks

---

## Setup

```bash
# Create and activate a virtual environment
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux

# Install dependencies
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

Place the Cricsheet IPL JSON files in the `data/` directory, then open the notebooks in order.

---

## License

MIT
