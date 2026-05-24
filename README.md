# Data Project (Reproducibility Module)

## Setup
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/Mac: source .venv/bin/activate
pip install -r requirements.txt
```

## Run
```bash
python run.py --config configs/config.yaml
```

## Outputs
- `logs/run_<id>.log`
- `artifacts/run_<id>/`
  - `models/model.joblib`
  - `metrics/metrics.json`
  - `predictions/predictions.csv`
  - `reports/report.md`
  - `reports/config_snapshot.yaml`
