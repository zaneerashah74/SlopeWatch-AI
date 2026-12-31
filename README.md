# SlopeWatch: Landslide Risk AI (Pakistan)

AI Lab course project — Python + Machine Learning on terrain and rainfall data.
Team: M1 Zaneera Shah (B24S0371CS020, Data Engineer) · M2 Sana Khan (B24S0972CS009, Model Developer) · M3 Imdad Ullah (B24S0743CS051, Evaluation & Maps)

Real data: 142 NASA Global Landslide Catalog Pakistan events + 142 sampled non-event
points, SRTM elevation/slope (OpenTopoData), NASA POWER rainfall. See `data/datasheet.md`.

## Run it (exact steps)
```bash
cd slopewatch-ai
python -m venv .venv
.venv\Scripts\activate        # Windows  (Linux/Mac: source .venv/bin/activate)
pip install scikit-learn folium matplotlib pandas requests
python train.py               # trains baseline + RandomForest + GradientBoosting,
                              # prints ROC-AUC/recall/F1 (spatial split),
                              # writes model/metrics.json, feature_importance.png,
                              # data/slopewatch.db, risk_map.html
python predict.py --lat 35.90 --lon 74.30 --rain3d 120
```
Sample output (real run, 2026-12-31):
```
Location: lat 35.9, lon 74.3 | elevation 2126.0 m | slope 23.8 deg | rain3d 120.0 mm | rain7d 168.0 mm
RISK: MEDIUM  p = 0.62
Top reasons: very heavy 3-day rain (120.0 mm), moderate slope (23.8 degrees)
```
Bad input is rejected safely, e.g. `--lat 999` → `Error: latitude must be between -90 and 90`.

## Files
- `index.html` — premium dashboard (open in browser; includes working lat/lon/rain predictor)
- `risk_map.html` — folium interactive map, real event + sampled points
- `data/slopewatch_dataset.csv` · `data/slopewatch.db` (SQLite) · `data/datasheet.md`
- `data/fetch_real_data.py` — re-downloads/rebuilds the real dataset
- `train.py` · `predict.py` · `model/metrics.json` · `model/feature_importance.png`

Not an official warning system. Follow NDMA/PMD advisories.
