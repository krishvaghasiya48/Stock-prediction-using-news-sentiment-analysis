# S.P.B.N — Stock Price prediction Based on News

> An end-to-end, event-driven pipeline that transforms raw financial news into calibrated stock-price predictions using three AI models connected via Kafka.

---

## Pipeline Architecture

The pipeline consists of **four sequential stages**, all linked via local file orchestration.

```
┌──────────────────────┐
│   NEWS SOURCES       │  Moneycontrol · Economic Times · Marketaux
└──────────┬───────────┘
           │  Fetch (Python)
           ▼
┌──────────────────────────────────────────────────────┐
│  STEP 1 — News Ingestion & Classification            │
│  Scrapers / APIs collect articles                    │
│  FinBERT classifies as RELEVANT or SKIP              │
│  Output: results/model2_input_*.json                 │
└──────────┬───────────────────────────────────────────┘
           │  local file
           ▼
┌──────────────────────────────────────────────────────┐
│  STEP 2 — Price Prediction (Ensemble Model)          │
│  Inputs: news sentiment + last 30 days OHLCV data    │
│  Output: Direction (UP / DOWN) + % change            │
└──────────┬───────────────────────────────────────────┘
           │  in-memory
           ▼
┌──────────────────────────────────────────────────────┐
│  STEP 3 — Confidence Score (Bayesian)                │
│  Inputs: Model probabilities + historical accuracy   │
│  Output: Calibrated confidence % (e.g. 78%)          │
└──────────┬───────────────────────────────────────────┘
           │  final-output
           ▼
┌──────────────────────────────────────────────────────┐
│  STEP 4 — Result Persistence (JSON)                  │
│  Stored in results/ folder for analytics & review    │
└──────────────────────────────────────────────────────┘
```

---

## How S.P.B.N Actually Works (Model-by-Model)

### Model 1 — `combinator_news_classifier`

> **Location:** [`finbert-model/combinator_news_classifier (1).py`](finbert-model/combinator_news_classifier%20(1).py)

This is the **first stage** of the pipeline. It is responsible for:

1. **Scraping** financial news from sources like Moneycontrol, Economic Times, and Marketaux.
2. **Applying the FinBERT impact filter** to decide if the news is market-relevant (`RELEVANT`) or not (`SKIP`).
3. **Storing** the classified, relevant news output directly into the **`results/`** folder as JSON.

---

### Model 2 — OHLCV Model (Ensemble)

> **Location:** [`finbert-model/OHLCV-model/`](finbert-model/OHLCV-model/)
>
> Key files: `OHLCV-model.py` · `model2_spbn_v5.py` · Trained weights: `spbn_v5_model.pkl`

This is the **second stage**. It takes the classified news from the `results/` folder as **input** and produces directional stock predictions.

**How it works:**

1. **Reads** the relevant news JSON from `results/`.
2. **Analyzes sentiment** and historical returns for the identified ticker(s).
3. **Feeds** data into a **5-model ensemble** (HGBT, Random Forest, XGBoost, etc.).
4. **Outputs** a prediction:
   - **Direction:** `UP` or `DOWN`
   - **Predicted % change:** e.g., `+5.2%`

---

### Model 3 — `bayesiian_confidence_model`

> **Location:** [`finbert-model/Bayesian_confident_model/`](finbert-model/Bayesian_confident_model/)
>
> Key file: `model3_spbn_calibrator.py`

This is the **third and final stage**. It takes the price prediction from the Model 2 and measures **how confident** we should be.

**Output:**

A single **calibrated confidence percentage** (e.g., `78%`), along with a reliability grade (`A` through `F`) and a Kelly Criterion-based position sizing recommendation.

---

## Complete Data Flow (End-to-End Example)

> **Scenario:** "RBI hikes repo rate by 50 bps" is published on Moneycontrol.

```
1. INGESTION & CLASSIFICATION
   ├─ Scraper picks up the article
   ├─ FinBERT: classifies as RELEVANT
   └─ Saves output to results/ folder

2. OHLCV MODEL
   ├─ Reads classified news from results/
   ├─ Ensemble model runs price forecasting
   └─ Prediction: NIFTYBANK → UP +1.8%

3. BAYESIIAN_CONFIDENCE_MODEL
   ├─ Receives model probabilities
   ├─ Final confidence: 72%
   └─ Result saved to results/ consolidated output JSON
```

---

## Project Structure

```
S.P.B.N/
├── finbert-model/                          # All ML models live here
│   ├── combinator_news_classifier (1).py   # MODEL 1 — News detection & classification
│   ├── train_finbert.py                    # FinBERT training script
│   ├── finbert-impact-classifier/          # Trained FinBERT weights
│   │
│   ├── OHLCV-model/                        # MODEL 2 — Price prediction
│   │   ├── model2_spbn_v5.py               # Ensemble v5 model
│   │   ├── spbn_v5_model.pkl               # Trained model weights
│   │   └── spbn_v5_artifacts.pkl           # Model artifacts
│   │
│   └── Bayesian_confident_model/           # MODEL 3 — Confidence scoring
│       ├── model3_spbn_calibrator.py        # Bayesian calibration model
│       └── verify_calibrated_v5.py          # Verification script
│
├── results/                                # Classified news output & final results
├── ml/                                     # Additional ML utilities
├── data/                                   # Raw datasets
├── src/                                    # Frontend (React + Vite dashboard - Prototypes)
├── public/                                 # Static assets
└── index.html                              # App entry point
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Impact Classification** | FinBERT (fine-tuned) |
| **Price Prediction** | 5-Model Ensemble (Scikit-learn, XGBoost) |
| **Confidence Scoring** | Bayesian Calibration + Kelly Criterion |
| **Market Data** | yfinance |
| **Frontend** | React + Vite |

---

## Summary

1. **`combinator_news_classifier`** scrapes, tags, and filters news → saves relevant results to `results/`.
2. **OHLCV Model** reads those results → predicts stock direction & %.
3. **`bayesiian_confidence_model`** takes the prediction → outputs a calibrated confidence score.
4. All services are **orchestrated locally** via Python scripts.
5. Final predictions are persisted in **JSON files** in the `results/` folder.
