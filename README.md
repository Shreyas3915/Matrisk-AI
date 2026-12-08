# ⚗️ MatRisk AI

**Material Science × Financial Risk Analytics** (`v1.0.0` · Zetheta Algorithms Pvt. Ltd.)

MatRisk AI is an end-to-end quantitative platform that bridges **computational materials intelligence** (crystal property prediction, physics-informed neural networks, cost-constrained inverse design) with **financial & infrastructure risk analytics** (commodity signal forecasting, Basel II credit risk, catastrophe insurance pricing, ESG carbon accounting, infrastructure survival modeling, Monte Carlo stress testing, and a gamified simulation lab).

---

## ✨ Key Capabilities

### 🔬 Computational Materials Science
- **Crystal Graph Neural Network (`CGNN`)** — `CrystalGraphNet` (PyTorch Geometric) & `TabularCGNN` predicting formation energy, band gap, bulk modulus, and shear modulus.
- **Physics-Informed Neural Network (`PINN`)** — `PhysicsNetwork` enforcing Voigt–Reuss–Hill bounds, Born mechanical stability, Poisson ratio bounds, and band-gap non-negativity.
- **Gradient-Boosted Ensembles** — `MaterialEnsemble` (XGBoost / LightGBM / GBM fallback) trained on engineered thermodynamic and mechanical descriptors (Pugh's ratio, Cauchy pressure, Zener anisotropy, stability index, PCA projections).
- **Cost-Constrained Inverse Design (`WGAN-GP`)** — Conditional Wasserstein GAN with gradient penalty paired with `CostValidator` to generate candidate materials within element price budgets (`DS-5`).

### 💹 Financial, Infrastructure & ESG Analytics
- **Commodity Signal Forecasting** — `CommodityForecaster` with Optuna hyperparameter tuning, 50+ rolling/momentum/VaR features, cross-domain Material Quality Index (MQI) signals, and Sharpe ratio backtesting across 8 industrial commodities.
- **Infrastructure Survival Modeling (`DeepSurv`)** — Cox proportional hazards neural network + Remaining Useful Life (RUL) estimation alongside `TraditionalSurvival` baselines for bridge assets (`DS-3`).
- **Credit Risk Engine** — Probability of Default (PD), Loss Given Default (LGD), Expected Loss (EL), and Basel II Vasicek Credit VaR (99%).
- **Catastrophe Insurance & ESG Engines** — Failure-severity-calibrated gross premiums, reserves, CVaR (95%), carbon footprint accounting, and material substitution benefits.
- **Monte Carlo Stress Testing** — Portfolio simulation (10,000+ paths) across 5 macro scenarios: `supply_disruption`, `climate_catastrophe`, `interest_rate_spike`, `esg_regulation`, and `geopolitical_crisis`.
- **Explainability** — SHAP & Partial Dependence Plot (PDP) explanations across material and financial domains.

### 🖥️ Interactive Dashboard & REST API
- **7-Page Streamlit App** including **MatRisk Lab Simulator** (Campaign, Practice, and Assessment modes across Levels 1–6).
- **FastAPI Backend** with 11 REST endpoints and interactive OpenAPI (`/docs`) & ReDoc (`/redoc`) documentation.

---

## 📁 Project Structure

```text
MatRisk/
├── .github/workflows/ci.yml   # GitHub Actions CI (smoke train + pytest)
├── api/
│   └── main.py                # FastAPI REST service (11 endpoints)
├── app/dashboard/
│   ├── main.py                # Streamlit entry point & navigation
│   └── pages/                 # 7 dashboard views & MatRisk Lab Simulator
├── config/
│   └── config.yaml            # Central model, data, and financial config
├── data/raw/                  # DS-1 through DS-6 CSV datasets
├── docs/
│   └── architecture.md        # System & model architecture notes
├── models/saved/              # Trained model artifacts (.joblib / .pt)
├── notebooks/
│   └── 01_matrisk_pipeline_walkthrough.ipynb
├── reports/
│   ├── model_evaluation.md    # Recorded evaluation summary
│   ├── training_summary.json  # Structured training metrics
│   └── coverage/              # Pytest HTML coverage reports
├── scripts/
│   └── train_all.py           # End-to-end training & calibration CLI
├── src/
│   ├── data/                  # Dataset loader, validator, feature & synthetic pipelines
│   ├── explainability/        # SHAP & PDP explainability module
│   ├── financial/             # Commodity, credit, insurance, ESG & Monte Carlo engines
│   ├── models/                # CGNN, PINN, Ensemble, WGAN-GP, DeepSurv
│   └── utils/                 # Compatibility & logging utilities
├── tests/
│   └── test_matrisk.py        # Unit & integration test suite
├── Dockerfile                 # Multi-stage Python 3.11 runtime image
├── docker-compose.yml         # API (:8000), Dashboard (:8501), MLflow (:5000)
├── pytest.ini                 # Pytest & coverage configuration
├── requirements.txt           # Python 3.11+ dependencies
└── start_matrisk.ps1          # Windows PowerShell launcher for API + Dashboard
```

---

## 📊 Datasets (`data/raw/`)

| ID | File | Description |
| :--- | :--- | :--- |
| **DS-1** | `DS1_material_properties_5500.csv` | 5,500 crystal material records with mechanical, electronic, and thermodynamic properties. |
| **DS-2** | `DS2_commodity_prices_10yr.csv` | 10-year daily OHLCV & technical indicators across 8 commodities (`Aluminium`, `Cobalt_Index`, `Copper`, `Iron_Ore`, `Lithium_ETF`, `Nickel`, `RareEarth_ETF`, `Steel_HRC`). |
| **DS-3** | `DS3_infrastructure_bridges_5000.csv` | 5,000 bridge asset records for survival and credit risk modeling. |
| **DS-4** | `DS4_crossdomain_features_daily.csv` | Daily Material Quality Index (MQI) and supply disruption probabilities aligned with DS-2. |
| **DS-5** | `DS5_element_prices_monthly.csv` | Monthly element prices (USD/kg) for inverse material cost constraints. |
| **DS-6** | `DS6_historical_failures_2000.csv` | 2,000 historical structural failure records for insurance severity calibration. |

---

## 🚀 Quick Start

### 1. Local Setup (Python 3.11+)

```bash
git clone https://github.com/<your-username>/MatRisk.git
cd MatRisk

python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell:
# .\.venv\Scripts\Activate.ps1

pip install --upgrade pip
pip install -r requirements.txt
```

### 2. Train & Calibrate Models

Run the full pipeline (or pass `--quick` for a fast smoke run):

```bash
python scripts/train_all.py
# Quick smoke test:
python scripts/train_all.py --quick
```

Trained artifacts are saved to `models/saved/` and evaluation summaries are written to `reports/`.

### 3. Launch Services

**Option A — Start separately:**

```bash
# Terminal 1: FastAPI backend (http://localhost:8000)
uvicorn api.main:app --host 0.0.0.0 --port 8000

# Terminal 2: Streamlit dashboard (http://localhost:8501)
streamlit run app/dashboard/main.py
```

**Option B — Windows PowerShell one-command launcher (uses `.venv`):**

```powershell
.\start_matrisk.ps1
```

**Option C — Docker Compose (API + Dashboard + MLflow):**

```bash
docker-compose up --build
```

- **FastAPI Docs:** `http://localhost:8000/docs`
- **Streamlit Dashboard:** `http://localhost:8501`
- **MLflow Tracking UI:** `http://localhost:5000`
- **Run containerized training:** `docker-compose --profile training up training`

---

## 🔌 API Endpoints

Interactive OpenAPI documentation is available at `/docs` and `/redoc` when the FastAPI server is running.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Service health check |
| `POST` | `/api/v1/material/predict` | Predict formation energy, band gap, bulk & shear modulus + physics check |
| `POST` | `/api/v1/material/generate` | Generate budget-compliant candidate materials via WGAN-GP |
| `POST` | `/api/v1/financial/commodity/forecast` | Multi-horizon commodity forecast, Sharpe ratio & 95% VaR |
| `POST` | `/api/v1/financial/credit-risk` | Basel II PD, LGD, Expected Loss & 99% Credit VaR |
| `POST` | `/api/v1/financial/insurance` | Catastrophe insurance expected loss, gross premium, reserve & 95% CVaR |
| `POST` | `/api/v1/financial/esg` | Carbon footprint, composite ESG score & material substitution benefit |
| `POST` | `/api/v1/infrastructure/survival` | Bridge failure probability, RUL & risk score via DeepSurv |
| `POST` | `/api/v1/simulation/monte-carlo` | Multi-scenario portfolio stress testing |
| `GET` | `/api/v1/simulation/scenarios` | List available Monte Carlo stress scenarios |
| `POST` | `/api/v1/explain/shap` | Top-k SHAP feature importances for material or financial domains |

---

## 🖥️ Dashboard Pages

1. **🏠 Home** — Platform overview & system status
2. **🔬 Material Property Explorer** — Crystal property predictions & physics validation
3. **📈 Commodity Signal Dashboard** — Price forecasts, technical signals & backtest metrics
4. **🏗️ Infrastructure Risk Scorer** — Bridge survival curves, RUL, credit risk & insurance pricing
5. **🧬 Inverse Material Designer** — Target-driven, cost-constrained material generation
6. **🌱 ESG Impact Analyser** — Carbon footprint & material substitution analysis
7. **🎮 MatRisk Lab Simulator** — Interactive Campaign, Practice & Assessment modes (Levels 1–6)

---

## 📈 Recorded Evaluation Snapshot

Metrics recorded in [`reports/model_evaluation.md`](reports/model_evaluation.md):

- **Data Validation Pass Rates:** Materials `90.0%` · Commodities `100.0%` · Infrastructure `100.0%`
- **Material Ensemble (MAE):** Formation Energy `0.7084` · Band Gap `0.2100` · Bulk Modulus `4.9677` · Shear Modulus `5.2233`
- **CGNN (MAE):** Formation Energy `0.8026` · Band Gap `0.3247` · Bulk Modulus `10.8781` · Shear Modulus `6.8458`
- **PINN Physics Constraint Satisfaction:** `100.0%`
- **WGAN-GP Budget Compliance Rate:** `100.0%`
- **DeepSurv Best Validation C-index:** `0.9963`
- **DS-6 Insurance Severity Calibration:** `2,000` events analyzed · empirical mean loss ratio `0.300`

---

## 🧪 Testing & CI

Pytest is configured via `pytest.ini` to measure coverage across `src` and `api` and generate HTML reports in `reports/coverage/`:

```bash
pytest -v
```

GitHub Actions (`.github/workflows/ci.yml`) runs `python scripts/train_all.py --quick` followed by `pytest -v` on pushes and pull requests to `main` / `master`.

---

## 🛠️ Tech Stack

- **ML & Deep Learning:** PyTorch, PyTorch Geometric, XGBoost, LightGBM, Scikit-learn, Optuna
- **Materials Science:** `pymatgen`, `matminer`, `ase`
- **Quant & Survival:** `statsmodels`, `lifelines`, `yfinance`, `shap`
- **Backend & UI:** FastAPI, Uvicorn, Pydantic, Streamlit, Plotly
- **MLOps & Quality:** MLflow, DVC, Pytest, Great Expectations, Docker
